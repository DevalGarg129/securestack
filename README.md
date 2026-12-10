# Secure AWS Infrastructure using Terraform

A Terraform project that provisions AWS networking, compute, load balancing, database, storage, IAM, and monitoring resources in `ap-south-1`.

## Project Overview

The project currently creates:

- A custom VPC with public and private subnets
- An Internet Gateway and public route table
- A public Amazon Linux 2023 EC2 web server
- An internet-facing Application Load Balancer
- An RDS MySQL database in private subnets
- Separate ALB, EC2, and RDS security groups
- EC2 IAM roles for SSM and CloudWatch
- An encrypted S3 application bucket
- A CloudWatch log group and CPU alarm
- A separate S3/DynamoDB configuration for Terraform state backend setup
- GitHub Actions validation for Terraform formatting and syntax

## Architecture

```text
Internet
   |
   v
Application Load Balancer
   |
   v
EC2 web server (Apache / HTTP)
   |
   v
RDS MySQL

EC2 IAM role --> SSM and CloudWatch policies
CloudWatch --> Log group and CPU alarm
S3 --> AES256-encrypted, public-access-blocked bucket
```

## AWS Resources

### Networking

- VPC: `10.0.0.0/16`
- Public subnets: `10.0.1.0/24` and `10.0.3.0/24`
- Private subnets: `10.0.2.0/24` and `10.0.4.0/24`
- Internet Gateway
- Public route table with a `0.0.0.0/0` route
- RDS DB subnet group spanning both private subnets

### Compute and Load Balancing

- Amazon Linux 2023 EC2 instance
- `t3.micro` instance type
- 20 GB encrypted EBS root volume
- Apache HTTP server installed by EC2 user data
- Internet-facing Application Load Balancer
- HTTP target group and listener

### Database

- MySQL 8.0 RDS instance
- `db.t3.micro` instance class
- 20 GB allocated storage
- RDS security group allowing MySQL only from the EC2 security group

### Security and Monitoring

- ALB security group allows public HTTP traffic
- EC2 security group allows HTTP only from the ALB
- RDS security group allows MySQL only from EC2
- EC2 IAM role with SSM and CloudWatch managed policies
- EC2 instance profile
- CloudWatch log group with seven-day retention
- CloudWatch CPU alarm at 80% utilization
- Encrypted EBS root volume

### Storage

- Globally unique S3 bucket
- AES256 default encryption
- Public ACLs and bucket policies blocked
- Force-destroy enabled for cleanup

## Terraform Outputs

| Output | Description |
|---|---|
| `vpc_id` | Deployed VPC ID |
| `public_instance_ip` | Public IP of the EC2 web server |
| `s3_bucket_name` | Created S3 bucket name |
| `alb_dns_name` | DNS name of the Application Load Balancer |
| `rds_endpoint` | RDS MySQL endpoint |

## Backend Setup

The `backend_setup/` directory is a separate Terraform configuration that creates:

- An S3 bucket for Terraform state
- S3 versioning
- AES256 S3 encryption
- A DynamoDB table for state locking

The main configuration does not include a Terraform backend block. The local state is not stored in this S3 bucket unless a backend is configured separately.

```bash
cd backend_setup
terraform init
terraform apply
```

The backend setup uses `us-east-1`, while the main infrastructure uses `ap-south-1`.

## Prerequisites

- Terraform 1.0 or later
- AWS CLI
- AWS credentials with permission to create the required resources
- A strong RDS database password

## Configuration

Copy the example variable file:

```bash
cp terraform.tfvars.example terraform.tfvars
```

Set the database password in `terraform.tfvars`:

```hcl
aws_region   = "ap-south-1"
project_name = "secure-aws-infrastructure"
db_password  = "CHANGE_ME_TO_A_STRONG_PASSWORD"
```

Do not commit `terraform.tfvars` or Terraform state files. The repository `.gitignore` excludes local variable and state files.

## Deployment

From the project root:

```bash
terraform init
terraform fmt -check -recursive
terraform validate
terraform plan
terraform apply
```

Use the load balancer DNS name to open the web application:

```bash
terraform output -raw alb_dns_name
```

RDS is private and does not have public internet access by default. The EC2 instance is the authorized application tier that can access MySQL on port `3306`.

Remove the infrastructure with:

```bash
terraform destroy
```

## CI/CD

The GitHub Actions workflow `.github/workflows/terraform.yml` runs on pushes and pull requests to `main`. It performs:

- Repository checkout
- Terraform setup
- `terraform init`
- `terraform fmt -check`
- `terraform validate`

The workflow validates Terraform configuration only. It does not run `terraform apply` or destroy resources.

## Project Results

Screenshots of the deployed project are stored in `results/`:

- `working.png` — web application reached through the Application Load Balancer
- `instances.png` — running EC2 instances and instance health
- `IAM_users.png` — IAM user policies and managed policy attachments
- `S3_Bucket.png` — S3 buckets visible in the AWS account

## Current Limitations

- There is no HTTPS listener or ACM certificate.
- The EC2 instance is in a public subnet and has a public IP.
- No NAT Gateway or private-subnet outbound route is configured.
- The CloudWatch log group exists, but CloudWatch agent setup is not included in EC2 user data.
- RDS backup, deletion protection, and explicit storage encryption settings are not configured in the code.
- The infrastructure has no Auto Scaling Group or multiple EC2 application instances.
- No Route 53, WAF, VPN, or bastion host is configured.
- GitHub Actions does not deploy infrastructure automatically.

## Project Structure

```text
.
├── backend_setup/
│   └── main.tf
├── results/
├── .github/workflows/terraform.yml
├── main.tf
├── outputs.tf
├── variables.tf
├── terraform.tfvars.example
├── terraform.tfstate
├── terraform.tfstate.backup
├── README.md
└── .gitignore
```