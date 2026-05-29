# Migrate CloudFormation Templates to Terraform

**Duration**: 11 minutes | **Edition**: Open Source | **Difficulty**: Intermediate

## Overview

This validated pattern provides a systematic approach for converting AWS CloudFormation templates to Terraform configurations. The migration addresses the need for multi-cloud capabilities, improved modularity, and enhanced infrastructure-as-code practices.

## Problem Statement

Organizations using CloudFormation face limitations:
- AWS-only support (no multi-cloud)
- Limited modularity and reusability
- JSON/YAML configuration complexity
- Stack-based state management challenges

Terraform offers broader cloud provider support, better modularity through modules, and more flexible state management.

## Key Differences

| Aspect | CloudFormation | Terraform |
|--------|----------------|-----------|
| Language | JSON or YAML | HCL (HashiCorp Configuration Language) |
| State Management | Stack-based | State files (HCP Terraform for teams) |
| Provider Support | AWS-only | Multi-cloud (AWS, Azure, GCP, etc.) |
| Modularity | Limited | Reusable, composable modules |
| Community | AWS-focused | Large multi-cloud community |

## Prerequisites

- Familiarity with Terraform fundamentals
- Active AWS account with appropriate permissions
- Version control repository (GitHub, GitLab, Bitbucket)
- HCP Terraform account (recommended for team collaboration)
- Understanding of your existing CloudFormation infrastructure

## Five-Phase Migration Framework

### Phase 1: Assessment and Planning

**Activities**:
- Document all CloudFormation-managed resources
- Map resource dependencies and relationships
- Categorize resources by complexity (simple, medium, complex)
- Define migration objectives and success criteria
- Identify potential challenges and risks

**Deliverables**:
- Complete infrastructure inventory
- Dependency map
- Migration roadmap
- Risk assessment

### Phase 2: Preparation

**Activities**:
- Build team Terraform expertise through training
- Configure necessary tools (Terraform CLI, AWS CLI, Git)
- Establish staging/sandbox environments for testing
- Set up HCP Terraform for secure state management
- Create module repositories and naming conventions

**Key Setup**:
- Development environment with Terraform installed
- AWS credentials configured
- VCS integration established
- Team access provisioned

### Phase 3: Conversion

**Core Activities**:
- Map CloudFormation resources to Terraform equivalents
- Replace intrinsic functions with Terraform references
- Break infrastructure into reusable modules
- Convert incrementally, starting with less critical resources

**Mapping Examples**:

**EC2 Instance**:
- CloudFormation: `AWS::EC2::Instance`
- Terraform: `aws_instance` resource

**VPC Configuration**:
- CloudFormation: `AWS::EC2::VPC`, `AWS::EC2::Subnet`
- Terraform: `aws_vpc`, `aws_subnet` resources

**IAM Roles**:
- CloudFormation: `AWS::IAM::Role`
- Terraform: `aws_iam_role` resource with `assume_role_policy`

**Best Practices**:
- Start with non-production environments
- Convert related resources together
- Use modules for repeated patterns
- Document conversion decisions

### Phase 4: Validation and Testing

**Static Analysis**:
```bash
terraform fmt      # Format code consistently
terraform validate # Check syntax and configuration
terraform plan     # Preview changes
```

**Testing Approach**:
- Execute dry runs with `terraform plan`
- Conduct functional testing of created resources
- Verify resource attributes match expected values
- Test edge cases and error scenarios
- Validate security configurations

**Rollback Strategy**:
- Maintain CloudFormation stacks as fallback during transition
- Document rollback procedures
- Test rollback process in non-production

### Phase 5: Deployment

**Implementation**:
- Implement phased rollout to reduce risk
- Deploy to non-production first
- Monitor resource creation carefully
- Configure monitoring and logging
- Document the new infrastructure setup

**Post-Deployment**:
- Verify all resources are correctly provisioned
- Confirm monitoring and alerting work
- Update runbooks and documentation
- Train team on new workflows

## Migration Strategies

### 1. Incremental Migration
Deploy resources progressively rather than simultaneously to:
- Minimize risk
- Simplify troubleshooting
- Enable gradual team adaptation
- Allow for iterative improvements

### 2. Parallel Stacks
Run both CloudFormation and Terraform during transition to:
- Validate correctness before full cutover
- Maintain fallback options
- Compare outputs and behavior
- Build confidence in new approach

### 3. Big Bang Migration
Complete migration in single phase (not recommended except for simple infrastructure):
- Higher risk
- Requires extensive testing
- Complex rollback
- Use only for well-understood, simple setups

## Three Primary Use Cases

### Use Case 1: Direct Template Translation

**Approach**: Convert CloudFormation templates directly into Terraform HCL.

**Best For**:
- Well-documented infrastructure
- Standard AWS resources
- Simple to moderate complexity

**Process**:
1. Analyze CloudFormation template structure
2. Map resources one-to-one to Terraform
3. Convert intrinsic functions to Terraform expressions
4. Refactor into modules where appropriate

### Use Case 2: Terraform-Orchestrated CloudFormation

**Approach**: Use Terraform to execute existing CloudFormation templates.

**Best For**:
- Complex CloudFormation templates
- Resources with no Terraform equivalent
- Incremental migration approach

**Implementation**:
Use `aws_cloudformation_stack` resource to manage CloudFormation from Terraform.

**Benefits**:
- Gradual transition
- Leverage existing CloudFormation investment
- Unified management interface

### Use Case 3: Resource Import Workflow

**Approach**: Import existing AWS resources into Terraform state.

**Best For**:
- Resources created outside of IaC
- Brownfield environments
- Existing infrastructure without CloudFormation

**Process**:
```hcl
# Import block (Terraform 1.5+)
import {
  to = aws_instance.example
  id = "i-1234567890abcdef0"
}
```

## Recommended Tools

### Terraformer
**Purpose**: CLI tool generating Terraform configurations from existing infrastructure.

**Use Cases**:
- Bulk resource import
- Discovering undocumented infrastructure
- Creating baseline configurations

**Limitations**:
- Generated code may need refactoring
- Not all resource types supported
- Requires manual review

### cf-to-tf
**Purpose**: Converts CloudFormation templates directly to Terraform.

**Benefits**:
- Automated conversion
- Handles intrinsic functions
- Good starting point

**Considerations**:
- Generated code may not be idiomatic
- Manual optimization often needed
- Test thoroughly

### Terraform Import Blocks
**Purpose**: Declarative resource import (Terraform 1.5+).

**Advantages**:
- Config-driven approach
- Preview imports before applying
- No manual state manipulation

**Example**:
```hcl
import {
  to = aws_vpc.main
  id = "vpc-12345678"
}

resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}
```

### HCP Terraform
**Purpose**: Secure state management and team collaboration.

**Key Features**:
- Remote state storage
- State locking
- Version history
- Team access controls
- VCS integration

## Common Challenges and Solutions

### Challenge 1: Intrinsic Function Conversion

**CloudFormation**:
```yaml
!Sub "arn:aws:iam::${AWS::AccountId}:role/MyRole"
```

**Terraform**:
```hcl
"arn:aws:iam::${data.aws_caller_identity.current.account_id}:role/MyRole"
```

### Challenge 2: Resource Dependencies

**Solution**: Use `depends_on` or implicit dependencies through resource references.

### Challenge 3: Naming Conflicts

**Solution**:
- Use Terraform's resource addressing
- Implement naming conventions
- Leverage workspaces for environment separation

### Challenge 4: State Management

**Solution**:
- Use HCP Terraform for remote state
- Implement state locking
- Regular state backups
- Never manually edit state files

## Best Practices

1. **Start Small**: Begin with non-critical, simple resources
2. **Use Modules**: Create reusable modules for common patterns
3. **Document Everything**: Maintain clear documentation of decisions
4. **Test Thoroughly**: Use speculative plans extensively
5. **Iterate**: Refine configurations based on lessons learned
6. **Team Training**: Ensure team understands Terraform concepts
7. **Version Control**: Commit all configuration changes
8. **Code Review**: Implement peer review for all changes

## Target Audience

- Cloud architects and platform teams
- DevOps engineers
- Infrastructure engineers
- Teams currently using CloudFormation
- Organizations pursuing multi-cloud strategies

## Success Metrics

- Reduction in deployment time
- Improved infrastructure consistency
- Enhanced modularity and reusability
- Better team collaboration
- Reduced infrastructure drift
- Improved disaster recovery capabilities

## Key Takeaways

- Migration requires careful planning and systematic execution
- Multiple migration strategies exist; choose based on your needs
- Tools can accelerate conversion but require validation
- Team training is critical for success
- Incremental approach reduces risk
- HCP Terraform enhances team collaboration
- Terraform offers significant advantages over CloudFormation for multi-cloud and modular infrastructure

## Next Steps

1. Assess your current CloudFormation infrastructure
2. Choose appropriate migration strategy
3. Set up development environment
4. Start with pilot migration of simple resources
5. Document lessons learned
6. Scale migration based on pilot success
7. Train team on Terraform best practices
