```markdown
---
title: "Frontend Deployment (Amazon S3)"
date: 2026-07-28
weight: 3
chapter: false
pre: " <b> 5.3 </b> "
---

# Triển khai Giao diện Web lên Amazon S3

Trong phần thực hành này, chúng ta sẽ đẩy toàn bộ source code giao diện tĩnh (HTML, CSS, JS) của **HCMUT Cinema** lên đám mây thông qua dịch vụ **Amazon S3**.

Amazon S3 có một tính năng mạnh mẽ gọi là **Static Website Hosting**, cho phép biến một bucket lưu trữ thông thường thành một web server tĩnh với chi phí cực kỳ thấp và khả năng mở rộng gần như vô hạn — mà không cần phải cấu hình bất kỳ máy chủ nào.

Dưới đây là sơ đồ luồng hoạt động của Frontend tĩnh được host trên S3:

![S3 Frontend Diagram](diagram_s3.png)

---

### Các bước thực hiện chi tiết

**Bước 1:** Truy cập vào Amazon S3 Console. Tại giao diện chính, nhấn vào nút **Create bucket**.

![Bước 1](5.3.1.png)

**Bước 2:** Nhập tên cho bucket của bạn. Lưu ý rằng tên bucket phải là **duy nhất trên toàn bộ AWS**. Bạn có thể chọn bất kỳ region nào, nhưng trong trường hợp này chúng ta sử dụng `us-east-1` để đảm bảo tính nhất quán.

![Bước 2](5.3.2.jpg)

**Bước 3:** Tại phần **Block Public Access settings for this bucket**, hãy **bỏ tick** tùy chọn "Block all public access". Việc này cho phép bất kỳ ai trên Internet đều có thể truy cập và xem website của bạn. Sau đó tick vào ô "I acknowledge that the current settings might result in this bucket and the objects within becoming public." để xác nhận bạn đã hiểu rõ ý nghĩa của thao tác này.

![Bước 3](5.3.3.jpg)

**Bước 4:** Cuộn xuống cuối trang và nhấn **Create bucket** để hoàn tất việc tạo bucket.

![Bước 4](5.3.4.jpg)

**Bước 5:** Sau khi bucket được tạo, nhấn vào tên bucket. Chuyển sang tab **Properties** và cuộn xuống phần cuối cùng để tìm **Static website hosting**. Nhấn **Edit**.

![Bước 5](5.3.5.jpg)

![Bước 5](5.3.6.jpg)

**Bước 6:** Bật (Enable) tính năng **Static website hosting**. Trong ô **Index document**, nhập `index.html` (đây là trang chủ mặc định sẽ được tải khi người dùng truy cập URL của website). Nhấn Save changes.

![Bước 6](5.3.7.jpg)

**Bước 7:** Chuyển sang tab **Permissions**. Cuộn xuống mục **Bucket policy** và nhấn Edit. Dán đoạn JSON policy cấp quyền `s3:GetObject` cho mọi người (`"Principal": "*"`). Điều này giúp các file code của bạn có thể được đọc công khai dưới dạng trang web. Sau đó nhấn Save changes.

> **Lưu ý:** Thay `YOUR-BUCKET-NAME` bằng tên bucket thực tế của bạn.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
        }
    ]
}
```

![Bước 7](5.3.8.jpg)

**Bước 8:** Cuối cùng, quay lại tab **Objects**, nhấn **Upload** và tải lên toàn bộ các file giao diện (HTML, CSS, JS, Images) từ thư mục `s3_frontend`. Sau khi upload xong, quay lại tab Properties, sao chép đường dẫn website endpoint ở phần Static website hosting và dán vào trình duyệt để xem kết quả!

![Bước 8](5.3.9.jpg)

---
> **💡 Mẹo:** Bất cứ khi nào bạn cập nhật source code (ví dụ: thay đổi IP của API trong file `app.js`), chỉ cần upload đè file đó lên tab Objects của S3 Bucket là website sẽ được cập nhật ngay lập tức!

# Thiết lập IAM

Để ứng dụng backend có thể tương tác với các dịch vụ AWS (như upload file lên S3 hoặc sử dụng các tài nguyên AWS khác), chúng ta cần tạo một IAM user và sinh Access Keys.

**Bước 9:** Vào **IAM** Console → nhấn **IAM Users** ở panel bên trái → **Create user**.

![Bước 9](5.3.10.jpg)

![Bước 9](5.3.11.jpg)

**Bước 10:** Nhập tên user (ví dụ: `hcmut-cinema-backend`).  
Chọn **Provide user access to the AWS Management Console** nếu cần, nhưng đối với truy cập theo chương trình chúng ta chủ yếu cần Access Keys. Nhấn **Next**.

![Bước 10](5.3.12.jpg)

**Bước 11:** Ở bước **Set permissions**, chọn **Attach policies directly**.  
Tìm và chọn policy **`AmazonS3FullAccess`** (hoặc một policy tùy chỉnh hạn chế hơn nếu muốn). Nhấn **Next** → **Create user**.

![Bước 11](5.3.13.jpg)

![Bước 11](5.3.14.jpg)

**Bước 12:** Sau khi user được tạo, nhấn vào tên user để mở → chuyển sang tab **Security credentials** → cuộn xuống phần **Access keys** → nhấn **Create access key**.

- Chọn **Application running on an AWS compute service**.
- Tick vào ô xác nhận.
- Nhấn **Next**.
- (Tùy chọn) Thêm description tag nếu cần.
- Nhấn **Create access key**.

![Bước 12](5.3.15.jpg)

**Bước 13:** Sao chép **Access Key ID** và **Secret Access Key**, hoặc tải file .csv về.
Những giá trị này sẽ được sử dụng sau này.

**Lưu ý quan trọng:**
Hãy lưu Secret Access Key ngay lập tức. Bạn sẽ không thể xem lại được nữa.
Tuyệt đối không commit Access Key hoặc Secret Key lên GitHub.

![Bước 13](5.3.16.jpg)
```