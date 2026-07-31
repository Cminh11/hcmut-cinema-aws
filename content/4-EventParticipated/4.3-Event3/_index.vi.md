---
title: "Event 3"
date: 2026-07-25
weight: 1
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch Meetup / Community Day – 25/07/2026

## Mục đích sự kiện

Buổi meetup tập trung vào chia sẻ hành trình và sản phẩm từ các team tham gia hackathon / Agentic AI Build Week (AABW). Các nhóm trình bày cách họ chọn bài toán, xây MVP trong thời gian ngắn, và những bài học thực tế khi làm việc dưới áp lực.

Mục tiêu chính:
- Học cách tiếp cận một hackathon từ ý tưởng đến demo
- Thấy cách các team kết hợp AI + AWS vào bài toán thực tế
- Rút kinh nghiệm về teamwork, scope và chuẩn bị

---

## Nội dung nổi bật theo từng team

### 1. Team 3KA – Hackathon Journey & S.H.E.P.H.E.R.D

Team chia sẻ hành trình 24 giờ: từ đăng ký, xây dựng dưới áp lực, demo, đến bài học sau cùng.

**Dự án:** S.H.E.P.H.E.R.D  
Smart Human-flow Evaluation, Prediction, Hazard Detection, Response, and Dispatch

**Bài toán:** Nhân viên sự kiện phải giám sát lối vào, hàng chờ và mật độ đám đông ở nhiều khu vực cùng lúc. Giám sát thủ công chậm, khó scale và dễ bỏ sót sự cố.

**Hướng giải pháp:**
- Phân tích camera realtime
- Phát hiện / theo dõi người (YOLO + ByteTrack)
- Ước lượng mật độ và hàng chờ
- Cảnh báo sớm tắc nghẽn
- Dashboard theo dõi + Agentic AI hỗ trợ vận hành

**Tech chính:** YOLO, ByteTrack, Amazon SageMaker, Amazon Bedrock AgentCore, React dashboard

**Bài học team rút ra:**
- Showing up đã là một nửa trận chiến
- Việc nhỏ hoàn thành tốt hơn ý tưởng lớn nhưng dang dở
- Con người gặp được quan trọng không kém giải thưởng

### 2. Team Signal Scout

**Bài toán:** Phát hiện sớm tín hiệu thay đổi chiến lược của doanh nghiệp từ nhiều nguồn rời rạc.

**Giá trị mang lại:**
- Kết nối các tín hiệu rời thành một câu chuyện rõ ràng
- Mọi kết luận đều có evidence
- Hỗ trợ quyết định Maintain / Adapt / Accelerate

**Đối tượng sử dụng:** corporate strategy, risk management, competitive intelligence

**Điểm đáng chú ý:** team có tính cost khá chi tiết (Bedrock, AgentCore, Amplify, DynamoDB…) và còn đề xuất kiến trúc tiết kiệm hơn.

### 3. Team Plan V – SA Professional Native App

**Bài toán:** Solution Architect thường bị ép timeline khi khách yêu cầu thiết kế hệ thống AI rất gấp (requirement → architecture → diagram → cost estimate).

**Giải pháp:** AI Native App hỗ trợ SA:
- Phân tích requirement bằng ngôn ngữ tự nhiên
- Draft kiến trúc cấp cao
- Sinh diagram (Draw.io / AWS icons)
- Ước lượng chi phí AWS (ap-southeast-1)
- Chat sidebar để chỉnh sửa theo từng project

**Impact:**
- Trước: đọc BRD thủ công, bắt đầu từ trang trắng, đoán cost theo kinh nghiệm
- Sau: upload + chat → có catalogue requirement nhanh, có draft để phản ứng, có cost estimate kèm kiến trúc

### 4. Team OneTeam – KFC Bot Agent

Team chia sẻ project đoạt giải hackathon AABW: multi-channel conversational ordering agent.

**Bài toán:** Đặt món qua chat không đơn giản. AI phải hiểu món, số lượng, biến thể, voucher, trạng thái giỏ hàng. Sai sót có thể thành thiệt hại tiền thật. Case McDonald’s dừng AI drive-thru là ví dụ thực tế.

**Sản phẩm:** KFC Bot Agent  
Đặt món ngay trong chat (Zalo / Messenger…), không cần chuyển app, không tạo tài khoản mới.

**Cách hoạt động (Agent, không chỉ chatbot):**
1. Hiểu intent đặt món
2. Lên plan các bước
3. Gọi tool / dữ liệu nghiệp vụ
4. Cập nhật giỏ hàng + khuyến mãi
5. Xác minh lại trước khi confirm

**Một số số liệu team nêu:**
- ~$0.006 / order
- Infra khoảng $88/tháng (Bedrock chiếm phần lớn)
- Latency end-to-end khoảng 3–5 giây

---

## Những gì học được

1. **Hackathon là nơi luyện scope và teamwork**  
   Không cần ý tưởng quá lớn. Một tính năng hoàn chỉnh và demo được thường hiệu quả hơn.

2. **Agentic AI đang được áp dụng vào bài toán thật**  
   Từ giám sát đám đông, phân tích tín hiệu doanh nghiệp, hỗ trợ Solution Architect, đến đặt món đa kênh.

3. **Chuẩn bị trước quan trọng**  
   Goal rõ, role rõ, toolkit sẵn, demo plan sẵn giúp giảm hỗn loạn trong 24 giờ.

4. **Cost và architecture cần nghĩ sớm**  
   Một số team đã tính cost và tối ưu kiến trúc ngay từ giai đoạn prototype.

---

## Ứng dụng vào bản thân

- Khi làm project nhóm: chốt “definition of done” sớm, chia role rõ.
- Ưu tiên demo được luồng chính trước khi thêm tính năng phụ.
- Nếu dùng AI/AWS: theo dõi cost và latency từ sớm, không để đến lúc gần demo mới đo.
- Học cách kể chuyện sản phẩm trong 3 phút: problem → solution → demo → impact.

---

## Cảm nhận chung

Buổi chia sẻ khá gần với sinh viên vì các team nói thật về áp lực, lỗi sai, thiếu ngủ và những tình huống dở khóc dở cười trong hackathon. Đồng thời cũng cho thấy cách AI + AWS được dùng để giải quyết bài toán cụ thể, không chỉ dừng ở demo công nghệ.

## Hình ảnh sự kiện

![ảnh sự kiện](4c2ecdd0-367b-426a-bd6f-b8e7db23d3f4.jpg) 
![ảnh sự kiện](8e2167de-8e4e-485d-b1c8-4bd0e8b5ba2e.jpg) 
![ảnh sự kiện](65bc9c7b-808f-4d80-a084-d6ca5800788f.jpg) 
![ảnh sự kiện](a4cd0a2d-a6d4-4bc6-9498-a7a118407900.jpg) 
![ảnh sự kiện](eeffc3d4-25ef-4abd-bb85-64a8fa4bc537.jpg)