
# Day 4 – CI/CD Pipeline Using GitHub Actions and AWS Systems Manager

## 1. Project Overview

The objective of Day 4 was to implement an automated Continuous Integration and Continuous Deployment (CI/CD) pipeline using GitHub Actions and AWS services.

The pipeline automatically deploys website updates from a GitHub repository to an Amazon EC2 instance whenever changes are pushed to the `main` branch.

AWS Systems Manager (SSM) is used to execute deployment commands on the EC2 instance without requiring direct SSH access.

## 2. Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Hosts the website |
| AWS IAM | Manages permissions and access |
| AWS IAM OIDC | Provides secure authentication |
| AWS Systems Manager | Executes deployment commands |
| GitHub | Stores application source code |
| GitHub Actions | Automates the CI/CD pipeline |
| Apache HTTP Server | Serves the website |

## 3. CI/CD Architecture

The deployment process follows this workflow:

1. Developer updates the website source code.
2. Changes are pushed to the GitHub `main` branch.
3. GitHub Actions automatically triggers the deployment workflow.
4. GitHub authenticates with AWS using OIDC.
5. AWS IAM grants temporary credentials through an IAM role.
6. GitHub Actions sends a deployment command using AWS Systems Manager.
7. The EC2 instance receives and executes the deployment command.
8. The updated HTML file is placed in the Apache web directory.
9. Apache is restarted.
10. GitHub Actions checks the deployment command status.

## 4. GitHub Repository Structure

```text
aws-cloud-engineering-project/
│
├── .github/
│   └── workflows/
│       └── deploy.yml
│
├── docs/
│   ├── day-2-ec2-hosting/
│   │   └── index.html
│   │
│   └── day-4-cicd/
│       └── deployment.md
│
└── README.md
```

## 5. AWS IAM OIDC Configuration

Configured OpenID Connect (OIDC) authentication between GitHub Actions and AWS.

### OIDC Provider

Provider URL:

```text
https://token.actions.githubusercontent.com
```

Audience:

```text
sts.amazonaws.com
```

### IAM Deployment Role

Created an IAM role:

```text
GitHubActions-EC2-Deploy-Role
```

The role allows GitHub Actions to authenticate with AWS using temporary credentials.

The trust relationship restricts access to the configured GitHub repository and the `main` branch.

### GitHub Repository Variable

Configured the following repository variables:

| Variable | Description |
|---|---|
| AWS_ROLE_ARN | ARN of the GitHub Actions IAM role |
| EC2_INSTANCE_ID | Target EC2 instance ID |

No long-term AWS access keys are stored in the GitHub repository.

## 6. EC2 Systems Manager Configuration

Configured the EC2 instance to communicate with AWS Systems Manager.

### EC2 Instance Role

The existing EC2 IAM role:

```text
EC2-CloudWatch-Logs-Role
```

was configured with the following policies:

- CloudWatchAgentServerPolicy
- AmazonSSMManagedInstanceCore

The EC2 instance was registered with Systems Manager and its managed-node status was verified as Online.

### Deployment Method

The pipeline uses the AWS Systems Manager document:

```text
AWS-RunShellScript
```

This document allows GitHub Actions to execute deployment commands on the EC2 instance.

## 7. GitHub Actions Workflow

Workflow file:

```text
.github/workflows/deploy.yml
```

The workflow performs the following operations:

- Triggers on relevant changes pushed to `main`.
- Checks out the GitHub repository.
- Authenticates with AWS using OIDC.
- Sends deployment commands through AWS Systems Manager.
- Updates the website HTML file.
- Restarts Apache.
- Checks the command execution result.

### Deployment Target

Website source file:

```text
docs/day-2-ec2-hosting/index.html
```

Apache web directory on EC2:

```text
/var/www/html/index.html
```

## 8. Deployment Process

The deployment works as follows:

### Step 1 – Update Website

Modify the website source file:

```text
docs/day-2-ec2-hosting/index.html
```

### Step 2 – Commit Changes

Commit and push the changes to the `main` branch.

### Step 3 – Trigger GitHub Actions

GitHub Actions automatically starts the deployment workflow.

### Step 4 – AWS Authentication

GitHub Actions obtains temporary AWS credentials through the configured OIDC IAM role.

### Step 5 – Execute Deployment

AWS Systems Manager sends the deployment commands to the target EC2 instance.

The commands update:

```text
/var/www/html/index.html
```

### Step 6 – Restart Apache

Apache is restarted to ensure the web server serves the updated website.

### Step 7 – Verify Deployment

GitHub Actions checks the Systems Manager command execution status.

The website is then verified through its EC2 public IPv4 address.

## 9. Testing and Verification

The CI/CD pipeline was tested by modifying the website content and pushing the changes to GitHub.

Test procedure:

1. Updated the website HTML file.
2. Committed and pushed the changes to `main`.
3. Opened the GitHub Actions tab.
4. Verified that the deployment workflow completed successfully.
5. Opened the website in a browser.
6. Confirmed that the updated website content was displayed.

**Result:** The automated deployment was successfully tested.

## 10. Security Considerations

The following security practices were implemented:

- Used IAM roles for AWS access.
- Configured GitHub OIDC authentication.
- Avoided storing long-term AWS access keys in GitHub.
- Used Systems Manager instead of direct SSH deployment.
- Used an EC2 IAM instance role.
- Used encrypted EBS storage.

### Future Security Improvements

- Review IAM permissions using the least-privilege principle.
- Remove unnecessary broad SSM permissions.
- Restrict deployment access to the required EC2 instance and SSM document.
- Review IAM trust policies regularly.

## 11. Challenges and Solutions

| Challenge | Solution |
|---|---|
| GitHub Actions AWS authentication initially failed | Investigated CloudTrail and corrected the IAM OIDC trust policy to match the observed subject claim |
| EC2 Systems Manager connectivity | Configured AmazonSSMManagedInstanceCore and verified the instance was Online |
| Automated deployment | Used AWS Systems Manager Run Command |
| Deployment verification | Checked GitHub Actions status and tested the updated website in a browser |

##Screenshot 

<img width="744" height="430" alt="image" src="https://github.com/user-attachments/assets/8d7908d7-6909-48a1-9085-a5c25e5f3b2f" />

## 12. Skills Learned

By completing Day 4, I gained practical experience with:

- CI/CD concepts
- GitHub Actions workflow configuration
- AWS IAM roles and policies
- OpenID Connect authentication
- Temporary AWS credentials
- AWS Systems Manager Run Command
- EC2 remote management
- Automated website deployment
- Basic cloud security practices

## 13. Project Status

**Day 4 – CI/CD Automation: Completed**

The GitHub Actions pipeline successfully authenticated with AWS, executed deployment commands through Systems Manager, and deployed website updates to the EC2 instance.

---

**Screenshot** 

  <img width="500" height="278" alt="image" src="https://github.com/user-attachments/assets/046d66e1-c7e8-4b85-ad1c-e15c32c5178d" />


