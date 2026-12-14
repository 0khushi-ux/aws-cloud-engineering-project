# Day 2: EC2 Deployment and Web Server Configuration

## Project: AWS CloudOps Hub

### Objective

Deploy and configure an Amazon EC2 instance
within the existing AWS networking infrastructure.

Host a sample website using Nginx and verify
public accessibility.

## AWS Services

- Amazon EC2
  
- Amazon VPC
  
- Security Groups
  
- Amazon EBS

## Task 1: EC2 Instance Deployment

### Objective
Launch an EC2 instance within the public subnet.

### Planned Configuration

| Parameter | Value |
|-----------|-------|
| Instance Name | cloudops-web-server |
| Region | ap-south-1 |
| Operating System | Amazon Linux 2023 |
| Instance Type | t3.micro |
| VPC | cloudops-vpc |
| Subnet | cloudops-public-subnet |
| Security Group | cloudops-web-sg |

### Implementation

Deployed an Amazon EC2 instance within the
custom VPC created during Day 1.

The instance uses Amazon Linux 2023 and
is hosted in the public subnet.

### Configuration

| Parameter | Value |
|-----------|-------|
| Instance Name | cloudops-web-server |
| Instance Type | t3.micro |
| Operating System | Amazon Linux 2023 |
| VPC | cloudops-vpc |
| Subnet | cloudops-public-subnet |
| Storage | 8 GiB gp3 |
| EBS Encryption | Enabled |
| Public IPv4 | Assigned |

### Verification

- EC2 instance successfully launched.
  
- Instance state verified as Running.
  
- Public IPv4 address assigned.
  
- Custom VPC association confirmed.

### Evidence
<img width="1606" height="850" alt="image" src="https://github.com/user-attachments/assets/717824fb-c846-4fa5-9f46-c4ead0af8011" />

---

## Task 2: EC2 Instance Configuration and Security

### 1. Overview

After successfully creating the EC2 instance on AWS, the next step is to configure network access and establish a secure connection before installing Apache.

### 2. Security Group Configuration

A Security Group acts as a virtual firewall that controls incoming and outgoing traffic for an EC2 instance.

I configured the following inbound rules:

| Type | Protocol | Port | Source |
|---|---|---|---|
| HTTP | TCP | 80 | 0.0.0.0/0 |
| SSH | TCP | 22 | My Public IP (/32) |
| SSH | TCP | 22 | EC2 Instance Connect Prefix List |

### Explanation

- **HTTP (Port 80):** Allows users to access the website over the internet.
  
- **SSH (Port 22):** Allows secure remote access to the EC2 instance.
  
- **EC2 Instance Connect:** Allows browser-based SSH connections through AWS.

For browser-based EC2 Instance Connect, I added the AWS-managed prefix list for the Mumbai region:

`com.amazonaws.ap-south-1.ec2-instance-connect`

### 3. Configuring SSH Access

Initially, I configured SSH access using my public IP address with `/32` CIDR notation.

However, when attempting to connect through EC2 Instance Connect, the connection failed.

### Issue Encountered

The browser-based EC2 Instance Connect service uses AWS service IP addresses, which are different from my local public IP address.

As a result, the existing SSH inbound rule was insufficient for browser-based connectivity.

### Solution

I added an additional SSH inbound rule using the AWS-managed EC2 Instance Connect prefix list for the Mumbai region.

After saving the updated Security Group rules, I successfully established a connection to my EC2 instance.

## 4. Verifying EC2 Connectivity

I followed these steps:

1. Opened the AWS Management Console.
2. Navigated to EC2 → Instances.
3. Selected my running EC2 instance.
4. Clicked the Connect button.
5. Selected EC2 Instance Connect.
6. Established the SSH connection through the browser.

**Result:** Successfully connected to the EC2 instance.

## 5. Security Considerations

- Restricted direct SSH access to my public IP address.
- Allowed browser-based SSH access through the appropriate AWS-managed prefix list.
- Kept HTTP access publicly available for website visitors.
- Avoided exposing SSH access unnecessarily to the entire internet.

## 6. Final Outcome

Successfully completed the initial EC2 configuration:

- EC2 instance created successfully.
- Security Group configured.
- HTTP and SSH inbound rules established.
- EC2 Instance Connect configured.
- Browser-based SSH connection verified successfully.

## 7. Next Step

Install and configure the Apache web server on the EC2 instance to host the website.

---

## Task 3: Apache HTTP Server Installation

**Status: Completed**

### Overview
Installed and configured Apache HTTP Server (`httpd`) on an Amazon Linux EC2 instance to prepare the environment for website hosting.

### Implementation

**1. Install Apache**
```bash
sudo dnf install httpd -y
```

**2. Start and enable Apache**
```bash
sudo systemctl start httpd
sudo systemctl enable httpd
```

**3. Verify Apache installation**
```bash
httpd -v
```

**4. Check Apache service status**
```bash
sudo systemctl status httpd
```

**5. Verify HTTP port 80**
```bash
sudo ss -tlnp | grep :80
```

### Results
- Apache HTTP Server 2.4.72 installed successfully.
  
- Apache service configured to start automatically.
  
- HTTP port 80 verified as listening.
  
- EC2 environment prepared for website deployment.

### Next Step

**Task 4: Website Deployment using Apache HTTP Server.**

---

## Task 4: Website Deployment

**Status: Completed**

### Overview

Deployed a custom HTML webpage on an Amazon EC2 instance using Apache HTTP Server.

### Implementation

**1. Navigate to Apache Web Directory**
```bash
cd /var/www/html
```

**2. Create Website**
```bash
sudo nano index.html
```

Created a custom HTML webpage containing project information and AWS hosting details.

**3. Configure File Permissions**
```bash
sudo chmod 644 /var/www/html/index.html
```

**4. Verify Local Website Access**
```bash
curl http://localhost
```

**5. Access Website Publicly**

Opened the EC2 Public IPv4 address in a web browser:

```text
http://YOUR-EC2-PUBLIC-IP
```

### Results

- Custom HTML webpage created successfully.
  
- Website files deployed in Apache's default web directory.
  
- File permissions configured.
  
- Website hosted on Amazon EC2 using Apache HTTP Server.

---

### Screenshots

**1. Website Directory**

<img width="383" height="140" alt="image" src="https://github.com/user-attachments/assets/617e9a7c-d430-41b5-b183-0f1fd1bd79d6" />

**2. HTML Webpage Code**

<img width="686" height="380" alt="image" src="https://github.com/user-attachments/assets/f80263d8-2e21-43aa-80c7-e67208f5198d" />

**3. Local Website Verification**

<img width="662" height="367" alt="image" src="https://github.com/user-attachments/assets/b20d1acf-df8c-4b51-848d-cc663cc91f4f" />

**4. Live Website**
<img width="818" height="467" alt="image" src="https://github.com/user-attachments/assets/54fb5e0a-36d7-4b64-ada5-51b80cb82aa3" />

---

### Next Step

**Task 5: Connectivity Testing**

- Verify EC2 public IP connectivity.
  
- Test HTTP access through port 80.
  
- Verify Apache service availability.
  
- Check Security Group inbound rules.
  
- Confirm website accessibility through a web browser.


---

## Task 5: Connectivity Testing

**Status: Completed**

### Overview

Performed connectivity tests to verify that the Apache web server was running correctly and the hosted website was accessible through the EC2 public IPv4 address.

### Implementation

**1. Verify Apache Service**

```bash
sudo systemctl status httpd
```

Confirmed that the Apache service was active and running.

**2. Test Local HTTP Connectivity**

```bash
curl -I http://localhost
```

Verified that the server successfully responded to local HTTP requests with an HTTP 200 OK response.

**3. Verify Port 80**

```bash
sudo ss -tlnp | grep :80
```

Confirmed that Apache was listening for incoming HTTP connections on port 80.

**4. Review Security Group Rules**

Verified the inbound rules attached to the EC2 instance:

| Type | Port | Source |
|---|---|---|
| HTTP | 80 | 0.0.0.0/0 |
| SSH | 22 | My IP (/32) |
| SSH | 22 | EC2 Instance Connect Prefix List |

**5. Test Public Website Access**

Accessed the website through the EC2 public IPv4 address:

```text
http://YOUR-EC2-PUBLIC-IP
```

Successfully verified website accessibility through a web browser.

### Results

- Apache service verified as active.
  
- Local HTTP connectivity tested successfully.
  
- Port 80 listening status verified.
  
- Security Group inbound rules reviewed.
  
- Website successfully accessed through the EC2 public IPv4 address.

**Outcome:** Successfully verified connectivity between the internet, EC2 instance and Apache-hosted website.

---

**Evidence**

<img width="469" height="132" alt="image" src="https://github.com/user-attachments/assets/57ae4fce-6c82-4d85-8302-bfec01ff42f6" />

<img width="959" height="62" alt="image" src="https://github.com/user-attachments/assets/fd4a2f5c-b6e4-4e5f-a347-d591823ea46c" />

<img width="662" height="353" alt="image" src="https://github.com/user-attachments/assets/5644255a-73c3-4450-a650-edcab024868e" />

---

## Task 6: Cost Optimization and Cleanup

- Stop EC2 after testing.
- Verify instance state.

Status: Completed 
---

## Key Learnings

- Launched an Amazon EC2 instance and connected using EC2 Instance Connect.
- Configured Security Groups and understood HTTP (Port 80) and SSH (Port 22).
- Installed and configured Apache HTTP Server on Amazon Linux.
- Created and deployed a custom HTML website.
- Tested local and public website connectivity.
- Reviewed IAM roles and the principle of least privilege.
- Explored AWS cost optimization and billing.
- Safely stopped the EC2 instance to reduce compute costs.

### Outcome
Successfully deployed and tested a custom website on AWS EC2 while gaining practical experience in cloud infrastructure, networking, security and cost management.

**Day 2 Status: Completed**
