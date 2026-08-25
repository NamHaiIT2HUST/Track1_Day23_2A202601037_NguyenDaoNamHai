# AI Support Log

## AI đã giúp tôi ở đâu?

Codex hỗ trợ brainstorm ứng viên core action, đặt câu hỏi phản biện để phân
biệt UI action với system output, gợi ý event names và acceptance criteria,
biên tập Metrics Pack thành HTML, và kiểm tra cấu trúc HTML/Gate 1–5.

## AI sai, hời hợt hoặc đề xuất metric sai nature ở đâu?

Bản nháp đầu dễ biến cửa sổ 7 ngày thành “natural cadence”, dùng target
`≥20/week` và `≥3/week` khi chưa có baseline, và loop ban đầu chưa thể hiện rõ
hai chu kỳ. Các con số này không phải benchmark thực tế và không được dùng như
số liệu tham khảo.

## Tôi đã tự sửa hoặc quyết định lại điều gì?

Tôi chốt loop là workflow/event-response; tách trigger application/SLA khỏi
retention window 7 ngày; giữ target ở trạng thái provisional; thêm
`safety_monitoring_completed`, metric–event coverage và acceptance criteria
chống event bắn sớm hoặc bị ghi trùng. Core action, cadence, rationale và
metric hypothesis cần được tôi tự bảo vệ trước coach.
