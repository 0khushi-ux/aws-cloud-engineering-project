

# Secure AWS Web Hosting & Deployment Automation

### EC2-Based Web Hosting | GitHub Actions CI/CD | OIDC Authentication | CloudWatch Monitoring | IAM Security

---

## 1. Project Overview

This project focuses on implementing and operating a secure AWS-based web hosting environment with automated application deployment, infrastructure monitoring, and identity-based access management.

The infrastructure is hosted in the AWS Mumbai Region (`ap-south-1`) using Amazon Virtual Private Cloud (VPC) and an Amazon EC2 instance running Amazon Linux 2023.

Apache HTTP Server is configured on the EC2 instance to host a website. Application updates are automated through a GitHub Actions CI/CD pipeline that authenticates with AWS using OpenID Connect (OIDC) and executes deployment commands through AWS Systems Manager (SSM).

Amazon CloudWatch is configured to monitor EC2 performance metrics and collect server logs. A CPU utilization alarm integrates with Amazon Simple Notification Service (SNS) to deliver notifications.

IAM roles and restricted permissions are used to control access between GitHub Actions, AWS Systems Manager, and the EC2 instance.

The project demonstrates practical implementation of AWS infrastructure, Linux-based web hosting, CI/CD automation, monitoring, and cloud security.

---

## 2. Project Goals

- Design and configure an AWS VPC networking environment.
- Deploy an EC2-based web hosting environment.
- Configure Apache HTTP Server on Amazon Linux 2023.
- Implement automated website deployment using GitHub Actions.
- Establish secure AWS authentication using GitHub OIDC.
- Execute deployment commands through AWS Systems Manager.
- Configure CloudWatch metrics and server log collection.
- Implement CPU utilization monitoring and SNS notifications.
- Apply IAM role-based access and least-privilege permissions.
- Document and validate the implemented cloud infrastructure.

---

## 3. AWS Architecture

<img width="945" height="634" alt="image" src="https://github.com/user-attachments/assets/2ce0145f-9503-44bd-b72f-8828f2ae9e1d" />

**Cloud Region:** Asia Pacific (Mumbai)  
**AWS Region Code:** `ap-south-1`

### Architecture Workflows

**A. Website Access**

Internet User → Internet Gateway → Public Subnet → EC2 Instance → Apache Web Server → Website

**B. Automated Deployment**

GitHub Repository → GitHub Actions → OIDC Authentication → AWS IAM Role → AWS Systems Manager → EC2 Instance

**C. Monitoring and Alerting**

EC2 Instance → CloudWatch Metrics and Logs → CloudWatch Alarm → Amazon SNS Notifications

---

## 4. Technology Stack

| Technology | Implementation |
|---|---|
| Amazon VPC | AWS network environment |
| Public Subnet | EC2 hosting network |
| Internet Gateway | Internet connectivity |
| Amazon EC2 | Web server infrastructure |
| Amazon Linux 2023 | Server operating system |
| Apache HTTP Server | Website hosting |
| AWS IAM | Identity and access management |
| GitHub | Source code management |
| GitHub Actions | CI/CD workflow automation |
| OpenID Connect | Secure AWS authentication |
| AWS Systems Manager | Remote deployment execution |
| Amazon CloudWatch | Metrics and log monitoring |
| Amazon SNS | Alert notifications |

---

## 5. Implementation Details

### Phase 1: AWS Network Infrastructure

- Created an Amazon VPC.
- Configured a public subnet.
- Configured internet connectivity through an Internet Gateway.
- Prepared the networking environment for EC2 hosting.

### Phase 2: EC2 Web Server Deployment

- Launched an EC2 instance using Amazon Linux 2023.
- Configured Apache HTTP Server.
- Created and deployed website content.
- Hosted the website at:

  `/var/www/html/index.html`

- Verified website accessibility through a web browser.

### Phase 3: Monitoring and Alerting

- Configured Amazon CloudWatch monitoring.
- Created the CloudWatch alarm:

  `cloudops-high-cpu-alarm`

- Configured the SNS topic:

  `cloudops-cpu-alerts`

- Configured the CloudWatch Agent for server log collection.
- Created the log group:

  `cloudops-server-logs`

- Verified monitoring and notification functionality.

### Phase 4: CI/CD Pipeline Implementation

- Created a GitHub Actions workflow:

  `.github/workflows/deploy.yml`

- Configured GitHub OIDC authentication with AWS IAM.
- Configured the IAM deployment role:

  `GitHubActions-EC2-Deploy-Role`

- Used AWS Systems Manager Run Command for remote deployment.
- Automated website updates from the GitHub repository to EC2.
- Verified successful GitHub Actions workflow execution and website updates.

### Phase 5: IAM Security and Access Management

- Configured IAM roles for deployment and EC2 operations.
- Restricted `ssm:SendCommand` to the required SSM document and EC2 instance.
- Configured `ssm:GetCommandInvocation` for deployment status retrieval.
- Reviewed the EC2 instance role:

  `EC2-CloudWatch-Logs-Role`

- Used `AmazonSSMManagedInstanceCore` and `CloudWatchAgentServerPolicy` for EC2 operations.
- Removed an additional broad deployment policy after validating the restricted policy.
- Successfully tested deployment after the policy review.

---

## 6.CI/CD Deployment Verification

After configuring GitHub Actions, AWS OIDC authentication, and Systems Manager (SSM), I tested the deployment workflow by pushing changes to the `main` branch.

The GitHub Actions workflow completed successfully, including runs for:

- Initial EC2 deployment workflow setup.
- AWS OIDC authentication configuration.
- Automated website deployment using AWS Systems Manager.
- Website content updates through GitHub Actions.

The workflow uses OIDC to request temporary AWS credentials through an IAM role. AWS Systems Manager then executes deployment commands on the EC2 instance.

The workflow also checks the SSM command execution status and reports deployment failures.

**GitHub Actions Execution Results**

All four workflow runs shown below completed successfully.

### CI/CD Deployment Verification

After configuring GitHub Actions, AWS OIDC authentication, and Systems Manager (SSM), I tested the deployment workflow by pushing changes to the `main` branch.

The GitHub Actions workflow completed successfully, including runs for:

- Initial EC2 deployment workflow setup.
- AWS OIDC authentication configuration.
- Automated website deployment using AWS Systems Manager.
- Website content updates through GitHub Actions.

The workflow uses OIDC to request temporary AWS credentials through an IAM role. AWS Systems Manager then executes deployment commands on the EC2 instance.

The workflow also checks the SSM command execution status and reports deployment failures.

**GitHub Actions Execution Results**

All four workflow runs shown below completed successfully.

<img width="1414" height="732" alt="image" src="https://github.com/user-attachments/assets/65d40c45-9eb4-4f86-830e-d6d4498aa393" />

**Validation Summary**

- GitHub Actions workflow: Successful
- OIDC authentication: Workflow completed using the configured AWS role
- SSM deployment: Workflow completed successfully
- Deployment status verification: Implemented in the workflow

This confirmed that the CI/CD pipeline could execute automated deployment tasks without storing long-term AWS access keys in GitHub

**Validation Summary**

- GitHub Actions workflow: Successful
- OIDC authentication: Workflow completed using the configured AWS role
- SSM deployment: Workflow completed successfully
- Deployment status verification: Implemented in the workflow

This confirmed that the CI/CD pipeline could execute automated deployment tasks without storing long-term AWS access keys in GitHub.
---

## 7. Monitoring and Alerting

The monitoring implementation includes:

- EC2 performance metrics through Amazon CloudWatch.
- Server log collection through the CloudWatch Agent.
- CPU utilization monitoring through a CloudWatch alarm.
- SNS notifications for alarm events.

These configurations provide operational visibility into the hosted EC2 environment.

---

## 8. Security Implementation

Security controls implemented in this project include:

- IAM role-based access management.
- GitHub OIDC authentication.
- Temporary AWS credentials for CI/CD operations.
- Restricted Systems Manager deployment permissions.
- EC2 instance IAM role for AWS service access.
- Removal of unnecessary broad deployment permissions.
- Separation of deployment and EC2 operational roles.

The deployment workflow follows the principle of least privilege for the tested Systems Manager operations.

---

## ## 9. Repository Structure

```text
aws-cloud-infrastructure-automation/
│
├── .github/
│   └── workflows/
│       └── deploy.yml
│
├── docs/
│   ├── day-1-vpc-networking/
│   ├── day-2-ec2-hosting/
│   ├── day-3-monitoring-alerting/
│   ├── day-4-cicd-deployment/
│   └── day-5-iam-security/
│
├── aws-architecture.md
│
└── README.md
```

---

## 10. Testing and Validation

The implemented environment and workflows were tested.

| Component | Validation |
|---|---|
| VPC Networking | Network configuration completed |
| EC2 Web Hosting | Website accessed through browser |
| Apache | Website content served successfully |
| GitHub Actions | Workflow execution successful |
| OIDC Authentication | AWS role assumption successful |
| SSM Deployment | Remote deployment successful |
| CloudWatch | Metrics and logs configured and tested |
| CloudWatch Alarm | Alarm functionality tested |
| SNS | Notification functionality tested |
| IAM | Restricted deployment policy tested |

---

## 11. Skills Demonstrated

**AWS Infrastructure**
- Amazon VPC
- Public Subnets
- Internet Gateway
- Amazon EC2

**Linux and Web Hosting**
- Amazon Linux 2023
- Apache HTTP Server
- Linux server administration

**DevOps and Automation**
- Git and GitHub
- GitHub Actions
- CI/CD pipeline implementation
- AWS Systems Manager
- OpenID Connect authentication

**Monitoring and Security**
- Amazon CloudWatch
- CloudWatch Agent
- Amazon SNS
- AWS IAM
- Role-based access control
- Least-privilege permissions

---

## 12. Project Outcome

Successfully implemented and validated an AWS-based web hosting environment with automated website deployment, infrastructure monitoring, alert notifications, and IAM-based security controls.

This project provided hands-on experience with the complete workflow of deploying, securing, monitoring, and maintaining a cloud-hosted application using AWS services and GitHub Actions.

---

## Project Information

**Project Name:** Secure AWS Web Hosting & Deployment Automation

**Cloud Provider:** Amazon Web Services

**Region:** Asia Pacific (Mumbai) - `ap-south-1`

**Project Status:** Implementation and initial validation completed.

