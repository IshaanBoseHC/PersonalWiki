# Integrate Terraform with Cortex Cloud by Palo Alto Networks

**Duration**: 15 minutes | **Edition**: HCP | **Difficulty**: Intermediate

## Overview

This validated pattern demonstrates embedding Palo Alto Networks' Cortex Cloud security policies into HCP Terraform workflows through run tasks. The integration provides automated security scanning and compliance checking directly within the infrastructure provisioning pipeline.

## Problem Statement

**Security Challenges**:
- Infrastructure misconfigurations discovered after deployment
- Manual security reviews create bottlenecks
- Inconsistent security policy enforcement
- Lack of visibility into infrastructure security posture
- Developers lack immediate feedback on security issues

**Solution**: Automated security scanning during Terraform plan stage with immediate, actionable feedback.

## Core Purpose

"The Cortex Cloud run task integration with HCP Terraform embeds Cortex Cloud's extensive library of pre-configured security policies into every workspace run."

## Key Integration Benefits

### 1. Developer Efficiency
Application teams can rapidly provision resources while maintaining organizational security compliance. Developers receive immediate feedback on security issues without waiting for security team reviews.

### 2. Visibility
Platform and security teams gain insights into infrastructure changes and can enforce organizational policies consistently. All security findings are centralized in Cortex Cloud.

### 3. Automation
Security scanning occurs automatically during the plan stage, providing immediate feedback before infrastructure is deployed. No manual intervention required for routine checks.

## How It Works

### Integration Flow

The integration uses event hooks to trigger security scans at either pre-plan or post-plan stages:

1. **Code Commit**: Developer commits Terraform code to VCS
2. **Pull Request**: Developer creates PR for review
3. **Webhook Trigger**: VCS triggers webhook to Terraform workspace
4. **Plan Generation**: HCP Terraform generates execution plan
5. **Scan Initiation**: HCP Terraform sends plan information to Cortex Cloud
6. **Policy Analysis**: Cortex Cloud analyzes against configured policies
7. **Results Return**: Results return to HCP Terraform for enforcement decisions
8. **Deployment Decision**: Resources deploy only if policies pass (in mandatory mode)

### Scan Timing Options

**Pre-Plan Scan**:
- Scans before plan generation
- Faster feedback
- May miss plan-specific issues

**Post-Plan Scan (Recommended)**:
- Scans after plan generation
- Complete visibility into changes
- More accurate detection
- Recommended for most use cases

## Three-Team Operating Model

### Platform Operators
**Responsibilities**:
- Manage HCP Terraform infrastructure
- Configure VCS integration
- Ensure proper workspace configuration
- Maintain integration documentation
- Monitor integration health

**Activities**:
- Set up run tasks in HCP Terraform
- Configure enforcement levels
- Document procedures
- Train teams on workflows

### Security Operators
**Responsibilities**:
- Manage Cortex Cloud policies
- Create enforcement rules
- Oversee integration validation
- Review security findings
- Define security standards

**Activities**:
- Configure AppSec Policies
- Customize policy severity levels
- Create custom policies
- Review and triage findings
- Manage exceptions

### Application Developers
**Responsibilities**:
- Write Terraform code
- View and remediate scan results
- Respond to security feedback
- Maintain compliant configurations

**Activities**:
- Review scan results in PRs
- Fix identified issues
- Use IDE plugins (Checkov)
- Test configurations locally
- Document remediation

## Configuration Process

### Step 1: Add Data Source in Cortex Cloud
- Navigate to Cortex Cloud settings
- Add HCP Terraform as data source
- Name the integration appropriately

### Step 2: Provide Authentication
- Generate HCP Terraform API token
- Enter token in Cortex Cloud
- Verify connection

### Step 3: Select Target Scope
- Choose organizations to scan
- Select specific workspaces (or all)
- Configure scope filters

### Step 4: Choose Scan Timing
- Select pre-plan or post-plan
- **Recommended**: Post-plan for complete visibility
- Configure timeout settings

### Step 5: Verify Integration
- Test integration with sample workspace
- Verify webhook delivery
- Confirm results appear in Cortex Cloud

### Step 6: Review Results
- Access scan results in Cortex Cloud
- Review findings by severity
- Verify results appear in HCP Terraform UI

### Step 7: Configure Enforcement (HCP Terraform)

Within workspace settings, select enforcement level:

**Advisory Mode**:
- Warnings only
- Runs proceed regardless of findings
- Good for initial rollout
- Allows teams to learn

**Mandatory Mode**:
- Blocks failing runs
- Enforces security standards
- Required for production
- Ensures compliance

## Policy Management

### Built-in Policies

Cortex Cloud provides thousands of pre-configured security policies:
- **Infrastructure-as-Code**: Terraform, CloudFormation, ARM templates
- **Secrets Detection**: API keys, tokens, passwords in code
- **Misconfiguration Scanning**: Cloud resource misconfigurations
- **Compliance Frameworks**: CIS, PCI-DSS, HIPAA, SOC 2

### Policy Categories

**By Severity**:
- Critical: Must fix before deployment
- High: Should fix soon
- Medium: Fix when possible
- Low: Informational
- Info: Best practice suggestions

**By Type**:
- Security: Direct security risks
- Compliance: Regulatory requirements
- Best Practices: Recommended configurations
- Cost: Cost optimization opportunities

### Customization

Organizations can:
- Adjust severity levels per policy
- Enable/disable specific policies
- Create custom policies using YAML
- Use visual policy builder
- Define policy exceptions

### Custom Policy Creation

**YAML Approach**:
```yaml
# Example custom policy structure
metadata:
  name: "Custom S3 Encryption Policy"
  severity: HIGH

definition:
  cond_type: "attribute"
  resource_types:
    - "aws_s3_bucket"
  attribute: "server_side_encryption_configuration"
  operator: "exists"
```

**Visual Builder**:
- Drag-and-drop interface
- No coding required
- Template-based creation
- Policy preview

### AppSec Policies

Manage enforcement through AppSec Policies that define:
- **Triggers**: When policies apply (branch, workspace)
- **Scope**: Which resources to scan
- **Actions**: What happens on violations
- **Exceptions**: Allowed deviations

## Remediation Workflows

### Developer-Led Remediation

**Via VCS Integration**:
1. Scan identifies issues
2. Inline PR comments show findings
3. Developer fixes in branch
4. Re-scan validates fixes
5. PR approved when clean

**Via IDE Integration**:
- Install Checkov CLI or IDE plugin
- Scan locally before commit
- Fix issues in development
- Reduce PR feedback cycles

**Via CLI**:
```bash
# Install Checkov
pip install checkov

# Scan Terraform code
checkov -d /path/to/terraform

# Scan specific file
checkov -f main.tf
```

### Security-Led Remediation

Security teams can:
- **Automated PR Fixes**: Cortex Cloud creates PRs with fixes
- **Bulk Remediation**: Fix similar issues across repos
- **Exception Management**: Grant temporary exceptions
- **Policy Tuning**: Adjust policies based on findings

## Integration Architecture

### Components

**HCP Terraform**:
- Workspace configuration
- Run task integration
- VCS webhooks
- State management

**Cortex Cloud**:
- Policy engine
- Scan orchestration
- Results aggregation
- Reporting dashboard

**VCS (GitHub/GitLab)**:
- Code repository
- Webhook triggers
- PR comments
- Inline annotations

### Data Flow

```
Developer Commit → VCS Webhook → HCP Terraform Plan →
Cortex Cloud Scan → Results to HCP Terraform →
Enforcement Decision → Deploy or Block
```

## Best Practices

### 1. Start with Advisory Mode
- Roll out in advisory mode initially
- Let teams learn and adapt
- Build policy exceptions list
- Move to mandatory gradually

### 2. Customize Policies
- Review default policies
- Adjust severity for your organization
- Disable irrelevant policies
- Create custom policies for specific needs

### 3. Integrate into Development Flow
- Encourage local scanning with Checkov
- Provide clear remediation guidance
- Make security findings actionable
- Celebrate security improvements

### 4. Regular Policy Reviews
- Review policy effectiveness quarterly
- Update based on new threats
- Retire outdated policies
- Incorporate team feedback

### 5. Exception Management
- Document all exceptions
- Set expiration dates
- Require approvals
- Regular exception reviews

### 6. Monitoring and Reporting
- Track scan results over time
- Monitor policy violation trends
- Report on security improvements
- Share metrics with leadership

## Common Challenges and Solutions

### Challenge 1: Too Many Findings
**Solution**: Start with critical/high severity only, expand gradually.

### Challenge 2: False Positives
**Solution**: Tune policies, create exceptions, provide feedback to Palo Alto.

### Challenge 3: Developer Resistance
**Solution**: Provide training, make findings actionable, show value.

### Challenge 4: Policy Maintenance Overhead
**Solution**: Use default policies, customize minimally, automate updates.

## Prerequisites

### Technical Requirements
- HCP Terraform account (Business tier or higher)
- Cortex Cloud account
- VCS integration configured (GitHub, GitLab, etc.)
- Workspaces with VCS-driven workflow

### Access Requirements
- Organization owner in HCP Terraform
- Admin access in Cortex Cloud
- Ability to configure run tasks
- Permission to manage policies

### Knowledge Requirements
- Understanding of Terraform workflows
- Basic security concepts
- Familiarity with IaC best practices
- VCS operations knowledge

## Success Metrics

- Reduction in security vulnerabilities
- Faster security review cycles
- Increased developer awareness
- Lower remediation time
- Improved compliance posture
- Reduced manual security reviews

## Key Takeaways

- Automated security scanning prevents misconfigurations
- Integration provides immediate developer feedback
- Thousands of built-in policies available
- Customizable to organization needs
- Multiple enforcement modes support gradual rollout
- Remediation workflows support both developers and security teams
- Reduces security bottlenecks in deployment pipeline
- Improves overall infrastructure security posture

## Next Steps

1. Set up Cortex Cloud account
2. Configure integration with HCP Terraform
3. Start with advisory mode
4. Review and customize policies
5. Train development teams
6. Monitor results and tune policies
7. Gradually move to mandatory enforcement
8. Expand to additional workspaces
