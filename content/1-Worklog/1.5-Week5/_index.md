---
title: "Week 5 Worklog"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 objectives

* Describe how launch templates, target groups, load balancers, and Auto Scaling work together to deploy/scale EC2.
* Distinguish the scaling approaches in the course and identify what to monitor when adjusting capacity.
* Practice reading metrics/logs, querying Logs Insights, and creating alarms/dashboards with SNS notifications.
* Understand Route 53 Resolver endpoints and forwarding rules for hybrid DNS resolution.



### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| Monday | EC2 scaling lab: prepare the application/network, create a launch template and target group, and connect a load balancer; note how health checks relate to traffic targets. | 26/10/2026 | 26/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Tuesday | Configure an Auto Scaling group as guided; review min/desired/max capacity and the manual, scheduled, dynamic, or predictive scaling scenarios in the material. | 27/10/2026 | 27/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Wednesday | CloudWatch lab: locate metrics/logs, try Logs Insights or metric filters, and configure an alarm, SNS notification, and dashboard; record the trigger condition. | 28/10/2026 | 28/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thursday | Study Route 53 Resolver inbound/outbound endpoints and forwarding rules; diagram DNS queries between AWS and an external network in the hybrid example. | 29/10/2026 | 29/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Friday | Trace the sample DNS flow and note test/cleanup points; summarize how metrics/alarms can show application status before considering scaling. | 30/10/2026 | 30/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |

### Week 5 achievements

* Can diagram requests through a load balancer to a target group/EC2 and explain launch templates, health checks, and the Auto Scaling group.
* Can compare min/desired/max capacity and the scaling approaches in the material, and identify signals to evaluate a scenario.
* Can identify metric/log sources, queries/filters, alarms, SNS, and dashboards, and describe the observe → alert → investigate sequence.
* Can diagram a DNS query path and distinguish inbound/outbound endpoint roles from forwarding rules in a hybrid case.
* Summarizes scaling and alarm checks, monitoring signals, and resource cleanup.

