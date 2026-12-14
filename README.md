# Scalable Web Application on AWS with Terraform

This project provisions the AWS infrastructure for a highly available web application using Terraform.

## Infrastructure in this repository

The current Terraform configuration defines:

- A VPC with three public subnets across three Availability Zones.
- An internet gateway and public route table.
- Security groups for the Application Load Balancer and application instances.
- An internet-facing Application Load Balancer and HTTP listener.
- An EC2 launch template that installs Apache through user data.
- An Auto Scaling Group configured with a minimum of two and a desired capacity of two instances.

## Request flow

```text
Internet users
      |
      v
Application Load Balancer
      |
      v
Target group
      |
      v
EC2 instances in Auto Scaling Group
```

## Repository files

| File | Purpose |
|---|---|
| `provider.tf` | AWS provider and region configuration |
| `backend.tf` | S3 remote Terraform state configuration |
| `main.tf` | VPC, subnets, routing, security groups, ALB, launch template and Auto Scaling Group |
| `output.tf` | Terraform outputs |

## Prerequisites

- Terraform installed locally.
- AWS CLI configured with credentials for an account permitted to create the listed resources.
- An S3 bucket created before `terraform init` for the configured remote backend.
- An EC2 key pair matching the launch template configuration, if SSH access is retained.

## Deploy

First inspect the configuration and replace environment-specific values (region, AMI, key pair and backend bucket) with values appropriate for your AWS account.

Then run:

```bash
terraform fmt -check -recursive
terraform init
terraform validate
terraform plan
```

Review the plan carefully before applying:

```bash
terraform apply
```

To remove resources created by this project:

```bash
terraform destroy
```

Only run destroy when you are certain the resources are disposable and no workloads depend on them.

## Important security and production gaps

This repository is a learning/demo implementation, not a production-ready reference architecture yet. The current configuration has known limitations that should be addressed before production use:

1. The EC2 security group permits SSH from `0.0.0.0/0`. Restrict administrative access to a trusted source or use Systems Manager Session Manager.
2. The application instances are associated with public subnets and public IPs. A stronger design would place instances in private subnets and expose only the ALB publicly.
3. The AMI ID and EC2 key pair are hardcoded. Make these configurable and select a current, region-appropriate image.
4. The S3 backend bucket name is hardcoded. Create and secure the bucket separately, enable versioning and encryption, and configure state locking appropriate to the Terraform version/backend design.
5. The ALB currently listens on HTTP only. Add HTTPS with an ACM certificate and redirect HTTP to HTTPS.
6. Review deletion protection, health checks, launch template settings, logging, monitoring and scaling policies before production use.

The configuration should be reviewed and tested in a non-production AWS account before applying.

## Cost warning

An Application Load Balancer, EC2 instances and associated network resources can incur AWS charges. Review the plan and destroy temporary resources when finished.

## Author

Jane Obikwelu — Cloud & DevOps Engineer
