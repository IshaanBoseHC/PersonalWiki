# Deploy AWS Landing Zone with Terraform

**Duration**: 38 minutes | **Edition**: Open Source | **Difficulty**: Advanced

## Overview

This validated pattern provides a comprehensive framework for deploying an AWS Landing Zone using Terraform, following AWS Well-Architected Framework principles and AWS Control Tower best practices. The pattern establishes foundational multi-account infrastructure with centralized governance, security, networking, and operational management capabilities.

## Problem Statement

Organizations adopting AWS face significant architectural challenges:
- Complex multi-account setup and management
- Inconsistent security and governance controls
- Lack of centralized identity and access management
- Fragmented networking and connectivity
- Difficulty enforcing compliance requirements
- Manual account provisioning processes
- Limited visibility across accounts
- Inconsistent tagging and cost allocation

Without a well-architected landing zone:
- Security posture weakens across accounts
- Compliance violations increase
- Operational complexity grows exponentially
- Cost visibility and optimization suffer
- Team productivity decreases
- Disaster recovery capabilities are limited
- Audit and governance become difficult

## Key Concepts

### AWS Landing Zone Architecture

**Core Components**:

```
AWS Landing Zone
├── AWS Organizations (Multi-account management)
├── AWS Control Tower (Guardrails and automation)
├── AWS Single Sign-On (Centralized identity)
├── Organizational Units (Account grouping)
├── Service Control Policies (Permission boundaries)
├── Network Hub (Transit Gateway, VPC)
├── Security Services (CloudTrail, GuardDuty, Config)
└── Centralized Logging (CloudWatch, S3)
```

### Multi-Account Strategy

```
Root Account (Management)
├── Security OU
│   ├── Log Archive Account
│   └── Security Tooling Account
├── Infrastructure OU
│   ├── Shared Services Account
│   └── Network Account
└── Workload OUs
    ├── Production OU
    │   └── Application Accounts
    ├── Non-Production OU
    │   ├── Development Accounts
    │   └── Staging Accounts
    └── Sandbox OU
        └── Experimentation Accounts
```

### Design Principles

**Separation of Duties**: Isolate security, infrastructure, and application concerns

**Automated Account Provisioning**: Self-service account creation with guardrails

**Centralized Logging**: Aggregate logs and events for compliance and security

**Network Segmentation**: Isolated VPCs with controlled connectivity

**Policy-Based Governance**: Automated compliance through SCPs and Config Rules

## Prerequisites

### Technical Requirements
- Terraform CLI (1.0+)
- AWS CLI configured
- Root account access for initial setup
- Understanding of AWS Organizations
- Git for version control

### Access Requirements
- AWS root account credentials (initial setup only)
- IAM administrator permissions
- Organizations administrative access
- Ability to create and manage accounts
- SCP management permissions

### Knowledge Requirements
- AWS services and architecture
- Terraform and AWS provider
- Networking concepts (VPC, Transit Gateway)
- IAM and security best practices
- AWS Organizations structure

## Landing Zone Components

### Component 1: AWS Organizations Setup

**Purpose**: Multi-account management and organizational hierarchy

**Terraform Implementation**:
```hcl
# organizations.tf

# Enable all features in AWS Organizations
resource "aws_organizations_organization" "main" {
  aws_service_access_principals = [
    "cloudtrail.amazonaws.com",
    "config.amazonaws.com",
    "guardduty.amazonaws.com",
    "securityhub.amazonaws.com",
    "sso.amazonaws.com",
    "access-analyzer.amazonaws.com",
  ]

  feature_set = "ALL"

  enabled_policy_types = [
    "SERVICE_CONTROL_POLICY",
    "TAG_POLICY",
  ]
}

# Organizational Units
resource "aws_organizations_organizational_unit" "security" {
  name      = "Security"
  parent_id = aws_organizations_organization.main.roots[0].id
}

resource "aws_organizations_organizational_unit" "infrastructure" {
  name      = "Infrastructure"
  parent_id = aws_organizations_organization.main.roots[0].id
}

resource "aws_organizations_organizational_unit" "workloads" {
  name      = "Workloads"
  parent_id = aws_organizations_organization.main.roots[0].id
}

resource "aws_organizations_organizational_unit" "production" {
  name      = "Production"
  parent_id = aws_organizations_organizational_unit.workloads.id
}

resource "aws_organizations_organizational_unit" "non_production" {
  name      = "Non-Production"
  parent_id = aws_organizations_organizational_unit.workloads.id
}

resource "aws_organizations_organizational_unit" "sandbox" {
  name      = "Sandbox"
  parent_id = aws_organizations_organizational_unit.workloads.id
}

# Core Accounts
resource "aws_organizations_account" "log_archive" {
  name      = "Log Archive"
  email     = var.log_archive_account_email
  parent_id = aws_organizations_organizational_unit.security.id

  lifecycle {
    prevent_destroy = true
  }

  tags = {
    Purpose     = "Centralized Logging"
    Environment = "Security"
  }
}

resource "aws_organizations_account" "security" {
  name      = "Security Tooling"
  email     = var.security_account_email
  parent_id = aws_organizations_organizational_unit.security.id

  lifecycle {
    prevent_destroy = true
  }

  tags = {
    Purpose     = "Security Services"
    Environment = "Security"
  }
}

resource "aws_organizations_account" "network" {
  name      = "Network"
  email     = var.network_account_email
  parent_id = aws_organizations_organizational_unit.infrastructure.id

  lifecycle {
    prevent_destroy = true
  }

  tags = {
    Purpose     = "Network Hub"
    Environment = "Infrastructure"
  }
}

resource "aws_organizations_account" "shared_services" {
  name      = "Shared Services"
  email     = var.shared_services_account_email
  parent_id = aws_organizations_organizational_unit.infrastructure.id

  lifecycle {
    prevent_destroy = true
  }

  tags = {
    Purpose     = "Shared Infrastructure"
    Environment = "Infrastructure"
  }
}
```

### Component 2: Service Control Policies

**Purpose**: Permission boundaries and compliance enforcement

**SCP Definitions**:
```hcl
# service_control_policies.tf

# Deny leaving organization
resource "aws_organizations_policy" "deny_leave_org" {
  name        = "DenyLeaveOrganization"
  description = "Prevents accounts from leaving the organization"
  type        = "SERVICE_CONTROL_POLICY"

  content = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect   = "Deny"
        Action   = "organizations:LeaveOrganization"
        Resource = "*"
      }
    ]
  })
}

# Deny root user access
resource "aws_organizations_policy" "deny_root_account" {
  name        = "DenyRootAccount"
  description = "Denies all actions for root user"
  type        = "SERVICE_CONTROL_POLICY"

  content = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect    = "Deny"
        Action    = "*"
        Resource  = "*"
        Condition = {
          StringLike = {
            "aws:PrincipalArn" = "arn:aws:iam::*:root"
          }
        }
      }
    ]
  })
}

# Require encryption
resource "aws_organizations_policy" "require_encryption" {
  name        = "RequireEncryption"
  description = "Requires encryption for S3 and EBS"
  type        = "SERVICE_CONTROL_POLICY"

  content = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Deny"
        Action = [
          "s3:PutObject"
        ]
        Resource = "*"
        Condition = {
          StringNotEquals = {
            "s3:x-amz-server-side-encryption" = "AES256"
          }
        }
      },
      {
        Effect = "Deny"
        Action = [
          "ec2:RunInstances"
        ]
        Resource = "arn:aws:ec2:*:*:volume/*"
        Condition = {
          Bool = {
            "ec2:Encrypted" = "false"
          }
        }
      }
    ]
  })
}

# Restrict regions
resource "aws_organizations_policy" "restrict_regions" {
  name        = "RestrictRegions"
  description = "Restricts operations to approved regions"
  type        = "SERVICE_CONTROL_POLICY"

  content = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Deny"
        Action = "*"
        Resource = "*"
        Condition = {
          StringNotEquals = {
            "aws:RequestedRegion" = var.allowed_regions
          }
        }
      }
    ]
  })
}

# Prevent deletion of CloudTrail
resource "aws_organizations_policy" "protect_cloudtrail" {
  name        = "ProtectCloudTrail"
  description = "Prevents deletion or modification of CloudTrail"
  type        = "SERVICE_CONTROL_POLICY"

  content = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Deny"
        Action = [
          "cloudtrail:DeleteTrail",
          "cloudtrail:StopLogging",
          "cloudtrail:UpdateTrail"
        ]
        Resource = "*"
      }
    ]
  })
}

# Apply SCPs to OUs
resource "aws_organizations_policy_attachment" "security_baseline" {
  policy_id = aws_organizations_policy.deny_leave_org.id
  target_id = aws_organizations_organization.main.roots[0].id
}

resource "aws_organizations_policy_attachment" "deny_root_workloads" {
  policy_id = aws_organizations_policy.deny_root_account.id
  target_id = aws_organizations_organizational_unit.workloads.id
}

resource "aws_organizations_policy_attachment" "require_encryption_all" {
  policy_id = aws_organizations_policy.require_encryption.id
  target_id = aws_organizations_organization.main.roots[0].id
}

resource "aws_organizations_policy_attachment" "restrict_regions_workloads" {
  policy_id = aws_organizations_policy.restrict_regions.id
  target_id = aws_organizations_organizational_unit.workloads.id
}
```

### Component 3: Centralized Logging

**Purpose**: Aggregate logs and audit trails

**CloudTrail Configuration**:
```hcl
# cloudtrail.tf

# S3 bucket for CloudTrail logs (in Log Archive account)
resource "aws_s3_bucket" "cloudtrail" {
  provider = aws.log_archive

  bucket = "${var.organization_name}-cloudtrail-logs"

  lifecycle {
    prevent_destroy = true
  }

  tags = {
    Purpose = "CloudTrail Logs"
  }
}

resource "aws_s3_bucket_versioning" "cloudtrail" {
  provider = aws.log_archive
  bucket   = aws_s3_bucket.cloudtrail.id

  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "cloudtrail" {
  provider = aws.log_archive
  bucket   = aws_s3_bucket.cloudtrail.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm     = "aws:kms"
      kms_master_key_id = aws_kms_key.cloudtrail.arn
    }
  }
}

resource "aws_s3_bucket_public_access_block" "cloudtrail" {
  provider = aws.log_archive
  bucket   = aws_s3_bucket.cloudtrail.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_policy" "cloudtrail" {
  provider = aws.log_archive
  bucket   = aws_s3_bucket.cloudtrail.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid    = "AWSCloudTrailAclCheck"
        Effect = "Allow"
        Principal = {
          Service = "cloudtrail.amazonaws.com"
        }
        Action   = "s3:GetBucketAcl"
        Resource = aws_s3_bucket.cloudtrail.arn
      },
      {
        Sid    = "AWSCloudTrailWrite"
        Effect = "Allow"
        Principal = {
          Service = "cloudtrail.amazonaws.com"
        }
        Action   = "s3:PutObject"
        Resource = "${aws_s3_bucket.cloudtrail.arn}/*"
        Condition = {
          StringEquals = {
            "s3:x-amz-acl" = "bucket-owner-full-control"
          }
        }
      }
    ]
  })
}

# KMS key for CloudTrail encryption
resource "aws_kms_key" "cloudtrail" {
  provider = aws.log_archive

  description             = "CloudTrail encryption key"
  deletion_window_in_days = 30
  enable_key_rotation     = true

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid    = "Enable IAM User Permissions"
        Effect = "Allow"
        Principal = {
          AWS = "arn:aws:iam::${data.aws_caller_identity.log_archive.account_id}:root"
        }
        Action   = "kms:*"
        Resource = "*"
      },
      {
        Sid    = "Allow CloudTrail to encrypt logs"
        Effect = "Allow"
        Principal = {
          Service = "cloudtrail.amazonaws.com"
        }
        Action = [
          "kms:GenerateDataKey*",
          "kms:DecryptDataKey"
        ]
        Resource = "*"
      }
    ]
  })
}

resource "aws_kms_alias" "cloudtrail" {
  provider = aws.log_archive

  name          = "alias/cloudtrail"
  target_key_id = aws_kms_key.cloudtrail.key_id
}

# Organization-wide CloudTrail
resource "aws_cloudtrail" "organization" {
  provider = aws.management

  name                          = "${var.organization_name}-organization-trail"
  s3_bucket_name                = aws_s3_bucket.cloudtrail.id
  include_global_service_events = true
  is_multi_region_trail         = true
  is_organization_trail         = true
  kms_key_id                    = aws_kms_key.cloudtrail.arn

  event_selector {
    read_write_type           = "All"
    include_management_events = true

    data_resource {
      type   = "AWS::S3::Object"
      values = ["arn:aws:s3:::*/"]
    }

    data_resource {
      type   = "AWS::Lambda::Function"
      values = ["arn:aws:lambda:*:*:function/*"]
    }
  }

  insight_selector {
    insight_type = "ApiCallRateInsight"
  }

  depends_on = [aws_s3_bucket_policy.cloudtrail]
}
```

### Component 4: Network Hub Architecture

**Purpose**: Centralized networking with Transit Gateway

**Transit Gateway Setup**:
```hcl
# transit_gateway.tf (in Network account)

resource "aws_ec2_transit_gateway" "main" {
  provider = aws.network

  description                     = "Landing Zone Transit Gateway"
  amazon_side_asn                 = var.transit_gateway_asn
  default_route_table_association = "disable"
  default_route_table_propagation = "disable"
  dns_support                     = "enable"
  vpn_ecmp_support                = "enable"

  tags = {
    Name = "${var.organization_name}-tgw"
  }
}

# Route tables for different environment types
resource "aws_ec2_transit_gateway_route_table" "production" {
  provider = aws.network

  transit_gateway_id = aws_ec2_transit_gateway.main.id

  tags = {
    Name        = "production-rt"
    Environment = "Production"
  }
}

resource "aws_ec2_transit_gateway_route_table" "non_production" {
  provider = aws.network

  transit_gateway_id = aws_ec2_transit_gateway.main.id

  tags = {
    Name        = "non-production-rt"
    Environment = "Non-Production"
  }
}

resource "aws_ec2_transit_gateway_route_table" "shared" {
  provider = aws.network

  transit_gateway_id = aws_ec2_transit_gateway.main.id

  tags = {
    Name        = "shared-services-rt"
    Environment = "Shared"
  }
}

# Share Transit Gateway with Organization
resource "aws_ram_resource_share" "transit_gateway" {
  provider = aws.network

  name                      = "transit-gateway-share"
  allow_external_principals = false

  tags = {
    Purpose = "Share Transit Gateway with Organization"
  }
}

resource "aws_ram_resource_association" "transit_gateway" {
  provider = aws.network

  resource_arn       = aws_ec2_transit_gateway.main.arn
  resource_share_arn = aws_ram_resource_share.transit_gateway.arn
}

resource "aws_ram_principal_association" "organization" {
  provider = aws.network

  principal          = aws_organizations_organization.main.arn
  resource_share_arn = aws_ram_resource_share.transit_gateway.arn
}

# Inspection VPC (for firewall/IDS)
resource "aws_vpc" "inspection" {
  provider = aws.network

  cidr_block           = var.inspection_vpc_cidr
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name = "${var.organization_name}-inspection-vpc"
  }
}

resource "aws_subnet" "inspection" {
  provider = aws.network
  count    = length(var.availability_zones)

  vpc_id            = aws_vpc.inspection.id
  cidr_block        = cidrsubnet(var.inspection_vpc_cidr, 4, count.index)
  availability_zone = var.availability_zones[count.index]

  tags = {
    Name = "${var.organization_name}-inspection-subnet-${count.index + 1}"
  }
}

# Network Firewall
resource "aws_networkfirewall_firewall_policy" "main" {
  provider = aws.network

  name = "${var.organization_name}-firewall-policy"

  firewall_policy {
    stateless_default_actions          = ["aws:forward_to_sfe"]
    stateless_fragment_default_actions = ["aws:forward_to_sfe"]

    stateful_rule_group_reference {
      resource_arn = aws_networkfirewall_rule_group.allow_domains.arn
    }
  }
}

resource "aws_networkfirewall_rule_group" "allow_domains" {
  provider = aws.network

  capacity = 100
  name     = "allow-domains"
  type     = "STATEFUL"

  rule_group {
    rules_source {
      rules_source_list {
        generated_rules_type = "ALLOWLIST"
        target_types         = ["HTTP_HOST", "TLS_SNI"]
        targets              = var.allowed_domains
      }
    }
  }
}

resource "aws_networkfirewall_firewall" "main" {
  provider = aws.network

  name                = "${var.organization_name}-firewall"
  firewall_policy_arn = aws_networkfirewall_firewall_policy.main.arn
  vpc_id              = aws_vpc.inspection.id

  dynamic "subnet_mapping" {
    for_each = aws_subnet.inspection[*].id

    content {
      subnet_id = subnet_mapping.value
    }
  }

  tags = {
    Name = "${var.organization_name}-firewall"
  }
}
```

### Component 5: Workload VPC Module

**Purpose**: Standardized VPC for application workloads

**VPC Module** (`modules/workload-vpc/main.tf`):
```hcl
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = merge(
    var.tags,
    {
      Name = "${var.name}-vpc"
    }
  )
}

# Private subnets
resource "aws_subnet" "private" {
  count = length(var.availability_zones)

  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet(var.vpc_cidr, 4, count.index)
  availability_zone = var.availability_zones[count.index]

  tags = merge(
    var.tags,
    {
      Name = "${var.name}-private-${count.index + 1}"
      Tier = "Private"
    }
  )
}

# Public subnets (if needed)
resource "aws_subnet" "public" {
  count = var.create_public_subnets ? length(var.availability_zones) : 0

  vpc_id                  = aws_vpc.main.id
  cidr_block              = cidrsubnet(var.vpc_cidr, 4, count.index + 10)
  availability_zone       = var.availability_zones[count.index]
  map_public_ip_on_launch = true

  tags = merge(
    var.tags,
    {
      Name = "${var.name}-public-${count.index + 1}"
      Tier = "Public"
    }
  )
}

# Internet Gateway (if public subnets)
resource "aws_internet_gateway" "main" {
  count = var.create_public_subnets ? 1 : 0

  vpc_id = aws_vpc.main.id

  tags = merge(
    var.tags,
    {
      Name = "${var.name}-igw"
    }
  )
}

# NAT Gateways
resource "aws_eip" "nat" {
  count = var.create_public_subnets ? length(var.availability_zones) : 0

  domain = "vpc"

  tags = merge(
    var.tags,
    {
      Name = "${var.name}-nat-eip-${count.index + 1}"
    }
  )
}

resource "aws_nat_gateway" "main" {
  count = var.create_public_subnets ? length(var.availability_zones) : 0

  allocation_id = aws_eip.nat[count.index].id
  subnet_id     = aws_subnet.public[count.index].id

  tags = merge(
    var.tags,
    {
      Name = "${var.name}-nat-${count.index + 1}"
    }
  )

  depends_on = [aws_internet_gateway.main]
}

# Transit Gateway attachment
resource "aws_ec2_transit_gateway_vpc_attachment" "main" {
  subnet_ids         = aws_subnet.private[*].id
  transit_gateway_id = var.transit_gateway_id
  vpc_id             = aws_vpc.main.id

  transit_gateway_default_route_table_association = false
  transit_gateway_default_route_table_propagation = false

  tags = merge(
    var.tags,
    {
      Name = "${var.name}-tgw-attachment"
    }
  )
}

# Route table for private subnets
resource "aws_route_table" "private" {
  count = length(var.availability_zones)

  vpc_id = aws_vpc.main.id

  route {
    cidr_block           = "0.0.0.0/0"
    transit_gateway_id   = var.transit_gateway_id
  }

  tags = merge(
    var.tags,
    {
      Name = "${var.name}-private-rt-${count.index + 1}"
    }
  )
}

resource "aws_route_table_association" "private" {
  count = length(var.availability_zones)

  subnet_id      = aws_subnet.private[count.index].id
  route_table_id = aws_route_table.private[count.index].id
}

# VPC Flow Logs
resource "aws_flow_log" "main" {
  iam_role_arn    = var.flow_logs_role_arn
  log_destination = var.flow_logs_destination_arn
  traffic_type    = "ALL"
  vpc_id          = aws_vpc.main.id

  tags = merge(
    var.tags,
    {
      Name = "${var.name}-flow-logs"
    }
  )
}

output "vpc_id" {
  value = aws_vpc.main.id
}

output "vpc_cidr" {
  value = aws_vpc.main.cidr_block
}

output "private_subnet_ids" {
  value = aws_subnet.private[*].id
}

output "public_subnet_ids" {
  value = aws_subnet.public[*].id
}
```

### Component 6: Security Services

**Purpose**: Enable AWS security services across organization

**Security Configuration**:
```hcl
# security_services.tf

# AWS Config (in Security account)
resource "aws_config_configuration_recorder" "main" {
  provider = aws.security

  name     = "organization-config-recorder"
  role_arn = aws_iam_role.config.arn

  recording_group {
    all_supported                 = true
    include_global_resource_types = true
  }
}

resource "aws_config_delivery_channel" "main" {
  provider = aws.security

  name           = "organization-config-delivery"
  s3_bucket_name = aws_s3_bucket.config.bucket

  depends_on = [aws_config_configuration_recorder.main]
}

resource "aws_config_configuration_recorder_status" "main" {
  provider = aws.security

  name       = aws_config_configuration_recorder.main.name
  is_enabled = true

  depends_on = [aws_config_delivery_channel.main]
}

# GuardDuty
resource "aws_guardduty_detector" "main" {
  provider = aws.security

  enable                       = true
  finding_publishing_frequency = "FIFTEEN_MINUTES"

  datasources {
    s3_logs {
      enable = true
    }
    kubernetes {
      audit_logs {
        enable = true
      }
    }
  }
}

resource "aws_guardduty_organization_admin_account" "main" {
  admin_account_id = aws_organizations_account.security.id
}

# Security Hub
resource "aws_securityhub_account" "main" {
  provider = aws.security
}

resource "aws_securityhub_organization_admin_account" "main" {
  admin_account_id = aws_organizations_account.security.id
}

resource "aws_securityhub_finding_aggregator" "main" {
  provider = aws.security

  linking_mode = "ALL_REGIONS"

  depends_on = [aws_securityhub_account.main]
}

# Enable AWS Security Hub standards
resource "aws_securityhub_standards_subscription" "cis" {
  provider = aws.security

  standards_arn = "arn:aws:securityhub:::ruleset/cis-aws-foundations-benchmark/v/1.2.0"

  depends_on = [aws_securityhub_account.main]
}

resource "aws_securityhub_standards_subscription" "pci_dss" {
  provider = aws.security

  standards_arn = "arn:aws:securityhub:${var.region}::standards/pci-dss/v/3.2.1"

  depends_on = [aws_securityhub_account.main]
}

# AWS Access Analyzer
resource "aws_accessanalyzer_analyzer" "organization" {
  provider = aws.security

  analyzer_name = "organization-analyzer"
  type          = "ORGANIZATION"
}
```

## Deployment Process

### Phase 1: Bootstrap

**Initial Setup Script**:
```bash
#!/bin/bash
# bootstrap-landing-zone.sh

set -e

echo "Bootstrapping AWS Landing Zone..."

# Verify root account access
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
echo "Setting up for account: $ACCOUNT_ID"

# Create Terraform state bucket
STATE_BUCKET="terraform-state-$ACCOUNT_ID"
aws s3api create-bucket \
  --bucket "$STATE_BUCKET" \
  --region us-east-1

aws s3api put-bucket-versioning \
  --bucket "$STATE_BUCKET" \
  --versioning-configuration Status=Enabled

aws s3api put-bucket-encryption \
  --bucket "$STATE_BUCKET" \
  --server-side-encryption-configuration '{
    "Rules": [{
      "ApplyServerSideEncryptionByDefault": {
        "SSEAlgorithm": "AES256"
      }
    }]
  }'

aws s3api put-public-access-block \
  --bucket "$STATE_BUCKET" \
  --public-access-block-configuration \
    BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true

# Create DynamoDB table for state locking
aws dynamodb create-table \
  --table-name terraform-state-lock \
  --attribute-definitions AttributeName=LockID,AttributeType=S \
  --key-schema AttributeName=LockID,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST \
  --region us-east-1

echo "Bootstrap complete!"
echo "State bucket: $STATE_BUCKET"
```

### Phase 2: Core Landing Zone Deployment

**Deployment Stages**:
```bash
#!/bin/bash
# deploy-landing-zone.sh

# Stage 1: Organizations and accounts
terraform apply -target=aws_organizations_organization.main
terraform apply -target=aws_organizations_organizational_unit
terraform apply -target=aws_organizations_account

# Stage 2: Service Control Policies
terraform apply -target=aws_organizations_policy

# Stage 3: Logging infrastructure
terraform apply -target=aws_s3_bucket.cloudtrail
terraform apply -target=aws_cloudtrail.organization

# Stage 4: Network hub
terraform apply -target=aws_ec2_transit_gateway.main

# Stage 5: Security services
terraform apply -target=aws_guardduty_detector.main
terraform apply -target=aws_securityhub_account.main

# Stage 6: Complete deployment
terraform apply
```

## Testing and Validation

### Compliance Validation

**Config Rules Check**:
```bash
# Check Config compliance
aws configservice describe-compliance-by-config-rule \
  --region us-east-1 \
  --query 'ComplianceByConfigRules[?Compliance.ComplianceType==`NON_COMPLIANT`]'

# GuardDuty findings
aws guardduty list-findings \
  --detector-id $(aws guardduty list-detectors --query 'DetectorIds[0]' --output text)

# Security Hub summary
aws securityhub get-findings \
  --filters '{"SeverityLabel":[{"Value":"CRITICAL","Comparison":"EQUALS"}]}'
```

### Network Connectivity Testing

**Test Script**:
```python
#!/usr/bin/env python3
# test_network_connectivity.py

import boto3

def test_transit_gateway_attachments():
    ec2 = boto3.client('ec2')

    attachments = ec2.describe_transit_gateway_attachments()

    for attachment in attachments['TransitGatewayAttachments']:
        print(f"Attachment: {attachment['TransitGatewayAttachmentId']}")
        print(f"  State: {attachment['State']}")
        print(f"  VPC: {attachment.get('ResourceId', 'N/A')}")

def test_vpc_peering():
    ec2 = boto3.client('ec2')

    peerings = ec2.describe_vpc_peering_connections()

    for peering in peerings['VpcPeeringConnections']:
        print(f"Peering: {peering['VpcPeeringConnectionId']}")
        print(f"  Status: {peering['Status']['Code']}")

if __name__ == '__main__':
    test_transit_gateway_attachments()
    test_vpc_peering()
```

## Common Challenges and Solutions

### Challenge 1: Account Creation Limits

**Problem**: AWS limits new account creation rate

**Solution**:
- Request limit increase through AWS Support
- Implement gradual rollout
- Use account vending machine pattern
- Plan account structure in advance

### Challenge 2: SCP Conflicts

**Problem**: SCPs block legitimate operations

**Solution**:
```hcl
# Add exemptions for specific roles
resource "aws_organizations_policy" "scp_with_exemptions" {
  content = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Deny"
        Action = "s3:DeleteBucket"
        Resource = "*"
        Condition = {
          StringNotLike = {
            "aws:PrincipalArn" = [
              "arn:aws:iam::*:role/OrganizationAccountAccessRole",
              "arn:aws:iam::*:role/AdminRole"
            ]
          }
        }
      }
    ]
  })
}
```

### Challenge 3: Cross-Account Networking

**Problem**: Complexity in routing between accounts

**Solution**:
- Use Transit Gateway for centralized routing
- Document network topology
- Implement consistent CIDR allocation
- Test connectivity systematically

## Best Practices Summary

1. **Start Simple**: Deploy core components first, expand gradually
2. **Automate Everything**: Use Terraform for all infrastructure
3. **Document Thoroughly**: Maintain architecture diagrams and runbooks
4. **Test Comprehensively**: Validate each phase before proceeding
5. **Monitor Continuously**: Enable all logging and monitoring services
6. **Enforce Policies**: Use SCPs and Config Rules for compliance
7. **Plan for Growth**: Design for scalability from the start
8. **Secure by Default**: Enable security services immediately
9. **Cost Awareness**: Implement tagging and cost allocation
10. **Regular Reviews**: Audit configuration and compliance regularly

## Key Takeaways

- AWS Landing Zone provides foundational multi-account structure
- Organizations and OUs enable hierarchical governance
- SCPs enforce organizational policies automatically
- Centralized logging supports compliance and security
- Transit Gateway enables scalable network connectivity
- Security services provide comprehensive protection
- Automation through Terraform ensures consistency
- Phased deployment reduces complexity and risk
- Regular validation maintains security posture
- Landing zones evolve with organizational needs

## Next Steps

1. Review AWS Well-Architected Framework
2. Design organizational structure
3. Plan account strategy
4. Execute bootstrap script
5. Deploy core landing zone components
6. Configure security services
7. Implement network hub
8. Deploy first workload VPC
9. Validate connectivity and security
10. Document architecture
11. Train platform teams
12. Onboard application teams
13. Implement monitoring dashboards
14. Regular compliance reviews
15. Continuous optimization
