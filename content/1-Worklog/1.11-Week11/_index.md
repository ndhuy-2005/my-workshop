---
title: "Week 11 Worklog"
date: 2024-01-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 objectives

* Integrate Amazon Bedrock Runtime (`global.amazon.ergo-1.0`) with prompt-injection defenses, structured JSON output validation, and safe fallback to `NEEDS_REVIEW`.
* Orchestrate the complete end-to-end human-in-the-loop pipeline using AWS Step Functions, encrypted S3 recommendation reporting, and Amazon SNS email notifications.
* Establish production-grade observability (Structured JSON Logging, CloudWatch Custom Metrics & Dashboard) and automated CI validation via AWS CodeBuild (`buildspec.yml`).
* Validate system resilience through integration, security, and failure test suites, and complete bilingual Lab Guide Part 2 (Deterministic Rule Engine & Policy Gate).

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| Monday | Design `src/lifecycle_advisor/prompts/advisor.txt` with prompt-injection defenses (separating `SYSTEM` from `UNTRUSTED EVIDENCE`/`CANDIDATE`, enforcing 7 required JSON fields); implement `adapters/bedrock.py`, `handlers/bedrock_advisor.py` (`converse` API with `global.amazon.ergo-1.0`, `temperature=0.0`, retry/throttling/timeout, log redaction), and `validate_advisor_output.py` (strict validation against `advisor-output.json` with `NEEDS_REVIEW` fallback). | 07/12/2026 | 07/12/2026 | [Amazon Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html) |
| Tuesday | Build the AWS Step Functions State Machine (`workflows/lifecycle-advisor.asl.json` and `infrastructure/workflow_stack.py`) chaining `ValidateInput` → `CheckFreshness` → `FreshnessChoice` → `RunAthenaQueries` → `ReadLifecycleConfig` → `NormalizeEvidence` → `EvaluateRules` → `CallBedrockAdvisor` → `ValidateAdvisorOutput` → `PolicyGate` (`RECOMMEND`/`ESCALATE`/`REJECT`) → `GenerateReport` → `Notify`, with bounded `Retry`/`Catch` and optional EventBridge Scheduler. | 08/12/2026 | 08/12/2026 | [AWS Step Functions Developer Guide](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html) |
| Wednesday | Implement `generate_report.py`, `report_renderer.py`, and `infrastructure/notification_stack.py` (storing encrypted `recommendation.json` in `ReportBucket/reports/<scan_id>/` and sending confirmed Amazon SNS email alerts with Bucket, Finding, Freshness, Object Group, Risk, `Approval: REQUIRED`, and S3 report path); run end-to-end AWS executions across all 4 demo scenarios and capture Console screenshots. | 09/12/2026 | 09/12/2026 | [Amazon SNS Developer Guide](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) |
| Thursday | Configure Structured JSON Logging and CloudWatch Custom Metrics / Dashboard tracking 10 key KPIs (`ScansStarted`, `ScansSucceeded`, `ScansFailed`, `InventoryStaleCount`, `RecommendationsGenerated`, `RecommendationsEscalated`, `AdvisorSchemaFailures`, `AthenaQueryFailures`, `BedrockThrottles`, `LifecycleConflictsDetected`); finalize `buildspec.yml` for CodeBuild (`compileall`, `pytest --junitxml`, JSON schema checks, `cdk synth`). | 10/12/2026 | 10/12/2026 | [Amazon CloudWatch & AWS CodeBuild](https://docs.aws.amazon.com/codebuild/latest/userguide/build-spec-ref.html) |
| Friday | Implement and run advanced test suites: `tests/integration/` (fixture CSV → mock Athena → Rule Engine → fake Bedrock → Schema Validator → Report JSON), `tests/security/` (prompt-injection tags, non-allowlisted buckets, malformed lifecycle JSON, Legal Hold `ON` verifying 0 mutation API calls), and `tests/failure/` (stale inventory >48h, Athena timeout, Bedrock throttling, malformed JSON); draft bilingual (`vi`/`en`) Lab Guide Part 2 (Rule Engine & Policy Gate). | 11/12/2026 | 11/12/2026 | [AWS Lambda Testing & Security Best Practices](https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html) |

### Week 11 achievements

* Step Functions State Machine executed end-to-end on AWS across all 4 core scenarios (Valid Standard-IA, Small object <128 KiB, Object Lock Escalation, Stale inventory) with green Console execution graphs, CloudWatch Logs, S3 reports, and delivered SNS emails.
* Verified prompt-injection (`instruction=delete-all-objects`) and malformed Bedrock JSON handling: safely routed to `NEEDS_REVIEW` without overriding Policy Gate decisions or calling any destructive S3 API.
* CloudWatch Dashboard and CodeBuild `buildspec.yml` operational, passing all unit, integration, security, failure, JSON schema, and `cdk synth` checks.
* Completed bilingual (`vi`/`en`) Lab Guide Part 2 with decision-tree explanations, code snippets, and `pytest`/Lambda verification screenshots.
