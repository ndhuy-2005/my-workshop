---
title: "Tự đánh giá"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

### 1. Nhìn lại hành trình thực tập & Các cột mốc đạt được

Từ ngày **01/10/2026** đến **01/01/2027**, em đã hoàn thành kỳ thực tập **Workforce Bootcamp – First Cloud AI Journey (FCAJ)** tại **Công ty TNHH Amazon Web Services Việt Nam**. Trong 12 tuần làm việc có lộ trình rõ ràng, em đi từ việc hệ thống hóa nền tảng AWS (24 chủ đề cốt lõi trong Tuần 1–8) đến thiết kế kiến trúc, lập trình, kiểm thử và hoàn thiện tài liệu song ngữ cho dự án workshop **S3 Data Lifecycle Advisor with Amazon Bedrock** (Tuần 9–12).

Song song với dự án chính, em đã đồng biên soạn và đăng tải **3 bài blog kỹ thuật** trên cộng đồng AWS Study Group (Amazon RDS Multi-AZ vs. Read Replicas, Tạo thumbnail tự động bằng S3 Event Notifications & Lambda, và Xây dựng Serverless CRUD API), đồng thời tích cực tham gia các sự kiện kỹ thuật và workshop cộng đồng AWS.

---

### 2. Bảng tự đánh giá năng lực có minh chứng (8 tiêu chí)

Bảng dưới đây tự đánh giá quá trình thực tập của em theo đúng **8 tiêu chí**, mỗi tiêu chí chọn mức **Tốt / Khá / Trung bình** đi kèm nhận xét và minh chứng cụ thể:

| STT | Tiêu chí | Mức đánh giá (`Tốt / Khá / Trung bình`) | Nhận xét & Minh chứng cụ thể |
| :-: | :--- | :-: | :--- |
| 1 | **Kiến thức chuyên môn** | **Tốt** | Nắm vững 24 chủ đề nền tảng AWS và vận dụng thực tế qua AWS CDK Python, S3, IAM Least Privilege, Glue/Athena, Amazon Bedrock, Step Functions, SNS, CloudWatch và CodeBuild. |
| 2 | **Khả năng tự học & nghiên cứu** | **Tốt** | Tự nghiên cứu nhanh các kiến thức Level 300–400 như phòng thủ cho Agentic AI, chống prompt injection, ép structured output với Bedrock Converse API, phân tầng chi phí S3 và CloudOps doanh nghiệp. |
| 3 | **Tính chủ động trong công việc** | **Tốt** | Chủ động hoàn thiện sớm bộ 4 JSON Schema dùng chung cho cả nhóm, tự dựng kịch bản kiểm thử thực tế (`RECOMMEND`, `ESCALATE`, `STALE`, prompt injection) và chạy xác minh end-to-end trên AWS trước hạn. |
| 4 | **Kỷ luật & tuân thủ quy định** | **Tốt** | Duy trì nhật ký công việc (Worklog) đều đặn suốt 12 tuần, tuân thủ quy trình Git/nhánh code, giữ đúng nguyên tắc không cấp quyền destructive trên `SourceBucket` và tuân thủ Clean-up tài nguyên tránh phát sinh phí. |
| 5 | **Kỹ năng giao tiếp** | **Khá** | Trình bày tài liệu song ngữ mạch lạc (Worklog, Lab Guide Phần 3, blog kỹ thuật và bài thu hoạch sự kiện); vẫn cần rèn thêm khả năng thuyết trình và phản biện kỹ thuật trực tiếp bằng tiếng Anh lưu loát hơn. |
| 6 | **Làm việc nhóm (Teamwork)** | **Tốt** | Phối hợp nhịp nhàng trong nhóm **`5ChangLinhNguLam`**—thống nhất hợp đồng dữ liệu với Cloud Architect (IAM Roles), Backend/Rule Engine (`evidence-bundle` & candidate recommendations) và QA/Integrator (CloudWatch logs, demo & ghép Workshop song ngữ). |
| 7 | **Năng lực giải quyết vấn đề** | **Tốt** | Xử lý triệt để các tình huống biên: chuyển an toàn về `NEEDS_REVIEW` khi model trả JSON lỗi hoặc gặp prompt injection, cấu hình `Retry`/`Catch` có giới hạn trên Step Functions và giải quyết chặt ràng buộc `ReportBucketPolicy` (`BedrockAdvisorRole` chỉ ghi `reports/*`). |
| 8 | **Đóng góp cho Workshop** | **Tốt** | Đảm nhận vai trò **AI & Workflow Engineer** của dự án *S3 Data Lifecycle Advisor with Amazon Bedrock*: chốt 4 file JSON Schema (`schemas/*.json`), lập trình Bedrock Advisor (`Ergo-1.0`) chống prompt injection & Schema Validator, dựng toàn bộ AWS Step Functions State Machine, `generate_report` + SNS email và viết Workshop Lab Guide Phần 3 song ngữ. |

> **Đánh giá tổng thể: Tốt**

---

### 3. Điểm mạnh nổi bật

* **Tư duy Bảo mật & FinOps ngay từ khâu thiết kế:** Luôn ưu tiên IAM Least Privilege, mã hóa mặc định, tách biệt dữ liệu không tin cậy chống prompt injection và cơ chế Human-in-the-Loop thay vì làm tắt cho bản demo.
* **Khả năng kết nối trọn vẹn hệ thống (End-to-End):** Kết hợp mạch lạc từ hạ tầng (CDK), phân tích dữ liệu (Glue/Athena), logic nghiệp vụ (Python/pytest), điều phối AI (Bedrock/Step Functions) đến giám sát (CloudWatch).
* **Trình bày tài liệu có hệ thống:** Biết cách chuyển hóa các luồng AWS phức tạp thành hướng dẫn song ngữ dễ theo dõi và tái lập.

---

### 4. Kế hoạch phát triển sau kỳ thực tập

Để khắc phục những điểm còn hạn chế sau 12 tuần, em đặt ra 4 mục tiêu cụ thể tiếp theo:

1. **Đào sâu Mạng doanh nghiệp & Độ sẵn sàng cao:** Tự thực hành sâu hơn với **AWS Transit Gateway**, **Inspection VPC (GWLB)**, **AWS Fault Injection Service (FIS)** và mô hình **Static Stability** đã tiếp cận tại *FCAJ x FPTU: Cloud Mastery*.
2. **Nâng tốc độ xử lý sự cố phân tán & Ước lượng thời gian:** Rèn kỹ năng truy vết lỗi nhanh trên hệ thống serverless bằng CloudWatch Logs Insights kết hợp AWS X-Ray và dự trù thời gian hợp lý hơn cho các edge case khi tích hợp.
3. **Cải thiện kỹ năng thuyết trình kỹ thuật bằng tiếng Anh:** Luyện trình bày sơ đồ kiến trúc và bảo vệ các quyết định đánh đổi (trade-offs) trực tiếp bằng tiếng Anh lưu loát, ít phụ thuộc vào ghi chú.
4. **Chinh phục chứng chỉ AWS:** Hệ thống hóa lại toàn bộ kiến thức 12 tuần để thi chứng chỉ **AWS Certified Solutions Architect – Associate**.
