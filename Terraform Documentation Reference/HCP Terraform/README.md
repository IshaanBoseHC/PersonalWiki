# HCP Terraform Documentation Reference

Comprehensive reference documentation for HashiCorp Cloud Platform (HCP) Terraform, covering all major features, workflows, and best practices.

**Source**: https://developer.hashicorp.com/terraform/cloud-docs

---

## Complete Documentation Set

### 01. [Overview and Getting Started](./01-Overview-and-Getting-Started.md)
**What It Covers**:
- Platform overview and key features
- Pricing tiers (Free, Essentials+, Standard, Premium)
- Getting started guide with prerequisites
- Migration paths from other platforms
- Core concepts and workflows
- Best practices for initial setup

**Use When**: New to HCP Terraform, planning migration, evaluating platform capabilities

---

### 02. [Workspaces and Projects](./02-Workspaces-and-Projects.md)
**What It Covers**:
- Workspace fundamentals and concepts
- Workspace creation and configuration
- Execution modes (Remote, Local, Agent)
- Variables management (Terraform & environment)
- State management and versioning
- Project hierarchy and organization
- Tagging strategies
- No-code provisioning

**Use When**: Setting up workspaces, organizing infrastructure, managing state, implementing no-code modules

---

### 03. [Runs and Execution](./03-Runs-and-Execution.md)
**What It Covers**:
- Complete run lifecycle (9 stages)
- Run states and transitions (17 states with diagram)
- Run modes: UI/VCS-driven, API-driven, CLI-driven
- Speculative plans for pull requests
- Policy enforcement (Sentinel/OPA)
- Cost estimation workflow
- Approvals and confirmations
- Run management actions

**Use When**: Understanding run workflows, configuring policies, implementing approvals, troubleshooting runs

---

### 04. [Users, Teams & Organizations](./04-Users-Teams-Organizations.md)
**What It Covers**:
- Organization structure and hierarchy
- Team management and types
- Complete permission matrices
- RBAC (Role-Based Access Control)
- SSO configuration (SAML, OIDC, SCIM)
- Two-factor authentication (2FA)
- API tokens (User, Organization, Team)
- Setup and onboarding workflows

**Use When**: Managing access, configuring SSO, setting up teams, implementing security, understanding permissions

---

### 05. [VCS Integration](./05-VCS-Integration.md)
**What It Covers**:
- All 11 supported VCS providers
- GitHub OAuth and App setup
- GitLab, Bitbucket, Azure DevOps configuration
- Webhook workflows and triggers
- Branch strategies and PR workflows
- SSH keys for submodules
- Comprehensive troubleshooting (15+ issues)
- Best practices for VCS integration

**Use When**: Connecting version control, configuring webhooks, troubleshooting VCS issues, setting up automation

---

### 06. [Registry](./06-Registry.md)
**What It Covers**:
- Private module registry architecture
- Module publishing (VCS, API, CLI)
- CI/CD pipeline integration
- Semantic versioning strategies
- Module discovery and consumption
- Custom provider publishing
- Access control and security
- Migration from public to private registry

**Use When**: Publishing modules, setting up private registry, versioning modules, implementing module standards

---

### 07. [Policy and Compliance](./07-Policy-and-Compliance.md)
**What It Covers**:
- Policy-as-Code fundamentals
- Sentinel policy language with examples
- OPA/Rego policy language with examples
- Policy sets and enforcement levels
- Testing frameworks (Sentinel, Rego)
- Audit logging and compliance
- Drift detection
- Policy development workflow

**Use When**: Implementing governance, writing policies, enforcing compliance, detecting drift, auditing changes

---

### 08. [Advanced Features](./08-Advanced-Features.md)
**What It Covers**:
- Dynamic provider credentials (Vault, AWS, GCP, Azure, Kubernetes)
- Agent pools and configuration
- Kubernetes and Docker deployment
- Terraform Stacks architecture
- API reference with examples
- Security best practices
- Custom run actions (hooks)

**Use When**: Implementing dynamic credentials, deploying agents, using Stacks, API integration, advanced security

---

## Quick Reference Guide

### Common Workflows

**Setting Up HCP Terraform**:
1. Start with [Overview and Getting Started](./01-Overview-and-Getting-Started.md)
2. Configure [Users, Teams & Organizations](./04-Users-Teams-Organizations.md)
3. Set up [VCS Integration](./05-VCS-Integration.md)
4. Create [Workspaces and Projects](./02-Workspaces-and-Projects.md)

**Implementing Governance**:
1. Read [Policy and Compliance](./07-Policy-and-Compliance.md)
2. Configure enforcement in [Runs and Execution](./03-Runs-and-Execution.md)
3. Set up [Audit Logging](./04-Users-Teams-Organizations.md)

**Advanced Security**:
1. Implement [Dynamic Credentials](./08-Advanced-Features.md)
2. Configure [SSO and 2FA](./04-Users-Teams-Organizations.md)
3. Set up [Sentinel Policies](./07-Policy-and-Compliance.md)

### Feature Availability by Tier

| Feature | Free | Essentials+ | Standard | Premium |
|---------|------|-------------|----------|---------|
| Remote State | ✓ | ✓ | ✓ | ✓ |
| VCS Integration | ✓ | ✓ | ✓ | ✓ |
| Private Registry | ✓ | ✓ | ✓ | ✓ |
| Team Management | Limited | ✓ | ✓ | ✓ |
| Sentinel Policies | — | — | ✓ | ✓ |
| SSO/SAML | — | ✓ | ✓ | ✓ |
| Agents | — | — | ✓ | ✓ |
| Audit Logging | — | — | ✓ | ✓ |
| Run Tasks | — | ✓ | ✓ | ✓ |
| Dynamic Credentials | — | ✓ | ✓ | ✓ |

### Permission Quick Reference

**Organization Roles**:
- **Owner**: Full access to everything
- **Manager**: Manage teams, workspaces, settings
- **Member**: Basic workspace access

**Workspace Roles**:
- **Admin**: Full workspace control
- **Write**: Create runs, modify variables
- **Read**: View-only access
- **Plan**: Create speculative plans only

**See**: [Complete Permission Matrices](./04-Users-Teams-Organizations.md)

---

## Topic Index

### Access Control
- [Users, Teams & Organizations](./04-Users-Teams-Organizations.md) - RBAC, permissions
- [Policy and Compliance](./07-Policy-and-Compliance.md) - Policy enforcement
- [Advanced Features](./08-Advanced-Features.md) - Dynamic credentials

### Automation
- [VCS Integration](./05-VCS-Integration.md) - Automated runs
- [Runs and Execution](./03-Runs-and-Execution.md) - API-driven runs
- [Advanced Features](./08-Advanced-Features.md) - API reference

### Compliance & Governance
- [Policy and Compliance](./07-Policy-and-Compliance.md) - Sentinel, OPA, drift
- [Runs and Execution](./03-Runs-and-Execution.md) - Policy checks
- [Users, Teams & Organizations](./04-Users-Teams-Organizations.md) - Audit logs

### Infrastructure Management
- [Workspaces and Projects](./02-Workspaces-and-Projects.md) - Organization
- [Runs and Execution](./03-Runs-and-Execution.md) - Execution
- [Registry](./06-Registry.md) - Module management

### Security
- [Advanced Features](./08-Advanced-Features.md) - Dynamic credentials, agents
- [Users, Teams & Organizations](./04-Users-Teams-Organizations.md) - SSO, 2FA
- [Policy and Compliance](./07-Policy-and-Compliance.md) - Security policies

---

## Learning Paths

### Beginner Path
1. [Overview and Getting Started](./01-Overview-and-Getting-Started.md)
2. [Workspaces and Projects](./02-Workspaces-and-Projects.md)
3. [Runs and Execution](./03-Runs-and-Execution.md) (focus on basics)
4. [VCS Integration](./05-VCS-Integration.md) (setup)

### Intermediate Path
1. [Users, Teams & Organizations](./04-Users-Teams-Organizations.md)
2. [Registry](./06-Registry.md)
3. [Policy and Compliance](./07-Policy-and-Compliance.md) (basics)
4. [Runs and Execution](./03-Runs-and-Execution.md) (advanced)

### Advanced Path
1. [Policy and Compliance](./07-Policy-and-Compliance.md) (complete)
2. [Advanced Features](./08-Advanced-Features.md)
3. API integration and automation
4. Custom agents and hooks

### Security-Focused Path
1. [Users, Teams & Organizations](./04-Users-Teams-Organizations.md) - SSO, 2FA
2. [Advanced Features](./08-Advanced-Features.md) - Dynamic credentials
3. [Policy and Compliance](./07-Policy-and-Compliance.md) - Security policies
4. Audit logging and compliance

---

## Best Practices Summary

### Organization
- Use projects to organize workspaces logically
- Implement consistent naming conventions
- Tag workspaces for cost allocation and discovery
- Separate production and non-production

### Security
- Enable SSO and enforce 2FA
- Use dynamic credentials instead of static keys
- Implement least-privilege access
- Regular permission audits
- Rotate API tokens regularly

### Automation
- VCS-driven workflow for team collaboration
- API-driven for CI/CD integration
- Speculative plans for pull requests
- Run tasks for custom validations

### Governance
- Start with advisory policies
- Progress to soft-mandatory, then mandatory
- Test policies thoroughly before enforcement
- Document policy decisions and exceptions

### Operations
- Monitor run success rates
- Set up notifications for failures
- Regular state backups
- Plan for disaster recovery
- Document runbooks

---

## Integration Patterns

### CI/CD Integration
See: [Runs and Execution - API-Driven Runs](./03-Runs-and-Execution.md)

### ServiceNow Integration
See: [Validated Pattern](../Validated Patterns/08-ServiceNow-Integration.md)

### Vault Integration
See: [Validated Pattern](../Validated Patterns/05-Terraform-Vault-Integration.md)

### Ansible Integration
See: [Validated Pattern](../Validated Patterns/12-Ansible-Integration.md)

---

## Troubleshooting

### Common Issues

**VCS Integration Issues**: See [VCS Integration - Troubleshooting](./05-VCS-Integration.md)

**Run Failures**: See [Runs and Execution](./03-Runs-and-Execution.md)

**Permission Errors**: See [Users, Teams & Organizations - Permission Matrices](./04-Users-Teams-Organizations.md)

**Policy Failures**: See [Policy and Compliance - Troubleshooting](./07-Policy-and-Compliance.md)

**State Lock Issues**: See [Workspaces and Projects - State Management](./02-Workspaces-and-Projects.md)

---

## Additional Resources

- **Official Documentation**: https://developer.hashicorp.com/terraform/cloud-docs
- **HCP Terraform Portal**: https://app.terraform.io
- **Community Forum**: https://discuss.hashicorp.com
- **GitHub Issues**: https://github.com/hashicorp/terraform/issues
- **HashiCorp Learn**: https://learn.hashicorp.com/terraform

---

**Last Updated**: February 2026

This is a comprehensive reference summary. Always refer to official HashiCorp documentation for the most current information.
