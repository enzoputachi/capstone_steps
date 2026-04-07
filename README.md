# TaskApp Capstone — AWS Kubernetes Deployment Guide

A step-by-step guide to deploying TaskApp on AWS using Terraform, Kops, and Kubernetes.

---

## Overview

This guide walks you through deploying a production-grade application on AWS Kubernetes from scratch — no prior Terraform or Kubernetes experience required.

### The 6-Phase Plan

```
PHASE 1 — Tools & Domain Setup        (Day 1–2)
    ↓
PHASE 2 — Build AWS Network (Terraform) (Day 3–5)
    ↓
PHASE 3 — Create Kubernetes Cluster (Kops) (Day 6–9)
    ↓
PHASE 4 — Deploy TaskApp onto the Cluster (Day 10–14)
    ↓
PHASE 5 — Connect Domain + HTTPS        (Day 15–17)
    ↓
PHASE 6 — Security, Docs & Cleanup      (Day 18–21)
```

---

## Prerequisites

| Skill | Required Level |
|---|---|
| AWS basics | ✅ Already have account |
| Terminal / Linux | ✅ Comfortable |
| Terraform | ❌ Will learn |
| Kubernetes / Kops | ❌ Will learn |

---

## Phase 1 — Tool Installation & Project Setup

### Required Tools

| Tool | Purpose |
|---|---|
| AWS CLI | Talk to AWS from the terminal |
| Terraform | Build cloud resources from `.tf` files |
| Kops | Create and manage your Kubernetes cluster |
| kubectl | Control your Kubernetes cluster |

---

### Step 1 — Update Your System

```bash
sudo apt update && sudo apt upgrade -y
```

---

### Step 2 — Install AWS CLI

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

Verify:

```bash
aws --version
# Expected: aws-cli/2.x.x ...
```

---

### Step 3 — Configure AWS CLI

You need an **IAM user with programmatic access** — not your root account.

1. Go to **AWS Console → IAM → Users → Create User**
2. Username: `taskapp-admin`
3. Attach policy: `AdministratorAccess`
4. Go to the user → **Security credentials → Create access key**
5. Select **CLI** as the use case
6. **Download the CSV** — the secret key is only shown once

Then configure in your terminal:

```bash
aws configure
# AWS Access Key ID:     <paste your key>
# AWS Secret Access Key: <paste your secret>
# Default region name:   us-east-1
# Default output format: json
```

Verify:

```bash
aws sts get-caller-identity
# Expected: your account ID and username
```

---

### Step 4 — Install Terraform

```bash
sudo apt install -y gnupg software-properties-common

wget -O- https://apt.releases.hashicorp.com/gpg | \
  gpg --dearmor | \
  sudo tee /usr/share/keyrings/hashicorp-archive-keyring.gpg > /dev/null

echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] \
  https://apt.releases.hashicorp.com $(lsb_release -cs) main" | \
  sudo tee /etc/apt/sources.list.d/hashicorp.list

sudo apt update && sudo apt install terraform -y
```

Verify:

```bash
terraform -version
# Expected: Terraform v1.x.x
```

---

### Step 5 — Install Kops

```bash
curl -Lo kops https://github.com/kubernetes/kops/releases/download/$(curl -s https://api.github.com/repos/kubernetes/kops/releases/latest | grep tag_name | cut -d '"' -f 4)/kops-linux-amd64

chmod +x kops
sudo mv kops /usr/local/bin/kops
```

Verify:

```bash
kops version
# Expected: Version x.x.x
```

---

### Step 6 — Install kubectl

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

chmod +x kubectl
sudo mv kubectl /usr/local/bin/kubectl
```

Verify:

```bash
kubectl version --client
# Expected: Client Version: v1.x.x
```

---

### Step 7 — Install unzip (if missing)

```bash
sudo apt install unzip -y
```

---

### Step 8 — Buy a Domain Name

Go to [Namecheap.com](https://namecheap.com) and purchase a `.com` or `.net` domain — something like `yourname-taskapp.com`. This costs roughly **$10–13/year**.

> You don't need to configure anything on Namecheap yet. We'll point it to AWS Route 53 in Phase 5.

---

### Step 9 — Create Project Folder Structure

```bash
mkdir -p ~/taskapp-capstone/{terraform/modules/{vpc,iam,dns},kops,k8s/{base,overlays/production},scripts,docs,ansible}
cd ~/taskapp-capstone
git init
```

Create a `.gitignore` immediately to prevent secrets from being committed:

```bash
cat > .gitignore << 'EOF'
# Terraform
*.tfstate
*.tfstate.*
*.tfstate.backup
.terraform/
.terraform.lock.hcl
*.tfvars
!example.tfvars

# Secrets
*.pem
*.key
secrets/
.env

# Kops
kops/secrets/

# OS
.DS_Store
EOF
```

```bash
git add .gitignore
git commit -m "initial: project structure and gitignore"
```

---

### ✅ Phase 1 Checklist

Run this to confirm everything is installed correctly:

```bash
echo "=== Checking all tools ===" && \
aws --version && \
terraform -version && \
kops version && \
kubectl version --client && \
aws sts get-caller-identity
```

All 5 commands should return version info or account info without errors.

---

## Phase 2 — Build Your AWS Network (Terraform)

### Why This Comes First

The VPC is the foundation — Kubernetes nodes need a VPC to live in, private subnets to stay unexposed, and NAT Gateways to reach the internet. Kops also requires the VPC to already exist before creating the cluster.

> Think of it this way: **the VPC is the land, everything else is buildings on that land.**

### What Terraform Will Build

```
AWS
└── VPC (10.0.0.0/16)
    ├── Public Subnet AZ-a  (10.0.1.0/24)  ← Load balancer lives here
    ├── Public Subnet AZ-b  (10.0.2.0/24)
    ├── Public Subnet AZ-c  (10.0.3.0/24)
    ├── Private Subnet AZ-a (10.0.4.0/24)  ← Kubernetes nodes live here
    ├── Private Subnet AZ-b (10.0.5.0/24)
    ├── Private Subnet AZ-c (10.0.6.0/24)
    ├── Internet Gateway     ← Public subnets reach the internet here
    ├── NAT Gateway AZ-a     ← Private nodes use this to reach the internet
    ├── NAT Gateway AZ-b
    └── NAT Gateway AZ-c
```

---

### Step 1 — Create S3 Bucket for Terraform Remote State

Before writing any Terraform, create an S3 bucket for the state file and a DynamoDB table to prevent concurrent runs.

First, get your account ID:

```bash
aws sts get-caller-identity --query Account --output text
```

Then run these commands, replacing `YOUR_ACCOUNT_ID` with the actual value:

```bash
# Create the S3 bucket
aws s3api create-bucket \
  --bucket taskapp-terraform-state-YOUR_ACCOUNT_ID \
  --region us-east-1

# Enable versioning (allows recovery of old state files)
aws s3api put-bucket-versioning \
  --bucket taskapp-terraform-state-YOUR_ACCOUNT_ID \
  --versioning-configuration Status=Enabled

# Enable encryption
aws s3api put-bucket-encryption \
  --bucket taskapp-terraform-state-YOUR_ACCOUNT_ID \
  --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'

# Create DynamoDB table for state locking
aws dynamodb create-table \
  --table-name taskapp-terraform-locks \
  --attribute-definitions AttributeName=LockID,AttributeType=S \
  --key-schema AttributeName=LockID,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST \
  --region us-east-1
```

---

### Step 2 — Write the VPC Module

```bash
cd ~/taskapp-capstone/terraform
```

**`modules/vpc/variables.tf`**

```bash
cat > modules/vpc/variables.tf << 'EOF'
variable "vpc_cidr" {
  description = "CIDR block for the VPC"
  type        = string
  default     = "10.0.0.0/16"
}

variable "project_name" {
  description = "Name prefix for all resources"
  type        = string
}

variable "environment" {
  description = "Environment name"
  type        = string
  default     = "production"
}

variable "availability_zones" {
  description = "List of availability zones"
  type        = list(string)
  default     = ["us-east-1a", "us-east-1b", "us-east-1c"]
}

variable "public_subnet_cidrs" {
  description = "CIDR blocks for public subnets"
  type        = list(string)
  default     = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
}

variable "private_subnet_cidrs" {
  description = "CIDR blocks for private subnets"
  type        = list(string)
  default     = ["10.0.4.0/24", "10.0.5.0/24", "10.0.6.0/24"]
}
EOF
```

**`modules/vpc/main.tf`**

```bash
cat > modules/vpc/main.tf << 'EOF'
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name        = "${var.project_name}-vpc"
    Environment = var.environment
    "kubernetes.io/cluster/${var.project_name}" = "shared"
  }
}

resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name        = "${var.project_name}-igw"
    Environment = var.environment
  }
}

resource "aws_subnet" "public" {
  count             = length(var.availability_zones)
  vpc_id            = aws_vpc.main.id
  cidr_block        = var.public_subnet_cidrs[count.index]
  availability_zone = var.availability_zones[count.index]

  map_public_ip_on_launch = true

  tags = {
    Name                     = "${var.project_name}-public-${var.availability_zones[count.index]}"
    Environment              = var.environment
    Type                     = "public"
    "kubernetes.io/role/elb" = "1"
  }
}

resource "aws_subnet" "private" {
  count             = length(var.availability_zones)
  vpc_id            = aws_vpc.main.id
  cidr_block        = var.private_subnet_cidrs[count.index]
  availability_zone = var.availability_zones[count.index]

  map_public_ip_on_launch = false

  tags = {
    Name                              = "${var.project_name}-private-${var.availability_zones[count.index]}"
    Environment                       = var.environment
    Type                              = "private"
    "kubernetes.io/role/internal-elb" = "1"
  }
}

resource "aws_eip" "nat" {
  count  = length(var.availability_zones)
  domain = "vpc"

  tags = {
    Name        = "${var.project_name}-nat-eip-${var.availability_zones[count.index]}"
    Environment = var.environment
  }
}

resource "aws_nat_gateway" "main" {
  count         = length(var.availability_zones)
  allocation_id = aws_eip.nat[count.index].id
  subnet_id     = aws_subnet.public[count.index].id

  tags = {
    Name        = "${var.project_name}-nat-${var.availability_zones[count.index]}"
    Environment = var.environment
  }

  depends_on = [aws_internet_gateway.main]
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }

  tags = {
    Name        = "${var.project_name}-public-rt"
    Environment = var.environment
  }
}

resource "aws_route_table" "private" {
  count  = length(var.availability_zones)
  vpc_id = aws_vpc.main.id

  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.main[count.index].id
  }

  tags = {
    Name        = "${var.project_name}-private-rt-${var.availability_zones[count.index]}"
    Environment = var.environment
  }
}

resource "aws_route_table_association" "public" {
  count          = length(var.availability_zones)
  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public.id
}

resource "aws_route_table_association" "private" {
  count          = length(var.availability_zones)
  subnet_id      = aws_subnet.private[count.index].id
  route_table_id = aws_route_table.private[count.index].id
}
EOF
```

**`modules/vpc/outputs.tf`**

```bash
cat > modules/vpc/outputs.tf << 'EOF'
output "vpc_id" {
  description = "The ID of the VPC"
  value       = aws_vpc.main.id
}

output "public_subnet_ids" {
  description = "List of public subnet IDs"
  value       = aws_subnet.public[*].id
}

output "private_subnet_ids" {
  description = "List of private subnet IDs"
  value       = aws_subnet.private[*].id
}

output "nat_gateway_ids" {
  description = "List of NAT Gateway IDs"
  value       = aws_nat_gateway.main[*].id
}

output "vpc_cidr" {
  description = "The CIDR block of the VPC"
  value       = aws_vpc.main.cidr_block
}
EOF
```

---

### Step 3 — Write the IAM Module

**`modules/iam/variables.tf`**

```bash
cat > modules/iam/variables.tf << 'EOF'
variable "project_name" {
  description = "Name prefix for all resources"
  type        = string
}
EOF
```

**`modules/iam/main.tf`**

```bash
cat > modules/iam/main.tf << 'EOF'
resource "aws_iam_user" "kops" {
  name = "${var.project_name}-kops"

  tags = {
    Purpose = "Kops cluster management"
  }
}

resource "aws_iam_access_key" "kops" {
  user = aws_iam_user.kops.name
}

resource "aws_iam_user_policy_attachment" "kops_policies" {
  for_each = toset([
    "arn:aws:iam::aws:policy/AmazonEC2FullAccess",
    "arn:aws:iam::aws:policy/AmazonRoute53FullAccess",
    "arn:aws:iam::aws:policy/AmazonS3FullAccess",
    "arn:aws:iam::aws:policy/IAMFullAccess",
    "arn:aws:iam::aws:policy/AmazonVPCFullAccess"
  ])

  user       = aws_iam_user.kops.name
  policy_arn = each.value
}
EOF
```

**`modules/iam/outputs.tf`**

```bash
cat > modules/iam/outputs.tf << 'EOF'
output "kops_access_key_id" {
  description = "Access key ID for Kops user"
  value       = aws_iam_access_key.kops.id
}

output "kops_secret_access_key" {
  description = "Secret access key for Kops user"
  value       = aws_iam_access_key.kops.secret
  sensitive   = true
}

output "kops_user_arn" {
  description = "ARN of the Kops IAM user"
  value       = aws_iam_user.kops.arn
}
EOF
```

---

### Step 4 — Write the Root Terraform Files

These sit directly in the `terraform/` folder and tie the modules together.

**`main.tf`**

```bash
cat > main.tf << 'EOF'
module "vpc" {
  source       = "./modules/vpc"
  project_name = var.project_name
  environment  = var.environment
}

module "iam" {
  source       = "./modules/iam"
  project_name = var.project_name
}
EOF
```

**`variables.tf`**

```bash
cat > variables.tf << 'EOF'
variable "project_name" {
  description = "Name prefix for all resources"
  type        = string
  default     = "taskapp"
}

variable "environment" {
  description = "Environment name"
  type        = string
  default     = "production"
}

variable "aws_region" {
  description = "AWS region"
  type        = string
  default     = "us-east-1"
}
EOF
```

**`outputs.tf`**

```bash
cat > outputs.tf << 'EOF'
output "vpc_id" {
  value = module.vpc.vpc_id
}

output "public_subnet_ids" {
  value = module.vpc.public_subnet_ids
}

output "private_subnet_ids" {
  value = module.vpc.private_subnet_ids
}

output "kops_access_key_id" {
  value = module.iam.kops_access_key_id
}

output "kops_secret_access_key" {
  value     = module.iam.kops_secret_access_key
  sensitive = true
}
EOF
```

**`providers.tf`**

> ⚠️ Replace `YOUR_ACCOUNT_ID` with your actual AWS account ID before running.

```bash
cat > providers.tf << 'EOF'
terraform {
  required_version = ">= 1.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }

  backend "s3" {
    bucket         = "taskapp-terraform-state-YOUR_ACCOUNT_ID"
    key            = "production/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "taskapp-terraform-locks"
    encrypt        = true
  }
}

provider "aws" {
  region = var.aws_region
}
EOF
```

---

### Step 5 — Run Terraform

```bash
cd ~/taskapp-capstone/terraform

# Download the AWS provider plugin
terraform init

# Preview what will be created — read this carefully before proceeding
terraform plan

# Build everything (takes ~5 minutes, mostly NAT Gateway provisioning)
terraform apply
# Type 'yes' when prompted
```

---

### Step 6 — Save Your Kops Credentials

After `apply` completes, retrieve and store these credentials securely — you'll need them in Phase 3:

```bash
terraform output kops_access_key_id
terraform output -raw kops_secret_access_key
```

---

### Step 7 — Commit Your Work

```bash
cd ~/taskapp-capstone
git add terraform/
git commit -m "feat: add VPC and IAM terraform modules"
```

---

### ✅ Phase 2 Complete

You should now have in AWS:

- A VPC with 3 public and 3 private subnets across 3 availability zones
- An Internet Gateway for public traffic
- 3 NAT Gateways (one per AZ) for private node outbound traffic
- A dedicated Kops IAM user with the required permissions
- Terraform state stored remotely in S3 with locking via DynamoDB

---

## Phases 3–6

Phases 3–6 (Kops cluster creation, app deployment, domain/HTTPS setup, and security hardening) will be added here as they are completed.

---

## Project Structure

```
taskapp-capstone/
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   ├── providers.tf
│   └── modules/
│       ├── vpc/
│       │   ├── main.tf
│       │   ├── variables.tf
│       │   └── outputs.tf
│       ├── iam/
│       │   ├── main.tf
│       │   ├── variables.tf
│       │   └── outputs.tf
│       └── dns/
├── kops/
├── k8s/
│   ├── base/
│   └── overlays/
│       └── production/
├── scripts/
├── docs/
├── ansible/
└── .gitignore
```