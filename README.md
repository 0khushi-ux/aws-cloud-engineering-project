
# AWS Cloud Engineering & CloudOps Project

## 📌 Project Overview

This project demonstrates hands-on AWS Cloud Engineering and CloudOps skills by building, hosting, monitoring, and securing cloud infrastructure using AWS services.

The goal is to gain practical experience with cloud networking, compute, monitoring, alerting, IAM, storage, and CI/CD automation while keeping AWS costs as low as possible.

## 🛠️ AWS Services & Tools

- Amazon VPC
- Amazon EC2
- Amazon Linux 2023
- Amazon S3 (Planned)
- AWS IAM (Planned)
- Amazon CloudWatch
- Amazon SNS
- Apache Web Server
- Git & GitHub
- GitHub Actions (Planned)

## 📅 Project Progress

### ✅ Day 1: AWS Networking

- Created a custom VPC (`cloudops-vpc`).
- Configured VPC CIDR block: `10.0.0.0/16`.
- Created public and private subnets.
- Created and attached an Internet Gateway.
- Configured route tables.
- Configured network security rules.
- Excluded NAT Gateway to minimize AWS costs.

### ✅ Day 2: EC2 Web Server Deployment

- Launched an Amazon Linux 2023 EC2 instance.
- Configured EC2 security group rules.
- Connected to EC2 using EC2 Instance Connect.
- Installed and configured Apache Web Server.
- Created and deployed a custom HTML webpage.
- Verified public website accessibility.

### ✅ Day 3: Monitoring, Logging & Alerting

- Monitored EC2 metrics using Amazon CloudWatch.
- Created a CloudWatch CPU utilization alarm.
- Configured an alarm threshold above 70%.
- Created an SNS topic (`cloudops-cpu-alerts`).
- Configured email notifications.
- Installed and configured the CloudWatch Agent.
- Collected Apache access and error logs.
- Created CloudWatch Log Group (`cloudops-server-logs`).
- Tested the alarm and successfully received an email notification.

### 🔄 Day 4: GitHub & CI/CD Automation

- Organize project files in GitHub.
- Understand CI/CD fundamentals.
- Create a GitHub Actions workflow.
- Automate website deployment to EC2.
- Verify automated deployment.

### ⏳ Day 5: AWS IAM & Security

- Understand IAM users, groups, and roles.
- Apply the principle of least privilege.
- Review EC2 access permissions.
- Explore secure access using AWS Systems Manager.

### ⏳ Day 6: CloudWatch Dashboard

- Create a CloudWatch dashboard.
- Add EC2 monitoring metrics.
- Organize monitoring widgets.
- Review system performance.

### ⏳ Day 7: S3 Storage & Backup

- Create an S3 bucket.
- Configure secure bucket settings.
- Upload website backup files.
- Explore S3 versioning.

### ⏳ Day 8: Reliability & Availability

- Review infrastructure reliability.
- Understand EC2 recovery options.
- Explore backup and restoration procedures.
- Document possible improvements.

### ⏳ Day 9: Testing & Cost Optimization

- Test deployed infrastructure.
- Review security configurations.
- Identify unnecessary AWS resources.
- Review AWS billing and cost-management tools.

### ⏳ Day 10: Documentation & Portfolio

- Finalize project documentation.
- Create an architecture diagram.
- Capture implementation screenshots.
- Update GitHub README.
- Prepare project details for resume and LinkedIn.

## 🏗️ Architecture Overview

The project uses a custom Amazon VPC containing public and private subnets.

An Amazon EC2 instance hosts a website using Apache Web Server. Amazon CloudWatch monitors instance metrics and collects application logs. CloudWatch alarms work with Amazon SNS to send email notifications.

## 🌍 AWS Region

`ap-south-1` (Asia Pacific - Mumbai)

## 📊 Current Project Status

- Completed: Days 1–3
- In Progress: Day 4
- Remaining: Days 5–10

## 💰 Cost Optimization

Cost optimization is an important part of this project.

- Avoided NAT Gateway to reduce infrastructure costs.
- Reused existing AWS resources wherever possible.
- Prefer GitHub Actions for initial CI/CD automation.
- Avoid unnecessary paid AWS services.
- Review and remove unused resources.

**Note:** AWS charges may still apply for running EC2 instances, storage, public IPv4 addresses, and other resources depending on account eligibility and current pricing.

## 🎯 Learning Objectives

- Understand AWS cloud networking.
- Deploy and manage EC2 instances.
- Host websites using Apache.
- Monitor infrastructure using CloudWatch.
- Configure alerts using SNS.
- Understand IAM security fundamentals.
- Learn GitHub-based CI/CD automation.
- Practice cloud cost optimization.

## 👩‍💻 Author

Cloud Engineering & DevOps Learning Project

**Status:** In Progress
In Progress
