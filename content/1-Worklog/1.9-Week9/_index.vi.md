---
title: "Nhật ký tuần 9"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9

* Khởi tạo cấu trúc repository dự án **S3 Data Lifecycle Advisor with Amazon Bedrock** và chuẩn hóa bộ 4 hợp đồng dữ liệu JSON Schema (`schemas/*.json`) cho toàn bộ pipeline.
* Xây dựng và triển khai hạ tầng lưu trữ & bảo mật cốt lõi trên AWS bằng AWS CDK Python (`StorageStack`, `IamStack`) tuân thủ nguyên tắc Least Privilege cùng cấu hình S3 Inventory và Storage Class Analysis.
* Tự thiết kế sơ đồ kiến trúc AWS trên draw.io (đủ 4 boundary) và chuẩn bị bộ dữ liệu mẫu + `fixtures/` đầy đủ kịch bản để kiểm thử ngay.
* Soạn thảo các mục nền tảng (Mục 1–4) của tài liệu Proposal song ngữ, bao gồm phân tích 5 trụ cột AWS Well-Architected Framework.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ Hai | Khởi tạo repository `s3-data-lifecycle-advisor` theo cấu trúc chuẩn (`src/`, `schemas/`, `workflows/`, `infrastructure/`, `sql/`, `lifecycle/`, `fixtures/`, `tests/`, `docs/`); soạn thảo và kiểm tra hợp lệ 4 file JSON Schema (`scan-input.json`, `evidence-bundle.json`, `advisor-output.json`, `recommendation.json`) bằng `python -m json.tool`. | 23/11/2026 | 23/11/2026 | [JSON Schema Specification](https://json-schema.org/specification) |
| Thứ Ba | Viết `infrastructure/app.py` và `infrastructure/storage_stack.py` (CDK Python) khởi tạo tách biệt 4 S3 bucket (`SourceBucket`, `InventoryBucket`, `QueryResultsBucket`, `ReportBucket`) bật Versioning, Block Public Access (All), Default Encryption (SSE-S3/SSE-KMS), `enforce_ssl=True`, Bucket Policy giới hạn `aws:SourceAccount`/`aws:SourceArn` và Lifecycle tự dọn report cũ. | 24/11/2026 | 24/11/2026 | [AWS CDK S3 Construct Library](https://docs.aws.amazon.com/cdk/api/v2/python/aws_cdk.aws_s3.html) |
| Thứ Tư | Viết `infrastructure/iam_stack.py` theo nguyên tắc Least Privilege (Role read-only cho Lifecycle/Inventory/Athena, Role Bedrock Advisor & ghi `ReportBucket/reports/*`, xác nhận không có quyền destructive như `s3:DeleteObject`, `s3:PutBucketLifecycleConfiguration`); cấu hình S3 Inventory (`Daily`/`Parquet`) & Storage Class Analysis; deploy `StorageStack`, `IamStack` và chụp ảnh AWS Console xác minh. | 25/11/2026 | 25/11/2026 | [Amazon S3 Inventory & Storage Class Analysis](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-inventory.html) |
| Thứ Năm | Tự vẽ sơ đồ AWS Architecture trên draw.io bằng AWS icon package mới nhất (thể hiện 4 boundary: Source data, Analytics data, AI, Human approval), export `.xml` (≤ 5 MB) và PNG; upload các object mẫu (`reports/old/report-001.parquet`, `report-002.parquet`, `tmp/test-001.json`, `logs/old/app.log`, `archive/compliance.zip` có noncurrent versions) lên `SourceBucket`. | 26/11/2026 | 26/11/2026 | [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/) |
| Thứ Sáu | Tạo và upload bộ `fixtures/` lên `InventoryBucket` (`inventory.csv`, `inventory.parquet` phủ đủ 4 case: >128 KiB cũ >30 ngày, <128 KiB, Object Lock `COMPLIANCE`/Legal Hold `ON`, noncurrent versions; `storage-class-analysis.csv`; `lifecycle-existing.json`; `lifecycle-conflict.json`); soạn Proposal Mục 1–4 (Tổng quan, Phạm vi, Bài toán, Kiến trúc & 5 trụ cột Well-Architected). | 27/11/2026 | 27/11/2026 | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) |

### Kết quả, thành tựu tuần 9

* Hoàn thiện cấu trúc mã nguồn và 4 file JSON Schema chuẩn, sẵn sàng làm hợp đồng dữ liệu cho các Lambda và luồng xử lý tiếp theo.
* Deploy thành công `StorageStack` và `IamStack` (`cdk synth` không lỗi) kèm ảnh chụp AWS Console chứng minh Encryption, Block Public Access và IAM Least Privilege (không cấp quyền xóa/ghi đè lifecycle).
* Hoàn thành sơ đồ AWS Architecture trên draw.io (`.xml` ≤ 5 MB và PNG) khớp 100% với hạ tầng đã triển khai.
* Upload đầy đủ dữ liệu demo và bộ `fixtures/` phủ đủ 4 kịch bản chấm điểm, giúp kiểm thử Athena và Rule Engine ngay mà không phải đợi S3 Inventory 48 giờ hay Storage Class Analysis 30 ngày.
* Hoàn thiện bản thảo Proposal Mục 1–4, làm rõ nguyên tắc tách bạch dữ liệu S3 Inventory với bằng chứng tần suất truy cập (Storage Class Analysis).
