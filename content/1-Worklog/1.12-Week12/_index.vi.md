---
title: "Nhật ký tuần 12"
date: 2024-01-01
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12

* Hoàn thiện tài liệu Proposal song ngữ (Timeline triển khai, bảng dự toán chi phí từ AWS Pricing Calculator, Rủi ro & giảm thiểu) và Lab Guide Phần 3 (Amazon Bedrock, Step Functions & SNS).
* Xây dựng hướng dẫn/script dọn dẹp tài nguyên (Clean-up) và ghép trọn bộ Workshop song ngữ (`vi`/`en`) đủ 7 phần chuẩn trên `fcj-workshop-template`.
* Hoàn thiện `docs/demo-runbook.md` và quay Video Demo sắc nét chạy đủ 6 kịch bản kiểm chứng mô hình human-in-the-loop an toàn.
* Biên tập file summary `.md` 5 phần cho FCAJ Submission (khớp 100% sơ đồ `.xml`), hoàn tất các hạng mục cá nhân trên FCAJ Portal và kiểm tra nộp bài đúng hạn.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ Hai | Hoàn thiện Proposal song ngữ (`vi`/`en`) Mục 5–7 (Kế hoạch triển khai, bảng dự toán chi phí AWS Pricing Calculator kèm giải pháp tối ưu chi phí, Rủi ro & phương án giảm thiểu về human-in-the-loop, prompt injection, stale inventory, lifecycle conflict); viết Lab Guide Phần 3 song ngữ: Tích hợp Amazon Bedrock, Step Functions & SNS. | 14/12/2026 | 14/12/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| Thứ Ba | Viết hướng dẫn và script Clean-up xóa sạch tài nguyên AWS (S3 objects/versions/buckets, bảng Glue/Athena, Lambda, Step Functions, SNS, CloudWatch Logs, lịch xóa KMS) tránh phát sinh phí; ghép trọn bộ Workshop song ngữ (`vi`/`en`) vào `fcj-workshop-template` đủ 7 phần (Overview & Prerequisite, Architecture & Data Flow, Lab Guide Phần 1–3, Testing & Validation, Ảnh Console & Demo, Cost Estimation & Optimization, Clean-up) cùng bản Proposal. | 15/12/2026 | 15/12/2026 | [AWS CloudFormation / CDK Stack Cleanup](https://docs.aws.amazon.com/cdk/v2/guide/cli.html#cli-destroy) |
| Thứ Tư | Viết `docs/demo-runbook.md` và quay Video Demo minh chứng chạy đủ 6 kịch bản: (1) Candidate hợp lệ `STANDARD_IA`, (2) Object nhỏ 4 KiB (`REJECT`/`NEEDS_EVIDENCE`), (3) Object Lock/Legal Hold (`ESCALATE`), (4) Lifecycle conflict (30 ngày IA vs 10 ngày Glacier), (5) Stale inventory >48h (`ReportStale`), và (6) Email SNS kèm xác nhận không có lệnh tự xóa production. | 16/12/2026 | 16/12/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thứ Năm | Biên tập file summary kỹ thuật `.md` nộp FCAJ Submission đúng 5 phần bắt buộc (`Problem Statement`, `Proposed Solution`, `End-to-End Workflow`, `Additional`, `Cost`; ≤ 2 MB, không chèn ảnh, khớp 100% sơ đồ `.xml`); rà soát toàn diện website Workshop song ngữ (Table of Contents, syntax highlighting, chú thích ảnh, loại bỏ placeholder/credentials/account ID thật). | 17/12/2026 | 17/12/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thứ Sáu | Hoàn thiện đầy đủ hạng mục cá nhân trên FCAJ Portal (rà soát Worklog Tuần 1–12, tối thiểu 03 Events kèm ảnh check-in, Self-Evaluation 8 tiêu chí, Sharing & Feedback song ngữ), host và nộp link website Workshop lên FCAJ Portal, nộp bộ 02 file `.md` + `.xml` lên FCAJ Submission (kiểm tra kỹ thông tin nhóm/thành viên) và xác nhận trạng thái trong *Lịch sử nộp*. | 18/12/2026 | 18/12/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |

### Kết quả, thành tựu tuần 12

* Hoàn chỉnh bản Proposal song ngữ đủ 7 mục (đồng bộ số liệu AWS Pricing Calculator với phần Cost trong Workshop) cùng Lab Guide Phần 3.
* Website Workshop song ngữ (`vi`/`en`) trên `fcj-workshop-template` hiển thị sạch đẹp, đầy đủ 7 phần, ảnh AWS Console có chú thích, hướng dẫn Clean-up và Video Demo 6 kịch bản hoạt động ổn định.
* File `.md` summary (đủ 5 mục, không ảnh, ≤ 2 MB, khớp 100% sơ đồ `.xml`) đã được nộp thành công lên FCAJ Submission và xác nhận trong *Lịch sử nộp*.
* Hoàn tất và kiểm tra toàn bộ checklist cá nhân trên FCAJ Portal (Worklog Tuần 1–12, Events, Self-Evaluation 8 tiêu chí, Sharing & Feedback song ngữ và link host Workshop) đúng tiến độ.
