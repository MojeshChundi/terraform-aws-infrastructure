# Terraform AWS Infrastructure

A production-ready Terraform configuration for deploying a scalable web application infrastructure on AWS.

## 🏗️ Infrastructure Components

- **VPC** with public and private subnets across multiple AZs
- **Application Load Balancer** for high availability
- **Auto Scaling Group** for EC2 instances
- **RDS MySQL** database in private subnet
- **Security Groups** with proper ingress/egress rules
- **S3 Bucket** for static assets
- **CloudWatch** logging and monitoring

## 📋 Prerequisites

- AWS Account with appropriate permissions
- Terraform >= 1.0
- AWS CLI configured

## 🚀 Quick Start

```bash
# Initialize Terraform
terraform init

# Review the execution plan
terraform plan

# Apply the configuration
terraform apply

# Destroy infrastructure
terraform destroy
```

## 📁 Project Structure

```
.
├── main.tf              # Main configuration
├── variables.tf         # Input variables
├── outputs.tf          # Output values
├── terraform.tfvars    # Variable values (create this)
└── README.md           # This file
```

## 🔧 Configuration

Copy `terraform.tfvars.example` to `terraform.tfvars` and update with your values:

```hcl
aws_region = "us-east-1"
project_name = "my-app"
environment = "production"
instance_type = "t3.medium"
min_size = 2
max_size = 5
```

## 📊 Architecture

```
Internet
   │
   ▼
[Application Load Balancer]
   │
   ├── [Auto Scaling Group]
   │   ├── EC2 Instance (Public Subnet)
   │   └── EC2 Instance (Public Subnet)
   │
   └── [RDS MySQL] (Private Subnet)
```

## 💰 Cost Estimation

Approximate monthly cost: $150-300 (depending on usage)

## 🔒 Security Features

- Database in private subnet (no public access)
- Security groups with least privilege
- Encrypted RDS storage
- VPC with network isolation

## 📝 Outputs

After deployment, Terraform will output:
- Load Balancer DNS name
- RDS endpoint
- S3 bucket name
- VPC ID

## 🤝 Contributing

Feel free to submit issues and enhancement requests!

## 📄 License

MIT License

