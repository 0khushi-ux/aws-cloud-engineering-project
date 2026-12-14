# Day 1: AWS Networking Infrastructure

## Project: AWS CloudOps Hub

### Objective

Design and configure a secure AWS network infrastructure
to support the deployment of a cloud-hosted web application.

The architecture includes public and private subnets,
internet routing, and security group configurations.

### AWS Region

Mumbai (`ap-south-1`)

### AWS Services and Components

- Amazon VPC
- Public and Private Subnets
- Internet Gateway
- Route Tables
- Security Groups

---

## Task 1: VPC Design and Configuration

### Objective

Create an isolated virtual network to host the
AWS CloudOps Hub infrastructure.

### Configuration

| Parameter | Value |
|-----------|-------|
| VPC Name | cloudops-vpc |
| Region | ap-south-1 |
| IPv4 CIDR | 10.0.0.0/16 |
| Tenancy | Default |

### Implementation

Created a custom Amazon VPC with the CIDR block
`10.0.0.0/16`.

This network provides the foundation for deploying
AWS resources while allowing control over
IP addressing, routing, and network security.

### Verification

- VPC successfully created.
  
- VPC state: Available.
  
- CIDR block verified.

<img width="761" height="269" alt="image" src="https://github.com/user-attachments/assets/e2bfca08-9a15-4fb7-9a5a-fb9daa7bf3a9" />

### Key Learnings

- A VPC provides a logically isolated network in AWS.
  
- CIDR blocks define the available IP address range.
  
- Subnets allow network segmentation.

---

## Task 2: Public and Private Subnet Configuration

### Objective

Segment the VPC into public and private networks
to support different application requirements.

### Public Subnet

| Parameter | Configuration |
|-----------|---------------|
| Name | cloudops-public-subnet |
| CIDR | 10.0.1.0/24 |
| Availability Zone | ap-south-1a |
| Purpose | Host public-facing EC2 web server |

### Private Subnet

| Parameter | Configuration |
|-----------|---------------|
| Name | cloudops-private-subnet |
| CIDR | 10.0.2.0/24 |
| Availability Zone | ap-south-1a |
| Purpose | Future internal resources |

### Implementation

Created two subnets within the custom VPC.

The public subnet is intended to host the web server.

The private subnet is reserved for resources

that do not require direct internet connectivity.

### Verification

- Both subnets successfully created.
  
- Subnets associated with cloudops-vpc.
  
- CIDR ranges do not overlap.
  
- Both subnets are in the selected Availability Zone.

### Evidence

<img width="1534" height="370" alt="image" src="https://github.com/user-attachments/assets/bf0306e2-821d-4452-a8df-f823d85923c9" />
<img width="1337" height="397" alt="image" src="https://github.com/user-attachments/assets/da2e70e8-2d64-4989-ae3f-c01d84024dce" />

### Key Learnings

- Subnets divide a VPC into smaller networks.
- Public subnets use routing to an Internet Gateway.
- Private subnets do not require direct internet access.
- Subnet routing determines whether a subnet is public.

---

## Task 3: Internet Gateway Configuration

### Objective

Enable internet connectivity for resources
deployed within the public subnet.

### Configuration

| Parameter | Value |
|-----------|-------|
| Internet Gateway | cloudops-igw |
| Attached VPC | cloudops-vpc |
| State | Attached |

### Implementation

Created an Internet Gateway and attached it
to the custom VPC.

The Internet Gateway provides a path for
internet traffic when appropriate routing
and public IP configurations are present.

### Verification

- Internet Gateway successfully created.
- Attached to cloudops-vpc.
- Attachment verified.

### Evidence

<img width="581" height="145" alt="image" src="https://github.com/user-attachments/assets/eb4572d8-235a-4013-b834-cd3fea15cb8c" />


### Key Learnings

An Internet Gateway enables communication
between a VPC and the internet.

However, internet connectivity also requires
correct route table configuration.

---

## Task 4: Route Table Configuration

### Objective

Configure routing policies to separate
public and private network traffic.

### Public Route Table

| Parameter | Configuration |
|-----------|---------------|
| Name | cloudops-public-rt |
| VPC | cloudops-vpc |
| Associated Subnet | cloudops-public-subnet |

#### Routes

| Destination | Target |
|-------------|--------|
| 10.0.0.0/16 | Local |
| 0.0.0.0/0 | cloudops-igw |

### Private Route Table

| Parameter | Configuration |
|-----------|---------------|
| Name | cloudops-private-rt |
| VPC | cloudops-vpc |
| Associated Subnet | cloudops-private-subnet |

#### Routes

| Destination | Target |
|-------------|--------|
| 10.0.0.0/16 | Local |

### Implementation

Created separate route tables for public
and private subnets.

The public route table directs internet-bound
traffic through the Internet Gateway.

The private route table contains only the
local VPC route.

This prevents direct internet routing from
the private subnet.

### Architecture Decision

A NAT Gateway was intentionally excluded
because no resources currently require
outbound internet access from the private subnet.

This decision also reduces infrastructure costs.

### Verification

- Public subnet associated with public route table.
  
- Private subnet associated with private route table.
  
- Internet Gateway route configured for public subnet.
  
- Private route table contains only the local route.

#### Evidence

<img width="788" height="185" alt="image" src="https://github.com/user-attachments/assets/2147af1b-b944-45fd-830f-5b997251ef35" />
<img width="1306" height="643" alt="image" src="https://github.com/user-attachments/assets/262b4989-9896-4a1c-89c0-76b45fa795e3" />
<img width="1291" height="622" alt="image" src="https://github.com/user-attachments/assets/a97c5b27-00f2-484d-91ad-d720012d46f1" />

### Key Learnings

- Route tables determine network traffic paths.
  
- Internet Gateways provide internet routing.
  
- Local routes enable communication within a VPC.
  
- NAT Gateways can provide outbound internet
  connectivity for private resources.

---

## Task 5: Security Group Configuration

### Objective

Implement network-level access controls
for the EC2 web server.

### Configuration

| Parameter | Value |
|-----------|-------|
| Security Group | cloudops-web-sg |
| VPC | cloudops-vpc |
| Purpose | EC2 Web Server Security |

### Inbound Rules

| Protocol | Port | Source | Purpose |
|----------|------|--------|---------|
| HTTP | 80 | 0.0.0.0/0 | Public website access |
| SSH | 22 | My IP /32 | Restricted server administration |

### Outbound Rules

| Type | Destination |
|------|-------------|
| All Traffic | 0.0.0.0/0 |

### Security Implementation

- Restricted SSH access to a trusted public IP.
  
- Allowed HTTP traffic for public website access.
  
- Used stateful security group rules.
  
- Allowed outbound traffic for initial server setup.

### Verification

- Security group successfully created.
  
- HTTP and SSH inbound rules configured.
  
- Outbound rule reviewed.

### Evidence
<img width="1603" height="789" alt="image" src="https://github.com/user-attachments/assets/888c700c-d585-48b5-9aa9-031c57bdff70" />

### Key Learnings

- Security groups act as virtual firewalls.
- Inbound rules control incoming connections.
- Outbound rules control outgoing connections.
- Security groups are stateful.

---

## Day 1: Infrastructure Summary

The initial AWS networking infrastructure
has been successfully configured.

### Completed Components

| Component | Resource Name | Status |
|-----------|---------------|--------|
| VPC | cloudops-vpc | Created |
| Public Subnet | cloudops-public-subnet | Created |
| Private Subnet | cloudops-private-subnet | Created |
| Internet Gateway | cloudops-igw | Attached |
| Public Route Table | cloudops-public-rt | Configured |
| Private Route Table | cloudops-private-rt | Configured |
| Security Group | cloudops-web-sg | Created |

### Security Considerations

- Public and private network segmentation.
  
- Restricted administrative SSH access.
  
- No direct internet route for the private subnet.
  
- NAT Gateway excluded to minimize costs.

### Technical Skills Practiced

- AWS VPC networking

- CIDR planning
  
- Subnet configuration
  
- Internet Gateway configuration
  
- Route table management
  
- Security group configuration
  
- Basic cloud security principles

### Current Project Status

**Day 1: Completed**

Network resources have been configured.

End-to-end connectivity testing is pending

EC2 deployment.

