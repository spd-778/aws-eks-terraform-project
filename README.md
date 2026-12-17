# 🚀 AWS EKS Cluster Provisioning with Terraform

Provision a production-ready Amazon Elastic Kubernetes Service (EKS) cluster using Terraform Infrastructure as Code (IaC).

---

## 📌 Project Overview

This project demonstrates how to provision an AWS EKS cluster from scratch using Terraform. The infrastructure includes a custom VPC, public and private subnets, Internet Gateway, NAT Gateways, IAM Roles, and managed EKS worker nodes.

The project follows Infrastructure as Code (IaC) best practices and uses a remote Terraform backend with state locking for secure and collaborative infrastructure management.

---

## 🏗️ Architecture

```
                    Internet
                        │
                Internet Gateway
                        │
                 Public Subnets
               ┌────────────────┐
               │ NAT Gateways   │
               └────────────────┘
                        │
               Private Subnets
                        │
               Amazon EKS Cluster
                        │
              Managed Node Group
                        │
               Kubernetes Worker Nodes
```

---

## ⚙️ Technologies Used

- AWS
- Amazon EKS
- Terraform
- AWS VPC
- IAM
- EC2
- NAT Gateway
- Internet Gateway
- Amazon S3
- DynamoDB
- Git
- GitHub

---

## 📂 Project Structure

```
aws-eks-terraform-project/
│
├── backend/
│   ├── main.tf
│   ├── outputs.tf
│   └── tfplan
│
├── modules/
│   ├── eks/
│   │   ├── main.tf
│   │   ├── outputs.tf
│   │   └── variables.tf
│   │
│   └── vpc/
│       ├── main.tf
│       ├── outputs.tf
│       └── variables.tf
│
├── main.tf
├── variables.tf
├── outputs.tf
├── .gitignore
└── README.md
```

---

## 🚀 Features

- Provision Amazon EKS using Terraform
- Modular Terraform architecture
- Custom VPC with public and private subnets
- Internet Gateway and NAT Gateways
- Managed EKS Node Groups
- IAM Roles and Policies
- Remote Terraform State
- State Locking with DynamoDB
- Reusable Terraform Modules

---

## ☁️ Infrastructure Created

### Networking

- Virtual Private Cloud (VPC)
- Internet Gateway
- Public Route Table
- Private Route Tables
- 3 Public Subnets
- 3 Private Subnets
- NAT Gateways

### Security

- IAM Cluster Role
- IAM Node Group Role
- AWS Managed IAM Policies

### Kubernetes

- Amazon EKS Cluster
- Managed Node Group
- Kubernetes Worker Nodes

---

## 🔒 Remote Terraform Backend

Terraform state is securely stored using:

- Amazon S3 Bucket
- DynamoDB Table for State Locking

### Benefits

- Centralized Terraform State
- Team Collaboration
- State Versioning
- Prevents Concurrent Terraform Operations

---

## 📋 Prerequisites

Before deploying this infrastructure, ensure you have:

- AWS Account
- AWS CLI configured
- Terraform (v1.6 or later)
- Git
- kubectl
- IAM User with Administrator permissions

---

## 🔧 Installation

### Clone the Repository

```bash
git clone git@github.com:spd-778/aws-eks-terraform-project.git
```

### Navigate to the Project

```bash
cd aws-eks-terraform-project
```

### Initialize Terraform

```bash
terraform init
```

### Review the Execution Plan

```bash
terraform plan
```

### Deploy the Infrastructure

```bash
terraform apply
```

### Destroy the Infrastructure

```bash
terraform destroy
```

### Cost and Cleanup Note

This project creates real AWS resources — an EKS cluster, EC2 worker nodes, and NAT Gateways — and AWS charges for them while they are running. It is not a free-tier-only setup. Run `terraform plan` and review what will be created before you apply, and run `terraform destroy` as soon as you are done testing so you are not paying for infrastructure you are not using.

Note that `terraform destroy` removes the cluster and networking managed by the root configuration. The S3 bucket and DynamoDB table used for the remote state backend are set up separately (see `backend/`), so check those in your AWS account and remove them yourself if you no longer need them.

---

## 📈 Future Improvements

- Helm Integration
- AWS Load Balancer Controller
- Metrics Server
- Prometheus & Grafana Monitoring
- ArgoCD for GitOps
- GitHub Actions CI/CD Pipeline
- Cluster Autoscaler
- External DNS
- AWS ECR Integration

---

## 📚 Learning Outcomes

This project helped strengthen my understanding of:

- Infrastructure as Code (IaC)
- Terraform Modules
- Remote State Management
- AWS Networking
- Amazon EKS
- Kubernetes Cluster Provisioning
- IAM Best Practices
- Git Version Control
- Cloud Infrastructure Automation

---

## 👩‍💻 Author

**Sai Prathyusha Danthuluri**

DevOps Engineer | AWS | Terraform | Kubernetes | Linux | Docker

**GitHub:**  
https://github.com/spd-778

**LinkedIn:**  
https://www.linkedin.com/in/sai-prathyusha-danthuluri-15182b20b

