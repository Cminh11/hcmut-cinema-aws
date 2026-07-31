```markdown
---
title: "Backend Deployment (EC2 & SES)"
date: 2026-07-28
weight: 2
chapter: false
pre: " <b> 5.2 </b> "
---

# Triển khai Backend API & Dịch vụ Email (EC2 & SES)

Trong phần này, chúng ta sẽ thực hiện 2 nhiệm vụ chính:
1. Khởi tạo, cấu hình firewall và triển khai source code Node.js lên máy ảo Amazon EC2.
2. Cấu hình Amazon SES (Simple Email Service) để hệ thống có thể tự động gửi mã OTP xác thực và vé điện tử qua email.

---

## Phần 1: Triển khai Server Amazon EC2

Amazon EC2 đóng vai trò là trái tim của hệ thống Backend, cung cấp sức mạnh tính toán để xử lý các logic nghiệp vụ phức tạp như tìm kiếm ghế, tính giá vé và duy trì kết nối WebSocket thời gian thực (Socket.IO).

![EC2 Diagram](diagram_ec2.png)

### Khởi tạo máy ảo (Instance)

**Bước 1:** Từ trang chủ **AWS Console**, tìm kiếm dịch vụ **EC2**. Trên bảng điều khiển EC2, nhấn nút màu cam **Launch instance**.

![Bước 1](5.4.1.png)

**Bước 2:** Nhập tên cho server (ví dụ: `HCMUT-Cinema-Backend-Server`). Tại phần **Application and OS Images**, chọn **Ubuntu**, sau đó chọn **Ubuntu Server 24.04 LTS**.

![Bước 2](5.4.2.jpg)

**Bước 3:** Cuộn xuống phần **Instance type** và giữ nguyên mặc định `t2.micro`. Tại phần **Key pair (login)**, tạo một key pair mới hoặc chọn key `.pem` đã có sẵn. File `.pem` này chính là “chìa khóa” duy nhất cho phép bạn SSH vào server sau này.

![Bước 3](5.4.3.jpg)

**Bước 4:** Tại phần **Network settings**, nhấn **Edit**. Bạn cần mở thêm các cổng để Backend hoạt động:
* Giữ nguyên rule mặc định: **SSH (Port 22)** để cho phép truy cập server.
* Nhấn *Add security group rule*, đặt Type là **Custom TCP**, Port là **3000** (cổng mà Node.js lắng nghe), và Source type là **Anywhere (0.0.0.0/0)** để Frontend có thể gọi đến API.

![Bước 4](5.4.4.jpg)

**Bước 5:** Kiểm tra lại toàn bộ cấu hình ở bảng Summary bên phải. Sau khi xác nhận, nhấn **Launch instance**. Đợi khoảng 1 phút để trạng thái instance chuyển sang *Running*.

![Bước 5](5.4.5.jpg)

### Triển khai Source Code và khởi chạy Node.js

**Bước 6:** Mở Terminal (PowerShell hoặc Git Bash) trên máy local. Sử dụng lệnh `scp` (Secure Copy Protocol) để sao chép source code Backend lên server EC2 (thay IP bằng địa chỉ IP thực tế của EC2):

```bash
scp -i hcmutkey.pem -o StrictHostKeyChecking=no -r backend/routes backend/config backend/server.js backend/package.json backend/.env ubuntu@<EC2_IP>:/home/ubuntu/backend/
```

![Terminal screenshot of SCP file upload](5.4.6jpgg)

**Bước 7:** Sử dụng lệnh `ssh` để đăng nhập trực tiếp vào server EC2:

```bash
ssh -i hcmutkey.pem -o StrictHostKeyChecking=no ubuntu@<EC2_IP>
```

![Terminal screenshot of SSH connection](5.4.7.jpg)

**Bước 8:** Từ bên trong server EC2, cài đặt **Node.js**, **npm** và **PM2**, sau đó khởi chạy Backend.

Đầu tiên, cập nhật hệ thống và cài đặt Node.js (đã bao gồm npm):

```bash
sudo apt update
sudo apt install -y curl
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```

Tiếp theo, cài đặt PM2 toàn cục:

```bash
sudo npm install -g pm2
```

Sau đó vào thư mục backend, cài đặt các dependency và khởi chạy ứng dụng:

```bash
cd /home/ubuntu/backend
npm install
pm2 start server.js --name "hcmut-cinema"
```

![Terminal screenshot of PM2 startup](5.4.8.jpg)

Hệ thống Backend API giờ đây đã chính thức hoạt động trên Cloud!

---

## Phần 2: Cấu hình Amazon SES (Simple Email Service)

Amazon SES được lựa chọn nhờ khả năng gửi email số lượng lớn một cách ổn định, chi phí cực thấp và tích hợp mượt mà với Node.js thông qua thư viện `aws-sdk`.

Vì tài khoản AWS sinh viên đang ở chế độ Sandbox, chúng ta phải xác minh trước bất kỳ địa chỉ email nào muốn dùng để gửi và nhận thư. Thực hiện theo các bước sau:

**Bước 1:** Vào **AWS Console**, tìm kiếm **Amazon SES**. Ở menu bên trái, chọn **Identities**, sau đó nhấn nút màu cam **Create identity**.

![Bước 1](5.5.1.png)

**Bước 2:** Đặt **Identity type** là **Email address**. Nhập địa chỉ email cá nhân của bạn vào ô **Email address**. Cuộn xuống cuối trang và nhấn **Create identity**.

![Bước 2](5.5.2.jpg)

**Bước 3:** Trạng thái email ban đầu sẽ hiển thị *Unverified*. AWS đã tự động gửi một email xác minh đến hộp thư của bạn. Mở email có tiêu đề "Amazon Web Services – Email Address Verification Request...", mở ra và nhấn vào đường link xác nhận. Quay lại trang SES và làm mới (F5) — trạng thái sẽ chuyển sang màu xanh lá **Verified**.

Từ thời điểm này, Backend Node.js đã có đầy đủ quyền sử dụng identity email này để gửi vé cho khách hàng!

![Bước 3](5.5.3.jpg)
```