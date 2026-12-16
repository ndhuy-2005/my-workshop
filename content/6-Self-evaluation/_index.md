---
title: "Self-Assessment"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

### 1. Internship Overview & Personal Milestones

Between **October 1, 2026** and **December 20, 2026**, I completed the **Workforce Bootcamp – First Cloud AI Journey (FCAJ)** internship at **Amazon Web Services Vietnam Company Limited**. Over 12 structured weeks, I progressed from foundational AWS labs (24 core topics across Weeks 1–8) to architecting, implementing, testing, and documenting the **S3 Data Lifecycle Advisor with Amazon Bedrock** workshop project (Weeks 9–12).

Along the way, I also co-authored and published **3 technical blogs** on AWS Study Group (Amazon RDS Multi-AZ vs. Read Replicas, S3 Event-Driven Thumbnail Generation, and Serverless CRUD APIs) and participated in **2 major technical events** (*AWS Cloud and AI Day Hanoi – Watch Party: Ho Chi Minh City* and *FCAJ x FPTU: Cloud Mastery*).

---

### 2. Evidence-Backed Self-Evaluation (8 Core Criteria)

Rather than a generic checklist, the matrix below evaluates my performance across **8 core internship competencies** on a **5-point scale** (`5.0 = Exceeds expectations`, `4.0 = Strong`, `3.5 = Solid with room to grow`), backed by concrete deliverables:

| # | Competency | Self-Rating | Concrete Evidence & Reflection |
| :-: | :--- | :-: | :--- |
| 1 | **Cloud & Technical Proficiency** | **4.5 / 5** | Designed and deployed AWS CDK Python stacks (`StorageStack`, `IamStack`, `AnalyticsStack`, `WorkflowStack`), Athena/Glue SQL queries, a deterministic Python Rule Engine, Amazon Bedrock Converse integration, Step Functions, CloudWatch dashboards, and CodeBuild CI (`buildspec.yml`). |
| 2 | **Self-Learning & Adaptability** | **4.5 / 5** | Absorbed 24 AWS foundational topics on schedule and rapidly ramped up on Level 300–400 topics including Agentic AI guardrails, prompt-injection defense, S3 storage tiering economics, and CloudOps automation. |
| 3 | **Initiative & Ownership** | **4.5 / 5** | Proactively built realistic CSV/Parquet `fixtures/` and local test harnesses so Athena queries and the Rule Engine could be verified immediately without waiting 48 hours for S3 Inventory or 30 days for Storage Class Analysis. |
| 4 | **Accountability & Delivery Quality** | **4.5 / 5** | Maintained strict engineering guardrails: zero destructive S3 IAM permissions, 100% pass rate on unit/integration/security/failure tests (`pytest`), and synchronized bilingual (`en`/`vi`) deliverables. |
| 5 | **Discipline & Process Hygiene** | **4.0 / 5** | Logged daily progress consistently across Weeks 1–12, followed clean repository organization, validated JSON schemas systematically, and enforced AWS resource clean-up scripts to avoid idle charges. |
| 6 | **Problem-Solving & Architecture Judgment** | **4.0 / 5** | Avoided common cloud pitfalls by separating `LastModifiedDate` (age evidence) from Storage Class Analysis (access evidence), enforcing the 128 KiB Standard-IA floor, and gating AI explanations behind deterministic policy rules. |
| 7 | **Communication & Technical Writing** | **4.0 / 5** | Produced structured bilingual documentation (Proposal, Workshop Lab Guides, 3 AWS Study Group blogs, and 2 event summaries) with clear architecture diagrams and trade-off tables. |
| 8 | **Collaboration & Professional Conduct** | **4.5 / 5** | Respected clear module interfaces and data contracts (`schemas/*.json`), actively incorporated mentor feedback, and engaged constructively with peers during technical events and reviews. |

> **Overall Self-Rating: 4.3 / 5 (Strong Performance)**

---

### 3. Key Strengths Demonstrated

* **Security-First & FinOps Mindset:** Consistently applied Least-Privilege IAM, encryption by default, prompt-injection isolation, and Human-in-the-Loop approval gates instead of taking shortcuts in demo environments.
* **End-to-End Execution:** Able to connect infrastructure (CDK), data analytics (Glue/Athena), backend logic (Python/pytest), AI orchestration (Bedrock/Step Functions), and observability (CloudWatch) into one cohesive system.
* **Structured Documentation:** Comfortable translating complex AWS workflows into clear, reproducible bilingual guides.

---

### 4. Growth Plan Beyond the Internship

To close the remaining gaps identified during these 12 weeks, I have set four concrete next steps:

1. **Deepen Enterprise Networking & Resilience Skills:** Practice hands-on labs with **AWS Transit Gateway**, **Inspection VPC (GWLB)**, **AWS Fault Injection Service (FIS)**, and **Static Stability** patterns introduced at *FCAJ x FPTU: Cloud Mastery*.
2. **Sharpen Live Debugging & Time Estimation:** Improve root-cause triage speed across distributed serverless pipelines (CloudWatch Logs Insights + AWS X-Ray) and build buffer time for integration edge cases.
3. **Elevate English Technical Presentation:** Practice delivering concise, live architecture walk-throughs and defending design trade-offs in English without relying heavily on written notes.
4. **Pursue AWS Certification:** Consolidate the 12-week internship foundation toward earning the **AWS Certified Solutions Architect – Associate** certification.
