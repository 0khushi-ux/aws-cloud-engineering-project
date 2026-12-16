## AWS Architecture

The following diagram shows the infrastructure, CI/CD deployment,
IAM security, and monitoring setup used in this project.

<img width="473" height="317" alt="image" src="https://github.com/user-attachments/assets/524b4a7c-7fc4-4dff-8ef8-a73a910ac52e" />



## 2. Architecture Components

| Component | Purpose |
|---|---|
| Amazon VPC | Provides isolated AWS networking |
| Public Subnet | Hosts the public-facing EC2 instance |
| Internet Gateway | Enables internet connectivity |
| Amazon EC2 | Hosts the website |
| Apache | Serves website content |
| GitHub Actions | Automates website deployment |
| GitHub OIDC | Provides secure GitHub-to-AWS authentication |
| AWS IAM | Controls deployment and instance permissions |
| AWS Systems Manager | Executes deployment commands on EC2 |
| Amazon CloudWatch | Monitors EC2 metrics |
| CloudWatch Alarm | Monitors CPU utilization |
| Amazon SNS | Sends alarm notifications |
| CloudWatch Logs | Stores instance logs |

## 3. Deployment Workflow

1. Developer pushes website changes to the GitHub repository.
2. GitHub Actions starts the deployment workflow.
3. GitHub authenticates with AWS through OIDC.
4. The deployment IAM role is assumed.
5. AWS Systems Manager executes deployment commands on EC2.
6. Apache serves the updated website.

## 4. Monitoring Workflow

1. EC2 sends monitoring data to CloudWatch.
2. The CloudWatch Agent sends configured logs to CloudWatch Logs.
3. A CloudWatch alarm monitors CPU utilization.
4. Amazon SNS delivers alarm notifications.

## 5. Security

- GitHub Actions uses OIDC instead of long-lived AWS access keys.
- IAM deployment permissions follow the Principle of Least Privilege.
- EC2 uses a separate IAM role for Systems Manager and CloudWatch.
- Security groups control network access.

## 6. Project Region

**AWS Region:** Asia Pacific (Mumbai) – `ap-south-1
