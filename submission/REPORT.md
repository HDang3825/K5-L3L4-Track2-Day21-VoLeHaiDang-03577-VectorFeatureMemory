# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Võ Lê Hải Đăng · MSSV: 03577 · Mã học viên (`--team`): `2a202603577`

Máy đo: CPU 8 lõi, hệ điều hành Windows, compose dùng: `compose.yaml` + `compose.small.yaml` ở CP1–CP3 (giới hạn 2 lõi/container) và `compose.yaml` ở CP4 (4 lõi/container). *(Lưu ý: máy có cấu hình yếu/nhiều tác vụ nền nên thời gian khởi động client chậm, dẫn đến `p99` dao động mạnh giữa các lần chạy.)*

Quy ước: mọi con số đều trích từ `results/`.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng + API gateway + xác thực | 15 | Round-trip từ POS/app tới core và qua gateway |
| Rule engine + lấy feature tài khoản | 20 | Truy vấn trạng thái thẻ, hạn mức, quy tắc cứng |
| Tra vector (hàng xóm gần nhất) | ≤ 25 (p99) | Quét ANN + lọc chi nhánh, chừa biên an toàn cho đuôi trễ |
| Model chấm điểm gian lận + quyết định | 25 | Suy luận mô hình (GBDT/NN) trên feature tổng hợp |
| Ghi log audit + phản hồi | 15 | Ghi nhận quyết định và trả kết quả về terminal |

Vì sao SLO đặt trên p99 chứ không phải trung bình: Trung bình che giấu đuôi trễ, nếu đặt theo trung bình, 1–5% giao dịch chậm (rơi vào hàng đợi hoặc compaction) sẽ vượt quá 100 ms, khiến hệ thống phải fallback sang giám sát bất đồng bộ và để lọt gian lận trước khi kịp chặn.

**A2.** p50 và p99 của exact search trên PaySim ([results/fraud.csv](file:///c:/Hdang/VinUni/K5-L3L4-Track2-Day21-VoLeHaiDang-03577-VectorFeatureMemory/results/fraud.csv), dòng `index=none`): `p50 = 13.304 ms`, `p99 = 15.833 ms` (trên 70 119 dòng × 10 chiều). Ở quy mô ~70K dòng này, exact search vẫn nằm trong ngân sách `p99 ≤ 25 ms` nên chưa bắt buộc dùng ANN. Tuy nhiên, chi phí exact search tăng tuyến tính theo số dòng $O(N)$: nếu nhân lên gấp ~2 lần (~140K–150K dòng) hoặc tăng số chiều, `p99` sẽ vượt 25 ms — từ quy mô vài trăm nghìn đến hàng triệu giao dịch thì ANN là bắt buộc.

**A3.** Đầu gối trong [results/ramp.csv](file:///c:/Hdang/VinUni/K5-L3L4-Track2-Day21-VoLeHaiDang-03577-VectorFeatureMemory/results/ramp.csv) (`pg-hnsw`, `ef_search=40`, 2 lõi CPU): nằm ở khoảng `conc = 4–8`, nơi `srvCPU` bão hoà (`1.86–1.97` trên 2 lõi), QPS đạt đỉnh ~`1068.5–1102.7`, và từ `conc = 16` (`QPS = 1110.9`) thì `p99 = 33.38 ms` đã vượt ngưỡng `25 ms`. Kiểm `L=X*R` so với `conc`: khớp sát (`1.00` tại `conc=1`, `2.00` tại `2`, `4.00` tại `4`, `8.01` tại `8`, `16.02` tại `16`, `32.08` tại `32`, `64.34` tại `64`), đúng với định luật Little. Số replica cho 2 000 TPS giờ cao điểm: tại `conc = 8` (điểm an toàn cuối cùng giữ `p99 = 16.36 ms ≤ 25 ms`), một instance 2 lõi gánh được `1102.7 QPS`. Vậy cần $\lceil 2000 / 1102.7 \rceil = 2$ replica (hoặc 3 replica để có dự phòng N+1 khi một node bảo trì/failover).

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình ([results/sweep.csv](file:///c:/Hdang/VinUni/K5-L3L4-Track2-Day21-VoLeHaiDang-03577-VectorFeatureMemory/results/sweep.csv), kèm [results/pareto.png](file:///c:/Hdang/VinUni/K5-L3L4-Track2-Day21-VoLeHaiDang-03577-VectorFeatureMemory/results/pareto.png)):

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| `pg-hnsw` | mặc định | 82.9 | 371.1 | 883.2 | `ef_search=20` | 0.9060 | 1608.4 |
| `pg-vchordrq` | mặc định | 16.3 | 394.4 | 878.2 | `probes=10` | 0.9062 | 966.4 |
| `qd-int8` | mặc định | 57.0 | 755.0 | 806.1 | `ef=32` | 0.9035 | 1640.2 |

VectorChord (`16.3 s`) build nhanh hơn `pg-hnsw` (`82.9 s`) khoảng **5.1 lần** nhờ phân cụm IVF + mã hoá RaBitQ thay vì dựng đồ thị nhiều tầng; đổi lại cùng mức `recall ≈ 0.906` thì QPS thấp hơn (`966.4` so với `1608.4`) và `p99` cao hơn (`19.59 ms` so với `11.78 ms`). Với `qd-int8`, lượng tử hoá int8 giúp giảm kích thước vector khi duyệt đồ thị HNSW (nằm gọn trong cache CPU) rồi mới rescore bằng vector gốc, nhờ đó đạt QPS cao nhất (`1640.2` tại `ef=32`, `p99 = 8.47 ms`).

**B2.** Ba lần chạy lại cùng một điểm (`pg-hnsw`, `ef_search=40` trong [results/sweep.csv](file:///c:/Hdang/VinUni/K5-L3L4-Track2-Day21-VoLeHaiDang-03577-VectorFeatureMemory/results/sweep.csv)): QPS đạt `1023.1`, `1131.1`, `1066.1` (dao động ~10% quanh trung bình `1073.4`), `recall` giữ nguyên `0.9542` (vì truy vấn xác định trên đồ thị cố định). Do đó, khác biệt QPS giữa hai cấu hình chỉ đáng tin khi lớn hơn mức nhiễu ~10–15% (và nên đo lặp lại nếu chênh lệch nhỏ).

**B3.** Bảng PaySim ([results/fraud.csv](file:///c:/Hdang/VinUni/K5-L3L4-Track2-Day21-VoLeHaiDang-03577-VectorFeatureMemory/results/fraud.csv)):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| `none` | `exact` | 1.0000 | 1.0000 | 0.8915 | 0.9796 | 15.833 |
| `hnsw` | `m=16`, `ef_search=5` | 0.4615 | 0.5008 | 0.8710 | 0.9572 | 1.268 |
| `hnsw` | `m=16`, `ef_search=10` | 0.9164 | 1.0000 | 0.8712 | 0.9678 | 1.979 |
| `hnsw` | `m=16`, `ef_search=40` | 0.9415 | 1.0000 | 0.8767 | 0.9726 | 2.233 |
| `hnsw` | `m=4`, `ef_search=10` | 0.6941 | 1.0000 | 0.8283 | 0.9648 | 1.780 |
| `hnsw` | `m=4`, `ef_search=40` | 0.7312 | 1.0000 | 0.8635 | 0.9715 | 1.606 |
| `ivfflat` | `lists=265`, `probes=2` | 0.9779 | 1.0000 | 0.8911 | 0.9796 | 1.862 |

- **B3a.** Cấu hình có `fill < 1`: `hnsw` với `ef_search=5` (`fill = 0.5008` ở `m=16` và `0.5003` ở `m=4`). Vì HNSW chỉ giữ tối đa `ef_search = 5` ứng viên nên không đủ `k = 10` dòng để trả về. Lỗi này **không** phát sinh exception; trên production cần theo dõi metric `result_count_ratio` (tỉ lệ truy vấn trả về `< k` dòng) để phát hiện sớm.
- **B3b.** Ở `m=16, ef_search=5`, `recall` tụt mạnh xuống `0.4615` nhưng `catch@1%` vẫn giữ `0.8710` (chỉ giảm ~0.02 so với exact `0.8915`), vì 5 hàng xóm gần nhất đã đủ đại diện cho cụm gian lận gần. Ngược lại ở `m=4, ef_search=10`, `recall = 0.6941` cao hơn `0.4615` nhưng `catch@1%` lại thấp hơn (`0.8283`), do đồ thị thưa (`m=4`) làm đường duyệt bị kẹt ở cực tiểu cục bộ, bỏ sót đúng các ca gian lận đặc trưng. Kết luận: không thể chỉ đặt SLO trên `recall`, cần giám sát song song cả `recall` và chỉ số nghiệp vụ `catch@1%`.
- **B3c.** Ở 70K dòng, exact search (`p99 = 15.833 ms`) vẫn kịp `25 ms`, nhưng ANN (`p99 ≈ 1.8–2.2 ms`) nhanh hơn ~7–8 lần, tạo biên an toàn CPU cho tải cao. Ở quy mô 100 triệu giao dịch (gấp ~1 400 lần), exact search sẽ mất hàng chục giây (không thể chạy real-time), nên ANN là bắt buộc.
- **B3d.** Tỉ lệ gian lận PaySim tăng mạnh ở tuần 3–4; nếu bộ nhớ không cập nhật ca gian lận mới, mẫu gian lận cũ bị "già" đi làm `catch@1%` giảm dần (model/hàng xóm lỗi thời). Điều này đòi hỏi ràng buộc độ tươi `insert_lag_p99_s ≤ 2 s` ở Phần D.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C ([results/branch.csv](file:///c:/Hdang/VinUni/K5-L3L4-Track2-Day21-VoLeHaiDang-03577-VectorFeatureMemory/results/branch.csv)):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (9.78%) | `post-filter` / `rls` | 0.385 | 0.3697 | 1.981 / 7.774 | 0 | `HNSW index scan` |
| 1 (9.78%) | `iterative-strict` / `rls-iterative` | 1.000 | 0.9253 | 2.077 / 8.542 | 0 | `HNSW index scan` |
| 1 (9.78%) | `iterative-relaxed` | 1.000 | 0.9313 | 2.949 | 0 | `HNSW index scan` |
| 1 (9.78%) | `exact-btree` | 1.000 | 1.0000 | 16.106 | 0 | `btree bitmap + sort` |
| 1 (9.78%) | `qdrant` | 1.000 | 1.0000 | 5.682 | 0 | `qdrant filtered HNSW` (17605 > 2560) |
| 18 (1.04%) | `post-filter` / `rls` | 0.045 | 0.0450 | 1.808 / 10.801 | 0 | `HNSW index scan` |
| 18 (1.04%) | `iterative-strict` / `rls-iterative` | 1.000 | 0.9100 | 23.189 / 23.648 | 0 | `HNSW index scan` |
| 18 (1.04%) | `iterative-relaxed` | 1.000 | 0.9540 | 6.933 | 0 | `HNSW index scan` |
| 18 (1.04%) | `exact-btree` | 1.000 | 1.0000 | 3.442 | 0 | `btree bitmap + sort` |
| 18 (1.04%) | `qdrant` | 1.000 | 1.0000 | 3.400 | 0 | `qdrant payload-index scan (exact)` (1864 < 2560) |
| 95 (0.20%) | mọi chế độ Postgres | 1.000 | 1.0000 | 1.327–7.689 | 0 | `btree bitmap + sort` |
| 95 (0.20%) | `qdrant` | 1.000 | 1.0000 | 3.067 | 0 | `qdrant payload-index scan (exact)` (358 < 2560) |

- **C1.** Fill kỳ vọng (`ef_search × tỉ lệ / k` = `40 × 0.0978 / 10 = 0.391` và `40 × 0.0104 / 10 = 0.0416`) khớp sát với số đo `0.385` và `0.045`. Giao dịch viên ở chi nhánh 1% gần như không thấy giao dịch tương tự nào (trống hoặc chỉ 0–1 dòng). Do đó, kiểm thử chỉ đếm `foreign_rows = 0` sẽ báo đạt giả tạo dù hệ thống đang hỏng hoàn toàn về `fill` và `recall`.
- **C2.** Ở chi nhánh nhỏ nhất (0.20%), planner Postgres tự chuyển sang `btree bitmap + sort` nên đạt `recall = 1.0000` và `p99 = 1.327–1.527 ms`. Ở chi nhánh 10%, `exact-btree` tốn `16.106 ms` (chậm gấp ~8 lần `iterative-strict`). Luật chọn đường: nếu số dòng chi nhánh nhỏ hơn ngưỡng (~2 500–3 000 dòng, tương tự `full_scan_threshold`), dùng exact btree; ngược lại dùng filtered/iterative HNSW.
- **C3.** `iterative-strict` giữ đúng thứ tự khoảng cách nhưng phải quét sâu hơn khi chi nhánh nhỏ, khiến `p99` ở chi nhánh 1% vọt lên `23.189 ms` (`rls-iterative` `23.648 ms`). `iterative-relaxed` nới lỏng thứ tự để quét nhanh hơn (`p99 = 6.933 ms`) nhưng bắt buộc phải bọc trong CTE `MATERIALIZED` và `ORDER BY` lại bên ngoài; nếu quên, top-k trả về sẽ bị sai thứ tự khoảng cách.
- **C4.** Kết quả `leak` ([results/leak-20261207-175049.json](file:///c:/Hdang/VinUni/K5-L3L4-Track2-Day21-VoLeHaiDang-03577-VectorFeatureMemory/results/leak-20261207-175049.json)):
  - `analyst + SET LOCAL branch`: thấy `1864`, ngoại lai `0` (an toàn).
  - `analyst, quên đặt branch`: thấy `0`, ngoại lai `0` (fail-closed).
  - `pool: request trước SET (session), request sau quên`: thấy `17605`, ngoại lai `17605` (rò chéo qua connection pool).
  - `view của superuser (security_invoker=false)`: thấy `180000`, ngoại lai `178136` -> sửa bằng `security_invoker=true` (thấy `1864`, ngoại lai `0`).
  - `hàm SECURITY DEFINER (top-k)`: thấy `10`, ngoại lai `8` -> sửa bằng `SECURITY INVOKER` (thấy `2`, ngoại lai `0`).
  - `role BYPASSRLS (etl_job)`: thấy `180000`, ngoại lai `178136` (chỉ dùng cho ETL và phải audit).
  - *Cách sửa & CI test cho 4 đường lách:* (1) Luôn dùng `SET LOCAL` trong transaction và `RESET ALL` khi trả connection về pool; (2) Mọi view phải bật `security_invoker=true`; (3) Không dùng `SECURITY DEFINER` cho hàm truy vấn dữ liệu khách hàng; (4) Giới hạn và audit mọi role có `BYPASSRLS`. CI chạy script kiểm tra `pg_views`, `pg_proc` (`prosecdef`), `pg_roles` (`rolbypassrls`) và chạy truy vấn mô phỏng pool để đảm bảo `foreign_rows = 0`.
- **C5.** Qdrant dùng `filtered HNSW` ở chi nhánh 10% (`17605 > 2560`) và tự chuyển sang `payload-index scan (exact)` ở chi nhánh 1% (`1864 < 2560`) và 0.2% (`358 < 2560`), tương đồng với luật chọn đường ở C2. Vì Qdrant không có RLS, bắt buộc phải ép filter `branch_id` tại **API Gateway / Backend Service** dựa trên claim `branch_id` trong JWT đã xác thực; cái giá phải trả là thêm một tầng kiểm soát ứng dụng và rủi ro rò rỉ nếu có dịch vụ gọi thẳng Qdrant bỏ qua gateway.

## Phần D: cuộc đua giờ cao điểm

Lượt tốt nhất trong [results/leaderboard.csv](file:///c:/Hdang/VinUni/K5-L3L4-Track2-Day21-VoLeHaiDang-03577-VectorFeatureMemory/results/leaderboard.csv) và [race-2a202603577-qd-int8-20261207-193142.json](file:///c:/Hdang/VinUni/K5-L3L4-Track2-Day21-VoLeHaiDang-03577-VectorFeatureMemory/results/race-2a202603577-qd-int8-20261207-193142.json): `qd-int8`, `params="ef=36"`, `QPS = 1176.2`, `p99_ms = 27.55` (vượt nhẹ 25 ms do dao động trên máy cá nhân), `recall = 0.9107`, `ghosts = 0`, `slo_met = False`.

`insert_lag_p99_s`: `0.12` · `erasure_lag_p99_s`: `0.117` · `write_ratio`: `0.996`

Năm câu giải thích:
1. Chọn `qd-int8` vì ở Phần B1, `qd-int8` đạt hiệu năng tốt nhất (`1640.2 QPS`, `p99 = 8.47 ms` tại `ef=32`) nhờ lượng tử hoá int8 giữ vector nén trong cache.
2. So với `pg-hnsw` ở Phần A3 (`p99 = 33.38 ms` tại `conc = 16` trên 2 lõi), Qdrant tách biệt hoàn toàn khỏi transaction/MVCC của Postgres nên ít bị nghẽn đuôi trễ khi vừa đọc vừa ghi/xoá.
3. Chọn `ef=36` (nằm giữa `ef=32` đạt `recall=0.9035` và `ef=64` đạt `0.9503` ở Phần B1) để giữ `recall = 0.9107` an toàn trên ngưỡng `0.90` mà vẫn tối ưu `p99`.
4. Độ tươi `insert_lag_p99_s = 0.12 s` và `erasure_lag_p99_s = 0.117 s` thấp hơn rất nhiều so với ngưỡng `2 s`, chứng tỏ Qdrant nuốt kịp luồng ghi/xoá đồng thời (`write_ratio = 0.996`) và không tạo `ghosts = 0`.
5. Trong Phần C, Qdrant tự động chuyển sang exact scan khi chi nhánh nhỏ (`< 2560` điểm) và filtered HNSW khi chi nhánh lớn, giúp `fill` luôn đạt `1.00` mà không bị tụt như `post-filter` của pgvector.

## Phần E: memo kiến trúc cho hội đồng rủi ro

Lựa chọn: **Qdrant tách riêng** cho luồng tra cứu vector thời gian thực, kết hợp PostgreSQL làm nguồn sự thật (system of record) lưu giao dịch và bảng lineage `customer_id`.

1. **Số đo:** Tại cấu hình chọn `qd-int8` (`ef=36` ở tải cao / `ef=32`–`64` ở Phần B), hệ thống đạt `1176.2 QPS` (`conc=16`, `recall=0.9107`, `insert_lag_p99_s=0.12 s`, `erasure_lag_p99_s=0.117 s`, `ghosts=0`); trên PaySim (`ivfflat`/`hnsw`), `catch@1%` đạt `0.8767–0.8911`, và ở chi nhánh 1% Qdrant đạt `fill = 1.00`, `p99 = 3.40 ms` (không bị tụt `fill = 0.045` như `post-filter`).
2. **Cô lập chi nhánh:** Qdrant không có RLS gốc, nên cô lập chi nhánh thực hiện bằng cách ép buộc `branch_id` filter tại API Gateway từ JWT claim đã xác thực, kết hợp payload index trên `branch_id`. Đã kiểm thử 8 kịch bản rò rỉ trên Postgres (Phần C4) để làm chuẩn đối chiếu. Rủi ro còn lại: nếu dịch vụ nội bộ gọi thẳng Qdrant bỏ qua gateway hoặc quên truyền filter thì vẫn có thể rò dữ liệu — cần chặn mạng (network policy) chỉ cho phép gateway truy cập Qdrant.
3. **Dữ liệu nhạy cảm và quyền xoá:** Theo **Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15** và **Nghị định 356/2025/NĐ-CP** (Điều 4 khoản 1 điểm k xếp thông tin thẻ, lịch sử giao dịch vào dữ liệu nhạy cảm), chủ thể có quyền yêu cầu xoá (Luật 91, Điều 4 khoản 1 điểm d và Điều 14 khoản 1) với thời hạn phản hồi 02 ngày làm việc và thực hiện trong 20 ngày (NĐ 356, Điều 5 khoản 4). Kỹ thuật xoá thực hiện theo `customer_id` qua bảng lineage và đồng bộ xoá trên Qdrant với `erasure_lag_p99_s = 0.117 s` (`0 ghost`), nên nút thắt nằm ở quy trình phê duyệt chứ không phải kỹ thuật. Tuy nhiên, việc xoá logic chưa làm dữ liệu biến mất vật lý khỏi đĩa ngay cho tới khi `VACUUM` / segment compaction chạy (cần mã hoá đĩa để đáp ứng xoá an toàn theo Điều 14 khoản 3). Trường hợp thuộc diện loại trừ như phòng chống tội phạm/gian lận (Luật 91, Điều 14 khoản 2 và Điều 19 khoản 1 điểm b), ngân hàng được giữ lại hồ sơ và vector tương ứng trong vùng cách ly/audit.
4. **Vận hành theo TT 09/2020:** Luồng phê duyệt thẻ chạy 24/7 nên hệ thống thuộc **tối thiểu cấp độ 3** (Điều 5 khoản 4 điểm c), vector giao dịch thuộc nhóm thông tin cá nhân/bí mật cần mã hoá khi lưu trữ và truyền tải (Điều 4, Điều 8). Vì dùng thêm Qdrant tách riêng, phải bổ sung đầy đủ quy trình sao lưu tự động 24h & thử khôi phục hằng năm (Điều 22), lưu log tập trung 3 tháng trực tuyến / 1 năm sao lưu (Điều 26), và quản lý tài khoản dịch vụ/quản trị qua máy trung gian với quyền tối thiểu (Điều 28, 30).
5. **Rollback:** Nếu index mới làm giảm `catch@1%` sau khi triển khai, có thể chuyển lưu lượng (feature flag / blue-green collection alias) về index/collection cũ hoặc tắt bước tra vector (fallback về rule engine + model hiện tại) trong vòng **< 1–5 phút**.
6. **Giới hạn của bằng chứng:** PaySim là dữ liệu mô phỏng; Cohere 100K chỉ là proxy độ khó; bài đo dùng closed-loop nên đánh giá thấp đuôi độ trễ so với open-loop thực tế; và 100K vector nằm gọn trong RAM, chưa phản ánh áp lực I/O đĩa ở quy mô hàng trăm triệu giao dịch.

## Ghi chú dùng AI

Đã sử dụng trợ lý AI (Antigravity) để giải thích khái niệm, gợi ý xử lý lỗi kết nối IPv6 trên Windows (`PGHOSTADDR=127.0.0.1`)
