# Báo cáo Day 25: SRE cho dịch vụ LLM

Họ tên: _(điền)_ · MSSV: _(điền)_ · Máy đo (CPU, số lõi, OS, Python): _(điền)_

Mọi số liệu dẫn kèm đường dẫn tệp trong `results/`.

## Phần A: SLI, SLO và baseline

**A1.** SLI đã chọn và lý do tách TTFT/TPOT: Mình chọn p95 TTFT làm SLI độ trễ, với SLO là p95 TTFT ≤ 800 ms. TTFT đo thời gian người dùng chờ token đầu tiên, còn TPOT đo thời gian trung bình cho mỗi token tiếp theo. Mình theo dõi riêng hai chỉ số vì câu trả lời có thể bắt đầu nhanh nhưng sinh các token sau chậm. Để đo độ khả dụng, mình dùng success_rate, tức tỷ lệ request trả về HTTP 200 trên tổng số request. SLO khả dụng là ít nhất 99% trong 30 ngày.

**A2.** p95 TTFT tự tính và so với `results/baseline.json`: Mình sắp xếp các giá trị TTFT của 137 request thành công trong results/baseline.requests.jsonl theo thứ tự tăng dần và tính được p95 TTFT là 187,0 ms. Kết quả khớp với ttft_ms.p95 trong results/baseline.json. Lần đo baseline này đạt SLO độ trễ vì 187,0 ms ≤ 800 ms.

**A3.** Error budget 30 ngày (phút, số request lỗi ở 300 req/phút): Theo submission/slo.json, SLO khả dụng là 99% trong 30 ngày, nên mình có ngân sách lỗi bằng 1%. Trong 30 ngày có 30 × 24 × 60 = 43.200 phút. Với lưu lượng đều 300 request/phút, ngân sách lỗi tương đương 432 phút (43.200 × 1%) hoặc 129.600 request lỗi (43.200 × 300 × 1%).

## Phần B: Resilience dưới chaos

**B1.** Bảng trước/sau theo từng hook:

| Thay đổi | errors: success / p95 / amp | outage: success / p95 / amp | ratelimit: success / p95 / amp |
|---|---|---|---|
| starter (`results/before/chaos.json`) | 0.7681 / 172.0 ms / 1.0 | 0.0 / N/A / 1.0 | 0.8519 / 187.0 ms / 1.0 |
| Retry 503, tối đa 2 lượt/model | 0.913 / 187.0 ms / 1.188 | 0.0 / N/A / 2.0 | 0.8519 / 188.0 ms / 1.0 |
| Retry 503 + full jitter | 0.942 / 219.0 ms / 1.232 | 0.0 / N/A / 2.0 | 0.8519 / 203.0 ms / 1.0 |
| Retry 503 + full jitter + fallback | 1.0 / 203.0 ms / 1.29 | 1.0 / 141.0 ms / 3.0 | 0.8519 / 203.0 ms / 1.16 |
| Retry 503 + full jitter + fallback + circuit breaker | 1.0 / 203.0 ms / 1.29 | 1.0 / 125.0 ms / 1.203 | 0.8519 / 218.0 ms / 1.074 |

**B2.** Status được retry và lý do: Mình chỉ retry trên cùng model khi provider trả về HTTP 503, vì dịch vụ có thể tạm thời quá tải và phục hồi ở lần gọi sau. Mình giới hạn một lần thử lại với full jitter để tránh nhiều request cùng gửi lại một lúc. Với 400 (request không hợp lệ) và 401 (xác thực thất bại), gửi lại nguyên request vẫn giữ nguyên nguyên nhân lỗi và tạo thêm tải cho provider. Với 429, provider đã báo chạm giới hạn tốc độ, nên chính sách hiện tại bỏ qua lượt retry trên cùng model. Nếu còn model dự phòng, gateway có thể chuyển sang model đó.

**B3.** Đánh đổi `retry-after` với TTFT ở `ratelimit`: 
Khi provider trả về 429, mình chọn bỏ qua lượt retry trên cùng model để ưu tiên thời gian phản hồi. Trong lab, retry-after tối thiểu là 1 giây. Nếu chờ rồi thử lại, request có thể thành công khi hạn mức được cấp lại, nhưng riêng thời gian chờ 1.000 ms đã vượt mục tiêu TTFT 800 ms cho request đó. Trong lượt ratelimit ở results/chaos.json, 69/81 request thành công (85,19%), 12 request kết thúc với 429 và p95 TTFT của các request thành công là 218 ms. Mình chấp nhận tỷ lệ thành công thấp hơn mục tiêu 99% trong kịch bản này để tránh kéo dài thời gian chờ của người dùng.

## Phần C: Công bằng giữa tenant và load shedding

**C1.** Cách chọn `tenant_rate_per_s`, `tenant_burst`: _(điền)_

**C2.** 503 sớm so với xếp hàng, số `shop`/`noisy` trước và sau: _(điền)_

**C3.** Token bucket khi có nhiều replica và bản production: _(điền)_

## Phần D: Capacity, đầu gối, Little's law

**D1.** Đầu gối trước và sau, goodput theo offered: _(điền)_

**D2.** Kiểm Little's law: _(điền)_

**D3.** Số replica cho 60 req/s và giả định: _(điền)_

## Phần E: Cảnh báo, runbook, postmortem

**E1.** Ngưỡng và % budget mỗi rule: _(điền)_

**E2.** Runbook cảnh báo page nhanh: _(điền)_

**E3.** Postmortem sự cố `fast_burn` (≤ 1 trang): _(điền)_

## Ghi chú dùng AI

_(điền)_
