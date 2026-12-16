---
title: "Nhật ký tuần 10"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10

* Xây dựng lớp phân tích dữ liệu với AWS Glue Data Catalog, Amazon Athena Workgroup và hoàn thiện 5 truy vấn SQL phân tích metadata S3 cùng tần suất truy cập.
* Hoàn thiện 4 Lambda thu thập dữ liệu đầu vào và các adapter dịch vụ AWS (`s3.py`, `athena.py`, `glue.py`) có cơ chế xử lý lỗi và kiểm tra độ mới dữ liệu (`FRESH`/`STALE`).
* Xây dựng bộ não kỹ thuật deterministic (Rule Engine, Policy Gate & Lifecycle Merge/Diff) bằng Python đảm bảo mọi quyết định an toàn không phụ thuộc vào AI.
* Kiểm chứng toàn bộ quy tắc bằng bộ Unit Tests `pytest` (≥ 10 test case) và hoàn thiện Lab Guide Phần 1 song ngữ (`vi`/`en`).

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ Hai | Viết `infrastructure/analytics_stack.py` tạo Glue Database `s3_lifecycle_advisor`, External Tables (`object_inventory_csv`, `object_inventory_parquet`) và Athena Workgroup cấu hình sẵn Output Location có mã hóa; hoàn thiện 5 file SQL trong `sql/` (`create_inventory_table.sql`, `storage_by_class.sql`, `old_objects.sql`, `noncurrent_versions.sql`, `access_summary.sql`), chạy xác minh trên Athena và chụp ảnh Console. | 30/11/2026 | 30/11/2026 | [Amazon Athena & AWS Glue Integration](https://docs.aws.amazon.com/athena/latest/ug/glue-athena.html) |
| Thứ Ba | Lập trình các adapter trong `src/lifecycle_advisor/adapters/` (`s3.py`, `athena.py`, `glue.py`) và 4 Lambda đầu vào (`validate_input.py` kiểm tra `scan-input.json` & `ALLOWED_BUCKETS`, `check_freshness.py` gắn nhãn `FRESH` ≤ 48h / `STALE` > 48h, `read_lifecycle_config.py` xử lý an toàn `NoSuchLifecycleConfiguration`, `run_athena_queries.py` theo dõi trạng thái có timeout rõ ràng). | 01/12/2026 | 01/12/2026 | [AWS Lambda Developer Guide (Python)](https://docs.aws.amazon.com/lambda/latest/dg/lambda-python.html) |
| Thứ Tư | Xây dựng domain models bất biến (`models.py`: `ObjectGroup`, `Recommendation` với `frozen=True`; `enums.py`: `RecommendationType`) và Rule Engine (`decision_policy.py`, `storage_class_policy.py`, `retention_policy.py`, `object_lock_policy.py`, `redaction.py`) kiểm soát ngưỡng 128 KiB, tách biệt age/access evidence, mốc tối thiểu 30/90/180 ngày, Object Lock/Legal Hold và governance checks. | 02/12/2026 | 02/12/2026 | [Amazon S3 Storage Classes & Transitions](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-transition-general-considerations.html) |
| Thứ Năm | Xây dựng `lifecycle_merge.py` (đọc existing rules, kiểm tra trùng `ID`, phát hiện filter overlap/mâu thuẫn mốc ngày như Standard-IA 30 ngày vs Glacier 10 ngày, sinh unified diff chống ghi đè config cũ) và 2 Lambda (`normalize_evidence.py` chuẩn hóa JSON + redaction dữ liệu nhạy cảm, `evaluate_rules.py` chạy Rule Engine & Lifecycle Merge). | 03/12/2026 | 03/12/2026 | [Amazon S3 Lifecycle Configuration Elements](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intro-lifecycle-rules.html) |
| Thứ Sáu | Viết và chạy bộ Unit Tests `tests/unit/` bằng `pytest` phủ đủ ≥ 10 test case (object <128 KiB, age <30 ngày, thiếu access evidence, access cao, Object Lock/Legal Hold, thiếu lifecycle, trùng rule ID, conflict mốc ngày, noncurrent versions, stale inventory); viết Lab Guide Phần 1 song ngữ (`vi`/`en`): Cấu hình S3 Inventory/SCA, Glue & Athena. | 04/12/2026 | 04/12/2026 | [Pytest Documentation](https://docs.pytest.org/en/stable/) |

### Kết quả, thành tựu tuần 10

* Toàn bộ 5 truy vấn SQL chạy thành công trên Amazon Athena với dữ liệu fixture Parquet/CSV và đã lưu đầy đủ ảnh chụp AWS Console.
* 4 Lambda đầu vào vận hành ổn định trên AWS, vượt qua kiểm thử cả trường hợp bucket chưa có Lifecycle Configuration lẫn trạng thái inventory `STALE`.
* Hoàn thiện Rule Engine và cơ chế Lifecycle Merge/Diff; output của `normalize_evidence.py` validate đạt chuẩn `schemas/evidence-bundle.json`, không suy luận tần suất truy cập từ `LastModifiedDate`.
* `pytest tests/unit -q` pass 100% trên toàn bộ ≥ 10 test case cốt lõi (Valid Standard-IA, Small object <128 KiB, Object Lock Escalation, Lifecycle Conflict).
* Hoàn thành Lab Guide Phần 1 song ngữ (`vi`/`en`) có đầy đủ lệnh CLI, SQL syntax highlighting và ảnh chụp có chú thích.
