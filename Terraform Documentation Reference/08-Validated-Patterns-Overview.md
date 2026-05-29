# HashiCorp Validated Patterns for Terraform

## Program Overview

HashiCorp Validated Patterns represent a curated collection of **12 intermediate-level tutorials** documenting field-tested, proven methodologies for infrastructure management using Terraform.

**Target Audience**: Intermediate Terraform users
**Editions**: Open Source, HCP Terraform, Terraform Enterprise

---

## Migration & Modernization Patterns

### 1. Migrate CloudFormation Templates to Terraform
**Duration**: 11 minutes
**Edition**: Open Source
**Description**: Learn migration patterns and best practices to move from AWS CloudFormation templates to Terraform configurations.

**Use Case**: Transitioning from AWS native IaC to HashiCorp's platform for multi-cloud capabilities and improved workflow.

### 2. Migrate Terraform Enterprise Organizations to Projects
**Duration**: 17 minutes
**Edition**: Enterprise
**Description**: Move from multi-organization Terraform Enterprise structures to single organization using projects architecture.

**Use Case**: Modernizing Terraform Enterprise architecture to leverage the newer projects feature for better organization and access control.

---

## Security & Credentials Management

### 3. Integrate Terraform with Vault
**Duration**: 14 minutes
**Edition**: HCP
**Technologies**: Terraform + Vault
**Description**: Enhance infrastructure security through automated secrets management and dynamic credentials.

**Problem Solved**: Hardcoded secrets in Terraform configurations and static credential management.

### 4. HCP Terraform Vault-Backed Dynamic Credentials for AWS Provider
**Duration**: 30 minutes
**Edition**: HCP
**Technologies**: Terraform + Vault
**Description**: Enhanced AWS security through dynamic credential management, eliminating credential sprawl.

**Problem Solved**: Static AWS credentials, credential rotation challenges, and security compliance for cloud access.

### 5. Integrate Terraform with Cortex Cloud by Palo Alto Networks
**Duration**: 15 minutes
**Edition**: HCP
**Description**: Integrate Terraform with Palo Alto Networks Cortex Cloud for enhanced security scanning and compliance in your infrastructure pipelines.

**Problem Solved**: Security vulnerability detection and compliance checking in infrastructure-as-code workflows.

---

## Lifecycle & Maintenance Patterns

### 6. Manage Terraform Provider Upgrades
**Duration**: 26 minutes
**Edition**: Open Source
**Description**: Learn best practices and follow step-by-step workflows for upgrading Terraform provider versions while minimizing infrastructure disruption.

**Problem Solved**: Breaking changes during provider upgrades, testing challenges, and production disruption during version updates.

**Key Topics**:
- Version constraint strategies
- Testing upgrade paths
- Gradual rollout approaches
- Rollback procedures

### 7. Upgrade and Refactor Terraform Modules
**Duration**: 23 minutes
**Edition**: Open Source
**Description**: Learn best practices and systematic approaches for upgrading and refactoring Terraform modules to improve maintainability and functionality.

**Problem Solved**: Technical debt in Terraform modules, outdated patterns, and maintenance challenges in shared modules.

**Key Topics**:
- Module versioning strategies
- Breaking change management
- Code organization improvements
- Testing refactored modules

---

## Infrastructure Architecture Patterns

### 8. Build AWS Landing Zones with Terraform
**Duration**: 40 minutes
**Cloud Platform**: Amazon Web Services
**Description**: Comprehensive strategies for designing, deploying, and managing secure AWS landing zones using Terraform infrastructure as code practices.

**Components Typically Covered**:
- Multi-account architecture
- Network design and segmentation
- IAM and security baselines
- Governance and compliance
- Logging and monitoring

### 9. Build Azure Landing Zones with Terraform
**Duration**: 37 minutes
**Cloud Platform**: Microsoft Azure
**Description**: Comprehensive strategies for designing, deploying, and managing secure Azure landing zones using Terraform infrastructure as code practices.

**Components Typically Covered**:
- Management group hierarchy
- Subscription organization
- Network topology
- Identity and access management
- Policy and compliance frameworks

---

## Deployment Automation & Integration

### 10. Automate Deployments with HCP Terraform and ServiceNow Catalog
**Duration**: 16 minutes
**Edition**: HCP
**Description**: Automate infrastructure deployments by integrating HCP Terraform with ServiceNow Service Catalog for streamlined IT service delivery.

**Use Case**: Self-service infrastructure provisioning through enterprise service management portals, enabling end-users to request infrastructure without direct Terraform knowledge.

### 11. Vulnerability and Patch Management of Infrastructure Images with HCP
**Duration**: 22 minutes
**Edition**: HCP
**Technologies**: Terraform + HCP Packer
**Description**: Combined approach using HCP Packer with Terraform for patch management and vulnerability tracking.

**Problem Solved**: Keeping infrastructure images up-to-date with security patches, tracking vulnerabilities across deployments, and automating image updates.

### 12. Integrate Terraform with Ansible Automation Platform
**Duration**: 20 minutes
**Edition**: Enterprise
**Description**: Integrate HCP Terraform with Red Hat Ansible Automation Platform for comprehensive enterprise infrastructure automation and orchestration.

**Use Case**: Combining infrastructure provisioning (Terraform) with configuration management and application deployment (Ansible) in enterprise environments.

---

## Pattern Selection Guide

**Choose Migration Patterns When**:
- Moving from CloudFormation to Terraform
- Modernizing Terraform Enterprise architecture

**Choose Security Patterns When**:
- Eliminating hardcoded secrets
- Implementing dynamic credentials
- Adding security scanning to pipelines

**Choose Lifecycle Patterns When**:
- Planning provider version upgrades
- Refactoring existing modules
- Reducing technical debt

**Choose Architecture Patterns When**:
- Building new cloud environments
- Establishing enterprise foundations
- Implementing multi-account strategies

**Choose Integration Patterns When**:
- Connecting to enterprise service management
- Implementing self-service infrastructure
- Combining multiple automation tools
- Managing image vulnerabilities

---

## Learning Path Recommendation

**Foundation** → **Intermediate** → **Advanced**

1. Start with core Terraform concepts
2. Choose patterns based on your organization's needs
3. Begin with shorter patterns (10-15 min) to understand the validated pattern format
4. Progress to longer architecture patterns (30-40 min) for comprehensive implementations
