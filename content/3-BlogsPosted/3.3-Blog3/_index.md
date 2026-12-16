---
title: "Blog 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# AWS SERVERLESS ARCHITECTURE: BUILDING A WEB APPLICATION WITH AWS LAMBDA, API GATEWAY, AND DYNAMODB

> **Original Post:** [AWS Study Group – Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2370336720397953/)

### Introduction

In web application development, building and operating a backend often involves server provisioning, environment configuration, deployments, and scaling resources as traffic grows. For workloads with unpredictable traffic, keeping servers running 24/7 can waste both compute resources and operational budget.

To address this, AWS provides the **Serverless Architecture** model—allowing developers to build and run applications without directly managing physical or virtual servers. In this article, we walk through combining **Amazon API Gateway**, **AWS Lambda**, and **Amazon DynamoDB** to build a simple Task Management REST API.

![AWS Serverless Architecture Diagram](/my-workshop/images/3-BlogsPosted/serverless-api-gateway-lambda-dynamodb.jpg)

---

### 1. What Is Serverless Architecture?

Serverless Architecture is a cloud execution model where the cloud provider manages most of the underlying server infrastructure, including resource provisioning, patching, and scaling. This does not mean there are no servers—rather, developers do not need to manage the operating system, server configuration, or keep an application server running continuously.

| Aspect | Traditional Architecture | Serverless Architecture |
| :--- | :--- | :--- |
| **Infrastructure** | Deploy on EC2 or equivalent servers | AWS manages the underlying execution layer |
| **Maintenance** | Manage OS, security patches, and runtime config | Code runs on demand when triggered by events/requests |
| **Scaling** | Must capacity-plan and configure scaling | Automatically scales with demand |
| **Billing** | Pays for running instances even when idle | Pay-per-use based on requests and execution time |

Serverless fits especially well for variable-traffic apps, backend APIs, event-driven pipelines, and rapid prototyping.

---

### 2. Three Core AWS Services Used

#### 2.1. Amazon API Gateway
Amazon API Gateway lets you create, publish, and manage APIs so external clients can communicate with your backend. Here, it acts as the entry point for HTTP requests:
* Accepts HTTP methods such as `GET`, `POST`, `PUT`, and `DELETE`.
* Routes requests to the corresponding Lambda function.
* Supports authentication, access control, throttling, and integration with other AWS services.
* **Why HTTP API instead of REST API here?** API Gateway **HTTP APIs** offer up to ~70% lower cost and lower latency than classic **REST APIs**, with built-in JWT/OIDC authorizers and simpler CORS setup. Reserve **REST APIs** for advanced needs such as AWS WAF integration, API Keys/Usage Plans, response caching, or Private VPC endpoints.

#### 2.2. AWS Lambda
AWS Lambda is a serverless compute service that runs your code without managing servers. When invoked by API Gateway, Lambda executes business logic—validating input, querying or updating the database, and returning an HTTP response—and automatically scales concurrent executions within account quotas.

#### 2.3. Amazon DynamoDB
Amazon DynamoDB is a fully managed NoSQL database storing data in **Tables**, **Items**, and **Attributes**. A sample task item looks like:

```json
{
  "id": "TASK001",
  "title": "Learn AWS Lambda",
  "description": "Understand serverless architecture",
  "status": "In Progress"
}
```

DynamoDB supports **On-Demand** (ideal for unpredictable or spiky traffic) or **Provisioned Capacity** (more cost-effective for steady, predictable workloads).

---

### 3. System Architecture Design

We build a **Task Management API** supporting creating, listing, updating, and deleting tasks:

```text
USER / CLIENT
      │
      │ HTTP Request
      ▼
+----------------------+
|  Amazon API Gateway  |  (HTTP API)
+----------------------+
      │
      │ Invoke
      ▼
+----------------------+
|      AWS Lambda      |  (Business Logic & Validation)
+----------------------+
      │
      │ Read / Write
      ▼
+----------------------+
|   Amazon DynamoDB    |  (Tasks Table)
+----------------------+
```

**Request Flow:**
1. The client sends an HTTP request from a browser, app, or API tool like Postman.
2. API Gateway receives the request and matches the endpoint and HTTP method.
3. API Gateway invokes AWS Lambda via service integration.
4. Lambda runs the business logic and uses the AWS SDK to read/write data in DynamoDB.
5. DynamoDB returns the result to Lambda, which formats an HTTP response back to API Gateway.
6. API Gateway delivers the final response to the client.

---

### 4. Step-by-Step Deployment on AWS

1. **Create the DynamoDB Table:**  
   Open **Amazon DynamoDB → Create table**, name it `Tasks`, set Partition key `id` (`String`), and select **On-Demand Capacity**.  
   *(Production Note: While `Scan` works on a small demo table for `GET /tasks`, scanning reads every item in the table and becomes slow/expensive at scale. In production, model a **Global Secondary Index (GSI)**—for example on `userId` or `status` + `createdAt`—and use `Query` with pagination via `LastEvaluatedKey`.)*

2. **Create the AWS Lambda Function:**  
   Open **AWS Lambda → Create function → Author from scratch**, name it `TaskManagementFunction`, choose **Python** runtime (prefer `arm64` / Graviton2 for ~20% better price-performance), and attach a least-privilege IAM Execution Role granting only `GetItem`, `PutItem`, `Scan`/`Query`, `UpdateItem`, and `DeleteItem` on the exact ARN of the `Tasks` table. Set an environment variable `TABLE_NAME = Tasks` to keep configuration separate from code.

3. **Create the HTTP API in Amazon API Gateway:**  
   Open **Amazon API Gateway → Create API → HTTP API**, connect it to `TaskManagementFunction`, and configure the routes:

   | HTTP Method | Endpoint | Purpose |
   | :--- | :--- | :--- |
   | `GET` | `/tasks` | List all tasks |
   | `POST` | `/tasks` | Create a new task |
   | `GET` | `/tasks/{id}` | Get task details |
   | `PUT` | `/tasks/{id}` | Update a task |
   | `DELETE` | `/tasks/{id}` | Delete a task |

4. **Test the API:**  
   Use Postman to send requests to the Invoke URL, for example:
   ```http
   POST /tasks
   Content-Type: application/json

   {
     "id": "TASK001",
     "title": "Learn AWS",
     "description": "Study Lambda and DynamoDB",
     "status": "Pending"
   }
   ```
   Then verify with `GET /tasks`, `PUT /tasks/{id}`, and `DELETE /tasks/{id}`.

---

### 5. Advantages, Limitations & Cold Start Mitigation

* **Advantages:** Reduced infrastructure management, automatic scaling within quotas, pay-per-use cost optimization, and faster time-to-market using managed services.
* **Limitations:** **Cold Start** latency on infrequent invocations, execution timeout (max 15 minutes) and memory limits for long-running jobs, more distributed debugging complexity, and deeper coupling to AWS-specific services.
* **Practical Cold Start Mitigations:** Initialize SDK clients (`boto3.resource("dynamodb")`) **outside** `lambda_handler` so warm execution environments reuse them, keep deployment packages minimal, and use **Provisioned Concurrency** for latency-critical production routes.

---

### 6. Security, Observability & Best Practices

* **IAM Least Privilege:** Scope IAM policies to the exact `Tasks` table ARN; never hardcode Access Keys or Secret Keys in source code.
* **API Authentication & Input Validation:** Attach an **Amazon Cognito / JWT Authorizer** on HTTP API routes handling private data, restrict **CORS** to trusted frontend domains, and validate request schemas strictly inside Lambda.
* **Observability & Throttling:** Emit **Structured JSON Logs** to **Amazon CloudWatch Logs**, enable **AWS X-Ray** active tracing to pinpoint latency across API Gateway → Lambda → DynamoDB, and configure stage-level **throttling** limits to prevent API abuse.

---

### Conclusion

Combining **Amazon API Gateway**, **AWS Lambda**, and **Amazon DynamoDB** lets developers build scalable backend APIs without managing traditional servers. Choosing Serverless should still be evaluated against workload characteristics, DynamoDB access patterns, latency requirements, cost, and operational needs.

### Official AWS References

* [Tutorial: Create a CRUD HTTP API with Lambda and DynamoDB](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-dynamo-db.html)
* [Choosing between REST APIs and HTTP APIs – Amazon API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html)
* [AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
* [Amazon DynamoDB Developer Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html)
* [AWS Well-Architected Framework – Serverless Applications Lens](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html)

`#AWS` `#AmazonWebServices` `#Serverless` `#AWSLambda` `#APIGateway` `#DynamoDB` `#CloudComputing` `#CloudArchitecture`
