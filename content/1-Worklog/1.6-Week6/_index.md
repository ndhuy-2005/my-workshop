---
title: "Week 6 Worklog"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 objectives

* Set up an AWS CLI profile/Region and understand how to verify identity and permissions before commands.
* Practice the AWS CLI command groups demonstrated for S3, SNS, IAM, VPC, and EC2.
* Create a DynamoDB table, work with items/keys, and connect key design to access patterns.
* Understand in-memory caching and the role of ElastiCache for Valkey in an application.



### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| Monday | AWS CLI lab: install/check the version, configure a profile and Region as guided, and verify identity/permissions; do not place credentials in report files. | 02/11/2026 | 02/11/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Tuesday | Practice documented CLI commands to list/inspect S3, SNS, IAM, VPC, and EC2 resources; distinguish read-only commands from create/update/delete commands before execution. | 03/11/2026 | 03/11/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Wednesday | DynamoDB lab: create a table as guided, identify partition/sort keys if present, add/read/update items, and record query results. | 04/11/2026 | 04/11/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thursday | Analyze the DynamoDB exercise’s access patterns: which key supports each lookup and what data is stored; compare with relational tables/queries. | 05/11/2026 | 05/11/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Friday | Study ElastiCache for Valkey; note cache use cases, the application read/write flow described in the guide, and the post-lab resource deletion checklist. | 06/11/2026 | 06/11/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |

### Week 6 achievements

* Can describe selecting a CLI profile/Region, verifying identity/permissions, and distinguishing read commands from resource-changing commands.
* Has notes summarizing AWS CLI command groups for S3, SNS, IAM, VPC, and EC2 and their purposes.
* Can describe the DynamoDB table/item/key structure in the exercise and explain how an access pattern shapes data reads.
* Can compare key-based NoSQL lookups with the relational database approach covered in study.
* Can explain how a cache serves frequently accessed data to an application and identify ElastiCache cleanup checks.

