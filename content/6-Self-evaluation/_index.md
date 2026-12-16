---
title: "Self-Assessment"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

### 1. Internship Overview & Personal Milestones

Between **October 1, 2026** and **January 1, 2027**, I completed the **Workforce Bootcamp – First Cloud AI Journey (FCAJ)** internship at **Amazon Web Services Vietnam Company Limited**. Over 12 structured weeks, I progressed from foundational AWS labs (24 core topics across Weeks 1–8) to architecting, implementing, testing, and documenting the **S3 Data Lifecycle Advisor with Amazon Bedrock** workshop project (Weeks 9–12).

Along the way, I also co-authored and published **3 technical blogs** on AWS Study Group (Amazon RDS Multi-AZ vs. Read Replicas, S3 Event-Driven Thumbnail Generation, and Serverless CRUD APIs) and actively participated in AWS technical events and community workshops.

---

### 2. Evidence-Backed Self-Evaluation (8 Core Criteria)

The table below evaluates my internship performance across the **8 required criteria**, selecting **Good / Fair / Average** for each criterion along with concrete supporting evidence:

| # | Criteria | Rating (`Good / Fair / Average`) | Specific Evidence & Self-Assessment |
| :-: | :--- | :-: | :--- |
| 1 | **Professional Knowledge** | **Good** | Solid command of core AWS services across 24 foundational topics plus hands-on implementation with AWS CDK Python, S3, IAM Least Privilege, Glue/Athena, Amazon Bedrock, Step Functions, SNS, CloudWatch, and CodeBuild. |
| 2 | **Self-Learning & Research Ability** | **Good** | Independently mastered Level 300–400 topics including Agentic AI guardrails, prompt-injection isolation, Bedrock Converse structured outputs, S3 storage tiering economics, and enterprise CloudOps patterns. |
| 3 | **Proactiveness at Work** | **Good** | Proactively finalized the 4 shared JSON Schemas early to unblock downstream modules, built realistic test scenarios (`RECOMMEND`, `ESCALATE`, `STALE`, prompt injection), and verified end-to-end AWS executions ahead of deadlines. |
| 4 | **Discipline & Rule Compliance** | **Good** | Maintained daily Worklogs consistently across 12 weeks, followed Git branching/PR hygiene, respected strict non-destructive IAM boundaries (`SourceBucket` read-only), and followed resource clean-up rules to avoid idle AWS costs. |
| 5 | **Communication Skills** | **Fair** | Delivered clear bilingual documentation (Worklog, Workshop Lab Guide Part 3, technical blogs, and event summaries); continuing to improve concise live English technical presentations and Q&A delivery. |
| 6 | **Teamwork** | **Good** | Coordinated seamlessly within team **`5ChangLinhNguLam`**—aligning data contracts with Cloud Architect (IAM roles), Backend/Rule Engine (evidence bundle & candidate outputs), and QA/Integrator (CloudWatch logs, demo scenarios, and bilingual workshop assembly). |
| 7 | **Problem-Solving Ability** | **Good** | Designed safe fallback handling (`NEEDS_REVIEW`) for malformed LLM JSON or prompt-injection payloads, bounded `Retry`/`Catch` transitions in Step Functions, and resolved IAM bucket policy restrictions (`BedrockAdvisorRole` scoped to `ReportBucket/reports/*`). |
| 8 | **Contribution to the Workshop** | **Good** | Served as **AI & Workflow Engineer** for *S3 Data Lifecycle Advisor with Amazon Bedrock*: authored all 4 JSON Schemas (`schemas/*.json`), built the prompt-injection-resistant Bedrock Advisor (`Ergo-1.0`) & Schema Validator, orchestrated the full AWS Step Functions workflow, implemented encrypted S3 reporting & SNS alerts, and wrote bilingual Workshop Lab Guide Part 3. |

> **Overall Self-Assessment: Good**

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
