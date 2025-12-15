# VProfile Java Web Application – AWS Deployment

This repository contains the **VProfile Java web application** and the architecture used to deploy it on **AWS**.  
The project follows a **multi-tier architecture** using EC2, ELB, S3, Route 53, and separate security groups to ensure **high availability, scalability, and security**.

---

## 📌 AWS Architecture Overview

The application is deployed on AWS using:

- **EC2 Instances** for App, DB, Cache, and Message Broker  
- **Application Load Balancer (ALB)** for routing and traffic distribution  
- **S3 Bucket** for storing artifacts (WAR files, backups, static assets)  
- **Route 53** for DNS management  
- **Dedicated Security Groups** for each tier  
- **Single SSH Key Pair** for secure access to all instances  

---

## 📌 Architecture Diagram
<img width="958" height="561" alt="Screenshot (86)" src="https://github.com/user-attachments/assets/079d16e1-7fb5-4cde-9b02-cec014d7ff4a" />

**

---

## 📌 Security Group Design

The deployment uses **three-layer security separation**:

### 1. ELB Security Group
- **Inbound**:  
  - HTTP (80)  
  - HTTPS (443)  
- **Outbound**: All traffic  
- **Purpose**: Expose only ALB to the internet  

### 2. App Security Group (Tomcat ASG)
- **Inbound**:  
  - Port 8080 (Tomcat) from ELB SG  
- **Outbound**:  
  - MySQL  
  - Memcache  
  - RabbitMQ  
- **Purpose**: Protect application layer and allow only ALB traffic  

### 3. Backend Security Group
Used by: **MySQL, Memcache, RabbitMQ**

| Service   | Port(s)     | Allowed From |
|-----------|-------------|--------------|
| MySQL     | 3306        | App SG       |
| Memcache  | 11211 (TCP) | App SG       |
| Memcache  | 11111 (UDP) | App SG       |
| RabbitMQ  | 5672 (TCP)  | App SG       |

- **Outbound**: All traffic  
- **Purpose**: Protect database and internal services from public access  

---

## 📌 EC2 Infrastructure

Four EC2 instances are created (or scaled via ASG):

| Component        | Hostname | Responsibility              |
|------------------|----------|-----------------------------|
| Tomcat           | app01    | Runs Java application       |
| MySQL Database   | db01     | Stores application data     |
| Memcache         | mc01     | Database caching            |
| RabbitMQ         | rmq01    | Message broker for app events |

**Notes:**
- All four VMs use the same SSH key pair  
- Same backend security group (except Tomcat)  
- Private IPs registered in Route 53 Private Hosted Zone  

---

## 📌 S3 Bucket (Artifacts Storage)

An **S3 bucket** is used for:

- Storing WAR files built from CI/CD  
- Storing static files  
- Hosting database backups  
- Versioning artifacts  
- Providing artifacts to Tomcat during deployment  

**Example bucket:** `vprofile-artifacts`

---

## 📌 Route 53 Configuration

### Public Route 53
- Domain purchased via GoDaddy   
- DNS record maps:  
  - `vprofile.hkyy.com` → ALB DNS Endpoint  

### Private Route 53
Internal DNS entries created:  
- `db01` → Private IP  
- `mc01` → Private IP  
- `rmq01` → Private IP  

---

## 📌 Deployment Workflow
![alt text](<Screenshot (86).png>)
1. **Build Artifact**  
   - CI pipeline or local Maven build generates:  
     `vprofile-v2.war`


2. **Upload to S3**  
   - WAR file is uploaded to the artifact bucket.


3. **Tomcat Deployment**  
   - Bash automation script:  

     - Downloads latest WAR from S3  
     - Replaces `ROOT.war`  
     - Restarts Tomcat service  

4. **Backend VMs Provisioning**  
   - Bash provisioning scripts automatically:  
     - Configure MySQL schema & user  
     - Enable Memcache  
     - Configure RabbitMQ  
     - Apply firewall rules  
     - Set systemd services  
     - Apply application config files  

5. **Load Balancer**  
   - ALB receives requests and forwards to Tomcat ASG on port 8080.  

---

## ✔ Deployment Complete

Your AWS deployment now includes:

- **Application Layer** – Tomcat Auto Scaling Group  
- **Database Layer** – MySQL  
- **Cache Layer** – Memcache  
- **Messaging Layer** – RabbitMQ  
- **Storage Layer** – S3  
- **Networking Layer** – ALB + Route 53  
- **Security Isolation** – 3 Security Groups  

- **DNS** – Private & Public Zones  


---


