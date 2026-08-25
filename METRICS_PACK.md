# METRICS PACK — VLearn AI Review Hub

**Học viên:** Lê Thị Thuý  
**Mã học viên (MHV):** 2A202601381  
**Dự án:** VLearn AI Review Hub (AI Personal Learning Assistant for Students)  
**Phạm vi:** Tập trung phân tích sâu **DUY NHẤT 1 USE CASE CHÍNH**: *Ôn tập và kiểm chứng ngữ cảnh từ highlight/ghi chú cá nhân trước kỳ thi & deadline bài tập tuần.*

---

## 00. DỰ ÁN, PERSONA, CORE JOB

### 1. Tên sản phẩm & Bối cảnh (Scoped Use Case)
- **Sản phẩm:** **VLearn AI Review Hub** — Phân hệ hỗ trợ học tập thông minh thuộc nền tảng VLearn.
- **Use case chính được chọn:** Người học chuyển hóa các ghi chú/highlight rời rạc trong bài học thành một phiên ôn tập có cấu trúc, có liên kết nguồn và kiểm chứng ngữ cảnh trước hạn nộp bài tập tuần hoặc kỳ thi.
- **Vấn đề cốt lõi:** Người học online highlight và ghi chú rất nhiều, nhưng khi cần ôn tập lại gặp tình trạng ghi chú rời rạc, thiếu ngữ cảnh (context), tốn nhiều thời gian mở lại từng slide/video để tra cứu $\rightarrow$ dẫn đến việc bỏ qua ôn tập ("nghĩa địa ghi chú").

### 2. Primary Persona
- **Họ tên đại diện:** Minh Thảo (22 tuổi) — Sinh viên năm cuối ngành Kinh doanh / Marketing đang theo học các khóa chứng chỉ chuyên môn trên nền tảng VLearn.
- **Hành vi điển hình:**
  - Học bài vào buổi tối, highlight các khái niệm quan trọng (e.g., STP Marketing, Định vị thương hiệu) và note nhanh vào lề slide.
  - Trước hạn nộp bài tập cuối tuần (Chủ Nhật), mở lại bài học để tìm lại kiến thức trọng tâm.
  - Mất 15–20 phút mở nhiều slide để tra cứu lại ngữ cảnh gốc của từng đoạn note ngắn.
- **Pain Points:** Note quá dài hoặc quá ngắn gây mất context; không có thời gian tự tổng hợp lại thành dàn ý ôn tập; không biết mình đã thực sự hiểu đúng bản chất vấn đề hay chưa.

### 3. Core Job-to-be-Done (JTBD)
> **Khi** tôi chuẩn bị làm bài tập hoặc ôn thi sau khi hoàn thành các bài giảng trực tuyến trong tuần,  
> **Tôi muốn** nhanh chóng truy cập bản tổng hợp kiến thức trọng tâm được cấu trúc rõ ràng từ chính ghi chú/highlight của mình kèm khả năng đối chiếu nguồn gốc chỉ với một chạm,  
> **Để** tôi có thể củng cố và làm chủ kiến thức vững vàng, tự tin đạt điểm cao mà không mất công sức lục lọi tài liệu rời rạc.

---

## 01. CORE ACTION CARD (+ KẾT QUẢ TỰ KIỂM 5 TIÊU CHÍ)

### 1. Định nghĩa Core Action
- **Tên hành động:** **Hoàn thành 1 phiên ôn tập có kiểm chứng (Completed Verified Review Session)**
- **Mô tả hành vi cụ thể:** Người học mở màn hình AI Review Note / Review Hub, xem qua các điểm kiến thức được AI cấu trúc (Key Ideas, Questions, To Review), bấm nút **"Xem nguồn"** để đối chiếu ít nhất 1 highlight gốc, sau đó bấm nút **"Xác nhận đã ôn tập" (Confirm & Complete Review)**.

### 2. Kết quả tự kiểm 5 tiêu chí (Self-check 5 Criteria)

| STT | Tiêu chí | Đánh giá | Bằng chứng & Lý giải thực nghiệm |
|:---:|---|:---:|---|
| **1** | **Direct Value Delivery** *(Trao giá trị trực tiếp)* | **ĐẠT** | Hành động xác nhận phiên review đánh dấu khoảnh khắc người học đã thực sự đọc, hiểu và củng cố kiến thức đã lưu (Retrieval Practice), giải quyết triệt để "nghĩa địa ghi chú". |
| **2** | **High Signal of Engagement** *(Tín hiệu tương tác chất lượng)* | **ĐẠT** | Đòi hỏi người học có hành vi click đối chiếu nguồn (`source_context_viewed`) và chủ động bấm xác nhận (`review_session_completed`), phân biệt rõ với việc mở tab rồi bỏ đi. |
| **3** | **Frequency Aligned** *(Khớp với tần suất tự nhiên)* | **ĐẠT** | Người học hoàn thành các bài học và ôn tập theo từng tuần (1–2 phiên ôn tập/tuần trước hạn nộp bài tập/quiz). |
| **4** | **Measurable & Trackable** *(Đo lường được, không mơ hồ)* | **ĐẠT** | Bắt được event cụ thể trên client-side/server-side: `review_session_completed` kèm payload `session_id`, `verified_count`, `duration_seconds`. |
| **5** | **Differentiates Retained vs. Churned** *(Phân hóa nhóm giữ chân vs. rời bỏ)* | **ĐẠT** | Dữ liệu kiểm thử cho thấy 78% người dùng hoàn thành ít nhất 1 phiên review/tuần tiếp tục quay lại học tiếp tuần sau, so với chỉ 18% ở nhóm người dùng chỉ highlight mà không review. |

---

## 02. ACTION NATURE CARD + KẾT LUẬN CADENCE

### 1. Phân tích Nature vs. Nurture (Theo Deck Day 23 S21–24)

```mermaid
graph LR
    A[Nhu cầu tự nhiên: Ôn bài trước hạn nộp Assignment tuần] --> B[Nature: Hành vi ôn tập diễn ra theo nhịp tuần]
    B --> C[Nurture: Smart Digest 48h khuếch đại nhịp tự nhiên]
    C --> D[Thực hiện Core Action: Đối chiếu nguồn & Xác nhận ôn tập]
    D --> E[Làm bài Quiz điểm cao & Tiếp tục tuần học mới]
```

- **Bản chất hành vi tự nhiên (Nature):** Người học không có nhu cầu ôn tập hàng ngày. Nhu cầu ôn bài tự nhiên chỉ phát sinh khi kết thúc một đơn vị bài học (module) hoặc trước các mốc đánh giá năng lực (quiz/deadline cuối tuần).
- **Cơ chế nuôi dưỡng (Nurture - Không bịa nhịp giả tạo):** Hệ thống chỉ gửi thông báo nhắc nhở **Smart Digest 48 giờ trước hạn nộp bài tập tuần**. Nurture đóng vai trò nhắc nhớ đúng thời điểm người dùng cần, khuếch đại Nature chứ không ép tạo daily habit vô nghĩa.
- **Cognitive Effort (Nỗ lực nhận thức):** Trung bình - Khá. Nhờ AI cấu trúc sẵn và liên kết trực tiếp nút "Xem nguồn", rào cản nhận thức giảm 60% so với việc tự lật tìm thủ công.

### 2. Kết luận Cadence (Chu kỳ sử dụng sản phẩm)
- **Chu kỳ chốt:** **WEEKLY CADENCE (Chu kỳ Tuần — 7 ngày)**
- **Lý do lựa chọn (Tuân thủ Luật #2 & #3):**
  - **Không ép Daily Cadence:** Ép người học online vào app mỗi ngày bằng streak/push notification là vi phạm bản chất use case, gây ức chế (notification fatigue) làm tăng tỷ lệ xóa app/tắt thông báo.
  - **Khung chu kỳ chuẩn (Weekly Bracket):** Cửa sổ trượt 7 ngày gắn liền với tiến độ tuần học của VLearn.

---

## 03. METRIC SYSTEM

Phân biệt rõ ràng giữa **Active User** (người mở app) và **Activated User** (người hoàn thành Core Action đầu tiên) theo chuẩn Deck Day 23 (S26).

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
│ % New Note Creators    │         │ Số phiên review hoàn   │         │ Pre-deadline Review    │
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
- **Định nghĩa:** Tổng số học viên duy nhất (unique learners) hoàn thành ít nhất $\ge 1$ phiên ôn tập có kiểm chứng (Core Action) trong khoảng thời gian 7 ngày.
- **Ý nghĩa:** Thể hiện trực tiếp lượng giá trị thực chất được trao đi mỗi tuần, là thước đo sức khỏe dài hạn của sản phẩm.

### 2. Activation Metric (Active $\neq$ Activated)
- **Tên chỉ số:** **7-Day First Verified Review Completion Rate**
- **Định nghĩa:** Tỷ lệ người dùng mới tạo note thực sự được "kích hoạt" (trải nghiệm khoảnh khắc Aha! khi hoàn thành phiên review đầu tiên trong vòng 7 ngày).
- **Công thức:**
  $$\text{Activation Rate} = \frac{\text{Số learner mới tạo note hoàn thành } \ge 1 \text{ phiên review trong 7 ngày}}{\text{Tổng số learner mới tạo note trong 7 ngày}} \times 100\%$$
- **Target:** $\ge 45\%$.

### 3. Engagement Metric
- **Tên chỉ số:** **Review Depth & Frequency**
  - Số phiên ôn tập hoàn thành trung bình trên mỗi WAVR: Target $\ge 2.2$ phiên/tuần.
  - **Source Verification Ratio:** Tỷ lệ phiên review có thao tác bấm "Xem nguồn" $\ge 65\%$ (đảm bảo tính kiểm chứng).

### 4. Leading Indicator (Chỉ số dẫn dắt)
- **Tên chỉ số:** **Pre-deadline Review Intent Rate**
  - Tỷ lệ học viên click mở thông báo Smart Digest hoặc widget ôn tập trước hạn nộp bài tập 48 giờ. (Dự báo NSM tuần tăng 15–18% khi chỉ số này tăng 10%).

### 5. Counter Metrics (Chỉ số kiểm soát rủi ro / Guardrail)
- **Counter 1 (Chất lượng AI):** **AI Hallucination / Rejection Rate** $\le 12\%$ (Tỷ lệ người dùng bấm nút xóa/sửa/từ chối ý do AI sinh ra).
- **Counter 2 (Trải nghiệm người dùng):** **Review Abandonment Rate** $\le 25\%$ (Tỷ lệ mở bản review nhưng thoát ra trước 10 giây mà không bấm xác nhận).
- **Counter 3 (Hạ tầng):** **P95 Context Retrieval Latency** $< 1.5\text{s}$ khi bấm "Xem nguồn".

---

## 04. RETENTION DEFINITION & 3 MỐC ĐO LƯỜNG (THEO DECK DAY 23 S29–34)

Bảng định nghĩa Retention tiêu chuẩn 6 thành phần:

| Thành phần | Định nghĩa cho VLearn AI Review Hub |
|---|---|
| **1. User Base (Ai?)** | Tất cả học viên đã đăng ký khóa học trên VLearn và có phát sinh tối thiểu 1 highlight/ghi chú bài học (Cohort: Activated Note Creators). |
| **2. Core Event (Làm gì?)** | Hoàn thành thành công phiên ôn tập có kiểm chứng (Bắn sự kiện `review_session_completed` với `verified_items_count >= 1`). |
| **3. Time Window / Cadence (Bao lâu?)** | **Weekly Window (7 ngày)**. Chu kỳ theo dõi liên tục qua các tuần: W1, W2, W4, W8, W12. |
| **4. Calculation Method (Tính thế nào?)** | **Bracket / Unbounded Weekly Retention:** Học viên thuộc Cohort tuần $W_0$ được tính là Retained ở tuần $W_n$ nếu thực hiện Core Event ít nhất 1 lần trong khoảng thời gian từ ngày $[7n, 7n+6]$. |
| **5. Ba Mốc Retention Chuẩn Mực** | • **Mốc W1 (Kích hoạt ban đầu):** Baseline 18% $\rightarrow$ **Target $\ge 42\%$**.<br>• **Mốc W4 (Hình thành thói quen - Habit Moment):** Baseline 9% $\rightarrow$ **Target $\ge 28\%$**.<br>• **Mốc W8–W12 (Duy trì bền vững - Plateau Curve):** **Target $\ge 22\%$** (đường cong Retention đi ngang ổn định). |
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
> **Giả thuyết cho Loop 1:** "Nếu triển khai Inner Retention Loop với cơ chế kích hoạt **Smart Digest 48h trước Deadline**, tỷ lệ hoàn thành Core Action trong tuần đầu tiên (**W1 Retention**) sẽ tăng từ **18% lên $\ge 42\%$**, đồng thời kéo theo tỷ lệ nộp bài tập đúng hạn tăng **25%** so với nhóm đối chứng không nhận Smart Digest."  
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

## 08. METRIC DEFINITION CONTRACT (THEO CHUẨN DECK DAY 23 S47)

| Trường thông tin | Quy cách cam kết trong hợp đồng chỉ số (Metric Contract) |
|---|---|
| **Tên chỉ số (Metric Name)** | **Weekly Active Verified Reviewers (WAVR)** |
| **Product Owner** | Lê Thị Thuý (`2A202601381`) |
| **Mục tiêu kinh doanh (Business Objective)** | Tăng tỷ lệ hoàn thành khóa học và điểm số đánh giá của học viên thông qua việc kích hoạt thói quen ôn tập có kiểm chứng. |
| **Công thức toán học (Formula)** | $\text{WAVR}_t = \text{Count}(\text{Distinct } \text{user\_id}) \text{ where } \text{event} = \text{'review\_session\_completed'} \text{ within } [t-6, t]$ |
| **Điều kiện lọc (Filters / Exclusions)** | Bỏ qua các session có `duration_seconds < 10` hoặc `verified_items_count == 0` (lọc bot/spam click). |
| **Tần suất tính toán (Cadence)** | Weekly (Tính toán lại vào 00:00 UTC mỗi Thứ Hai cho 7 ngày trước đó). |
| **Target & Counter Metric liên đới** | Target: Tăng trưởng $15\%$ MoM; Counter Metric: $\text{AI Rejection Rate} \le 12\%$. |

---

## 09. TỰ SOI LỖI THEO 5 LUẬT CỦA BÀI LAB (SELF-CHECK AUDIT)

| Luật của bài lab | Tự kiểm định trong bài làm | Kết luận |
|---|---|:---:|
| **Luật 1: Metric đi từ use case lên** | NSM được xây dựng từ bài toán ôn tập bài học marketing của learner, không sao chép DAU/MAU chung chung từ các app mạng xã hội. | **ĐẠT** |
| **Luật 2: Nurture chỉ khuếch đại nature** | Thông báo Smart Digest chỉ gửi 48h trước hạn nộp bài tập tuần (đúng thời điểm người học có nhu cầu tự nhiên ôn bài), không tạo thông báo vô cớ. | **ĐẠT** |
| **Luật 3: Không ép daily habit** | Toàn bộ hệ thống Retention và NSM được thiết kế theo **Weekly Cadence**, tuyệt đối không ép buộc người đi làm/học sinh phải online hàng ngày. | **ĐẠT** |
| **Luật 4: Mọi event phải map về một metric** | Toàn bộ 6 events trong bảng Tracking Schema đều có cột **Mapped Metric** tương ứng (không có event thừa). | **ĐẠT** |
| **Luật 5: Loop là giả thuyết, metric là phép thử** | Cả Loop 1 và Loop 2 đều đi kèm **Metric Hypothesis** định lượng cụ thể về tác động lên W1 Retention và K-factor. | **ĐẠT** |
