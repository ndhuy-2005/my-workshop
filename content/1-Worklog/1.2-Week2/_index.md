---
title: "Week 2 Worklog"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 objectives

* Distinguish IAM users, groups, policies, and roles; understand permission assignment and least privilege.
* Describe a VPC layout from CIDR, subnets, and route tables through Internet/NAT gateways.
* Recognize the role of security groups, network ACLs, VPC Resource Map, and VPC Flow Logs in network configuration and visibility.
* Understand important EC2 launch choices and how to check connectivity for the selected operating system.



### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| Monday | Study IAM users, groups, policies, and roles; make a brief comparison of each identity/permission object and how it receives permissions. Record the course example of least privilege. | 05/10/2026 | 05/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Tuesday | IAM lab: create a group/user as guided, attach a policy, check sign-in permissions, and practice role switching if supported. Record expected permissions and how to verify a change; do not save credentials. | 06/10/2026 | 06/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Wednesday | Study VPC and draw the CIDR, public/private subnets, route tables, Internet Gateway, and NAT Gateway. Mark the expected inbound/outbound traffic paths based on routes. | 07/10/2026 | 07/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thursday | VPC lab: create a VPC, subnet, Internet Gateway, route table, and security rules as documented; inspect the VPC Resource Map/Flow Logs if included. Note the configuration and connectivity checks. | 08/10/2026 | 08/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Friday | EC2 lab: select an AMI, instance type, key pair, subnet, and security group; launch Linux or Windows as guided and test its matching connection method. Record checks/errors and resource cleanup status. | 09/10/2026 | 09/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |

### Week 2 achievements

* Can distinguish users, groups, policies, and roles; describe how a group receives a policy, how to check permissions, and why access should be limited to the task.
* Has a VPC diagram showing CIDR, subnets, route tables, and gateways, and can explain how routing determines direct Internet access versus NAT egress.
* Can state the basic difference between security groups and network ACLs and explain the lab purpose of Resource Map/Flow Logs.
* Can list the EC2 launch settings to review (AMI, instance type, network, key pair, security group) and select a suitable Linux/Windows connection method.
* Can describe post-deployment checks for IAM permissions, the network path, EC2 connectivity, and resource cleanup.

