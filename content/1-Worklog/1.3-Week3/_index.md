---
title: "Week 3 Worklog"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 objectives

* Explain instance profiles and the temporary permissions EC2 uses to access S3.
* Recognize the role of CloudShell/Cloud9 when using AWS CLI as described by the course.
* Create and inspect an S3 static website; understand the relationship between buckets, objects, access, and hosting settings.
* Learn the verification, versioning/object movement, and cleanup steps for the labs.



### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| Monday | Study instance profiles and IAM roles for EC2; diagram the flow of temporary credentials from an instance to an AWS service and compare it with long-lived access keys. | 12/10/2026 | 12/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Tuesday | EC2–S3 lab: prepare resources as guided, attach the role/instance profile, test permitted S3 actions and a denied action, and record cleanup steps. | 13/10/2026 | 13/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Wednesday | Review Cloud9/CloudShell; open the browser environment, check the session and Region, and verify AWS CLI access with documented read-only operations. | 14/10/2026 | 14/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thursday | S3 lab: create the required bucket, upload sample content, enable static website hosting, and review block-public-access/object permissions before checking the endpoint. | 15/10/2026 | 15/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Friday | Test the website and access settings as guided; review versioning, object movement/replication, CloudFront as an option, and the steps to remove the bucket/objects after the lab. | 16/10/2026 | 16/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |

### Week 3 achievements

* Can explain how an IAM role/instance profile supplies temporary credentials instead of storing long-lived keys, and identify the S3 permissions needed for an operation.
* Can describe the EC2–S3 lab sequence: attach a role, check permitted/denied S3 actions, and clean up resources.
* Can outline how to open CloudShell/Cloud9, select a Region, and inspect the CLI environment without recording secrets.
* Can prepare an S3 static-site checklist covering the bucket, objects, hosting endpoint, and access/block-public-access settings to review.
* Can explain the purpose of versioning, object movement/replication, and the CloudFront option; summarize the sample website verification steps.

