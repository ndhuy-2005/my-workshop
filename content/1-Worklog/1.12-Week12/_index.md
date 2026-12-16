---
title: "Week 12 Worklog"
date: 2024-01-01
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 objectives

* Finalize the bilingual Proposal (Implementation Timeline, AWS Pricing Calculator Cost Estimation, Risk & Mitigation) and complete Lab Guide Part 3 (Amazon Bedrock, Step Functions & SNS).
* Prepare resource clean-up scripts and assemble the complete 7-section bilingual Workshop in `fcj-workshop-template`.
* Author `docs/demo-runbook.md` and record a complete 6-scenario Demo Video verifying safe human-in-the-loop operations.
* Compile the 5-section FCAJ Submission `.md` summary (aligned with the draw.io `.xml` diagram), complete all personal FCAJ Portal requirements, and submit all deliverables on schedule.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| Monday | Complete bilingual (`vi`/`en`) Proposal Sections 5–7 (Implementation Timeline, realistic AWS Pricing Calculator Cost Estimation with optimization strategies, Risk & Mitigation covering human-in-the-loop, prompt injection, stale inventory, and lifecycle conflict); draft bilingual Lab Guide Part 3 (Amazon Bedrock Integration, Step Functions Orchestration & SNS Notifications). | 14/12/2026 | 14/12/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| Tuesday | Write resource Clean-up guide and scripts (deleting S3 objects/versions/buckets, Athena/Glue tables, Lambda, Step Functions, SNS, CloudWatch Logs, KMS schedule deletion); assemble the full bilingual Workshop (`vi`/`en`) in `fcj-workshop-template` with all 7 required sections (Overview & Prerequisites, Architecture & Data Flow, Lab Guides 1–3, Testing & Validation, AWS Console Screenshots, Cost Estimation & Optimization, Clean-up) and integrate the Proposal. | 15/12/2026 | 15/12/2026 | [AWS CloudFormation / CDK Stack Cleanup](https://docs.aws.amazon.com/cdk/v2/guide/cli.html#cli-destroy) |
| Wednesday | Author `docs/demo-runbook.md` and record the Demo Video showcasing all 6 verification scenarios: (1) Valid `STANDARD_IA` candidate, (2) Small object 4 KiB (`NEEDS_EVIDENCE`/`REJECT`), (3) Object Lock/Legal Hold (`ESCALATE`), (4) Lifecycle conflict (30d IA vs. 10d Glacier), (5) Stale inventory >48h (`ReportStale`), and (6) SNS email delivery confirming zero production mutation calls. | 16/12/2026 | 16/12/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thursday | Compile the 5-section technical summary `.md` for FCAJ Submission (`Problem Statement`, `Proposed Solution`, `End-to-End Workflow`, `Additional`, `Cost`; ≤ 2 MB, no embedded images, 100% consistent with the draw.io `.xml` architecture); conduct full QA of the hosted bilingual Workshop site (TOC, syntax highlighting, captioned screenshots, removing all placeholders/account IDs/credentials). | 17/12/2026 | 17/12/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Friday | Finalize personal FCAJ Portal deliverables (Week 1–12 Worklog review, ≥ 3 Events with check-in photos, 8-criteria Self-Evaluation, bilingual Sharing & Feedback), deploy and verify the hosted Workshop website link on FCAJ Portal, complete the FCAJ Submission upload (`.md` + `.xml` with verified group and member details), and confirm submission status in Submission History. | 18/12/2026 | 18/12/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |

### Week 12 achievements

* Completed the 7-section bilingual Proposal (with AWS Pricing Calculator cost breakdown synchronized with the Workshop) and bilingual Lab Guide Part 3.
* Hosted a clean, fully formatted bilingual (`vi`/`en`) Workshop website from `fcj-workshop-template` including all 7 required sections, annotated AWS Console screenshots, Clean-up guide/scripts, and working 6-scenario Demo Video.
* Verified the FCAJ Submission `.md` summary (5 required sections, ≤ 2 MB, no embedded images, 100% aligned with the `.xml` architecture diagram) and confirmed successful upload in Submission History.
* Completed and verified all personal FCAJ Portal checklist items (Worklog Week 1–12, Events, 8-criteria Self-Evaluation, bilingual Sharing & Feedback, and live Workshop URL) ahead of the deadline.
