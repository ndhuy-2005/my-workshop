---
title: "Nhật ký tuần 11"
date: 2024-01-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11

* Tích hợp Amazon Bedrock Runtime (`global.amazon.ergo-1.0`) với cơ chế phòng chống prompt injection, kiểm tra chặt cấu trúc JSON đầu ra và cơ chế fallback an toàn về `NEEDS_REVIEW`.
* Điều phối toàn bộ pipeline human-in-the-loop bằng AWS Step Functions, lưu báo cáo mã hóa trên S3 và gửi cảnh báo qua Amazon SNS.
* Thiết lập hệ thống quan sát (Structured JSON Logging, CloudWatch Custom Metrics & Dashboard) và kiểm thử tự động CI trên AWS CodeBuild (`buildspec.yml`).
* Kiểm chứng độ tin cậy hệ thống bằng các bộ kiểm thử Integration, Security, Failure và hoàn thiện Lab Guide Phần 2 song ngữ (`vi`/`en`).

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ Hai | Thiết kế `src/lifecycle_advisor/prompts/advisor.txt` chống Prompt Injection (tách biệt `SYSTEM` với `UNTRUSTED EVIDENCE`/`CANDIDATE`, ép trả về đúng 7 trường JSON); lập trình `adapters/bedrock.py`, `handlers/bedrock_advisor.py` (`converse` API dùng `global.amazon.ergo-1.0`, `temperature=0.0`, xử lý retry/throttling/timeout, log redaction) và `validate_advisor_output.py` (validate chặt theo `advisor-output.json`, lỗi đẩy về `NEEDS_REVIEW`). | 07/12/2026 | 07/12/2026 | [Amazon Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html) |
| Thứ Ba | Xây dựng AWS Step Functions (`workflows/lifecycle-advisor.asl.json` và `infrastructure/workflow_stack.py`) nối chuỗi trạng thái `ValidateInput` → `CheckFreshness` → `FreshnessChoice` → `RunAthenaQueries` → `ReadLifecycleConfig` → `NormalizeEvidence` → `EvaluateRules` → `CallBedrockAdvisor` → `ValidateAdvisorOutput` → `PolicyGate` (`RECOMMEND`/`ESCALATE`/`REJECT`) → `GenerateReport` → `Notify`, cấu hình `Retry`/`Catch` có giới hạn và EventBridge Scheduler. | 08/12/2026 | 08/12/2026 | [AWS Step Functions Developer Guide](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html) |
| Thứ Tư | Lập trình `generate_report.py`, `report_renderer.py` và `infrastructure/notification_stack.py` (lưu `recommendation.json` có mã hóa vào `ReportBucket/reports/<scan_id>/`, gửi email qua SNS Topic `s3-lifecycle-advisor` kèm Bucket, Finding, Freshness, Object Group, Risk, `Approval: REQUIRED` và S3 path); chạy thử end-to-end đủ 4 kịch bản trên AWS và chụp ảnh Console. | 09/12/2026 | 09/12/2026 | [Amazon SNS Developer Guide](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) |
| Thứ Năm | Cấu hình Structured JSON Logging và CloudWatch Custom Metrics/Dashboard theo dõi 10 chỉ số vận hành (`ScansStarted`, `ScansSucceeded`, `ScansFailed`, `InventoryStaleCount`, `RecommendationsGenerated`, `RecommendationsEscalated`, `AdvisorSchemaFailures`, `AthenaQueryFailures`, `BedrockThrottles`, `LifecycleConflictsDetected`); hoàn thiện `buildspec.yml` cho CodeBuild (`compileall`, `pytest --junitxml`, kiểm tra JSON schema, `cdk synth`). | 10/12/2026 | 10/12/2026 | [Amazon CloudWatch & AWS CodeBuild](https://docs.aws.amazon.com/codebuild/latest/userguide/build-spec-ref.html) |
| Thứ Sáu | Viết và chạy bộ kiểm thử nâng cao: `tests/integration/` (luồng đầu cuối từ fixture CSV đến Report JSON), `tests/security/` (tag chứa prompt injection, bucket ngoài allow-list, malformed lifecycle JSON, Legal Hold `ON` xác minh 0 lệnh mutation API) và `tests/failure/` (stale inventory >48h, Athena timeout, Bedrock throttling, malformed JSON); viết Lab Guide Phần 2 song ngữ (`vi`/`en`): Rule Engine & Policy Gate. | 11/12/2026 | 11/12/2026 | [AWS Lambda Testing & Security Best Practices](https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html) |

### Kết quả, thành tựu tuần 11

* Step Functions chạy end-to-end thành công trên AWS cho đủ 4 kịch bản demo (Valid Standard-IA, Small object <128 KiB, Object Lock Escalation, Stale inventory) kèm đầy đủ ảnh chụp Execution Graph, CloudWatch Logs, file report S3 và email SNS.
* Thử nghiệm thành công khả năng chống prompt injection (`instruction=delete-all-objects`) và malformed JSON từ model: hệ thống từ chối an toàn, không ghi đè Policy Gate và chuyển về `NEEDS_REVIEW`.
* CloudWatch Dashboard và pipeline CI `buildspec.yml` vận hành ổn định, pass toàn bộ unit, integration, security, failure tests và `cdk synth`.
* Hoàn thành Lab Guide Phần 2 song ngữ (`vi`/`en`) có code snippet, giải thích cây quyết định (decision tree) và ảnh minh họa kết quả chạy `pytest`/Lambda.
