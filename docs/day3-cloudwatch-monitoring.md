# Day 3: AWS CloudWatch Monitoring

## Project: AWS CloudOps Hub

### Task 1: EC2 Monitoring Using CloudWatch

**Status:** Completed

### Objective
Monitor EC2 instance performance using Amazon CloudWatch.

### Implementation
1. Opened Amazon CloudWatch.
2. Navigated to Metrics > Classic metrics.
3. Selected EC2 Per-Instance Metrics.
4. Located the cloudops-web-server instance.
5. Selected the CPUUtilization metric.
6. Reviewed historical CPU usage over three days.

### Observations
- CloudWatch successfully displayed historical CPU metrics.
- CPU utilization remained relatively low.
- A brief CPU spike of approximately 4.47% was observed.
- No new CPU metrics were generated while EC2 was stopped.

### Evidence

**CloudWatch CPU Utilization Monitoring**

<img width="955" height="391" alt="image" src="https://github.com/user-attachments/assets/65e73da2-7870-401d-952f-cf5788fa11f5" />

### Outcome
Successfully verified EC2 performance monitoring
using Amazon CloudWatch.

---

## Task 2: EC2 Performance and Health Monitoring

**Status:** Completed

### Objective
Analyze EC2 performance, network traffic, and instance
health using Amazon CloudWatch metrics.

### Implementation
1. Opened Amazon CloudWatch.
2. Navigated to Metrics > Classic metrics.
3. Selected EC2 Per-Instance Metrics.
4. Located the cloudops-web-server instance.
5. Reviewed the following metrics:
   - CPUUtilization
   - NetworkIn
   - NetworkOut
   - StatusCheckFailed
6. Analyzed historical metrics over three days.

### Observations

**CPUUtilization**
- CPU utilization remained relatively low.
- A brief increase in CPU usage was observed.

**NetworkIn**
- Incoming network traffic was recorded.
- A noticeable traffic spike was observed.

**NetworkOut**
- Outgoing network traffic was recorded.
- Multiple traffic spikes were observed.

**StatusCheckFailed**
- The reported metric value was 0.
- No instance health-check failures were observed
  during the displayed reporting period.

### Key Learnings
- CPUUtilization measures CPU usage.
- NetworkIn measures incoming network traffic.
- NetworkOut measures outgoing network traffic.
- StatusCheckFailed helps identify EC2 health issues.
- CloudWatch retains historical metrics even after
  an EC2 instance is stopped.

### Outcome 
Successfully analyzed EC2 performance, network
activity, and instance health using Amazon CloudWatch.

### Evidence

**1. NetworkIn Monitoring**

<img width="941" height="377" alt="image" src="https://github.com/user-attachments/assets/292f1d24-e54c-4855-88b0-984398aef07c" />

**2. NetworkingOut Monitoring**

<img width="950" height="380" alt="image" src="https://github.com/user-attachments/assets/55db31d1-bec6-4fd3-9e5d-25ee1129ec65" />

**3. EC2 Health Monitoring**

<img width="947" height="361" alt="image" src="https://github.com/user-attachments/assets/2f3fadd7-4798-4ccc-9c7d-a5f5a349b4af" />

## Task 3: CloudWatch CPU Alarm Configuration

**Status:** Completed

### Objective
Configure an Amazon CloudWatch alarm to monitor EC2 CPU
utilization and send email notifications through Amazon SNS
when CPU usage exceeds a defined threshold.

### Implementation

1. Opened Amazon CloudWatch.
2. Navigated to Alarms > All alarms.
3. Selected Create alarm.
4. Selected the EC2 instance `cloudops-web-server`.
5. Selected the `CPUUtilization` metric.
6. Configured the following alarm settings:

   - Metric: CPUUtilization
   - Statistic: Average
   - Period: 5 minutes
   - Threshold type: Static
   - Condition: Greater than 70%
   - Datapoints to alarm: 1 out of 1
   - Missing data: Treat missing data as missing

7. Created an Amazon SNS topic:
   - Topic name: `cloudops-cpu-alerts`

8. Configured SNS email notifications.

9. Created the CloudWatch alarm:
   - Alarm name: `cloudops-high-cpu-alarm`

### Observations

- CloudWatch alarm was successfully created.
- Alarm state displayed `Insufficient data`.
- The EC2 instance was stopped during monitoring.
- No new CPU utilization metrics were available.
- Alarm actions were enabled.
- Actual alarm triggering and email delivery were not tested.

### Key Learnings

- CloudWatch alarms monitor AWS resource metrics.
- CPU utilization alarms help detect performance issues.
- SNS can send email notifications when alarms trigger.
- CloudWatch alarms support three states:
  - OK
  - In alarm
  - Insufficient data
- Stopped EC2 instances do not generate new CPU metrics.
- CloudWatch alarms can monitor performance automatically.

### Outcome

Successfully configured a CloudWatch CPU utilization alarm
with Amazon SNS integration.

The alarm was configured to detect CPU utilization above
70% and send notifications through Amazon SNS.

### Screenshot

<img width="953" height="453" alt="image" src="https://github.com/user-attachments/assets/572203f8-ece0-4d94-b804-d31018470cf4" />

<img width="752" height="373" alt="image" src="https://github.com/user-attachments/assets/07863af6-c547-43c3-9574-3e54dde5d3fb" />
**alarm created**
<img width="789" height="224" alt="image" src="https://github.com/user-attachments/assets/71834c1f-bb52-4b12-866f-ba7c7acb746c" />

## Task 4: AWS CloudWatch Logs Monitoring

### Project Overview
Configured Amazon CloudWatch Logs to collect and monitor Apache web server logs from an AWS EC2 instance using the CloudWatch Agent.

### AWS Services Used
- Amazon EC2
- Amazon CloudWatch Logs
- AWS IAM
- Apache HTTP Server
- CloudWatch Agent

### Implementation

### 1. Created Log Group and Log Stream
- Log Group: `cloudops-server-logs`
- Log Stream: `cloudops-web-server-stream`
- Created and verified a manual test log event.

### 2. Configured IAM Role
Attached the `CloudWatchAgentServerPolicy` to an IAM role and associated it with the EC2 instance.

### 3. Installed CloudWatch Agent

```bash
sudo dnf install amazon-cloudwatch-agent -y
```

### 4. Configured Apache Log Collection

Configured the CloudWatch Agent to collect:

- `/var/log/httpd/access_log`
- `/var/log/httpd/error_log`

Created two log streams:
- `apache-access`
- `apache-error`

### 5. Started and Verified Agent

```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a status
```

Successfully started the CloudWatch Agent.

### 6. Generated Test Logs

```bash
curl http://localhost
curl http://localhost/this-page-does-not-exist
```

Verified Apache logs locally and in the CloudWatch console.

### Architecture

```text
EC2 Instance (Apache)
        |
        v
CloudWatch Agent
        |
        v
AWS CloudWatch Logs
        |
   --------------
   |            |
Access Logs  Error Logs
```

### Screenshots

<img width="919" height="308" alt="image" src="https://github.com/user-attachments/assets/bddda1c1-8b0d-435d-8c6c-928b37ca6806" />

<img width="954" height="461" alt="image" src="https://github.com/user-attachments/assets/2a98e033-73a5-4af4-8dbc-2ce27bf75d54" />

## What I Learned

- CloudWatch Log Groups and Log Streams.
- Installing and configuring CloudWatch Agent.
- IAM roles and EC2 permissions.
- Collecting Apache logs automatically.
- Monitoring and troubleshooting web servers.

---

## Task 5: CloudWatch Alarm and SNS Email Notification Testing

**Status: Completed**

### Objective
Configure CloudWatch alarms to monitor EC2 CPU utilization and send automated email notifications through Amazon SNS.

### Implementation

**1. Created SNS Topic**
- Topic Name: `cloudops-cpu-alerts`
- Protocol: Email
- Subscription: Confirmed

**2. Created CloudWatch CPU Alarm**

| Parameter | Configuration |
|---|---|
| Alarm Name | `cloudops-high-cpu-alarm` |
| Metric | CPUUtilization |
| Statistic | Average |
| Period | 5 minutes |
| Threshold | Greater than 70% |
| Datapoints | 1 out of 1 |
| Notification | Amazon SNS |

**3. Configured Email Notifications**
- Connected CloudWatch alarm to the SNS topic.
- Confirmed the email subscription.

**4. Tested Alarm Notifications**

- Temporarily changed the CPU alarm threshold from 70% to 0.1%.
- CloudWatch detected CPU utilization above the temporary threshold.
- Alarm state successfully changed from `OK` to `In alarm`.
- Received the SNS email notification successfully.
- Restored the original CPU threshold to 70%.

### Evidence

**1. CloudWatch Alarm Triggered**

<img width="808" height="312" alt="image" src="https://github.com/user-attachments/assets/7f29f78d-4a37-40a0-a264-e97266ac7d43" />

### Results
- CloudWatch alarm successfully created.
- SNS email subscription confirmed.
- Alarm triggering successfully tested.
- Email notification received successfully.
- Original alarm threshold restored.

### Key Learnings
- CloudWatch alarm configuration.
- SNS email notification integration.
- Automated EC2 monitoring.
- Alarm state management and testing.

### Outcome
Successfully configured and tested automated EC2 CPU monitoring with CloudWatch and SNS email notifications.

---

## Day 3: Final Summary

Successfully implemented AWS CloudWatch monitoring for the EC2 web server.

### Completed Tasks

| Task | Description | Status |
|---|---|---|
| Task 1 | EC2 CPU Monitoring | Completed |
| Task 2 | Performance and Health Monitoring | Completed |
| Task 3 | CloudWatch CPU Alarm | Completed |
| Task 4 | CloudWatch Logs Monitoring | Completed |
| Task 5 | SNS Email Notification Testing | Completed |

### AWS Services Used
- Amazon EC2
- Amazon CloudWatch
- Amazon CloudWatch Logs
- CloudWatch Agent
- AWS IAM
- Amazon SNS

### Technical Skills Practiced
- EC2 performance monitoring.
- CPU and network metrics analysis.
- Instance health monitoring.
- CloudWatch alarm configuration.
- SNS email notifications.
- Apache access and error log collection.
- CloudWatch Agent configuration.
- Cloud troubleshooting.

### Final Outcome

Successfully configured AWS CloudWatch monitoring to track EC2 performance, collect Apache web server logs, and send automated email notifications when CPU utilization exceeds a defined threshold.

**Day 3 Status: Completed**

**Category:** AWS Cloud Monitoring and Operations

