---
title: "Event 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Summary Report: “AWS Cloud and AI Day Hanoi - Watch Party: Ho Chi Minh City”

* **Date & Time:** 08:00 – 17:00, Tuesday, September 29, 2026
* **Location:** Amazon Web Services Vietnam, 26th Floor, 2 Hai Trieu Street, Ben Nghe Ward, District 1, Ho Chi Minh City
* **Role:** Attendee
* **Format:** Ho Chi Minh City Watch Party following the AWS Cloud and AI Day Hanoi agenda (Keynote, Breakout Sessions, Chalk Talks, Workshops, and Dev Chats)

### Event Objectives

- Celebrate **20 years of AWS** and explore the engineering culture behind solving complex, large-scale cloud problems.
- Deep-dive into **Agentic AI architectures**, multi-agent orchestration (Amazon Bedrock AgentCore, Strands Agent SDK), and Model Context Protocol (MCP) servers.
- Share practical **FinOps & cost optimization** strategies for both **Amazon S3 Storage Classes** and **Amazon Bedrock** inference workloads.
- Present **Defence in Depth**, **Workload Identity (IAM/STS/ABAC)**, and **Human-in-the-Loop governance** patterns for secure enterprise AI and cloud modernization.
- Showcase real-world enterprise transformations across Vietnam (Techcombank, TCBS, Vinamilk, VPBank, Katalon, VIB, Vingroup) adopting AI-Driven Development Lifecycle (AI-DLC) and GitOps.

### Speakers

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
- **Đoàn Thế Long** – Senior Manager, Software Engineering, Techcom Securities (TCBS) & **Diep Nguyen Hoang** – Solutions Architect, AWS *(AI-DLC Transformation)*

### Key Highlights

#### Keynote (KEY001): “What does it take to solve problems everyone says are impossible?”

- **Dr. Werner Vogels** reflected on 20 years of AWS engineering culture: embracing constraints, refusing to accept the status quo, and investing in the "invisible work" (reliability, security, operational rigor) that enables innovation.
- Together with **Eric Yeo**, the keynote showed how AWS equips builders with **Agentic AI** to empower developers, modernize legacy workloads, and secure enterprise operations.
- Customer stories from **Katalon** and **Techcombank** demonstrated measurable production and operational milestones built on AWS.

#### Storage Optimization & AI FinOps (DEV204, DEV210, DEV303)

- **Mastering S3 Storage Classes (DEV204):** Defaulting all objects to `S3 Standard` leads to major overspending on cold or infrequently accessed data. Analyzed trade-offs in availability, retrieval speed, and pricing across **Standard, Intelligent-Tiering, Glacier, and Deep Archive**, emphasizing analytics-driven storage tiering.
- **Bedrock Cost Control (DEV210):** Unoptimized prompts, runaway agent loops, or traffic spikes can burn AI budgets in minutes—long before monthly bills arrive. Explored serverless **near real-time spend enforcement ("kill switches")** using native AWS services.
- **Multi-Model & Intelligent Prompt Routing (DEV303):** Avoid sending every prompt to the most expensive model ("driving a Ferrari to get phở"). Compared static vs. dynamic routing, LLM-assisted vs. semantic classification (`0.55s` vs. `0.1s` decision latency), and **Amazon Bedrock Intelligent Prompt Routing** to cut **30–70%** off Bedrock bills.

#### Agentic AI, Multi-Agent Systems & MCP Servers (AIM301, AIM401, DEV206, MAM302)

- **Scaling Multi-Agent Architectures (AIM301):** Architectural patterns combining **Amazon Bedrock, Bedrock AgentCore, Strands Agent SDK, DynamoDB, and Lambda** for agent specialization, efficient knowledge retrieval, and consensus mechanisms.
- **Supercharging AI Coding with MCP Servers (AIM401):** Going beyond autocomplete by connecting **25+ open-source AWS MCP servers** (injecting AWS best practices, CDK patterns, and cost insights) and building a **codebase graph Knowledge Server** so AI agents understand service dependencies and change propagation.
- **AI-Driven Infrastructure & GitOps (DEV206, MAM302):**
  - **IaC Drift Remediation:** Multi-agent pipelines generating and validating Terraform/OpenTofu changes via GitOps pull requests while keeping **humans in control of final changes**.
  - **Vinamilk Case Study:** Built an AI-Driven GitOps platform using Claude Code on Bedrock, **EKS Auto Mode on Graviton**, and managed Argo CD—secured by **human-in-the-loop approval gates** and **zero static credentials**, cutting provisioning time from days to minutes.

#### Security, Workload Identity & Defence in Depth (AIM203, DEV401)

- **Defence in Depth for Agentic Workloads (AIM203):** Practical patterns for securing AI agents across **agentic identity, observability, data protection, Bedrock Guardrails, and automated evaluations**.
- **Beyond IAM Roles – L400 Workload Identity (DEV401):** Eliminating long-lived access keys is only step one. Covered verifiable workload identity across EC2, ECS/Fargate, Lambda, EKS, CI/CD, cross-account access, and AI agents using **AWS STS short-lived sessions, trust policies, source identity, session policies, and ABAC**.

#### AI-Driven Development Lifecycle – AI-DLC (DVT209, IND304)

- **TCBS Transformation of SDLC (DVT209):** Techcom Securities adopted **Kiro** and **AI-DLC** across every SDLC phase, achieving a **26% reduction in development time** while shifting engineering culture from traditional sprints to AI-native delivery.

### Key Takeaways

#### Design & Security Mindset

- **Human-in-the-Loop is non-negotiable for high-impact automation:** Across Vinamilk (MAM302), IaC Drift Remediation (DEV206), and Defence in Depth (AIM203), the consistent production pattern is letting AI analyze, draft, and recommend—while keeping deterministic guardrails and human approval gates before mutating production.
- **Zero Static Credentials & Least-Privilege Identity:** Modern workloads and AI agents must rely on short-lived STS credentials, scoped trust/session policies, and strict boundary controls.

#### Technical Architecture & FinOps

- **Data-Driven S3 Tiering:** Never guess storage classes—combine S3 storage analytics/metadata with clear cost-vs-retrieval trade-offs across Standard, IA, Intelligent-Tiering, Glacier, and Deep Archive.
- **Right-Size AI Models & Guard Spend:** Apply prompt routing and near real-time cost kill switches so Bedrock workloads remain financially predictable at scale.
- **Context Is Everything for AI Agents:** MCP servers and structured knowledge graphs turn generic LLMs into reliable engineering assistants.

### Applying to Work

- **Direct alignment with my internship workshop (*S3 Data Lifecycle Advisor with Amazon Bedrock*):**
  - Reinforced our architecture of separating **analytics-backed S3 evidence** (S3 Inventory + Storage Class Analysis via Glue/Athena) from **Amazon Bedrock explanations**, gated by a **deterministic Rule Engine** and **Human-in-the-Loop approval** (zero destructive S3 permissions).
  - Applied **Least-Privilege IAM & short-lived role** principles from DEV401 directly to our `IamStack` (`SourceBucket` read-only vs. `ReportBucket` scoped writes).
  - Incorporated **Bedrock cost-control & structured output guardrails** (DEV210, AIM203) into our advisor prompt validation, throttling metrics, and CloudWatch monitoring dashboard.
- **Development Workflow:** Explored AWS MCP servers and AI-DLC practices to accelerate CDK authoring, unit/security test coverage, and documentation quality.

### Event Experience

Attending **AWS Cloud and AI Day Hanoi - Watch Party: Ho Chi Minh City** at the AWS Vietnam office was a standout milestone of my internship, giving me direct exposure to global AWS leadership alongside production case studies from leading Vietnamese enterprises. Key experiences included:

#### Learning from world-class and local practitioners
- Hearing **Dr. Werner Vogels** reflect on 20 years of AWS engineering principles provided a strong mental model for building reliable, constraint-aware systems.
- Dev chats led by **FCAJ** and Vietnamese cloud engineers (S3 Storage Classes, IaC Multi-Agents, Bedrock Cost Control, Workload Identity) made advanced concepts immediately actionable.

#### Hands-on technical relevance
- The deep-dive sessions on **S3 Storage Classes (DEV204)**, **Bedrock Cost Control (DEV210)**, and **Defence in Depth for Agentic Workloads (AIM203)** mapped directly to the exact architectural decisions we were making in our capstone workshop project.

#### Networking and community insights
- Connecting with AWS Solutions Architects, FCAJ peers, and enterprise engineers from banking, retail, and tech broadened my perspective on how organizations in Vietnam are moving from AI prototypes to governed, production-grade Agentic AI systems.

#### Some event photos

![Check-in photo at AWS Cloud and AI Day Hanoi - Watch Party: Ho Chi Minh City](/my-workshop/images/4-EventParticipated/4.1-Event1/image.png)

> Overall, AWS Cloud and AI Day Hanoi - Watch Party: Ho Chi Minh City connected big-picture cloud engineering philosophy with concrete FinOps, Security, and Agentic AI patterns that directly strengthened both my technical mindset and our internship workshop architecture.
