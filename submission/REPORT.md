# Báo cáo Day 25: SRE cho dịch vụ LLM

Họ tên: Nguyễn Hoa Thanh Tùng · MSSV: 2A202603519 · Máy đo (CPU, số lõi, OS, Python): Intel Xeon E5-2682 v4 @ 2.50 GHz, 16 lõi / 32 luồng, Windows 10 Pro 22H2 (build 19045), Python 3.12.5 (64-bit).

Mọi số liệu dẫn kèm đường dẫn tệp trong `results/`.

## Phần A: SLI, SLO và baseline

**A1.** SLI đã chọn và lý do tách TTFT/TPOT: Mình chọn p95 TTFT làm SLI độ trễ, với SLO là p95 TTFT ≤ 800 ms. TTFT đo thời gian người dùng chờ token đầu tiên, còn TPOT đo thời gian trung bình cho mỗi token tiếp theo. Mình theo dõi riêng hai chỉ số vì câu trả lời có thể bắt đầu nhanh nhưng sinh các token sau chậm. Để đo độ khả dụng, mình dùng success_rate, tức tỷ lệ request trả về HTTP 200 trên tổng số request. SLO khả dụng là ít nhất 99% trong 30 ngày.

**A2.** p95 TTFT tự tính và so với `results/baseline.json`: Mình sắp xếp các giá trị TTFT của 118 request thành công trong results/baseline.requests.jsonl theo thứ tự tăng dần và tính được p95 TTFT là 172,0 ms. Kết quả khớp với ttft_ms.p95 trong results/baseline.json. Lần đo baseline này đạt SLO độ trễ vì 172,0 ms ≤ 800 ms.

**A3.** Error budget 30 ngày (phút, số request lỗi ở 300 req/phút): Theo submission/slo.json, SLO khả dụng là 99% trong 30 ngày, nên mình có ngân sách lỗi bằng 1%. Trong 30 ngày có 30 × 24 × 60 = 43.200 phút. Với lưu lượng đều 300 request/phút, ngân sách lỗi tương đương 432 phút (43.200 × 1%) hoặc 129.600 request lỗi (43.200 × 300 × 1%).

## Phần B: Resilience dưới chaos

**B1.** Bảng trước/sau theo từng hook:

| Thay đổi | errors: success / p95 / amp | outage: success / p95 / amp | ratelimit: success / p95 / amp |
|---|---|---|---|
| starter (`results/before/chaos.json`) | 0.7681 / 172.0 ms / 1.0 | 0.0 / N/A / 1.0 | 0.8519 / 187.0 ms / 1.0 |
| Retry 503, tối đa 2 lượt/model | 0.913 / 187.0 ms / 1.188 | 0.0 / N/A / 2.0 | 0.8519 / 188.0 ms / 1.0 |
| Retry 503 + full jitter | 0.942 / 219.0 ms / 1.232 | 0.0 / N/A / 2.0 | 0.8519 / 203.0 ms / 1.0 |
| Retry 503 + full jitter + fallback | 1.0 / 203.0 ms / 1.29 | 1.0 / 141.0 ms / 3.0 | 0.8519 / 203.0 ms / 1.16 |
| Retry 503 + full jitter + fallback + circuit breaker (`results/cp2/chaos.json`) | 1.0 / 203.0 ms / 1.29 | 1.0 / 125.0 ms / 1.203 | 0.8519 / 218.0 ms / 1.074 |

**B2.** Status được retry và lý do: Mình chỉ retry trên cùng model khi provider trả về HTTP 503, vì dịch vụ có thể tạm thời quá tải và phục hồi ở lần gọi sau. Mình giới hạn một lần thử lại với full jitter để tránh nhiều request cùng gửi lại một lúc. Với 400 (request không hợp lệ) và 401 (xác thực thất bại), gửi lại nguyên request vẫn giữ nguyên nguyên nhân lỗi và tạo thêm tải cho provider. Với 429, provider đã báo chạm giới hạn tốc độ, nên chính sách hiện tại bỏ qua lượt retry trên cùng model. Nếu còn model dự phòng, gateway có thể chuyển sang model đó.

**B3.** Đánh đổi `retry-after` với TTFT ở `ratelimit`: 
Khi provider trả về 429, mình chọn bỏ qua lượt retry trên cùng model để ưu tiên thời gian phản hồi. Trong lab, retry-after tối thiểu là 1 giây. Nếu chờ rồi thử lại, request có thể thành công khi hạn mức được cấp lại, nhưng riêng thời gian chờ 1.000 ms đã vượt mục tiêu TTFT 800 ms cho request đó. Trong lượt ratelimit ở results/cp2/chaos.json, 69/81 request thành công (85,19%), 12 request kết thúc với 429 và p95 TTFT của các request thành công là 218 ms. Mình chấp nhận tỷ lệ thành công thấp hơn mục tiêu 99% trong kịch bản này để tránh kéo dài thời gian chờ của người dùng.

## Phần C: Công bằng giữa tenant và load shedding

**C1.** Cách chọn `tenant_rate_per_s`, `tenant_burst`

Provider có 6 slot và công suất ước tính khoảng 15 request/giây, tương đương khoảng 0,4 giây phục vụ mỗi request khi các slot đều bận. Mình chọn `tenant_rate_per_s = 8` cho mỗi tenant. Khi `noisy` gửi 30 request/giây còn `shop` gửi trung bình 5 request/giây, tải được nhận về lâu dài dự kiến khoảng 8 + 5 = 13 request/giây, thấp hơn công suất ước tính. Mình chọn `tenant_burst = 6` để một tenant có bucket đầy được gửi ngay một cụm tối đa 6 request, tương ứng số slot của provider. Trong lượt chỉ bật token bucket, cả 36 request của `shop` đều thành công với TTFT trong ngưỡng 800 ms (`results/bucket/fairness.json`).

**C2.** 503 sớm so với xếp hàng, số `shop`/`noisy` trước và sau

| Lượt đo | good_rate của shop | p95 TTFT của shop | good_rate của noisy | p95 TTFT của noisy |
|---|---:|---:|---:|---:|
| Ban đầu (`results/before/fairness.json`) | 11,11% | 9.953 ms | 5,57% | 9.922 ms |
| Chỉ bật token bucket (`results/bucket/fairness.json`) | 100% | 375 ms | 27,87% | 375 ms |
| Thêm load shedding (`results/fairness.json`) | 100% | 297 ms | 27,21% | 219 ms |

Ban đầu, 35/36 request của `shop` thành công nhưng chỉ 4/36 nhận được token đầu tiên trong 800 ms. Token bucket đã giúp cả 36/36 request đạt ngưỡng. Mình đặt thêm `max_inflight = 10` để gateway trả 503 sớm khi đã có 10 request đang xử lý. Một request bị từ chối sớm sẽ tránh được thời gian chờ và giảm áp lực lên hàng đợi của các request đã nhận. Trong lượt cuối, `shop` vẫn đạt 36/36. Trong 305 request của `noisy`, có 83 request thành công, 220 request nhận 429 và 2 request nhận 503 do load shedding (`results/fairness.requests.jsonl`).

**C3.** Token bucket khi có nhiều replica và bản production: Khi gateway chạy 3 replica, mỗi replica giữ một token bucket riêng cho cùng tenant. Với cấu hình hiện tại, nếu request được phân bố đều, giới hạn tổng có thể tăng từ 8 lên 24 request/giây và burst có thể tăng từ 6 lên 18 request. Trong production, mình sẽ lưu trạng thái bucket theo tenant trong Redis để các replica cùng dùng một hạn mức. Mình dùng một Lua script để nạp lại, kiểm tra và trừ token trong một thao tác nguyên tử, tránh trường hợp hai replica cùng tiêu phần hạn mức còn lại. Với dịch vụ LLM, mình cũng sẽ tính hạn mức theo số token đầu vào và đầu ra vì hai request có thể tiêu tốn tài nguyên rất khác nhau. Khi nhận request, mình có thể tính ngay token đầu vào, tạm giữ hạn mức cho đầu ra rồi đối soát theo số token thực tế khi sinh xong.


## Phần D: Capacity, đầu gối, Little's law

**D1.** Đầu gối trước và sau, goodput theo offered:

| Tải gửi vào | Goodput starter | Goodput sau CP3 |
|---:|---:|---:|
| 4 | 3,50 | 3,50 |
| 8 | 6,33 | 6,33 |
| 12 | 11,83 | 11,50 |
| 16 | 16,17 | 15,67 |
| 20 | 6,83 | 15,50 |
| 24 | 7,00 | 15,67 |
| 28 | 3,17 | 16,17 |

Mình xác định đầu gối là bậc tải đầu tiên có good_rate dưới 99%. Đầu gối của starter là 16 request/giây, còn sau CP3 là 12 request/giây. Policy sau CP3 bắt đầu từ chối một số request sớm hơn nhưng giữ được goodput khi tải cao. Ở bậc 28 request/giây, starter xử lý thành công cả 177 request nhưng chỉ 19 request đạt ngưỡng TTFT 800 ms. Sau CP3, 97/177 request thành công và cả 97 đều đạt ngưỡng. Vì vậy, goodput ở bậc này tăng từ 3,17 lên 16,17 request/giây (results/before/ramp.csv, results/ramp.csv).

**D2.** Kiểm Little's law: Mình dùng định luật Little L = λ × W. Khi cả 6 slot của provider đều bận, thông lượng tối đa ước tính là λ ≈ 6 / W. Từ 137 request thành công trong results/cp1/baseline.requests.jsonl, mình đo được total_ms trung bình là 409,22 ms, tức khoảng 0,409 giây/request. Công suất ước tính là 6 / 0,409 ≈ 14,66 request/giây. Goodput đỉnh đo được trong results/ramp_meta.json là 16,17 request/giây. Hai giá trị chênh khoảng 10%. Phép tính chỉ là ước lượng vì total_ms ở gateway có thể bao gồm thời gian chờ và chi phí HTTP, còn goodput đỉnh được đo trong một bậc tải dài 6 giây.

**D3.** Số replica cho 60 req/s và giả định: Mình chọn triển khai ban đầu 8 replica provider và 8 replica gateway, theo giả định mỗi gateway ghép với một provider 6 slot và bộ cân bằng tải chia đều request. Trong results/ramp.csv, một cặp gateway–provider đạt good_rate = 100% ở tải gửi vào 8 request/giây; tại 12 request/giây, tỷ lệ này giảm còn 97,18%. Lấy 8 request/giây làm mốc, mình cần ceil(60 / 8) = 8 cặp. Mỗi cặp khi đó nhận trung bình 7,5 request/giây. Ước tính này giả định request có độ dài tương tự bài đo, hạn mức theo tenant được điều chỉnh cho tải mới và không có nút thắt dùng chung. Số gateway dựa trên giả định ghép cặp 1:1 vì bài lab chưa đo riêng công suất gateway. Mình sẽ kiểm chứng bằng lượt tải 60 request/giây trên toàn cụm trước khi kết luận hệ thống đạt SLO.

## Phần E: Cảnh báo, runbook, postmortem

**E1.** Ngưỡng và % budget mỗi rule: Mình tính phần trăm ngân sách lỗi 30 ngày theo công thức burn_rate × thời lượng cửa sổ dài / 720 giờ × 100%, giả sử lưu lượng đều. Với page-fast, burn rate 14,4 duy trì trong 1 giờ sẽ tiêu 2% ngân sách. Với page-slow, burn rate 6 trong 6 giờ sẽ tiêu 5%. Với ticket-chronic, burn rate 1 trong 72 giờ sẽ tiêu 10%. Mình dùng cửa sổ dài để nhận biết lỗi đã kéo dài đủ lâu và cửa sổ ngắn để xác nhận lỗi vẫn tiếp diễn. Trong lượt mô phỏng, hai sự cố cần page đều được phát hiện, chronic chỉ tạo ticket và số page nhiễu bằng 0 (submission/alerts.json, results/alerts.json).

**E2.** Runbook cảnh báo page nhanh: 1. Xác nhận cảnh báo. Khi nhận page-fast, mình ghi giờ nhận cảnh báo và kiểm tra burn rate ở cả cửa sổ 60 phút và 5 phút. Với SLO khả dụng 99%, ngưỡng burn rate 14,4 tương ứng tỷ lệ lỗi 14,4%. Mình xem tổng số request, tỷ lệ lỗi và tenant bị ảnh hưởng trong cùng khoảng thời gian.

2. Khoanh vùng. Mình nhóm log request theo tenant, status và reason. tenant_rate_limit cho biết gateway đã giới hạn tenant; shed cho biết gateway đã từ chối sớm vì quá tải; provider_503 là dấu hiệu lỗi từ provider. Mình chọn một request lỗi, dùng correlation_id để tìm span có cùng trace_id, rồi kiểm tra attempts, model và fallback.

3. Giảm tác động. Nếu lỗi tập trung ở model chính, mình kiểm tra circuit breaker và tình trạng model dự phòng trước khi chuyển thêm tải sang fallback. Nếu một tenant chiếm phần lớn tải, mình siết bucket của tenant đó. Nếu gateway vẫn quá tải, mình dùng max_inflight để giới hạn số request đang xử lý. Sau mỗi thay đổi, mình kiểm tra lại tỷ lệ lỗi, good_rate và p95 TTFT của tenant bị ảnh hưởng trước khi thực hiện thay đổi kế tiếp.

4. Chuyển cấp và đóng sự cố. Mình báo người phụ trách provider ngay nếu cả model chính và fallback đều lỗi. Nếu đã áp dụng biện pháp giảm thiểu mà tỷ lệ lỗi trong cửa sổ 5 phút vẫn tăng, mình gọi thêm người trực SRE. Mình đóng sự cố khi cảnh báo đã ngừng, tỷ lệ lỗi 5 phút trở về dưới 1% và duy trì qua hai cửa sổ 5 phút liên tiếp. Mình ghi lại thời điểm phục hồi, biện pháp có tác dụng và phần ngân sách lỗi đã tiêu.

**E3.** Postmortem sự cố `fast_burn` (≤ 1 trang): Tóm tắt và tác động. Sự cố fast_burn kéo dài 60 phút với tỷ lệ lỗi mô phỏng 25%. Trong một giờ, sự cố tiêu 4,66% ngân sách lỗi của cả chu kỳ 30 ngày.

Timeline. Phút 7.800, tỷ lệ lỗi bắt đầu tăng. Phút 7.834, hệ thống phát page, sau 34 phút kể từ khi sự cố bắt đầu. Phút 7.860, giai đoạn lỗi mô phỏng kết thúc.

Nguyên nhân giả định. Một khả năng là provider của model chính trả lỗi tạm thời trên một phần lưu lượng. Để kiểm chứng, mình cần đối chiếu tỷ lệ lỗi theo model và reason trong khoảng sự cố, rồi kiểm tra các span tương ứng. Dữ liệu replay chỉ cho biết tỷ lệ lỗi tổng hợp nên nguyên nhân này vẫn là giả thuyết.

Điều làm tốt và điểm cần cải thiện. Cảnh báo phát hiện fast_burn, đồng thời tránh gọi người trực vì blip. Toàn bộ lượt replay có noise_pages = 0. Điểm cần cải thiện là độ trễ phát hiện: đến khi phát page, 34 trong 60 phút sự cố đã trôi qua.

Việc tiếp theo. Người phụ trách cảnh báo SRE sẽ thử các cặp cửa sổ trên cùng bộ replay 30 ngày, so sánh với mốc phát hiện 34 phút và kiểm tra noise_pages trước khi đổi luật. Người phụ trách gateway sẽ bổ sung biểu đồ lỗi theo model và reason, kèm liên kết từ request sang trace để người trực kiểm chứng giả thuyết provider ngay khi nhận cảnh báo.

## Ghi chú dùng AI

Mình dùng ChatGPT (Codex) để giải thích yêu cầu từng checkpoint. Mình trực tiếp chỉnh sửa policy, chạy các kịch bản trên máy và dùng kết quả thực đo để hoàn thiện bài.