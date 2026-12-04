AWS Data Protection, Encryption & Privacy Compliance Project
Project Overview
The AWS Data Protection, Encryption & Privacy Compliance Project is a cloud security project focused on protecting data stored in Amazon Web Services (AWS), managing access permissions, monitoring cloud activities, and detecting potentially risky configuration changes.
The project demonstrates how AWS security services can work together to improve data protection, strengthen access control, provide audit visibility, and support security incident response.
The implementation follows a cost-aware approach using available AWS account resources and permissions.
Project Objectives
Protect sensitive data stored in Amazon S3.
Apply encryption at rest and enforce secure HTTPS communication.
Configure Identity and Access Management (IAM) based on the principle of least privilege.
Monitor AWS activities and resource configurations.
Detect suspicious or security-sensitive API events.
Build an event-driven security alerting and response workflow.
Test security configurations and document the results.
Project Architecture
The project combines several AWS security services, each serving a specific purpose.
Main Security Workflow
AWS CloudTrail
      |
      v
Amazon EventBridge
      |
      v
AWS Lambda
      |
      v
Amazon SNS
      |
      v
Email Notification
Architecture Components
AWS Service
Purpose
Amazon S3
Secure data storage and bucket protection
AWS KMS / S3 Encryption
Encryption concepts and data protection
Amazon VPC
Network isolation and infrastructure organization
AWS IAM
Identity and access management
AWS CloudTrail
Recording and auditing AWS API activity
AWS Config
Resource inventory and configuration monitoring
Amazon CloudWatch
Monitoring metrics, dashboards, and alarms
Amazon EventBridge
Detecting and routing security-related events
AWS Lambda
Analyzing events and classifying their severity
Amazon SNS
Delivering security alerts through email
Project Implementation
1. Network Infrastructure
Created a dedicated VPC.
Configured public and private subnets.
Created and attached an Internet Gateway.
Configured public and private route tables.
Created a Security Group to control network traffic.
2. Data Protection – Amazon S3
Created and configured S3 buckets for project testing.
Enabled S3 Block Public Access.
Applied server-side encryption using SSE-S3.
Configured HTTPS enforcement through a bucket policy.
Tested anonymous access to verify that public access was denied.
3. Identity & Access Management – IAM
Created and configured IAM test users.
Assigned permissions using IAM policies.
Applied the principle of least privilege.
Tested access permissions and verified allowed and denied operations.
4. Monitoring & Auditing
Configured AWS CloudTrail to record management events.
Enabled AWS Config resource recording.
Monitored S3 metrics using Amazon CloudWatch.
Created a security monitoring dashboard.
Configured an S3 object-count alarm.
5. Automated Incident Response
Implemented an event-driven security alerting workflow:
CloudTrail records security-related API activity.
EventBridge detects selected IAM and S3 events.
Lambda analyzes the event and assigns a severity level.
Amazon SNS sends an email notification.
Successful Security Test:
A real S3 bucket policy change (PutBucketPolicy) was performed as a test. The event was recorded by CloudTrail, detected by EventBridge, analyzed by Lambda, and successfully delivered as a HIGH severity email alert through SNS.
Response Strategy:
The project uses alerting and analytical response rather than automatic corrective actions. This approach allows a human administrator to review security events before taking action, reducing the risk of false positives and unintended service disruption.
6. Security Testing
Tested anonymous access to an S3 bucket.
Verified that unauthorized public access was denied.
Tested S3 bucket policy change detection.
Verified the complete CloudTrail → EventBridge → Lambda → SNS workflow.
Documented test results and supporting screenshots.
Five-Week Project Timeline

The project was organized into five weeks to distribute implementation, testing, and documentation tasks.
Week
Main Focus
Activities & Deliverables
Week 1
Planning & Network Infrastructure
Defined project scope, designed the architecture, created the VPC, subnets, Internet Gateway, route tables, and Security Groups.
Week 2
Data Protection & IAM
Configured S3 security, encryption, Block Public Access, HTTPS enforcement, IAM users, policies, and access testing.
Week 3
Monitoring & Auditing
Configured CloudTrail, AWS Config, CloudWatch dashboards, metrics, and alarms.
Week 4
Automated Incident Response
Created EventBridge rules, Lambda function, SNS topic, email subscription, and tested the security alert workflow.
Week 5
Security Testing & Final Documentation
Performed unauthorized access and incident simulation tests, reviewed evidence, documented limitations, and prepared the final report and project presentation.
Team Organization
The project was developed by a five-member team. Responsibilities were distributed across the main technical workstreams:
Member 1 – S3 Data Protection: S3 configuration, encryption, bucket security, and data lifecycle concepts.
Member 2 – Encryption & IAM: Encryption concepts, IAM policies, access control, and permission testing.
Member 3 – Monitoring & Auditing: CloudTrail, AWS Config, CloudWatch, and monitoring evidence.
Member 4 – Network Infrastructure: VPC, subnets, route tables, Internet Gateway, and Security Groups.
Member 5 – Incident Response & Integration: EventBridge, Lambda, SNS, security event testing, and integration documentation.
All team members contributed to project integration, testing, documentation, and final review.
Additional Security Services & Limitations
AWS GuardDuty and Amazon Macie were considered as additional security services:
Amazon GuardDuty: Intended to provide threat detection and identify potentially malicious activity.
Amazon Macie: Intended to discover and help protect sensitive data stored in Amazon S3.
However, these services were not enabled in the project environment because of account-level permission restrictions and cost considerations.
They are documented as planned future enhancements and are not presented as implemented or tested components.
Project Results
The project successfully demonstrated:
Secure S3 bucket configuration and encryption.
Protection against anonymous public access.
IAM-based access control and permission testing.
AWS activity logging and resource configuration monitoring.
CloudWatch dashboards and metric alarms.
Event-driven security detection and email notifications.
Successful end-to-end detection and alerting for an S3 bucket policy change.
Future Enhancements
Enable Amazon GuardDuty for continuous threat detection.
Integrate Amazon Macie for sensitive data discovery.
Develop more advanced security monitoring and alerting rules.
Implement carefully controlled automated remediation.
Improve IAM execution roles using more restrictive permissions.
Expand security testing and compliance monitoring.
Technologies Used
Amazon Web Services (AWS)
Amazon S3
AWS IAM
Amazon VPC
AWS CloudTrail
AWS Config
Amazon CloudWatch
Amazon EventBridge
AWS Lambda
Amazon SNS
Python (Boto3)
JSON Event Patterns
References
AWS Documentation
Amazon S3 User Guide
AWS IAM Documentation
Amazon VPC Documentation
AWS CloudTrail Documentation
AWS Config Documentation
Amazon CloudWatch Documentation
Amazon EventBridge Documentation
AWS Lambda Documentation
Amazon SNS Documentation
Project Track: AWS Security – Cloud Computing
Project Name: AWS Data Protection, Encryption & Privacy Compliance Project
Team Size: 5 Members
Project Duration: 5 Weeks
