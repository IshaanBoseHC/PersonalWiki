# Implement Vault Dynamic Credentials for AWS

**Duration**: 28 minutes | **Edition**: Enterprise | **Difficulty**: Advanced

## Overview

This validated pattern provides a comprehensive framework for implementing HashiCorp Vault's dynamic credentials feature specifically for AWS environments. The pattern addresses the challenge of managing static AWS credentials by automatically generating short-lived, least-privilege IAM credentials on-demand, significantly improving security posture and operational efficiency.

## Problem Statement

Organizations using AWS with Terraform face critical security challenges:
- Long-lived AWS access keys create security risks
- Static credentials stored in multiple locations
- Difficult credential rotation processes
- Lack of automatic credential expiration
- Over-privileged credentials due to convenience
- Credential sprawl across teams and systems
- Audit trails difficult to maintain
- Compliance requirements for credential management

The consequences of static credential management:
- Increased attack surface from credential exposure
- Compliance violations and audit failures
- Manual credential rotation overhead
- Security incidents from compromised credentials
- Difficulty tracking credential usage
- Privilege creep over time

## Key Concepts

### Dynamic Credentials Architecture

**Core Components**:

```
Terraform Workflow
↓
Authenticate to Vault (AppRole/Token/Cloud Auth)
↓
Request AWS Credentials (Vault AWS Secrets Engine)
↓
Vault Generates STS Credentials (AssumeRole)
↓
Terraform Uses Temporary Credentials
↓
Credentials Expire Automatically (TTL)
```

### Benefits of Dynamic Credentials

**Security**:
- No long-lived credentials to manage or rotate
- Automatic expiration reduces exposure window
- Least-privilege access through role-based permissions
- Complete audit trail of credential generation

**Operational**:
- Eliminates manual credential rotation
- Self-service credential generation
- Centralized credential management
- Automated lifecycle management

**Compliance**:
- Meets regulatory requirements for credential rotation
- Detailed audit logs for compliance reporting
- Enforced access policies
- Time-bound credential validity

## Prerequisites

### Technical Requirements
- HashiCorp Vault cluster (1.10+)
- Terraform CLI (1.0+)
- AWS account with appropriate permissions
- Understanding of AWS IAM
- Network connectivity between Vault and AWS

### Access Requirements
- Vault administrative access
- AWS IAM permissions to create roles and policies
- Vault policy creation permissions
- Terraform state backend configured

### Knowledge Requirements
- Vault fundamentals and secrets engines
- AWS IAM roles and policies
- Terraform AWS provider configuration
- Authentication methods (AppRole, AWS, etc.)
- STS (Security Token Service) concepts

## Implementation Architecture

### Component 1: AWS IAM Configuration

**Purpose**: Configure AWS IAM for Vault integration

**IAM Role for Vault** (AWS Console or Terraform):
```hcl
# iam_vault_role.tf

# Create IAM user for Vault (root credentials method)
resource "aws_iam_user" "vault" {
  name = "vault-secrets-engine"
  path = "/system/"

  tags = {
    Purpose = "Vault AWS Secrets Engine"
  }
}

resource "aws_iam_access_key" "vault" {
  user = aws_iam_user.vault.name
}

# Policy for Vault to manage IAM and STS
resource "aws_iam_user_policy" "vault" {
  name = "vault-secrets-engine-policy"
  user = aws_iam_user.vault.name

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "iam:GetUser",
          "iam:CreateUser",
          "iam:DeleteUser",
          "iam:AttachUserPolicy",
          "iam:DetachUserPolicy",
          "iam:ListAttachedUserPolicies",
          "iam:ListUserPolicies",
          "iam:PutUserPolicy",
          "iam:GetUserPolicy",
          "iam:DeleteUserPolicy",
          "iam:CreateAccessKey",
          "iam:DeleteAccessKey",
          "iam:ListAccessKeys",
          "sts:AssumeRole"
        ]
        Resource = "*"
      }
    ]
  })
}

# Alternative: IAM role for Vault (when Vault runs in AWS)
resource "aws_iam_role" "vault" {
  name = "vault-secrets-engine-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Principal = {
          Service = "ec2.amazonaws.com"
        }
        Action = "sts:AssumeRole"
      }
    ]
  })
}

resource "aws_iam_role_policy" "vault" {
  name = "vault-secrets-engine-policy"
  role = aws_iam_role.vault.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "iam:*",
          "sts:AssumeRole"
        ]
        Resource = "*"
      }
    ]
  })
}

# Target roles that Vault will assume for credential generation
resource "aws_iam_role" "terraform_deployer" {
  name = "terraform-deployer"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Principal = {
          AWS = aws_iam_user.vault.arn
        }
        Action = "sts:AssumeRole"
      }
    ]
  })

  tags = {
    Purpose = "Terraform deployment role"
  }
}

# Attach policies to deployer role
resource "aws_iam_role_policy_attachment" "terraform_deployer_ec2" {
  role       = aws_iam_role.terraform_deployer.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEC2FullAccess"
}

resource "aws_iam_role_policy_attachment" "terraform_deployer_s3" {
  role       = aws_iam_role.terraform_deployer.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonS3FullAccess"
}

# Custom policy for specific permissions
resource "aws_iam_role_policy" "terraform_deployer_custom" {
  name = "terraform-deployer-custom"
  role = aws_iam_role.terraform_deployer.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "ec2:Describe*",
          "ec2:CreateTags",
          "ec2:RunInstances",
          "ec2:TerminateInstances"
        ]
        Resource = "*"
      },
      {
        Effect = "Allow"
        Action = [
          "s3:CreateBucket",
          "s3:DeleteBucket",
          "s3:PutBucketPolicy",
          "s3:PutBucketVersioning"
        ]
        Resource = "arn:aws:s3:::*"
      }
    ]
  })
}

# Output credentials for Vault configuration
output "vault_aws_access_key" {
  value     = aws_iam_access_key.vault.id
  sensitive = true
}

output "vault_aws_secret_key" {
  value     = aws_iam_access_key.vault.secret
  sensitive = true
}

output "terraform_deployer_role_arn" {
  value = aws_iam_role.terraform_deployer.arn
}
```

### Component 2: Vault Configuration

**Purpose**: Configure Vault AWS Secrets Engine

**Enable and Configure AWS Secrets Engine**:
```bash
#!/bin/bash
# configure-vault-aws.sh

# Enable AWS secrets engine
vault secrets enable -path=aws aws

# Configure AWS secrets engine with root credentials
vault write aws/config/root \
  access_key="${AWS_ACCESS_KEY_ID}" \
  secret_key="${AWS_SECRET_ACCESS_KEY}" \
  region="us-east-1"

# Configure lease settings
vault write aws/config/lease \
  lease="1h" \
  lease_max="24h"

# Rotate root credentials (best practice)
vault write -f aws/config/rotate-root
```

**Terraform Configuration for Vault**:
```hcl
# vault_aws_config.tf

terraform {
  required_providers {
    vault = {
      source  = "hashicorp/vault"
      version = "~> 3.0"
    }
  }
}

provider "vault" {
  address = "https://vault.example.com:8200"
  # Authentication configured via env variables or other methods
}

# Enable AWS secrets engine
resource "vault_aws_secret_backend" "aws" {
  path = "aws"

  access_key = var.vault_aws_access_key
  secret_key = var.vault_aws_secret_key
  region     = "us-east-1"

  default_lease_ttl_seconds = 3600   # 1 hour
  max_lease_ttl_seconds     = 86400  # 24 hours
}

# Role for Terraform deployments (AssumeRole)
resource "vault_aws_secret_backend_role" "terraform_deployer" {
  backend         = vault_aws_secret_backend.aws.path
  name            = "terraform-deployer"
  credential_type = "assumed_role"

  role_arns = [var.terraform_deployer_role_arn]

  default_sts_ttl = 3600   # 1 hour
  max_sts_ttl     = 43200  # 12 hours
}

# Role for read-only access
resource "vault_aws_secret_backend_role" "terraform_reader" {
  backend         = vault_aws_secret_backend.aws.path
  name            = "terraform-reader"
  credential_type = "assumed_role"

  role_arns = [var.terraform_reader_role_arn]

  default_sts_ttl = 1800  # 30 minutes
  max_sts_ttl     = 3600  # 1 hour
}

# Role with IAM user creation (for long-running processes)
resource "vault_aws_secret_backend_role" "terraform_iam_user" {
  backend         = vault_aws_secret_backend.aws.path
  name            = "terraform-iam-user"
  credential_type = "iam_user"

  policy_document = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "ec2:Describe*",
          "s3:List*"
        ]
        Resource = "*"
      }
    ]
  })
}

# Vault policy for Terraform to read AWS credentials
resource "vault_policy" "terraform_aws" {
  name = "terraform-aws-credentials"

  policy = <<EOT
# Allow reading AWS credentials
path "aws/creds/terraform-deployer" {
  capabilities = ["read"]
}

path "aws/creds/terraform-reader" {
  capabilities = ["read"]
}

# Allow reading AWS STS credentials
path "aws/sts/terraform-deployer" {
  capabilities = ["read"]
}
EOT
}

# AppRole for Terraform CI/CD
resource "vault_auth_backend" "approle" {
  type = "approle"
}

resource "vault_approle_auth_backend_role" "terraform" {
  backend        = vault_auth_backend.approle.path
  role_name      = "terraform-ci"
  token_policies = [vault_policy.terraform_aws.name]

  token_ttl     = 3600
  token_max_ttl = 7200
}

resource "vault_approle_auth_backend_role_secret_id" "terraform" {
  backend   = vault_auth_backend.approle.path
  role_name = vault_approle_auth_backend_role.terraform.role_name
}

output "approle_role_id" {
  value     = vault_approle_auth_backend_role.terraform.role_id
  sensitive = true
}

output "approle_secret_id" {
  value     = vault_approle_auth_backend_role_secret_id.terraform.secret_id
  sensitive = true
}
```

### Component 3: Terraform Integration

**Purpose**: Configure Terraform to use Vault dynamic credentials

**Terraform Provider Configuration**:
```hcl
# terraform.tf

terraform {
  required_version = ">= 1.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
    vault = {
      source  = "hashicorp/vault"
      version = "~> 3.0"
    }
  }

  backend "s3" {
    bucket         = "terraform-state"
    key            = "production/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}

# Vault provider configuration
provider "vault" {
  address = "https://vault.example.com:8200"

  # Option 1: AppRole authentication
  auth_login {
    path = "auth/approle/login"

    parameters = {
      role_id   = var.vault_role_id
      secret_id = var.vault_secret_id
    }
  }

  # Option 2: Token authentication (for local dev)
  # token = var.vault_token
}

# Fetch dynamic AWS credentials from Vault
data "vault_aws_access_credentials" "terraform" {
  backend = "aws"
  role    = "terraform-deployer"
  type    = "sts"  # or "creds" for IAM user

  # Optional: specify custom TTL
  ttl = "1h"
}

# AWS provider using dynamic credentials
provider "aws" {
  region     = var.aws_region
  access_key = data.vault_aws_access_credentials.terraform.access_key
  secret_key = data.vault_aws_access_credentials.terraform.secret_key
  token      = data.vault_aws_access_credentials.terraform.security_token

  # Optional: assume additional role for specific operations
  # assume_role {
  #   role_arn = "arn:aws:iam::123456789012:role/OrganizationAccountAccessRole"
  # }
}

# Variables
variable "vault_role_id" {
  description = "Vault AppRole role ID"
  type        = string
  sensitive   = true
}

variable "vault_secret_id" {
  description = "Vault AppRole secret ID"
  type        = string
  sensitive   = true
}

variable "aws_region" {
  description = "AWS region"
  type        = string
  default     = "us-east-1"
}
```

**Example Infrastructure**:
```hcl
# main.tf

# Example: Create VPC using dynamic credentials
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name      = "main-vpc"
    ManagedBy = "Terraform"
    VaultRole = "terraform-deployer"
  }
}

resource "aws_subnet" "public" {
  count = 2

  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.${count.index}.0/24"
  availability_zone = data.aws_availability_zones.available.names[count.index]

  tags = {
    Name = "public-subnet-${count.index + 1}"
  }
}

# Example: Create EC2 instance
resource "aws_instance" "app" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"
  subnet_id     = aws_subnet.public[0].id

  tags = {
    Name            = "app-server"
    CredentialSource = "Vault Dynamic"
  }
}

data "aws_availability_zones" "available" {
  state = "available"
}

data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"] # Canonical

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-focal-20.04-amd64-server-*"]
  }
}
```

### Component 4: CI/CD Integration

**Purpose**: Integrate dynamic credentials in CI/CD pipelines

**GitHub Actions Example**:
```yaml
# .github/workflows/terraform.yml
name: Terraform Deployment

on:
  push:
    branches: [main]
  pull_request:

env:
  TF_VERSION: 1.5.0
  VAULT_ADDR: https://vault.example.com:8200

jobs:
  terraform:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v2
        with:
          terraform_version: ${{ env.TF_VERSION }}

      - name: Authenticate to Vault
        id: vault-auth
        run: |
          # AppRole authentication
          VAULT_TOKEN=$(curl -s \
            --request POST \
            --data "{\"role_id\":\"${{ secrets.VAULT_ROLE_ID }}\",\"secret_id\":\"${{ secrets.VAULT_SECRET_ID }}\"}" \
            ${VAULT_ADDR}/v1/auth/approle/login | jq -r '.auth.client_token')

          echo "::add-mask::$VAULT_TOKEN"
          echo "VAULT_TOKEN=$VAULT_TOKEN" >> $GITHUB_ENV

      - name: Terraform Init
        run: terraform init

      - name: Terraform Plan
        run: terraform plan -out=tfplan
        env:
          TF_VAR_vault_role_id: ${{ secrets.VAULT_ROLE_ID }}
          TF_VAR_vault_secret_id: ${{ secrets.VAULT_SECRET_ID }}

      - name: Terraform Apply
        if: github.ref == 'refs/heads/main' && github.event_name == 'push'
        run: terraform apply -auto-approve tfplan
        env:
          TF_VAR_vault_role_id: ${{ secrets.VAULT_ROLE_ID }}
          TF_VAR_vault_secret_id: ${{ secrets.VAULT_SECRET_ID }}

      - name: Revoke Vault Token
        if: always()
        run: |
          curl -s \
            --request POST \
            --header "X-Vault-Token: $VAULT_TOKEN" \
            ${VAULT_ADDR}/v1/auth/token/revoke-self
```

**GitLab CI Example**:
```yaml
# .gitlab-ci.yml
stages:
  - validate
  - plan
  - apply

variables:
  TF_VERSION: "1.5.0"
  VAULT_ADDR: "https://vault.example.com:8200"

before_script:
  - apk add --no-cache curl jq
  - |
    # Authenticate to Vault
    export VAULT_TOKEN=$(curl -s \
      --request POST \
      --data "{\"role_id\":\"${VAULT_ROLE_ID}\",\"secret_id\":\"${VAULT_SECRET_ID}\"}" \
      ${VAULT_ADDR}/v1/auth/approle/login | jq -r '.auth.client_token')

terraform_plan:
  stage: plan
  image: hashicorp/terraform:$TF_VERSION
  script:
    - terraform init
    - terraform plan -out=tfplan
  artifacts:
    paths:
      - tfplan
  only:
    - merge_requests
    - main

terraform_apply:
  stage: apply
  image: hashicorp/terraform:$TF_VERSION
  script:
    - terraform init
    - terraform apply -auto-approve tfplan
  dependencies:
    - terraform_plan
  only:
    - main
  when: manual

after_script:
  - |
    # Revoke Vault token
    if [ -n "$VAULT_TOKEN" ]; then
      curl -s --request POST \
        --header "X-Vault-Token: $VAULT_TOKEN" \
        ${VAULT_ADDR}/v1/auth/token/revoke-self
    fi
```

### Component 5: Advanced Patterns

**Pattern 1: Multi-Account AWS Deployment**:
```hcl
# multi_account.tf

# Different Vault roles for different AWS accounts
data "vault_aws_access_credentials" "production" {
  backend = "aws"
  role    = "terraform-deployer-prod"
  type    = "sts"
}

data "vault_aws_access_credentials" "staging" {
  backend = "aws"
  role    = "terraform-deployer-staging"
  type    = "sts"
}

# Provider for production account
provider "aws" {
  alias      = "production"
  region     = "us-east-1"
  access_key = data.vault_aws_access_credentials.production.access_key
  secret_key = data.vault_aws_access_credentials.production.secret_key
  token      = data.vault_aws_access_credentials.production.security_token
}

# Provider for staging account
provider "aws" {
  alias      = "staging"
  region     = "us-east-1"
  access_key = data.vault_aws_access_credentials.staging.access_key
  secret_key = data.vault_aws_access_credentials.staging.secret_key
  token      = data.vault_aws_access_credentials.staging.security_token
}

# Resources in production
resource "aws_vpc" "production" {
  provider   = aws.production
  cidr_block = "10.0.0.0/16"

  tags = {
    Environment = "Production"
  }
}

# Resources in staging
resource "aws_vpc" "staging" {
  provider   = aws.staging
  cidr_block = "10.1.0.0/16"

  tags = {
    Environment = "Staging"
  }
}
```

**Pattern 2: Credential Caching for Performance**:
```hcl
# credential_caching.tf

# Cache credentials in local file (use with caution)
locals {
  credentials_file = "${path.module}/.terraform/aws_credentials.json"

  # Check if cached credentials are still valid
  use_cached_credentials = (
    fileexists(local.credentials_file) &&
    (time() - file(local.credentials_file).last_modified) < 3000
  )
}

# Fetch new credentials only if needed
data "vault_aws_access_credentials" "terraform" {
  count = local.use_cached_credentials ? 0 : 1

  backend = "aws"
  role    = "terraform-deployer"
  type    = "sts"
}

# Note: Implement proper caching mechanism in production
```

**Pattern 3: Emergency Break-Glass Access**:
```hcl
# emergency_access.tf

# Vault policy for emergency access
resource "vault_policy" "emergency" {
  name = "emergency-aws-access"

  policy = <<EOT
# Emergency access to AWS credentials
path "aws/creds/terraform-deployer" {
  capabilities = ["read"]

  # Require MFA for emergency access
  mfa_methods = ["my_totp"]
}

# Audit emergency access
path "sys/audit" {
  capabilities = ["read"]
}
EOT
}

# Separate role for emergency access with logging
resource "vault_aws_secret_backend_role" "emergency" {
  backend         = vault_aws_secret_backend.aws.path
  name            = "emergency-access"
  credential_type = "assumed_role"

  role_arns = [var.emergency_role_arn]

  default_sts_ttl = 900   # 15 minutes
  max_sts_ttl     = 1800  # 30 minutes
}
```

## Monitoring and Audit

### Vault Audit Logging

**Enable Audit Device**:
```bash
# Enable file audit device
vault audit enable file file_path=/var/log/vault/audit.log

# Enable syslog audit device
vault audit enable syslog tag="vault" facility="AUTH"
```

**Audit Log Analysis**:
```python
#!/usr/bin/env python3
# analyze_vault_aws_audit.py

import json
from datetime import datetime
from collections import defaultdict

def analyze_vault_audit_logs(log_file):
    credential_requests = defaultdict(int)
    roles_used = defaultdict(int)

    with open(log_file, 'r') as f:
        for line in f:
            try:
                entry = json.loads(line)

                # Check for AWS credential requests
                if 'request' in entry:
                    path = entry['request'].get('path', '')

                    if 'aws/creds/' in path or 'aws/sts/' in path:
                        role = path.split('/')[-1]
                        roles_used[role] += 1

                        user = entry['auth'].get('display_name', 'unknown')
                        credential_requests[user] += 1

                        print(f"AWS Credential Request:")
                        print(f"  Time: {entry['time']}")
                        print(f"  User: {user}")
                        print(f"  Role: {role}")
                        print(f"  TTL: {entry['request'].get('data', {}).get('ttl', 'default')}")
                        print()
            except json.JSONDecodeError:
                continue

    print("\n=== Summary ===")
    print("\nCredential Requests by User:")
    for user, count in sorted(credential_requests.items()):
        print(f"  {user}: {count}")

    print("\nRoles Usage:")
    for role, count in sorted(roles_used.items()):
        print(f"  {role}: {count}")

if __name__ == '__main__':
    import sys
    if len(sys.argv) < 2:
        print("Usage: python analyze_vault_aws_audit.py <audit.log>")
        sys.exit(1)

    analyze_vault_audit_logs(sys.argv[1])
```

### AWS CloudTrail Integration

**Track STS Credential Usage**:
```bash
#!/bin/bash
# track-sts-usage.sh

# Query CloudTrail for AssumeRole events from Vault
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=AssumeRole \
  --max-results 50 \
  --query 'Events[?contains(CloudTrailEvent, `vault-secrets-engine`)].{Time:EventTime,User:Username,Resource:Resources}' \
  --output table
```

## Security Best Practices

### Least Privilege IAM Policies

**Principle**: Grant only necessary permissions

**Example**:
```hcl
# Specific permissions instead of FullAccess
resource "aws_iam_role_policy" "terraform_specific" {
  name = "terraform-specific-permissions"
  role = aws_iam_role.terraform_deployer.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "ec2:DescribeInstances",
          "ec2:DescribeVpcs",
          "ec2:RunInstances",
          "ec2:TerminateInstances",
          "ec2:CreateTags"
        ]
        Resource = "*"
      },
      {
        Effect = "Allow"
        Action = [
          "s3:GetObject",
          "s3:PutObject",
          "s3:DeleteObject"
        ]
        Resource = "arn:aws:s3:::my-terraform-bucket/*"
      }
    ]
  })
}
```

### Token and Credential TTL Management

**Guidelines**:
- Use shortest possible TTLs
- Match TTL to operation duration
- Implement automatic renewal for long operations
- Monitor expiration and renew proactively

### Vault Policy Security

**Example Secure Policy**:
```hcl
# Granular Vault policy
resource "vault_policy" "terraform_limited" {
  name = "terraform-limited-aws"

  policy = <<EOT
# Only allow reading specific AWS role
path "aws/creds/terraform-deployer" {
  capabilities = ["read"]
}

# Deny all other AWS paths
path "aws/*" {
  capabilities = ["deny"]
}

# Allow token renewal
path "auth/token/renew-self" {
  capabilities = ["update"]
}

# Allow checking own token
path "auth/token/lookup-self" {
  capabilities = ["read"]
}
EOT
}
```

## Common Challenges and Solutions

### Challenge 1: Credential Expiration During Long Runs

**Problem**: Terraform runs exceed credential TTL

**Solution**:
```bash
#!/bin/bash
# terraform-with-renewal.sh

# Function to renew Vault token
renew_vault_token() {
  vault token renew > /dev/null 2>&1
}

# Run Terraform with token renewal
terraform init

# Start background token renewal
while true; do
  sleep 1800  # Renew every 30 minutes
  renew_vault_token
done &
RENEWAL_PID=$!

# Run Terraform
terraform apply -auto-approve

# Stop renewal process
kill $RENEWAL_PID
```

### Challenge 2: Multiple Provider Instances

**Problem**: Need different credentials for different resources

**Solution**: Use provider aliases with different Vault roles

### Challenge 3: Credential Caching Issues

**Problem**: Stale credentials in Terraform provider cache

**Solution**:
- Use `terraform init -reconfigure` to clear cache
- Implement explicit refresh logic
- Monitor credential expiration

## Best Practices Summary

1. **Use Shortest TTLs**: Match credential lifetime to operation duration
2. **Implement Least Privilege**: Grant minimal necessary permissions
3. **Enable Audit Logging**: Track all credential generation
4. **Automate Rotation**: Never manually rotate credentials
5. **Use AssumeRole**: Prefer STS over IAM users
6. **Monitor Usage**: Track credential generation patterns
7. **Test Thoroughly**: Validate credential generation in non-prod
8. **Document Roles**: Clear documentation of Vault roles and purposes
9. **Secure Vault Access**: Protect Vault authentication credentials
10. **Regular Reviews**: Audit IAM policies and Vault configurations

## Key Takeaways

- Dynamic credentials eliminate static credential management
- Vault AWS secrets engine automates credential lifecycle
- Short-lived credentials reduce security exposure
- Least-privilege access is easier to maintain
- Complete audit trail supports compliance
- Integration with Terraform is straightforward
- CI/CD pipelines benefit from automation
- Monitoring and alerting are essential
- Regular security reviews ensure ongoing effectiveness
- Dynamic credentials are foundation for Zero Trust security

## Next Steps

1. Set up Vault cluster (or use HCP Vault)
2. Create AWS IAM roles for Vault
3. Enable and configure AWS secrets engine
4. Create Vault roles for different use cases
5. Configure Vault policies for access control
6. Update Terraform configurations
7. Test credential generation in development
8. Implement CI/CD integration
9. Enable audit logging and monitoring
10. Train team on new workflow
11. Document procedures and troubleshooting
12. Gradually migrate from static credentials
13. Regular security audits
14. Continuous optimization
