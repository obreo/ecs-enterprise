# ECS Enterprise: Scalable Dynamic ECS Infrastructure with GitOps

This project provides a complete blueprint for setting up and managing an enterprise-grade AWS ECS cluster using **Terraform** and a **GitOps-driven workflow**.

The goal is to automate the entire lifecycle—from infrastructure provisioning to application deployment—ensuring **security**, **scalability**, and **reliability**. It demonstrates how to deploy a scalable ECS infrastructure that dynamically supports multiple capacity providers (**EC2**, **Fargate**, **Spot**) and manages a multi-environment architecture (**development**, **staging**, **production**) with isolated state files.

---

## Architecture Overview

![Architecture](architecture.png)

This project is structured into three distinct, automated components that build upon each other:

1. **VPC Infrastructure**: The foundational network layer.
2. **ECS Infrastructure**: The core cluster and service layer.
3. **Application Delivery**: The CI/CD pipeline for deploying containerized applications.

Together, these components form an integrated workflow that enables teams to manage both their **infrastructure (IaC)** and **applications (CI/CD)** in a secure, scalable, and production-ready manner.

---

## Key Features

- **Multi-Environment GitOps**: Uses GitHub Actions and OIDC to manage separate, isolated development, staging, and production environments.
- **Dynamic Cluster Provisioning**: Easily configure the ECS cluster to run on EC2, Fargate, or Spot instances via environment variables.
- **Complete IaC**: Provisions all necessary AWS resources, including:
  - VPCs and subnets
  - NAT & Internet Gateways
  - Application Load Balancers (ALB)
  - IAM Roles (Task, Execution)
  - Auto Scaling Groups
  - ECS Service definitions
- **Automated Application CI/CD**: A sample GitHub Actions workflow that automates building, testing, pushing to ECR, and deploying new container versions to ECS.
- **Secrets Management**: Integrates with AWS SSM Parameter Store and S3 for secure handling of application secrets and `.env` files.

---

## How It Works: The 3-Part Infrastructure

### 1. VPC Infrastructure (IaC)

This repository provides the Terraform Infrastructure as Code (IaC) for deploying a robust, multi-AZ VPC architecture tailored for an AWS ECS cluster.

The module provisions:
- Two public and two private subnets across multiple Availability Zones
- NAT Gateways and Internet Gateways
- Security groups and route tables

A core feature is its **GitOps integration** using **GitHub Actions** and **OpenID Connect (OIDC)** for secure, automated deployments without long-lived credentials.

---

### 2. ECS Infrastructure (IaC)

This repository provides the IaC for deploying a dynamic, multi-environment AWS ECS cluster using the official [AWS ECS community module](https://github.com/terraform-aws-modules/terraform-aws-ecs).

The infrastructure supports:
- Application Load Balancer (ALB)
- IAM roles for ECS Task and Execution
- EC2 Auto Scaling Groups (for EC2 capacity provider)
- ECS Service definitions with load balancing

A `Base/` directory manages shared resources (e.g., Lambda functions for Blue/Green testing) with a **separate state file**, enabling modular, reusable components across environments.

---

### 3. Application Delivery (CI/CD)

This repository defines the CI/CD pipeline for deploying containerized applications to ECS.

The GitHub Actions workflow executes the following steps:

1. Clones the application source repository.
2. Fetches secrets from AWS SSM Parameter Store and writes them to a `.env` file.
3. Builds the Docker image and pushes it to the configured ECR repository.
4. Uploads the `.env` file to a secure, private S3 bucket (for use by ECS tasks).
5. Creates a new ECS Task Definition version pointing to the updated image.
6. Updates the ECS Service to roll out the new task definition with zero downtime (via rolling update).

> ✅ Triggered automatically on `git push` to the main branch—true GitOps in action.

---

## Getting Started

### Prerequisites

- [Terraform](https://www.terraform.io/downloads) (latest stable version)
- [AWS CLI](https://aws.amazon.com/cli/) (configured with appropriate permissions)
- **Private S3 Bucket**: A secure S3 bucket to store Terraform state files for each environment. Your AWS user/role must have:
  - `s3:PutObject`
  - `s3:GetObject`
  - `s3:ListBucket`

---

### Deployment

The infrastructure must be deployed in **phased order**, starting with the network layer.

#### 1. Configure Backend & Variables

For each component (`VPC/`, `ECS/`) and environment (`dev`, `stage`, `prod`):

- Edit `environments/ENV/backend.tfvars` to point to your S3 state bucket.
- Edit `environments/ENV/variables.tfvars` with environment-specific settings (e.g., VPC CIDR, instance types, region).

> Replace `ENV` with `dev`, `stage`, or `prod` as needed.

#### 2. Deploy the VPC

```bash
cd VPC/

# Initialize Terraform with backend config
terraform init -backend-config="environments/ENV/backend.tfvars"

# Plan the deployment
terraform plan -var-file="environments/ENV/variables.tfvars" -out=tfplan

# Apply the plan
terraform apply "tfplan"
```

#### 3. Deploy ECS Cluster

```bash
cd ECS/

# (Optional) Deploy Base resources first (if using Blue/Green)
terraform -chdir=Base/ init -backend-config="../environments/Base/backend.tfvars"
terraform plan -var-file="../environments/Base/variables.tfvars" -out=tfplan
terraform apply "tfplan"

# Initialize for target environment
terraform init -backend-config="environments/ENV/backend.tfvars"

# Plan and apply
terraform plan -var-file="environments/ENV/variables.tfvars" -out=tfplan
terraform apply "tfplan"
```

#### 4. Run the Application Pipeline

Once the infrastructure is live:

* Push code changes to the Application/ repository’s main branch.

* GitHub Actions will automatically:
    * Build the Docker image
    * Push to ECR
    * Update the ECS service