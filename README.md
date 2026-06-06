# Terraform Infrastructure

This repository provisions a small AWS setup with Terraform:

- one EC2 instance running Amazon Linux 2023
- one security group allowing HTTP and SSH access
- one S3 bucket for storage

## Prerequisites

- Terraform installed
- AWS CLI installed and configured
- AWS credentials available in the `default` profile

## Configuration

The AWS provider is configured for:

- `profile = "default"`
- `region = "eu-central-1"`

The EC2 instance uses the Amazon Linux 2023 public SSM parameter:

- `/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64`

## Resources

### EC2 instance

- Resource name: `aws_instance.m4ace-app-server`
- Instance type: `t3.micro`
- Security group: `aws_security_group.m4ace_sg`

### Security group

- Allows inbound `HTTP` on port `80`
- Allows inbound `SSH` on port `22`
- Allows all outbound traffic

### S3 bucket

- Resource name: `aws_s3_bucket.m4ace-bucket`
- Bucket name: `my-tf-test-bucket`

Note: S3 bucket names must be globally unique across AWS. If this name is already taken, update the `bucket` value in `main.tf`.

## Usage

Initialize Terraform:

```bash
terraform init
```

Review the proposed changes:

```bash
terraform plan
```

Apply the configuration:

```bash
terraform apply
```

Format the files:

```bash
terraform fmt
```

Validate the configuration:

```bash
terraform validate
```

## Notes

- `terraform.tfstate` is currently present in the repository, so Terraform already has state for the existing resources.
- If you change the security group rules or instance networking settings, Terraform may update the EC2 instance in place or replace it depending on the AWS provider behavior.
- If you want SSH access to be safer, replace `0.0.0.0/0` with your own public IP address.
