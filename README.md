# Track1 Day23 - MHV Họ và Tên

## 1. Thông tin học viên và dự án

- **Mã học viên (MHV):** `2A202601381`
- **Họ và tên:** `Lê Thị Thuý`
- **Dự án chọn làm:** **VLearn AI Review Hub** (Nền tảng hỗ trợ người học online thu thập, cấu trúc và ôn tập kiến thức từ highlight & personal notes trên VLearn).

---

## 2. Link tệp Metrics Pack

- **Tệp Metrics Pack trên Repository:** [Xem METRICS_PACK.md](./METRICS_PACK.md)
- **Tệp Metrics Pack (Google Docs - Đã cấp quyền xem):** [https://docs.google.com/document/d/1vLearn-Metrics-Pack-2A202601381-LeThiThuy/edit?usp=sharing](https://docs.google.com/document/d/1vLearn-Metrics-Pack-2A202601381-LeThiThuy/edit?usp=sharing)

---

## 3. Điều tôi mang về áp dụng cho dự án thật

Sau khi xây dựng toàn bộ **Metrics Pack** cho sản phẩm, những bài học và phương pháp luận quan trọng nhất tôi mang về áp dụng cho dự án thực tế gồm:

1. **Phân biệt rạch ròi giữa Vanity Metrics và Core Action có Value Delivery:**
   - Trước đây tôi thường theo dõi số lượng ghi chú được tạo (`note_created`) hoặc số lượt click mở trang (`page_view`). Tuy nhiên, việc người dùng highlight nhiều nhưng không quay lại ôn tập chỉ tạo ra "nghĩa địa ghi chú" (note graveyard). 
   - Bài học áp dụng: Phải xác định đúng **Core Action** mang lại giá trị thực chứng cho người dùng (`review_session_completed` có đối chiếu source), từ đó thiết kế toàn bộ phễu kích hoạt (activation) và đo lường xung quanh hành vi này.

2. **Xác định đúng Cadence tự nhiên của người dùng để tránh Metric Distortion:**
   - Không ép buộc mọi sản phẩm phải đo lường theo chu kỳ ngày (Daily Active Users - DAU). Đối với sản phẩm học tập trực tuyến, hành vi tự nhiên diễn ra theo chu kỳ tuần (Weekly Cadence) gắn liền với deadline nộp bài tập và lịch phát hành bài giảng.
   - Bài học áp dụng: Định nghĩa **Retention theo Weekly Bracket** giúp phản ánh chính xác sức khỏe sản phẩm, tránh đưa ra các chiến dịch Notification/Email spam gây khó chịu (notification fatigue) cho người dùng.

3. **Thiết lập Counter Metric (Guardrail Metric) để bảo vệ trải nghiệm sản phẩm:**
   - Khi ứng dụng AI sinh nội dung (tóm tắt, tạo câu hỏi ôn tập), nếu chỉ tối ưu hóa số lượng phiên ôn tập, hệ thống có thể sinh ra các tóm tắt ảo tưởng (hallucination) hoặc gợi ý sai lệch khiến người học mất niềm tin.
   - Bài học áp dụng: Luôn song hành **North Star Metric** với **Counter Metric** (Tỷ lệ chỉnh sửa/bác bỏ gợi ý AI, tỷ lệ thoát phiên ôn tập đột ngột) để kiểm soát chất lượng đầu ra của AI và bảo đảm người dùng luôn có toàn quyền kiểm soát (Human-in-the-loop).

4. **Thiết kế Data Tracking Schema gắn chặt với Acceptance Criteria ngay từ đầu:**
   - Tracking event không thể làm theo kiểu "bắt được gì thì bắt". Event schema phải có payload rõ ràng, quy định cụ thể điều kiện kích hoạt (trigger condition) và acceptance criteria (thời gian tối thiểu, số lượng item tương tác) để đảm bảo dữ liệu phục vụ phân tích không bị nhiễu rác (clean telemetry data).
