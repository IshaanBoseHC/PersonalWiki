# HCP Terraform (formerly Terraform Cloud)

## Overview

HCP Terraform is HashiCorp's managed service for collaborative infrastructure automation. It helps teams use Terraform together by managing runs in a consistent and reliable environment with shared access to state and secrets.

## Core Features

### State Management
Centralized remote state storage accessible to teams, eliminating the need for local state files and enabling better coordination across infrastructure changes.

### VCS Integration
Connects directly to version control systems:
- GitHub
- GitLab
- Bitbucket
- Azure DevOps

Automatically triggers runs when code changes are detected.

### Workspaces
Isolated environments that let teams manage different infrastructure configurations separately while sharing organizational policies and settings.

Each workspace maintains:
- Its own state
- Its own variables
- Its own run history
- Its own access controls

### Access Controls & Permissions
Granular role-based access controls for:
- Approving infrastructure changes before they're applied
- Managing workspace access
- Controlling who can modify settings
- Team-based permissions

### Private Registry
Organizations can:
- Share custom Terraform modules internally
- Promote code reuse and standardization
- Version and distribute modules privately
- Control access to internal modules

### Policy Enforcement
Controls govern Terraform configurations through:
- **Sentinel policies** — Policy-as-code framework
- **OPA (Open Policy Agent)** — Policy evaluation

Ensures compliance and security standards across all infrastructure changes.

### Remote Execution
Runs execute in HCP Terraform's infrastructure:
- Consistent environment
- No local dependencies
- Audit trail of all runs
- Concurrent execution isolation

## Deployment Models

### HCP Terraform (SaaS)
- Hosted at app.terraform.io
- Free tier available
- Paid tiers for advanced features
- Managed by HashiCorp

### Terraform Enterprise
- Self-hosted option
- Advanced security features
- Compliance capabilities
- Air-gapped deployment support
- Custom integrations

## Differences from CLI-Only Usage

| Feature | CLI Only | HCP Terraform |
|---------|----------|---------------|
| State Storage | Local file | Remote, encrypted |
| Collaboration | Manual coordination | Built-in workflows |
| Run Environment | Local machine | Consistent cloud environment |
| VCS Integration | Manual | Automatic |
| Policy Enforcement | Not available | Sentinel/OPA |
| Private Registry | Not available | Included |
| Access Controls | File-system based | RBAC |
| Audit Trail | None | Complete history |

## Evolution

HCP Terraform represents an evolution from local CLI usage, enabling infrastructure-as-code practices at organizational scale with:
- Team collaboration
- Governance and compliance
- Enterprise-grade security
- Operational visibility
