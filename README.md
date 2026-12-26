# AWS CloudWatch Monitoring and Alerting

## Project Overview
This project demonstrates how to monitor an Amazon EC2 instance using AWS CloudWatch and configure automated email notifications using Amazon SNS.

## Project Objectives
- Monitor EC2 CPU utilization.
- Create CloudWatch alarms for high CPU usage.
- Configure SNS email notifications.
- Test email notification delivery.

## AWS Services Used
- **Amazon EC2:** Hosted the server being monitored.
- **Amazon CloudWatch:** Collected CPU utilization metrics and monitored performance.
- **Amazon CloudWatch Alarms:** Triggered alerts when CPU utilization exceeded 70%.
- **Amazon SNS:** Delivered email notifications.

## Architecture
EC2 Instance → CloudWatch Metrics → CloudWatch Alarm → Amazon SNS → Email Notification

## Implementation Steps
1. Launched an Amazon Linux 2023 EC2 instance in the Mumbai region.
2. Configured a security group without inbound access.
3. Monitored CPU utilization using CloudWatch.
4. Created a CloudWatch alarm with a 70% CPU utilization threshold.
5. Configured an SNS topic for email notifications.
6. Confirmed the SNS email subscription.
7. Published a test message and verified email delivery.

## Alarm Configuration
- Metric: CPUUtilization
- Statistic: Average
- Period: 5 minutes
- Threshold: Greater than 70%
- Notification: Amazon SNS email

## Validation and Testing
- Verified EC2 CPU utilization metrics in CloudWatch.
- Created a CloudWatch alarm with a 70% CPU threshold.
- Verified that the alarm reached the OK state.
- Confirmed SNS email subscription.
- Tested SNS email delivery by publishing a test message.
- Actual high-CPU alarm triggering remains a future improvement.

## Outcome
Implemented an AWS monitoring and alerting solution to monitor EC2 CPU utilization and deliver email notifications through Amazon SNS.

## Future Improvements
- Generate CPU load to test actual CloudWatch alarm transitions.
- Create a CloudWatch dashboard.
- Add monitoring for additional EC2 metrics.
