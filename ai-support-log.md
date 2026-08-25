# AI Support Log — Track 1, Day 23

## 1. Thông tin học viên

- **Mã học viên (MHV):** `2A202601381`
- **Họ và tên:** `Lê Thị Thuý`
- **Dự án:** VLearn AI Review Hub

---

## 2. Nhật ký tương tác và hỗ trợ của AI

### 2.1. AI đã hỗ trợ gì?
- Hỗ trợ xây dựng khung cấu trúc chuẩn cho **Metrics Pack** từ phần 00 đến 07 theo đúng phương pháp luận Product Management.
- Gợi ý các tiêu chí tự kiểm tra (5 criteria) cho Core Action và phân tích bản chất hành vi người dùng (Action Nature).
- Đề xuất mô hình hệ thống chỉ số phân lớp: Activation, Engagement, North Star Metric (NSM), Leading Indicator và Counter Metric.
- Hỗ trợ định nghĩa Retention theo 6 thành phần tiêu chuẩn và phác thảo 2 vòng lặp sản phẩm (Retention Loop & Growth Loop).
- Xây dựng bảng Data Tracking Schema với các tham số payload và Acceptance Criteria cụ thể.

### 2.2. Điểm AI còn sai, hời hợt hoặc thiên kiến
- **Thiên kiến về Core Action ban đầu:** AI ban đầu đề xuất Core Action là "Tạo Highlight / Ghi chú mới" (`note_highlight_created`) hoặc "Xem bản tóm tắt AI" (`summary_viewed`). Đây là các hành động mang tính đầu vào thụ động (passive input) hoặc vanity metric, không chứng minh được người học đã thực sự tiếp nhận và củng cố kiến thức.
- **Thiên kiến về Cadence (Tần suất):** AI ban đầu mặc định chọn nhịp hàng ngày (Daily Cadence - DAU), chưa xét đến đặc thù học tập theo module/khóa học của người học online (học và làm bài tập theo chu kỳ tuần).
- **Thiếu Counter Metric chặt chẽ:** Ban đầu AI chỉ tập trung vào các chỉ số tăng trưởng (growth metrics) mà bỏ quên rủi ro về chất lượng gợi ý của AI (AI Hallucination / Distortion) và tỷ lệ bỏ ngang phiên ôn tập (review drop-off rate).

### 2.3. Tôi đã tự kiểm tra, phản biện và sửa đổi thế nào?
- **Định nghĩa lại Core Action:** Chuyển đổi sang hành vi **"Hoàn thành 1 phiên ôn tập có kiểm chứng" (`review_session_completed`)**, đòi hỏi người học phải chủ động đối chiếu nguồn (source context) và xác nhận kiến thức đã ôn tập.
- **Điều chỉnh Cadence thành Weekly:** Căn cứ trên dữ liệu phỏng vấn người dùng thực tế từ Day 17 và feedback prototype từ Day 18, người học thường dồn lịch ôn tập trước deadline bài tập cuối tuần (Weekly cycle: 7 ngày).
- **Bổ sung Counter Metrics bảo vệ người dùng:** Thêm chỉ số đo lường tỷ lệ người dùng gạch bỏ/sửa đổi gợi ý của AI (`ai_suggestion_rejection_rate`) và thời gian phản hồi hệ thống (`latency < 1.5s`) nhằm đảm bảo quyền kiểm soát tối cao của người dùng đối với tri thức cá nhân.
- **Siết chặt Acceptance Criteria cho Telemetry:** Đặt ra quy tắc chặn fake tracking (chỉ tính phiên review hoàn thành nếu thời gian tương tác `> 10 giây` và số lượng điểm kiến thức xác nhận `>= 1`).
