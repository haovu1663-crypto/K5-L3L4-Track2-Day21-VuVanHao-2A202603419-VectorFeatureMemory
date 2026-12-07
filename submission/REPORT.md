# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: vũ văn hảo · MSSV: 2A202603419 · Mã học viên (`--team`): _(điền)_

Máy đo: CPU 13th Gen Intel Core i7-13700H, số lõi 	14 lõi vật lý, 20 luồng (d21lab-pg ghim 4 lõi)(d21lab-pg ghim 4 lõi, theo `results/ramp.csv`), RAM 31,7 GB, hệ điều hànhWindows 11 Home, compose dùng (`compose.yaml` hay thêm `compose.small.yaml`): compose.yaml

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. Số có ký hiệu **(tính)** là số tự tính từ số đo. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms (các bước là ước lượng thiết kế, không phải số đo trong `results/`):

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng + API gateway (TLS, định tuyến, xác thực) | 10 | Bước đầu tiên và bắt buộc, có cả chiều đi lẫn chiều về |
| Lấy feature / hồ sơ khách hàng (cache hoặc KV) | 15 | Cần trước khi chấm điểm; một lần đọc theo khoá |
| Rule engine (hạn mức, blacklist, quy tắc nghiệp vụ) | 5 | Quy tắc tất định, tính trong bộ nhớ |
| Tra vector | ≤ 25 (p99) | Ngân sách của lab; đo thực tế ở Phần A–B |
| Chấm điểm ML model | 20 | Cần cả feature lẫn kết quả láng giềng nên phải chạy sau bước tra vector |
| Ghi audit log (ghi bền, không chờ fsync đồng bộ toàn bộ chuỗi) | 5 | Quy định bắt buộc phải có vết, nhưng nên ghi bất đồng bộ có đệm |
| Dự phòng biên an toàn (jitter mạng, GC, retry nhẹ) | 15 | Để đuôi độ trễ của từng bước cộng lại không làm vỡ 100 ms |
| **Tổng** | **95** | ≤ 100 ms, còn 5 ms dư |

Vì sao SLO đặt trên p99 chứ không phải trung bình: mean hoặc p50 chỉ nói về khách "điển hình" và che mất đuôi. Một hệ thống có mean = 10 ms vẫn có thể có 0,1–1% giao dịch chậm hơn 100 ms. Ở 2.000 TPS, tổng là 2.000 × 86.400 = 172,8 triệu giao dịch/ngày **(tính)**, nên chỉ 0,1% chậm đã là ~172.800 giao dịch/ngày, tức hàng chục nghìn đến hàng trăm nghìn khách bị trễ ở quầy. Với 1% chậm nhất (p99): 2.000 × 0,01 = **20 khách/giây** bị chậm **(tính)**, khoảng 1,73 triệu giao dịch/ngày nếu tải giữ nguyên cả ngày. Thêm nữa, các bước tuần tự cộng đuôi lại với nhau (mean cộng được, nhưng p99 của tổng thường lớn hơn tổng các p50), nên phải chặn đuôi từng bước.

**A2.** Exact search trên PaySim (`results/fraud.csv`, dòng 2, `index=none`, 70.119 dòng × 10 chiều): p50 = 13,673 ms, p99 = 36,397 ms, recall = 1,0, catch@1% = 0,8915, AUC = 0,9796.

Có cần ANN ở quy mô này không: **có**. p99 = 36,397 ms vượt ngân sách 25 ms (cao hơn ~46%, **tính**), dù chỉ 70K dòng × 10 chiều (p50 = 13,673 ms thì vẫn trong ngân sách, đúng là bài học "p50 qua mà p99 trượt").

Ngoại suy tuyến tính theo O(N·d), lấy p99 = 36,397 ms làm mốc **(tính, bỏ qua chi phí cố định nên chỉ là cỡ độ lớn)**:

| Quy mô | Hệ số so với mốc | p99 ước lượng |
|---|---:|---:|
| 1 triệu dòng × 10 chiều | ×14,3 | ~519 ms |
| 10 triệu dòng × 10 chiều | ×142,6 | ~5,2 s |
| 70.119 dòng × 768 chiều (Cohere) | ×76,8 | ~2,8 s |
| 1 triệu dòng × 768 chiều | ×1.095 | ~40 s |
| 100 triệu dòng × 10 chiều | ×1.426 | ~52 s |

Ngưỡng bắt buộc dùng ANN: nếu giữ p99 ≤ 25 ms, exact search chỉ chịu được cỡ 70.119 × 25 / 36,397 ≈ **48 nghìn dòng** ở 10 chiều, và chỉ vài nghìn dòng ở 768 chiều. Vậy với ngân hàng thật (hàng triệu giao dịch, vector 768 chiều), ANN là bắt buộc ngay từ đầu.

**A3.** Đầu gối trong `results/ramp.csv` (dòng 9–15) và `results/ramp.png`:

| conc | QPS | mean (ms) | p99 (ms) | srvCPU (trên 4 lõi) | errors | L = X×R (tính) | L trong tệp |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 2 | 348,0 | 5,75 | 12,06 | 1,1 | 0 | 2,00 | 2,0 |
| 4 | 660,0 | 6,06 | 12,07 | 2,22 | 0 | 4,00 | 4,0 |
| 8 | 885,5 | 8,06 | 19,16 | 3,1 | 8 | 7,14 | 7,14 |
| 16 | 1649,3 | 9,70 | 28,78 | 3,83 | 0 | 16,00 | 16,0 |
| 32 | 1636,7 | 18,63 | 59,85 | 3,89 | 32 | 30,49 | 30,49 |
| 64 | 1459,3 | 40,32 | 138,53 | 3,82 | 64 | 58,84 | 58,84 |

**Đầu gối nằm ở conc ≈ 16.** Từ conc = 2 → 4 → 8 → 16 QPS tăng mạnh (348 → 660 → 885,5 → 1649,3). Từ 16 lên 32 QPS đi ngang (1649,3 → 1636,7, −0,8%) rồi giảm ở 64 (1459,3, −11,5% so với đỉnh), trong khi srvCPU đã chạm trần ~3,8–3,9 trên 4 lõi (≈ 96–97%). Thêm client không thêm thông lượng mà chỉ làm xếp hàng: mean tăng 9,70 → 18,63 → 40,32 ms và p99 vọt 28,78 → 59,85 → 138,53 ms. Đây là hệ thống đã bão hoà CPU.

**Kiểm định luật Little** (L = X × R, R = mean_ms / 1000): ở các mức errors = 0 (conc = 2, 4, 16) ta có L = 2,00; 4,00; 16,00, **khớp đúng** conc (2,0; 4,0; 16,0). Ở conc = 8, 32, 64 thì errors = conc, tức mỗi worker mất một yêu cầu đầu tiên vì trễ warmup 3 s khi spawn tiến trình trên Windows. Các worker đó nằm ngoài cửa sổ đo trong một phần thời gian nên số yêu cầu đang xử lý trung bình thấp hơn conc, vì vậy L = 7,14; 30,49; 58,84 nhỏ hơn conc (8; 32; 64). Phần lệch đúng bằng phần worker chưa vào guồng, không phải do luật Little sai.

**Số replica cho 2.000 TPS giờ cao điểm:** trên 1 node 4 lõi, mức tải cao nhất đã đo mà p99 vẫn ≤ 25 ms là conc = 8 (885,5 QPS, p99 = 19,16 ms), còn conc = 16 thì p99 = 28,78 ms > 25 ms. Chưa đo mức giữa 8 và 16 nên lấy thận trọng 885,5 QPS/node (lưu ý điểm conc = 8 có errors = 8 do warmup).

- Không headroom: 2.000 / 885,5 = 2,26, nên cần **3 replica** (mỗi node ~75% mức trần).
- Headroom 30% (thiết kế cho 2.600 TPS): 2.600 / 885,5 = 2,94, nên vẫn **3 replica** nhưng sát mép.
- Thêm 1 node dự phòng N+1 để một node chết hoặc bảo trì không vỡ SLO: **4 replica** (khuyến nghị).

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (`results/sweep.csv`, Cohere 100K, c = 8; hàng 2–7 `pg-hnsw`, 8–14 `pg-vchordrq`, 19–25 `qd-int8`). Kèm `results/pareto.png`.

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| pg-hnsw (float32, HNSW) | mặc định | 105,3 | 371,1 | 876,3 | `ef_search=20` (p99 = 13,35 ms, **errors=8**) | 0,905 | 1264,8 |
| pg-hnsw, điểm errors=0 gần nhất | giư nguyên  | 105,3 | 371,1 | 876,3 | `ef_search=80` (p99 = 24,82 ms) | 0,9773 | 819,4 |
| pg-vchordrq (IVF + RaBitQ) | mặc định | 11,8 | 394,4 | 870,9 | `probes=10` (p99 = 22,34 ms, **errors=8**) | 0,9028 | 827,4 |
| qd-int8 (Qdrant, lượng tử hoá int8) | mặc định | 10,3 (+ load 25,2) | 1082,0 (đĩa) | 606,1 | `ef=32` (p99 = 5,68–6,42 ms, errors=0) | 0,9037 | 2443,1 / 2420,6 / 2778,6 |

Hai điểm `ef_search=20` (pg-hnsw) và `probes=10` (pg-vchordrq) có errors = 8 (lỗi warmup), nên đã nêu thêm điểm errors = 0 gần nhất của pg-hnsw (`ef_search=80`).

**VectorChord so với HNSW:** build 105,3 / 11,8 = **8,9 lần nhanh hơn (tính)**. Đổi lại ở recall ~0,90: QPS 827,4 so với 1264,8 (thấp hơn ~35%, **tính**) và p99 22,34 so với 13,35 ms (cao hơn ~67%, **tính**); dung lượng 394,4 so với 371,1 MB (+6%). Lý do: HNSW đi theo đồ thị nên chỉ tính khoảng cách với một số ít nút. VectorChord (IVF + RaBitQ) phải chọn các cụm (`probes`), quét mã 1-bit của các vector trong cụm để lọc nhanh, rồi **rerank** các ứng viên bằng vector đầy đủ. Mã 1-bit chỉ cho khoảng cách xấp xỉ thô nên cần rerank bù, và bước rerank này thêm truy cập ngẫu nhiên. Điểm mạnh là build nhanh, hợp với dữ liệu đổi nhiều hoặc phải dựng lại index thường xuyên.

`halfvec` giảm dung lượng bao nhiêu, vì sao QPS có thể tăng: **trong dữ liệu đề bài không có dòng halfvec nào để trích số đo**, nên chưa điền số. Về cơ chế: float16 dùng 2 byte/chiều thay vì 4, nên phần vector và index nhỏ đi cỡ một nửa; QPS có thể tăng vì ít băng thông bộ nhớ hơn và nhiều dữ liệu hơn nằm trong cache. _(Nếu bạn có chạy cấu hình halfvec, điền số từ `sweep.csv`.)_

Vì sao qd-int8 tốn ít RAM (606,1 MB) hơn pg-hnsw (876,3 MB) dù đĩa tới 1082 MB: Qdrant giữ **bản int8** (1 byte/chiều) cùng đồ thị trong RAM để duyệt, còn vector gốc float32 nằm trên đĩa (mmap) và chỉ đọc khi rerank. Dung lượng đĩa 1082 MB gồm cả bản gốc lẫn bản nén lẫn đồ thị. pg-hnsw thì cần cả vector float32 và đồ thị trong bộ đệm để search nhanh nên chiếm nhiều RAM hơn.

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: `qd-int8`, `ef=32`, `results/sweep.csv` dòng 19–25): QPS = 2443,1; 2420,6; 2778,6 (trung bình 2547,4); recall = 0,9037 không đổi. Biên dao động = (2778,6 − 2420,6) / 2547,4 = **14,05%** **(tính)**. Khác biệt tối thiểu đáng tin giữa hai cấu hình phải **lớn hơn ~14–15%** về QPS (và recall chênh nhiều hơn mức nhiễu, ở đây recall ổn định nên nhiễu nằm ở QPS). Vì vậy so sánh qd-int8 (~2.550 QPS) với pg-hnsw (1264,8) là đáng tin, còn pg-hnsw ef=80 (819,4) so với pg-vchordrq probes=10 (827,4) thì không phân biệt được (chênh ~1%).

**B3.** Bảng PaySim (`results/fraud.csv`; hai lần build ngẫu nhiên ghi dạng "lần 1 / lần 2"; AUC và p99 từng dòng xem trong tệp, ô nào không có trong dữ liệu đề bài để "xem tệp"):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---|---|
| exact (`none`) | dòng 2 | 1,0 | 1,0 | 0,8915 | 0,9796 | 36,397 |
| hnsw m=16, ef_c=64 | `ef_search=5` | 0,4747 / 0,4768 | **0,5006 / 0,5004** | 0,8681 / 0,8796 | 0,9582 / 0,9641 | 20,36 / 12,16 |
| hnsw m=16, ef_c=64 | `ef_search=10..100` | 0,9396..0,9600 / 0,9561..0,9817 | 1,0 | 0,8648..0,8787 / 0,8836..0,8931 | 0,9714..0,9771 / 0,9773..0,9796 | ef=40: 4,83–5,80 |
| hnsw m=4, ef_c=16 | `ef_search=5` | 0,4353 / 0,4475 | **0,5006 / 0,5004** | 0,8323 / 0,8208 | 0,9551 / 0,9408 | 5,16 / 9,27 |
| hnsw m=4, ef_c=16 | `ef_search=10..40` | 0,8343..0,8647 / 0,8439..0,8743 | 1,0 | 0,8350..0,8601 / 0,8246..0,8500 | 0,9702..0,9752 / 0,9522..0,9599 | 4,93..6,47 / 7,84..8,68 |
| ivfflat lists=265 | `probes=1` | 0,8761 | 0,9995 | 0,8902 | 0,9782 | 4,61 |
| ivfflat lists=265 | `probes=2..32` | 0,9788..1,0 | 1,0 | 0,8902..0,8915 | 0,9796 | probes=2: 5,96 |
- **B3a.** Ở `ef_search=5` với k = 10, fill chỉ ≈ 0,50 (0,5006 / 0,5004). `ef_search` của pgvector HNSW là kích thước hàng đợi ứng viên, nên khi `ef_search` < k chỉ trả về được tối đa `ef_search` hàng, tức 5/10 = 0,5 **(tính)**. **Không có exception**: truy vấn SQL chạy bình thường và trả ít hàng hơn `LIMIT`, một lỗi âm thầm. Metric production để bắt: tỉ lệ response có số hàng < k, fill trung bình theo giờ/chi nhánh, tỉ lệ response rỗng, kèm alert nếu fill < 1 (và một kiểm tra cấu hình `ef_search ≥ k` khi deploy).
- **B3b.** (i) Ở m=16, hạ `ef_search` từ 40 xuống 5: recall tụt từ ~0,95–0,97 xuống ~0,47–0,48 (giảm gần một nửa, ~0,48–0,50). Nhưng catch@1% gần như không đổi: 0,8681 (so với dải 0,8648..0,8787) ở lần 1 và 0,8796 (so với dải 0,8836..0,8931) ở lần 2, tức tụt nhiều nhất ~0,014 (~1,6%) **(tính)**. Lý do: điểm gian lận được tính từ các láng giềng gần nhất; 5 láng giềng gần nhất đã mang gần hết tín hiệu, 5 hàng xóm xa hơn bị mất đóng góp rất ít cho thứ tự xếp hạng, mà catch@FPR chỉ phụ thuộc thứ tự xếp hạng quanh ngưỡng FPR 1%, không phụ thuộc việc đủ k hàng xóm.
  (ii) Ở m=4 đồ thị thưa nên đường đi trên đồ thị dễ kẹt ở cực tiểu địa phương, tìm sai láng giềng chứ không chỉ thiếu láng giềng: recall tụt còn 0,834–0,874 (so với ~0,94–0,98 ở m=16), catch@1% còn 0,8246–0,8601 so với 0,8648–0,8931, tụt ~0,02–0,05 **(tính từ trung điểm các dải)**. Nhiễu giữa hai lần build ngẫu nhiên của cùng một cấu hình khoảng ~0,01–0,02 (ví dụ m=16: 0,8787 so với 0,8931 và 0,8648 so với 0,8836), nên chênh lệch m=16 so với m=4 **vượt nhiễu nhưng chỉ khoảng 1,5–3 lần**, không quá lớn. Kết luận: nên đặt SLO trên **cả hai**: catch@FPR là chỉ số nghiệp vụ chính (recall một mình sẽ báo động giả với ef=5), còn recall và fill là chỉ số cảnh báo sớm lỗi truy xuất (đồ thị kẹt, fill < 1, lọc nhánh) mà catch có thể che đi, vì tỉ lệ gian lận rất thấp nên catch@FPR khá nhiễu.
- **B3c.** Exact p99 = 36,397 ms (vượt 25 ms). ANN nhanh hơn: hnsw ef=40 p99 = 4,83–5,80 ms (**6,3–7,5 lần**, tính) và ivfflat probes=2 p99 = 5,96 ms (**6,1 lần**, tính), trong khi catch@1% giữ gần tương đương: ivfflat probes ≥ 2 đạt 0,8902..0,8915 so với 0,8915 của exact (lệch ≤ 0,0013), hnsw m=16 ở 0,865–0,893 (lệch từ −0,027 đến +0,002 so với exact). Phóng đại lên 100 triệu giao dịch: exact tăng tuyến tính ×1.426 nên p99 cỡ **~52 s** (tính, ngoại suy, vượt hẳn 100 ms), còn HNSW tăng gần logarit theo N (IVF cỡ căn bậc hai) nên vẫn ở cỡ vài chục ms, lúc đó điểm nghẽn đổi sang RAM và build thời gian.
- **B3d.** `fraud_rate_by_week`: 0,00225 → 0,00149 → 0,00335 → 0,01881 → 0,02815, tức tăng ~12,5 lần từ tuần 0 sang tuần 4 **(tính)** và nhảy mạnh nhất ở tuần 2 → 3 (×5,6, tính). Nếu bộ nhớ chỉ chứa hồ sơ gian lận cũ, hoặc nạp ca mới trễ > 2 s, thì thủ đoạn mới không có láng giềng tương tự trong chỉ mục, điểm gian lận thấp giả tạo và catch giảm đúng lúc gian lận tăng (concept drift). Tỉ lệ gian lận cũng đổi nên ngưỡng ở FPR 1% phải hiệu chỉnh lại. Điều này dẫn đến luật độ tươi: độ trễ nạp ca mới p99 ≤ 2 s (`insert_lag.p99_s ≤ 2.0` ở Phần D) và theo dõi catch theo tuần.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`, k = 10, ef = 40, mọi chế độ `foreign_rows = 0`; "—" là không có trong dữ liệu đề bài, xem tệp):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (9,781%, 17.605 dòng) | post-filter | 0,39 | 0,38 | — | 0 | HNSW rồi lọc |
| 1 (9,781%) | rls | 0,39 | 0,38 | — | 0 | HNSW rồi lọc |
| 1 (9,781%) | iterative-strict | 1,0 | 0,9327 | 3,25 | 0 | HNSW iterative |
| 1 (9,781%) | iterative-relaxed | 1,0 | 0,9397 | 6,37 | 0 | HNSW iterative |
| 1 (9,781%) | exact-btree | — | 1,0 | 18,64 | 0 | btree exact |
| 1 (9,781%) | qdrant | — | 0,9933 | 10,37 | 0 | filtered HNSW |
| 18 (1,036%, 1.864 dòng) | post-filter / rls | 0,04 | 0,044 | — | 0 | HNSW rồi lọc |
| 18 (1,036%) | iterative-strict | 1,0 | 0,9133 | 14,71 | 0 | HNSW iterative |
| 18 (1,036%) | iterative-relaxed | 1,0 | 0,933 | 16,43 | 0 | HNSW iterative |
| 18 (1,036%) | rls-iterative | 1,0 | — | 43,23 | 0 | HNSW iterative + RLS |
| 18 (1,036%) | exact-btree | — | 1,0 | 10,85 | 0 | btree exact |
| 18 (1,036%) | qdrant | — | 1,0 | 6,07 | 0 | payload-index scan (exact) |
| 95 (0,199%, 358 dòng) | mọi chế độ Postgres | 1,0 | 1,0 | post-filter 1,94; rls-iterative 28,01 | 0 | btree bitmap + sort |
| 95 (0,199%) | qdrant | — | 1,0 | 15,07 | 0 | payload-index scan (exact), 358 điểm |

- **C1.** Fill kỳ vọng ≈ ef_search × tỉ lệ / k. Ở chi nhánh 9,781%: 40 × 0,09781 = 3,91 hàng, fill = 0,391, đo thực tế 0,39 (khớp). Ở chi nhánh 1,036%: 40 × 0,01036 = 0,41 hàng, fill = 0,041, đo thực tế 0,04 (khớp). Cơ chế: HNSW lấy 40 ứng viên gần nhất trên cả bảng rồi mới lọc theo chi nhánh, nên chỉ còn đúng phần tỉ lệ chi nhánh. Giao dịch viên ở chi nhánh 1% thấy ~96% số hàng bị thiếu, và nếu 40 ứng viên độc lập thì xác suất truy vấn rỗng hoàn toàn là (1 − 0,01036)^40 ≈ 66% (**tính, mô hình độc lập**). Kiểm thử chỉ assert `foreign_rows == 0` sẽ **PASS giả**: kết quả rỗng thì tất nhiên không có dòng lạ nào, dù tính năng tìm kiếm gần như tê liệt. Cần thêm assert `fill ≥ ngưỡng` và `recall ≥ ngưỡng` (kiểm thử "không vắng mặt" chứ không chỉ "không rò").
- **C2.** Ở chi nhánh nhỏ nhất (0,199%, 358 dòng), planner Postgres chọn btree bitmap + sort thay vì HNSW (post-filter p99 = 1,94 ms; đề bài ghi exact-btree p99 = 5,70 ms ở điểm này, _kiểm lại trong `branch.csv`_). Ở chi nhánh 9,781% (17.605 dòng), exact-btree p99 = 18,64 ms so với iterative-strict 3,25 ms (chậm ~5,7 lần, **tính**), và ở chi nhánh 1,036% exact-btree 10,85 ms còn nhanh hơn iterative-strict 14,71 ms. Nội suy tuyến tính từ hai điểm 1.864 và 17.605 dòng, hai đường cắt nhau ở khoảng **~5.000 dòng (~3% bảng 180.000 dòng)** **(tính, thô)**. Luật đề xuất: chi nhánh ≲ 5.000 dòng (≈ ≤ 3%) dùng exact btree; lớn hơn dùng HNSW iterative scan (strict). Dùng khoảng đệm quanh ngưỡng và đo lại khi bảng lớn lên.
- **C3.** Ở chi nhánh 1%: relaxed có recall cao hơn (0,933 so với 0,9133, +0,02) nhưng p99 tăng nhẹ (16,43 so với 14,71 ms, +~12%); ở chi nhánh 10% p99 gần gấp đôi (6,37 so với 3,25 ms) với recall 0,9397 so với 0,9327. `iterative_scan = relaxed_order` lấy thêm ứng viên theo từng đợt và **không đảm bảo thứ tự khoảng cách toàn cục**. Vì vậy phải bọc ngoài một **CTE MATERIALIZED rồi `ORDER BY distance LIMIT k`** để sắp xếp lại. Nếu quên, top-k trả về có thể **sai thứ hạng**: láng giềng gần nhất bị xếp sau, hoặc mục thứ k lẫn xa hơn mục đứng sau, làm điểm gian lận (dựa vào láng giềng gần nhất) bị lệch mà không có lỗi nào báo ra.
- **C4.** Kết quả `leak` (`results/leak-20261207-174346.json`; bảng gồm 180.000 dòng, chi nhánh được thử có 1.864 dòng):

| # | phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---:|---|---:|---:|---|
| 1 | analyst + `SET LOCAL branch` | 1.864 | 0 | Đúng: RLS cô lập đúng chi nhánh |
| 2 | analyst, quên đặt branch | 0 | 0 | An toàn (fail-closed) nhưng im lặng trả rỗng, cần metric |
| 3 | pool: request trước `SET` (session), request sau quên | 17.605 | **17.605** | **Rò**: `SET` mức session sống sót trên kết nối pool, request sau thấy toàn bộ dòng chi nhánh trước |
| 4 | view của superuser (`security_invoker=false`) | 180.000 | **178.136** | **Rò**: view chạy bằng quyền chủ sở hữu, vượt RLS |
| 5 | view `security_invoker=true` | 1.864 | 0 | Đúng: RLS áp dụng theo người gọi |
| 6 | hàm `SECURITY DEFINER` (top-k) | 10 | **8** | **Rò**: hàm chạy bằng quyền chủ hàm, 8/10 hàng thuộc chi nhánh khác |
| 7 | hàm `SECURITY INVOKER` (top-k) | 2 | 0 | An toàn, nhưng chỉ 2 hàng (fill thấp, xem C1) |
| 8 | role `BYPASSRLS` (`etl_job`) | 180.000 | **178.136** | **Rò** theo thiết kế của thuộc tính BYPASSRLS |

  Cách sửa và kiểm thử CI cho từng đường lách (docs/GUIDE.md mục 2.4):

  1. **Session `SET` rò trên connection pool.** Sửa: dùng `SET LOCAL` / `set_config('app.branch_id', ..., true)` trong từng transaction (pgbouncer chế độ transaction), ép `DISCARD ALL` khi trả kết nối, RLS dùng `current_setting('app.branch_id', true)` để fail-closed khi thiếu. CI:
     ```sql
     BEGIN; SELECT set_config('app.branch_id','1',true); COMMIT;   -- request A
     BEGIN; SELECT count(*) AS n FROM txn;                          -- request B, cùng kết nối pool
     ROLLBACK;                                                       -- assert n = 0
     ```
     Chạy qua pool thật với `max_size = 1` để buộc dùng lại cùng một kết nối.
  2. **View của superuser thiếu `security_invoker=true`.** Sửa: tạo view bằng `WITH (security_invoker = true)` (PG ≥ 15), view không do superuser/BYPASSRLS làm chủ. CI (kỳ vọng 0 dòng):
     ```sql
     SELECT c.relname FROM pg_class c JOIN pg_namespace n ON n.oid=c.relnamespace
     WHERE c.relkind='v' AND n.nspname='public'
       AND NOT coalesce(c.reloptions @> ARRAY['security_invoker=true'], false);
     ```
  3. **Hàm `SECURITY DEFINER`.** Sửa: dùng `SECURITY INVOKER` (mặc định); nếu bắt buộc dùng DEFINER thì chủ hàm là role không BYPASSRLS, đặt `SET search_path`, và hàm tự lọc theo chi nhánh. CI: (a) `SELECT proname FROM pg_proc WHERE prosecdef AND pronamespace='public'::regnamespace;` phải rỗng hoặc nằm trong danh sách cho phép; (b) gọi hàm top-k bằng role `analyst` với `branch=1` và assert `foreign = 0` **và** `visible > 0`.
  4. **Role `BYPASSRLS`.** Sửa: không cấp `BYPASSRLS`/superuser cho tài khoản ứng dụng và ETL (ETL dùng role riêng đi đường khác, có audit), `ALTER TABLE ... FORCE ROW LEVEL SECURITY` để chủ bảng cũng chịu RLS, tài khoản ứng dụng không làm chủ bảng. CI (kỳ vọng 0 dòng ngoài danh sách cho phép):
     ```sql
     SELECT rolname FROM pg_roles WHERE (rolbypassrls OR rolsuper) AND rolname NOT IN ('postgres');
     SELECT relname FROM pg_class WHERE relname='txn' AND NOT relforcerowsecurity;
     ```
  Ngoài ra thêm một kiểm thử chung chạy lại cả 8 phép thử và assert `foreign = 0` **cùng** `visible > 0` (để không PASS giả như ở C1).
- **C5.** Cột `plan` của Qdrant: ở 17.605 điểm Qdrant dùng filtered HNSW (recall 0,9933, p99 = 10,37 ms), còn ở 1.864 và 358 điểm nó chuyển sang payload-index scan (exact; recall = 1,0; p99 = 6,07 và 15,07 ms), với ngưỡng `full_scan_threshold` cỡ ~2.560 vector. Cùng một ý với luật chọn đường ở C2 (nhỏ thì quét exact, lớn thì dùng đồ thị), ngưỡng của Qdrant (~2.560 điểm) thấp hơn ngưỡng ~5.000 dòng đề xuất cho Postgres, cùng bậc độ lớn. Vì Qdrant không có RLS ở tầng DB, branch_id phải được **bắt buộc** bằng cơ chế bên ngoài: (a) API gateway/middleware **chèn filter `branch_id` từ JWT claim** và chặn truy cập trực tiếp Qdrant (client không tự đặt filter); (b) JWT/RBAC phía Qdrant với filter ràng buộc theo claim nếu phiên bản hỗ trợ; (c) tách collection hoặc shard theo chi nhánh. Cái giá: (a) và (b) chỉ có **một lớp bảo vệ**, một lỗi trong middleware là lộ toàn bộ dữ liệu (không có phòng thủ chiều sâu như RLS); (c) tăng chi phí vận hành và RAM (nhiều collection, index nhỏ lãng phí), khó truy vấn xuyên chi nhánh; và tách thêm một hệ thống thứ hai đồng nghĩa phải nhân đôi quy trình bảo mật, sao lưu, log và tài khoản (xem Phần E).

## Phần D: cuộc đua giờ cao điểm


Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-*.json` tương ứng: `results/race-hv2A202603419-qd-int8-20261207-214449.json`; `qd-int8`, `ef=64`; QPS 4019,9; p99 7,9 ms; recall 0,9504; ghost hits 0; `slo_met = True`

`insert_lag_p99_s`:	0,107 (giây) · `erasure_lag_p99_s`:	0,124 (giây)· `write_ratio`: 0,996


Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1.Vì sao chọn qd-int8?

a) Tỉ lệ QPS (tính từ khoảng 2420,6–2778,6 của qd-int8):

So với pg-hnsw (1264,8): 2420,6/1264,8 ≈ 1,91× đến 2778,6/1264,8 ≈ 2,20×, tức khoảng 1,9–2,2 lần.
So với pg-vchordrq (827,4): 2420,6/827,4 ≈ 2,93× đến 2778,6/827,4 ≈ 3,36×, tức khoảng 2,9–3,4 lần.

Ngoài QPS, qd-int8 còn có p99 thấp hơn (5,68–6,42 ms so với 13,35 và 22,34 ms) và dùng ít core hơn (≈1,9 so với 3,15 và 3,44).

b) Có, lớn hơn nhiều. Dao động 14,05% nghĩa là chạy lại có thể lệch cỡ đó. Kịch bản bất lợi nhất là qd-int8 ở mức thấp nhất (2420,6) còn pg-hnsw ở mức cao nhất: 1264,8 × 1,1405 ≈ 1442,5, vẫn thấp hơn 2420,6 gần 1000 QPS. Chênh lệch tối thiểu là +91%, gấp hơn 6 lần mức nhiễu 14%. Thứ hạng vì thế không bị đảo bởi nhiễu đo.

c) Lợi ích của int8:

Mỗi chiều chỉ 1 byte thay vì 4 byte, nên vector nhỏ hơn khoảng 4 lần. Duyệt HNSW chủ yếu bị giới hạn bởi băng thông bộ nhớ, nên đọc ít byte hơn là nhanh hơn. Dữ liệu cũng dễ nằm trong cache và RAM hơn.
Một thanh ghi SIMD chứa nhiều phần tử int8 hơn float32 (ví dụ 32 so với 8 trên 256-bit), và CPU có lệnh tích vô hướng số nguyên chuyên dụng. Mỗi lệnh vì thế xử lý được nhiều chiều hơn.
Cái giá là sai số lượng tử hoá, có thể làm recall giảm nhẹ. Đó là lý do phải chọn ef đủ cao ở
2. Vì sao ef=64?

a) Khoảng cách tới ngưỡng 0,90:

ef	recall	so với 0,90
16	0,8541	−0,0459 (dưới ngưỡng)
32	0,9037	+0,0037
64	0,9513	+0,0513
128	0,9741	+0,0741

Race đạt 0,9504, lệch sweep chỉ 0,0009, nên ef=64 tái lập tốt.

b) ef=32 chỉ hơn ngưỡng 0,0037 (0,37 điểm phần trăm). Đổi máy, số luồng, thứ tự chèn (đồ thị HNSW có yếu tố ngẫu nhiên) hay bộ truy vấn đều có thể làm recall nhích vài phần nghìn, và có thể rơi xuống dưới 0,90. Giảng viên chạy lại mà tụt dưới ngưỡng thì cấu hình bị coi là không đạt. ef=64 có biên 0,0513, đủ an toàn mà chưa quá tốn.

c) Tăng ef lên 128:

Được: recall tăng thêm 0,0228 (0,9513 → 0,9741).
Tốn: mỗi truy vấn duyệt nhiều nút hơn, nên latency/p99 tăng, QPS giảm và tốn CPU hơn. Nếu sweep.csv có QPS ở ef=128, bạn nên trích số đó để làm rõ.
Lợi ích giảm dần: ef gấp đôi chỉ thêm 0,0228, trong khi ngưỡng đã vượt từ lâu.
3. p99 khi tải cao

a) server_cores 3,83/4 nghĩa là CPU dùng khoảng 96%. Không còn core rảnh, nên request mới phải xếp hàng (hàng đợi của thread pool hay run queue) chờ tới lượt, cộng thêm chi phí chuyển ngữ cảnh. Thời gian chờ này nằm ngoài thời gian xử lý thật.

b) Khi CPU gần 100%, thời gian chờ tăng phi tuyến. Một số request may mắn được xử lý ngay, một số phải chờ lâu. Mean bị các request nhanh kéo xuống, còn p99 đo đúng phần đuôi bị xếp hàng, nên p99 phình ra nhiều hơn mean rất nhiều.

c) Có thể kết luận:

Trong các lần chạy này, pg-hnsw ở conc 16 bị bão hoà CPU (3,83/4) và p99 là 28,78 ms. qd-int8 ở conc 16 có p99 7,9 ms, thấp hơn khoảng 3,6 lần.
Nhất quán với Câu 1: qd-int8 cần ít core hơn nên khó bão hoà hơn. Đây là giả thuyết hợp lý, chưa phải chứng minh.

Không thể kết luận:

Rằng qd-int8 "nhanh hơn 3,6 lần" một cách nhân quả. Hai số khác engine, chế độ nguồn và có ghi hay không, nên chênh lệch có thể do các yếu tố này chứ không chỉ do engine.
Rằng nguyên nhân p99 cao của pg-hnsw chỉ là CPU bão hoà.
Rằng qd-int8 cũng không bão hoà ở conc 16, vì bạn chưa đưa server_cores của nó.
4. Độ tươi và xoá

a) Ca gian lận có tính thời gian thực. Nếu giao dịch hay mẫu gian lận vừa phát hiện chưa tìm được ngay, kẻ gian có thể lặp lại giao dịch trong khoảng trễ đó và hệ thống không chặn được. Insert lag 0,107 s thấp hơn ngưỡng 2 s khoảng 18–19 lần, đạt yêu cầu.

b) Với wait=True, lời gọi chỉ trả về sau khi thao tác đã được áp dụng (ghi vào WAL và cập nhật segment/index), nên truy vấn ngay sau đó sẽ thấy kết quả mới. Nếu không có wait=True thì lời gọi chỉ báo "đã nhận", chưa chắc đã thấy được.

c) Không. Ghost hits = 0 chỉ chứng minh điểm đã bị xoá không còn được trả về khi tìm kiếm. Trong các hệ vector như Qdrant, xoá thường là đánh dấu xoá, còn dữ liệu vật lý chỉ biến mất khi optimizer dọn hoặc gộp segment. Bản sao còn có thể nằm trong WAL, snapshot và backup. Nếu yêu cầu pháp lý là xoá hẳn khỏi đĩa, phải kiểm chứng thêm việc compaction và xử lý backup. Erasure lag 0,124 s chỉ đo thời gian biến mất khỏi kết quả tìm kiếm.

Về write_ratio 0,996: tôi không chắc định nghĩa. Nếu là tỉ lệ ghi thành công thì còn 0,4% thao tác không thành công, bạn cần đối chiếu định nghĩa trong báo cáo.
5. Cái giá của lựa chọn

a) Vì Qdrant không có RLS, lớp ứng dụng/dịch vụ phía trước (code truy vấn, API gateway hay middleware) phải tự gắn điều kiện chi nhánh vào mọi truy vấn. Kết quả chi nhánh 18 (recall 1,0, p99 6,07 ms) cho thấy lọc theo chi nhánh chạy đúng và nhanh, nhưng trách nhiệm đảm bảo thuộc về đội phát triển, kiểm thử và review, không phải CSDL.

b) Nếu lớp đó lỗi hoặc cấu hình sai, hậu quả là rò dữ liệu liên chi nhánh. Thí nghiệm leak-*.json ghi nhận view cấu hình sai làm lộ 178.136 dòng. Với ngân hàng, đó là sự cố bảo mật dữ liệu khách hàng: phải báo cáo và xử lý, có rủi ro vi phạm quy định bảo vệ dữ liệu cá nhân, thiệt hại uy tín và có thể bị phạt.

c) Thêm một hệ thống nghĩa là thêm công việc vận hành và tuân thủ:

Backup/khôi phục thảm hoạ, giám sát, vá lỗi, nâng cấp.
Phân quyền, mã hoá, nhật ký kiểm toán cho hệ mới.
Giữ dữ liệu đồng bộ với nguồn gốc (Postgres), nhất là xoá và thu hồi dữ liệu phải lan sang cả hai nơi.
Kiểm thử rò rỉ định kỳ cho lớp lọc chi nhánh.
Đánh giá rủi ro, đào tạo nhân sự cho công nghệ mới.
Chi phí tài nguyên: RAM 606,1 MB và đĩa 1082 MB (≈1,8 lần RAM, theo state.json). Con số này nhỏ, nên cái giá chính là công vận hành và rủi ro bảo mật, không phải phần cứng.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

_(Chưa làm. Cần LEGAL_NOTES.md, LAB.md mục 9 và số đo Phần D để trích dẫn điều khoản chính xác.)_

Lựa chọn (pgvector trong Postgres sẵn có / Qdrant tách riêng / kết hợp): \pgvector (Postgres + RLS, HNSW, iterative scan)

1. **Số đo** (p99, QPS tại recall ≥ 0,90, catch@1% ở cấu hình chọn, fill ở chi nhánh 1%): 1. Số đo
Race (qd-int8 ef=64): p99 7,9 ms, 4019,9 QPS, recall 0,9504. pg-hnsw ef=20: 1264,8 QPS, recall 0,905.
So sánh QPS: race (4019,9) gấp khoảng 3,2 lần pg-hnsw. Tuy vậy, chế độ nguồn khác nhau giữa các lượt đo, nên tôi dùng sweep làm số chính: qd-int8 gấp 1,9–2,2 lần. Cả hai mức đều lớn hơn dao động 14,05%.
Biên recall của pg-hnsw mỏng: 0,905 chỉ hơn ngưỡng 0,90 khoảng 0,005. Nếu chạy lại trên máy khác thì có thể tụt dưới ngưỡng, nên cần tăng ef hoặc kiểm lại trước khi triển khai.
Fill chi nhánh 1%: post-filter chỉ đạt recall 0,044, iterative đạt 1,0. Vì vậy phải bật iterative scan khi lọc chi nhánh.
Lưu ý bắt buộc: catch@1% (0,8915 exact) đo trên PaySim bằng pgvector, không phải trên cấu hình Qdrant. Con số này không áp dụng cho Qdrant.
2. **Cô lập chi nhánh** (cơ chế, đường rò đã kiểm thử, rủi ro còn lại):Ai ép điều kiện: RLS trong cơ sở dữ liệu, đặt điều kiện chi nhánh bằng SET LOCAL theo từng giao dịch, không giao cho lớp ứng dụng. Lý do là RLS chặn ngay tại nơi dữ liệu nằm, nên một truy vấn viết sai cũng không lấy được dòng của chi nhánh khác.

Các đường rò đã thử (leak-20261207-174346.json): Cách đúng là RLS với SET LOCAL cho 0 dòng của chi nhánh khác. Nếu quên đặt chi nhánh thì kết quả trả về rỗng, tức là lỗi theo hướng an toàn. Ngược lại, có ba đường rò rõ rệt. Thứ nhất, SET ở mức session trên connection pool làm lộ 17.605 dòng, vì giá trị chi nhánh của một phiên bị phiên khác dùng lại. Thứ hai, view chạy bằng quyền superuser làm lộ 178.136 dòng, và role có BYPASSRLS cũng lộ đúng 178.136 dòng, vì cả hai bỏ qua RLS. Thứ ba, hàm SECURITY DEFINER lộ dữ liệu ở 8 trên 10 lần thử, vì hàm chạy bằng quyền của người tạo thay vì người gọi. Hai biến thể an toàn là view đặt security_invoker=true và hàm SECURITY INVOKER, cả hai đều cho 0 dòng.

Cách sửa: chỉ dùng SET LOCAL, không dùng SET mức session trên pool. View phải đặt security_invoker=true. Hàm dùng SECURITY INVOKER. Role của ứng dụng không phải superuser và không có BYPASSRLS.

Rủi ro còn lại: Sau này có người tạo lại view, hàm hoặc role sai theo các kiểu trên, nên cần chạy kiểm tra rò định kỳ trong CI. Tài khoản quản trị vẫn thấy toàn bộ dữ liệu, nên phải giới hạn quyền và ghi log theo TT 09/2020, Điều 28 và 30. Ngoài ra lab chỉ thử các đường đã nêu, không đảm bảo đã bao quát mọi đường rò.

Về Qdrant: khi có filter thì không có dòng nào của chi nhánh khác (foreign_rows = 0), với recall 0,9933, 1,0 và 1,0 ở ba chi nhánh. Tuy nhiên lab không thử trường hợp quên filter, nên tôi không có bằng chứng rằng Qdrant an toàn khi lớp ứng dụng lỗi. Đây cũng là một lý do nghiêng về pgvector.
3. **Dữ liệu nhạy cảm và quyền xoá** (dẫn đúng điều, khoản; cơ chế xoá theo `customer_id`; `erasure_lag_p99_s` so với thời hạn; VACUUM và optimizer; khi nào được giữ lại hồ sơ và vector nằm ở đâu): Erasure lag 0,124 s so với thời hạn: Thời hạn phản hồi 2 ngày làm việc (tối thiểu 48 giờ, tức hơn 170.000 giây) lớn hơn 0,124 s cỡ một triệu lần. Con số đó chỉ cho thấy bản ghi biến khỏi kết quả tìm kiếm, chưa chứng minh xoá vật lý. Thời hạn pháp lý còn bao gồm khâu tiếp nhận, xác minh, xử lý bản sao và phản hồi.

Dữ liệu còn nằm ở đâu sau khi xoá:

Dòng chết trong bảng Postgres cho tới khi VACUUM, và các nút trong chỉ mục HNSW.
WAL.
Bản sao lưu và hệ dự phòng.
Log (nếu có ghi nội dung truy vấn).
Với Qdrant (nếu dùng): segment chưa được optimizer dọn, WAL và snapshot.

Lab chưa kiểm chứng xoá vật lý. Bản sao lưu chỉ hết khi chu kỳ lưu giữ kết thúc, và cần ghi rõ điều đó trong quy trình.

Trường hợp được giữ lại hồ sơ (lựa chọn của tôi): hồ sơ giao dịch mà pháp luật bắt buộc lưu giữ, và hồ sơ cần cho điều tra gian lận đang diễn ra. Khi giữ lại thì phải thông báo cho khách hàng theo Luật 91, Điều 14 khoản 5. Tôi chỉ dựa vào số điều bạn cung cấp, chưa đọc nội dung Điều 14 khoản 2 và Điều 19, bạn cần đối chiếu.

Vector có giúp xác định khách hàng không? Có. Vector sinh ra từ đặc trưng giao dịch của một người và gắn với bản ghi qua khoá. Ngay cả khi chỉ có vector, các giao dịch gần như duy nhất của một người có thể bị đối chiếu lại với dữ liệu khác. Vì vậy phải coi vector là dữ liệu cá nhân và xoá cùng bản ghi gốc.
4. **Vận hành theo TT 09/2020** (cấp độ hệ thống, loại thông tin và mã hoá khi lưu, sao lưu và khôi phục, log, tài khoản dịch vụ; thêm một hệ thống thì phải làm thêm gì):Phân loại: vector là thông tin cá nhân (Điều 4, vì sinh từ thông tin giao dịch) và đồng thời là thông tin bí mật (hạn chế tiếp cận theo quy định của ngân hàng). Do đó phải mã hoá hoặc bảo vệ khi lưu (Điều 8).

Cấp độ: cấp 3. Lý do: phát hiện gian lận phục vụ khách hàng 24/7, không chấp nhận ngừng ngoài kế hoạch (Điều 5). Hệ nhiều thành phần lấy cấp cao nhất. Nếu hệ thống chứa dữ liệu từ 10 triệu khách trở lên thì phải nâng lên cấp 4. Tập 95.000 dòng của lab không cho biết điều này.

Nếu thêm Qdrant thì phải làm thêm:

Mã hoá khi lưu (Điều 8).
Sao lưu tự động trong 24 giờ và thử khôi phục ít nhất mỗi năm (Điều 22).
Log 3 tháng trực tuyến và 1 năm sao lưu (Điều 26).
Tài khoản dịch vụ có người chịu trách nhiệm, phân quyền tối thiểu (Điều 28, 30).
Hệ dự phòng thay được hệ chính trong 4 giờ (Điều 49–52).
Phương án khôi phục cho thay đổi này (Điều 41).

Với pgvector, phần lớn các việc trên đã nằm trong quy trình của Postgres hiện có.

Tôi chưa kiểm tra các sửa đổi sau năm 2020 của Thông tư 09/2020.
5. **Rollback** (cách quay lại và thời gian): Quay về cái gì, bằng cách nào: Quay về đường tìm kiếm hiện có trên Postgres (quét chính xác hoặc quy trình cũ), bằng một công tắc cấu hình (feature flag) để chuyển ngay mà không cần triển khai lại. Phương án này phải được diễn tập trước khi chạy thật, vì TT 09/2020 Điều 41 yêu cầu mỗi thay đổi phải có phương án khôi phục.

Dữ liệu ghi trong lúc chạy hệ mới: Vì chọn pgvector, mọi thao tác thêm, sửa, xoá đều nằm sẵn trong Postgres, là nguồn dữ liệu gốc, nên khi rollback không cần đối soát hay phát lại gì. Nếu sau này dùng Qdrant thì phải ghi nhật ký thay đổi (outbox) để phát lại hoặc dựng lại chỉ mục, đặc biệt là các lệnh xoá, nếu không dữ liệu đã yêu cầu xoá có thể còn sót ở một trong hai hệ.

Thời gian build đã đo (khoảng 95.000 dòng): pg-vchordrq mất 11,8 s. qd-int8 mất 25,2 s để nạp và 10,3 s để build. pg-hnsw mất 105,3 s, chậm nhất. Với rollback, thời gian dựng lại chỉ mục là yếu tố quan trọng, và đây là điểm bất lợi của pg-hnsw so với hai cấu hình còn lại.

Quy mô ngân hàng thật: Ngân hàng thật lớn hơn nhiều so với 95.000 dòng, nên các con số trên không ngoại suy trực tiếp được. Chỉ để minh hoạ, nếu thời gian tăng tuyến tính thì 10 triệu dòng với pg-hnsw cần khoảng 3 giờ. Nhưng build HNSW thường tăng nhanh hơn tuyến tính và tốn nhiều RAM, nên đây chỉ là ước tính chứ không phải số đo. Cần chạy thử ở quy mô lớn hơn để biết thời gian dựng lại chỉ mục khi rollback, và để xác định hệ thống có thuộc cấp 4 (dữ liệu từ 10 triệu khách) hay không. Trong lúc chờ dựng lại, hệ thống phải có đường tìm kiếm dự phòng đủ dùng, để không phải ngừng dịch vụ ngoài kế hoạch.
6. **Giới hạn của bằng chứng**: Chế độ nguồn khác nhau giữa các lượt đo. Đây là giới hạn nặng nhất vì QPS và p99 là cơ sở so sánh các engine. Sweep và race cho qd-int8 khác nhau (2420,6–2778,6 so với 4019,9). Chênh lệch giữa các engine nên đọc là xu hướng chứ chưa phải con số chính xác.
Dữ liệu mô phỏng và quy mô nhỏ. PaySim với khoảng 95.000 dòng không phản ánh phân bố gian lận thật. Catch@1% đo trên pgvector, và hành vi ở quy mô ngân hàng chưa được kiểm chứng.
Chưa kiểm chứng xoá vật lý. Erasure lag 0,124 s và ghost hits = 0 chỉ chứng minh hết trả về khi tìm kiếm. Kết luận về quyền xoá còn thiếu bằng chứng về segment, WAL và bản sao lưu.

## Ghi chú dùng AI

Công cụ đã dùng, dùng vào việc gì, phần nào bạn tự kiểm lại bằng số đo: - Antigravity (Gemini): cài môi trường, chạy lệnh đo Phần A–C và churn, giải thích lỗi.
- Claude Code: gỡ lỗi kết nối và chế độ nguồn; chạy churn và race theo cấu hình tôi chọn; đối chiếu số trong báo cáo với results/; đưa câu hỏi gợi ý và số liệu.

- Tôi đã tự kiểm lại: report 
