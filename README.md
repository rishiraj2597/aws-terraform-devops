# AWS Terraform DevOps Platform

## Overview

This project demonstrates Infrastructure as Code (IaC) implementation on AWS using Terraform. The project focuses on automating cloud infrastructure provisioning, network configuration, security controls, and deployment best practices commonly used in DevOps environments.

The objective is to gain hands-on experience with AWS services, Terraform automation, cloud networking, and scalable infrastructure deployment while following industry-standard architecture patterns.

---

## Architecture

The infrastructure follows a three-tier architecture pattern consisting of:

### Network Layer

* Amazon VPC
* Public and Private Subnets
* Internet Gateway
* NAT Gateway
* Route Tables

### Application Layer

* EC2 Instances
* Auto Scaling Group
* Application Load Balancer

### Database Layer

* Amazon RDS
* Private Database Subnets
* Security Group Isolation

---

## Technologies Used

| Category               | Technologies               |
| ---------------------- | -------------------------- |
| Cloud Platform         | AWS                        |
| Infrastructure as Code | Terraform                  |
| Compute                | EC2                        |
| Networking             | VPC, Subnets, Route Tables |
| Load Balancing         | Application Load Balancer  |
| Database               | Amazon RDS                 |
| Security               | IAM, Security Groups       |
| Operating System       | Linux                      |

---

## Features

### Infrastructure Automation

* Automated AWS resource provisioning using Terraform
* Reusable and modular infrastructure code
* Version-controlled infrastructure management

### Networking

* Multi-tier VPC architecture
* Public and private subnet segregation
* Secure routing configuration

### Security

* Security group based access control
* Private database deployment
* Controlled network communication between tiers

### Scalability

* Load-balanced application tier
* Auto Scaling support
* Highly available architecture design

---

## Project Structure

```text
aws-terraform-devops
├── Compute
├── Environments
├── Ingress
├── Network
├── Security_Groups
├── Storage
├── .github
└── README.md
```

---

## Deployment Steps

### Clone Repository

```bash
git clone https://github.com/rishiraj2597/aws-terraform-devops.git
cd aws-terraform-devops
```

### Initialize Terraform

```bash
terraform init
```

### Validate Configuration

```bash
terraform validate
```

### Review Infrastructure Plan

```bash
terraform plan
```

### Deploy Infrastructure

```bash
terraform apply
```

---

## Learning Outcomes

Through this project I gained practical experience with:

* Terraform Infrastructure as Code
* AWS Networking Fundamentals
* VPC Design and Configuration
* Security Group Management
* EC2 and RDS Provisioning
* Load Balancer Configuration
* Cloud Infrastructure Automation
* DevOps Infrastructure Management

