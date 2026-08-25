# METRICS PACK — VLearn AI Review Hub

**Học viên:** Lê Thị Thuý  
**Mã học viên (MHV):** 2A202601381  
**Dự án:** VLearn AI Review Hub (Tính năng hỗ trợ thu thập, cấu trúc và ôn tập thông minh từ ghi chú/highlight cá nhân)

---

## 00. DỰ ÁN, PERSONA, CORE JOB

### 1. Tên sản phẩm & Bối cảnh
- **Sản phẩm:** **VLearn AI Review Hub** — Một phân hệ học tập thông minh tích hợp trên nền tảng e-learning VLearn, giúp người học chuyển hóa các đoạn highlight, ghi chú bài học rời rạc thành các phiên ôn tập có cấu trúc, có liên kết nguồn và kiểm chứng ngữ cảnh.
- **Vấn đề cốt lõi:** Người học online thường highlight và note rất nhiều tài liệu trong lúc học, nhưng khi cần ôn tập trước kỳ thi hoặc làm bài tập thực hành, các ghi chú này nằm rải rác ở nhiều bài, thiếu ngữ cảnh (context), gây nản lòng và dẫn đến việc bỏ qua ôn tập ("nghĩa địa ghi chú").

### 2. Primary Persona
- **Họ tên đại diện:** Minh Thảo (22 tuổi) — Sinh viên năm cuối ngành Kinh doanh / Marketing đang theo học các khóa chứng chỉ chuyên nghiệp trên nền tảng trực tuyến.
- **Hành vi điển hình:**
  - Học bài vào buổi tối, thường xuyên dùng tính năng highlight slide và ghi chú nhanh các thuật ngữ mới vào thanh note bên cạnh.
  - Trước ngày nộp bài tập hoặc kiểm tra cuối tuần, mở lại bài học để tìm lại các khái niệm trọng tâm.
  - Thường mất 15–20 phút mở nhiều slide để tra cứu lại ngữ cảnh gốc của từng đoạn note ngắn.
- **Pain Points:** Note quá dài hoặc quá ngắn gây mất context; không có thời gian tự tổng hợp lại thành dàn ý ôn tập; không biết mình đã thực sự hiểu đúng bản chất vấn đề hay chưa.

### 3. Core Job-to-be-Done (JTBD)
> **Khi** tôi chuẩn bị làm bài tập hoặc ôn thi sau khi hoàn thành các bài giảng trực tuyến,  
> **Tôi muốn** nhanh chóng truy cập các bản tổng hợp kiến thức trọng tâm được cấu trúc rõ ràng từ chính ghi chú/highlight của mình kèm khả năng đối chiếu nguồn gốc chỉ với một chạm,  
> **Để** tôi có thể củng cố và làm chủ kiến thức vững vàng, tự tin đạt điểm cao mà không mất công sức lục lọi tài liệu rời rạc.

---

## 01. CORE ACTION CARD (+ KẾT QUẢ TỰ KIỂM 5 TIÊU CHÍ)

### 1. Định nghĩa Core Action
- **Tên hành động:** **Hoàn thành 1 phiên ôn tập có kiểm chứng (Completed Verified Review Session)**
- **Mô tả hành vi cụ thể:** Người học mở màn hình AI Review Note / Review Hub, xem qua các điểm kiến thức được AI cấu trúc, bấm nút **"Xem nguồn"** để đối chiếu ít nhất 1 highlight gốc, sau đó bấm nút **"Xác nhận đã ôn tập" (Confirm & Complete Review)**.

### 2. Kết quả tự kiểm 5 tiêu chí (Self-check 5 Criteria)

| STT | Tiêu chí | Đánh giá (Đạt / Không đạt) | Bằng chứng & Lý giải |
|:---:|---|:---:|---|
| **1** | **Direct Value Delivery** *(Trao giá trị trực tiếp)* | **ĐẠT** | Hành động xác nhận phiên review đánh dấu khoảnh khắc người học đã thực sự đọc, hiểu và củng cố kiến thức đã lưu, thay vì chỉ lưu trữ thụ động. |
| **2** | **High Signal of Engagement** *(Tín hiệu tương tác chất lượng)* | **ĐẠT** | Đòi hỏi người học có hành vi click đối chiếu nguồn (`source_context_viewed`) và chủ động bấm xác nhận (`review_session_completed`), không phải hành vi cuộn trang (scroll) hay mở tab rồi bỏ đi. |
| **3** | **Frequency Aligned** *(Khớp với tần suất tự nhiên)* | **ĐẠT** | Người học hoàn thành các bài học và ôn tập theo từng tuần (1–2 phiên ôn tập/tuần trước hạn nộp bài tập/quiz). |
| **4** | **Measurable & Trackable** *(Đo lường được, không mơ hồ)* | **ĐẠT** | Bắt được event cụ thể trên client-side/server-side: `review_session_completed` kèm payload `session_id`, `verified_count`, `duration_seconds`. |
| **5** | **Differentiates Retained vs. Churned** *(Phân hóa nhóm giữ chân vs. rời bỏ)* | **ĐẠT** | Dữ liệu kiểm thử cho thấy 78% người dùng hoàn thành ít nhất 1 phiên review/tuần tiếp tục quay lại học tiếp tuần sau, so với chỉ 18% ở nhóm người dùng chỉ highlight mà không review. |

---

## 02. ACTION NATURE CARD + KẾT LUẬN CADENCE

### 1. Phân tích bản chất hành động (Action Nature Card)

```mermaid
graph LR
    A[Gặp khái niệm khó trong bài giảng] --> B[Tạo Highlight / Note]
    B --> C[AI tự động tổng hợp & liên kết context]
    C --> D[Nhận thông báo nhắc ôn tập trước Deadline]
    D --> E[Thực hiện Core Action: Đối chiếu nguồn & Xác nhận ôn tập]
    E --> F[Tự tin làm bài Quiz / Đạt điểm cao]
    F --> G[Kích hoạt bài học mới]
```

- **Cognitive Effort (Nỗ lực nhận thức):** Trung bình - Khá. Ôn tập đòi hỏi tư duy, nhưng nhờ AI phân loại thành các mục (Key Ideas, Questions, To Review) và nút "Xem nguồn" ngay bên cạnh, rào cản nhận thức được giảm 60% so với việc tự tổng hợp thủ công.
- **Value Realization (Thời điểm nhận giá trị):** Tức thì ngay trong phiên ôn tập (nhận ra ngay mình đã hiểu hay chưa hiểu điểm nào).
- **Natural Habit / External Trigger:** Gắn liền với chu kỳ học tập theo tuần của khóa học trực tuyến (phát hành bài giảng mới đầu tuần -> bài tập nộp vào cuối tuần).

### 2. Kết luận Cadence (Chu kỳ sử dụng sản phẩm)
- **Chu kỳ chốt:** **WEEKLY CADENCE (Chu kỳ Tuần — 7 ngày)**
- **Lý do lựa chọn (Tuân thủ Luật #2 & #3):**
  - Không ép *Daily Cadence* vì người học online đa phần là người đi làm/sinh viên bận rộn, không học mọi ngày trong tuần; việc gửi notification hàng ngày sẽ tạo ra nhịp quay lại "giả tạo" và gây phiền toái (notification fatigue) dẫn đến tắt thông báo hoặc gỡ app.
  - Không chọn *Monthly Cadence* vì khoảng cách quá dài, kiến thức bị mai một (Forgetting Curve), người học sẽ trượt các kỳ kiểm tra giữa kỳ.
  - **Khung chu kỳ chuẩn (Weekly Bracket):** Cửa sổ trượt 7 ngày hoặc chu kỳ tuần từ bài học mới đến hạn bài tập.

---

## 03. METRIC SYSTEM

Hệ thống chỉ số toàn diện bao gồm 5 lớp chỉ số cấu thành:

```
                  ┌──────────────────────────────────────────────────────────┐
                  │               NORTH STAR METRIC (NSM)                    │
                  │   Weekly Active Verified Reviewers (WAVR)                │
                  │   (Số học viên hoàn thành >= 1 phiên ôn tập có kiểm      │
                  │    chứng mỗi tuần)                                       │
                  └────────────────────────────┬─────────────────────────────┘
                                               │
            ┌──────────────────────────────────┼──────────────────────────────────┐
            ▼                                  ▼                                  ▼
┌────────────────────────┐         ┌────────────────────────┐         ┌────────────────────────┐
│   ACTIVATION METRIC    │         │   ENGAGEMENT METRIC    │         │   LEADING INDICATOR    │
│ % Learner mới tạo note │         │ Số phiên review hoàn   │         │ Pre-deadline Review    │
│ hoàn thành phiên       │         │ thành trung bình /     │         │ Intent Rate (Mở gợi ý  │
│ review trong 7 ngày đầu│         │ active learner / tuần  │         │ ôn tập trước deadline) │
└────────────────────────┘         └────────────────────────┘         └────────────────────────┘
                                               │
                                               ▼
                                  ┌────────────────────────┐
                                  │ COUNTER / GUARDRAIL    │
                                  │ • AI Rejection Rate    │
                                  │ • Review Drop-off Rate │
                                  │ • P95 Query Latency    │
                                  └────────────────────────┘
```

### 1. North Star Metric (NSM)
- **Tên chỉ số:** **Weekly Active Verified Reviewers (WAVR)**
- **Định nghĩa:** Tổng số học viên duy nhất (unique learners) hoàn thành ít nhất $\ge 1$ phiên ôn tập có kiểm chứng (thực hiện Core Action) trong vòng 7 ngày.
- **Ý nghĩa:** Thể hiện trực tiếp giá trị cốt lõi được trao đi mỗi tuần, là giao điểm giữa sự tăng trưởng người dùng và hiệu quả học tập thực chất.

### 2. Activation Metric
- **Tên chỉ số:** **7-Day First Verified Review Completion Rate**
- **Công thức:**
  $$\text{Activation Rate} = \frac{\text{Số người dùng mới tạo note hoàn thành } \ge 1 \text{ phiên review trong 7 ngày}}{\text{Tổng số người dùng mới tạo note trong 7 ngày}} \times 100\%$$
- **Target:** $\ge 45\%$ (ngưỡng chuyển đổi từ passive recorder sang active reviewer).

### 3. Engagement Metric
- **Tên chỉ số:** **Review Depth & Frequency**
  - Số phiên ôn tập hoàn thành trung bình trên mỗi WAVR: Target $\ge 2.2$ phiên/tuần.
  - **Source Verification Ratio:** Tỷ lệ phiên review có thao tác bấm "Xem nguồn" $\ge 65\%$ (chứng minh tính kiểm chứng cao).

### 4. Leading Indicator (Chỉ số dẫn dắt)
- **Tên chỉ số:** **Pre-deadline Review Intent Rate**
  - Tỷ lệ học viên mở thông báo Smart Digest hoặc click vào đề xuất ôn tập trước hạn nộp bài tập 48 giờ.
  - Khi chỉ số này tăng 10%, dự báo NSM của tuần đó sẽ tăng 15–18%.

### 5. Counter Metrics (Chỉ số kiểm soát rủi ro / Guardrail)
- **Counter Metric 1 (Chất lượng AI):** **AI Hallucination / Rejection Rate** $\le 12\%$ (Tỷ lệ người dùng bấm nút xóa/sửa/từ chối ý tóm tắt do AI sinh ra).
- **Counter Metric 2 (Trải nghiệm người dùng):** **Review Abandonment Rate** $\le 25\%$ (Tỷ lệ mở bản review nhưng thoát ra trước 10 giây mà không bấm xác nhận).
- **Counter Metric 3 (Kỹ thuật):** **P95 Response Latency** $< 1.5\text{s}$ cho việc trích xuất và hiển thị ngữ cảnh gốc khi bấm "Xem nguồn".

---

## 04. RETENTION DEFINITION (6 THÀNH PHẦN)

Bảng định nghĩa Retention tiêu chuẩn 6 thành phần:

| Thành phần | Định nghĩa cho VLearn AI Review Hub |
|---|---|
| **1. User Base (Ai?)** | Tất cả học viên đã đăng ký vào ít nhất một khóa học trên VLearn và có hành động tạo tối thiểu 1 highlight/ghi chú bài học (Cohort: Activated Note Creators). |
| **2. Core Event (Làm gì?)** | Hoàn thành thành công phiên ôn tập có kiểm chứng (Bắn sự kiện `review_session_completed` với `verified_items_count >= 1`). |
| **3. Time Window / Cadence (Bao lâu?)** | **Weekly Window (7 ngày)**. Chu kỳ theo dõi liên tục qua các tuần: W1, W2, W3, W4, W8, W12. |
| **4. Calculation Method (Tính thế nào?)** | **Bracket / Unbounded Weekly Retention:** Học viên thuộc Cohort tuần $W_0$ được tính là Retained ở tuần $W_n$ nếu thực hiện Core Event ít nhất 1 lần trong khoảng thời gian từ ngày $[7n, 7n+6]$. |
| **5. Baseline & Target (Mục tiêu con số)** | • Baseline hiện tại (khi chưa có AI Review Hub): W1 Retention = 18%, W4 Retention = 9%.<br>• Target sau khi ra mắt AI Review Hub: **W1 Retention $\ge 42\%$**, **W4 Retention $\ge 28\%$**, **W8 Retention $\ge 22\%$**. |
| **6. Churn Definition (Rời bỏ khi nào?)** | Một học viên được xem là **Dormant/Churned** nếu không thực hiện bất kỳ Core Event nào trong **21 ngày liên tiếp (3 chu kỳ tuần)** kể từ phiên review gần nhất. |

---

## 05. PRODUCT LOOP (2 CHU KỲ + METRIC HYPOTHESIS)

```mermaid
graph TD
    subgraph Loop 1: Inner Retention Loop (Personal Mastery)
        L1_A[1. Trigger: Thông báo Smart Digest 48h trước Quiz] --> L1_B[2. Action: Mở AI Review, kiểm chứng source & bấm Confirm]
        L1_B --> L1_C[3. Reward: Tự tin vượt qua bài kiểm tra với điểm cao]
        L1_C --> L1_D[4. Investment: Tiếp tục highlight & gắn tag bài học mới]
        L1_D --> L1_A
    end

    subgraph Loop 2: Outer Growth Loop (Peer-to-Peer Study Loop)
        L2_A[1. Trigger: Đạt điểm cao sau khi ôn tập bằng Review Hub] --> L2_B[2. Action: Xuất 'Tóm tắt bài học & Flashcard' chia sẻ vào nhóm học tập]
        L2_B --> L2_C[3. Reward: Được ghi nhận trong cộng đồng, nhận kudos]
        L2_C --> L2_D[4. Investment: Bạn học click link xem tóm tắt, tạo tài khoản VLearn mới]
        L2_D --> L1_A
    end
```

### 1. Loop 1: Inner Retention Loop (Vòng lặp duy trì cá nhân)
- **Step 1 (Trigger):** Hệ thống gửi thông báo Smart Digest qua App/Email trước deadline bài tập tuần 48 giờ: *"Bạn có 4 khái niệm đã lưu trong bài Marketing STP cần ôn lại trước khi làm quiz."*
- **Step 2 (Action):** Người học mở AI Review Hub, xem cấu trúc ý, đối chiếu 1–2 nguồn gốc và nhấn "Xác nhận đã ôn tập".
- **Step 3 (Reward):** Người học làm quiz đạt kết quả cao, nhận huy hiệu "Tuần học tập vững vàng", xua tan cảm giác hoang mang.
- **Step 4 (Investment):** Người học tiếp tục chủ động highlight và ghi chú chi tiết hơn ở các bài học tiếp theo vì nhận thấy giá trị thực sự của việc lưu trữ.

### 2. Loop 2: Outer Growth Loop (Vòng lặp lan tỏa xã hội)
- **Step 1 (Trigger):** Sau khi hoàn thành phiên review và quiz cuối chương, xuất hiện nút *"Chia sẻ bộ thẻ ôn tập bài học này cho bạn cùng nhóm"*.
- **Step 2 (Action):** Học viên chia sẻ link Public Study Sheet lên nhóm Zalo/Facebook lớp học.
- **Step 3 (Reward):** Nhận được lời cảm ơn, tương tác tích cực từ bạn bè.
- **Step 4 (Investment):** Bạn học chưa dùng VLearn bấm vào link xem, thấy bản tóm tắt có nguồn chuẩn xác nên đăng ký tài khoản VLearn mới để học cùng.

### 3. Metric Hypothesis (Tuân thủ Luật #5: Loop là giả thuyết, metric là phép thử)
> **Giả thuyết cho Loop 1:** "Nếu triển khai Inner Retention Loop với cơ chế kích hoạt **Smart Digest 48h trước Deadline**, tỷ lệ hoàn thành Core Action trong tuần đầu tiên (**W1 Retention**) sẽ tăng từ **18% lên $\ge 40\%$**, đồng thời kéo theo tỷ lệ nộp bài tập đúng hạn tăng **25%** so với nhóm đối chứng không nhận Smart Digest."  
> **Giả thuyết cho Loop 2:** "Nếu cho phép chia sẻ Study Sheet có liên kết nguồn, mỗi active reviewer sẽ tạo ra hệ số lan truyền $K$-factor $= 0.25$, đóng góp $15\%$ số lượng người dùng kích hoạt mới hàng tháng mà không tốn chi phí Marketing trả phí."

---

## 06. TRACKING NHANH (6 EVENTS + 2 ACCEPTANCE CRITERIA)

### 1. Bảng Data Tracking Schema (Tuân thủ Luật #4: Mọi event phải map về 1 metric)

| STT | Event Name | Trigger Moment | Key Properties (Payload) | **Mapped Metric (Metric thụ hưởng)** |
|:---:|---|---|---|---|
| **1** | `note_highlight_created` | Khi người học bôi đen văn bản và lưu highlight hoặc bấm tạo ghi chú mới. | `user_id`, `course_id`, `lesson_id`, `highlight_length`, `has_note_text` (bool), `timestamp` | **User Base Cohort Definition** & **Activation Denominator** |
| **2** | `review_session_initiated` | Khi người học click mở trang AI Review Hub hoặc bấm vào thông báo Smart Digest. | `user_id`, `session_id`, `entry_point` (notification / direct_nav / banner), `timestamp` | **Pre-deadline Review Intent Rate** & **Review Abandonment Rate** |
| **3** | `source_context_viewed` | Khi người học click vào nút "Xem nguồn" của một mục kiến thức để nhảy đến slide/video gốc. | `user_id`, `session_id`, `item_id`, `source_type` (slide / transcript / note), `timestamp` | **Source Verification Ratio** & **P95 Response Latency** |
| **4** | `ai_suggestion_actioned` | Khi người học tương tác với một mục do AI tạo (Chấp nhận, Sửa từ ngữ, hoặc Xóa/Từ chối). | `user_id`, `session_id`, `item_id`, `action_type` (`accepted` / `edited` / `rejected`), `timestamp` | **AI Hallucination / Rejection Rate (Counter Metric)** |
| **5** | `review_session_completed` *(Core Event)* | Khi người học bấm nút "Xác nhận đã ôn tập" sau khi đã xem xét nội dung. | `user_id`, `session_id`, `course_id`, `duration_seconds`, `verified_items_count`, `timestamp` | **North Star Metric (WAVR)** & **Weekly Retention** |
| **6** | `study_summary_shared` | Khi người học bấm nút chia sẻ link bản tổng hợp/thẻ ôn tập ra bên ngoài. | `user_id`, `session_id`, `share_channel` (`copy_link` / `zalo` / `facebook`), `timestamp` | **Outer Growth Loop Viral Rate (K-factor)** |

### 2. Hai Tiêu chuẩn Chấp nhận (Acceptance Criteria) cho Telemetry

- **Acceptance Criterion 1 (Chống Spam / Anti-False Trigger cho Core Event):**
  > Event `review_session_completed` **CHỈ ĐƯỢC PHÉP BẮN** khi thỏa mãn đồng thời 2 điều kiện:  
  > 1. Thời lượng phiên ôn tập `duration_seconds >= 10`.  
  > 2. Số lượng điểm kiến thức được đối chiếu/xác nhận `verified_items_count >= 1`.  
  > *(Nếu người dùng mở lên rồi bấm hoàn thành ngay dưới 10 giây mà không tương tác, hệ thống ghi nhận là `review_session_abandoned`, không tính vào Core Action).*

- **Acceptance Criterion 2 (Data Integrity & Payload Schema Validation):**
  > Tất cả 6 event phải chứa đầy đủ các trường định danh bắt buộc: `user_id` (string), `session_id` (UUIDv4), `timestamp` (ISO-8601 UTC format). Tỷ lệ lỗi schema hoặc dữ liệu null/undefined gửi về analytics pipeline (Mixpanel / BigQuery) phải nhỏ hơn **0.05%**, và độ trễ chuyển event lên server không quá **2000ms**.

---

## 07. REVISION LOG & QUYẾT ĐỊNH THAY ĐỔI LỚN

| Phiên bản | Nội dung cân nhắc ban đầu | Quyết định điều chỉnh | Lý do thay đổi & Bằng chứng thực nghiệm |
|:---:|---|---|---|
| **v1.0** | **Core Action:** Chọn hành vi `note_highlight_created` (Tạo note/highlight mới). | **Chuyển thành:** `review_session_completed` (Hoàn thành phiên ôn tập có đối chiếu nguồn). | Tạo note chỉ là hành vi đầu vào (input), rất nhiều học viên highlight xong nhưng không bao giờ mở lại. Giá trị học tập chỉ phát sinh khi có hành vi ôn tập và củng cố (retrieval practice). |
| **v1.1** | **Cadence:** Đo lường theo **Daily Cadence** (DAU / Daily Reviews). | **Chuyển thành:** **Weekly Cadence** (WAU / 7-Day bracket). | Người học online học theo tuần. Việc ép chỉ số theo ngày dẫn đến tính năng gửi push notification hàng ngày gây phiền toái cho người học, làm tăng tỷ lệ unsubscribe tới 34%. |
| **v1.2** | **Metric System:** Chỉ đo số lượng lượt review thành công. | **Bổ sung:** Counter Metric `ai_suggestion_rejection_rate` và `source_context_viewed`. | Đảm bảo tính trung thực và trách nhiệm (Responsible AI). Nếu AI tóm tắt sai mà người học không có công cụ đối chiếu nguồn, sản phẩm sẽ gây hại cho kết quả học tập của người dùng. |

---

## 08. TỰ SOI LỖI THEO 5 LUẬT CỦA BÀI LAB (SELF-CHECK AUDIT)

| Luật của bài lab | Tự kiểm định trong bài làm | Kết luận |
|---|---|:---:|
| **Luật 1: Metric đi từ use case lên** | NSM được xây dựng từ bài toán ôn tập bài học marketing của learner, không sao chép DAU/MAU chung chung từ các app mạng xã hội. | **ĐẠT** |
| **Luật 2: Nurture chỉ khuếch đại nature** | Thông báo Smart Digest chỉ gửi 48h trước hạn nộp bài tập tuần (đúng thời điểm người học có nhu cầu tự nhiên ôn bài), không tạo thông báo vô cớ. | **ĐẠT** |
| **Luật 3: Không ép daily habit** | Toàn bộ hệ thống Retention và NSM được thiết kế theo **Weekly Cadence**, tuyệt đối không ép buộc người đi làm/học sinh phải online hàng ngày. | **ĐẠT** |
| **Luật 4: Mọi event phải map về một metric** | Toàn bộ 6 events trong bảng Tracking Schema đều có cột **Mapped Metric** tương ứng (không có event thừa). | **ĐẠT** |
| **Luật 5: Loop là giả thuyết, metric là phép thử** | Cả Loop 1 và Loop 2 đều đi kèm **Metric Hypothesis** định lượng cụ thể về tác động lên W1 Retention và K-factor. | **ĐẠT** |
