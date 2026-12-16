---
title: "Event 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Bài thu hoạch “AWS Cloud and AI Day Hanoi - Watch Party: Ho Chi Minh City”

* **Thời gian:** 08:00 – 17:00, Thứ Ba, ngày 29/09/2026
* **Địa điểm:** Amazon Web Services Vietnam, Tầng 26, số 2 đường Hải Triều, phường Bến Nghé, Quận 1, Thành phố Hồ Chí Minh
* **Vai trò trong sự kiện:** Người tham dự
* **Hình thức:** Watch Party tại văn phòng AWS Việt Nam (TP. HCM) theo dõi chương trình AWS Cloud and AI Day Hanoi (Keynote, Breakout Sessions, Chalk Talks, Workshops và Dev Chats)

### Mục Đích Của Sự Kiện

- Kỷ niệm **20 năm AWS** và chia sẻ văn hóa kỹ thuật (engineering culture) đằng sau việc giải quyết các bài toán cloud quy mô lớn.
- Đi sâu vào kiến trúc **Agentic AI**, điều phối đa tác tử (Amazon Bedrock AgentCore, Strands Agent SDK) và **Model Context Protocol (MCP) Servers**.
- Chia sẻ chiến lược **FinOps & tối ưu chi phí** thực tế cho cả **Amazon S3 Storage Classes** lẫn hệ thống suy luận **Amazon Bedrock**.
- Trình bày các mô hình bảo mật **Defence in Depth**, **Workload Identity (IAM/STS/ABAC)** và cơ chế quản trị **Human-in-the-Loop** khi đưa AI và hạ tầng cloud lên production.
- Giới thiệu bài học triển khai thực tế từ các doanh nghiệp lớn tại Việt Nam (Techcombank, TCBS, Vinamilk, VPBank, Katalon, VIB, Vingroup) khi áp dụng AI-Driven Development Lifecycle (AI-DLC) và GitOps.

### Danh Sách Diễn Giả

- **Dr. Werner Vogels** – CTO, Amazon.com *(Keynote)*
- **Eric Yeo** – Country General Manager for Malaysia, Vietnam & Indochina, AWS *(Keynote)*
- **Mai Le** – Director of Product Management, Katalon *(Keynote Customer Story)*
- **Dr. Jens Lottner** – Chief Executive Officer, Techcombank *(Keynote Customer Story)*
- **Bui Huy Hoang** – Data Engineer, FCAJ *(Stop Overpaying for Storage: Mastering S3 Storage Classes)*
- **Hoang Nguyen** – AWS Cloud Engineer, Vietnam International Bank *(Bedrock Cost Control)*
- **Dung Luong Tien** – Cloud Engineer, Cloud Kinetics *(Don't use a Ferrari to Get Phở – Bedrock Prompt Routing)*
- **Taiki Dang** – Solutions Architect, AWS *(Defence in Depth for Agentic Workloads)*
- **Kha Văn** – Cloud Infrastructure Security Specialist, Vingroup *(Beyond IAM Roles: Engineering Workload Identity)*
- **Lai Trung Hieu** – Senior Solutions Architect, AWS *(Supercharging AI Coding with MCP Servers)*
- **Hien** – Solutions Architect, AWS *(Scaling Multi-Agent Architectures)*
- **Dzung Ha** – Solutions Architect, AWS *(Vinamilk AI-Driven GitOps Platform)*
- **Phuong Nguyen Huu** – Cloud Engineering, FCAJ *(Multi-Agents for IaC Drift Remediation)*
- **Đoàn Thế Long** – Senior Manager, Software Engineering, Techcom Securities (TCBS) & **Diep Nguyen Hoang** – Solutions Architect, AWS *(Chuyển đổi SDLC theo AI-DLC)*

### Nội Dung Nổi Bật

#### Phiên Keynote (KEY001): “What does it take to solve problems everyone says are impossible?”

- **Dr. Werner Vogels** nhìn lại hành trình 20 năm của AWS: văn hóa kỹ thuật biết tận dụng giới hạn (constraints), không chấp nhận lối mòn và đầu tư vào những "công việc vô hình" (độ tin cậy, bảo mật, kỷ luật vận hành) làm nền tảng cho mọi đột phá.
- Cùng **Eric Yeo**, phiên Keynote trình bày cách AWS trang bị **Agentic AI** để nâng cao năng suất lập trình viên, hiện đại hóa hệ thống cũ và bảo vệ an ninh doanh nghiệp.
- Các câu chuyện khách hàng thực tế từ **Katalon** và **Techcombank** minh chứng rõ những cột mốc vận hành và sản phẩm đạt được trên AWS.

#### Tối Ưu Lưu Trữ & AI FinOps (DEV204, DEV210, DEV303)

- **Mastering S3 Storage Classes (DEV204):** Mặc định lưu toàn bộ dữ liệu trên `S3 Standard` dễ gây đội chi phí mạnh với dữ liệu lạnh hoặc ít truy cập. Phiên chia sẻ phân tích đánh đổi giữa độ sẵn sàng, tốc độ truy xuất và giá thành giữa **Standard, Intelligent-Tiering, Glacier và Deep Archive**, nhấn mạnh việc phân tầng lưu trữ dựa trên dịch vụ phân tích dữ liệu AWS.
- **Bedrock Cost Control (DEV210):** Prompt chưa tối ưu, vòng lặp agent không kiểm soát hoặc lưu lượng tăng đột biến có thể đốt ngân sách AI chỉ trong vài phút trước khi hóa đơn tháng xuất hiện. Trình bày kiến trúc serverless đóng vai trò **"kill switch" kiểm soát chi tiêu gần thời gian thực (near real-time)**.
- **Multi-Model & Intelligent Prompt Routing (DEV303):** Tránh gửi mọi prompt đến model đắt nhất ("dùng Ferrari đi ăn phở"). So sánh static vs. dynamic routing, phân loại bằng LLM vs. semantic (`0.55s` vs. `0.1s` độ trễ quyết định) và **Amazon Bedrock Intelligent Prompt Routing** giúp tiết kiệm **30–70%** hóa đơn Bedrock.

#### Agentic AI, Kiến Trúc Đa Tác Tử & MCP Servers (AIM301, AIM401, DEV206, MAM302)

- **Scaling Multi-Agent Architectures (AIM301):** Các pattern xây dựng hệ thống multi-agent cấp doanh nghiệp với **Amazon Bedrock, Bedrock AgentCore, Strands Agent SDK, DynamoDB và Lambda** cho chuyên môn hóa agent, truy xuất tri thức và cơ chế đồng thuận.
- **Supercharging AI Coding with MCP Servers (AIM401):** Vượt ra ngoài gợi ý code thông thường bằng cách tích hợp **25+ open-source AWS MCP servers** (cung cấp AWS best practices, CDK patterns, phân tích chi phí) và xây dựng **Knowledge Server dạng đồ thị trên codebase** để AI hiểu rõ liên kết dịch vụ và phạm vi ảnh hưởng khi sửa code.
- **Hạ tầng tự động hóa bằng AI & GitOps (DEV206, MAM302):**
  - **IaC Drift Remediation:** Hệ thống multi-agent sinh và kiểm định thay đổi Terraform/OpenTofu qua GitOps Pull Request nhưng luôn giữ **con người kiểm soát bước phê duyệt cuối cùng**.
  - **Case study Vinamilk:** Xây dựng nền tảng AI-Driven GitOps trên AWS với Claude Code on Bedrock, **EKS Auto Mode trên Graviton** và Argo CD quản lý toàn phần—bảo vệ bằng **cổng duyệt human-in-the-loop** và **zero static credentials**, rút ngắn thời gian cấp phát hạ tầng từ nhiều ngày xuống còn vài phút.

#### Bảo Mật, Workload Identity & Defence in Depth (AIM203, DEV401)

- **Defence in Depth for Agentic Workloads (AIM203):** Các mô hình kiến trúc phòng thủ nhiều lớp cho ứng dụng AI agent bao gồm **agentic identity, observability, bảo vệ dữ liệu, Bedrock Guardrails và đánh giá tự động (evaluations)**.
- **Beyond IAM Roles – L400 Workload Identity (DEV401):** Loại bỏ access key dài hạn mới chỉ là bước đầu. Phiên đi sâu vào thiết lập danh tính workload có thể kiểm chứng trên EC2, ECS/Fargate, Lambda, EKS, CI/CD, cross-account và AI agents bằng **AWS STS short-lived sessions, trust policies, source identity, session policies và ABAC**.

#### Quy Trình Phát Triển Phần Mềm AI-DLC (DVT209, IND304)

- **TCBS chuyển đổi SDLC sang AI-Native (DVT209):** Techcom Securities áp dụng **Kiro** và phương pháp **AI-DLC** xuyên suốt mọi giai đoạn SDLC, giúp **giảm 26% thời gian phát triển** và chuyển đổi văn hóa kỹ thuật từ sprint truyền thống sang AI-native delivery.

### Những Gì Học Được

#### Tư Duy Thiết Kế & Bảo Mật

- **Human-in-the-Loop là nguyên tắc bắt buộc với tác vụ rủi ro cao:** Xuyên suốt các bài chia sẻ của Vinamilk (MAM302), IaC Drift Remediation (DEV206) và Defence in Depth (AIM203), mô hình chuẩn trên production là để AI phân tích, đề xuất và soạn thảo—nhưng luôn có lớp guardrail deterministic và bước con người phê duyệt trước khi thay đổi production.
- **Zero Static Credentials & Least-Privilege Identity:** Workload hiện đại và AI agent phải dùng phiên STS ngắn hạn, trust/session policy chặt chẽ và kiểm soát ranh giới tin cậy rõ ràng.

#### Kiến Trúc Kỹ Thuật & FinOps

- **Phân tầng S3 dựa trên bằng chứng dữ liệu:** Không đoán cảm tính Storage Class—cần dựa trên phân tích metadata/truy cập kết hợp cân nhắc kỹ chi phí chuyển đổi và thời gian truy xuất giữa Standard, IA, Intelligent-Tiering, Glacier và Deep Archive.
- **Tối ưu chi phí AI chủ động:** Áp dụng model routing và cơ chế ngắt chi phí gần thời gian thực để hệ thống Bedrock luôn nằm trong ngân sách kiểm soát.
- **Ngữ cảnh quyết định chất lượng AI Agent:** MCP servers và đồ thị tri thức giúp công cụ AI thực sự hiểu kiến trúc hệ thống thay vì chỉ sinh mã rời rạc.

### Ứng Dụng Vào Công Việc

- **Liên kết trực tiếp với dự án Workshop thực tập (*S3 Data Lifecycle Advisor with Amazon Bedrock*):**
  - Củng cố thiết kế tách bạch giữa **bằng chứng phân tích S3** (S3 Inventory + Storage Class Analysis qua Glue/Athena) với **phần giải thích từ Amazon Bedrock**, được kiểm soát bởi **Rule Engine deterministic** và **Human-in-the-Loop approval** (tuyệt đối không cấp quyền xóa hay ghi đè lifecycle).
  - Áp dụng trực tiếp nguyên tắc **IAM Least Privilege & phiên ngắn hạn** từ phiên DEV401 vào `IamStack` (tách biệt role read-only cho `SourceBucket` và quyền ghi giới hạn trên `ReportBucket`).
  - Vận dụng tư duy **kiểm soát chi phí & guardrail cho Bedrock** (DEV210, AIM203) vào cơ chế validate JSON schema đầu ra, theo dõi metric `BedrockThrottles` và `AdvisorSchemaFailures` trên CloudWatch Dashboard.
- **Cải thiện quy trình lập trình:** Ứng dụng tư duy AI-DLC và AWS MCP servers để tăng tốc viết AWS CDK, bổ sung unit/security tests và chuẩn hóa tài liệu kỹ thuật.

### Trải nghiệm trong event

Tham gia **AWS Cloud and AI Day Hanoi - Watch Party: Ho Chi Minh City** tại văn phòng AWS Việt Nam là một trong những dấu ấn đáng nhớ nhất trong kỳ thực tập, mang lại cơ hội tiếp cận trực tiếp tầm nhìn từ lãnh đạo cấp cao của AWS song song với các bài toán production thực chiến của doanh nghiệp Việt Nam:

#### Học hỏi từ diễn giả quốc tế và cộng đồng kỹ sư trong nước
- Được lắng nghe **Dr. Werner Vogels** chia sẻ triết lý kỹ thuật 20 năm của AWS giúp mình có góc nhìn sâu sắc hơn về độ tin cậy và tư duy giải quyết vấn đề dưới ràng buộc thực tế.
- Các phiên Dev Chat từ đội ngũ **FCAJ** và các kỹ sư cloud tại Việt Nam (S3 Storage Classes, Multi-Agents for IaC, Bedrock Cost Control, Workload Identity) rất gần gũi và dễ áp dụng ngay.

#### Tính thực tiễn cao với dự án đang triển khai
- Các phiên chuyên sâu về **S3 Storage Classes (DEV204)**, **Bedrock Cost Control (DEV210)** và **Defence in Depth cho Agentic Workloads (AIM203)** trùng khớp trực tiếp với những bài toán kiến trúc nhóm mình đang giải quyết trong workshop cuối kỳ.

#### Kết nối và mở rộng góc nhìn nghề nghiệp
- Trao đổi cùng các AWS Solutions Architects, anh chị FCAJ và kỹ sư từ các ngân hàng/doanh nghiệp lớn giúp mình thấy rõ bức tranh chuyển dịch từ AI thử nghiệm (PoC) sang hệ thống Agentic AI có quản trị chặt chẽ trên production tại Việt Nam.

#### Một số hình ảnh khi tham gia sự kiện

![Ảnh check-in tại AWS Cloud and AI Day Hanoi - Watch Party: Ho Chi Minh City](/my-workshop/images/4-EventParticipated/4.1-Event1/image.png)

> Tổng thể, AWS Cloud and AI Day Hanoi - Watch Party: Ho Chi Minh City đã kết nối rất tốt giữa tư duy kỹ thuật cloud nền tảng với các mô hình FinOps, Bảo mật và Agentic AI hiện đại, giúp mình hoàn thiện cả tư duy thiết kế lẫn kiến trúc cho dự án workshop thực tập.
