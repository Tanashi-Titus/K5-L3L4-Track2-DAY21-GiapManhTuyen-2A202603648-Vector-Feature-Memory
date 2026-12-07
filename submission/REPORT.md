# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: **Giáp Mạnh Tuyên** · MSSV / mã học viên: `2A202603648`

Máy đo: Dell Inspiron 3593; Intel Core i7-1065G7 @ 1.30 GHz, 8 logical CPU; RAM 8 GB (7.8 GiB khả dụng theo Windows); Windows 10 Home 22H2, build 19045. Docker dùng `compose.yaml` + `compose.small.yaml` (cpuset 0–5). Các lệnh đo và cấu hình có trong `results/`; CPU/throttling của container không được đọc vì môi trường này không cung cấp số liệu cgroup.

## Phần A: ngân sách SLO

**A1.** Một phân bổ thiết kế minh hoạ cho tổng 100 ms (không phải số đo):

| Bước | Ngân sách (ms) | Lý do |
|---|---:|---|
| Mạng vào/ra, gateway | 10 | Dự phòng cho hai chặng mạng nội bộ |
| Rule engine | 15 | Luật thẻ, hạn mức và trạng thái tài khoản |
| Mô hình gian lận chính | 35 | Chấm điểm feature sẵn có |
| Tra giao dịch tương tự | 25 | SLO p99 của lab |
| Ghi quyết định/audit | 10 | Ghi bền vững, không đồng bộ tuỳ tiện |
| Điều phối và dự phòng | 5 | Serialization, lịch CPU và phần đuôi |
| **Tổng** | **100** | |

p99 quan trọng vì 1% truy vấn chậm nhất vẫn là lượng giao dịch đáng kể ở giờ cao điểm; trung bình có thể che khuất timeout và hàng đợi. Các p99 của từng bước không cộng thành p99 toàn luồng một cách chính xác, nên đây là ngân sách để đo và điều chỉnh, cần kiểm tra lại p99 end-to-end.

**A2.** Exact trên PaySim: p50 **21.578 ms**, p99 **687.606 ms** (`results/fraud.csv`, `index=none`, `k=10`). Ở bộ nhớ khoảng 70 nghìn × 10 chiều, p99 đã vượt ngân sách tra cứu 25 ms nên ANN có lợi ngay trên máy này. Nếu chi phí exact tăng tuyến tính theo số dòng, 100 triệu dòng lớn hơn khoảng 1,429 lần: p99 ngoại suy khoảng **982 giây**. Đây chỉ là ngoại suy thô; cần benchmark hệ thống thật vì cache, song song hoá và IO làm thay đổi độ dốc.

**A3.** Ramp hợp lệ `pg-hnsw`, `ef_search=40`: tại 1/2/4/8/16/32/64 client, QPS lần lượt là 448.8/602.4/721.5/497.1/705.8/646.1/403.9; p99 tương ứng 4.68/7.70/11.92/83.55/62.17/189.71/674.83 ms (`results/ramp.csv`, `errors=0`). Đầu gối vận hành theo SLO là **4 client**: đạt 721.5 QPS, p99 11.92 ms; từ 8 client p99 vượt 25 ms và QPS dao động. (L=X×R) lần lượt xấp xỉ 1.00/2.00/4.00/8.05/16.01/32.21/64.94, gần bằng số client; đây là closed-loop nên chưa phản ánh đầy đủ coordinated omission của tải open-loop.

Để phục vụ 2,000 TPS, phép chia thô (ceil(2000/721.5)=3) replica theo năng lực tại đầu gối. Ba replica không để lại headroom cho lỗi hay biến động; production cần thêm dự phòng và đo lại bằng tải open-loop, nên 3 là mức tính toán tối thiểu chứ chưa phải sizing được chứng minh. Biểu đồ: [ramp.png](../results/ramp.png). Hai hàng lỗi ban đầu ở concurrency 1 và 2 không được đưa vào đường đo.

## Phần B: index và đánh đổi

**B1.** Điểm đầu tiên đạt recall ≥ 0.90 trong sweep, concurrency 8:

| Engine | `--opt` | Build (s) | Index/disk (MB) | RAM (MB) | `--set` | Recall | QPS | Ghi chú |
|---|---|---:|---:|---:|---|---:|---:|---|
| `pg-hnsw` | mặc định | 108.2 | 371.1 | 884.3 | `ef_search=20` | 0.9037 | 642.0 | p99 112.04 ms |
| `pg-vchordrq` | mặc định | 310.8 | 394.4 | 896.6 | `probes=10` | 0.9102 | 749.4 | p99 26.17 ms |
| `pg-halfvec` | mặc định | 283.2 | 185.6 | 975.4 | `ef_search=20` | 0.9070 | 882.2 | p99 24.67 ms |
| `qd-int8` | mặc định | 32.3 | 402.0 | 479.9 | `ef=32` | 0.9073 | 315.6 | p99 24.40 ms; 8 lỗi worker, nên QPS không phải phép đo sạch |

Nguồn: `results/sweep.csv`, các dòng nêu engine/setting; trạng thái build bổ sung trong `results/state.json`. VectorChord mất **2.87× thời gian build** HNSW (310.8/108.2) trong lần đo này; ở điểm recall đầu tiên ≥0.90, QPS cao hơn HNSW nhưng p99 tương đương và thấp hơn đáng kể so với điểm khác của chính nó. `halfvec` giảm index khoảng **50.0%** so với HNSW (185.6 so với 371.1 MB); ít byte hơn có thể giảm băng thông bộ nhớ/cache miss và tăng QPS, nhưng RAM đo được không giảm vì còn table, cache và overhead. Pareto: [pareto.png](../results/pareto.png). Các lượt sweep có lỗi worker được giữ nguyên trong CSV và không dùng để khẳng định cấu hình thắng.

**B2.** Điểm lặp `pg-hnsw`, `ef_search=40`, concurrency 8 có một lượt sạch: QPS 771.8, recall 0.9536. Các lượt lặp khác ghi QPS 374.8 và 178.5 nhưng mỗi lượt có `errors=8` (`results/sweep.csv`, các hàng `pg-hnsw`, `ef_search=40`); do đó hiện **không có đủ ba lần hợp lệ** để ước lượng độ dao động. Chưa có ngưỡng chênh lệch thống kê đáng tin; cần chạy lại ba lần cùng cấu hình, không lỗi, rồi so spread với chênh lệch giữa cấu hình. Không kết luận khác biệt QPS hiện tại là do tham số.

**B3.** PaySim (`results/fraud.csv`; `catch_at_fpr` là catch@1%):

| Index / tham số | Recall@10 | Fill | Catch@1% | AUC | p99 (ms) |
|---|---:|---:|---:|---:|---:|
| Exact (`none`) | 1.0000 | 1.0000 | 0.8915 | 0.9796 | 687.606 |
| HNSW m16, ef=5 (build cuối) | 0.4669 | 0.5008 | 0.8743 | 0.9647 | 2.282 |
| HNSW m16, ef=10 (build cuối) | 0.9233 | 1.0000 | 0.8745 | 0.9765 | 4.138 |
| HNSW m16, ef=100 (build cuối) | 0.9413 | 1.0000 | 0.8882 | 0.9793 | 3.824 |
| HNSW m4, ef=5 (build 2) | 0.4555 | 0.5004 | 0.8719 | 0.9638 | 2.708 |
| HNSW m4, ef=10 (build 2) | 0.8193 | 1.0000 | 0.8730 | 0.9748 | 3.107 |
| IVFFlat, lists=265, probes=1 | 0.8837 | 0.9997 | 0.8889 | 0.9763 | 3.027 |

**B3a.** HNSW m16/ef=5 fill èo xuống 0.5008 mà không cần exception: điều kiện lọc sau khi lấy candidate có thể loại nhiều hàng xóm. Production nên theo dõi `fill` (returned/k), tỷ lệ kết quả dưới k và phân bố theo nhóm truy vấn; latency không phát hiện lỗi im lặng này.

**B3b.** So với exact, HNSW m16/ef5 giảm recall 53.31 điểm phần trăm nhưng catch chỉ giảm 1.72 điểm (0.8915→0.8743). HNSW m4/ef5 (build 2) giảm recall 54.45 điểm nhưng catch giảm 1.96 điểm. Recall đo hàng xóm theo khoảng cách, còn catch phụ thuộc vị trí của ca gian lận quanh ngưỡng FPR; hai metric không giảm cùng tỷ lệ. Riêng HNSW m16 ef5 qua hai build, recall 0.4830→0.4669 trong khi catch 0.8732→0.8743, cho thấy biến thiên build ảnh hưởng kết luận. SLO production nên theo dõi cả recall lẫn catch@FPR.

**B3c.** Exact có p99 687.606 ms nên không đáp ứng ngân sách trên tập này. ANN đổi một phần độ chính xác lấy thời gian và throughput; ở 100 triệu dòng exact tăng tuyến tính sẽ không khả thi theo ngoại suy A2. Cần đánh giá lại bằng phần cứng, phân phối dữ liệu và workload thật.

**B3d.** Tỷ lệ gian lận thay đổi theo tuần làm tập hàng xóm quá khứ kém đại diện; catch có thể giảm dù recall gần như không đổi. Độ tươi tối đa 2 giây cho ca vừa xác nhận giảm thời gian phơi nhiễm nhưng không tự xử lý drift dài hạn; cần đo catch theo cohort thời gian và đặt lịch đánh giá/retrain. Lab không đo trực tiếp drift theo tuần.

## Phần C: lọc theo chi nhánh và RLS

Tóm tắt đầy đủ 21 phép đo trong `results/branch.csv` (k=10; tất cả `foreign_rows=0`):

| Chi nhánh (share) | Chế độ | Fill | Recall | p99 ms | Plan |
|---|---|---:|---:|---:|---|
| 1 (9.78%) | post-filter | .395 | .3817 | 3.259 | HNSW |
| 1 | iterative-strict | 1.000 | .9510 | 3.691 | HNSW |
| 1 | iterative-relaxed | 1.000 | .9597 | 4.513 | HNSW |
| 1 | exact-btree | 1.000 | 1.000 | 31.274 | btree + sort |
| 1 | rls / rls-iterative | .395 / 1.000 | .3817 / .9510 | 11.150 / 12.811 | HNSW |
| 1 | Qdrant | 1.000 | .9997 | 9.792 | filtered HNSW |
| 18 (1.04%) | post-filter | .047 | .0467 | 23.493 | HNSW |
| 18 | iterative-strict | 1.000 | .9367 | 20.471 | HNSW |
| 18 | iterative-relaxed | 1.000 | .9733 | 13.552 | HNSW |
| 18 | exact-btree | 1.000 | 1.000 | 6.253 | btree + sort |
| 18 | rls / rls-iterative | .047 / 1.000 | .0467 / .9367 | 11.128 / 479.466 | HNSW |
| 18 | Qdrant | 1.000 | 1.000 | 206.785 | payload exact scan |
| 95 (0.20%) | post-filter, strict, relaxed, exact-btree | 1.000 | 1.000 | 333.332 / 354.142 / 275.754 / 123.399 | btree + sort |
| 95 | rls / rls-iterative | 1.000 / 1.000 | 1.000 / 1.000 | 402.064 / 38.074 | btree + sort |
| 95 | Qdrant | 1.000 | 1.000 | 13.157 | payload exact scan |

**C1.** Với ef=40, fill thô dự kiến ở share 9.78% là khoảng 3.91/10 = .391; ở 1.04% là .416/10; quan sát post-filter lần lượt .395 và .047. Ở 0.20%, planner chuyển sang exact btree nên fill đủ. `foreign_rows=0` chỉ chứng minh không trả nhầm hàng ở phép thử đó; không chứng minh đủ k dòng hay đúng thứ tự gần nhất.

**C2.** Chi nhánh nhỏ nhất dùng `btree bitmap + sort`, nên lấy đúng mọi vector chi nhánh rồi xếp hạng exact. Ở share ~10%, exact-btree p99 là 31.274 ms; ở ~1%, 6.253 ms. Đề xuất: exact-btree cho nhóm nhỏ, iterative HNSW hoặc Qdrant payload filter cho nhóm trung bình/lớn; chọn ngưỡng theo benchmark và giữ fallback exact khi fill thấp. p99 300 truy vấn dao động mạnh, nên không chốt ngưỡng chỉ từ một lượt.

**C3.** Iterative strict giữ thứ tự chặt nhưng có thể tốn thêm scan; relaxed cho phép thứ tự ANN lỏng hơn để tăng fill/recall hoặc giảm thời gian (ở share 1%, p99 13.552 ms so với strict 20.471 ms). Vì thứ tự nội bộ có thể lệch khoảng cách thật, relaxed cần CTE `MATERIALIZED` rồi sort ngoài trước `LIMIT`; nếu bỏ bước đó, top-k có thể không đúng thứ tự gần nhất.

**C4.** `results/leak-20261207-165749.json`:

| Probe | Thấy | Chi nhánh khác | Ý nghĩa |
|---|---:|---:|---|
| Analyst + SET LOCAL branch | 1,864 | 0 | Đường an toàn |
| Analyst quên branch | 0 | 0 | Fail-closed |
| Pool giữ session của request trước | 17,605 | 17,605 | Rò do session state |
| View thường của superuser | 180,000 | 178,136 | View owner bỏ qua RLS |
| View `security_invoker=true` | 1,864 | 0 | Chạy theo caller |
| Hàm `SECURITY DEFINER` | 10 | 8 | Hàm lộ top-k liên chi nhánh |
| Hàm `SECURITY INVOKER` | 2 | 0 | RLS áp theo caller |
| Role `BYPASSRLS` | 180,000 | 178,136 | ETL thấy toàn bảng; cần audit |

CI: (1) mượn lại cùng pool connection sau `SET LOCAL` và xác nhận request mới không kế thừa branch; (2) chạy view dưới analyst và yêu cầu `security_invoker=true`; (3) kiểm tra catalog không có hàm truy vấn nhạy cảm `SECURITY DEFINER`, hoặc test bằng hai branch; (4) audit danh sách role có `BYPASSRLS`, xác nhận app role không thuộc danh sách và ETL chỉ dùng trong job kiểm soát. Giữ `FORCE ROW LEVEL SECURITY`, policy fail-closed, và kiểm thử 0 foreign rows.

**C5.** Qdrant phải nhận filter `branch_id` trong mọi request, nên API gateway/service layer cần gắn filter từ danh tính đã xác thực, không nhận branch tuỳ ý từ client; test contract phải xác nhận filter bắt buộc. Payload index giúp lọc sớm nhưng thêm storage/CPU và thêm một hệ thống phải phân quyền, audit, backup, xóa và vận hành. Với ngưỡng full scan khoảng 2,560 vectors, nhánh ~1.04% (1,864 điểm) và ~0.20% (358) chạy exact payload scan; nhánh ~9.78% (17,605) dùng filtered HNSW.

## Phần D: cuộc đua giờ cao điểm

Lượt duy nhất: team `2A202603648`, `qd-int8`, `opt=""`, `set=ef=64`; [race-config.json](race-config.json), [race result](../results/race-2A202603648-qd-int8-20261207-174053.json), [leaderboard.csv](../results/leaderboard.csv). QPS 488.9, p99 74.72 ms, recall .9537, ghost hits 0, write ratio .996; `insert_lag_p99_s` **11.32**, `erasure_lag_p99_s` **11.145**. `slo_met=false`, score 0: trượt p99, no_errors (16 lỗi khởi động muộn), freshness. Giữ nguyên lựa chọn config đã được agent đề xuất; kết quả này chưa chứng minh cấu hình đạt SLA.

1. A3 cho thấy pg-hnsw chỉ giữ p99 dưới 25 ms đến concurrency 4; race dùng concurrency 16 nên p99 74.72 ms là cảnh báo bão hoà phù hợp với ramp (`results/ramp.csv`).
2. B1 cho thấy qd-int8 ef32 có recall .9073, nhưng sweep có 8 worker lỗi; race ef64 tăng recall lên .9537 mà p99 vẫn 74.72 ms, nên recall cao không đồng nghĩa đạt SLO (`results/sweep.csv`, `results/race-…json`).
3. Freshness không đạt: insert lag p99 11.32 s và xóa khách p99 11.145 s, dù write ratio .996 và ghost hit bằng 0. Theo dõi từng SLO độc lập (`results/race-…json`).
4. C1 cho thấy post-filter ở share 1.04% chỉ fill .047; iterative scan hoặc payload filter phục hồi fill, còn C4 chứng minh filter/RLS sai cấu hình vẫn có thể lộ hàng. Cần kiểm tra cả fill lẫn foreign rows (`results/branch.csv`, `results/leak-…json`).
5. B3 cho thấy recall .4669 vẫn có catch@1% .8743 so với exact .8915; chọn metric chất lượng cần cả hàng xóm lẫn business catch, không chỉ recall (`results/fraud.csv`).

## Phần E: memo kiến trúc cho hội đồng rủi ro

**Đề xuất: kết hợp có điều kiện.** Postgres là nguồn dữ liệu chuẩn, giao dịch, nhãn, chính sách RLS và nhật ký xóa; Qdrant int8 là chỉ mục dẫn xuất để truy hồi candidate. Dịch vụ duy nhất phía ứng dụng gắn filter branch bắt buộc, sau đó xác minh quyền trên Postgres trước khi dùng kết quả. Không đưa vào quyết định phê duyệt cho đến khi p99 ≤25 ms, freshness ≤2 s, 0 lỗi/ghost và kiểm thử rò rỉ đều đạt; lượt race hiện tại trượt ba điều kiện, nên không có bằng chứng production-ready.

1. **Số đo:** qd-int8 ef64 recall .9537, QPS 488.9, p99 74.72 ms; PaySim HNSW m16 ef100 catch@1% .8882; fill ở branch 1% là .047 post-filter và 1.0 với iterative/Qdrant. Nguồn: race JSON, fraud.csv, branch.csv. Cấu hình race không đạt p99/freshness.
2. **Cô lập:** RLS + `FORCE ROW LEVEL SECURITY` trên Postgres, app role NOBYPASSRLS, branch context đặt transaction-local; gateway gắn Qdrant payload filter. Leak test đã phát hiện pool session, view owner, `SECURITY DEFINER`, `BYPASSRLS`; bản sửa view invoker, hàm invoker, local setting và fail-closed cho 0 foreign rows. Còn rủi ro cấu hình gateway và role phải kiểm soát ở CI/audit.
3. **Dữ liệu/xóa:** Theo tóm tắt `docs/LEGAL_NOTES.md`, Luật 91/2025/QH15 Điều 4(1)(d), Điều 14(1),(2),(3),(5), và Nghị định 356/2025/NĐ-CP Điều 4(1)(k), Điều 5(4). Vector gắn với giao dịch/khách hàng được xử lý như dữ liệu nhạy cảm theo ghi chú lab; đội pháp chế phải xác nhận đối tượng/phân loại và từng yêu cầu xóa. Phải xóa mọi vector theo `customer_id`, xác nhận 0 ghost và log kết quả. Lab đặt mục tiêu kỹ thuật 2 s nhưng đo được erase lag p99 11.145 s, chưa đạt. Luật và nghị định nêu thời hạn xử lý yêu cầu trong ghi chú; không suy ra ngoại lệ lưu giữ cho hồ sơ cụ thể. Nếu có nghĩa vụ lưu hồ sơ, chỉ xử lý sau quyết định của pháp chế và tách khỏi chỉ mục tra cứu. VACUUM/optimizer dọn phiên bản cũ nhưng không thay thế xóa logic/kiểm chứng không truy vấn được.
4. **Vận hành:** Vector suy ra từ giao dịch được xem là thông tin cá nhân theo TT 09/2020/TT-NHNN Điều 4(3) trong ghi chú; nghĩa vụ mã hóa còn phụ thuộc phân loại thông tin của ngân hàng. Tạm giả định cấp 3 vì luồng thẻ cần 24/7; nếu đạt ngưỡng 10 triệu khách, đánh giá cấp 4 theo Điều 5(5)(b). Xác nhận phân loại/cấp độ với chủ sở hữu an toàn thông tin. Thiết kế phối hợp backup/restore, log, tài khoản dịch vụ riêng, tối thiểu quyền và kiểm thử phục hồi theo Điều 20, 22, 26, 28, 30. Ghi chú pháp lý chưa kiểm tra sửa đổi TT 09 sau 2020; phải xác minh văn bản chính thức trước triển khai.
5. **Rollback:** Mục tiêu thiết kế 15 phút: chuyển feature lookup về truy vấn Postgres đã biết, giữ Qdrant ở chế độ ngừng nhận traffic, đối soát insert/delete rồi dựng lại index từ nguồn chuẩn. Đây là mục tiêu cần diễn tập, chưa phải thời gian đo.
6. **Giới hạn:** Cohere là proxy, PaySim mô phỏng; một máy lớp học, closed-loop; sweep Qdrant có lỗi worker, B2 chưa đủ ba lượt sạch, Docker CPU throttling không có số liệu, và lượt race thất bại. Không dùng các số này làm cam kết production.

Nguồn pháp lý để hội đồng đối chiếu: [Luật 91/2025/QH15 và Nghị định 356/2025/NĐ-CP trên Cổng TTĐT Chính phủ](https://chinhphu.vn/?pageid=27160&docid=214590&classid=1&typegroupid=3); [Thông tư 09/2020/TT-NHNN](https://thuvienphapluat.vn/van-ban/Tien-te-Ngan-hang/Thong-tu-09-2020-TT-NHNN-an-toan-he-thong-thong-tin-trong-hoat-dong-ngan-hang-455885.aspx). Phần TT 09 bám theo `docs/LEGAL_NOTES.md`; các văn bản sửa đổi sau 2020 chưa được xác minh.

## Ghi chú dùng AI

Đã dùng Codex và một agent GPT‑6.1 Terra để đọc hướng dẫn, tổng hợp số liệu và chọn cấu hình race theo yêu cầu; Codex tạo lại biểu đồ ramp. Các giá trị trong báo cáo được đối chiếu với CSV/JSON trong `results/`. Người nộp cần xác nhận họ tên, RAM host, các giả định của memo và phần kết luận trước khi nộp.
