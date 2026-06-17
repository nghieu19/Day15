# Bộ câu hỏi 1 — Nhìn lại cá nhân (Solo)


Trả lời (mẫu cho bạn) — bạn có thể sửa cho sát với trải nghiệm thực tế:

- Trong 15 ngày, mình thực sự làm được: Hoàn thiện prototype chat-agent có flow cơ bản (intent routing, session state), viết notebook đánh giá thử nghiệm, và thiết lập pipeline tiền xử lý dữ liệu mẫu. Trước đây mình chỉ làm prototype cục bộ, lần này mình đã tạo được artifact có thể demo cho người khác và có log để so sánh kết quả.
- Khoảnh khắc “à, ra là vậy”: Khi debugging latency của endpoint, mình phát hiện vấn đề không phải model mà do I/O blocking và batch size không phù hợp; sau khi thay đổi cách đọc dữ liệu và điều chỉnh batch size, latency giảm rõ rệt.
- Phần kẹt lâu nhất: Triển khai giống production và observability (metrics/logs/tracing). Gốc rễ là thiếu kinh nghiệm với Docker/Kubernetes và thiếu thói quen instrument code để dễ debug; quy trình release cũng chưa rõ ràng.
- Artifact tự hào nhất: `demo/chat-agent/` — vì nó thể hiện end-to-end: từ data → model → API → UI demo, dễ minh họa cho người khác thấy giá trị.
- Loại công việc muốn làm tiếp: Thiết kế tính năng user-facing, tích hợp model vào sản phẩm, cải thiện trải nghiệm người dùng. Loại muốn né: công việc thủ công lặp (nhãn dữ liệu thủ công, xử lý ETL đơn điệu) nếu có thể tự động hoá.
- Kỹ năng còn mỏng: Container orchestration (K8s), tối ưu inference latency, observability (Prometheus/Grafana/tracing), và một số phần backend scaling.
- Câu hỏi AI muốn đào sâu ở Phase 2: Cách đánh giá chất lượng LLM trong bối cảnh sản phẩm (metric phù hợp), kỹ thuật giảm bias và tăng độ an toàn khi deploy; cách thiết kế hệ thống monitoring cho model drift và regressions.


# Bộ câu hỏi 2 — Mẫu một mục tốt để đăng board

Một mục đăng lên board chung nên ngắn nhưng đủ: chuyện gì xảy ra · ví dụ cụ thể (link / trace / artifact) · việc nên giữ hoặc việc nên tránh. Tránh ghi chung chung kiểu “cần làm tốt hơn”.

Mẫu trả lời (assistant-generated) — chỉnh sửa theo bạn:

- Sự kiện: Pipeline tiền xử lý bị chậm và tiêu tốn bộ nhớ khi chạy trên dữ liệu 10GB. 
- Việc giữ: Thêm bước sample kiểm tra, giới hạn batch size, và script theo dõi bộ nhớ.
- Việc tránh: Không để mặc cấu hình default cho batch size trong production.


# Bộ câu hỏi 3 — Learning & Experience Commons (kho chung)
- Chủ đề: Đánh giá mô hình (Model Evaluation)
- Bài học: Luôn chuẩn hóa tập kiểm tra và lưu seed để thử nghiệm tái lập.
- Bối cảnh: Phát triển prototype hướng tới tính năng trả lời tự động.
- Việc nên giữ: Tạo test suite cho metric chính (F1/accuracy/latency).
- Việc nên tránh: Dùng metric proxy không phản ánh trải nghiệm người dùng.
- Track liên quan: AI-App/Agent (T3), Data/Infra (T2).


# Bộ câu hỏi 4 — Ghi chú research thị trường
- Nghề / kỹ năng đang tăng nhanh: Kỹ sư tích hợp LLM, prompt engineering, MLOps cho hệ phân tán.
- Nghề / kỹ năng khan: Kỹ sư production-quality ML ops với kinh nghiệm scaling real-time inference.
- Điều bất ngờ: Nhiều công ty sẵn sàng trả cao cho engineer có hiểu biết về safety và interpretability.
- Thị trường tương lai ưu tiên: Khả năng thiết kế hệ thống AI có thể giám sát và vận hành dễ dàng.


# Bộ câu hỏi 5 — Ghi chú research role (2 chiều)

- Role chọn: Data/Infra Engineer (Data Engineer / MLOps) — theo Track 2 (T2)
- Bên ngoài — yêu cầu chính:

- Xây dựng và duy trì data pipelines (batch & streaming), ETL/ELT ở quy mô production.
- Thiết kế hạ tầng dữ liệu: data lake/warehouse, schemas, partitioning, retention.
- Thiết lập CI/CD cho pipelines và mô hình, infra-as-code (Terraform/CloudFormation), containerization.
- Observability cho data: monitoring, data quality checks, lineage, alerting.
- Tối ưu chi phí và hiệu năng (compute/storage), đảm bảo SLA cho data services.
- 4–6 kỹ năng / năng lực JD nhắc nhiều nhất:

- SQL at scale, data modeling, Spark/Flink (or similar), Kafka/streaming, Airflow/Kubeflow, Cloud infra (AWS/GCP/Azure), Terraform/K8s, monitoring & data quality tools.
- Mức seniority và thứ trong portfolio mà họ kỳ vọng:

- Senior: portfolio có production pipelines, data warehouse design, cost/scale optimisation, case studies về reliability.

- Bên trong — đối chiếu với chính mình (từ buổi sáng):

- Kỹ năng nào mình đã chạm ở Phase 1? (kèm artifact nào)
  - Đã chạm: data preprocessing scripts, notebook demo cho prototype, basic pipeline orchestration (local), `data/preprocess/` artifact.
- Kỹ năng nào cần đào sâu? Kỹ năng nào chưa có?
  - Cần đào sâu: xây pipeline production (Airflow/K8s), streaming ingestion (Kafka), infra-as-code, data modeling cho DW/analytics, data observability.
- Phần công việc của role này có khớp với loại việc cho mình năng lượng không?
  - Có: nếu mình thích xây hệ thống ổn định, tối ưu hoá dữ liệu và đảm bảo chất lượng; không phù hợp nếu muốn chỉ làm prototyping nhanh hoặc UI-facing features.

→ Một câu kết: role này nghiêng rõ về track Data/Infra (T2) vì trọng tâm là xây dựng hạ tầng, độ tin cậy và pipeline dữ liệu cho production.


# Bộ câu hỏi 6 — Track Decision Memo

Artifact trung tâm của buổi chiều: gom phần research (B1, B2) và phần nhìn lại bản thân (buổi sáng) thành một quyết định. Trả lời các câu hỏi suy nghĩ trước, rồi điền template.

Suy nghĩ:

- Nhìn lại Phase 1 và thị trường vừa research, loại công việc nào mình vừa làm được vừa muốn làm tiếp?
- Track nào để mình đi sâu vào loại công việc đó?
- Mình đang do dự giữa hai track nào? Lý lẽ mạnh nhất cho track mình không chọn là gì?
- Nếu sáu tháng nữa nhìn lại và thấy chọn chưa đúng, dấu hiệu sẽ là gì?

Template điền — Track Decision Memo:

(Ghi thông tin quyết định, lý do chính, bằng chứng / artifact, next steps ngắn)

Mẫu Track Decision Memo (assistant-generated):

- Quyết định: Chọn track Data/Infra (T2).
- Lý do chính: Trong Phase 1 mình thấy hứng thú với việc xử lý dữ liệu lớn, tối ưu pipeline và đảm bảo reliability; thị trường cũng có nhu cầu cao cho kỹ năng này; việc này phù hợp với mục tiêu xây hệ thống có thể scale và duy trì lâu dài.
- Bằng chứng / artifact: `data/preprocess/` (preprocessing scripts), `infra/terraform/` (nếu có), notebook `experiments/agent_eval.ipynb` (data experiments), và các log pipeline trong `data/preprocess/logs/`.
- Next steps ngắn:
	1. Thiết kế lại 1 pipeline batch thành production-like với Airflow hoặc K8s trong 2 tuần.
	2. Học và áp dụng infra-as-code (Terraform) để provision 1 môi trường test.
	3. Thêm data quality checks và dashboard monitoring cho 1 pipeline.
- Dấu hiệu chọn sai (6 tháng): Nếu mình thấy bản thân không thích công việc vận hành hạ tầng, hoặc không tìm được cơ hội thực hành production pipelines.

Phiên bản mở rộng — Track Decision Memo (Data/Infra):

- Quyết định: Chọn track Data/Infra (T2).
- Lý do chính: Mình thích xây hệ thống dữ liệu bền vững, có thể scale và quan tâm đến reliability; thị trường có nhu cầu cao cho kỹ năng này và mình có một số artifact để chứng minh khả năng.
- Bằng chứng / artifact cụ thể:
	- `data/preprocess/` — scripts và notebooks dùng cho ETL.
	- `data/preprocess/logs/2026-06-01.txt` — log issue khi xử lý 10GB (đã debug batch size).
	- `infra/` (nếu có): ví dụ `infra/terraform/` hoặc `infra/docker/` cho môi trường thử nghiệm.
	- `experiments/agent_eval.ipynb` — dùng để kiểm tra chất lượng dữ liệu và metric.

- Next steps ngắn (immediate):
	1. Convert 1 pipeline prototype thành DAG Airflow hoặc containerized job trong 2 tuần.
	2. Thêm data quality checks (row counts, schema validation, null rate) và gửi alerts cơ bản.
	3. Viết một playbook deploy nhỏ dùng Terraform hoặc scripts để provision môi trường test.

- Kế hoạch 30/60/90 ngày (practical):
	- 30 ngày: Hoàn thành 1 pipeline production-like chạy trên dataset thực (batch). Thêm dashboard cơ bản (Grafana) và data quality alerts. Ghi lại artifact: `pipelines/batch_v1/`.
	- 60 ngày: Thiết lập infra-as-code để provision môi trường test, containerize jobs, và làm thử streaming ingestion demo (Kafka hoặc alternative). Artifact: `infra/terraform/`, `pipelines/stream_demo/`.
	- 90 ngày: Tối ưu chi phí/throughput cho pipeline, thêm lineage & monitoring nâng cao, chuẩn bị 1 case study nhỏ cho portfolio nêu problem → solution → metrics.

- Các chỉ số để đo tiến độ (KPI):
	- Pipeline success rate (%) và mean time to recover (MTTR).
	- Latency / throughput của jobs (rows/s hoặc GB/h).
	- Số lượng checks data quality pass/fail và thời gian phát hiện lỗi.

- Dấu hiệu chọn sai (6 tháng):
	- Không có động lực làm việc vận hành hạ tầng;
	- Không tìm được cơ hội cải thiện pipeline thực tế hoặc không có cơ hội áp dụng kỹ năng infra;
	- Thường xuyên cảm thấy chán với công việc debugging infra mà không thấy kết quả có ý nghĩa.

Ghi chú ngắn: Nếu bạn muốn, tôi sẽ chèn đường dẫn artifact cụ thể từ repo hoặc tạo thư mục mẫu `pipelines/batch_v1/` và `infra/terraform/` với README hướng dẫn. 


