# Day 5: Hands-On AWS IAM Security Implementation

## 1. Objective

The objective of Day 5 was to review AWS IAM roles, identify excessive permissions, implement the Principle of Least Privilege, and verify that the existing CI/CD deployment pipeline continued to work.

This exercise focused on two IAM roles:

- `GitHubActions-EC2-Deploy-Role`
- `EC2-CloudWatch-Logs-Role`

**AWS Region:** `ap-south-1` (Mumbai)

---

## 2. Environment Details

| Component | Configuration |
|---|---|
| Cloud Provider | Amazon Web Services |
| Region | ap-south-1 |
| Deployment Service | GitHub Actions |
| Authentication | OpenID Connect (OIDC) |
| Deployment Method | AWS Systems Manager |
| EC2 Instance | `i-0217935759b9e3b21` |
| Web Server | Apache HTTP Server |

---

## 3. Task 1: Review GitHub Actions IAM Role

### Step 1: Open IAM Roles

1. Logged in to the AWS Management Console.
2. Opened the IAM service.
3. Selected Roles from the navigation panel.
4. Searched for `GitHubActions-EC2-Deploy-Role`.
5. Opened the role and selected the Permissions tab.

### Step 2: Inspect Inline Policies

Reviewed the inline policies attached to the GitHub Actions deployment role.

The review identified two policies:

- A restricted SSM deployment policy.
- A broader SSM policy with wildcard resource permissions.

---

## 4. Task 2: Review the Restricted SSM Policy

The restricted policy was retained because it limits command execution to the required SSM document and EC2 instance.

### Policy Configuration

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ssm:SendCommand"
      ],
      "Resource": [
        "arn:aws:ssm:ap-south-1::document/AWS-RunShellScript",
        "arn:aws:ec2:ap-south-1:627657103782:instance/i-0217935759b9e3b21"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "ssm:GetCommandInvocation"
      ],
      "Resource": "*"
    }
  ]
}
```

### Permission Explanation

| Action | Permission Purpose |
|---|---|
| `ssm:SendCommand` | Sends deployment commands through Systems Manager |
| `ssm:GetCommandInvocation` | Retrieves command execution status and output |

The `ssm:SendCommand` permission is restricted to the required document and EC2 instance.

The `ssm:GetCommandInvocation` action uses wildcard resource scope.

---

## 5. Task 3: Identify and Remove Excessive Permissions

### Step 1: Identify the Broad Policy

During the IAM review, the following inline policy was identified:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ssm:SendCommand",
        "ssm:GetCommandInvocation"
      ],
      "Resource": "*"
    }
  ]
}
```

### Step 2: Understand the Security Risk

The policy allowed `ssm:SendCommand` across all resources rather than restricting command execution to the project's specific EC2 instance and deployment document.

This introduced unnecessary permissions.

### Step 3: Remove the Broad Policy

1. Opened IAM.
2. Selected Roles.
3. Opened `GitHubActions-EC2-Deploy-Role`.
4. Navigated to Permissions.
5. Identified the broad inline SSM policy.
6. Deleted the broad policy.
7. Retained the restricted SSM deployment policy.

**Result:** The broad SSM policy was successfully removed.

---

## 6. Task 4: Verify GitHub Actions Deployment

After the IAM policy cleanup, the deployment pipeline was tested again.

### Verification Steps

1. Opened the GitHub repository.
2. Navigated to the Actions tab.
3. Opened the website deployment workflow.
4. Re-ran the workflow.
5. Checked the execution status.

### Verification Result

**Status: SUCCESS**

The GitHub Actions workflow completed successfully after the broad IAM policy was removed.

The deployment continued working with the retained restricted SSM policy.

This verified that the remaining permissions were sufficient for the tested deployment workflow.

---

## 7. Task 5: Review EC2 IAM Role

The second IAM role reviewed was:

`EC2-CloudWatch-Logs-Role`

### Step 1: Open EC2 IAM Role

1. Opened AWS IAM.
2. Selected Roles.
3. Searched for `EC2-CloudWatch-Logs-Role`.
4. Opened the role.
5. Selected Permissions.

### Step 2: Verify Attached Policies

The following AWS-managed policies were present:

| Policy Name | Purpose |
|---|---|
| `AmazonSSMManagedInstanceCore` | Allows EC2 to communicate with Systems Manager |
| `CloudWatchAgentServerPolicy` | Allows the CloudWatch Agent to publish monitoring data and logs |

No changes were required to this role during the review.

---

## 8. Final IAM Architecture

The project uses separate IAM roles for deployment and EC2 monitoring.

### GitHub Actions Deployment Flow

```text
GitHub Repository
       |
       v
GitHub Actions Workflow
       |
       v
OpenID Connect (OIDC)
       |
       v
GitHubActions-EC2-Deploy-Role
       |
       v
AWS Systems Manager
       |
       v
EC2 Web Server
       |
       v
Apache Website
```

### EC2 Monitoring and Management

```text
EC2 Instance
     |
     v
EC2-CloudWatch-Logs-Role
     |
     +---- AmazonSSMManagedInstanceCore
     |
     +---- CloudWatchAgentServerPolicy
```

---

## 9. Security Improvements Achieved

- Reviewed IAM permissions for the GitHub Actions deployment role.
- Identified unnecessary wildcard permissions for `ssm:SendCommand`.
- Removed the overly broad inline policy.
- Retained the restricted SSM deployment policy.
- Verified the EC2 instance IAM role.
- Confirmed the required Systems Manager and CloudWatch policies.
- Successfully retested the GitHub Actions deployment.

---

### 10. Day 5 Completion Checklist

| Activity | Status |
|---|---|
| Review GitHub Actions IAM role | Completed |
| Inspect SSM inline policies | Completed |
| Identify broad permissions | Completed |
| Remove broad SSM policy | Completed |
| Retain restricted SSM policy | Completed |
| Verify EC2 IAM role | Completed |
| Verify Systems Manager policy | Completed |
| Verify CloudWatch Agent policy | Completed |
| Retest GitHub Actions workflow | Successful |

---

## 11. Conclusion

Day 5 focused on practical AWS IAM security implementation.

The GitHub Actions deployment role was reviewed, excessive SSM permissions were removed, and the restricted deployment policy was retained.

The EC2 instance role was also reviewed to verify that the required Systems Manager and CloudWatch permissions were present.

Finally, the GitHub Actions deployment workflow was successfully tested after the IAM changes.

This exercise demonstrated practical experience with AWS IAM role management, permission review, least-privilege access, and CI/CD deployment verification.
