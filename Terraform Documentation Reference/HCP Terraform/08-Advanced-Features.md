# HCP Terraform Advanced Features

## Overview

HCP Terraform offers advanced features designed for enterprise-scale infrastructure management, including dynamic provider credentials, agent pools for isolated environments, Terraform Stacks for multi-environment deployments, and comprehensive API capabilities.

---

## Table of Contents

1. [Dynamic Provider Credentials](#dynamic-provider-credentials)
2. [Agents](#agents)
3. [Terraform Stacks](#terraform-stacks)
4. [API Reference](#api-reference)
5. [Security Best Practices](#security-best-practices)

---

## Dynamic Provider Credentials

### Overview

Dynamic provider credentials enhance security by generating temporary credentials for each Terraform run, eliminating the need for static credential management. HCP Terraform creates workload identity tokens compliant with OIDC standards for each run.

### How It Works

1. HCP Terraform creates a workload identity token compliant with OIDC standards
2. Token is sent to your cloud platform
3. Cloud platform verifies token using HCP Terraform's public signing key
4. Upon verification, temporary credentials are issued
5. Credentials are used during the run, then automatically discarded when complete

### Supported Platforms

- **Vault** - Dynamic secrets from HashiCorp Vault
- **AWS** - AWS IAM roles and temporary credentials
- **Google Cloud Platform (GCP)** - Service account credentials
- **Azure** - Azure managed identities
- **Kubernetes** - Kubernetes service accounts

### Configuration Process

#### Step 1: Establish Trust Relationship
Create a trust relationship between HCP Terraform and your cloud platform using OIDC provider configuration.

#### Step 2: Configure Roles and Policies
Set up appropriate roles, policies, and resource permissions for infrastructure access.

#### Step 3: Add Environment Variables
Configure environment variables in your workspace for authentication.

### AWS Configuration Example

```hcl
# Terraform configuration
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
  # Credentials are automatically assumed via dynamic credentials
}

variable "aws_region" {
  description = "AWS region"
  default     = "us-east-1"
}
```

**HCP Terraform Workspace Variables:**
```
TFC_AWS_RUN_ROLE_ARN = "arn:aws:iam::ACCOUNT-ID:role/terraform-run-role"
TFC_AWS_PLAN_ROLE_ARN = "arn:aws:iam::ACCOUNT-ID:role/terraform-plan-role"
```

**AWS IAM Trust Relationship:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::ACCOUNT-ID:oidc-provider/app.terraform.io"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "app.terraform.io:aud": "aws.workload.identity"
        },
        "StringLike": {
          "app.terraform.io:sub": "organization:ORG-NAME:project:PROJECT-NAME:workspace:WORKSPACE-NAME:run_phase:apply"
        }
      }
    }
  ]
}
```

### GCP Configuration Example

```hcl
terraform {
  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 5.0"
    }
  }
}

provider "google" {
  project = var.gcp_project
  # Dynamic credentials automatically applied
}

variable "gcp_project" {
  description = "GCP project ID"
}
```

**HCP Terraform Workspace Variables:**
```
TFC_GCP_RUN_SERVICE_ACCOUNT_EMAIL = "terraform@PROJECT-ID.iam.gserviceaccount.com"
TFC_GCP_PLAN_SERVICE_ACCOUNT_EMAIL = "terraform@PROJECT-ID.iam.gserviceaccount.com"
```

### Azure Configuration Example

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0"
    }
  }
}

provider "azurerm" {
  features {}
  subscription_id = var.subscription_id
  # Dynamic credentials automatically applied
}

variable "subscription_id" {
  description = "Azure subscription ID"
}
```

**HCP Terraform Workspace Variables:**
```
TFC_AZURE_RUN_CLIENT_ID = "CLIENT-ID"
TFC_AZURE_RUN_TENANT_ID = "TENANT-ID"
TFC_AZURE_PLAN_CLIENT_ID = "CLIENT-ID"
TFC_AZURE_PLAN_TENANT_ID = "TENANT-ID"
```

### Vault Configuration Example

```hcl
terraform {
  required_providers {
    vault = {
      source  = "hashicorp/vault"
      version = "~> 3.0"
    }
  }
}

provider "vault" {
  address = var.vault_address
  # Dynamic credentials from Vault automatically applied
}

variable "vault_address" {
  description = "Vault server address"
}

data "vault_generic_secret" "database_credentials" {
  path = "secret/data/database"
}
```

**HCP Terraform Workspace Variables:**
```
TFC_VAULT_PROVIDER_AUTH = true
TFC_VAULT_ADDR = "https://vault.example.com"
TFC_VAULT_NAMESPACE = "terraform"
TFC_VAULT_RUN_ROLE = "terraform-run"
```

### Kubernetes Configuration Example

```hcl
terraform {
  required_providers {
    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = "~> 2.0"
    }
  }
}

provider "kubernetes" {
  host  = var.kubernetes_host
  token = file(var.kubernetes_token_path)
  # Dynamic credentials automatically applied
}

variable "kubernetes_host" {
  description = "Kubernetes API host"
}

variable "kubernetes_token_path" {
  description = "Path to service account token"
}
```

**HCP Terraform Workspace Variables:**
```
TFC_KUBERNETES_RUN_AUTH_METHOD = "oidc"
TFC_KUBERNETES_RUN_ISSUER_URL = "https://kubernetes.default.svc.cluster.local"
TFC_KUBERNETES_RUN_SERVICE_ACCOUNT = "terraform"
```

### Important Considerations

- **Query Limitations**: Run-specific environment variables are required for queries. Phase-specific variables are not supported for queries.
- **Enterprise Agents**: Self-hosted HCP Terraform agents require v1.7.0 or later for dynamic credentials.
- **Network Access**: Cloud platforms need network access to OIDC metadata endpoints (`/.well-known/openid-configuration` and `/.well-known/jwks`) for JWT verification.
- **Token Expiration**: Tokens are scoped to specific run phases (plan/apply) and automatically expire.

---

## Agents

### Overview

HCP Terraform Agents enable infrastructure management in isolated, private, or on-premises environments while maintaining network security. They facilitate communication with restricted infrastructure through lightweight deployments.

### Key Capabilities

- Manage infrastructure in isolated, private, or on-premises environments
- Support for vSphere, Nutanix, OpenStack, and enterprise networking providers
- Protected enclave support
- Custom run action injection (hooks)
- Request forwarding capabilities

### Network Architecture

**Minimal Connectivity Requirement:**
- Agents need only outbound connectivity to HCP Terraform
- Private networks remain secure without special configurations
- No inbound connectivity required
- Firewall-friendly design

### Agent Pool Configuration

```hcl
# Configure agent pools in HCP Terraform
# This can be done via UI or API

# Example workspace using agent pool
terraform {
  cloud {
    organization = "my-organization"

    workspaces {
      name = "my-workspace"
    }
  }
}

# Specify agent pool in workspace settings:
# - agent_pool_id: "apool-xxxxxxxxxxxx"
```

### Agent Installation (Docker Example)

```dockerfile
FROM ubuntu:22.04

# Install Terraform agent
RUN apt-get update && apt-get install -y \
    curl \
    unzip

RUN curl -fsSL https://releases.hashicorp.com/tfc-agent/1.15.0/tfc-agent_1.15.0_linux_amd64.zip -o agent.zip
RUN unzip agent.zip && rm agent.zip

ENV TFC_AGENT_TOKEN="<your-agent-token>"
ENV TFC_ADDRESS="https://app.terraform.io"

ENTRYPOINT ["/tfc-agent"]
CMD ["-log-level=debug"]
```

### Agent Installation (Kubernetes Example)

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: terraform-agents

---
apiVersion: v1
kind: Secret
metadata:
  name: agent-credentials
  namespace: terraform-agents
type: Opaque
stringData:
  TFC_AGENT_TOKEN: "YOUR_AGENT_TOKEN"

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: terraform-agent
  namespace: terraform-agents
spec:
  replicas: 3
  selector:
    matchLabels:
      app: terraform-agent
  template:
    metadata:
      labels:
        app: terraform-agent
    spec:
      serviceAccountName: terraform-agent
      containers:
      - name: agent
        image: "hashicorp/tfc-agent:1.15.0"
        env:
        - name: TFC_AGENT_TOKEN
          valueFrom:
            secretKeyRef:
              name: agent-credentials
              key: TFC_AGENT_TOKEN
        - name: TFC_ADDRESS
          value: "https://app.terraform.io"
        - name: TFC_AGENT_LOG_LEVEL
          value: "info"
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "1Gi"
            cpu: "1000m"

---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: terraform-agent
  namespace: terraform-agents

---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: terraform-agent
rules:
- apiGroups: [""]
  resources: ["pods", "services"]
  verbs: ["get", "list", "watch"]

---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: terraform-agent
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: terraform-agent
subjects:
- kind: ServiceAccount
  name: terraform-agent
  namespace: terraform-agents
```

### Custom Run Action Injection (Hooks)

```hcl
# Pre-apply hook example
# This can be configured in agent pool settings

resource "null_resource" "pre_apply_hook" {
  provisioner "local-exec" {
    command = "echo 'Pre-apply validation starting...'"
  }
}

# Or through environment variables
locals {
  custom_env_vars = {
    "PRE_APPLY_HOOK"  = "bash -c 'echo Pre-apply validation'"
    "POST_PLAN_HOOK"  = "bash -c 'echo Post-plan analysis'"
  }
}
```

### Agent Observability

**Telemetry and Logging:**
```bash
# View agent logs
TFC_AGENT_LOG_LEVEL=debug

# Supported log levels: trace, debug, info, warn, error

# Prometheus metrics available at :9090/metrics
```

**Health Checks:**
```bash
# Agent health endpoint
curl http://localhost:9090/health
```

### Plan Considerations

Your HCP Terraform subscription tier determines maximum agent deployments:
- **Free Tier**: Limited to cloud agents only
- **Standard Tier**: Limited agent deployments
- **Plus Tier**: Extended agent capabilities
- **Business Tier**: Unlimited agent deployments

Verify your plan limits on the HCP Terraform pricing page.

---

## Terraform Stacks

### Overview

Terraform Stacks represent a configuration layer designed to simplify infrastructure module management at scale. They enable organizations to organize, deploy, and coordinate complex multi-environment infrastructure.

### Core Functionality

Stacks allow you to:
- Split Terraform configuration into components
- Deploy and manage components across multiple environments
- Maintain consistency across cloud accounts and regions
- Coordinate complex multi-environment infrastructure

### Architectural Components

**1. Component Configuration Files**
```hcl
# components/networking/main.tf
variable "environment" {
  description = "Environment name"
  type        = string
}

variable "cidr_block" {
  description = "VPC CIDR block"
  type        = string
}

module "vpc" {
  source = "terraform-aws-modules/vpc/aws"

  name            = "vpc-${var.environment}"
  cidr            = var.cidr_block
  azs             = ["us-east-1a", "us-east-1b", "us-east-1c"]
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24", "10.0.103.0/24"]

  enable_nat_gateway = true
  enable_vpn_gateway = false
}

output "vpc_id" {
  value = module.vpc.vpc_id
}

output "private_subnet_ids" {
  value = module.vpc.private_subnets
}
```

**2. Deployment Configuration Files**
```hcl
# deployments.hcl
deployment "development" {
  variables = {
    environment = "dev"
    cidr_block  = "10.0.0.0/16"
  }

  components = {
    networking = {}
    compute    = {}
    storage    = {}
  }
}

deployment "staging" {
  variables = {
    environment = "staging"
    cidr_block  = "10.1.0.0/16"
  }

  components = {
    networking = {}
    compute    = {}
    storage    = {}
  }
}

deployment "production" {
  variables = {
    environment = "prod"
    cidr_block  = "10.2.0.0/16"
  }

  components = {
    networking = {}
    compute    = {}
    storage    = {}
  }
}
```

**3. Stack Configuration**
```hcl
# stack.hcl
stack {
  name        = "multi-region-infrastructure"
  description = "Multi-environment infrastructure deployment"

  components {
    path = "./components"
  }

  deployments {
    path = "./deployments.hcl"
  }
}
```

### Primary Workflow

**Phase 1: Configuration Design**
- Create component definitions referencing Terraform modules
- Define component variables and outputs
- Establish component dependencies

**Phase 2: Deployment Planning**
- Define how components replicate across environments
- Specify cloud account and regional distribution
- Configure environment-specific variables

**Phase 3: Infrastructure Provisioning**
- Deploy configured infrastructure through HCP Terraform
- Manage lifecycle across all deployments
- Coordinate simultaneous operations

### Stacks Limitations (Beta Phase)

- Maximum 20 deployments per Stack
- Support for up to 100 components and 10,000 resources
- Cross-Stack linking limited to 20 upstream and 25 downstream connections
- Unavailable for users on legacy team plans

### Stacks vs Workspaces

| Aspect | Stacks | Workspaces |
|--------|--------|-----------|
| Scope | Multi-environment | Single environment |
| Configuration | Component-based | State-based |
| Coordination | Orchestrated | Independent |
| Scale | Large-scale deployments | Individual infrastructure |
| Reusability | High | Moderate |

---

## API Reference

### Authentication Methods

HCP Terraform requires bearer token authentication via the `Authorization` HTTP header.

```bash
curl -H "Authorization: Bearer YOUR_API_TOKEN" \
  https://app.terraform.io/api/v2/organizations
```

### Token Types

**1. User Tokens**
- Individual API tokens for per-user requests
- Full permissions based on user role
- Ideal for personal automation scripts

```bash
# Generate user token via UI
# Settings > Tokens > Create an API token
```

**2. Team Tokens**
- Single token per team for CI/CD pipeline operations
- Team-level permissions only
- Recommended for automation

```bash
# API endpoint
POST /organizations/:org/teams/:team/authentication-token
```

**3. Organization Tokens**
- Single token per organization for team and workspace management
- Cannot perform plans/applies
- Useful for administrative automation

```bash
# Generate organization token
POST /organizations/:org/authentication-token
```

**4. Audit Trails Tokens**
- Organization-level token for reading audit trail data
- Read-only access to audit logs
- For compliance and monitoring

```bash
# Usage
GET /organizations/:org/audit-trails?page[size]=20
```

### API Endpoints

All endpoints use the `/api/v2` prefix and follow JSON API specification.

**Base URL:**
```
https://app.terraform.io/api/v2
```

**Key Endpoint Categories:**

1. **Runs, Plans, and Applies**
   ```
   GET    /runs
   POST   /runs
   GET    /runs/:run_id
   GET    /runs/:run_id/plan
   GET    /runs/:run_id/apply
   ```

2. **Workspaces and State Management**
   ```
   GET    /workspaces
   POST   /workspaces
   GET    /workspaces/:workspace_id
   PATCH  /workspaces/:workspace_id
   DELETE /workspaces/:workspace_id
   GET    /workspaces/:workspace_id/current-state-version
   ```

3. **Organizations, Teams, and Users**
   ```
   GET    /organizations
   GET    /organizations/:org
   GET    /organizations/:org/teams
   GET    /users/:user_id
   ```

4. **Variables and Variable Sets**
   ```
   GET    /workspace/:workspace_id/vars
   POST   /workspace/:workspace_id/vars
   PATCH  /workspace/:workspace_id/vars/:var_id
   DELETE /workspace/:workspace_id/vars/:var_id
   ```

5. **VCS Integrations and OAuth**
   ```
   GET    /organizations/:org/oauth-tokens
   POST   /organizations/:org/oauth-tokens
   ```

6. **Policy Enforcement and Run Tasks**
   ```
   GET    /organizations/:org/policies
   POST   /organizations/:org/policies
   GET    /run-tasks
   POST   /organizations/:org/run-tasks
   ```

7. **Cost Estimation**
   ```
   GET    /runs/:run_id/cost-estimate
   ```

8. **Private Registry Modules and Providers**
   ```
   GET    /organizations/:org/registry-modules
   POST   /organizations/:org/registry-modules
   GET    /organizations/:org/registry-providers
   POST   /organizations/:org/registry-providers
   ```

### Example API Requests

**Create a Run:**
```bash
curl -X POST \
  -H "Authorization: Bearer YOUR_API_TOKEN" \
  -H "Content-Type: application/vnd.api+json" \
  -d '{
    "data": {
      "type": "runs",
      "attributes": {
        "message": "Deployment via API"
      },
      "relationships": {
        "workspace": {
          "data": {
            "type": "workspaces",
            "id": "ws-xxxxxxxxxxxx"
          }
        }
      }
    }
  }' \
  https://app.terraform.io/api/v2/runs
```

**List Workspaces:**
```bash
curl -H "Authorization: Bearer YOUR_API_TOKEN" \
  https://app.terraform.io/api/v2/organizations/my-org/workspaces
```

**Get Organization Details:**
```bash
curl -H "Authorization: Bearer YOUR_API_TOKEN" \
  https://app.terraform.io/api/v2/organizations/my-org
```

**Create Workspace Variables:**
```bash
curl -X POST \
  -H "Authorization: Bearer YOUR_API_TOKEN" \
  -H "Content-Type: application/vnd.api+json" \
  -d '{
    "data": {
      "type": "vars",
      "attributes": {
        "key": "AWS_REGION",
        "value": "us-east-1",
        "category": "env",
        "sensitive": false
      }
    }
  }' \
  https://app.terraform.io/api/v2/workspaces/ws-xxxxxxxxxxxx/vars
```

### Rate Limiting

**Standard Endpoints:**
- 30 requests per second per user
- Returns HTTP 429 when exceeded

**Sensitive Endpoints (Higher Limits):**
- 2FA operations: 5 requests per minute
- Account operations: Varies by operation
- Email-based actions: 100 per day

**Rate Limit Headers:**
```
X-RateLimit-Limit: 30
X-RateLimit-Remaining: 29
X-RateLimit-Reset: 1234567890
```

### Response Format

All responses follow JSON API specification:

```json
{
  "data": {
    "id": "ws-xxxxxxxxxxxx",
    "type": "workspaces",
    "attributes": {
      "name": "my-workspace",
      "environment": "production",
      "resource-count": 42,
      "locked": false,
      "created-at": "2024-01-15T10:30:00Z",
      "updated-at": "2024-02-26T14:22:00Z"
    },
    "relationships": {
      "organization": {
        "data": {
          "id": "org-xxxxxxxxxxxx",
          "type": "organizations"
        },
        "links": {
          "related": "/api/v2/organizations/my-org"
        }
      }
    },
    "links": {
      "self": "/api/v2/workspaces/ws-xxxxxxxxxxxx"
    }
  }
}
```

### Pagination

```bash
# Request with pagination
curl -H "Authorization: Bearer YOUR_API_TOKEN" \
  "https://app.terraform.io/api/v2/organizations/my-org/workspaces?page[number]=2&page[size]=50"

# Response includes pagination links
{
  "data": [...],
  "links": {
    "first": "/api/v2/organizations/my-org/workspaces?page[number]=1&page[size]=50",
    "last": "/api/v2/organizations/my-org/workspaces?page[number]=5&page[size]=50",
    "next": "/api/v2/organizations/my-org/workspaces?page[number]=3&page[size]=50",
    "prev": "/api/v2/organizations/my-org/workspaces?page[number]=1&page[size]=50"
  }
}
```

### Blob Storage URLs

State files and logs available via blob storage URLs:
- Valid for 25 hours
- Direct download capability
- Single-use tokens

---

## Security Best Practices

### Dynamic Credentials Security

**1. Principle of Least Privilege**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::specific-bucket/*"
    }
  ]
}
```

**2. Scope Credentials to Run Phases**
```json
{
  "StringLike": {
    "app.terraform.io:sub": "organization:ORG-NAME:project:PROJECT-NAME:workspace:WORKSPACE-NAME:run_phase:apply"
  }
}
```

**3. Separate Plan and Apply Credentials**
```
TFC_AWS_PLAN_ROLE_ARN = "arn:aws:iam::ACCOUNT-ID:role/terraform-plan-role"
TFC_AWS_RUN_ROLE_ARN = "arn:aws:iam::ACCOUNT-ID:role/terraform-run-role"
```

### Agent Pool Security

**1. Network Isolation**
```yaml
# Restrict agent egress
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: terraform-agent-egress
spec:
  podSelector:
    matchLabels:
      app: terraform-agent
  policyTypes:
  - Egress
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          name: kube-system
  - to:
    - podSelector: {}
    ports:
    - protocol: TCP
      port: 443
```

**2. Agent Token Rotation**
- Rotate agent tokens regularly
- Store tokens in secure vaults
- Never commit tokens to version control

**3. RBAC for Kubernetes Agents**
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: terraform-agent-minimal
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list"]
- apiGroups: ["batch"]
  resources: ["jobs"]
  verbs: ["get", "list", "create"]
```

### API Security

**1. Token Management**
- Use organization tokens for CI/CD
- Never expose tokens in logs
- Rotate tokens on a regular schedule
- Use separate tokens per integration

**2. HTTPS Only**
```bash
# Always use HTTPS
https://app.terraform.io/api/v2/...

# Not HTTP
# http://app.terraform.io/api/v2/...
```

**3. Request Validation**
```bash
# Verify response signatures if implementing custom clients
# Use official HCP Terraform Terraform provider when possible
# Validate SSL certificates
```

### Stacks Security

**1. Component Version Pinning**
```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.1.2"  # Pin exact version

  # Do not use flexible constraints like ">= 5.0" in production
}
```

**2. State File Access Control**
- Enable state locking in Stacks
- Restrict state file access via IAM
- Enable state file encryption

**3. Deployment Approval Gates**
```hcl
# Configure require_approval in deployment settings
deployment "production" {
  require_approval = true

  variables = {
    environment = "prod"
  }
}
```

### Vault Integration Security

**1. AppRole Authentication**
```hcl
# Vault provider with AppRole
provider "vault" {
  address = var.vault_address

  auth_login {
    path = "auth/approle/login"

    parameters = {
      role_id   = var.vault_role_id
      secret_id = var.vault_secret_id
    }
  }
}
```

**2. Vault Policies**
```hcl
# Create restricted policy for Terraform
path "secret/data/terraform/*" {
  capabilities = ["read", "list"]
}

path "auth/token/renew-self" {
  capabilities = ["update"]
}
```

**3. Audit Logging**
```bash
# Enable Vault audit logging
vault audit enable file file_path=/var/log/vault/audit.log
```

### Compliance and Monitoring

**1. Enable Audit Trails**
```bash
# Access audit trails via API
curl -H "Authorization: Bearer YOUR_API_TOKEN" \
  https://app.terraform.io/api/v2/organizations/my-org/audit-trails
```

**2. Cost Controls**
```hcl
# Monitor cost estimates in runs
data "tfe_outputs" "cost_estimate" {
  organization = "my-org"
  workspace    = "my-workspace"
}
```

**3. Run Task Integration**
```hcl
# Enforce policies via run tasks
variable "enforce_policies" {
  description = "Enable policy enforcement"
  type        = bool
  default     = true
}
```

---

## Summary

HCP Terraform Advanced Features provide enterprise-grade capabilities for:

- **Dynamic Credentials**: Secure, temporary credentials for multiple cloud providers
- **Agents**: Private infrastructure management with minimal connectivity requirements
- **Stacks**: Multi-environment infrastructure orchestration at scale
- **API**: Comprehensive programmatic infrastructure management

These features work together to provide secure, scalable, and flexible infrastructure automation for modern organizations.

---

**Last Updated**: February 2025
**References**: HCP Terraform Official Documentation
