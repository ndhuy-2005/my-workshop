---
title: "Week 9 Worklog"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 objectives

* Initialize the **S3 Data Lifecycle Advisor with Amazon Bedrock** project repository and standardize JSON data contracts (`schemas/*.json`) across all pipeline stages.
* Provision secure, least-privilege core AWS storage and IAM infrastructure using AWS CDK Python (`StorageStack` and `IamStack`) along with S3 Inventory and Storage Class Analysis configurations.
* Design the official AWS Architecture diagram on draw.io (4 security/data boundaries) and prepare realistic sample objects and `fixtures/` datasets for immediate testing.
* Draft the foundational sections (Sections 1–4) of the bilingual project Proposal, including the 5 AWS Well-Architected Framework pillars.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| Monday | Initialize the `s3-data-lifecycle-advisor` repository structure (`src/`, `schemas/`, `workflows/`, `infrastructure/`, `sql/`, `lifecycle/`, `fixtures/`, `tests/`, `docs/`); author and validate the 4 JSON Schemas (`scan-input.json`, `evidence-bundle.json`, `advisor-output.json`, `recommendation.json`) using `python -m json.tool`. | 23/11/2026 | 23/11/2026 | [JSON Schema Specification](https://json-schema.org/specification) |
| Tuesday | Implement `infrastructure/app.py` and `infrastructure/storage_stack.py` (AWS CDK Python) to create 4 isolated S3 buckets (`SourceBucket`, `InventoryBucket`, `QueryResultsBucket`, `ReportBucket`) with Versioning, Block Public Access (All), Default Encryption (SSE-S3/SSE-KMS), `enforce_ssl=True`, scoped bucket policies (`aws:SourceAccount`, `aws:SourceArn`), and report cleanup lifecycle rules. | 24/11/2026 | 24/11/2026 | [AWS CDK S3 Construct Library](https://docs.aws.amazon.com/cdk/api/v2/python/aws_cdk.aws_s3.html) |
| Wednesday | Implement `infrastructure/iam_stack.py` enforcing Least Privilege (read-only Lifecycle/Inventory/Athena roles, Bedrock Advisor & Report writer role, explicitly excluding destructive S3 actions like `s3:DeleteObject` and `s3:PutBucketLifecycleConfiguration`); configure S3 Inventory (`Daily`/`Parquet`) and Storage Class Analysis; deploy `StorageStack` and `IamStack` to AWS and capture Console verification screenshots. | 25/11/2026 | 25/11/2026 | [Amazon S3 Inventory & Storage Class Analysis](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-inventory.html) |
| Thursday | Draw the AWS Architecture diagram on draw.io using the latest AWS icon package covering 4 boundaries (Source data, Analytics data, AI, Human approval), export to `.xml` (≤ 5 MB) and PNG; upload demo objects (`reports/old/report-001.parquet`, `report-002.parquet`, `tmp/test-001.json`, `logs/old/app.log`, `archive/compliance.zip` with noncurrent versions) to `SourceBucket`. | 26/11/2026 | 26/11/2026 | [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/) |
| Friday | Build and upload `fixtures/` to `InventoryBucket` (`inventory.csv`, `inventory.parquet` covering >128 KiB old objects, <128 KiB small objects, Object Lock `COMPLIANCE` / Legal Hold `ON`, noncurrent versions; `storage-class-analysis.csv`; `lifecycle-existing.json`; `lifecycle-conflict.json`); draft bilingual Proposal Sections 1–4 (Overview, Scope, Problem Statement, Architecture & 5 AWS Well-Architected Pillars). | 27/11/2026 | 27/11/2026 | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) |

### Week 9 achievements

* Repository initialized cleanly with all 4 JSON Schemas validated and ready as data contracts for downstream Lambda and workflow modules.
* `StorageStack` and `IamStack` passed `cdk synth` and deployed successfully on AWS with verified Encryption, Block Public Access, and Least Privilege IAM policies (zero destructive permissions).
* Completed the draw.io AWS Architecture diagram (`.xml` ≤ 5 MB and PNG) aligned 100% with the deployed resources.
* Uploaded demo objects and complete `fixtures/` covering all 4 evaluation edge cases to enable immediate Athena and Rule Engine testing without waiting 48 hours for S3 Inventory or 30 days for Storage Class Analysis.
* Completed draft of Proposal Sections 1–4 clearly separating S3 Inventory metadata from Storage Class Analysis access evidence.
