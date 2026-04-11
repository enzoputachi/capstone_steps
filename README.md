# TaskApp Capstone — AWS Kubernetes Deployment Guide

A complete, step-by-step guide to deploying TaskApp on production-grade AWS infrastructure using Terraform, Kops, and Kubernetes.

---

## Overview

This guide walks you through deploying a highly available, secure, and scalable Kubernetes cluster on AWS from scratch. By the end, you will have:

- A 3-master, 3-worker Kubernetes cluster across 3 Availability Zones
- A React frontend and Flask backend running on Kubernetes
- A PostgreSQL database on AWS RDS
- SSL/TLS certificates via Let's Encrypt
- A custom domain with HTTPS

### The 6-Phase Plan

```
PHASE 1 — Tools & Domain Setup             (Day 1–2)
    ↓
PHASE 2 — Build AWS Network (Terraform)    (Day 3–5)
    ↓
PHASE 3 — Create Kubernetes Cluster (Kops) (Day 6–9)
    ↓
PHASE 4 — Deploy TaskApp onto the Cluster  (Day 10–14)
    ↓
PHASE 5 — Connect Domain + HTTPS           (Day 15–17)
    ↓
PHASE 6 — Security, Docs & Cleanup         (Day 18–21)
```

### Architecture Overview

```
Internet
    │
    ▼
Route53 (DNS)
    │
    ▼
AWS Load Balancer (public subnet)
    │
    ▼
NGINX Ingress Controller
    ├── taskapp.yourdomain.com → Frontend (React)
    └── api.yourdomain.com    → Backend (Flask)
                                    │
                                    ▼
                              RDS PostgreSQL
                           (private subnet)

Kubernetes Cluster (private subnets)
├── control-plane-us-east-1a (t3.medium)
├── control-plane-us-east-1b (t3.medium)
├── control-plane-us-east-1c (t3.medium)
├── node-us-east-1a (t3.medium)
├── node-us-east-1b (t3.medium)
└── node-us-east-1c (t3.medium)
```

---

## Prerequisites

| Skill | Required Level |
|---|---|
| AWS basics | ✅ Already have account |
| Terminal / Linux | ✅ Comfortable |
| Terraform | ❌ Will learn |
| Kubernetes / Kops | ❌ Will learn |

### What You Need Before Starting

- An AWS account with billing enabled
- A registered domain name (e.g. from Namecheap — ~$10/year)
- A Linux machine or WSL on Windows
- A Docker Hub account (free) for storing container images

---

## Phase 1 — Tool Installation & Project Setup

### Step 1 — Update Your System

```bash
sudo apt update && sudo apt upgrade -y
```

### Step 2 — Install AWS CLI

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

Verify:

```bash
aws --version
# Expected: aws-cli/2.x.x
```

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

### Step 7 — Install Docker

```bash
sudo apt install -y docker.io
sudo usermod -aG docker $USER
newgrp docker
```

Verify:

```bash
docker --version
# Expected: Docker version 24.x.x
```

### Step 8 — Buy a Domain Name

Go to [Namecheap.com](https://namecheap.com) and purchase a `.com` or `.site` domain — something like `yourname-taskapp.com`. This costs roughly **$10–13/year**.

> You don't need to configure anything on Namecheap yet. We'll point it to AWS Route53 in Phase 5.

### Step 9 — Create Project Folder Structure

```bash
mkdir -p ~/taskapp-capstone/{terraform/modules/{vpc,iam,dns,rds,billing},kops,k8s,scripts,docs,ansible}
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

### Step 10 — Generate SSH Key for Kops

Kops needs an SSH key to access cluster nodes:

```bash
ssh-keygen -t rsa -b 4096 -f ~/.ssh/taskapp-kops -N ""
```

This creates:
- `~/.ssh/taskapp-kops` — private key (never share this)
- `~/.ssh/taskapp-kops.pub` — public key (used by Kops)

### ✅ Phase 1 Checklist

```bash
echo "=== Checking all tools ===" && \
aws --version && \
terraform -version && \
kops version && \
kubectl version --client && \
docker --version && \
aws sts get-caller-identity
```

All commands should return version info without errors.

---

## Phase 2 — Build AWS Network (Terraform)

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
    ├── NAT Gateway AZ-c
    ├── RDS PostgreSQL       ← Database in private subnet
    ├── IAM user for Kops    ← Least-privilege cluster management
    └── Route53 Hosted Zone  ← DNS management
```

### Step 1 — Create S3 Buckets and DynamoDB Table

Before writing any Terraform, create the remote state infrastructure manually.

Get your account ID:

```bash
aws sts get-caller-identity --query Account --output text
```

Run these commands, replacing `YOUR_ACCOUNT_ID` with the actual value:

```bash
# Terraform state bucket
aws s3api create-bucket \
  --bucket taskapp-terraform-state-YOUR_ACCOUNT_ID \
  --region us-east-1

# Enable versioning
aws s3api put-bucket-versioning \
  --bucket taskapp-terraform-state-YOUR_ACCOUNT_ID \
  --versioning-configuration Status=Enabled

# Enable encryption
aws s3api put-bucket-encryption \
  --bucket taskapp-terraform-state-YOUR_ACCOUNT_ID \
  --server-side-encryption-configuration \
  '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'

# Kops state bucket
aws s3api create-bucket \
  --bucket taskapp-kops-state-YOUR_ACCOUNT_ID \
  --region us-east-1

aws s3api put-bucket-versioning \
  --bucket taskapp-kops-state-YOUR_ACCOUNT_ID \
  --versioning-configuration Status=Enabled

# DynamoDB table for state locking
aws dynamodb create-table \
  --table-name taskapp-terraform-locks \
  --attribute-definitions AttributeName=LockID,AttributeType=S \
  --key-schema AttributeName=LockID,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST \
  --region us-east-1
```

### Step 2 — Write the VPC Module

```bash
cd ~/taskapp-capstone/terraform
```

**`modules/vpc/variables.tf`**

```hcl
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
```

**`modules/vpc/main.tf`**

```hcl
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name        = "${var.project_name}-vpc"
    Environment = var.environment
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
```

**`modules/vpc/outputs.tf`**

```hcl
output "vpc_id" {
  value = aws_vpc.main.id
}

output "public_subnet_ids" {
  value = aws_subnet.public[*].id
}

output "private_subnet_ids" {
  value = aws_subnet.private[*].id
}

output "nat_gateway_ids" {
  value = aws_nat_gateway.main[*].id
}

output "vpc_cidr" {
  value = aws_vpc.main.cidr_block
}
```

### Step 3 — Write the IAM Module

**`modules/iam/variables.tf`**

```hcl
variable "project_name" {
  type = string
}
```

**`modules/iam/main.tf`**

```hcl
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
```

**`modules/iam/outputs.tf`**

```hcl
output "kops_access_key_id" {
  value = aws_iam_access_key.kops.id
}

output "kops_secret_access_key" {
  value     = aws_iam_access_key.kops.secret
  sensitive = true
}

output "kops_user_arn" {
  value = aws_iam_user.kops.arn
}
```

### Step 4 — Write the RDS Module

**`modules/rds/variables.tf`**

```hcl
variable "project_name" {
  type = string
}

variable "environment" {
  type    = string
  default = "production"
}

variable "vpc_id" {
  type = string
}

variable "private_subnet_ids" {
  type = list(string)
}

variable "db_password" {
  type      = string
  sensitive = true
}

variable "db_name" {
  type    = string
  default = "taskapp"
}

variable "db_username" {
  type    = string
  default = "taskapp"
}
```

**`modules/rds/main.tf`**

```hcl
resource "aws_db_subnet_group" "main" {
  name       = "${var.project_name}-db-subnet-group"
  subnet_ids = var.private_subnet_ids

  tags = {
    Name        = "${var.project_name}-db-subnet-group"
    Environment = var.environment
  }
}

resource "aws_security_group" "rds" {
  name   = "${var.project_name}-rds-sg"
  vpc_id = var.vpc_id

  ingress {
    from_port   = 5432
    to_port     = 5432
    protocol    = "tcp"
    cidr_blocks = ["10.0.0.0/16"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name        = "${var.project_name}-rds-sg"
    Environment = var.environment
  }
}

resource "aws_db_instance" "main" {
  identifier        = "${var.project_name}-postgres"
  engine            = "postgres"
  engine_version    = "15.7"
  instance_class    = "db.t3.micro"
  allocated_storage = 20
  storage_type      = "gp2"

  db_name  = var.db_name
  username = var.db_username
  password = var.db_password

  db_subnet_group_name   = aws_db_subnet_group.main.name
  vpc_security_group_ids = [aws_security_group.rds.id]

  skip_final_snapshot     = true
  backup_retention_period = 0
  storage_encrypted       = false

  tags = {
    Name        = "${var.project_name}-postgres"
    Environment = var.environment
  }
}
```

**`modules/rds/outputs.tf`**

```hcl
output "db_endpoint" {
  value = aws_db_instance.main.endpoint
}

output "db_name" {
  value = aws_db_instance.main.db_name
}
```

### Step 5 — Write the DNS Module

**`modules/dns/variables.tf`**

```hcl
variable "domain_name" {
  type = string
}
```

**`modules/dns/main.tf`**

```hcl
resource "aws_route53_zone" "main" {
  name = var.domain_name

  tags = {
    Name = var.domain_name
  }
}
```

**`modules/dns/outputs.tf`**

```hcl
output "zone_id" {
  value = aws_route53_zone.main.zone_id
}

output "name_servers" {
  value = aws_route53_zone.main.name_servers
}
```

### Step 6 — Write Root Terraform Files

> ⚠️ Replace `YOUR_ACCOUNT_ID` with your actual AWS account ID.

**`terraform/root/providers.tf`**

```hcl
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
```

**`terraform/root/variables.tf`**

```hcl
variable "project_name" {
  type    = string
  default = "taskapp"
}

variable "environment" {
  type    = string
  default = "production"
}

variable "aws_region" {
  type    = string
  default = "us-east-1"
}

variable "domain_name" {
  type = string
}

variable "db_password" {
  type      = string
  sensitive = true
}
```

**`terraform/root/main.tf`**

```hcl
module "vpc" {
  source       = "../modules/vpc"
  project_name = var.project_name
  environment  = var.environment
}

module "iam" {
  source       = "../modules/iam"
  project_name = var.project_name
}

module "dns" {
  source      = "../modules/dns"
  domain_name = var.domain_name
}

module "rds" {
  source             = "../modules/rds"
  project_name       = var.project_name
  environment        = var.environment
  vpc_id             = module.vpc.vpc_id
  private_subnet_ids = module.vpc.private_subnet_ids
  db_password        = var.db_password
}
```

**`terraform/root/outputs.tf`**

```hcl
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

output "db_endpoint" {
  value = module.rds.db_endpoint
}

output "name_servers" {
  value = module.dns.name_servers
}
```

Create a `terraform.tfvars` file (never commit this):

```hcl
domain_name = "yourdomain.com"
db_password = "your-secure-password-here"
```

### Step 7 — Run Terraform

```bash
cd ~/taskapp-capstone/terraform/root

terraform init
terraform plan
terraform apply
# Type 'yes' when prompted
# Takes ~10 minutes — mostly NAT Gateways and RDS
```

### Step 8 — Save Output Values

After apply completes, save these values — you'll need them in Phase 3:

```bash
terraform output vpc_id
terraform output private_subnet_ids
terraform output public_subnet_ids
terraform output kops_access_key_id
terraform output -raw kops_secret_access_key
terraform output db_endpoint
terraform output name_servers
```

### Step 9 — Delegate DNS to Route53

Terraform created a Route53 hosted zone. You need to point your domain registrar to AWS name servers.

1. Run `terraform output name_servers` — copy the 4 NS values
2. Go to your domain registrar (Namecheap, GoDaddy, etc.)
3. Find **Custom DNS** or **Nameservers** settings
4. Replace the default nameservers with the 4 AWS ones
5. Save — DNS propagation takes up to 48 hours but usually under 1 hour

### Step 10 — Commit

```bash
cd ~/taskapp-capstone
git add terraform/
git commit -m "feat: add terraform modules for VPC, IAM, RDS, and DNS"
```

### ✅ Phase 2 Complete

You now have in AWS:
- VPC with 3 public and 3 private subnets across 3 AZs
- Internet Gateway and 3 NAT Gateways
- RDS PostgreSQL in private subnet
- Route53 hosted zone
- Kops IAM user
- Remote state in S3 with DynamoDB locking

---

## Phase 3 — Create Kubernetes Cluster (Kops)

### Why Kops

Kops (Kubernetes Operations) creates and manages production-grade Kubernetes clusters on AWS. It handles the complex setup of etcd, the control plane, and worker nodes automatically.

### Step 1 — Set Environment Variables

```bash
export CLUSTER_NAME=taskapp.k8s.local
export KOPS_STATE_STORE=s3://taskapp-kops-state-YOUR_ACCOUNT_ID
```

Add these to your `~/.bashrc` so they persist:

```bash
echo 'export CLUSTER_NAME=taskapp.k8s.local' >> ~/.bashrc
echo 'export KOPS_STATE_STORE=s3://taskapp-kops-state-YOUR_ACCOUNT_ID' >> ~/.bashrc
source ~/.bashrc
```

### Step 2 — Set Kops AWS Credentials

Kops needs its own IAM credentials — not your personal ones:

```bash
cd ~/taskapp-capstone/terraform/root
export AWS_ACCESS_KEY_ID=$(terraform output -raw kops_access_key_id)
export AWS_SECRET_ACCESS_KEY=$(terraform output -raw kops_secret_access_key)
```

### Step 3 — Create the Cluster

Replace the subnet IDs with your actual values from `terraform output`:

```bash
kops create cluster \
  --name=taskapp.k8s.local \
  --state=${KOPS_STATE_STORE} \
  --cloud=aws \
  --control-plane-count=3 \
  --control-plane-size=t3.medium \
  --node-count=3 \
  --node-size=t3.medium \
  --zones=us-east-1a,us-east-1b,us-east-1c \
  --control-plane-zones=us-east-1a,us-east-1b,us-east-1c \
  --networking=calico \
  --topology=private \
  --bastion \
  --network-id=YOUR_VPC_ID \
  --subnets=PRIVATE_SUBNET_A,PRIVATE_SUBNET_B,PRIVATE_SUBNET_C \
  --utility-subnets=PUBLIC_SUBNET_A,PUBLIC_SUBNET_B,PUBLIC_SUBNET_C \
  --ssh-public-key=~/.ssh/taskapp-kops.pub \
  --kubernetes-version=1.31.0 \
  --yes
```

### Step 4 — Update and Validate

```bash
kops update cluster --name=${CLUSTER_NAME} --yes --admin
```

Wait for the cluster — this takes **10–20 minutes**:

```bash
kops validate cluster --name=${CLUSTER_NAME} --wait 20m
```

When ready you'll see:

```
Your cluster taskapp.k8s.local is ready
```

### Step 5 — Verify Nodes

```bash
kubectl get nodes -o wide
```

Expected output — 3 control-plane + 3 worker nodes all `Ready`:

```
NAME                  STATUS   ROLES           AGE   VERSION
i-xxxxxxxxx           Ready    control-plane   10m   v1.31.0
i-xxxxxxxxx           Ready    control-plane   10m   v1.31.0
i-xxxxxxxxx           Ready    control-plane   10m   v1.31.0
i-xxxxxxxxx           Ready    node             8m   v1.31.0
i-xxxxxxxxx           Ready    node             8m   v1.31.0
i-xxxxxxxxx           Ready    node             8m   v1.31.0
```

### Step 6 — Use the kops-start.sh Script

For future rebuilds, use the script which automates all of Phase 3:

```bash
./scripts/kops-start.sh
```

### ✅ Phase 3 Complete

You now have a fully operational 3-master HA Kubernetes cluster running on AWS private subnets.

---

## Phase 4 — Build and Deploy the Application

### Step 1 — Build Docker Images

**Backend:**

```bash
cd ~/capstone-project-novara/taskapp_backend
docker build -t YOUR_DOCKERHUB_USERNAME/taskapp-backend:1.0.0 .
docker push YOUR_DOCKERHUB_USERNAME/taskapp-backend:1.0.0
```

**Frontend** — the `VITE_API_URL` build arg is required:

```bash
cd ~/capstone-project-novara/taskapp_frontend
docker build --no-cache \
  --build-arg VITE_API_URL=https://api.yourdomain.com/api \
  -t YOUR_DOCKERHUB_USERNAME/taskapp-frontend:1.0.0 .
docker push YOUR_DOCKERHUB_USERNAME/taskapp-frontend:1.0.0
```

> ⚠️ The `VITE_API_URL` must be set at build time — Vite bakes it into the JavaScript bundle. Without it, all API calls will go to localhost and fail in production.

Or use the build script:

```bash
./scripts/build-push.sh
```

### Step 2 — Create Kubernetes Namespace

**`k8s/namespace.yaml`**

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: taskapp
```

```bash
kubectl apply -f k8s/namespace.yaml
```

### Step 3 — Create Kubernetes Secrets

Never commit real secrets to Git. Create the secret directly:

```bash
kubectl create secret generic db-credentials \
  --from-literal=DB_HOST=YOUR_RDS_ENDPOINT \
  --from-literal=DB_NAME=taskapp \
  --from-literal=DB_USER=taskapp \
  --from-literal=DB_PASSWORD=YOUR_DB_PASSWORD \
  --from-literal=DATABASE_URL=postgresql://taskapp:YOUR_DB_PASSWORD@YOUR_RDS_ENDPOINT/taskapp \
  --from-literal=SECRET_KEY=your-flask-secret-key \
  -n taskapp
```

### Step 4 — Deploy Backend

**`k8s/backendDeployment.yaml`**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  namespace: taskapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: backend
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: backend
        image: YOUR_DOCKERHUB_USERNAME/taskapp-backend:1.0.0
        ports:
        - containerPort: 5000
        envFrom:
        - secretRef:
            name: db-credentials
        resources:
          requests:
            memory: "526Mi"
            cpu: "250m"
          limits:
            memory: "526Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /api/health
            port: 5000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /api/health
            port: 5000
          initialDelaySeconds: 10
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: backend
  namespace: taskapp
spec:
  selector:
    app: backend
  ports:
  - port: 80
    targetPort: 5000
```

### Step 5 — Deploy Frontend

**`k8s/frontendDeployment.yaml`**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: taskapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: frontend
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
      - name: frontend
        image: YOUR_DOCKERHUB_USERNAME/taskapp-frontend:1.0.2
        ports:
        - containerPort: 80
        resources:
          requests:
            memory: "64Mi"
            cpu: "100m"
          limits:
            memory: "128Mi"
            cpu: "200m"
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 10
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: frontend
  namespace: taskapp
spec:
  selector:
    app: frontend
  ports:
  - port: 80
    targetPort: 80
```

### Step 6 — Apply Manifests

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/backendDeployment.yaml
kubectl apply -f k8s/frontendDeployment.yaml
```

Or use the kubernetes script which does all of this:

```bash
./scripts/kubernetes.sh
```

### Step 7 — Run Database Migrations

```bash
./scripts/run-migrations.sh
```

Or manually:

```bash
POD=$(kubectl get pod -n taskapp -l app=backend -o jsonpath="{.items[0].metadata.name}")
kubectl exec -n taskapp $POD -- alembic upgrade head
```

### Step 8 — Verify Pods

```bash
kubectl get pods -n taskapp
```

Expected:

```
NAME                        READY   STATUS    RESTARTS   AGE
backend-xxxxxxxxx           1/1     Running   0          2m
backend-xxxxxxxxx           1/1     Running   0          2m
frontend-xxxxxxxxx          1/1     Running   0          2m
frontend-xxxxxxxxx          1/1     Running   0          2m
```

### ✅ Phase 4 Complete

Your application is running on Kubernetes. Next — expose it to the internet with a domain and HTTPS.

---

## Phase 5 — Connect Domain + HTTPS

### Step 1 — Install NGINX Ingress Controller

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.8.2/deploy/static/provider/aws/deploy.yaml

kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s
```

### Step 2 — Install cert-manager

```bash
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.13.0/cert-manager.yaml

kubectl wait --namespace cert-manager \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/instance=cert-manager \
  --timeout=180s
```

### Step 3 — Create Cluster Issuer

**`k8s/cluster-issuer.yaml`**

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: your-email@example.com
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
    - http01:
        ingress:
          class: nginx
```

```bash
kubectl apply -f k8s/cluster-issuer.yaml
```

### Step 4 — Create Ingress

**`k8s/ingress.yaml`**

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: taskapp-ingress
  namespace: taskapp
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - taskapp.yourdomain.com
    - api.yourdomain.com
    secretName: taskapp-tls
  rules:
  - host: taskapp.yourdomain.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend
            port:
              number: 80
  - host: api.yourdomain.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: backend
            port:
              number: 80
```

```bash
kubectl apply -f k8s/ingress.yaml
```

### Step 5 — Get Load Balancer Address

```bash
kubectl get ingress -n taskapp
```

Copy the `ADDRESS` value — it will be a long ELB hostname.

### Step 6 — Update Route53 DNS Records

```bash
aws route53 change-resource-record-sets \
  --hosted-zone-id YOUR_ZONE_ID \
  --change-batch '{
    "Changes": [
      {
        "Action": "UPSERT",
        "ResourceRecordSet": {
          "Name": "taskapp.yourdomain.com",
          "Type": "CNAME",
          "TTL": 300,
          "ResourceRecords": [{"Value": "YOUR_ELB_ADDRESS"}]
        }
      },
      {
        "Action": "UPSERT",
        "ResourceRecordSet": {
          "Name": "api.yourdomain.com",
          "Type": "CNAME",
          "TTL": 300,
          "ResourceRecords": [{"Value": "YOUR_ELB_ADDRESS"}]
        }
      }
    ]
  }'
```

### Step 7 — Verify SSL Certificate

Wait 5–10 minutes for Let's Encrypt to issue the certificate, then:

```bash
kubectl get certificate -n taskapp
```

Expected:

```
NAME          READY   SECRET        AGE
taskapp-tls   True    taskapp-tls   10m
```

### Step 8 — Test Everything

```bash
curl https://taskapp.yourdomain.com
curl https://api.yourdomain.com/api/health
```

Expected from the health check:

```json
{"database": "connected", "status": "healthy"}
```

### ✅ Phase 5 Complete

Your application is now live at your domain with valid SSL certificates that auto-renew.

---

## Phase 6 — Security, Docs & Cleanup

### Security Checklist

**Network:**
- ✅ All Kubernetes nodes in private subnets
- ✅ NAT Gateways for outbound traffic — no public IPs on nodes
- ✅ RDS in private subnet — not publicly accessible
- ✅ Security groups restrict access to port 5432 within VPC only

**IAM:**
- ✅ No root account usage
- ✅ Separate Kops IAM user with least-privilege policies
- ✅ Personal credentials never used for cluster operations

**Secrets:**
- ✅ Database password in Kubernetes secret — not in Git
- ✅ `.gitignore` covers `*.tfvars`, `.env`, `*.key`
- ✅ Terraform state encrypted in S3

**Kubernetes:**
- ✅ Resource limits on all containers
- ✅ Liveness and readiness probes on all pods
- ✅ Rolling update strategy — zero downtime deployments
- ✅ 2+ replicas for frontend and backend

### Cleanup

When you are done and want to destroy everything:

```bash
./scripts/cleanup.sh
```

This runs in the correct order:

1. Deletes the Kops cluster (EC2 instances, load balancers)
2. Runs `terraform destroy` with personal credentials (not Kops credentials)

> **Note:** S3 buckets and DynamoDB table are preserved by default. To delete them permanently, do so manually in the AWS console or uncomment the relevant lines in `cleanup.sh`.

---

## Project Structure

```
taskapp-capstone/
├── terraform/
│   ├── root/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   └── providers.tf
│   └── modules/
│       ├── vpc/
│       ├── iam/
│       ├── rds/
│       ├── dns/
│       └── billing/
├── kops/
│   └── cluster-config.yaml
├── k8s/
│   ├── namespace.yaml
│   ├── backendDeployment.yaml
│   ├── frontendDeployment.yaml
│   ├── ingress.yaml
│   └── cluster-issuer.yaml
├── scripts/
│   ├── terraform-setup.sh
│   ├── kops-setup.sh
│   ├── kops-start.sh
│   ├── kubernetes.sh
│   ├── build-push.sh
│   ├── run-migrations.sh
│   ├── install-cert-manager.sh
│   └── cleanup.sh
├── docs/
│   ├── architecture.md
│   ├── runbook.md
│   └── cost-analysis.md
├── ansible/
└── .gitignore
```

---

## Common Issues and Fixes

| Problem | Cause | Fix |
|---|---|---|
| Cluster not validating after 20min | EC2 limits or NAT Gateway issue | Check `kubectl get pods -n kube-system` |
| Frontend API calls going to localhost | `VITE_API_URL` not set at build time | Rebuild with `--build-arg VITE_API_URL=...` |
| SSL certificate stuck at False | DNS not propagated or CoreDNS issue | Check `kubectl get challenges -n taskapp` |
| `terraform destroy` fails | Resources have dependencies | Delete manually in AWS console then retry |
| Database connection refused | Security group or wrong endpoint | Check `kubectl logs deployment/backend -n taskapp` |
| Pod stuck in Pending | Not enough node resources | Check `kubectl describe pod <name> -n taskapp` |

---

## Live URLs

| Service | URL |
|---|---|
| Frontend | https://taskapp.yourdomain.com |
| Backend API | https://api.yourdomain.com/api |
| Health check | https://api.yourdomain.com/api/health |