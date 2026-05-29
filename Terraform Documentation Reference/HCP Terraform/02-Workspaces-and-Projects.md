# HCP Terraform: Workspaces & Projects Reference

## Table of Contents
1. [Workspace Fundamentals](#workspace-fundamentals)
2. [Workspace Concepts](#workspace-concepts)
3. [Workspace Creation & Configuration](#workspace-creation--configuration)
4. [Workspace Settings](#workspace-settings)
5. [Variables Management](#variables-management)
6. [State Management](#state-management)
7. [Projects Overview](#projects-overview)
8. [Project Hierarchy & Organization](#project-hierarchy--organization)
9. [Project Tagging](#project-tagging)
10. [No-Code Provisioning](#no-code-provisioning)
11. [Best Practices](#best-practices)
12. [Common Workflows](#common-workflows)

---

## Workspace Fundamentals

### What is a Workspace?

A **workspace** in HCP Terraform represents a group of infrastructure resources managed by Terraform. Unlike local Terraform CLI workspaces that isolate state files within a single directory, HCP Terraform workspaces function as comprehensive management units containing:

- Terraform configuration
- Variable values
- State management
- Credentials and secrets
- Run history
- Cost estimation
- Policy evaluations

### Workspace vs. Local Terraform CLI

| Aspect | HCP Terraform Workspace | Local CLI Workspace |
|--------|------------------------|--------------------|
| Scope | Complete management unit with config, state, and variables | State file isolation within a single directory |
| Storage | Remote backend with full history | Local `.tfstate` files |
| Collaboration | Built-in team access control | Manual file sharing |
| Execution | Managed remote runs | Local execution |
| Credentials | Stored securely in workspace | Local environment variables |

---

## Workspace Concepts

### Core Components

Each HCP Terraform workspace maintains:

#### 1. **Terraform Configuration**
- Stored in linked version control repositories (VCS)
- Can be uploaded via API or CLI
- Organized in directories matching your project structure
- Configuration-as-code stored alongside your infrastructure code

#### 2. **Variable Values**
- Managed directly within the workspace
- Separate from `.tfvars` files
- Can be marked as sensitive
- Supports variable categories: Terraform variables and environment variables

#### 3. **State Management**
- Centralized workspace storage
- Automatic versioning with historical backups
- Accessible via state API
- State locking prevents concurrent modifications

#### 4. **Credentials**
- Sensitive variables stored securely
- Encrypted in transit and at rest
- Never exposed in logs or API responses
- Automatically redacted in outputs

### Workspace Context

The workspace interface displays:
- Resource count reflecting managed resources and data sources
- Current state version and timestamp
- Recent run history
- Infrastructure drift indicators
- Cost estimates

---

## Workspace Creation & Configuration

### Three Methods to Create Workspaces

#### 1. **HCP Terraform UI**
The graphical interface provides the most intuitive creation experience:
- Navigate to Workspaces section
- Click "Create Workspace"
- Select connection method (VCS, API, or local Terraform)
- Configure workspace settings
- Review and confirm

#### 2. **Workspaces API**
Programmatic creation for automation:
```bash
# Example: Create workspace via API
curl --header "Authorization: Bearer $TOKEN" \
  --header "Content-Type: application/vnd.api+json" \
  --request POST \
  --data @workspace.json \
  https://app.terraform.io/api/v2/organizations/my-org/workspaces
```

#### 3. **HCP Terraform CLI Integration**
Local CLI with remote backend:
```bash
# Initialize with remote backend
terraform login

# Create and use workspace
terraform init
terraform workspace new production
terraform workspace select production
```

### Initial Configuration

When creating a workspace, configure:
- **Name**: Unique within the organization
- **Project**: Assignment for organizational scoping
- **Execution Mode**: Remote, Local, or Agent
- **VCS Connection**: If using version control
- **Working Directory**: Path within repository (if VCS-connected)
- **Auto Apply**: Automatically apply approved plans
- **Terraform Version**: Specific version or latest

---

## Workspace Settings

### Execution Modes

Workspaces support multiple execution modes:

#### **Remote Execution** (Default)
- Terraform runs execute on HCP Terraform's infrastructure
- Uses disposable virtual machines
- Provides consistent environment
- Optimal for teams and CI/CD
- Best for: Production workloads, multi-team environments

#### **Local Execution**
- Runs execute on local developer machine
- HCP Terraform provides state and variable management
- Useful for development and testing
- Requires local Terraform installation
- Best for: Development, quick iterations

#### **Agent Execution**
- Runs execute on self-hosted agents
- Required for: Private networks, custom requirements
- Managed within private infrastructure
- Best for: On-premises resources, compliance requirements

### General Settings

```yaml
Workspace Configuration:
  Name: production-api
  Project: Platform Team
  Execution Mode: Remote
  Working Directory: /infrastructure/api
  Auto Apply: false
  Terraform Version: 1.6
  Lock Workspace: false  # Prevents accidental applies
```

### VCS Integration Settings

```yaml
VCS Integration:
  Repository: my-org/infrastructure-repo
  Working Directory: terraform/
  Branch: main
  File Trigger Patterns: [] # Trigger on any file change
  Automatic Plan and Apply:
    - VCS Push: Automatically plan changes
    - Auto Apply: Requires manual approval
```

### Advanced Settings

- **Workspace Description**: Markdown-supported documentation
- **Resource Limit**: Optional maximum resource count
- **Delete Workspace**: Archive or permanently delete
- **SSH Key**: For repository authentication
- **Tags**: Organize and categorize workspaces

---

## Variables Management

### Variable Types

#### **Terraform Variables** (*.tfvars equivalent)
```hcl
# Workspace Variable Definition
variable "instance_count" {
  type        = number
  description = "Number of instances to provision"
  default     = 3
}

# In HCP Terraform Workspace:
# Key: instance_count
# Value: 5
# Category: Terraform Variable
```

#### **Environment Variables**
```bash
# Used for provider configuration and runtime settings
AWS_ACCESS_KEY_ID: ••••••••••••••••
AWS_SECRET_ACCESS_KEY: ••••••••••••••••
TF_LOG: debug
```

### Variable Characteristics

#### **Sensitive Variables**
- Marked to hide values from UI and logs
- Never displayed in plan output
- Redacted in state file references
- Best for: Credentials, tokens, secrets

```yaml
Key: database_password
Value: sup3rS3cr3t!
Sensitive: true
Category: Terraform Variable
```

#### **HCL Variables**
- Support complex data structures
- Enable JSON, lists, and maps
- Parsed as HCL expressions
- Example:
  ```hcl
  network_config = {
    vpc_cidr = "10.0.0.0/16"
    subnets  = ["10.0.1.0/24", "10.0.2.0/24"]
  }
  ```

### Variable Precedence

Variables are applied in this order:
1. VCS-linked workspace `.tfvars` files
2. HCP Terraform workspace variables
3. Terraform defaults
4. Environment variables (for CLI-based runs)

### Best Practices for Variables

1. **Use Workspace Variables** for environment-specific values
2. **Separate Sensitive Data** using sensitive variable flag
3. **Document Variables** with descriptions
4. **Version Control** non-sensitive variable files
5. **Use Variable Sets** for shared values across workspaces

---

## State Management

### State Storage

HCP Terraform centralizes state management:

```
Organization
├── Project
│   ├── Workspace 1
│   │   ├── State Version 1 (Latest)
│   │   ├── State Version 2
│   │   ├── State Version 3
│   │   └── State Version History...
│   └── Workspace 2
│       └── State Versions...
```

### State Versions

Each state modification creates a version:
- **Automatic Creation**: After successful applies
- **Retention**: Configurable retention policy
- **Recovery**: Rollback to previous versions if needed
- **Availability**: Accessible via State API

### State Locking

- **Automatic**: Prevents concurrent modifications
- **Duration**: Temporary lock during operations
- **Conflicts**: Returns error if lock fails
- **Manual Release**: Admin capability for stuck locks

### State API Access

```bash
# Retrieve current state
curl --header "Authorization: Bearer $TOKEN" \
  https://app.terraform.io/api/v2/workspaces/ws-123/current-state-version

# Access state data programmatically
# Requires: read:state permission
```

### State Backup Strategy

```
Automatic Backups:
├── Latest State: Current production state
├── Pre-Apply Backup: Before every apply
├── Daily Snapshots: For disaster recovery
└── Version History: Previous N versions (configurable)
```

### State Security

- **Encryption**: AES-256 encryption at rest
- **Transit**: TLS 1.2+ encryption in flight
- **Access Control**: Role-based access to state API
- **Audit Logging**: Track all state access

---

## Projects Overview

### What Are Projects?

**Projects** function as organizational containers in HCP Terraform that enable teams to:
- Organize workspaces and Stacks
- Scope access based on team structure
- Define resource boundaries
- Apply consistent policies
- Manage billing and cost allocation

### Project Definition

```
Project = Organizational Boundary for:
  ├── Workspace Grouping
  ├── Permission Scoping
  ├── Access Control
  ├── Cost Tracking
  └── Policy Enforcement
```

### Why Use Projects?

1. **Team Organization**: Group resources by team ownership
2. **Access Control**: Granular permissions without individual workspace grants
3. **Billing**: Track costs by project/team/business unit
4. **Governance**: Apply consistent policies across related workspaces
5. **Scalability**: Manage hundreds of workspaces effectively

---

## Project Hierarchy & Organization

### Organizational Structure

```
Organization (Top Level)
│
├── Default Project (Auto-created, cannot delete, can rename)
│   ├── Workspace: legacy-app
│   ├── Workspace: legacy-database
│   └── Workspace: legacy-network
│
├── Platform Team Project
│   ├── Workspace: shared-network
│   ├── Workspace: shared-logging
│   └── Workspace: shared-identity
│
├── Product Team A Project
│   ├── Workspace: product-a-staging
│   ├── Workspace: product-a-production
│   └── Workspace: product-a-database
│
└── Product Team B Project
    ├── Workspace: product-b-staging
    └── Workspace: product-b-production
```

### Default Project

- **Auto-created**: Every organization has a Default Project
- **Cannot Delete**: Deletion protection prevents removal
- **Can Rename**: Change name to match your structure
- **Backward Compatible**: Legacy workspaces assigned here
- **Fallback Assignment**: New workspaces default here if not specified

### Creating Projects

```yaml
Project Creation:
  Name: platform-infrastructure
  Description: |
    Manages shared infrastructure including networking,
    logging, and identity services for the organization.
  Organization: my-organization
```

### Assigning Workspaces to Projects

#### During Workspace Creation
```
Create Workspace → Select Project → Configure Settings
```

#### Moving Existing Workspaces
- Accessible via workspace settings
- Updates access control boundaries
- Requires organizational admin permissions

### Project Recommendations

#### **By Business Unit**
```
Organization
├── Finance Team
│   ├── expense-tracking
│   ├── cost-allocation
│   └── billing-automation
└── Engineering Team
    ├── infrastructure
    ├── application-api
    └── data-pipeline
```

#### **By Environment**
```
Organization
├── Development
│   ├── dev-app-1
│   └── dev-app-2
├── Staging
│   ├── staging-app-1
│   └── staging-app-2
└── Production
    ├── prod-app-1
    └── prod-app-2
```

#### **By Service/Component**
```
Organization
├── Networking
│   ├── vpc-primary
│   ├── vpc-secondary
│   └── routing
├── Compute
│   ├── kubernetes-cluster
│   └── container-registry
└── Data
    ├── databases
    └── data-warehouse
```

### Access Control in Projects

Projects create permission boundaries:

| Level | Scope | Granularity |
|-------|-------|-------------|
| Organization | All resources | Coarse |
| Project | Related workspaces | Medium |
| Workspace | Single unit | Fine |

Example Permission Model:
```
Organization Admin
├── Can create/delete projects
├── Can assign workspaces to projects
└── Can grant project-level permissions

Project Owner (Custom Role)
├── Can manage workspaces within project
├── Can configure project settings
└── Cannot affect other projects

Project Developer (Custom Role)
├── Can plan and apply within project workspaces
├── Cannot modify project configuration
└── Cannot add/remove workspaces
```

---

## Project Tagging

### Tag System

Tags in HCP Terraform enable:
- Resource discovery and filtering
- Cost allocation tracking
- Automated policy enforcement
- Team/ownership identification

### Tag Types

#### **Project Tags**
- Applied at project level
- Inherited by all workspaces in project
- Automated tagging for consistency
- Example: `team:platform`, `environment:production`

#### **Workspace Tags**
- Applied at individual workspace level
- Override project tags if needed
- Enable workspace-specific categorization
- Example: `cost-center:eng-123`, `compliance:pci`

### Tagging Strategy

#### Recommended Tag Categories

```yaml
Environment:
  - env:development
  - env:staging
  - env:production

Team/Owner:
  - team:platform
  - team:product-a
  - team:product-b
  - owner:john.doe@company.com

Cost Allocation:
  - cost-center:engineering
  - cost-center:operations
  - project-code:proj-2024-001

Compliance/Security:
  - compliance:sox
  - compliance:pci
  - compliance:hipaa
  - security-level:public
  - security-level:internal
  - security-level:confidential

Application/Service:
  - app:web-api
  - app:data-pipeline
  - component:database
  - component:network

Lifecycle:
  - managed:terraform
  - automation:true
  - critical:true
```

### Tag Usage Examples

**Example 1: Cost Tracking**
```
Workspace: product-a-prod
Tags:
  - env:production
  - team:product-a
  - cost-center:eng-product
```

**Example 2: Compliance Management**
```
Workspace: database-prod
Tags:
  - env:production
  - compliance:sox
  - compliance:hipaa
  - backup-required:true
```

**Example 3: Team Organization**
```
Project: Platform Infrastructure
Tags:
  - team:platform
  - functional-area:infrastructure
  - sla:critical
```

### Filtering by Tags

HCP Terraform enables filtering:
```
Search Workspaces:
  team:product-a AND env:production

Filter Results:
  - product-a-prod-api
  - product-a-prod-database
  - product-a-prod-cache
```

---

## No-Code Provisioning

### Overview

No-Code Provisioning enables infrastructure provisioning without direct Terraform knowledge through:
- Predefined module configurations
- Visual UI provisioning forms
- Simplified parameter input
- Guided workflows

### Architecture

```
No-Code Stack
├── Module (Reusable Component)
│   ├── Variables (Input Parameters)
│   ├── Outputs (Exported Values)
│   ├── Configuration (Predefined Settings)
│   └── Validation Rules (Input Constraints)
├── Provisioning Form
│   ├── User-Friendly Input Fields
│   ├── Validation and Suggestions
│   └── Preview of Resources
└── Provisioned Workspace
    ├── Managed by Stack Definition
    ├── Automatic Updates Available
    └── Simplified Management
```

### Creating No-Code Modules

#### Step 1: Create Module
```hcl
# modules/web-app/main.tf
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

variable "app_name" {
  type        = string
  description = "Application name"
}

variable "instance_count" {
  type        = number
  description = "Number of instances"
  default     = 2
}

variable "environment" {
  type        = string
  description = "Environment name"
  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be dev, staging, or prod."
  }
}

resource "aws_instance" "app" {
  count         = var.instance_count
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = var.environment == "prod" ? "t3.large" : "t3.micro"

  tags = {
    Name        = "${var.app_name}-${count.index + 1}"
    Environment = var.environment
  }
}

output "instance_ids" {
  value       = aws_instance.app[*].id
  description = "IDs of created instances"
}

output "instance_ips" {
  value       = aws_instance.app[*].public_ip
  description = "Public IPs of created instances"
}
```

#### Step 2: Create Stack Configuration
```yaml
Stack Configuration (YAML):
  Name: My Web App Stack
  Description: Deploy web application with configurable parameters
  Module: git::https://github.com/org/modules.git//modules/web-app

  Configuration:
    App Name: my-application
    Environment: production
    Instance Count: 3

  Outputs:
    - Instance IDs: instance_ids
    - Instance IPs: instance_ips
```

#### Step 3: Configure Provisioning Form
```json
{
  "form": {
    "fields": [
      {
        "name": "app_name",
        "label": "Application Name",
        "type": "text",
        "required": true,
        "placeholder": "e.g., my-app"
      },
      {
        "name": "environment",
        "label": "Environment",
        "type": "select",
        "options": ["dev", "staging", "prod"],
        "default": "staging"
      },
      {
        "name": "instance_count",
        "label": "Number of Instances",
        "type": "number",
        "default": 2,
        "min": 1,
        "max": 10
      }
    ]
  }
}
```

### Using No-Code Provisioning

#### User Workflow
1. **Select Module**: Choose predefined module from catalog
2. **Fill Form**: Complete provisioning form with parameters
3. **Review**: Inspect generated Terraform and resource plan
4. **Approve**: Deploy infrastructure with one click
5. **Monitor**: Track provisioning progress and resources

#### Benefits
- **Simplified**: No Terraform knowledge required
- **Consistent**: Enforces organizational standards
- **Fast**: Reduces deployment time
- **Secure**: Predefined modules ensure best practices
- **Auditable**: Full history and version control

---

## Best Practices

### Workspace Organization

1. **Separate by Lifecycle**
   ```
   ✓ Production workspace
   ✓ Staging workspace
   ✓ Development workspace

   ✗ Avoid mixing environments
   ```

2. **Logical Component Separation**
   ```
   ✓ networking workspace (VPCs, subnets, security groups)
   ✓ database workspace (RDS, ElastiCache)
   ✓ application workspace (EC2, ECS, Lambda)

   ✗ Avoid monolithic workspaces
   ```

3. **Team-Based Organization**
   ```
   Project: Platform Team
   ├── shared-network
   ├── shared-logging
   └── shared-security

   Project: Product Team A
   ├── app-api-dev
   ├── app-api-staging
   └── app-api-prod
   ```

### Variable Management

1. **Use Workspace Variables for Environment-Specific Values**
   ```hcl
   # Good: Environment-specific
   aws_region = "us-east-1" (dev workspace)
   aws_region = "us-west-2" (prod workspace)

   # Avoid: Hardcoded in configuration
   variable "aws_region" {
     default = "us-east-1"  # Not environment-specific
   }
   ```

2. **Mark Sensitive Variables**
   ```
   ✓ database_password: Marked as sensitive
   ✓ api_key: Marked as sensitive
   ✓ aws_secret_key: Marked as sensitive

   ✗ Avoid storing secrets in .tfvars files
   ```

3. **Document All Variables**
   ```hcl
   variable "enable_backup" {
     type        = bool
     description = "Enable automated daily backups. Requires additional storage."
     default     = true
   }
   ```

4. **Use Variable Sets for Shared Values**
   ```
   Variable Set: common-aws
   ├── aws_region: us-east-1
   ├── shared_tags: {Environment: production}
   └── Applied to multiple workspaces
   ```

### State Management

1. **Understand State Boundaries**
   ```
   ✓ Separate state for each workspace
   ✓ Prevents accidental modifications
   ✓ Enables independent scaling

   ✗ Avoid sharing state between workspaces
   ```

2. **Regular State Backups**
   - HCP Terraform maintains automatic backups
   - Configure retention policy (minimum 30 days)
   - Test recovery procedures monthly

3. **Monitor State Changes**
   - Review run history for unexpected changes
   - Use audit logging to track who modified state
   - Set up notifications for failed operations

4. **Secure State Access**
   ```
   ✓ Use state API only for legitimate read access
   ✓ Audit all API token access
   ✓ Rotate credentials regularly

   ✗ Avoid direct state file downloads
   ✗ Never commit .tfstate files to version control
   ```

### Project Structure

1. **Clear Naming Conventions**
   ```
   Projects:
   ✓ platform-infrastructure
   ✓ product-team-a
   ✓ product-team-b
   ✓ security-foundations

   ✗ Avoid: proj1, team, infrastructure, etc.
   ```

2. **Meaningful Descriptions**
   ```yaml
   Project: Platform Team
   Description: |
     Manages organization-wide infrastructure including:
     - AWS networking and security groups
     - RDS database clusters
     - Shared logging infrastructure
     - Identity and access management
   ```

3. **Appropriate Access Levels**
   - Grant least-privilege permissions
   - Use custom roles for specific needs
   - Review permissions quarterly

### Tagging Strategy

1. **Consistent Naming**
   ```
   Format: namespace:value
   Examples:
   - env:production
   - team:platform
   - cost-center:eng-123
   - compliance:sox
   ```

2. **Required Tags**
   ```
   Every workspace should have:
   - Environment (env)
   - Owner/Team (team or owner)
   - Cost Center (for billing)
   - Application/Service (if applicable)
   ```

3. **Automated Tag Enforcement**
   - Use policies to require tags
   - Default tags via provider configuration
   - Validate during plan phase

### Access Control

1. **Role-Based Access Control (RBAC)**
   ```
   Organization Roles:
   - Owner: Full access
   - Admin: Manage teams and access
   - Manager: Oversee workspaces
   - Developer: Manage specific workspaces
   - Viewer: Read-only access

   Project Roles:
   - Custom roles per project needs
   - Principle of least privilege
   - Regular permission audits
   ```

2. **Team Organization**
   ```
   ✓ Create teams for distinct groups
   ✓ Assign teams to projects
   ✓ Grant project-level permissions

   ✗ Avoid individual user permissions
   ✗ Avoid granting organization-wide access
   ```

### VCS Integration

1. **Repository Structure**
   ```
   infrastructure-repo/
   ├── terraform/
   │   ├── networking/
   │   ├── application/
   │   ├── database/
   │   └── modules/
   ├── .terraform/
   ├── main.tf
   ├── variables.tf
   └── outputs.tf
   ```

2. **Branch Strategy**
   ```
   ✓ Use protected branches for production
   ✓ Require PR reviews before merge
   ✓ Enforce status checks (plan validation)

   ✗ Avoid committing terraform.tfstate
   ✗ Avoid committing terraform.tfvars with secrets
   ```

3. **Working Directory Configuration**
   - Set correct working directory for VCS-linked workspaces
   - Use consistent structure across teams
   - Document working directory in workspace description

---

## Common Workflows

### Workflow 1: Setting Up Production Environment

```
Step 1: Create Project
  Organization → Projects → Create Project
  Name: Production Infrastructure

Step 2: Create Workspaces within Project
  Project: Production Infrastructure
  ├── Workspace: networking
  ├── Workspace: database
  └── Workspace: application

Step 3: Configure Each Workspace
  For Each Workspace:
    ├── Link to VCS repository
    ├── Set working directory
    ├── Configure variables
    ├── Set execution mode: Remote
    └── Enable auto-apply (after review)

Step 4: Set Up Access Control
  Project Permissions:
    ├── Team: SRE → Admin access
    ├── Team: Developers → Viewer + Plan access
    └── Team: DevOps → Full access

Step 5: Configure Notifications
  For Each Workspace:
    ├── Email notifications on failures
    ├── Slack notifications on apply
    └── Webhook notifications for CI/CD
```

### Workflow 2: Promoting Changes from Dev to Prod

```
Step 1: Developer Makes Changes
  Repository: feature/new-database-config
  ├── Update terraform configuration
  ├── Create pull request
  └── Trigger plan in dev workspace

Step 2: Review Changes
  PR Review:
    ├── Review terraform plan
    ├── Verify variable changes
    ├── Check cost estimation
    └── Approve and merge

Step 3: Propagate to Staging
  Staging Workspace:
    ├── Automatically triggered on merge
    ├── Generate plan
    ├── Manual approval
    └── Apply configuration

Step 4: Validate and Promote to Production
  Validation:
    ├── Run smoke tests
    ├── Monitor metrics
    └── Verify state

  Production Promotion:
    ├── Create production change ticket
    ├── Generate plan (no new commits)
    ├── Approval from 2+ reviewers
    └── Apply to production workspace

Step 5: Post-Deployment Validation
  ├── Run health checks
  ├── Monitor infrastructure metrics
  ├── Verify all resources
  └── Document changes in ticket
```

### Workflow 3: Managing Multi-Environment Setup

```
Organization Setup:
├── Project: Development
│   ├── Workspace: dev-app-api
│   ├── Workspace: dev-database
│   └── Workspace: dev-network
│
├── Project: Staging
│   ├── Workspace: staging-app-api
│   ├── Workspace: staging-database
│   └── Workspace: staging-network
│
└── Project: Production
    ├── Workspace: prod-app-api
    ├── Workspace: prod-database
    └── Workspace: prod-network

Variable Management:
  Variable Set: common-vars
    ├── aws_region: us-east-1
    ├── shared_tags: {Managed: terraform}
    └── Applied to all workspaces

Environment-Specific Variables:
  Development:
    ├── instance_type: t3.micro
    ├── enable_monitoring: false
  Staging:
    ├── instance_type: t3.small
    ├── enable_monitoring: true
  Production:
    ├── instance_type: t3.large
    ├── enable_monitoring: true
    ├── backup_retention: 30

Promotion Process:
  Dev Changes → Staging Test → Production Deploy
```

### Workflow 4: Emergency Rollback

```
Scenario: Production Infrastructure Issue

Step 1: Identify Issue
  ├── Monitor detects anomaly
  ├── Team notified via alerts
  └── Incident created

Step 2: Assess State
  Workspace: prod-application
    ├── View recent run history
    ├── Identify problematic apply
    ├── Review state versions
    └── Determine rollback point

Step 3: Prepare Rollback
  ├── Git checkout previous configuration
  ├── Generate plan for rollback
  ├── Review resource changes
  └── Identify any manual modifications

Step 4: Execute Rollback
  ├── Approval from SRE lead
  ├── Apply rollback plan
  ├── Verify resources
  └── Update incident ticket

Step 5: Post-Incident Actions
  ├── Root cause analysis
  ├── Update runbooks
  ├── Implement safeguards
  ├── Review approval process
  └── Document lessons learned
```

---

## Summary

HCP Terraform Workspaces and Projects provide a powerful framework for:

- **Organizing** infrastructure across multiple teams and environments
- **Managing** configurations, state, and variables in centralized locations
- **Controlling** access and permissions at appropriate granularity levels
- **Scaling** from simple single-workspace setups to complex multi-project organizations
- **Simplifying** infrastructure provisioning through no-code provisioning capabilities

Key takeaways:
1. Use workspaces to separate concerns and enable parallel workflows
2. Use projects to organize workspaces and scope access
3. Implement comprehensive tagging for discoverability and cost allocation
4. Leverage variables and variable sets for environment-specific configuration
5. Follow principle of least privilege for access control
6. Maintain clear naming conventions and documentation
7. Regularly review and validate your organizational structure

For more information, visit:
- [HCP Terraform Workspaces Documentation](https://developer.hashicorp.com/terraform/cloud-docs/workspaces)
- [HCP Terraform Projects Documentation](https://developer.hashicorp.com/terraform/cloud-docs/projects)

