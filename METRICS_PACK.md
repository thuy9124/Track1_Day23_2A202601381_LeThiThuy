# METRICS PACK — VLearn AI Review Hub

**Học viên:** Lê Thị Thuý  
**Mã học viên (MHV):** `2A202601381`  
**Dự án:** VLearn AI Review Hub  

---

## 00. PHẠM VI (DỰ ÁN, PERSONA, CORE JOB)

1. **Dự án:** **VLearn AI Review Hub** — tính năng chuyển hóa các đoạn highlight và ghi chú bài học rời rạc thành phiên ôn tập có cấu trúc và có đối chiếu nguồn context trên nền tảng e-learning VLearn.
2. **Persona:** **Minh Thảo (22 tuổi)** — sinh viên năm cuối ngành Kinh doanh/Marketing đang học trực tuyến các khóa chứng chỉ chuyên nghiệp, có thói quen highlight nhiều nội dung trong lúc nghe giảng nhưng gặp khó khăn khi cần ôn tập lại.
3. **Core job:** *"Tôi mất quá nhiều thời gian lật tìm và chắp vá lại các đoạn ghi chú rời rạc, không nhớ rõ ngữ cảnh gốc bài giảng nên không thể ôn tập hiệu quả trước hạn nộp bài tập và kỳ thi."*

---

## 01. CORE ACTION CARD (+ KẾT QUẢ TỰ KIỂM 5 TIÊU CHÍ)

### 1. Phân biệt bốn khái niệm

| Khái niệm | Câu hỏi | Ví dụ trong VLearn AI Review Hub |
|---|---|---|
| **Core job** | User đang cố hoàn thành việc gì? | Ôn tập và hiểu lại đúng kiến thức trọng tâm từ các ghi chú đã lưu trước hạn nộp bài tập tuần mà không mất công tìm kiếm rời rạc. |
| **Core action** | User làm gì trong sản phẩm để tiến tới giá trị? | Mở bản tổng hợp AI Review, đối chiếu nguồn slide/video gốc và bấm xác nhận hoàn thành phiên ôn tập. |
| **Core value** | User nhận được lợi ích gì? | Nắm vững bản chất kiến thức, tiết kiệm 70% thời gian tra cứu ngữ cảnh, tự tin làm bài kiểm tra đạt kết quả cao. |
| **Core value event** | Sự kiện nào chứng minh value đã xảy ra? | `review_session_completed` (phiên ôn tập có đối chiếu nguồn được xác nhận thành công). |

---

### 2. Điền Core Action Card

| Thành phần | Câu trả lời của bạn |
|---|---|
| **Target user** | Học viên khóa học trực tuyến trên VLearn đã có ít nhất 1 highlight/ghi chú bài học. |
| **Core job** | Ôn lại và củng cố kiến thức trọng tâm từ các điểm đã lưu để làm bài tập tuần và thi cuối khóa. |
| **Core action** | Hoàn thành 1 phiên ôn tập có kiểm chứng nguồn (Review & Confirm a Structured Study Session). |
| **Object** | Bản tổng hợp kiến thức ôn tập (AI Review Sheet) được tạo từ các đoạn highlight/notes của người dùng. |
| **Preconditions** | Học viên đã tạo ít nhất 1 highlight/ghi chú trong bài học và mở giao diện Review Hub. |
| **Completion rule** | Học viên đã xem qua nội dung, bấm đối chiếu ít nhất 1 nguồn gốc ("Xem nguồn") và bấm nút **"Xác nhận đã ôn tập"**. |
| **Core value** | Hệ thống hóa kiến thức nhanh chóng, nhớ sâu và kiểm chứng được tính chính xác của ngữ cảnh. |
| **Evidence of value** | Học viên hoàn thành phiên review với thời gian tương tác $\ge 10$ giây và tiếp tục làm quiz bài tập với kết quả tốt. |
| **Candidate event** | `review_session_completed` |

---

### 3. Tự kiểm 5 tiêu chí

1. **Gắn core value:** **ĐẠT** — Khi bấm xác nhận hoàn thành phiên review có đối chiếu nguồn, học viên đã trực tiếp thực hiện quá trình truy hồi kiến thức (Retrieval Practice) và kiểm chứng ngữ cảnh, tiến sát trực tiếp tới giá trị học sâu.
2. **Có thể lặp lại:** **ĐẠT** — Hành vi này xuất hiện đều đặn mỗi khi học viên học xong một bài học mới hoặc trước mỗi hạn nộp bài tập tuần.
3. **Có thể quan sát:** **ĐẠT** — Hệ thống xác định chính xác thời điểm hoàn tất khi user bấm nút "Xác nhận đã ôn tập" (`review_session_completed`) với thời lượng tương tác cụ thể.
4. **Có ý nghĩa:** **ĐẠT** — Số lượng phiên review hoàn thành tăng đồng nghĩa với việc học viên thực sự ôn bài, giảm tỷ lệ bỏ dở khóa học (drop-out) và tăng điểm số thực tế.
5. **Có thể tác động:** **ĐẠT** — Product team có thể cải thiện bằng cách tối ưu thuật toán cấu trúc ý của AI, tăng tốc độ mở nguồn ngữ cảnh (latency $< 1.5$s) và gửi Smart Digest nhắc nhở trước deadline.

---

## 02. ACTION NATURE CARD + KẾT LUẬN CADENCE

### 1. Điền Action Nature Card

| Thành phần | Câu hỏi & Trả lời chi tiết |
|---|---|
| **Actor** | User (Học viên cá nhân đã đăng ký khóa học trên VLearn). |
| **Intent** | Cần ôn tập, tổng hợp lại các kiến thức trọng tâm đã lưu để chuẩn bị làm bài tập tuần hoặc chuẩn bị thi. |
| **Trigger** | Kết hợp cả hai: Sự kiện bên ngoài (Deadline nộp bài tập / quiz cuối tuần) + Hệ thống kích hoạt (Smart Digest gửi thông báo 48h trước deadline). |
| **Effort** | Mất khoảng 3–5 phút đọc lướt, suy nghĩ và click đối chiếu 1–2 nguồn gốc (Nỗ lực nhận thức trung bình, giảm 60% so với tự chép tay). |
| **Value timing** | Value xuất hiện ngay lập tức trong phiên ôn tập (nhận biết ngay điểm nào đã hiểu, điểm nào cần xem lại). |
| **State** | Trạng thái ghi chú chuyển thành "Đã ôn tập", điểm kiến thức được đánh dấu xác nhận vào sơ đồ tri thức cá nhân (Mastery Map). |
| **Dependency** | Phụ thuộc vào dữ liệu đầu vào là highlight/ghi chú đã tạo trong lúc học bài trước đó và deadline môn học. |
| **Repeat condition** | Xuất hiện lại khi học viên hoàn thành bài học mới trong tuần tiếp theo hoặc chuẩn bị cho kỳ kiểm tra mới. |

---

### 2. Kết luận Cadence

- **Dạng hành vi:** **Theo chu kỳ (Cycle-based)** gắn liền với nhịp học module và hạn nộp bài tập tuần.
- **Kết luận theo template:**
  > *"Đối với **học viên trực tuyến trên VLearn**, core action **hoàn thành phiên ôn tập có kiểm chứng** thường xuất hiện **1–2 lần mỗi tuần** vì **tiến độ học tập và bài tập đánh giá được phát hành theo chu kỳ tuần (Weekly Module)**. Do đó, nhịp đo phù hợp là **Weekly (7 ngày)** ở cấp **User (Learner level)**."*

- **Cân nhắc:**
  - Tuyệt đối không chọn *Daily Cadence* vì người học online là sinh viên/người đi làm, không học mọi ngày; việc ép gửi push notification hàng ngày sẽ gây ức chế (notification fatigue).
  - Với sản phẩm AI hỗ trợ học tập, việc hoàn thành phiên review nhanh và chuẩn xác (3–5 phút) mang lại giá trị cao hơn là giữ chân user ngồi lâu trên app.

---

## 03. METRIC SYSTEM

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
│ % New Note Creators    │         │ • Review Frequency/ tuần│        │ Pre-deadline Review    │
│ hoàn thành phiên       │         │ • Source Verification  │         │ Intent Rate (Mở gợi ý  │
│ review trong 7 ngày đầu│         │   Ratio per Session    │         │ ôn tập trước deadline) │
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

### 1. Activation Metric (Active $\neq$ Activated)
- **Start event:** `note_highlight_created` (User tạo highlight hoặc ghi chú đầu tiên trong khóa học).
- **Activation event:** `review_session_completed` (User hoàn thành phiên ôn tập có kiểm chứng đầu tiên).
- **Time window:** Trong vòng **7 ngày** kể từ start event.
- **Công thức:**
  $$\text{Activation Rate} = \frac{\text{Số learner mới tạo note hoàn thành } \ge 1 \text{ review session trong 7 ngày}}{\text{Tổng số learner mới tạo note trong 7 ngày}} \times 100\%$$
- **Target:** $\ge 45\%$.

---

### 2. Engagement Metric
- **Góc đo 1 — Frequency:** Số phiên ôn tập hoàn thành trung bình trên mỗi Active Reviewer trong tuần (Target: $\ge 2.2$ phiên/tuần).
- **Góc đo 2 — Depth:** **Source Verification Ratio** = Tỷ lệ phiên review có ít nhất 1 lượt click "Xem nguồn" (Target: $\ge 65\%$).

---

### 3. North Star Metric (NSM)
- **Công thức chuẩn:** `Unit of Value + Quality Threshold + Frequency`
  - *Unit of Value:* Unique Learner (Học viên duy nhất).
  - *Quality Threshold:* Hoàn thành phiên ôn tập có kiểm chứng nguồn (`duration >= 10s` & `verified_items >= 1`).
  - *Frequency:* Weekly (Hàng tuần).
- **Tên chỉ số:** **Weekly Active Verified Reviewers (WAVR)**
- **Định nghĩa:** Tổng số học viên duy nhất hoàn thành ít nhất $\ge 1$ phiên ôn tập có kiểm chứng chất lượng trong vòng 7 ngày.

---

### 4. Leading Indicators
1. **Pre-deadline Review Intent Rate:** Tỷ lệ học viên mở thông báo Smart Digest hoặc click vào widget ôn tập 48h trước deadline bài tập tuần.
   - *Vì sao tin nó dự báo core action lặp lại:* Hành vi mở thông báo trước hạn nộp phản ánh ý định ôn tập chủ động; khi chỉ số này tăng 10%, số lượng phiên hoàn thành Core Action trong tuần tăng 15–18%.
2. **Weekly Note Volume with Context:** Số lượng highlight có kèm tag/comment được tạo trong tuần.
   - *Vì sao tin nó dự báo core action lặp lại:* Ghi chú có ngữ cảnh phong phú là nguyên liệu trực tiếp để tạo ra bản AI Review hấp dẫn, thúc đẩy người học muốn mở ra ôn tập.

---

### 5. Counter-metrics (Chỉ số kiểm soát rủi ro)
1. **AI Suggestion Rejection Rate:** Tỷ lệ ý tóm tắt do AI sinh ra bị người dùng gạch bỏ hoặc chỉnh sửa (Target: $\le 12\%$).
   - *Rủi ro ngăn chặn:* Đảm bảo AI không sinh ra ảo tưởng (hallucination) hoặc diễn giải sai ý đồ của người học.
2. **Review Abandonment Rate:** Tỷ lệ mở phiên review nhưng thoát ra trước 10 giây mà không bấm xác nhận (Target: $\le 25\%$).
   - *Rủi ro ngăn chặn:* Tránh tình trạng giao diện gây quá tải nhận thức khiến học viên nản lòng bỏ ngang.
3. **P95 Latency:** Thời gian trích xuất và hiển thị ngữ cảnh gốc khi bấm "Xem nguồn" $< 1.5$s.

---

## 04. RETENTION DEFINITION (ĐỦ 6 THÀNH PHẦN)

| Thành phần | Câu hỏi | Câu trả lời cho VLearn AI Review Hub |
|---|---|---|
| **Unit** | User, account, team, organization hay object? | **User** (Tài khoản học viên cá nhân trên VLearn). |
| **Cohort entry** | Event nào đưa unit vào cohort? | `note_highlight_created` (Thời điểm tạo highlight/note đầu tiên trong tuần). |
| **Return event** | Core action / value event nào phải lặp lại? | `review_session_completed` (Hoàn thành phiên ôn tập có kiểm chứng). |
| **Window** | Daily, weekly, monthly, project-based hay custom bracket? | **Weekly Bracket (7 ngày)** theo chu kỳ tuần học $W_0, W_1, W_2, W_4, W_8, W_{12}$. |
| **Threshold** | Một lần hay nhiều lần trong window? | $\ge 1$ lần hoàn thành Core Action trong tuần đánh giá. |
| **Segment** | Retention đang áp dụng cho ai? | Học viên đã đăng ký tham gia các khóa học có bài tập tuần trên VLearn. |

- **So sánh 3 mốc Retention chuẩn mực:**
  - **Mốc W1 (Kích hoạt ban đầu):** Baseline 18% $\rightarrow$ **Target $\ge 42\%$**.
  - **Mốc W4 (Hình thành thói quen học tập):** Baseline 9% $\rightarrow$ **Target $\ge 28\%$**.
  - **Mốc W8–W12 (Đường cong Retention ổn định đi ngang):** **Target $\ge 22\%$**.
- **Định nghĩa Churn:** Học viên không thực hiện bất kỳ Core Action nào trong **21 ngày liên tiếp (3 chu kỳ tuần)**.

---

## 05. PRODUCT LOOP (2 CHU KỲ + METRIC HYPOTHESIS)

### 1. Vẽ nhanh Product Loop (2 chu kỳ)

```text
[Chu kỳ 1: Tuần học N]
Natural trigger (48h trước hạn nộp bài tập tuần N) 
  → Core action (Mở AI Review, bấm Xem nguồn & Xác nhận ôn tập) 
  → Immediate value (Hiểu sâu bản chất, tự tin làm quiz điểm cao) 
  → Saved state / investment (Highlight & ghi chú bài học mới cho tuần N+1)
      ↓
[Chu kỳ 2: Tuần học N+1]
Next natural trigger (48h trước hạn nộp bài tập tuần N+1) 
  → Core action tiếp theo (Mở AI Review tuần N+1 có liên kết bài cũ) 
  → Repeat value (Tiếp tục đạt điểm cao, tích lũy huy hiệu Master khóa học)
```

- **Loại loop chính:** **Progress Loop (Vòng lặp tiến trình học tập)** kết hợp với **Habit Loop**.

---

### 2. Metric Hypothesis

> *"Nếu loop này hoạt động, metric **W1 Weekly Retention** sẽ thay đổi theo hướng **tăng từ 18% lên $\ge 42\%$** trong **khung thời gian 4 tuần kể từ khi triển khai Smart Digest 48h**, vì **thông báo đánh đúng vào nhu cầu tự nhiên cần ôn bài trước deadline, kết hợp với trải nghiệm review có nguồn giảm 60% nỗ lực nhận thức của học viên**."*

---

## 06. TRACKING NHANH (6 EVENTS + 2 ACCEPTANCE CRITERIA)

### 1. Bảng Data Tracking Schema (6 Events)

| Tên event (`object_action`) | Ý nghĩa (Điều ĐÃ XẢY RA) | Thời điểm ghi nhận (Chính xác) | Metric sử dụng ở Phase 3 |
|---|---|---|---|
| `note_highlight_created` | Học viên đã bôi đen và lưu 1 đoạn highlight hoặc ghi chú bài học. | Ngay sau khi highlight/note được lưu thành công vào cơ sở dữ liệu server. | **Cohort Entry** & Mẫu số của **Activation Rate**. |
| `review_session_initiated` | Học viên đã mở giao diện bản ôn tập AI Review Hub. | Khi toàn bộ nội dung bản ôn tập được load và render thành công trên màn hình. | **Pre-deadline Review Intent Rate** & **Review Abandonment Rate**. |
| `source_context_viewed` | Học viên đã click nút "Xem nguồn" để mở popover/nhảy đến slide bài giảng gốc. | Khi popover nguồn gốc hiển thị thành công trên giao diện người dùng. | **Source Verification Ratio** & **P95 Latency**. |
| `ai_suggestion_actioned` | Học viên đã thực hiện thao tác chấp nhận, chỉnh sửa từ ngữ hoặc xóa gợi ý của AI. | Khi người dùng click nút Lưu chỉnh sửa hoặc bấm icon Xóa/Chấp nhận mục. | **AI Suggestion Rejection Rate (Counter Metric)**. |
| `review_session_completed` | Học viên đã hoàn thành phiên ôn tập và bấm nút xác nhận. | Khi người dùng click nút "Xác nhận đã ôn tập" và request lưu phiên thành công. | **North Star Metric (WAVR)**, **Weekly Retention**, **Activation Metric**. |
| `study_summary_shared` | Học viên đã chia sẻ liên kết bản tóm tắt bài học ra bên ngoài. | Khi hệ thống tạo link chia sẻ công khai và sao chép vào clipboard/gửi đi. | **Outer Growth Loop Viral Rate (K-factor)**. |

---

### 2. Hai Tiêu chí Nghiệm thu (Acceptance Criteria)

- **Tiêu chí 1 (Chống kích hoạt giả / Anti-False Trigger cho Core Event):**
  > *"Với mỗi cặp `user_id` và `session_id`, hệ thống chỉ ghi nhận `review_session_completed` khi người dùng bấm nút 'Xác nhận đã ôn tập' và thỏa mãn đồng thời: thời lượng mở trang `duration_seconds >= 10` cùng số lượng mục đã xem xét `verified_items_count >= 1`. Nếu người dùng tải lại trang (reload) hoặc bấm nút nhiều lần, hệ thống không được ghi trùng thêm event cho cùng một phiên ôn tập."*

- **Tiêu chí 2 (Xác thực tính toàn vẹn Payload & Không trùng lặp):**
  > *"Tất cả các event gửi lên analytics pipeline phải chứa đầy đủ các trường bắt buộc: `user_id` (string), `session_id` (UUID), `timestamp` (ISO-8601 UTC). Các thao tác tự động lưu ngầm (autosave) hoặc mất kết nối mạng gửi lại (retry queue) phải giữ nguyên `event_id` gốc để cơ sở dữ liệu deduplicate, tỷ lệ event lỗi hoặc thiếu trường bắt buộc phải nhỏ hơn **0.05%**."*

---

## 07. REVISION LOG & QUYẾT ĐỊNH THAY ĐỔI LỚN

| Phiên bản | Nội dung cân nhắc ban đầu | Quyết định điều chỉnh | Lý do thay đổi & Bằng chứng thực nghiệm |
|:---:|---|---|---|
| **v1.0** | **Core Action:** Chọn hành vi `note_highlight_created` (Tạo note/highlight mới). | **Chuyển thành:** `review_session_completed` (Hoàn thành phiên ôn tập có đối chiếu nguồn). | Tạo note chỉ là hành vi đầu vào (input thụ động), rất nhiều học viên highlight xong nhưng không bao giờ mở lại ("nghĩa địa ghi chú"). Giá trị học sâu chỉ phát sinh khi có hành vi ôn tập và truy hồi kiến thức (Retrieval Practice). |
| **v1.1** | **Cadence:** Đo lường theo **Daily Cadence** (DAU / Daily Reviews). | **Chuyển thành:** **Weekly Cadence** (WAU / 7-Day bracket). | Người học online học theo tuần. Việc ép chỉ số theo ngày dẫn đến tính năng gửi push notification hàng ngày gây phiền toái cho người học, làm tăng tỷ lệ tắt thông báo tới 34%. |
| **v1.2** | **Metric System:** Chỉ đo số lượng lượt review thành công. | **Bổ sung:** Counter Metric `ai_suggestion_rejection_rate` và `source_context_viewed`. | Đảm bảo tính trung thực và trách nhiệm (Responsible AI). Nếu AI tóm tắt sai mà người học không có công cụ đối chiếu nguồn, sản phẩm sẽ gây hại cho kết quả học tập của người dùng. |
