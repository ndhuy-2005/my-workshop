---
title: "Tự đánh giá"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

### 1. Nhìn lại hành trình thực tập & Các cột mốc đạt được

Từ ngày **01/10/2026** đến **20/12/2026**, em đã hoàn thành kỳ thực tập **Workforce Bootcamp – First Cloud AI Journey (FCAJ)** tại **Công ty TNHH Amazon Web Services Việt Nam**. Trong 12 tuần làm việc có lộ trình rõ ràng, em đi từ việc hệ thống hóa nền tảng AWS (24 chủ đề cốt lõi trong Tuần 1–8) đến thiết kế kiến trúc, lập trình, kiểm thử và hoàn thiện tài liệu song ngữ cho dự án workshop **S3 Data Lifecycle Advisor with Amazon Bedrock** (Tuần 9–12).

Song song với dự án chính, em đã đồng biên soạn và đăng tải **3 bài blog kỹ thuật** trên cộng đồng AWS Study Group (Amazon RDS Multi-AZ vs. Read Replicas, Tạo thumbnail tự động bằng S3 Event Notifications & Lambda, và Xây dựng Serverless CRUD API), đồng thời tham gia **2 sự kiện kỹ thuật chuyên sâu** (*AWS Cloud and AI Day Hanoi – Watch Party: Ho Chi Minh City* và *FCAJ x FPTU: Cloud Mastery*).

---

### 2. Bảng tự đánh giá năng lực có minh chứng (8 tiêu chí cốt lõi)

Thay vì đánh dấu chung chung, bảng dưới đây đánh giá khách quan quá trình thực tập của em theo **8 tiêu chí cốt lõi** trên **thang điểm 5** (`5.0 = Vượt kỳ vọng`, `4.0 = Tốt`, `3.5 = Khá, cần rèn thêm`), đi kèm minh chứng cụ thể:

| STT | Tiêu chí năng lực | Tự đánh giá | Minh chứng thực tế & Nhận xét |
| :-: | :--- | :-: | :--- |
| 1 | **Chuyên môn Cloud & Kỹ năng kỹ thuật** | **4.5 / 5** | Triển khai trọn bộ AWS CDK Python (`StorageStack`, `IamStack`, `AnalyticsStack`, `WorkflowStack`), truy vấn Glue/Athena SQL, Rule Engine Python deterministic, tích hợp Amazon Bedrock Converse, Step Functions, CloudWatch Dashboard và CI `buildspec.yml`. |
| 2 | **Khả năng tự học & Thích nghi** | **4.5 / 5** | Hoàn thành đúng tiến độ 24 chủ đề AWS nền tảng và tiếp thu nhanh các chủ đề Level 300–400 như phòng thủ cho Agentic AI, chống prompt injection, tối ưu chi phí S3 và tự động hóa CloudOps. |
| 3 | **Tính chủ động & Làm chủ công việc** | **4.5 / 5** | Chủ động xây dựng bộ dữ liệu mẫu `fixtures/` (CSV/Parquet/JSON) và kịch bản kiểm thử cục bộ để kiểm chứng Athena và Rule Engine ngay lập tức thay vì phải chờ 48 giờ S3 Inventory hay 30 ngày Storage Class Analysis. |
| 4 | **Tinh thần trách nhiệm & Chất lượng bàn giao** | **4.5 / 5** | Giữ vững kỷ luật kỹ thuật: không cấp bất kỳ quyền xóa/ghi đè S3 nào, đạt 100% pass trên bộ test unit/integration/security/failure (`pytest`), và đồng bộ tài liệu song ngữ (`en`/`vi`). |
| 5 | **Kỷ luật & Tuân thủ quy trình** | **4.0 / 5** | Duy trì nhật ký công việc (Worklog) đều đặn suốt 12 tuần, tổ chức mã nguồn theo chuẩn, kiểm tra JSON Schema trước khi tích hợp và xây dựng script Clean-up tránh phát sinh phí AWS ngoài ý muốn. |
| 6 | **Tư duy giải quyết vấn đề & Thiết kế** | **4.0 / 5** | Tránh được các lỗi kinh điển khi tách bạch `LastModifiedDate` (tuổi object) với Storage Class Analysis (tần suất truy cập), áp dụng ngưỡng 128 KiB cho Standard-IA và đặt Rule Engine deterministic kiểm soát đầu ra AI. |
| 7 | **Giao tiếp & Kỹ năng viết tài liệu kỹ thuật** | **4.0 / 5** | Hoàn thiện đầy đủ Proposal, Workshop Lab Guides song ngữ, 3 bài blog trên AWS Study Group và 2 bài thu hoạch sự kiện có sơ đồ kiến trúc và bảng phân tích trade-off rõ ràng. |
| 8 | **Hợp tác & Tác phong chuyên nghiệp** | **4.5 / 5** | Tôn trọng hợp đồng dữ liệu (`schemas/*.json`) giữa các module, tiếp thu nghiêm túc góp ý từ mentor và tích cực trao đổi cùng đồng đội trong các buổi workshop/event. |

> **Đánh giá tổng thể: 4.3 / 5 (Hoàn thành tốt)**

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
