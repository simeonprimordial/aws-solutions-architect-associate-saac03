# AWS Solutions Architect Associate (SAA-C03)

Study notes, hands-on labs, and console evidence from preparing for the **AWS Certified Solutions Architect – Associate (SAA-C03)** exam.

**Course:** BaseStack Academy AWS Cloud Accelerator — Cohort 1
**Period:** April 20 – June 13, 2026

## About this repository

This repository is the day-by-day record of that course. Each day has its own folder under the week it belongs to. Topic notes, lab steps, sample policies, and serverless code sit next to the screenshots taken while doing the work.

The tree currently holds Weeks 1–7, plus weekly lab PDFs and course slides:

| Path | What is in it |
| --- | --- |
| [Week 1 — Cloud Foundations](Week-1-Cloud-Foundations) | Cloud concepts, global infrastructure, the shared responsibility model, cloud economics, and account security |
| [Week 2 — IAM & Security](Week-2-IAM-%26-Security) | IAM users, groups, and roles, policies, SCPs and Organizations, CloudTrail, and MFA |
| [Week 3 — Networking](Week-3-Networking--VPC-Subnet-%26-Security_Group) | VPC, subnets, routing, security groups, NACLs, and VPC peering |
| [Week 4 — Compute](Week-4-Compute--EC2-AutoScaling-%26-Load_Balancing) | EC2, AMIs, pricing, Auto Scaling, load balancing, and EBS |
| [Week 5 — Storage](Week-5-Storage--S3-EBS-%26-FileSystem) | S3, storage classes, access control, shared file storage, Storage Gateway, and DataSync |
| [Week 6 — Databases](Week-6-Databases--RDS-DynamoDB-%26-Caching) | RDS, Aurora, DynamoDB, and ElastiCache |
| [Week 7 — Serverless & integration](Week-7-Serverless-CDN-%26-Application_Integration) | Lambda, API Gateway, SQS, SNS, and Step Functions |
| [Projects](Projects) | Weekly lab PDFs for Weeks 1–4 |
| [Resources](Resources) | Course slides for Weeks 1–3 and an account security runbook |

## How the days are stored

Weeks 1–3 keep written notes in each day folder: a day README, a topic note, lab steps, challenges, and exam or reference notes. Most of those days also have a screenshot folder. Week 2 stores the IAM policies, service control policies, and CloudTrail samples from those labs as JSON files.

Week 4 keeps a `labs.md` write-up in each day, with console screenshots or pricing-calculator PDFs.

Weeks 5 and 6 are console screenshot folders from the labs. Week 6 in this repository starts at Day 2.

Week 7 days 1 and 2 include the Lambda handlers and, on day 2, an API Gateway OpenAPI definition. Days 3 and 4 are screenshot folders. Week 7 stops at Day 4.

## Week index

### [Week 1 — Cloud Foundations](Week-1-Cloud-Foundations)

- [Day 1 — What is cloud computing](Week-1-Cloud-Foundations/Day-1-What-is-Cloud-Computing)
- [Day 2 — Regions, Availability Zones, and edge locations](Week-1-Cloud-Foundations/Day-2-AWS-Global-Infrastructure-Regions-AZs-%26-Edge-Locations)
- [Day 3 — The shared responsibility model](Week-1-Cloud-Foundations/Day-3-The-Shared-Responsibility-Model)
- [Day 4 — Cloud economics](Week-1-Cloud-Foundations/Day-4-Cloud-Economics-Overview)
- [Day 5 — IAM and account security setup](Week-1-Cloud-Foundations/Day-5-Pre-Flight-Setup-IAM-%26-Account-Security-Setup)

### [Week 2 — IAM & Security](Week-2-IAM-%26-Security)

- [Day 1 — Roles vs users](Week-2-IAM-%26-Security/Day-1-IAM-Deep-Dive--Roles-vs-Users)
- [Day 2 — Writing and reading IAM policies](Week-2-IAM-%26-Security/Day-2-IAM-Policies--Writing-%26-Reading-Permissions)
- [Day 3 — SCPs and AWS Organizations](Week-2-IAM-%26-Security/Day-3-SCPs-%26-AWS-Organizations--Multi-Account-Governance)
- [Day 4 — CloudTrail and audit logging](Week-2-IAM-%26-Security/Day-4-CloudTrail-%26-Audit-Logging)
- [Day 5 — MFA and security best practices](Week-2-IAM-%26-Security/Day-5-MFA-%26-Security-Best-Practices)

### [Week 3 — Networking](Week-3-Networking--VPC-Subnet-%26-Security_Group)

- [Day 1 — VPC fundamentals](Week-3-Networking--VPC-Subnet-%26-Security_Group/Day-1-VPC-Fundamentals)
- [Day 2 — Public vs private subnets](Week-3-Networking--VPC-Subnet-%26-Security_Group/Day-2-Subnets--Public-vs-Private)
- [Day 3 — Route tables, internet gateways, and NAT](Week-3-Networking--VPC-Subnet-%26-Security_Group/Day-3-Route-Tables%2C-Internet-Gateways-%26-NAT)
- [Day 4 — Security groups and NACLs](Week-3-Networking--VPC-Subnet-%26-Security_Group/Day-4-Security-Groups-%26-NACLs)
- [Day 5 — VPC peering and connectivity](Week-3-Networking--VPC-Subnet-%26-Security_Group/Day-5-VPC-Peering-%26-Connectivity)

### [Week 4 — Compute](Week-4-Compute--EC2-AutoScaling-%26-Load_Balancing)

- [Day 1 — Launch an EC2 instance](Week-4-Compute--EC2-AutoScaling-%26-Load_Balancing/Day-1-EC2-Introduction-%26-Launch)
- [Day 2 — Instance types and AMIs](Week-4-Compute--EC2-AutoScaling-%26-Load_Balancing/Day-2-EC2-Instance-Types-%26-AMIs)
- [Day 3 — EC2 pricing models](Week-4-Compute--EC2-AutoScaling-%26-Load_Balancing/Day-3-EC2-Pricing-Models)
- [Day 4 — Auto Scaling and load balancing](Week-4-Compute--EC2-AutoScaling-%26-Load_Balancing/Day-4-Auto-Scaling-%26-Load-Balancing)
- [Day 5 — EBS and instance store](Week-4-Compute--EC2-AutoScaling-%26-Load_Balancing/Day-5-EC2-Storage-EBS-%26-Instance-Store)

### [Week 5 — Storage](Week-5-Storage--S3-EBS-%26-FileSystem)

- [Day 1 — S3 fundamentals](Week-5-Storage--S3-EBS-%26-FileSystem/Day-1-S3-Fundamentals)
- [Day 2 — Storage classes and lifecycle rules](Week-5-Storage--S3-EBS-%26-FileSystem/Day-2-S3-Storage-Classes-%26-Life_Cycle-Rules)
- [Day 3 — S3 security and access control](Week-5-Storage--S3-EBS-%26-FileSystem/Day-3-S3-Security-%26-Access_Control)
- [Day 4 — EFS, FSx, and shared file storage](Week-5-Storage--S3-EBS-%26-FileSystem/Day-4-EFS-FSx-%26-Shared-File-Storage)
- [Day 5 — Storage Gateway and DataSync](Week-5-Storage--S3-EBS-%26-FileSystem/Day-5-Storage-Gateway-%26-Data_Sync)

### [Week 6 — Databases](Week-6-Databases--RDS-DynamoDB-%26-Caching)

- [Day 2 — Amazon RDS](Week-6-Databases--RDS-DynamoDB-%26-Caching/Day-2-Amazon-RDS-Deep-Dive)
- [Day 3 — Amazon Aurora](Week-6-Databases--RDS-DynamoDB-%26-Caching/Day-3-Amazon-Aurora)
- [Day 4 — Amazon DynamoDB](Week-6-Databases--RDS-DynamoDB-%26-Caching/Day-4-Amazon-DynamoDB)
- [Day 5 — ElastiCache](Week-6-Databases--RDS-DynamoDB-%26-Caching/Day-5-Elastic_Cache-%26-In_Memory-Database)

### [Week 7 — Serverless & integration](Week-7-Serverless-CDN-%26-Application_Integration)

- [Day 1 — Lambda](Week-7-Serverless-CDN-%26-Application_Integration/Day-1-Serverless-%26-AWS-Lambda) ([`lambda_function.py`](Week-7-Serverless-CDN-%26-Application_Integration/Day-1-Serverless-%26-AWS-Lambda/lambda_function.py))
- [Day 2 — API Gateway](Week-7-Serverless-CDN-%26-Application_Integration/Day-2-API-Gateway-%26-Event_Driven-Architecture) ([`lambda_function.py`](Week-7-Serverless-CDN-%26-Application_Integration/Day-2-API-Gateway-%26-Event_Driven-Architecture/lambda_function.py), [`openapi.yaml`](Week-7-Serverless-CDN-%26-Application_Integration/Day-2-API-Gateway-%26-Event_Driven-Architecture/openapi.yaml), [`openapi_ReadMe.md`](Week-7-Serverless-CDN-%26-Application_Integration/Day-2-API-Gateway-%26-Event_Driven-Architecture/openapi_ReadMe.md))
- [Day 3 — SQS and SNS](Week-7-Serverless-CDN-%26-Application_Integration/Day-3-Amazon-SQS-%26-SNS)
- [Day 4 — Step Functions](Week-7-Serverless-CDN-%26-Application_Integration/Day-4-Step-Functions-%26-Work_Flow-Orchestration)

## Projects

Lab write-ups for the first four weeks, saved as PDFs:

- [Week 1 — Secure AWS account setup and Free Tier EC2](Projects/Week%201%20Lab_%20Secure%20AWS%20Account%20Setup%20%2B%20Free%20Tier%20EC2%20Deployment.pdf)
- [Week 2 — Multi-layer IAM architecture with auditing](Projects/Week%202%20Lab_Secure%20Multi-Layer%20IAM%20Architecture%20with%20Auditing.pdf)
- [Week 3 — Production-grade 3-tier VPC](Projects/Week%203%20Lab_%20Production-Grade%203-Tier%20Secure%20VPC%20Architecture.pdf)
- [Week 4 — Highly available web application on EC2](Projects/Week%204%20Lab_Production-Grade%20Highly%20Available%20Web%20Application%20on%20EC2.pdf)

## Resources

- [AWS Account Security Runbook](Resources/AWS%20Account%20Security%20Runbook.pdf)
- [Study slides, Week 1](Resources/Study%20Step%20Slides/Week%201) — lecture decks and day handouts (cloud days 1–5)
- [Study slides, Week 2](Resources/Study%20Step%20Slides/Week%202) — cloud days 6–10
- [Study slides, Week 3](Resources/Study%20Step%20Slides/Week%203) — cloud days 11–15
