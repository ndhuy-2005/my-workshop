---
title: "Event 2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Bài thu hoạch “FCAJ x FPTU: Cloud Mastery”

* **Thời gian:** 09:00 – 12:00, Thứ Bảy, ngày 12/12/2026
* **Địa điểm:** Amazon Web Services Vietnam, Tầng 26, số 2 đường Hải Triều, phường Bến Nghé, Quận 1, Thành phố Hồ Chí Minh
* **Đơn vị tổ chức:** First Cloud AI Journey (FCAJ) & Trường Đại học FPT (FPTU)
* **Vai trò trong sự kiện:** Người tham dự
* **Video ghi hình:** [FCAJ x FPTU: Cloud Mastery – AWS Study Group (YouTube)](https://youtu.be/rF9w6GLbyn8)

### Mục Đích Của Sự Kiện

- Thu hẹp khoảng cách giữa các bài lab AWS trên trường với thực tế vận hành **CloudOps cấp doanh nghiệp** (Level 300–400), nơi nhiều đội phát triển dùng chung hạ tầng dưới các yêu cầu khắt khe về tuân thủ, bảo mật và độ sẵn sàng.
- Trang bị các mô hình thực chiến về **Shift-Left Security**, **triển khai không gián đoạn (Safe Release)**, **tự động hóa Self-Service / Self-Healing** và **Agentic Ops**.
- Làm rõ bài toán **mạng đa tài khoản (Multi-Account Networking)** trong lĩnh vực ngân hàng và chỉ ra vì sao các thiết kế "Multi-AZ trên giấy" vẫn có thể sập nếu thiếu tư duy **High Availability (HA)** thực chất.
- Củng cố kiến thức qua các tình huống tương tác (*"Sống hay Sập"*) và minigame *"Đánh Boss"* cuối chương trình.

### Danh Sách Diễn Giả

- **Duy Khánh** – FCJ Admin, FCAJ Team *(Phiên 1: From Secure Code to Safe Release)*
- **Phúc Khang** – Thành viên FCAJ *(Phiên 2: Tự động hóa CloudOps – Build, Break, Heal)*
- **Lê Tấn Lực** – Cloud Native Engineer, LBC Corporation *(Phiên 3: Kết nối mạng Multi-Account ngành Ngân hàng)*
- **Nguyễn Văn Duy Khiêm** – DevOps Engineer, Style Solution *(Phiên 3: Kết nối mạng Multi-Account ngành Ngân hàng)*
- **Đỗ Hoàng Hiếu** – CloudOps Engineer *(Phiên 4: High Availability trong doanh nghiệp)*

### Nội Dung Nổi Bật

#### Phiên 1: From Secure Code to Safe Release *(Duy Khánh)*

- **Bức tranh CloudOps doanh nghiệp:** Vận hành nền tảng cloud cho nhiều nhóm sản phẩm chạy song song đòi hỏi sự kết hợp chặt chẽ giữa **IaC**, **kiểm soát chi phí (FinOps)**, **phân quyền & quản trị (IAM, SCP, AWS Config)**, giám sát và quy trình ứng phó sự cố.
- **Shift-Left Security với Snyk:** Đưa bước quét bảo mật về ngay giai đoạn viết code và CI giúp giảm đáng kể chi phí sửa lỗi so với khi đã lên production. Minh họa dùng **Snyk** quét mã nguồn tĩnh (SQL injection, prompt injection), phát hiện CVE trong thư viện phụ thuộc kèm bản vá, quét container base image và template IaC.
- **Tách biệt Deploy và Release:**
  - Phân tích rủi ro của triển khai *Big Bang* và đối chiếu ưu/nhược điểm giữa **Rolling**, **Blue-Green** và **Canary**.
  - Áp dụng **Feature Flags (LaunchDarkly)** để tách **Deploy** (đưa mã lên hạ tầng) khỏi **Release** (mở tính năng cho nhóm người dùng mục tiêu), cho phép tắt/rollback tính năng tức thì mà không cần deploy lại.

#### Phiên 2: Tự động hóa CloudOps – Build, Break, Heal *(Phúc Khang)*

- **Chuyển dịch khỏi mô hình vận hành thủ công:** Từ bài toán thực tế đội CloudOps tốn phần lớn thời gian trong tuần chỉ để tạo môi trường theo ticket, hướng tới mô hình **Self-Service**, **Self-Healing** và **Autonomous**.
- **Build (Hạ tầng như một sản phẩm):** Dựng Internal Developer Platform với **Backstage** cung cấp các **"Golden Path"** chuẩn hóa (code mẫu, Dockerfile, Terraform, GitHub Actions xác thực qua **OIDC** không lưu khóa dài hạn, **Amazon ECR**, **Amazon ECS Fargate**, giới hạn quyền IAM và bắt buộc gắn tag chi phí), kết hợp **Ephemeral Environments** tự tạo/xóa theo vòng đời từng Pull Request.
- **Break (Chủ động thử lỗi với Chaos Engineering):** Thực hành vòng lặp 4 bước (*Steady State → Hypothesis → Inject Fault → Observe*) bằng **AWS Fault Injection Service (FIS)** kèm điều kiện dừng khẩn cấp từ **Amazon CloudWatch** để kiểm soát blast radius.
- **Heal (Vòng lặp tự chữa lành):** Xây dựng luồng *Detect → Decide → Act → Verify* kết nối **CloudWatch Alarms → EventBridge → Step Functions → Lambda / SSM Automation** nhằm tự động rollback các bản triển khai ECS lỗi.
- **Tiến hóa lên Agentic Ops:** Phân biệt 3 cấp độ: **Automation** (theo luật cố định), **AIOps** (phân tích log/metric và gợi ý) và **Agentic Ops** (AI Agent tự điều tra lặp theo runbook kết hợp RAG, đề xuất hành động dưới quyền tối thiểu và chờ con người phê duyệt).

#### Phiên 3: Kết nối mạng Multi-Account trên AWS trong ngành Ngân hàng *(Lê Tấn Lực & Nguyễn Văn Duy Khiêm)*

- **Cô lập tài khoản theo nghiệp vụ:** Các ngân hàng tách riêng AWS Account theo từng mảng (Mobile App, Payment, Fraud, Lending, Data) để đáp ứng compliance và khoanh vùng sự cố; ôn lại thiết kế CIDR (AWS giữ 5 IP mỗi subnet), Route Table, Security Group và Network ACL.
- **VPC Peering vs. AWS Transit Gateway:**
  - **VPC Peering** mã hóa tầng phần cứng qua **AWS Nitro**, tiết kiệm cho 2–3 VPC nhưng không có tính bắc cầu (no transitive routing), không cho trùng CIDR và bùng nổ kết nối dạng lưới khi mở rộng ($N(N-1)/2$: 10 VPC cần 45 kết nối, 20 VPC cần 190 kết nối).
  - **AWS Transit Gateway** (mô hình Hub-and-Spoke, tối đa 5.000 attachment) chia sẻ qua **AWS RAM** giúp quản trị định tuyến tập trung, tách biệt Dev/Prod bằng Route Table, gom luồng ra Internet vào **Egress VPC** và nối Core Banking on-premises qua **Site-to-Site VPN** hoặc **Direct Connect**.
- **Kiểm tra lưu lượng tập trung (Inspection VPC):** Đặt cụm Firewall VM trong Security Account phía sau **Gateway Load Balancer (GWLB)** và bật **Appliance Mode** trên Transit Gateway để tránh rớt gói tin do định tuyến bất đối xứng giữa các AZ.

#### Phiên 4: High Availability (HA) trong doanh nghiệp *(Đỗ Hoàng Hiếu)*

- **Nhận diện bẫy "Multi-AZ trên giấy":** Qua trò chơi *"Sống hay Sập"* với 4 kịch bản thực tế, chỉ ra hệ thống vẽ Multi-AZ vẫn sập nếu còn điểm lỗi đơn lẻ (ví dụ chỉ đặt 1 NAT Gateway ở AZ bị sự cố) hoặc cấu hình Health Check chưa chuẩn.
- **Các dạng sự cố & chỉ số đo lường HA:** Phân biệt lỗi instance, mất nguyên AZ và **lỗi xám (gray failure)** (dịch vụ đã suy giảm nhưng Health Check vẫn báo xanh), gắn với các chỉ số **RTO**, **RPO**, **SLO** và công thức tính Availability.
- **Static Stability & Data Plane vs. Control Plane:** Dự phòng sẵn năng lực $N/(N-1)$ để các AZ còn lại gánh tải tức thì trên **Data Plane** thay vì phụ thuộc vào **Control Plane** cấp phát thêm tài nguyên ngay lúc đang có sự cố.
- **Tinh chỉnh Health Check & diễn tập phục hồi:** Lưu ý các thông số thực tế trên **ALB** và **Auto Scaling Group** (interval 30s, grace period 300s, deregistration delay, không để matcher nhận mã `4xx`), cùng các công cụ kiểm thử như **ARC Zonal Shift**, **AWS FIS** và **AWS Resilience Hub**.

#### Hoạt động kết thúc: Minigame Quiz “Đánh Boss”

- Người tham dự quét mã QR tham gia nền tảng quiz trực tiếp, cùng trả lời các câu hỏi ôn tập xuyên suốt 4 phiên để hạ boss và nhận quà từ ban tổ chức.

### Những Gì Học Được

#### Tư Duy Vận Hành & Bảo Mật

- **Shift-Left Security & Tách Deploy khỏi Release:** Đưa bước quét lỗ hổng vào CI và áp dụng Feature Flags giúp giảm tối đa cả rủi ro bảo mật lẫn phạm vi ảnh hưởng khi phát hành tính năng mới.
- **Giữ con người ở khâu phê duyệt với Agentic Ops:** Ngay cả ở mức tự động hóa cao nhất, AI Agent chỉ nên điều tra và đề xuất hành động trong phạm vi quyền tối thiểu, luôn cần bước duyệt của con người trước khi tác động lên production.

#### Kiến Trúc Mạng & Độ Sẵn Sàng Cao

- **Thiết kế mạng có tầm nhìn mở rộng:** Dùng VPC Peering cho quy mô nhỏ (2–3 VPC), nhưng nên chuyển sang **AWS Transit Gateway + AWS RAM + Inspection VPC** ngay khi hệ thống lớn dần hoặc cần kết nối on-premises.
- **HA phải được kiểm chứng thực tế:** Loại bỏ mọi điểm lỗi đơn lẻ ở tầng AZ, áp dụng **Static Stability** và diễn tập chịu lỗi định kỳ bằng **AWS FIS** và **ARC Zonal Shift**.

### Ứng Dụng Vào Công Việc

- **Áp dụng trực tiếp vào dự án Workshop thực tập (*S3 Data Lifecycle Advisor with Amazon Bedrock*):**
  - Củng cố quy trình kiểm thử **Shift-Left** trong `buildspec.yml` (tự động kiểm tra cú pháp, JSON schema, unit/security/failure tests và `cdk synth` trước khi deploy) cùng nguyên tắc không dùng static credentials.
  - Khẳng định đúng đắn của kiến trúc **Agentic Ops** nhóm đang triển khai: kết hợp **EventBridge + Step Functions + Lambda + Amazon Bedrock** dựa trên bằng chứng có cấu trúc, **IAM Least Privilege** và **Human-in-the-Loop** (không tự ý sửa/xóa S3 Lifecycle trên production).
  - Vận dụng bài học từ vòng lặp *Heal* vào cơ chế `Retry`/`Catch` có kiểm soát trên Step Functions và bộ chỉ số cảnh báo trên CloudWatch Dashboard.

### Trải nghiệm trong event

Tham gia **FCAJ x FPTU: Cloud Mastery** là trải nghiệm rất giá trị giúp mình chuyển đổi góc nhìn từ việc làm bài lab cá nhân sang tư duy vận hành hệ thống AWS thực tế tại doanh nghiệp:

#### Kiến thức chuyên sâu cấp độ 300–400
- Các phiên chia sẻ không dừng ở khái niệm cơ bản mà đi thẳng vào những bài toán khó ngoài thực tế như mạng ngân hàng nhiều tài khoản, GWLB Appliance Mode, lỗi xám (gray failure) và Static Stability.

#### Học qua tình huống tương tác trực quan
- Hai phần tương tác *"Sống hay Sập"* và minigame *"Đánh Boss"* buộc người nghe phải tự phân tích kiến trúc ngay tại chỗ thay vì chỉ nghe slide thụ động.

#### Định hướng rõ lộ trình rèn luyện CloudOps
- Việc tổng hợp được danh sách công cụ và dịch vụ doanh nghiệp (**Snyk, LaunchDarkly, Backstage, AWS FIS, Transit Gateway, GWLB, ARC Zonal Shift, Resilience Hub**) tạo cho mình lộ trình tự thực hành rõ ràng sau kỳ thực tập.

#### Một số hình ảnh khi tham gia sự kiện

![Ảnh check-in tại FCAJ x FPTU: Cloud Mastery](/my-workshop/images/4-EventParticipated/4.2-Event2/image.png)

> Tổng thể, **FCAJ x FPTU: Cloud Mastery** đã nâng tầm tư duy của mình từ việc dựng các bài lab đơn lẻ sang thiết kế và vận hành các hệ thống AWS an toàn, tự động hóa, đa tài khoản và có độ sẵn sàng cao thực chất.
