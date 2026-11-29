# Lab 01 – Triển khai WordPress trên AWS bằng một câu lệnh

Môn Cloud Computing – HCMUS.

Bài lab dựng một trang WordPress có tính sẵn sàng cao trên AWS. Toàn bộ hạ tầng được mô tả trong một file CloudFormation ([`wordpress.yaml`](wordpress.yaml)) và chỉ cần **một câu lệnh** để triển khai.

Tham khảo: *Amazon Web Services in Action, 3rd Edition* (Wittig, 2023), các chương 3, 8, 9, 10 và 14.

## Kiến trúc

```
                    Internet
                       │  HTTP :80
                       ▼
        ┌──────── Application Load Balancer ────────┐
        │        (health check GET / mỗi 15s)       │
        ▼                                           ▼
  EC2 web server (AZ a)                   EC2 web server (AZ b)
  Apache + PHP + WordPress                Apache + PHP + WordPress
        │   └──────────┬───────────────────────┘    │
        │              ▼                            │
        │    EFS (/var/www/html, dùng chung)        │
        └──────────────┬────────────────────────────┘
                       ▼
             RDS MySQL (private, mã hoá)
```

| Thành phần | Vai trò |
|---|---|
| **VPC + 2 subnet ở 2 Availability Zone** | Mạng riêng; một zone hỏng thì zone kia vẫn chạy |
| **Application Load Balancer** | Nhận request từ Internet, chia cho các máy khoẻ (tầng 7, health check theo mã HTTP) |
| **2 EC2 trong Auto Scaling Group** (min = max = 2) | Máy chủ web chạy Apache, PHP và WordPress; máy hỏng sẽ được tự động thay |
| **EFS** | Ổ đĩa mạng dùng chung cho code WordPress, ảnh upload, plugin và theme |
| **RDS MySQL** | Lưu bài viết, user, bình luận; không public ra Internet |
| **Security Groups** | Tường lửa dạng chuỗi (xem bên dưới) |
| **Secrets Manager** | Tự sinh mật khẩu database và admin, không ghi mật khẩu trong code |
| **IAM Role + SSM** | EC2 chỉ được đọc đúng 2 secret; quản trị qua Session Manager, không mở SSH |

### Security groups

| Security group | Cho phép vào | Từ nguồn |
|---|---|---|
| Load Balancer | TCP 80 | Internet (`0.0.0.0/0`) |
| Web server | TCP 80 | Security group của Load Balancer |
| Database | TCP 3306 | Security group của web server |
| EFS | TCP 2049 | Security group của web server |

Nguồn là security group chứ không phải địa chỉ IP, nên máy mới do Auto Scaling tạo ra (IP khác) vẫn tự động được phép kết nối.

## EC2 tự cài đặt những gì (UserData)

Khi khởi động, mỗi máy EC2 tự chạy script:

1. Cài **Apache**, **PHP** (và các extension cần cho WordPress), `amazon-efs-utils`.
2. **Mount EFS** vào `/var/www/html` (có mã hoá TLS).
3. Cài **WP-CLI**, lấy mật khẩu từ Secrets Manager.
4. **Tải WordPress bản mới nhất, tạo `wp-config.php` kết nối RDS, cài đặt WordPress.** Dùng khoá `flock` trên EFS để chỉ một máy cài, máy còn lại bỏ qua.
5. **Khởi động Apache**, tự gọi thử trang web, rồi gửi tín hiệu thành công (`cfn-signal`) về CloudFormation.

Nhờ `CreationPolicy`, stack chỉ báo hoàn thành khi **cả 2 máy đã cài xong WordPress**. Khi lệnh kết thúc, trang web dùng được ngay.

## Yêu cầu

- Tài khoản AWS và [AWS CLI v2](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) đã đăng nhập (`aws login` hoặc `aws configure`).
- Kiểm tra đăng nhập: `aws sts get-caller-identity`.

Các ví dụ dưới đây dùng Region `ap-southeast-2`; đổi sang Region của bạn nếu khác.

## Triển khai (một câu lệnh)

```bash
aws cloudformation deploy \
  --stack-name wordpress \
  --template-file wordpress.yaml \
  --capabilities CAPABILITY_IAM \
  --region ap-southeast-2
```

> PowerShell: viết tất cả trên một dòng (bỏ các dấu `\`).

Lệnh chạy khoảng **10–12 phút**, phần lớn thời gian là chờ tạo RDS. Khi xong sẽ thấy:

```
Successfully created/updated stack - wordpress
```

`CAPABILITY_IAM` là để xác nhận cho phép CloudFormation tạo IAM role cho EC2.

### Tham số (tuỳ chọn)

| Tham số | Mặc định | Ý nghĩa |
|---|---|---|
| `BlogTitle` | `Lab01 WordPress` | Tên trang |
| `AdminUser` | `wpadmin` | Tài khoản admin WordPress |
| `AdminEmail` | `admin@example.com` | Email admin |
| `InstanceType` | `t3.micro` | Loại máy EC2 |

Ví dụ đổi tham số: thêm `--parameter-overrides BlogTitle="My Blog" InstanceType=t3.small`.

## Truy cập WordPress

**1. Lấy địa chỉ trang web:**

```bash
aws cloudformation describe-stacks --stack-name wordpress --region ap-southeast-2 \
  --query "Stacks[0].Outputs" --output table
```

- `URL`: trang web
- `AdminURL`: trang đăng nhập (`/wp-admin/`)
- `AdminPasswordSecret`: ARN của secret chứa mật khẩu admin

**2. Lấy mật khẩu admin:**

```bash
aws secretsmanager get-secret-value --region ap-southeast-2 \
  --secret-id <giá trị AdminPasswordSecret> \
  --query SecretString --output text
```

Đăng nhập tại `AdminURL` với tài khoản `wpadmin` và mật khẩu vừa lấy.

## Kiểm tra tính chịu lỗi

1. EC2 Console → chọn 1 máy `wordpress-web` → **Stop**.
2. Sau khoảng 30 giây (2 lần health check thất bại), Load Balancer loại máy đó; tải lại trang web vẫn chạy bình thường.
3. Vài phút sau, Auto Scaling Group tự tạo máy mới thay thế. Máy mới mount EFS và kết nối RDS nên không mất dữ liệu.

## Xem dữ liệu trên RDS và EFS

RDS và EFS đều private, nên phải vào EC2 qua **Session Manager** (EC2 Console → chọn máy → **Connect** → **Session Manager**):

```bash
sudo -i
cd /var/www/html
ls wp-content/uploads          # file trên EFS
wp post list --allow-root      # bài viết trong RDS
wp user list --allow-root      # user trong RDS
```

## Xoá toàn bộ hệ thống

```bash
aws cloudformation delete-stack --stack-name wordpress --region ap-southeast-2
aws cloudformation wait stack-delete-complete --stack-name wordpress --region ap-southeast-2
```

Việc xoá mất khoảng 5–10 phút. RDS và EFS được đặt `DeletionPolicy: Delete`, nên **toàn bộ bài viết, ảnh và database sẽ bị xoá vĩnh viễn**.

## Chi phí

Khoảng **0,05–0,06 USD/giờ** khi chạy (2 × t3.micro, db.t4g.micro, ALB, EFS, Secrets Manager). Nên xoá stack khi không dùng.

## Hạn chế và hướng cải tiến

- **HTTPS**: cần tên miền và chứng chỉ ACM gắn vào ALB, hoặc đặt CloudFront phía trước.
- **RDS Multi-AZ**: hiện chạy một zone để tiết kiệm; bật Multi-AZ để database cũng chịu lỗi.
- **Subnet private** cho EC2 (kèm NAT Gateway hoặc VPC endpoint).
- **Auto Scaling theo tải** (ví dụ theo CPU) thay vì cố định 2 máy.
