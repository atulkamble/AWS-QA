🔹 1. AWS Basics & Introduction

Q1. What is AWS, and why is it widely used?
A1. AWS (Amazon Web Services) is a leading cloud platform offering on-demand compute, storage, networking, and managed services. It’s used because of scalability, pay-as-you-go pricing, global reach, and integration with DevOps tools.

Q2. What are the types of cloud models?
A2.

Public Cloud: Fully managed by provider (AWS, Azure).

Private Cloud: Dedicated environment (on-premise or hosted).

Hybrid Cloud: Combination of public + private.

Multi-Cloud: Using services from multiple providers.

Q3. What are AWS prerequisites for hands-on?
A3. An AWS Free-Tier account, valid email/credit card, SSH client (Putty/terminal), and basic Linux/Windows knowledge.

🔹 2. EC2

Q4. How do you launch an EC2 Linux instance and connect via SSH?
A4. Steps:

Go to EC2 Console → Launch Instance.

Choose Amazon Linux/Ubuntu AMI.

Select instance type (t2.micro for free tier).

Create/select key pair (PEM file).

Configure security group → allow SSH (22).

Connect: ssh -i key.pem ec2-user@<public-ip>

Q5. What’s the use of Putty and Puttygen?
A5. Putty is a Windows SSH client. Puttygen converts PEM keys to PPK format for Putty to use.

Q6. What is Elastic IP in AWS?
A6. A static IPv4 address you can attach to an EC2 instance, useful for consistent access even if the instance restarts.

🔹 3. S3 & CLI

Q7. How do you create an S3 bucket using AWS CLI?
A7.

aws s3 mb s3://my-bucket-name


Q8. How do you host a static website on S3?
A8.

Create bucket.

Upload files.

Enable static website hosting in bucket properties.

Set bucket policy for public read.

Access via endpoint URL.

Q9. Common AWS CLI commands for S3?
A9.

aws s3 ls → list buckets

aws s3 cp file.txt s3://bucket/ → upload file

aws s3 sync . s3://bucket/ → sync folder

🔹 4. Databases

Q10. What is Amazon RDS?
A10. A managed relational database service supporting MySQL, PostgreSQL, MariaDB, Oracle, and SQL Server. AWS manages backups, patching, and scaling.

Q11. How can you connect RDS with SQLectron?
A11. Provide RDS endpoint, port, username, and password in SQLectron client.

🔹 5. Webserver Projects

Q12. How to deploy Apache + MySQL on Amazon Linux?
A12.

sudo yum update -y
sudo yum install httpd mariadb-server -y
sudo systemctl enable httpd mariadb
sudo systemctl start httpd mariadb


Q13. How is setup different on Ubuntu?
A13. Use apt instead of yum, e.g.,

sudo apt update
sudo apt install apache2 mysql-server -y

🔹 6. Messaging & Queues

Q14. What is AWS SNS vs SQS?
A14.

SNS (Simple Notification Service): Pub/Sub messaging, push model. Sends messages to multiple subscribers (Email, SMS, Lambda, SQS).

SQS (Simple Queue Service): Queue-based, pull model. Ensures message durability and decoupling between producer & consumer.

🔹 7. Load Balancing & Scaling

Q15. Difference between Load Balancer and Auto Scaling?
A15.

Load Balancer: Distributes incoming traffic across multiple targets (EC2s).

Auto Scaling Group (ASG): Automatically increases/decreases instances based on demand.

Q16. Scenario: How do you design a fault-tolerant web app?
A16. Use ASG across 2+ AZs + ALB + RDS Multi-AZ + S3 for static files.

🔹 8. Docker on AWS

Q17. How to install Docker on EC2?
A17.

sudo yum update -y
sudo amazon-linux-extras install docker -y
sudo systemctl enable docker
sudo systemctl start docker


Q18. Deploy Nginx container?
A18.

sudo docker run -d -p 80:80 nginx

🔹 9. Storage & Monitoring

Q19. What’s the difference between EBS and EFS?
A19.

EBS: Block storage, attached to one instance, persistent.

EFS: Managed NFS file storage, shared across multiple instances.

Q20. What can CloudWatch monitor?
A20. Metrics (CPU, memory, network), logs, alarms, dashboards.

🔹 10. Networking

Q21. What is a VPC?
A21. A Virtual Private Cloud – logically isolated network within AWS where you can define IP ranges, subnets, route tables, and security groups.

Q22. What’s the difference between SG and NACL?
A22.

SG (Security Group): Instance-level, stateful.

NACL (Network ACL): Subnet-level, stateless.

🔹 11. Advanced AWS Services

Q23. What is Route 53?
A23. AWS DNS and domain registration service, supports routing policies (simple, weighted, latency, failover).

Q24. What is CloudFormation?
A24. IaC (Infrastructure as Code) service to define and provision AWS resources using JSON/YAML templates.

Q25. What is Lambda?
A25. Serverless compute service to run code without managing servers. Supports event-driven execution (e.g., S3 upload triggers).

Q26. What is AWS Systems Manager?
A26. Provides patching, automation, inventory, and secure remote access to EC2/On-prem servers.

Q27. What is AWS Inspector?
A27. Automated security assessment service for EC2 and ECR workloads.

Q28. What is AWS Macie?
A28. Security service that uses ML to discover, classify, and protect sensitive data in S3.

Q29. What is API Gateway?
A29. A fully managed service to create, publish, and secure REST/HTTP/WebSocket APIs at scale.
