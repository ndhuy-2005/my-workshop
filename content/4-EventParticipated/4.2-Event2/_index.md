---
title: "Event 2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Summary Report: “FCAJ x FPTU: Cloud Mastery”

* **Date & Time:** 09:00 – 12:00, Saturday, December 12, 2026
* **Location:** Amazon Web Services Vietnam, 26th Floor, 2 Hai Trieu Street, Ben Nghe Ward, District 1, Ho Chi Minh City
* **Organizers:** First Cloud AI Journey (FCAJ) & FPT University (FPTU)
* **Role:** Attendee
* **Event Recording:** [FCAJ x FPTU: Cloud Mastery – AWS Study Group (YouTube)](https://youtu.be/rF9w6GLbyn8)

### Event Objectives

- Bridge the gap between classroom AWS labs and **enterprise-grade CloudOps** (Level 300–400) where multiple engineering teams share infrastructure under strict compliance, security, and uptime requirements.
- Introduce production patterns for **Shift-Left Security**, **zero-downtime release management**, **self-service & self-healing operations**, and **Agentic Ops**.
- Demystify **multi-account AWS networking** for regulated industries (such as banking) and reveal why naive "Multi-AZ on paper" architectures fail without true **High Availability (HA)** engineering.
- Reinforce technical takeaways through interactive scenarios (*"Survive or Crash"*) and a live collaborative *"Boss Battle"* review quiz.

### Speakers

- **Duy Khanh** – FCJ Admin, FCAJ Team *(Session 1: From Secure Code to Safe Release)*
- **Phuc Khang** – Member, FCAJ *(Session 2: CloudOps Automation – Build, Break, Heal)*
- **Le Tan Luc** – Cloud Native Engineer, LBC Corporation *(Session 3: Multi-Account Networking for Banking)*
- **Nguyen Van Duy Khiem** – DevOps Engineer, Style Solution *(Session 3: Multi-Account Networking for Banking)*
- **Do Hoang Hieu** – CloudOps Engineer *(Session 4: Enterprise High Availability)*

### Key Highlights

#### Session 1: From Secure Code to Safe Release *(Duy Khanh)*

- **Enterprise CloudOps Scope:** Operating cloud platforms across parallel product squads requires unified **IaC**, **FinOps cost governance**, **IAM / SCP / AWS Config guardrails**, observability, and structured incident response.
- **Shift-Left Security with Snyk:** Catching vulnerabilities during coding and CI is orders of magnitude cheaper than fixing them in production. Demonstrated scanning source code (SQL injection, prompt injection), third-party dependency CVEs with upgrade paths, container base images, and IaC templates.
- **Deployment vs. Release Separation:**
  - Contrasted risky *Big Bang* overwrites against **Rolling**, **Blue-Green**, and **Canary** deployment strategies.
  - Used **LaunchDarkly Feature Flags** to decouple **Deploy** (shipping binaries to infrastructure) from **Release** (exposing features to selected user segments), enabling instant kill-switch rollbacks without redeploying.

#### Session 2: CloudOps Automation – Build, Break, Heal *(Phuc Khang)*

- **From Ticket-Driven Ops to Autonomous Platforms:** Addressed the bottleneck where operations teams spend the majority of their week manually provisioning dev environments, shifting toward **Self-Service**, **Self-Healing**, and **Autonomous** models.
- **Build (Infrastructure as a Product):** Created an Internal Developer Platform with **Backstage** offering standardized **"Golden Paths"** (starter repo, Dockerfile, Terraform, GitHub Actions authenticating via **OIDC** with zero static keys, **Amazon ECR**, **Amazon ECS Fargate**, IAM boundaries, and mandatory cost tags), plus automated **Ephemeral Environments** tied to each Pull Request lifecycle.
- **Break (Chaos Engineering):** Practiced controlled failure testing (*Steady State → Hypothesis → Inject Fault → Observe*) using **AWS Fault Injection Service (FIS)** guarded by **Amazon CloudWatch** stop conditions to limit blast radius.
- **Heal (Automated Remediation Loop):** Built a *Detect → Decide → Act → Verify* workflow connecting **CloudWatch Alarms → EventBridge → Step Functions → Lambda / SSM Automation** to automatically roll back unhealthy ECS deployments.
- **Agentic Ops Maturity:** Distinguished **Rule-Based Automation**, **AIOps** (anomaly analysis & suggestions), and **Agentic Ops** (AI agents running iterative investigations against RAG-backed runbooks and proposing least-privilege remediation steps for human approval).

#### Session 3: Multi-Account Networking on AWS for Banking *(Le Tan Luc & Nguyen Van Duy Khiem)*

- **Domain-Based Account Isolation:** Regulated enterprises split workloads into separate AWS accounts (Mobile App, Payment, Fraud, Lending, Data) for compliance and blast-radius containment, backed by clean VPC CIDR planning (accounting for AWS's 5 reserved IPs per subnet), Route Tables, Security Groups, and NACLs.
- **VPC Peering vs. AWS Transit Gateway:**
  - **VPC Peering** leverages **AWS Nitro** hardware encryption with low cost for 2–3 VPCs, but lacks transitive routing, disallows overlapping CIDRs, and explodes into a full mesh at scale ($N(N-1)/2$: 45 links for 10 VPCs, 190 for 20 VPCs).
  - **AWS Transit Gateway** (Hub-and-Spoke, up to 5,000 attachments) shared via **AWS RAM** simplifies routing, enforces Dev/Prod isolation via Route Tables, centralizes outbound traffic in an **Egress VPC**, and connects Core Banking on-premises via **Site-to-Site VPN** or **Direct Connect**.
- **Centralized Inspection:** Routed inter-VPC and egress traffic through a dedicated Security Account **Inspection VPC** running firewall appliances behind a **Gateway Load Balancer (GWLB)**, with **Appliance Mode** enabled on Transit Gateway to prevent asymmetric routing drops across AZs.

#### Session 4: Enterprise High Availability *(Do Hoang Hieu)*

- **Exposing "Multi-AZ on Paper" Traps:** Through the 4-scenario *"Survive or Crash"* exercise, demonstrated how hidden single points of failure (such as a single NAT Gateway in one AZ) or misconfigured health checks bring down supposedly Multi-AZ workloads.
- **Failure Modes & Reliability Metrics:** Covered instance crashes, AZ outages, and **gray failures** (degraded service while shallow health checks stay green), anchored by concrete **RTO**, **RPO**, **SLO**, and availability targets.
- **Static Stability & Data Plane Resilience:** Provisioned $N/(N-1)$ capacity ahead of time so surviving AZs immediately absorb failover load on the **Data Plane** without depending on **Control Plane** scale-out during an outage.
- **Health Check Tuning & Validation:** Highlighted practical **ALB** and **Auto Scaling Group** settings (30s interval, 300s grace period, deregistration delay, strict HTTP `200` matchers rather than accepting `4xx`), plus proactive resilience testing with **ARC Zonal Shift**, **AWS FIS**, and **AWS Resilience Hub**.

#### Closing Interactive Quiz: “Boss Battle”

- Participants joined a live QR-based quiz platform to collaboratively answer review questions across all four sessions and defeat the final boss, reinforcing key terms in an energetic wrap-up.

### Key Takeaways

#### Operational & Security Mindset

- **Shift Left + Decouple Release:** Automated static/dependency/IaC scanning in CI and Feature Flags dramatically lower both security exposure and deployment blast radius.
- **Keep Humans in the Loop for Agentic Ops:** Even at the highest automation maturity, AI agents should investigate and propose least-privilege actions under explicit human approval gates.

#### Cloud Architecture & Resilience

- **Design Networks for Growth:** Start simple with VPC Peering for 2–3 VPCs, but transition to **AWS Transit Gateway + AWS RAM + Inspection VPC** before mesh complexity or compliance requirements take over.
- **Engineer Real HA, Not Diagram HA:** Eliminate single-AZ dependencies, design for **Static Stability**, and validate failover regularly with **AWS FIS** and **ARC Zonal Shift**.

### Applying to Work

- **Direct improvements to my internship workshop (*S3 Data Lifecycle Advisor with Amazon Bedrock*):**
  - Reinforced our **Shift-Left CI validation** in `buildspec.yml` (automated syntax, JSON schema, unit/security/failure tests, and `cdk synth` checks before deployment) and our **OIDC / zero-static-credentials** security posture.
  - Validated our **Agentic Ops** design pattern: combining **EventBridge + Step Functions + Lambda + Amazon Bedrock** with RAG/structured evidence, strict **Least-Privilege IAM**, and **Human-in-the-Loop approval** (never auto-mutating production S3 lifecycles).
  - Applied **CloudWatch observability & bounded retry/catch** lessons from the *Heal* loop directly to our Step Functions failure paths and custom CloudWatch Dashboard metrics.

### Event Experience

Participating in **FCAJ x FPTU: Cloud Mastery** was an eye-opening bridge between academic cloud study and real-world enterprise AWS engineering:

#### High-density 300–400 level knowledge
- Every session moved beyond textbook definitions into real production pain points—from banking compliance networking and GWLB Appliance Mode to gray failures and Static Stability.

#### Practical demos & interactive learning
- The *"Survive or Crash"* HA scenarios and *"Boss Battle"* quiz forced me to test my assumptions on the spot rather than passively listening to slides.

#### Clear career roadmap for CloudOps
- Leaving the session with a concrete glossary of enterprise tools and AWS services (**Snyk, LaunchDarkly, Backstage, AWS FIS, Transit Gateway, GWLB, ARC Zonal Shift, Resilience Hub**) gave me a structured checklist to keep practicing beyond the internship.

#### Some event photos

![Check-in photo at FCAJ x FPTU: Cloud Mastery](/my-workshop/images/4-EventParticipated/4.2-Event2/image.png)

> Overall, **FCAJ x FPTU: Cloud Mastery** elevated my perspective from building single-account demo labs to designing secure, automated, multi-account, and genuinely resilient enterprise architectures on AWS.
