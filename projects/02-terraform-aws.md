# Project 02 — AWS Infrastructure with Terraform
**Goal:** Provision repeatable AWS infrastructure using reusable Terraform modules.

## Architecture
```text
GitHub PR → fmt/validate → Terraform Plan → Review/Approval → Apply
                                                        ↓
AWS Account → VPC → Subnets → Routes → Security Groups → EC2
```
## Components
VPC, public/private subnets, route tables, security groups, IAM instance profile, EC2, encrypted storage and remote state.

## Commands
```bash
terraform fmt -check
terraform init
terraform validate
terraform plan
terraform apply
terraform output
```
Use remote state in encrypted, versioned S3 with an appropriate locking approach. Authenticate using short-lived credentials or OIDC where supported. Never commit state files, secrets or sensitive tfvars.

## Evidence
Publish sanitised plan output, architecture diagram, deployment proof, resource tags and cost-control notes.
