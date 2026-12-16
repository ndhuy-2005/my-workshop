---
title: "Week 10 Worklog"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 objectives

* Build the AWS Glue Data Catalog, Amazon Athena Workgroup, and all 5 SQL analytics queries to inspect S3 inventory metadata and access patterns.
* Implement the 4 data-ingestion Lambda functions and AWS service adapters (`s3.py`, `athena.py`, `glue.py`) with safe error and freshness handling.
* Develop the deterministic Rule Engine, Policy Gate, and Lifecycle Merge/Diff engine in Python so all safety decisions remain independent of AI.
* Verify all rule edge cases with a `pytest` unit test suite (≥ 10 test cases) and write bilingual Lab Guide Part 1 (S3 Inventory/SCA, Glue & Athena).

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| Monday | Implement `infrastructure/analytics_stack.py` (Glue Database `s3_lifecycle_advisor`, External Tables `object_inventory_csv` & `object_inventory_parquet`, Athena Workgroup with encrypted Output Location); complete all 5 SQL queries in `sql/` (`create_inventory_table.sql`, `storage_by_class.sql`, `old_objects.sql`, `noncurrent_versions.sql`, `access_summary.sql`), execute on Athena with fixture data, and capture Console screenshots. | 30/11/2026 | 30/11/2026 | [Amazon Athena & AWS Glue Integration](https://docs.aws.amazon.com/athena/latest/ug/glue-athena.html) |
| Tuesday | Implement AWS adapters (`src/lifecycle_advisor/adapters/`: `s3.py`, `athena.py`, `glue.py`) and 4 ingestion Lambda handlers (`validate_input.py` against `scan-input.json` & `ALLOWED_BUCKETS`, `check_freshness.py` tagging `FRESH` ≤ 48h / `STALE` > 48h, `read_lifecycle_config.py` safely handling `NoSuchLifecycleConfiguration`, `run_athena_queries.py` with bounded polling/timeout). | 01/12/2026 | 01/12/2026 | [AWS Lambda Developer Guide (Python)](https://docs.aws.amazon.com/lambda/latest/dg/lambda-python.html) |
| Wednesday | Build immutable domain models (`models.py`: `ObjectGroup`, `Recommendation` with `frozen=True`; `enums.py`: `RecommendationType`) and the deterministic Rule Engine (`decision_policy.py`, `storage_class_policy.py`, `retention_policy.py`, `object_lock_policy.py`, `redaction.py`) enforcing the 128 KiB threshold, age vs. access evidence separation, 30/90/180-day minimum durations, Object Lock/Legal Hold escalation, and governance checks. | 02/12/2026 | 02/12/2026 | [Amazon S3 Storage Classes & Transitions](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-transition-general-considerations.html) |
| Thursday | Implement `lifecycle_merge.py` (existing rule reader, duplicate `ID` detection, filter overlap & transition-day conflict detection such as Standard-IA 30d vs. Glacier 10d, unified diff generation without overwriting existing rules) and 2 policy Lambda handlers (`normalize_evidence.py` with sensitive data redaction and `evaluate_rules.py`). | 03/12/2026 | 03/12/2026 | [Amazon S3 Lifecycle Configuration Elements](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intro-lifecycle-rules.html) |
| Friday | Write and run `tests/unit/` via `pytest` covering ≥ 10 test cases (<128 KiB objects, age <30d, missing access evidence, high access, Object Lock/Legal Hold, missing lifecycle, duplicate rule ID, transition conflict, noncurrent versions, stale inventory); draft bilingual (`vi`/`en`) Step-by-step Lab Guide Part 1 (S3 Inventory/SCA, Glue Data Catalog & Athena Queries). | 04/12/2026 | 04/12/2026 | [Pytest Documentation](https://docs.pytest.org/en/stable/) |

### Week 10 achievements

* All 5 SQL queries executed successfully on Amazon Athena against Parquet/CSV fixture data with verified Console screenshots.
* All 4 ingestion Lambdas (`validate_input`, `check_freshness`, `read_lifecycle_config`, `run_athena_queries`) verified on AWS, cleanly handling buckets without lifecycle configs and `STALE` inventory states.
* Deterministic Rule Engine and Lifecycle Merge/Diff engine completed; `normalize_evidence.py` output validates cleanly against `schemas/evidence-bundle.json`.
* `pytest tests/unit -q` passed 100% across all ≥ 10 test cases (including Valid Standard-IA, Small object <128 KiB, Object Lock Escalation, and Lifecycle Conflict).
* Completed bilingual (`vi`/`en`) Lab Guide Part 1 with CLI commands, SQL syntax highlighting, and annotated AWS Console screenshots.
