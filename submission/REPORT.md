# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Nguyễn Đình Minh · MSSV: 2A202603898

Máy đo: CPU AMD Ryzen 5 5600H, số lõi 6 lõi vật lý / 12 luồng (Docker Desktop được cấp 6 CPU, container pg ghim lõi 0-1, qdrant ghim lõi 2-3, mỗi container giới hạn 3 GB RAM), RAM 15,3 GB, hệ điều hành Windows 10 Home Single Language 10.0.19045 (Docker Desktop, WSL2), compose dùng (`compose.yaml` hay thêm `compose.small.yaml`): `compose.yaml` + `compose.small.yaml`

Quy ước: mọi số đo trong báo cáo đều dẫn tới `results/` (tệp và dòng hoặc tham số). Các ngưỡng đề bài và ngân sách đề xuất được ghi rõ là yêu cầu/ước lượng, không phải số đo. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng và gateway | 15 | Dành phần ngân sách cho khứ hồi giữa các dịch vụ |
| Kiểm tra đầu vào và luật | 15 | Xác thực giao dịch, kiểm tra giới hạn và luật đơn giản |
| Tính feature và model | 35 | Phần tính điểm chính ngoài bước tra cứu |
| Tra vector | 25 (p99) | Trần của đề bài, cần để lại ngân sách cho các bước khác |
| Ghi quyết định và trả phản hồi | 10 | Ghi nhận kết quả và phản hồi cho luồng gọi |
| **Tổng** | **100** | Phân bổ thiết kế, cần đo lại trong hệ thống thật |

Đặt SLO trên p99 vì trung bình che khuất các giao dịch chậm ở đuôi, các giao dịch đó vẫn vượt ngân sách toàn luồng. Phân bổ trên là giả định thiết kế, không phải phép đo từng bước, phép đo exact PaySim đã có p99 36,096 ms, cao hơn ngân sách vector, trong khi phép đo race tốt nhất có p99 8,74 ms (`results/fraud.csv:2`, `results/race-2A202603898-qd-turbo-20261207-210332.json`, `load.p99_ms`).

**A2.** Exact search: p50 = 22,753 ms, p99 = 36,096 ms (`results/fraud.csv:2`). Ở tập con khoảng 70 nghìn dòng × 10 chiều, exact đã không đạt trần p99 25 ms nên ANN có ích ngay trên máy đo này (`docs/LAB.md`, mục 5). Ngoại suy tuyến tính thô tới 100 triệu dòng cho p99 khoảng 51,6 giây (36,096 × 100.000.000 / 70.000, quy mô đặt ra ở `docs/LAB.md`, mục 6), đây chỉ là ước lượng độ phức tạp O(Nd), không phải benchmark ở quy mô đó. Cần ANN khi exact vượt ngân sách latency hoặc tài nguyên ở quy mô triển khai.

**A3.** Đầu gối bắt đầu khoảng concurrency 2–4: QPS tăng từ 1.181 ở 2 client lên 1.555 ở 4, rồi giảm còn 1.492 ở 8 trong khi p99 tăng lên 11,95 ms (`results/ramp.csv:3–5`). Little’s Law khớp: `L = QPS × mean_latency` cho các dòng lần lượt xấp xỉ 2,0, 4,0, 8,0 (cột `littles_L`), gần `conc` (`results/ramp.csv:3–5`). Ước lượng hai replica: 2.000 / 1.555 = 1,29, làm tròn lên 2, 1 replica tại concurrency 4 chưa đủ QPS. Đây là ngoại suy tuyến tính, cần kiểm tra lại với tải open-loop và nhiều replica.

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (ít nhất 3, tính cả `pg-hnsw`, có ít nhất 1 Postgres không phải HNSW float32 và 1 Qdrant có nén). Kèm `results/pareto.png`.

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| pg-hnsw | mặc định | 104,6 | 371,1 | 837,2 | `ef_search=20` | 0,9043 | 2.031,2 |
| pg-vchordrq | mặc định | 12,4 | 394,4 | 877,2 | `probes=10` | 0,9027 | 1.424,1 |
| pg-halfvec | mặc định | 55,5 | 185,6 | 663,1 | `ef_search=20` | 0,9057 | 1.978,9 |
| qd-int8 | mặc định | 8,0 | 1.127,0 | 537,9 | `ef=32` | 0,9055 | 3.823,8 |
| qd-turbo | mặc định | 15,1 | 367,0 | 447,4 | `ef=32` | 0,9053 | 4.147,4 |

Nguồn các hàng theo thứ tự: `results/sweep.csv:3,11,24,16,35`. Đo ở concurrency 8, RAM và dung lượng là giá trị báo bởi harness, không phải dung lượng production. VectorChord build nhanh hơn HNSW khoảng 8,4 lần (104,6 / 12,4), nhưng QPS thấp hơn ở điểm recall vừa qua 0,90 (1.424 so với 2.031) (`results/sweep.csv:3,11`). `halfvec` giảm dung lượng xấp xỉ 50% so với pg-hnsw (371,1 xuống 185,6 MB), chủ yếu do biểu diễn mỗi thành phần bằng 16-bit, footprint nhỏ hơn có thể giảm băng thông bộ nhớ/cache miss và tăng QPS. Tuy nhiên, số đo của lab không cho thấy QPS tăng ở điểm so sánh này (1.979 so với 2.031), nên đây là cơ chế có thể có chứ không phải kết quả đo.

**B2.** Ba lần chạy lại `pg-vchordrq`, `probes=10`: QPS 1.356,9 / 1.362,0 / 1.360,1, recall đều 0,9027 (`results/sweep.csv:20–22`). Biên độ QPS trong nhóm là 5,1 (khoảng 0,4%), so với lượt sweep ban đầu 1.424,1, biến động giữa thời điểm có thể lớn hơn (`results/sweep.csv:11,20–22`). Vì vậy, khác biệt dưới khoảng 5% QPS không đủ tin cậy trong phép đo này nếu chưa lặp lại, recall nên so trên cùng seed/điểm và qua nhiều lượt.

**B3.** Bảng PaySim (`results/fraud.csv`):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| none (exact) | exact | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 36,096 |
| HNSW, m=16 | `ef_search=5` | 0,4733 | 0,5007 | 0,8537 | 0,9584 | 0,677 |
| HNSW, m=4 | `ef_search=5` | 0,4527 | 0,5006 | 0,8805 | 0,9659 | 0,620 |
| IVFFlat | `probes=1` | 0,8748 | 0,9995 | 0,8900 | 0,9759 | 0,694 |

Nguồn: `results/fraud.csv:2–3,18,30`. Các điểm HNSW có độ biến thiên giữa các lần build, xem B3b.

- **B3a.** HNSW `m=16, ef_search=5` chỉ trả fill khoảng 0,50 vì filter/giới hạn ứng viên sau khi quét khiến index không trả đủ k hàng, truy vấn vẫn thành công, không exception (`results/fraud.csv:3`). Theo dõi `returned_rows / k` (fill), tỷ lệ kết quả thiếu và phân vị fill theo thời gian, thay vì chỉ theo dõi lỗi truy vấn.
- **B3b.** So với exact, lượt đầu của HNSW m=16/ef=5 giảm recall 52,67 điểm phần trăm nhưng catch chỉ giảm 3,78 điểm, m=4/ef=5 giảm recall 54,73 điểm nhưng catch giảm 1,10 điểm (`results/fraud.csv:2–3,18`). Các lần lặp cho m=16, ef=5 có recall 0,4733–0,4845 và catch 0,8537–0,8760, m=4 có recall 0,4308–0,4669 và catch 0,8688–0,8805 (`results/fraud.csv:3,8,13,18,22,26`). Recall đo độ trùng top-k toàn cục, trong khi catch đo khả năng bắt gian lận ở ngưỡng FPR, hàng xóm quan trọng với gian lận có thể vẫn nằm trong kết quả dù nhiều hàng xóm thường bị bỏ sót. Vì thế nên đặt SLO trên cả recall (chất lượng tìm kiếm) lẫn catch/FPR (kết quả nghiệp vụ).
- **B3c.** Exact p99 36,096 ms đã vượt ngân sách vector 25 ms ở tập PaySim đo được, ANN giảm p99 xuống dưới 1 ms ở cấu hình ef=5 nhưng đánh đổi recall (`results/fraud.csv:2–3`). Ngoại suy tuyến tính từ 70 nghìn lên 100 triệu hàng cho thấy exact không phù hợp với SLO (ước lượng thô khoảng 51,6 giây, không phải số đo). ANN vì vậy cần để đáp ứng latency và giới hạn quét, nhưng phải kiểm soát chất lượng bằng catch/FPR.
- **B3d.** PaySim có tỉ lệ gian lận thay đổi mạnh theo tuần, nên tập hồ sơ cũ có thể không còn đại diện và làm suy giảm catch, tài liệu lab ghi nhận drift theo tuần nhưng các bảng kết quả hiện có không cho phép định lượng mức suy giảm (`docs/GUIDE.md`, mục 3). Đặt freshness/SLO cho dữ liệu mới (Phần D), theo dõi catch theo thời gian và cập nhật/đánh giá lại dữ liệu chuẩn thay vì coi insert lag tốt là bảo đảm chống drift.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`):

| chế độ | Branch 10%: fill / recall / p99 / plan | Branch 1%: fill / recall / p99 / plan | Branch 0,2%: fill / recall / p99 / plan | `foreign_rows` |
|---|---|---|---|---:|
| post-filter | 0,383 / 0,368 / 0,849 · HNSW | 0,044 / 0,043 / 2,104 · HNSW | 1 / 1 / 0,921 · btree | 0 |
| iterative-strict | 1 / 0,9303 / 1,591 · HNSW | 1 / 0,9157 / 11,490 · HNSW | 1 / 1 / 1,945 · btree | 0 |
| iterative-relaxed | 1 / 0,943 / 1,649 · HNSW | 1 / 0,949 / 7,103 · HNSW | 1 / 1 / 0,957 · btree | 0 |
| exact-btree | 1 / 1 / 9,844 · btree | 1 / 1 / 3,422 · btree | 1 / 1 / 0,931 · btree | 0 |
| rls | 0,383 / 0,368 / 3,218 · HNSW | 0,044 / 0,043 / 3,565 · HNSW | 1 / 1 / 2,890 · btree | 0 |
| rls-iterative | 1 / 0,9303 / 4,101 · HNSW | 1 / 0,9157 / 14,241 · HNSW | 1 / 1 / 3,009 · btree | 0 |
| qdrant | 1 / 0,990 / 4,020 · filtered HNSW | 1 / 1 / 3,769 · exact | 1 / 1 / 2,123 · exact | 0 |

Mỗi ô theo thứ tự fill / recall / p99 ms / plan. Nguồn toàn bộ bảng: `results/branch.csv:2–22`.

- **C1.** Với `ef=40`, số ứng viên chi nhánh kỳ vọng sau post-filter là 40 × tỷ lệ chi nhánh: ở 10% được 3,91 ứng viên (fill xấp xỉ 0,39), ở 1% được 0,416 (fill xấp xỉ 0,042), số đo lần lượt là 0,383 và 0,044 (`results/branch.csv:2,9`). Ở chi nhánh 0,2%, planner chọn exact-btree nên fill vẫn là 1, không áp dụng phép tính hậu lọc HNSW (`results/branch.csv:16`). Kiểm thử chỉ đếm dòng lạ có thể đạt khi RLS fail-closed trả về 0 dòng, cần kiểm tra cả quyền truy cập lẫn fill/kết quả đủ điều kiện.
- **C2.** Chi nhánh nhỏ nhất dùng `btree bitmap + sort` ngay cả ở chế độ post-filter, exact-btree có p99 0,931 ms ở chi nhánh này. Exact-btree tốn p99 9,844 ms ở chi nhánh 10% và 3,422 ms ở chi nhánh 1% (`results/branch.csv:5,12,16`). Luật thực nghiệm: dùng exact-btree khi tập chi nhánh nhỏ (đến khoảng 1% trong phép đo này), còn tập lớn hơn dùng iterative HNSW/Qdrant, chọn ngưỡng production bằng benchmark tải thực, không coi các tỷ lệ lab là ngưỡng phổ quát.
- **C3.** Ở chi nhánh 1%, relaxed có recall 0,949 và p99 7,103 ms, so với strict 0,9157 và 11,490 ms, ở chi nhánh 10%, relaxed p99 1,649 ms nhỉnh hơn strict 1,591 ms (`results/branch.csv:3–4,10–11`). Relaxed cho phép thứ tự gần đúng, phải tính/sắp xếp lại khoảng cách ngoài bằng CTE `MATERIALIZED` để đảm bảo thứ tự kết quả cuối. Nếu bỏ bước sắp xếp lại, top-k có thể không phải các hàng gần nhất theo khoảng cách chính xác.
- **C4.** Kết quả `leak` (`results/leak-20261207-173559.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| analyst + SET LOCAL branch | 1.864 | 0 | Đường an toàn |
| analyst quên đặt branch | 0 | 0 | Fail-closed, đếm dòng lạ riêng lẻ sẽ báo đạt sai |
| Pool: request sau quên đặt branch | 17.605 | 17.605 | Rò context session từ request trước |
| View superuser, security_invoker=false | 180.000 | 178.136 | Owner bỏ qua RLS |
| View security_invoker=true | 1.864 | 0 | Chạy theo quyền caller |
| Hàm SECURITY DEFINER top-k | 10 | 8 | Hàm chạy quyền owner |
| Hàm SECURITY INVOKER top-k | 2 | 0 | Chạy quyền caller, còn thiếu hàng cần giám sát |
| Role BYPASSRLS (etl_job) | 180.000 | 178.136 | Bỏ qua RLS, chỉ dùng có kiểm soát |

  Sửa và kiểm thử CI cho bốn đường lách: (1) pool: đặt context bằng `SET LOCAL` trong transaction và kiểm thử hai request khác branch trên cùng connection, (2) view: dùng `security_invoker=true`, kiểm thử query dưới role `analyst`, (3) function: dùng `SECURITY INVOKER` mặc định, kiểm thử rằng function chỉ thấy branch của caller, (4) `BYPASSRLS`: cấm role này khỏi app, audit danh sách role và kiểm thử truy vấn với role vận hành thực. Trong cả bốn test, assert đúng tập dòng thuộc branch được phép và test riêng trường hợp không có context để phân biệt fail-closed với “đạt an toàn” (`results/leak-20261207-173559.json`, mục 1–8).
- **C5.** Qdrant lọc qua payload index trên `branch_id`: ở branch 10% có 17.605 điểm khớp (> ngưỡng full scan khoảng 2.560) nên dùng filtered HNSW, ở branch 1% có 1.864 và ở 0,2% có 358 điểm nên dùng exact payload-index scan (`results/branch.csv:8,15,22`). Phải buộc filter trong service/API dùng danh tính branch đã xác thực (không nhận branch tùy ý từ client), test mọi endpoint và audit request. Đổi lại là thêm hệ thống, quyền/secret/backup/monitoring riêng và rủi ro filter bị bỏ sót nếu có đường truy cập ngoài service.

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất và cấu hình hiện chọn trong `submission/race-config.json` đều là `qd-turbo`, `ef=32`: 3.822,9 QPS, p99 8,74 ms, recall 0,9091, 0 ghost, write ratio 0,996, insert lag p99 0,096 s, erasure lag p99 0,078 s (`results/leaderboard.csv:3`). JSON: `results/race-2A202603898-qd-turbo-20261207-210332.json`.

Lượt đua ghi 0 lỗi, 2.995/3.000 insert, 239/240 khách xoá, recall sau churn 0,9091 và sáu cờ `checks.*` đều true (`results/race-2A202603898-qd-turbo-20261207-210332.json`, `load.errors`, `writes.*`, `recall_after_churn`, `checks.*`).

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. Cấu hình đã chọn `qd-turbo ef=32` khớp dòng leaderboard và đạt đủ SLO: 3.822,9 QPS, p99 8,74 ms, recall 0,9091 (`submission/race-config.json`, `results/leaderboard.csv:3`).
2. Kết quả race phù hợp sweep: `qd-turbo ef=32` đạt recall 0,9053 và 4.147,4 QPS ở concurrency 8, dưới tải race có ghi/xoá, QPS giảm nhưng recall vẫn trên 0,90 (`results/sweep.csv:35`, `results/leaderboard.csv:3`).
3. Lượt này có insert lag p99 0,096 s, erasure lag p99 0,078 s, 0 ghost và 0 lỗi, các số đo không chứng minh dữ liệu đã bị xoá khỏi backup (`results/race-2A202603898-qd-turbo-20261207-210332.json`, `writes.insert_lag.p99_s`, `writes.erasure_lag.p99_s`, `ghost_hits`, `load.errors`).
4. Không dùng post-filter HNSW mặc định cho branch 1%: fill chỉ 0,044, recall 0,043, iterative-relaxed nâng fill lên 1 và recall lên 0,949 với p99 7,103 ms (`results/branch.csv:9–11`).
5. Exact-btree nhanh ở branch 0,2% (p99 0,931 ms) nhưng tốn 9,844 ms ở branch 10%, chọn đường theo độ chọn lọc và luôn cưỡng chế filter branch (`results/branch.csv:5,16`).

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**Khuyến nghị: kết hợp.** Postgres là nguồn chuẩn cho giao dịch, `customer_id`, lineage và RLS, Qdrant là index tìm kiếm, chỉ chứa trường tối thiểu cần scoring. Cấu hình qd-turbo `ef=32` trong `race-config.json` khớp lượt có kết quả tốt nhất.

1. **Số đo.** Cấu hình đã chọn đạt p99 8,74 ms, 3.822,9 QPS và recall 0,9091, không đo catch@1% trên Cohere. PaySim IVFFlat `probes=1` có catch 0,8900/recall 0,8748 nhưng không đại diện cho cấu hình race. Qdrant tại branch 1% đạt fill/recall 1, p99 3,769 ms (`results/leaderboard.csv:3`, `results/fraud.csv:30`, `results/branch.csv:15`).
2. **Cô lập.** API lấy branch từ claim xác thực và bắt buộc filter payload, Postgres vẫn dùng RLS. Pool, view, `SECURITY DEFINER` và `BYPASSRLS` đã lộ tối đa 178.136 dòng khác branch, chặn triển khai cho tới khi sửa và có regression tests (`results/leak-20261207-173559.json`, mục 3,4,6,8). Còn rủi ro credential đặc quyền, endpoint bỏ filter và backup.
3. **Dữ liệu/xoá.** NĐ 356/2025 Điều 4 khoản 1 điểm k, khoản 2 quy định dữ liệu tài chính nhạy cảm và kiểm soát truy cập, Luật 91/2025 Điều 4 khoản 1 điểm d, Điều 14 khoản 2,3,5 và Điều 19 quy định quyền xoá, ngoại lệ và xoá an toàn, NĐ 356 Điều 5 khoản 4 nêu thời hạn 20 ngày (`docs/LEGAL_NOTES.md`). Xoá theo `customer_id` qua lineage rồi đồng bộ Qdrant/cache, erasure lag p99 là 0,078 s, nhưng không chứng minh backup đã xoá (`results/race-2A202603898-qd-turbo-20261207-210332.json`, `writes.erasure_lag.p99_s`). Postgres VACUUM và Qdrant optimizer/compaction có thể thu hồi vùng đã xoá nhưng không bảo đảm xoá vật lý tức thời, cần chính sách backup/expiry để tránh khôi phục lại. Hồ sơ được lưu theo căn cứ hợp pháp phải cách ly, có thời hạn và không để vector tham gia tìm kiếm.
4. **Vận hành.** Đánh giá tối thiểu cấp độ 3 theo TT 09/2020 Điều 5 khoản 4 điểm c, nếu đạt ngưỡng khách hàng ở khoản 5 điểm b thì cấp 4, thành phần lấy cấp cao nhất theo khoản 7. Xếp vector vào thông tin cá nhân (Điều 4 khoản 3) và thông tin bí mật theo chính sách nội bộ, mã hoá khi lưu (Điều 8 khoản 3). Áp dụng sao lưu/khôi phục Điều 22, log tập trung, bảo vệ và đồng bộ thời gian Điều 26, tài khoản dịch vụ có chủ, quyền tối thiểu, quản trị qua máy trung gian Điều 28/30. Qdrant cần được đánh giá, kiểm thử, phê duyệt, backup, giám sát và kiểm soát IAM như một hệ thống riêng (`docs/LEGAL_NOTES.md`).
5. **Rollback.** Giữ index cũ, canary index mới và chuyển traffic qua cấu hình version, khi lỗi thì quay endpoint lại và replay thay đổi trong thời gian chuyển. Chưa đo thời gian rollback, cần diễn tập trước khi cam kết.
6. **Giới hạn.** PaySim mô phỏng, Cohere là proxy văn bản, closed-loop có thể đánh giá thấp latency đuôi, 100K vector trong RAM không đại diện tải ngân hàng (`docs/GUIDE.md`, mục 2.6, 3, `docs/LAB.md`, mục 8).

## Ghi chú dùng AI

Công cụ đã dùng, dùng vào việc gì, phần nào bạn tự kiểm lại bằng số đo:

- **Công cụ:** Claude Code (mô hình Claude Opus 5.5).
- **Chạy lệnh đo theo yêu cầu (gỡ lỗi, vận hành):**
  - Khởi động lại Docker Desktop và các container.
  - Chạy `lab.py`:
    - `sweep` và `build` cho `pg-halfvec`, `qd-float`, `qd-turbo`, `qd-binary`.
    - `churn` cho các cấu hình `pg-*` và `qd-*` (toàn bộ tệp `results/churn-*.json`).
    - 3 lượt `race` với cấu hình do tôi chọn.
    - `plot`.
  - Mọi số trong `results/` đều do `lab.py` sinh, AI không sửa tay tệp nào trong `results/`.
- **Gỡ lỗi môi trường đo:**
  - Phát hiện các lượt churn lúc 19:48–19:55 bị lệch: QPS giảm khoảng một nửa và có 16 lỗi khởi tạo client. Nguyên nhân là laptop chạy pin và Windows Defender quét sau khi Docker khởi động. Sau khi cắm sạc, chạy lại `qd-int8 ef=32` để đối chứng.
  - Chỉ ra `faiss-ivfpq` (B1b) không chạy được trên Windows: lỗi `read_index` với `IO_FLAG_MMAP` trong `vlab/`, là tệp frozen, nên không sửa.
- **Tra cứu:**
  - Giải thích các cấu hình engine và núm `--set`.
  - Đối chiếu 6 điều kiện SLO của `race` với từng lượt churn.
  - Liệt kê việc còn thiếu theo `labkit`.
  - Gợi ý câu hỏi cho từng câu A–E.
  - Lựa chọn cấu hình race và cấu hình nộp do tôi quyết định.
- **Soạn văn bản:** Claude hỗ trợ tính toán ngoại suy, tổng hợp các bảng CSV/JSON và soạn bản nháp A–E/memo từ số liệu được dẫn trong báo cáo, không sửa các tệp trong `results/`. Người nộp tự xác nhận lập luận, phân bổ ngân sách, phân loại pháp lý, câu trả lời và lựa chọn kiến trúc trước khi nộp.
- **Cách tôi kiểm lại:** Đối chiếu các hàng được dẫn trong `results/`, chạy lại `py -m labkit`, xác nhận kết quả lỗi/rò rỉ đã được sửa, và tự kiểm tra văn bản pháp lý chính thức cùng mọi tuyên bố cá nhân trong phần ghi chú dùng AI trước khi nộp.
