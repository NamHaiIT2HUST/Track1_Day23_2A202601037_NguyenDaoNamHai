# Track1_Day23_2A202601037_NguyenDaoNamHai

- **Họ tên:** Nguyễn Đào Nam Hải
- **MHV:** 2A202601037
- **Dự án:** Candidate Evidence Review Assistant
- **Use case:** Recruiter review application có evidence job-relevant và human next action
- **Metrics Pack:** [Xem Metrics Pack trong README này](#metrics-pack)
- **AI Support Log:** [ai-support-log.md](./ai-support-log.md)

## Điều mang về áp dụng cho dự án thật

Core action phải là hành vi chứng minh recruiter đã nhận value, không phải mở
dashboard hoặc output của AI. Với workflow tuyển dụng, cadence tự nhiên đến từ
application/SLA; retention dùng cửa sổ 7 ngày chỉ là nhịp phân tích. Mọi metric
đều cần event và counter-metric tương ứng để team không tối ưu tốc độ bằng cách
làm xấu chất lượng review, human accountability hoặc fairness.

## Metrics Pack

### 00 — Phạm vi

- **Persona:** Recruiter đang xử lý requisition active.
- **Core job:** Khi có nhiều application cần xử lý trong thời hạn tuyển dụng, recruiter muốn review nhất quán theo job criteria và quyết định next action có thể giải thích, để ứng viên phù hợp không bị chậm chú ý.
- **In scope:** Extract evidence job-relevant; recommend review order; flag missing/inconsistent information; audit, override và appeal evidence.
- **Out of scope:** Automatic rejection/advancement; personality, emotion hoặc protected-attribute inference; quyết định cuối cùng không có human reviewer.

### 01 — Core Action Card

| Thành phần | Câu trả lời |
|---|---|
| Target user | Recruiter đang xử lý requisition active |
| Core job | Review application nhất quán theo job criteria và quyết định next action có thể giải thích |
| Core action | Hoàn tất evidence-grounded human review cho một application |
| Object | Một application đủ điều kiện trong một requisition active |
| Preconditions | Requisition active; application pass completeness/scope check; job criteria đã approved |
| Completion rule | Evidence được inspect và confirm/override; next action + reason code được submit; không auto-reject |
| Core value | Recruiter xử lý đúng application cần chú ý, nhanh hơn và vẫn giải thích được quyết định |
| Evidence of value | Qualified review record, evidence trace, human review record và applicant appeal path |
| Candidate event | `application_review_completed` |

**Phân biệt:** `dashboard_opened` là UI action; `evidence_extracted` là system output; chỉ review hoàn tất mới chứng minh user tiến gần core value.

**Tự kiểm 5 tiêu chí:**

1. Gần core value — **5/5**.
2. Có thể lặp lại — **5/5**.
3. Có thể quan sát — **5/5**.
4. Có ý nghĩa — **5/5**.
5. Có thể tác động — **5/5**.

### 02 — Action Nature Card + cadence

| Thành phần | Câu trả lời |
|---|---|
| Actor | Recruiter × requisition active; applicant là người bị tác động |
| Intent | Giảm backlog và xử lý đúng application cần human attention trong SLA |
| Trigger | Application pass completeness/scope check hoặc SLA sắp đến hạn; chủ yếu là event bên ngoài từ pipeline |
| Effort | Đọc evidence, đối chiếu job criteria, suy xét và ghi reason code |
| Value timing | Value xuất hiện ngay khi review hoàn tất; outcome tuyển dụng có thể trễ và phụ thuộc hiring team |
| State | Review record, evidence trace, next action, reason code, override và appeal state được lưu |
| Dependency | Job criteria approved, application eligible, queue volume, hiring window và quyền reviewer |
| Repeat condition | Application eligible mới hoặc queue/SLA của requisition active cần xử lý tiếp |

- **Dạng hành vi:** Workflow của team.
- **Kết luận cadence:** Đối với recruiter đang xử lý requisition active, core action hoàn tất qualified review cho application eligible thường xuất hiện theo từng application trong business day khi queue hoặc SLA yêu cầu vì workflow tuyển dụng phụ thuộc application và deadline, không phụ thuộc việc mở app. Do đó, nhịp đo phù hợp là theo từng application cho SLA ở cấp review, và cửa sổ 7 ngày ở cấp recruiter–requisition cho retention.
- **Nature vs nurture:** Application mới và SLA là nature; notification, digest và onboarding chỉ là nurture.

### 03 — Metric System

**Activation contract**

- **Start event:** `recruiter_requisition_eligible` — recruiter có quyền review và đã có application eligible.
- **Activation event:** `application_review_completed` — qualified core action đầu tiên, đủ evidence trace + human next action + reason code.
- **Time window:** 7 ngày kể từ start event. Active chỉ nghĩa là có dùng trong window, không đồng nghĩa đã activated.

**Metric stack**

| Tầng đo | Metric definition | Target/role |
|---|---|---|
| North Star | Qualified reviews per active recruiter–requisition–week; mỗi review đủ quality threshold, không auto-reject | ≥20/week; target provisional, cần baseline |
| Engagement | Frequency + depth: median qualified reviews/week + tỷ lệ review có evidence-grounded human decision | ≥3/week và ≥90%; tránh đếm click |
| Leading 1 | Evidence inspected rate — evidence là bước trước completion | ≥90%; dự báo khả năng đi tới core action |
| Leading 2 | Review completion rate — assist có đi tới value hay không | ≥80%; dự báo qualified review |
| Leading 3 | Queue-to-first-review SLA — demand được giải quyết đúng hạn | ≤2 business days; tạo lý do workflow lặp lại |
| Counter | Auto-rejection = 0; human-review coverage = 100%; subgroup recall gap ≤5pp; evidence trace completeness = 100% | Không trade-off guardrail để tăng NSM |

**Công thức NSM:** unit of value + quality threshold + frequency.

### 04 — Retention Definition

**Active ≠ activated:** active = có ít nhất một qualified review trong window; activated = first qualified review xảy ra trong 7 ngày từ start event và là mốc nhận value đầu tiên.

| Thành phần | Định nghĩa |
|---|---|
| Unit | Recruiter × requisition active |
| Cohort entry | `recruiter_requisition_eligible`: recruiter hoàn tất onboarding, có quyền truy cập requisition và có application eligible |
| Return event | `application_review_completed` đạt quality threshold |
| Window | 7 ngày lịch liên tiếp, báo cáo W1/W2/W4; bỏ qua window không có queue eligible |
| Threshold | ≥3 qualified reviews/window |
| Segment | Role family, market VN/EU, recruiter tenure, queue volume band, AI recommendation available/unavailable |

**Ba mốc so sánh:**

1. Natural cycle: theo từng application/SLA trong business day.
2. Cohort đúng segment: so W1/W2/W4 giữa role family, market, tenure và queue volume band.
3. Benchmark category: baseline của B2B recruiting workflow pilot; chưa dùng benchmark consumer D7.

### 05 — Product Loop

- **Loại loop:** Workflow.
- **Reason to return không cần notification:** requisition còn active, application eligible mới vào queue hoặc SLA sắp đến hạn.
- **Chu kỳ 1:** Application eligible/SLA → recruiter hoàn tất qualified review → next action rõ và queue giảm → evidence trace, reason code, human review record được lưu.
- **Chu kỳ 2:** Application eligible/SLA tiếp theo → recruiter thực hiện qualified review tiếp theo → workflow tiếp tục được xử lý đúng SLA.

**Metric hypothesis:** Nếu loop này hoạt động, `qualified reviews per active recruiter–requisition–week` sẽ tăng và `queue-to-first-review SLA` sẽ giảm trong 4 tuần pilot, vì mỗi review hoàn tất vừa giải phóng queue vừa lưu evidence/reason state cho lần xử lý tiếp theo.

### 06 — Tracking nhanh

| Tên event | Ý nghĩa | Thời điểm ghi nhận | Metric sử dụng |
|---|---|---|---|
| `recruiter_requisition_eligible` | Recruiter có quyền và có queue eligible để nhận value | Khi quyền review và eligible queue cùng sẵn sàng | Activation start, cohort entry |
| `application_eligible` | Application pass completeness/scope check và được đưa vào queue | Khi eligibility state chuyển sang true | Queue volume, SLA, retention denominator |
| `review_started` | Recruiter thực sự bắt đầu đọc một application | Khi review session bắt đầu, không phải khi mở dashboard | Funnel, time-to-first-review |
| `evidence_inspected` | Recruiter mở/confirm một evidence item | Khi evidence item được render và recruiter xác nhận | Evidence inspected rate |
| `review_completed` | Qualified human review hoàn tất với next action + reason code | Chỉ khi submit thành công và đủ quality threshold | NSM, activation, engagement |
| `appeal_or_override_recorded` | Override hoặc appeal đã được ghi nhận trong audit workflow | Khi record persist với resolution/reason | Appeal rate, override rate, trace quality |
| `fallback_used` | Workflow chuyển sang manual fallback | Khi fallback được kích hoạt và lý do được lưu | Fallback rate, counter-metric |
| `safety_monitoring_completed` | Monitoring đã tính auto-reject, human coverage và subgroup recall gap | Khi mỗi kỳ monitoring ghi snapshot có denominator và segment | Counter-metrics |

**Acceptance criteria:**

1. Với mỗi application/review, `review_completed` chỉ ghi khi hành vi thật sự hoàn tất — không bắn khi recruiter mới bấm nút.
2. Reload, retry hoặc autosave không tạo event trùng; dùng idempotency key theo `review_id` và state transition.

### 07 — Revision

- Giữ cửa sổ 7 ngày vì đây là window phân tích phù hợp workflow tuyển dụng, không phải nhịp notification.
- Thêm `safety_monitoring_completed` để auto-reject và subgroup recall gap có nguồn đo rõ.
- Target `≥20/week` và `≥3/week` là provisional, chưa phải benchmark; cần thay bằng baseline pilot trước khi ra quyết định.
- Làm rõ loop có hai chu kỳ và reason to return đến từ application/SLA.

