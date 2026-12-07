# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Tào Quang Vinh · MSSV: 2A202604081 · Mã học viên (`--team`): 2A202604081

Máy đo: CPU Intel Core i5-11400H @ 2.70 GHz, số lõi 6 lõi / 12 luồng, RAM mỗi engine giới hạn 3 GB (`mem_limit: 3g`), hệ điều hành Windows + Docker Desktop (WSL2), compose dùng `compose.yaml` (mỗi engine 4 lõi ghim bằng `cpuset`; `server_cores` đo được tối đa ≈ 3,95 trong `results/ramp.csv`).

Quy ước: mọi con số lấy từ `results/`. Sau mỗi số ghi tệp và dòng/tham số.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng POS/switch → cổng phê duyệt (vào + ra) | 20 | Hai chặng mạng qua switch thẻ, TLS, hàng đợi gateway |
| Kiểm tra thẻ, hạn mức, số dư (core banking) | 15 | Đọc bản ghi tài khoản, khoá lạc quan |
| Tính feature trước giao dịch (velocity, số dư trước) | 10 | Đọc feature store online theo `customer_id` |
| Rule engine | 10 | Vài trăm luật tĩnh, chạy trong bộ nhớ |
| **Tra vector (top-k hàng xóm)** | **≤ 25 (p99)** | Bước nặng nhất về CPU, phụ thuộc kích thước bộ nhớ và mức đồng thời |
| Model chấm điểm (kết hợp điểm kNN + feature) | 10 | Model cây/GBDT, inference CPU |
| Ghi log/audit bất đồng bộ + dự phòng | 10 | Ghi hàng đợi log; phần còn lại là biên an toàn cho GC, retry |
| **Tổng** | **100** | |

Tra vector nhận 25 ms vì đây là bước có độ trễ biến động nhất (phụ thuộc tải, cấu hình index, lọc chi nhánh) nên cần phần lớn nhất; các bước còn lại là tra khoá hoặc tính toán cố định.

Vì sao SLO đặt trên p99 chứ không phải trung bình: mỗi giao dịch là một khách hàng đang đứng ở quầy; trung bình che mất đuôi. Ví dụ ở `results/ramp.csv` (lần chạy 18:36, conc=32): `mean_ms` = 15,46 nhưng `p99_ms` = 41,06, tức 1% giao dịch vượt ngân sách gấp 1,6 lần dù trung bình trông "đạt". Ở 2 000 TPS, 1% là 20 giao dịch/giây rơi sang giám sát bất đồng bộ, đúng lúc gian lận lọt qua. Ngoài ra một giao dịch đi qua nhiều bước nối tiếp nên đuôi của từng bước cộng dồn: muốn cả luồng ổn định thì từng bước phải bị chặn ở đuôi.

**A2.** p50 và p99 của exact search trên PaySim (`results/fraud.csv`, dòng `index=none`, `setting=exact`): p50 = 12,171 ms, p99 = 14,421 ms ở 1 client (~70 000 dòng × 10 chiều).

Có cần ANN ở quy mô này không: **về độ trễ thì chưa**, 14,4 ms < 25 ms. Nhưng exact quét toàn bảng nên chi phí tăng tuyến tính theo số dòng: p99 ≈ 14,4 ms × N / 70 000. Chạm 25 ms khi N ≈ 70 000 × 25 / 14,4 ≈ **120 000 dòng**; ở 1 triệu dòng p99 ≈ 200 ms; 100 triệu ≈ 20 s. Ngoài ra exact tốn ~12 ms CPU cho mỗi truy vấn, tức một lõi chỉ phục vụ ~80 truy vấn/s; 2 000 TPS cần ~25 lõi chỉ cho phép quét. Vì vậy từ quy mô **~10⁵ dòng (hoặc khi tải đồng thời cao)** thì bắt buộc phải có ANN. So sánh: HNSW m=16 trên cùng dữ liệu có p50 0,7–0,9 ms (`results/fraud.csv`, dòng `hnsw`, `ef_search=10..40`), rẻ hơn ~15 lần về CPU.

**A3.** Đầu gối trong `results/ramp.csv` và `results/ramp.png` (`pg-hnsw`, `ef_search=40`, lần chạy 18:35–18:36):

| conc | QPS | mean (ms) | p99 (ms) | L = X·R |
|---:|---:|---:|---:|---:|
| 1 | 376,2 | 2,66 | 13,22 | 1,0 |
| 2 | 937,8 | 2,13 | 3,75 | 2,0 |
| 4 | 1 696,4 | 2,36 | 3,91 | 4,0 |
| 8 | 2 128,4 | 3,76 | 8,21 | 8,0 |
| 16 | 2 115,9 | 7,57 | 16,87 | 16,02 |
| 32 | 2 072,6 | 15,46 | 41,06 | 32,04 |
| 64 | 2 059,7 | 31,23 | 142,96 | 64,32 |

Đầu gối ở **conc = 8**: QPS tăng gần tuyến tính tới 8 client (~2 128 QPS, `server_cores` = 3,8/4 lõi), sau đó đi ngang ~2 100 QPS còn mean và p99 tăng gấp đôi mỗi lần gấp đôi client. Đó là dấu hiệu CPU đã bão hoà, thêm client chỉ thêm hàng đợi.

Kiểm Little: `littles_L` = X × R khớp `conc` ở mọi mức (16,02 ở conc=16; 32,04 ở conc=32), ví dụ 2 115,9 QPS × 7,57 ms = 16,02. Little đúng cả sau đầu gối vì hệ là closed loop: số yêu cầu trong hệ luôn bằng số client; điều thay đổi là R tăng do xếp hàng, X không tăng nữa. Lần chạy đầu (18:12–18:13) có p99 98,81 ms ở conc=16 và `errors` = 32/64 ở conc=32/64 dù `server_cores` chỉ 3,39 và 3,46 ở conc=16/32 (3,83 ở conc=64); tôi coi đó là nhiễu do máy đang chạy việc khác và đã đo lại; lần hai sạch (0 lỗi).

Số replica cho 2 000 TPS: một replica giữ p99 ≤ 25 ms được tới conc=16 với 2 115,9 QPS (p99 16,87 ms), còn conc=32 đã vượt (41,06 ms). Nếu chạy sát 2 116 QPS thì không còn biên cho đuôi và dao động (B2 cho thấy QPS dao động ±10–40%). Tôi lấy mức an toàn ≈ 70% QPS đầu gối: 0,7 × 2 128 ≈ 1 490 QPS/replica → 2 000 / 1 490 = 1,34 → **2 replica**, cộng **1 replica dự phòng (N+1)** để một node hỏng hoặc đang rebuild index vẫn đạt SLO → **3 replica** như máy của tôi (mỗi replica 4 lõi).

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (`results/sweep.csv`, sweep ở conc=8; `results/state.json`). Kèm `results/pareto.png`.

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| `pg-hnsw` (HNSW float32) | `""` (m=16, ef_construction=64) | 69,3 | 371,1 (index) | 882,4 | `ef_search=20` | 0,9056 | 2 379,5 |
| `pg-vchordrq` (IVF + RaBitQ) | `""` (lists=300, build_threads=4) | 16,4 | 394,3 | 880,2 | `probes=10` | 0,9052 | 1 629,9 |
| `qd-int8` (Qdrant HNSW + int8) | `""` (m=16, ef_construct=64) | 12,1 | 402,0 (disk) | 563,0 | `ef=32` | 0,9072 | 2 043,8 |

VectorChord so với HNSW: build nhanh hơn **69,3 / 16,4 ≈ 4,2 lần** (IVF chỉ cần k-means trên tâm cụm và gán vector, không phải chèn từng điểm vào đồ thị). Cái giá: (i) ở cùng recall ~0,905 QPS thấp hơn ~31% (1 629,9 so với 2 379,5) vì mỗi truy vấn phải quét toàn bộ 10 cụm rồi chấm lại; (ii) recall ở núm thấp rất kém (`probes=1` → 0,4962) vì vector gần nhất có thể nằm ở cụm lân cận; (iii) tâm cụm học từ phân phối lúc build, dữ liệu trôi thì phải train lại (xem B3d). `qd-int8` tốn ít RAM nhất (563 MB so với ~880 MB) vì vector lượng tử hoá int8 nhỏ hơn 4 lần so với float32, vector gốc chỉ dùng để rescore.

`halfvec`: tôi **không** build `pg-halfvec` nên không có số đo. Theo cơ chế, float16 giảm kích thước vector/index khoảng một nửa (2 B thay vì 4 B mỗi chiều), và QPS có thể tăng vì mỗi bước duyệt đồ thị đọc ít trang/bộ nhớ hơn, cache trúng nhiều hơn; nhưng đây là suy luận, không phải số đo trong `results/`.

**B2.** Chạy lại cùng một điểm (cấu hình: `pg-vchordrq`, `probes=10`, conc=8; `results/sweep.csv` các dòng 17:34:22, 17:37:23, 17:37:38, 17:37:53, 18:09:49, 18:10:16):
QPS lần lượt 1 629,9 · 1 726,2 · 1 695,0 · 1 014,2 · 1 892,4 · 1 907,4; recall cả 6 lần đều **0,9052**.

- Recall **không dao động** (truy vấn và index cố định, IVF tất định).
- QPS dao động mạnh: bỏ lần ngoại lai 1 014,2 (p99 35,88 ms, `server_cores` chỉ 3,06, có việc khác chen CPU) thì vẫn từ 1 629,9 tới 1 907,4, chênh ~17%; tính cả ngoại lai thì gần 2 lần.
- Khác biệt tối thiểu đáng tin giữa hai cấu hình: về QPS cần **> ~20%** và lặp lại ở ≥ 3 lần chạy (lấy trung vị, không lấy một lần); về recall thì chênh ~0,01 đã đáng tin vì recall không nhiễu. Ví dụ `qd-int8 ef=64` (2 023,2 QPS) so với `ef=32` (2 043,8) chênh 1%, tức không phân biệt được về QPS, chỉ khác ở recall (0,952 so với 0,9072).

**B3.** Bảng PaySim (`results/fraud.csv`, k=10; exact: catch@1% = 0,8915, AUC = 0,9796). Mỗi cấu hình HNSW chạy 2 lần build (hai giá trị trong ô là lần 1 / lần 2):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| none | exact | 1,0 | 1,0 | 0,8915 | 0,9796 | 14,421 |
| hnsw m=16, efc=64 | ef_search=5 | 0,4764 / 0,4707 | 0,5006 / 0,5005 | 0,8681 / 0,8473 | 0,9635 / 0,9587 | 1,864 / 1,041 |
| hnsw m=16, efc=64 | ef_search=10 | 0,9483 / 0,9416 | 1,0 | 0,8749 / 0,846 | 0,9763 / 0,9734 | 2,024 / 1,874 |
| hnsw m=16, efc=64 | ef_search=40 | 0,9646 / 0,9664 | 1,0 | 0,8825 / 0,8767 | 0,9778 / 0,9777 | 2,4 / 1,367 |
| hnsw m=16, efc=64 | ef_search=100 | 0,9711 / 0,9795 | 1,0 | 0,8891 / 0,8897 | 0,9787 / 0,9795 | 2,704 / 1,766 |
| hnsw m=4, efc=16 | ef_search=5 | 0,408 / 0,4359 | 0,5005 / 0,5002 | 0,8639 / 0,8422 | 0,9561 / 0,9542 | 1,387 / 1,154 |
| hnsw m=4, efc=16 | ef_search=40 | 0,7435 / 0,8008 | 1,0 | 0,869 / 0,8749 | 0,9737 / 0,9741 | 1,827 / 1,147 |
| ivfflat lists=265 | probes=1 | 0,8787 | 0,9989 | 0,8926 | 0,9786 | 1,49 |
| ivfflat lists=265 | probes=2 | 0,9781 | 1,0 | 0,8906 | 0,9797 | 1,764 |
| ivfflat lists=265 | probes=8 | 1,0 | 1,0 | 0,8915 | 0,9796 | 2,712 |

- **B3a.** `fill` < 1 ở **HNSW `ef_search=5`** (fill 0,5006 với m=16, 0,5005 với m=4) và **IVFFlat `probes=1`** (0,9989). Với HNSW, `ef_search` là kích thước danh sách ứng viên; pgvector chỉ trả tối đa `ef_search` dòng, nên `ef_search=5` < k=10 thì mỗi truy vấn chỉ nhận 5 hàng xóm (fill ≈ 0,5). Với IVFFlat `probes=1`, một vài truy vấn rơi vào cụm có ít hơn 10 dòng nên trả thiếu. **Không có exception**: SQL vẫn thành công, chỉ trả ít dòng hơn `LIMIT`. Trong production phát hiện bằng metric **`rows_returned / k`** (histogram và tỉ lệ truy vấn có fill < 1) kèm cảnh báo khi tỉ lệ đó > 0, cộng một job shadow định kỳ so recall với exact trên mẫu truy vấn.
- **B3b.** So với exact (catch 0,8915):
  - (i) m=16, `ef_search=5`: recall giảm ~52% (1,0 → 0,47) mà catch@1% chỉ giảm 2,3–4,4 điểm (0,8681 / 0,8473).
  - (ii) m=4, `ef_search=40`: recall giảm 20–26% (0,7435 / 0,8008) mà catch giảm 1,7–2,3 điểm (0,869 / 0,8749).
  - Nhiễu giữa hai lần build cùng cấu hình đã lớn cỡ đó: m=16 `ef_search=10` có catch 0,8749 và 0,846 (chênh 2,9 điểm); `ef_search=5` chênh 2,1 điểm. Nghĩa là chênh lệch catch giữa (i) và (ii) **không vượt nhiễu build**, chỉ có recall là khác rõ.
  - Cơ chế: điểm gian lận lấy trọng số 1/(khoảng cách + 0,001), nên hàng xóm trùng hoặc rất gần nặng gấp hàng trăm/nghìn lần hàng xóm xa. Gian lận PaySim (TRANSFER rồi CASH_OUT rút sạch số dư) tạo cụm rất chặt trong không gian 10 chiều, nên 1–2 hàng xóm gần nhất gần như luôn được HNSW tìm thấy kể cả khi đồ thị thưa (m=4) hay danh sách ứng viên ngắn; những hàng xóm bị bỏ sót là hàng xóm xa, đóng góp rất nhỏ vào điểm. Recall đo việc lấy đủ cả 10 hàng xóm theo khoảng cách, còn catch chỉ phụ thuộc vài hàng xóm gần nhất. Hai cách làm recall giảm không giống nhau: `ef_search=5` cắt cụt còn 5 kết quả (AUC giảm rõ: 0,9587–0,9635), còn m=4 trả đủ 10 nhưng thay hàng xóm xa bằng hàng xóm xa hơn (AUC gần exact: 0,9737–0,9741).
  - Kết luận cho hội đồng: **đặt SLO trên cả hai**. recall@10 (≥ 0,90) là chỉ số kỹ thuật đo được liên tục bằng shadow exact, phát hiện ngay index hỏng hoặc fill < 1; catch@1% là chỉ số nghiệp vụ nhưng cần nhãn (trễ vài ngày) và nhiễu ±3 điểm giữa các lần build, nên dùng làm SLO theo tuần/khi đổi index. Chỉ đặt trên recall sẽ tối ưu quá mức, chỉ đặt trên catch thì phát hiện sự cố quá muộn.
- **B3c.** Exact p99 = 14,421 ms đã nằm trong 25 ms ở 1 client, nhưng ANN vẫn mua được: (1) CPU: HNSW p50 0,7–0,9 ms so với exact 12,2 ms, tức ~15 lần nhiều truy vấn hơn trên mỗi lõi, đúng thứ cần ở 2 000 TPS (A2: exact cần ~25 lõi); (2) đuôi dưới tải: exact chiếm lõi lâu nên đầu gối đến sớm hơn nhiều; (3) **khả năng mở rộng**: ở 100 triệu giao dịch exact ≈ 14,4 ms × 100 000 000 / 70 000 ≈ 20 s mỗi truy vấn, vượt ngân sách ~800 lần, chia shard cũng cần hàng nghìn lõi; HNSW tăng gần log(N) nên vẫn ở mức ms. Cái giá là catch giảm ~0–2 điểm (`ef_search=100`: 0,889 so với 0,8915), nhỏ hơn nhiễu build. Ngoài ra 100 triệu × 10 chiều × 4 B ≈ 4 GB (tính toán, không đo) vẫn vừa RAM; với embedding 768 chiều như Cohere thì ~300 GB (tính toán, không đo), khi đó phải có nén (int8/RaBitQ/PQ) hoặc DiskANN.
- **B3d.** Thống kê của tập dữ liệu do giảng viên phát, không phải số đo trong `results/` (`data/paysim/paysim-stats.json`, trường `fraud_rate_by_week`, in lại bằng `python lab.py bank-prepare`): tuần 0: 0,225%; tuần 1: 0,149%; tuần 2: 0,335%; tuần 3: 1,881%; tuần 4: 2,815%, tức tăng ~12,5 lần từ tuần 0 sang tuần 4. Bộ nhớ chỉ chứa giao dịch tới phân vị 70 của bước giờ, truy vấn là giao dịch sau đó. Nếu gian lận mới đổi hình thái (số tiền, nhịp thời gian) mà hồ sơ gian lận trong bộ nhớ đã "già" thì hàng xóm gần nhất của ca gian lận mới là giao dịch hợp lệ, catch giảm mà không có lỗi nào. Đó là lý do luật độ tươi ở Phần D yêu cầu ca gian lận vừa xác nhận phải tra được sau ≤ 2 s (`insert_lag_p99_s`): bộ nhớ phải cập nhật liên tục. Với index IVF (`pg-vchordrq`, IVFFlat), tâm cụm học lúc build cũng trôi theo phân phối mới nên phải train lại định kỳ; HNSW/Qdrant chèn tăng dần không có vấn đề này. Lab không đo trực tiếp độ trôi (luồng insert cùng phân phối với dữ liệu gốc), nên đây là lập luận, không phải số đo.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`, lần chạy 18:37:12–18:37:33, k=10, `ef_search=40`; p99 trong ngoặc là lần chạy lại 18:37:46–18:38:06):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (9,78%) | post-filter | 0,388 | 0,3693 | 2,846 (2,727) | 0 | HNSW index scan |
| 1 (9,78%) | iterative-strict | 1,0 | 0,927 | 9,25 (8,799) | 0 | HNSW index scan |
| 1 (9,78%) | iterative-relaxed | 1,0 | 0,939 | 2,334 (2,443) | 0 | HNSW index scan |
| 1 (9,78%) | exact-btree | 1,0 | 1,0 | 14,002 (12,9) | 0 | btree bitmap + sort |
| 1 (9,78%) | rls | 0,388 | 0,3693 | 4,903 (3,645) | 0 | HNSW index scan |
| 1 (9,78%) | rls-iterative | 1,0 | 0,927 | 11,301 (12,176) | 0 | HNSW index scan |
| 1 (9,78%) | qdrant | 1,0 | 1,0 | 5,191 (2,402) | 0 | filtered HNSW, 17 605 điểm |
| 18 (1,04%) | post-filter | 0,045 | 0,0447 | 1,791 (1,665) | 0 | HNSW index scan |
| 18 (1,04%) | iterative-strict | 1,0 | 0,9047 | 28,501 (24,185) | 0 | HNSW index scan |
| 18 (1,04%) | iterative-relaxed | 1,0 | 0,954 | 8,332 (7,142) | 0 | HNSW index scan |
| 18 (1,04%) | exact-btree | 1,0 | 1,0 | 3,983 (3,276) | 0 | btree bitmap + sort |
| 18 (1,04%) | rls | 0,045 | 0,0447 | 5,714 (4,635) | 0 | HNSW index scan |
| 18 (1,04%) | rls-iterative | 1,0 | 0,9047 | 28,486 (27,633) | 0 | HNSW index scan |
| 18 (1,04%) | qdrant | 1,0 | 1,0 | 3,644 (3,839) | 0 | payload-index scan (exact), 1 864 điểm |
| 95 (0,2%) | post-filter | 1,0 | 1,0 | 1,531 (1,598) | 0 | btree bitmap + sort |
| 95 (0,2%) | iterative-strict | 1,0 | 1,0 | 2,132 (2,292) | 0 | btree bitmap + sort |
| 95 (0,2%) | iterative-relaxed | 1,0 | 1,0 | 3,365 (1,835) | 0 | btree bitmap + sort |
| 95 (0,2%) | exact-btree | 1,0 | 1,0 | 1,667 (1,544) | 0 | btree bitmap + sort |
| 95 (0,2%) | rls | 1,0 | 1,0 | 9,915 (5,798) | 0 | btree bitmap + sort |
| 95 (0,2%) | rls-iterative | 1,0 | 1,0 | 7,714 (5,983) | 0 | btree bitmap + sort |
| 95 (0,2%) | qdrant | 1,0 | 1,0 | 5,285 (2,777) | 0 | payload-index scan (exact), 358 điểm |

- **C1.** Fill kỳ vọng của `post-filter`/`rls` = `ef_search` × tỉ lệ / k (HNSW lấy 40 ứng viên rồi mới lọc `branch_id`):
  - Chi nhánh 1: 40 × 0,0978 = 3,9 dòng → fill 0,39; đo được **0,388** (khớp).
  - Chi nhánh 18: 40 × 0,0104 = 0,42 dòng → fill 0,042; đo được **0,045** (khớp).
  - Chi nhánh 95: công thức cho 0,008 nhưng đo được **1,0**, vì planner không dùng HNSW mà chọn `btree bitmap + sort` (xem C2).
  - `rls` cho đúng các số như `post-filter` (0,388; 0,045) vì policy RLS cũng chỉ là bộ lọc chạy sau index.
  - Giao dịch viên ở chi nhánh 1% thấy trung bình 0,45 dòng trên 10, tức phần lớn truy vấn ra **màn hình trống**, "không có giao dịch tương tự", và điểm gian lận rơi về mặc định.
  - Kiểm thử chỉ đếm "0 dòng của chi nhánh khác" vẫn đạt vì kết quả rỗng không có dòng lạ nào: mọi chế độ đều có `foreign_rows` = 0, kể cả `post-filter` đang trả 4,5% kết quả. Hệ thống hỏng và hệ thống fail-closed trông giống nhau. Kiểm thử phải đo thêm **fill = 1** và **recall so với exact** trên cùng chi nhánh.
- **C2.** Ở chi nhánh nhỏ nhất (95, 0,2%, 358 dòng) planner chọn **`btree bitmap + sort`**: ước lượng số dòng khớp `branch_id` đủ nhỏ nên đọc qua btree rồi tính khoảng cách và sắp xếp toàn bộ còn rẻ hơn quét HNSW. Đó là kNN chính xác trên tập con, nên recall = 1,0 và fill = 1,0 ở mọi chế độ. Ở chi nhánh 10% exact-btree tốn p50 8,985 ms, p99 **14,002 ms** (lần hai 12,9), tức hơn nửa ngân sách 25 ms, còn `iterative-relaxed` chỉ 2,334 ms với recall 0,939. Ở chi nhánh 1% exact-btree lại là đường tốt nhất: p99 3,983 ms, recall 1,0, trong khi `iterative-strict` mất 28,501 ms (vượt SLO). Luật chọn đường đề xuất theo số dòng của chi nhánh (n):
  - n ≲ 5 000 dòng (~2–3% của 180K): **exact qua btree** (recall 1,0, p99 < 4 ms đã đo ở 1 864 dòng);
  - n lớn hơn: **HNSW + `iterative_scan = relaxed_order`** rồi sắp xếp lại bên ngoài;
  - ngưỡng lấy bằng đo đạc định kỳ (n × chi phí mỗi khoảng cách < ~1/3 ngân sách), cập nhật khi chi nhánh lớn lên.
- **C3.** `iterative-strict` bảo đảm kết quả đúng thứ tự khoảng cách nên phải quét tiếp nhiều tầng/ứng viên hơn; ở chi nhánh 1% p99 là 28,501 ms (24,185 lần hai) với recall 0,9047. `iterative-relaxed` cho phép kết quả lệch thứ tự nên dừng sớm hơn: p99 8,332 ms, recall 0,954; ở chi nhánh 10%: 2,334 ms so với 9,25 ms. Đổi lại thứ tự trả về không bảo đảm, nên **bắt buộc** bọc trong CTE `MATERIALIZED` rồi `ORDER BY khoảng cách LIMIT k` ở ngoài. Nếu quên: dòng đầu tiên chưa chắc là hàng xóm gần nhất, `LIMIT` có thể cắt mất hàng xóm gần nhất thật, và code nào dùng "top-1" hay trọng số theo thứ hạng sẽ chấm sai mà không báo lỗi.
- **C4.** Kết quả `leak` (`results/leak-20261207-183735.json`, chi nhánh 18 có 1 864 dòng, bảng 180 000 dòng):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| analyst + `SET LOCAL` branch | 1 864 | 0 | Đường an toàn: ngữ cảnh gắn vào transaction |
| analyst, quên đặt branch | 0 | 0 | Fail-closed: không ngữ cảnh → 0 dòng |
| pool: request trước `SET` (session), request sau quên | 17 605 | 17 605 | **Rò**: request sau đọc toàn bộ chi nhánh 1 của request trước |
| view của superuser (`security_invoker=false`) | 180 000 | 178 136 | **Rò**: view chạy bằng quyền owner, bỏ qua RLS |
| view `security_invoker=true` | 1 864 | 0 | Đã sửa: view chạy bằng quyền người gọi |
| hàm `SECURITY DEFINER` (top-k) | 10 | 8 | **Rò**: top-k toàn ngân hàng, 8/10 dòng của chi nhánh khác |
| hàm `SECURITY INVOKER` (top-k) | 2 | 0 | Đã sửa (fill thấp vì lọc sau index như C1) |
| role `BYPASSRLS` (`etl_job`) | 180 000 | 178 136 | Đúng thiết kế cho ETL, nhưng phải nằm trong danh sách audit |

  Cách sửa và kiểm thử CI cho bốn đường lách (GUIDE mục 2.4):
  1. **Connection pool.** Sửa: chỉ dùng `SET LOCAL`/`set_config(..., true)` trong transaction; pool chạy `DISCARD ALL`/`RESET ALL` khi trả connection. CI: mở pool kích thước 1, request A đặt branch 1 bằng `SET` session rồi commit, request B không đặt branch rồi `SELECT count(*)`; assert = 0. Thêm lint chặn chuỗi `SET app.branch_id` không có `LOCAL` trong code.
  2. **View thường.** Sửa: mọi view trên `tx_branch` tạo với `WITH (security_invoker = true)`, owner không phải superuser/BYPASSRLS. CI: `SELECT c.relname FROM pg_class c WHERE c.relkind = 'v' AND NOT coalesce('security_invoker=true' = ANY(c.reloptions), false) AND <view phụ thuộc tx_branch>`; assert rỗng. Đồng thời chạy truy vấn qua từng view bằng role `analyst` + branch 18, assert `foreign_rows` = 0.
  3. **Hàm `SECURITY DEFINER`.** Sửa: mặc định `SECURITY INVOKER`; nếu bắt buộc DEFINER thì hàm tự lọc `branch_id = current_setting('app.branch_id')` và có `SET search_path`. CI: `SELECT proname FROM pg_proc WHERE prosecdef AND <đọc tx_branch>`; assert rỗng hoặc nằm trong allowlist đã review; gọi từng hàm bằng `analyst`, assert 0 dòng lạ.
  4. **Role `BYPASSRLS`.** Sửa: chỉ role ETL có BYPASSRLS, không `LOGIN` tương tác, gán người chịu trách nhiệm, ghi audit. CI: `SELECT rolname FROM pg_roles WHERE rolbypassrls OR rolsuper`; so với allowlist (`etl_job`, postgres), lệch là fail; kiểm thêm role ứng dụng `analyst` có `rolbypassrls = false`.
  Mọi kiểm thử trên đều assert thêm **fill = 1** ở đường an toàn, để không nhầm "rỗng" với "an toàn" (C1).
- **C5.** Cột `plan` của `qdrant`: chi nhánh 1 (17 605 điểm > ngưỡng ~2 560 vector) dùng **filtered HNSW**, tức xấp xỉ (dù lần đo này recall = 1,0); chi nhánh 18 (1 864 điểm) và 95 (358 điểm) dưới ngưỡng nên Qdrant dùng **payload-index scan (exact)**, recall 1,0. `full_scan_threshold` (khai báo bằng KB trong `vlab/txstore.py`, tương ứng ~2 560 vector) chính là luật chọn đường tôi đề xuất ở C2: tập lọc nhỏ thì quét chính xác, lớn thì đi đồ thị; khác là Qdrant tự áp dụng trong engine và filter được kiểm tra trong lúc duyệt đồ thị, nên không bị fill < 1 như post-filter của pgvector (fill = 1,0 ở cả ba chi nhánh).
  Qdrant không có RLS nên không có gì trong DB bắt buộc filter. Đề xuất: **dịch vụ truy vấn nội bộ (API gateway) là đường duy nhất tới Qdrant**, nhận JWT có claim `branch_id` do IdP ký, tự chèn `must: branch_id = claim` vào mọi request (client không gửi filter), Qdrant chỉ mở mạng cho gateway và dùng API key read-only riêng; CI gửi request thiếu/giả claim và assert bị từ chối hoặc 0 dòng lạ. Cái giá: thêm một hop mạng (~1 ms, ước lượng, không đo), gateway trở thành điểm lỗi đơn lẻ và phải đạt cùng cấp độ an toàn, mọi đường truy cập khác (ETL, admin) bỏ qua gateway phải audit riêng. Phương án collection riêng mỗi chi nhánh cô lập mạnh hơn nhưng nhân số index (~hàng trăm chi nhánh), tốn RAM và không còn tra toàn ngân hàng cho luồng phê duyệt.

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`, dòng `2026-12-07 20:01:34`) và `results/race-2A202604081-qd-int8-20261207-200134.json`: team `2A202604081`, engine `qd-int8`, `--opt` mặc định (`""`), `--set ef=64`; **QPS 2 032,0**, p99 16,59 ms, recall 0,9488, ghosts 0, `write_ratio` 0,996, lỗi 0, `slo_met=True`. Cấu hình này đã ghi vào `submission/race-config.json`. Đã dùng 2/3 lượt race (`results/race-attempts.csv`); lượt đầu (19:57:17) trượt vì 13 lỗi "client ready after the measurement window started" và p99 24,49 ms sát ngưỡng.

`insert_lag_p99_s`: 0,103 s · `erasure_lag_p99_s`: 0,104 s · `write_ratio`: 0,996 (2 995/3 000 insert, 239/240 khách được xoá, 656 dòng).

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. **16 client nằm sau đầu gối, nên p99 là chuyện hàng đợi.** `results/ramp.csv`: QPS bão hoà ở ~2 128 từ conc=8, ở conc=16 p99 đã 16,87 ms với `pg-hnsw ef_search=40`. Ở 16 client không thể mua thêm QPS bằng client, chỉ có thể giảm CPU mỗi truy vấn; vì vậy tôi chọn engine tốn ít lõi nhất ở cùng recall: `qd-int8` dùng `server_cores` 2,21 ở `ef=64` so với 3,75 của `pg-hnsw ef_search=40` (`results/sweep.csv`), nhờ duyệt đồ thị trên vector int8 nhỏ hơn 4 lần.
2. **Luật độ tươi loại `pg-hnsw`.** `results/churn-pg-hnsw-20261207-190334.json`: ghi đủ 2 985/3 000 dòng nhưng `insert_lag` p99 = 13,336 s và `erasure_lag` p99 = 13,364 s, vượt xa 2 s vì 16 client đã giữ hết 4 lõi (`server_cores` 3,97), luồng ghi xếp hàng sau đọc và mỗi insert phải chèn vào đồ thị HNSW trong trang Postgres. Cùng tải, `qd-int8` có `insert_lag` p99 0,114 s và 0,1 s (`results/churn-qd-int8-*.json`). Đúng như gợi ý: `write_ratio` cao vẫn có thể trượt độ tươi.
3. **Chọn `ef=64` thay vì `ef=32` để giữ biên recall.** `results/sweep.csv`: `ef=32` đạt 0,9072, chỉ hơn ngưỡng 0,007; `ef=64` đạt 0,952 với QPS gần như bằng (2 023,2 so với 2 043,8, chênh 1%, nhỏ hơn nhiễu ~17% đo ở B2). Sau churn recall vẫn 0,9488–0,9535 (race và churn), biên ~0,05 đủ chịu dao động trên máy giảng viên; giảm `ef` gần như không thêm QPS mà tăng rủi ro trượt.
4. **Xoá theo khách hàng có hiệu lực ngay, 0 ghost.** Job xoá tra lineage `customer_id → point id` rồi xoá trong Qdrant theo danh sách id (`PointIdsList`, `wait=True`), điểm bị đánh dấu xoá trong segment ngay, nên `ghost_hits` = 0 và `erasure_lag` p99 0,104 s; recall trên tập sống chỉ giảm nhẹ (0,952 ở `results/sweep.csv` → 0,9488 sau race). Đây cũng là lý do tôi không dùng `pg-vchordrq` cho race: IVF giữ tâm cụm cố định trong khi dữ liệu thay đổi, và ở cùng recall nó chậm hơn HNSW (1 629,9 so với 2 379,5 QPS ở B1).
5. **Không chọn cấu hình sát ngưỡng vì dao động giữa các lần chạy.** Cùng cấu hình, lượt 1 cho 1 539,9 QPS và p99 24,49 ms kèm 13 lỗi khởi động client, lượt 2 cho 2 032,0 QPS và p99 16,59 ms; B2 cũng cho thấy QPS dao động 17% tới gần 2 lần. Cấu hình chọn có biên p99 ~8 ms tới 25 ms, `insert_lag` cách ngưỡng 2 s gần 20 lần, nên khả năng đạt cả 6 điều kiện trên lượt chạy lại của giảng viên cao hơn so với cấu hình ép QPS.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn: **kết hợp**. Qdrant (`qd-int8`, `ef=64`) phục vụ bước tra vector trong luồng phê duyệt thẻ; Postgres sẵn có giữ bản ghi gốc, bảng lineage `customer_id → point_id`, truy vấn của nhân viên chi nhánh (RLS) và audit.

1. **Số đo.** Race 16 client có ghi/xoá đồng thời: p99 16,59 ms, 2 032 QPS, recall 0,9488 (`results/leaderboard.csv`). Tại recall ≥ 0,90 rẻ nhất: `qd-int8 ef=32` 2 043,8 QPS, `pg-hnsw ef_search=20` 2 379,5 QPS (`results/sweep.csv`). catch@1% trên PaySim (pgvector HNSW m=16, `ef_search=40`, chưa đo trên Qdrant): 0,8767–0,8825 so với exact 0,8915 (`results/fraud.csv`). Fill ở chi nhánh 1%: 0,045 với post-filter/RLS của pgvector, 1,0 với `iterative-relaxed` và Qdrant (`results/branch.csv`).
2. **Cô lập chi nhánh.** Postgres: RLS `FORCE` + `SET LOCAL`, role ứng dụng NOBYPASSRLS; đã kiểm thử 8 phép thử gồm pool, view, `SECURITY DEFINER`, `BYPASSRLS` (`results/leak-*.json`): đường an toàn 0 dòng lạ, bốn đường lách đều rò (tới 178 136 dòng) và có kiểm thử CI ở C4. Qdrant: chỉ truy cập qua gateway chèn filter `branch_id` từ JWT (C5). Rủi ro còn lại: Qdrant không có RLS nên một bug ở gateway hoặc API key bị lộ là rò toàn bộ; role ETL/BYPASSRLS; kiểm thử chỉ đếm dòng lạ không phát hiện fill < 1.
3. **Dữ liệu nhạy cảm và quyền xoá.** Lịch sử giao dịch tại tổ chức tín dụng là dữ liệu nhạy cảm (NĐ 356/2025, Điều 4 khoản 1 điểm k), phải phân quyền và bảo mật riêng (Điều 4 khoản 2). Tôi coi vector giao dịch vẫn "giúp xác định" khách hàng (Luật 91/2025, Điều 2 khoản 1; dữ liệu mã hoá vẫn là dữ liệu cá nhân theo Điều 12 khoản 1) vì nó tính từ giao dịch của một khách và nối được về `customer_id` qua lineage. Khách có quyền yêu cầu xoá (Luật 91, Điều 4 khoản 1 điểm d; Điều 14 khoản 1). Cơ chế: tra lineage theo `customer_id` ra danh sách point id, xoá các điểm đó trong Qdrant theo id và các dòng tương ứng trong Postgres, trong một job có ghi log. Đo được `erasure_lag_p99_s` = 0,104 s, so với hạn thực hiện 20 ngày (NĐ 356, Điều 5 khoản 4) thì nút thắt nằm ở **quy trình** (xác minh yêu cầu, rà ngoại lệ pháp lý, bản sao lưu), không ở kỹ thuật. "Biến mất khỏi kết quả" chưa phải "biến mất khỏi đĩa": Postgres để dead tuple tới khi VACUUM (churn pg-hnsw để lại `dead_rows` 653), Qdrant chỉ đánh dấu xoá tới khi optimizer gộp segment; WAL và backup vẫn còn bản cũ. Để đạt "biện pháp an toàn, chặn khôi phục trái phép" (Luật 91, Điều 14 khoản 3) cần mã hoá khi lưu, VACUUM/optimizer theo lịch, và backup hết hạn theo vòng đời đã công bố. Ngân hàng được giữ lại khi thuộc Điều 19 (Điều 14 khoản 2), ví dụ phòng, chống tội phạm (Điều 19 khoản 1 điểm b) với hồ sơ gian lận đã xác nhận, và phải thông báo cho khách (Điều 14 khoản 5); khi đó vector chuyển sang collection "lưu giữ pháp lý" truy cập hạn chế, không phục vụ luồng phê duyệt thường. Thời hạn lưu theo luật chuyên ngành, lab không xác định.
4. **Vận hành theo TT 09/2020** (chưa kiểm tra văn bản sửa đổi sau 2020). Bước tra cứu nằm trong luồng phê duyệt thẻ chạy 24/7 nên ít nhất **cấp độ 3** (Điều 5 khoản 4 điểm c), cấp độ 4 nếu dữ liệu ≥ 10 triệu khách (khoản 5 điểm b); hệ thống lấy cấp cao nhất của thành phần (khoản 7). Vector là thông tin cá nhân về giao dịch (Điều 4 khoản 3), ngân hàng xếp thêm vào thông tin hạn chế tiếp cận nên **mã hoá khi lưu** (Điều 8 khoản 3) và chống thất thoát dữ liệu (khoản 4). Sao lưu tự động trong 24 giờ, đưa ra nơi khác ngày làm việc kế tiếp, thử khôi phục hằng năm (Điều 22). Log đăng nhập, cấu hình, truy cập, lỗi và hiệu năng; 3 tháng trực tuyến tập trung, 1 năm sao lưu; quản trị viên không sửa log của mình (Điều 26). Tài khoản dịch vụ của gateway/ETL gán một người chịu trách nhiệm, quản trị qua máy trung gian (Điều 28), quyền tối thiểu (Điều 30). **Thêm Qdrant là thêm một hệ thống** phải làm lại toàn bộ: tài liệu thiết kế an toàn và kiểm thử trước production (Điều 37, 42), tách môi trường (Điều 20 khoản 3), backup/log/tài khoản riêng, dự phòng thay thế trong 4 giờ (Điều 49–52); pgvector dùng lại được những thứ này của Postgres.
5. **Rollback.** Index mới build thành collection mới, chuyển bằng alias của Qdrant; giữ collection cũ ấm ít nhất 2 tuần (chính sách đề xuất). Phát hiện bằng shadow recall so với exact (theo giờ) và catch@1% theo nhãn (theo ngày). Quay lại = đổi alias về collection cũ, vài giây (ước lượng, lab không đo thao tác đổi alias), không phải build lại (build lại tốn 12,1 s cho 95K vector, `results/state.json`; quy mô thật lâu hơn nhiều). Mỗi thay đổi có kế hoạch khôi phục được duyệt trước (TT 09, Điều 41).
6. **Giới hạn của bằng chứng.** PaySim là dữ liệu mô phỏng, 10 chiều, gian lận phân cụm chặt nên catch ít nhạy với recall hơn thực tế; Cohere 100K chỉ là proxy độ khó, không phải giao dịch thật; tải closed loop 16 client đánh giá thấp đuôi độ trễ so với lượng đến mở (open loop) khi có burst; 100K vector nằm gọn trong RAM (Qdrant ~0,4–0,9 GB), quy mô thật cần nén/đĩa và đo lại; catch@1% chưa đo trên Qdrant; số đo QPS dao động 17% tới gần 2 lần giữa các lần chạy trên một máy laptop.

## Ghi chú dùng AI

Công cụ: Claude (Anthropic), qua Claude Code trên máy của tôi. Dùng để:
- **Chạy lệnh và gỡ lỗi:** Claude chạy theo yêu cầu của tôi phần lớn các lệnh đo (`sweep`, `fraud`, `branch`, `leak`, `churn`, `race`; tôi tự chạy `fraud --index none`, hai lần `build --engine pg-hnsw`, lượt ramp 16:14 (đã thay bằng lượt đo lại), hai lần sweep B2 lúc 18:09–18:10 và lượt ramp 18:12) trên chính máy này. Claude chẩn đoán lỗi kết nối IPv6 (`localhost` → `::1` treo ~130 s, làm lượt ramp đầu có mọi client lỗi) và đề xuất đặt `PGHOSTADDR=127.0.0.1`, không sửa tệp frozen. Cấu hình đua (`qd-int8`, `ef=64`) do tôi chọn.
- **Soạn văn bản:** đọc `results/` và `docs/`, tổng hợp số vào bảng.
- **Rà soát:** Đối chiếu số trong báo cáo với `results/`, sửa các chỗ sai số liệu hoặc cơ chế (`server_cores` ở A3, cơ chế xoá theo point id ở D và E), và gắn nhãn "ước lượng, không đo" cho các số không có trong `results/`.

Phần tôi tự kiểm: mọi con số trong bảng được đối chiếu với dòng tương ứng trong `results/` (fill kỳ vọng ở C1, phép nhân Little ở A3, tỉ lệ build 69,3/16,4 ở B1, ngoại suy tuyến tính ở A2/B3c tính lại bằng tay). Điều khoản pháp lý lấy theo `docs/LEGAL_NOTES.md` và cần đối chiếu bản chính thức.
