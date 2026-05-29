# HCP Terraform: Overview and Getting Started Guide

**Version**: 1.0
**Last Updated**: February 2026
**Status**: Comprehensive Reference

---

## Table of Contents

1. [What is HCP Terraform?](#what-is-hcp-terraform)
2. [Key Features and Capabilities](#key-features-and-capabilities)
3. [Pricing Tiers and Plans](#pricing-tiers-and-plans)
4. [Getting Started](#getting-started)
5. [Core Concepts](#core-concepts)
6. [Migration Paths](#migration-paths)
7. [Best Practices](#best-practices)
8. [Organizational Structure](#organizational-structure)

---

## What is HCP Terraform?

### Platform Overview

HCP Terraform is a Software-as-a-Service (SaaS) platform that executes Terraform operations on demand or in response to events. Unlike standard continuous integration (CI) systems, HCP Terraform integrates deeply with Terraform's native workflows, making infrastructure provisioning significantly more convenient and powerful for teams of all sizes.

HCP Terraform serves as a comprehensive infrastructure-as-code (IaC) management platform that addresses the operational complexity of managing Terraform at scale. It moves Terraform execution from individual developer machines to cloud-hosted virtual machines, enabling teams to collaborate efficiently, maintain consistent infrastructure standards, and enforce governance policies across the entire organization.

### Why Use HCP Terraform?

The platform solves several critical challenges in infrastructure management:

- **Centralized State Management**: Rather than maintaining separate state files across team members or in disparate locations, HCP Terraform provides a secure, centralized repository for all Terraform state, ensuring consistency and enabling safe concurrent operations.

- **Team Collaboration**: Multiple team members can work on infrastructure simultaneously with proper visibility and audit trails. Role-based access control ensures that team members only access resources they're authorized to manage.

- **Automation and Reliability**: HCP Terraform automates the Terraform workflow, triggered automatically when code changes are committed to version control, eliminating manual errors and ensuring infrastructure changes follow a consistent process.

- **Governance and Compliance**: Organizations can enforce policies across all infrastructure changes using policy-as-code frameworks, ensuring deployments comply with security standards, regulatory requirements, and organizational guidelines.

- **Cost Control**: Built-in cost estimation tools provide visibility into infrastructure expenses before resources are provisioned, helping teams make informed decisions about resource allocation.

---

## Key Features and Capabilities

### 1. Remote Execution and State Management

HCP Terraform runs Terraform operations on cloud-hosted virtual machines by default, abstracting away infrastructure concerns. The platform maintains all Terraform state files securely and centrally, providing complete auditability of infrastructure changes. State files include historical backups, enabling recovery and comprehensive auditing of all infrastructure modifications.

**Benefits of remote execution:**
- Eliminates "works on my machine" problems
- Provides consistent execution environments across the organization
- Enables advanced features like cost estimation that require detailed resource analysis
- Supports private infrastructure through HCP Terraform agents

### 2. Version Control Integration

Workspaces and Stacks connect directly to version control repositories (Git-based systems), enabling automated workflows triggered by code commits:

- **Automatic Plans**: When changes are committed to the designated branch, HCP Terraform automatically initiates a Terraform plan, analyzing proposed changes.
- **Speculative Plans**: Pull requests automatically generate speculative plans, showing infrastructure impact before code is merged, enabling informed code review discussions.
- **Pull Request Comments**: Results are automatically posted as comments on pull requests, providing immediate feedback without requiring manual checks.

### 3. Workspace and Configuration Organization

**Workspaces** are fundamental organizational units within HCP Terraform, each representing a separate working environment managing a distinct set of infrastructure:

- Configuration files (linked to VCS repositories or uploaded via API)
- Variable values and sensitive data
- State files with complete revision history
- Run logs and audit trails
- Resource inventory tracking

Organizations can create multiple workspaces to represent different infrastructure components (networking, applications, monitoring), environments (development, staging, production), or teams. This modular approach enables parallel development, supports infrastructure reuse, and facilitates granular access control.

### 4. Projects and Multi-Tier Organization

**Projects** provide an additional organizational layer, grouping related workspaces by business unit, application, or environment. Projects enable:

- Scoped access control, restricting team visibility to relevant infrastructure
- Delegated permissions for teams managing specific application domains
- Clearer organizational hierarchies reflecting business structure

### 5. Governance and Policy Enforcement

HCP Terraform implements comprehensive governance through multiple mechanisms:

**Sentinel Policy Framework**: HashiCorp's native policy language enables custom policies that can inspect Terraform configurations, state files, and plans. Organizations can:
- Enforce naming conventions and tagging standards
- Require specific resource configurations (encryption, logging, etc.)
- Prevent deployment to restricted regions
- Validate cost estimates before provisioning

**Open Policy Agent (OPA)**: Alternative policy framework supporting Rego language, enabling organizations already invested in OPA to leverage existing policies and expertise.

**Policy Enforcement Levels**: Policies can be advisory (informational) or mandatory (blocking operations), with override capabilities for users with appropriate permissions.

### 6. Team-Based Access Control

Fine-grained permission management allows organizations to:
- Assign roles (viewer, planner, manager, admin) with specific capabilities
- Restrict team access to specific workspaces or projects
- Control API token creation and usage
- Manage single sign-on (SSO) for enterprise environments
- Enforce two-factor authentication (2FA)

### 7. Cost Estimation and Management

Before provisioning infrastructure, HCP Terraform estimates costs for:
- New resources being created
- Resources being destroyed (cost savings)
- Net cost changes

This visibility enables teams to optimize infrastructure and prevent unexpected expenses.

### 8. Sentinel-Based Run Tasks

Integration with external systems through Run Tasks enables:
- Security scanning and compliance verification
- Custom approval workflows
- Integration with existing CI/CD systems
- Notification and alerting based on infrastructure changes

### 9. Dynamic Provider Credentials

HCP Terraform can dynamically generate credentials for cloud providers including AWS, Google Cloud Platform (GCP), Microsoft Azure, and Kubernetes, eliminating the need to manage long-lived credentials and improving security posture.

### 10. Private Registry for Modules and Providers

Organizations can publish and manage private Terraform modules and providers, enabling:
- Standardized infrastructure components across teams
- Consistent configuration patterns
- Simplified module discovery and versioning
- Internal module governance

---

## Pricing Tiers and Plans

HCP Terraform offers multiple pricing tiers designed for organizations of different sizes and complexity:

### Free Tier

**Cost**: Free
**Ideal for**: Individual developers, learning, small teams

**Included Features**:
- Remote execution and state management
- Up to 500 managed resources
- VCS integration with major platforms
- Workspace organization
- Basic run history and logging
- One policy set with up to five policies
- Core API access
- Community support

**Limitations**:
- Resource count limitations
- Limited policy capabilities
- No project-level access controls
- No advanced governance features

### Essentials+ Tier

**Cost**: Paid tier (usage-based or seat-based)
**Ideal for**: Small to medium teams requiring collaboration features

**Additional Features over Free**:
- Project-scoped access controls
- Enhanced team permissions
- Full workspace management capabilities
- VCS integration enhancements
- Improved run history retention

### Standard Tier

**Cost**: Paid tier (premium pricing)
**Ideal for**: Growing organizations with governance requirements

**Additional Features**:
- Comprehensive policy management
- Multiple policy sets
- Run tasks for external integrations
- Cost estimation and analysis
- Advanced team management
- Priority support
- Unlimited policy sets
- Enhanced audit logging

### Premium Tier

**Cost**: Paid tier (highest tier)
**Ideal for**: Enterprise organizations with complex requirements

**Additional Features**:
- Workspace health monitoring with drift detection
- Continuous validation post-provisioning
- Advanced security features
- Single sign-on (SSO) integration
- Terraform Enterprise features (self-hosted option)
- Custom SLAs and support
- Advanced audit trails
- Hold Your Own Key (HYOK) encryption options
- Dedicated support channels

### Feature Comparison Summary

| Feature | Free | Essentials+ | Standard | Premium |
|---------|------|------------|----------|---------|
| Managed Resources | 500 | Unlimited | Unlimited | Unlimited |
| VCS Integration | Yes | Yes | Yes | Yes |
| Workspace Organization | Yes | Yes | Yes | Yes |
| Project-Scoped Access | No | Yes | Yes | Yes |
| Policy Sets | 1 | Multiple | Unlimited | Unlimited |
| Run Tasks | No | No | Yes | Yes |
| Cost Estimation | Basic | Enhanced | Full | Full |
| Drift Detection | No | No | No | Yes |
| SSO Support | No | No | Limited | Full |
| Support | Community | Standard | Priority | Premium |

---

## Getting Started

### Prerequisites

Before beginning with HCP Terraform, ensure you have:

1. **HashiCorp Account**: Create an account at https://terraform.io (free)
2. **Git Repository Access**: Prepare a Git repository containing Terraform configurations
3. **VCS Provider Account**: GitHub, GitLab, Bitbucket, Azure DevOps, or other supported platform
4. **Cloud Provider Credentials**: Access keys or service accounts for AWS, GCP, Azure, or other infrastructure providers
5. **Terraform Knowledge**: Basic understanding of Terraform configuration syntax and workflows

### Step 1: Sign Up and Create an Organization

1. Visit https://terraform.io and create a new account
2. Verify your email address
3. Create an organization (or use a default organization provided)
4. Configure initial organization settings:
   - Organization name
   - Notification preferences
   - Initial team structure

### Step 2: Configure VCS Integration

1. Navigate to **Organization Settings** → **VCS Providers**
2. Click **Connect VCS Provider** and select your platform:
   - GitHub: Authorize the HCP Terraform app
   - GitLab: Create a personal access token and configure
   - Bitbucket: Authorize through OAuth
   - Azure DevOps: Configure personal access token
3. Select repositories to make available
4. Verify VCS connection successfully established

### Step 3: Create Your First Workspace

1. In the main navigation, click **Workspaces**
2. Click **New Workspace**
3. Select **Version Control** option
4. Choose your VCS provider and repository
5. Enter workspace name (typically matches Terraform module or component name)
6. Configure workspace settings:
   - Working directory (if Terraform files aren't in repository root)
   - Terraform version (optional, defaults to latest)
   - Branch to track (typically `main` or `main`)

### Step 4: Set Workspace Variables

HCP Terraform supports two types of variables:

**Environment Variables** (terraform variables):
- Passed directly to Terraform as `-var` arguments
- Used for configuration inputs (region, instance size, etc.)
- Can be sensitive (encrypted)

**Terraform Variables**:
- Custom variables used in Terraform code
- Support both simple strings and complex JSON structures
- Can reference other variables

To add variables:

1. Navigate to workspace
2. Click **Variables** tab
3. Enter variable name and value
4. Mark as **Sensitive** if containing secrets (encrypted in transit and storage)
5. Click **Save Variable**

### Step 5: Configure Provider Credentials

Two approaches for credentials:

**Environment Variables** (Traditional):
1. Add variables like `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`
2. Mark as sensitive to encrypt them
3. HCP Terraform passes them to Terraform during runs

**Dynamic Provider Credentials** (Recommended):
1. Navigate to workspace settings
2. Configure cloud provider authentication
3. Specify trust relationships and role assumptions
4. HCP Terraform generates temporary credentials automatically

### Step 6: Trigger Your First Run

1. **Commit changes to tracked branch** in VCS repository
2. HCP Terraform automatically detects changes and queues a plan
3. Plan executes in workspace, analyzing infrastructure changes
4. Review plan results in **Runs** tab
5. If satisfied, click **Confirm and Apply**
6. Infrastructure provisions according to Terraform configuration

---

## Core Concepts

### Runs and Workflow

HCP Terraform standardizes Terraform execution through the **run workflow**:

1. **Queue**: Changes trigger workspace to enter queued state
2. **Plan**: Terraform plan executes, analyzing proposed changes
3. **Policy Check**: Any policies attached to workspace are evaluated against the plan
4. **Review**: HCP Terraform displays results, awaiting human confirmation
5. **Apply**: Authorized user confirms changes
6. **Completion**: Terraform apply executes, provisioning or modifying infrastructure

### Speculative Plans

Speculative plans enable developers to see infrastructure impact before code merges:

1. Developer creates pull request with configuration changes
2. HCP Terraform automatically queues speculative plan
3. Plan results appear as PR comment
4. Team reviews proposed changes in context of discussion
5. Upon merge, full run (plan + apply) executes

### State Management

State files represent current infrastructure state:

- **Centralized Storage**: HCP Terraform stores state in secure, encrypted backend
- **Versioning**: Complete history of state changes enables rollback and auditing
- **Locking**: Prevents concurrent modifications that could corrupt state
- **Encryption**: State files encrypted at rest and in transit
- **Backup**: Automatic backups enable recovery from accidental deletion or corruption

### Run Logs and Audit Trail

Every operation generates complete audit logs:
- Who initiated changes
- When changes occurred
- What changed in the infrastructure
- Plan and apply output
- Policy check results
- Cost estimations

---

## Migration Paths

### Migrating from Local Terraform

**Scenario**: Team currently manages infrastructure locally with shared state files

**Migration Strategy**:

1. **Prepare Repository**:
   - Organize Terraform files into logical modules matching workspace structure
   - Remove any local provider configurations (replace with environment variables)
   - Test configuration locally to ensure correctness

2. **Create HCP Terraform Workspaces**:
   - Create workspace for each logical component
   - Link each workspace to Git repository and working directory

3. **Configure Credentials**:
   - Add environment variables for cloud provider credentials to workspace
   - Test by running speculative plan

4. **Migrate State**:
   ```bash
   # Pull current state from wherever it's stored
   terraform state pull > state.backup

   # Configure HCP Terraform backend in Terraform code
   terraform cloud {
     organization = "your-org"
     workspaces {
       name = "workspace-name"
     }
   }

   # Migrate state to HCP Terraform
   terraform init  # When prompted, confirm state migration
   ```

5. **Validation and Testing**:
   - Run speculative plans to verify configuration correctness
   - Review proposed changes match expectations
   - Train team on new workflow

6. **Gradual Adoption**:
   - Migrate lower-risk infrastructure first
   - Build confidence before moving critical systems
   - Document team's standard procedures

### Migrating from Terraform Enterprise (Self-Hosted)

**Scenario**: Using on-premises Terraform Enterprise

**Migration Strategy**:

1. **Planning**:
   - Inventory current workspaces and organizations
   - Document custom policies and configurations
   - Identify any customizations requiring special attention

2. **Organization Mapping**:
   - Create equivalent organizations in HCP Terraform
   - Establish team structure matching previous deployment

3. **Workspace Migration**:
   - Create corresponding workspaces in HCP Terraform
   - Update VCS connections (may differ between deployments)

4. **Policy Migration**:
   - Export existing Sentinel policies
   - Test policies in HCP Terraform environment
   - Verify behavior remains consistent

5. **State Migration**:
   - Extract state from Terraform Enterprise
   - Use state migration tooling or manual state push
   - Validate state integrity post-migration

6. **Cutover**:
   - Coordinate team communication
   - Update CI/CD systems pointing to HCP Terraform
   - Verify all automations working correctly

### Migrating from Alternative IaC Platforms

**From CloudFormation (AWS)**:
- Use tools to convert CloudFormation templates to Terraform
- Organize resulting Terraform code into modules matching application structure
- Import existing resources or taint and recreate
- Establish HCP Terraform workspaces
- Test extensively before production cutover

**From Pulumi**:
- Export existing infrastructure managed by Pulumi
- Write Terraform configurations to manage same resources
- Use `terraform import` to bring existing resources under Terraform management
- Gradually transition teams to Terraform-based workflows
- Establish HCP Terraform workspaces

**From ARM Templates (Azure)**:
- Use conversion tools to generate Terraform from ARM templates
- Test generated code in non-production environments
- Refactor for readability and maintainability
- Follow HCP Terraform onboarding process

### Migrating from Ansible

**Scenario**: Infrastructure configuration managed through Ansible playbooks

**Strategy**:

1. **Parallel Period**:
   - Establish Terraform representations of current infrastructure
   - Use `terraform import` to bring existing resources under Terraform management
   - Run Terraform and Ansible together to validate consistency

2. **Gradual Migration**:
   - Decommission Ansible playbooks as Terraform coverage expands
   - Coordinate with teams to update runbooks and documentation

3. **HCP Terraform Adoption**:
   - Move Terraform management to HCP Terraform platform
   - Establish version control workflows
   - Configure policies and governance

---

## Best Practices

### Workspace Organization

**Strategy**: Design workspace structure reflecting infrastructure components rather than environments:

- **By Component**: Separate workspaces for networking, applications, databases, security infrastructure
- **By Environment**: Use variables to manage environment-specific differences (dev, staging, production)
- **By Team**: Align workspaces with organizational team structure for clarity
- **By Responsibility**: Group workspaces by team ownership for access control

**Benefits**:
- Enables parallel development across teams
- Supports infrastructure reuse and standardization
- Facilitates proper access control
- Reduces blast radius of errors

### State File Management

**Best Practices**:
- Always use centralized state management (avoid local state on developer machines)
- Enable state locking to prevent concurrent modifications
- Configure state backups and encryption
- Regularly audit state file changes
- Never commit state files to version control

### Credentials and Secrets Management

**Recommendations**:
- Use environment variables for sensitive data
- Mark all sensitive variables as "sensitive" in HCP Terraform
- Never commit credentials to repositories
- Rotate credentials on regular schedule
- Consider dynamic provider credentials for cloud providers
- Implement least-privilege access principles

### Policy and Governance

**Governance Strategy**:
- Start with minimal policies (advisory level)
- Gradually introduce blocking policies as organization matures
- Document policy rationale and exceptions process
- Test policies in sandbox environments
- Provide team training on policy requirements

**Policy Examples**:
- Enforce mandatory tags on all resources
- Require encryption on data storage
- Restrict resource regions to approved locations
- Prevent use of deprecated provider versions
- Enforce cost estimate reviews for expensive resources

### Code Organization and Modules

**Recommendations**:
- Organize Terraform code into reusable modules
- Publish commonly-used modules to private registry
- Version all modules for consistency and rollback capability
- Document module inputs, outputs, and usage examples
- Use consistent naming conventions across all infrastructure code
- Implement consistent variable naming and structure

### Collaboration and Code Review

**Workflow**:
1. Create feature branch for infrastructure changes
2. Write or modify Terraform configuration
3. Create pull request with infrastructure proposal
4. HCP Terraform automatically generates speculative plan
5. Team reviews proposed changes in PR discussion
6. Obtain necessary approvals before merging
7. Merge PR, triggering plan and apply workflow
8. Review and confirm apply if appropriate

### Monitoring and Maintenance

**Ongoing Activities**:
- Monitor workspace health and resource inventory
- Review cost estimation reports regularly
- Audit changes through run history
- Test disaster recovery procedures
- Keep Terraform version current
- Review and update policies periodically
- Document infrastructure decisions in code comments

---

## Organizational Structure

### Recommended Hierarchy

```
Organization
├── Security and Compliance Team
│   ├── Workspace: Security Baseline
│   └── Workspace: IAM Roles and Policies
├── Platform Engineering Team
│   ├── Project: Shared Infrastructure
│   │   ├── Workspace: Networking
│   │   ├── Workspace: Kubernetes Cluster
│   │   └── Workspace: Logging
│   └── Project: Database Services
│       ├── Workspace: RDS Instances
│       └── Workspace: DynamoDB
├── Application Team A
│   └── Project: App A Infrastructure
│       ├── Workspace: Application Deployment
│       └── Workspace: Database
└── Application Team B
    └── Project: App B Infrastructure
        ├── Workspace: Application Deployment
        └── Workspace: Cache Layer
```

### Access Control Strategy

**Role Definitions**:
- **Admin**: Organization and project management, full permissions
- **Manager**: Workspace management, approve runs, team management
- **Planner**: View infrastructure, create plans, but cannot approve applies
- **Viewer**: Read-only access to workspace information and history

**Team Assignment**:
- Security team: access to security-related workspaces
- Platform team: access to shared infrastructure
- Application teams: access to application-specific workspaces
- Cross-team viewers: read-only access to dependent components

### Team Communication

**Channels and Cadences**:
- **Planning**: Weekly infrastructure planning meetings
- **Changes**: Slack notifications of pending runs and approvals
- **Issues**: Incident response for failed applies or compliance violations
- **Training**: Quarterly sessions on new features and best practices
- **Documentation**: Centralized wiki with runbooks and decision records

---

## Conclusion

HCP Terraform provides a comprehensive platform for managing infrastructure at scale through centralized execution, strong governance, and excellent team collaboration features. Whether migrating from local Terraform, on-premises platforms, or alternative IaC tools, a thoughtful migration strategy aligned with organizational structure and team workflows ensures successful adoption.

The platform's flexibility supports organizations ranging from individual developers to large enterprises, with features scaling appropriately as organizations grow and governance requirements become more sophisticated.

### Next Steps

1. **Sign up** for HCP Terraform at https://terraform.io
2. **Connect** your version control system
3. **Create** your first workspace
4. **Deploy** your infrastructure through HCP Terraform
5. **Establish** governance policies appropriate for your organization
6. **Train** your team on collaboration workflows

---

## Additional Resources

- **Official Documentation**: https://developer.hashicorp.com/terraform/cloud-docs
- **Terraform Registry**: https://registry.terraform.io
- **Community Discussion**: Terraform Community Forum
- **Training**: HashiCorp Learning Platform
- **Support**: https://support.hashicorp.com

---

**Document Metadata**:
- **Source**: HashiCorp Official Documentation
- **Accuracy**: Reflects HCP Terraform as of February 2026
- **Maintenance**: Review and update quarterly to reflect platform changes
- **Contact**: Documentation maintainer for questions or updates
