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
| starter (`results/before/chaos.json`) | _(điền)_ | _(điền)_ | _(điền)_ |
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

**B2.** Status được retry và lý do: _(điền)_

**B3.** Đánh đổi `retry-after` với TTFT ở `ratelimit`: _(điền)_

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
