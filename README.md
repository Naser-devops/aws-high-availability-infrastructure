# AWS High-Availability & Secure Web Architecture

An enterprise-grade, highly available, and secure cloud infrastructure deployed on **Amazon Web Services (AWS)** using a custom **VPC**, **Application Load Balancer (ALB)**, and **Auto Scaling Group (ASG)** across multiple Availability Zones.

---

## 📐 Architecture Overview

The architecture is built with a focus on defense-in-depth security and continuous service availability:
- **Custom VPC** with isolated Public and Private Subnets across 2 AZs.
- **Internet Gateway (IGW)** attached to allow public-facing communications.
- **Application Load Balancer (ALB)** deployed in Public Subnets to distribute incoming HTTP traffic.
- **Auto Scaling Group (ASG)** operating within Private Subnets to launch auto-healing EC2 instances without direct public IPs.
- **Strict Security Groups** ensuring EC2 instances accept traffic *only* from the ALB.

---

## 🛠 Infrastructure Setup & Verification

### 1. VPC Configuration
Created a custom VPC (`production-vpc`) with `10.0.0.0/16` CIDR, DNS Hostnames enabled, and S3 Public Access Blocked.

![VPC Setup](vpc.png)

---

### 2. Subnet Allocation
Provisioned 4 Subnets (2 Public & 2 Private) evenly split across two Availability Zones (`us-east-2a` and `us-east-2b`).

![Subnet Setup](subnet.png)

---

### 3. Internet Gateway
Attached `project-igw` to the `production-vpc` for public routing capabilities.

![Internet Gateway](igw.png)

---

### 4. EC2 Private Instances
Launched web server instances isolated in Private Subnets with **no Public IPv4 address assigned**.

![EC2 Instances](ec2%201.png)

---

### 5. Application Load Balancer (ALB)
Deployed active `alb-public` across multiple AZs forwarding port 80 traffic to the target group.

![Load Balancer Active](load%20balance.png)
![Load Balancer Configuration](load%20balance%202.png)

---

### 6. Target Group & Health Checks
Configured `web-servers-tg` with active EC2 targets showing **4 Healthy** instances.

![Target Group](tg.png)
![Target Group Healthy Status](tg2.png)

---

### 7. Launch Template & Auto Scaling Group
Created `project-web-lt` Launch Template and connected it to `web-servers-asg` maintaining desired capacity with healthy targets.

![Launch Template](lt.png)
![Auto Scaling Group](asg.png)

---

### 8. Security Group Rules
Configured strict inbound and outbound security rules for both ALB (`alb-sg`) and isolated private servers (`private-web-sg`).

![ALB Security Group Outbound](alb.png)
![Private Web Security Group Inbound](alb2.png)

---

### 9. Web Server Deployment Verification
Verified local web server response directly via terminal command outputs.

![Terminal Verification](aws1.png)

---

## 🚀 Key Features Achieved
- **Zero Public Exposure for Compute Layer:** Private subnet placement ensures maximum security.
- **Fault Tolerance:** Distributed across multiple Availability Zones.
- **Scalability & Self-Healing:** Auto Scaling automatically replaces or scales instances based on demand.
