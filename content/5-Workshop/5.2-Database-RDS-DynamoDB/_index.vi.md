```markdown
---
title: "Database Setup (RDS & DynamoDB)"
date: 2026-07-28
weight: 4
chapter: false
pre: " <b> 5.4 </b> "
---

# Thiết lập Cơ sở dữ liệu (Amazon RDS & DynamoDB)

Trong kiến trúc của HCMUT Cinema, việc lưu trữ dữ liệu được chia thành 2 kho chuyên biệt để tối ưu hiệu suất:
1. **Amazon RDS (PostgreSQL):** Lưu trữ dữ liệu quan hệ cần tính nhất quán cao (tuân thủ ACID), như thông tin Khách hàng, Phim, Rạp chiếu và Vé đã thanh toán.
2. **Amazon DynamoDB:** Cơ sở dữ liệu NoSQL tốc độ cực cao, được sử dụng riêng cho tính năng “Khóa ghế” (Seat Locking), với thời gian hết hạn tự động (TTL) sau 5 phút.

---

## Phần 1: Triển khai Amazon RDS (PostgreSQL)

![RDS Diagram](diagram_rds.png)

### Tạo Database Instance

**Bước 1:** Vào **AWS Console**, tìm kiếm **RDS**, sau đó nhấn nút **Create database**.

![Bước 1](5.2.1.png)

**Bước 2:** Chọn **Standard create** làm phương thức tạo database. Tại phần Engine options, chọn **PostgreSQL**.

![Bước 2](5.2.2.png)

**Bước 3:** Cuộn xuống phần **Templates** và chọn **Free tier** hoặc **Sandbox** để tối ưu chi phí dự án.

![Bước 3](5.2.3.jpg)

**Bước 4:** Tại phần **Settings**, cấu hình các thông tin sau:
- DB instance identifier: `hcmut-cinema-db`
- Master username: `postgres`
- Master password: Đặt mật khẩu quản trị của bạn.

![Bước 4](5.2.4.jpg)

**Bước 5:** Tại phần **Connectivity**, đặt **Public access** thành **Yes**. Việc này cho phép cả máy local và server EC2 có thể kết nối trực tiếp đến database.

![Bước 5](5.2.5.png)

**Bước 6:** Cuộn xuống cuối trang và nhấn **Create database**. Đợi khoảng 5–10 phút để AWS cấp phát tài nguyên. Khi trạng thái hiển thị *Available*, database đã sẵn sàng!

![Bước 6](5.2.6.jpg)

### Nạp dữ liệu mẫu (Seeding the Database)

**Bước 7:** Mở Terminal trên máy local, di chuyển vào thư mục `backend` và chạy script `node import_db.js`. Script này sẽ tự động kết nối đến RDS, tạo toàn bộ các bảng (Movies, Theaters, Tickets...) và chèn dữ liệu mẫu.

```bash
cd backend
node import_db.js
```
![Bước 7](5.2.7.jpg)

---

## Phần 2: Triển khai Amazon DynamoDB (NoSQL)

Hệ thống đặt vé cần cơ chế giữ ghế (Lock) trong 5 phút trong lúc người dùng hoàn tất thanh toán. DynamoDB với tính năng **Time-To-Live (TTL)** là giải pháp hoàn hảo — cho phép hệ thống tự động dọn dẹp các khóa ghế đã hết hạn mà không cần viết bất kỳ vòng lặp kiểm tra nào gây tải cho server.

![DynamoDB Diagram](diagram_dynamo.png)

### Tạo bảng trạng thái ghế (Seat Status Table)

**Bước 1:** Vào dịch vụ **DynamoDB** trên AWS Console và nhấn **Create table**.

![Bước 1](5.2.8.png)

**Bước 2:** Trong ô **Table name**, nhập chính xác `HCMUTCinema_SeatLocks` — tên được định nghĩa trong cấu hình Backend.

![Bước 2](5.2.9.jpg)

**Bước 3:** Trong ô **Partition key**, nhập `LockID` và chọn kiểu dữ liệu **String**. Cuộn xuống cuối trang và nhấn **Create table**.

![Bước 3](5.2.10.jpg)

![Created](5.2.11.jpg)

### Bật tính năng tự động giải phóng ghế (TTL)

**Bước 4:** Sau khi bảng được tạo, nhấn vào tên bảng. Chuyển sang tab **Additional settings**, cuộn xuống phần **Time to Live (TTL)** và nhấn Enable.
Đặt thuộc tính TTL là `ExpirationTime`. Từ thời điểm này, bất kỳ khóa ghế nào được đưa vào DynamoDB sẽ tự động bị AWS xóa sau đúng 5 phút, giải phóng ghế cho khách hàng khác!

![Bước 4](5.2.12.jpg)

Hạ tầng lưu trữ dữ liệu của chúng ta giờ đây đã được triển khai hoàn chỉnh!
```