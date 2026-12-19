---
title: "Event 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Summary Report: “The Software Factory: What It Means for the Next Generation”

* **Date & Time:** 09:00 – 12:00, Saturday, December 19, 2026
* **Location:** 26th Floor, Bitexco Financial Tower, 2 Hai Trieu Street, Ben Nghe Ward, District 1, Ho Chi Minh City
* **Organizers:** AWS First Cloud AI Journey (FCAJ) & DurrowJones *(Hosted by Dương Phúc Khang & Thien Lu)*
* **Role:** Attendee
* **Scale:** 118 attendees

### Event Objectives

- Explore how AI-assisted and agentic workflows are transforming software development from individual manual coding into a structured **"Software Factory"** model.
- Examine the internal mechanics of modern AI software production: agent orchestration, context management, automated verification, deployment controls, and human oversight.
- Analyze the possibilities and real-world boundaries of autonomous software production (**"The Dark Factory"**), including trade-offs in quality, maintainability, and technical debt.
- Equip the next generation of software engineers with **systems thinking**, **engineering judgement**, and **technical accountability** in an AI-native industry.

### Speakers & Hosts

- **Anurag (Anu)** – CEO, DurrowJones *(Speaker)*
- **Nguyen Hoai Nhan** – AI Engineering Lead, DurrowJones *(Speaker)*
- **Dương Phúc Khang** & **Thien Lu** – AWS First Cloud AI Journey *(Hosts)*

### Key Highlights

#### Session 01 — Beyond Traditional Software Development

- Traced the evolution from manual individual coding to **AI-assisted** and **agentic software development**.
- Highlighted the shift from isolated developer tasks toward end-to-end **AI-driven engineering workflows** spanning specification, code generation, testing, and deployment.
- Discussed how AI is reshaping software engineering roles rather than simply replacing keystrokes.

#### Session 02 — Inside the Software Factory

- Unpacked the core building blocks of a modern Software Factory: **AI agents**, **multi-step orchestration**, and disciplined **context management**.
- Emphasized **verification pipelines**, **deployment controls**, and tight **feedback loops** so generated artifacts meet production standards before release.
- Highlighted why **human oversight** remains an essential control layer inside automated software production.

#### Session 03 — The Dark Factory: Possibilities and Limitations

- Explored the vision of **autonomous software production** ("The Dark Factory")—where repetitive build, test, and remediation loops run with minimal manual intervention.
- Examined critical trade-offs between **autonomy, software quality, and long-term maintainability**.
- Clarified where automation excels (standardized templates, repetitive validation, structured workflows) and where it breaks down (ambiguous business requirements, complex cross-system edge cases, silent architectural drift).

#### Session 04 — The Next Generation of Software Engineers

- Encouraged young engineers to cultivate **systems thinking** beyond syntax and line-by-line coding.
- Stressed sharpening **engineering judgement** to evaluate, challenge, and validate AI-generated designs and code.
- Reinforced **system ownership and technical accountability**: even when an AI agent writes the code, the engineer remains accountable for security, reliability, and production outcomes.

#### Session 05 — Industry Perspectives: Reality Beyond the Hype

- Shared grounded, contrasting industry perspectives on AI-driven development—separating real enterprise outcomes from marketing hype.
- Examined practical **architectural challenges** and the risk of accelerating **technical debt** if AI output is merged without strict architectural guardrails.
- Reframed the future of human expertise: deep domain understanding, architecture design, security governance, and operational accountability grow *more* valuable in the AI era.

### Key Takeaways

#### Systems Thinking & Engineering Accountability

- **Code generation is no longer the bottleneck—verification and judgement are:** Automated tests, schemas, deployment gates, and human review determine whether AI speeds up delivery or merely accelerates technical debt.
- **Own the system, not just the prompt:** Engineers must understand the underlying architecture, failure modes, and trade-offs of every component shipped to production.

#### Designing Practical Agentic Workflows

- **Context & Guardrails Beat Blind Autonomy:** Just like in the Software Factory model, reliable AI systems depend on structured context, deterministic verification loops, and clear human approval boundaries.

### Applying to Work

- **Direct validation of our internship workshop (*S3 Data Lifecycle Advisor with Amazon Bedrock*):**
  - The principles from *Session 02 (Inside the Software Factory)* and *Session 03 (The Dark Factory)* mirror our exact architecture: letting **Amazon Bedrock** generate explanations and rankings inside a structured workflow (**AWS Step Functions**), while relying on **deterministic Rule Engine policies**, **JSON Schema validation**, **CodeBuild automated test gates (`buildspec.yml`)**, and **Human-in-the-Loop SNS approval** to prevent unsafe autonomous mutations.
- **Career Direction:** Guided my post-internship focus toward strengthening **systems thinking, cloud architecture judgment, and security governance** rather than relying solely on AI code generation tools.

### Event Experience

Attending **“The Software Factory: What It Means for the Next Generation”** co-hosted by **AWS FCAJ & DurrowJones** at Bitexco Financial Tower was a fitting capstone to my internship:

#### Grounded perspective beyond AI hype
- Hearing directly from **Anurag (CEO, DurrowJones)** and **Nguyen Hoai Nhan (AI Engineering Lead, DurrowJones)** gave a candid, realistic view of where autonomous AI engineering actually works in production and where human expertise remains irreplaceable.

#### Connecting architecture, automation, and career growth
- The progression across all five sessions—from *Inside the Software Factory* to *The Next Generation of Software Engineers*—tied together everything I learned over 12 weeks at FCAJ about IaC, automated testing, guardrails, and responsible AI engineering.

#### Some event photos

![Check-in photo at The Software Factory: What It Means for the Next Generation](/my-workshop/images/4-EventParticipated/4.3-Event3/image.jpg)

> Overall, **The Software Factory: What It Means for the Next Generation** gave me a clear, realistic mindset for entering the software industry: embrace AI-driven workflows and automation, while anchoring every system in strong architecture, automated verification, and human accountability.
