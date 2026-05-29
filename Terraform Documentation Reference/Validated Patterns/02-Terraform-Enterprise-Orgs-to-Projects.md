# Migrate Terraform Enterprise Organizations to Projects

**Duration**: 17 minutes | **Edition**: Enterprise | **Difficulty**: Intermediate

## Overview

This pattern guides organizations through migrating from multi-organization Terraform Enterprise architectures to a single-organization model using projects. This modernization aligns with current best practices and improves operational efficiency.

## Problem Statement

**Legacy Multi-Organization Architecture**:
- High administrative overhead
- Complex user management across organizations
- Difficult to implement cross-org policies
- Performance and scalability limitations
- Inconsistent search capabilities

**Modern Projects Architecture**:
- Reduced administrative burden
- Enhanced RBAC at project level
- Improved performance and scalability
- Better alignment with product direction
- Unified search and visibility

## Key Benefits of Projects

1. **Reduced Overhead**: Manage one organization instead of many
2. **Enhanced RBAC**: Granular project-level access controls
3. **Performance**: Better scalability for large deployments
4. **Product Alignment**: Future features built around projects
5. **Improved Search**: Cross-project visibility and discovery
6. **Policy Management**: Centralized policy sets across projects
7. **Variable Management**: Shared variable sets with project scoping

## Architecture Evolution

### Original Design
Organizations were designed as multi-tenant containers for discrete business units, leading to:
- Proliferation of organizations
- Maintenance burden
- Scaling challenges
- Complex inter-org relationships

### Current Best Practice
**HashiCorp Recommendation**: "Minimize organizations and leverage projects to isolate RBAC, assign policy sets and variable sets, isolate VCS integrations and other features."

Projects provide the organizational abstraction without the overhead of full organizations.

## Migration Process Overview

### Phase 1: Preparation

**Assessment Activities**:
1. Evaluate dynamic credentials and Vault integrations
2. Review sensitive variables (cannot be programmatically migrated)
3. Plan IAM mappings between old and new roles
4. Document VCS configurations
5. Document agent pool assignments
6. Document run task configurations
7. Inventory policy sets and their assignments

**Planning Deliverables**:
- Migration roadmap
- IAM mapping document
- Naming convention strategy (workspace names must be globally unique)
- Communication plan for stakeholders
- Rollback procedures

### Phase 2: Core Infrastructure Setup

**2.1 Create Central Organization**
- Establish new organization
- Configure organization settings
- Set up billing

**2.2 Configure VCS Providers**
- Connect GitHub/GitLab/Bitbucket/Azure DevOps
- Configure OAuth applications
- Set up webhooks

**2.3 Private Module Registry**
- Migrate module versions
- Update module sources
- Verify module dependencies

**2.4 Agent Pools**
- Recreate agent pools in central org
- Update agent tokens
- Reconfigure agents

**2.5 Run Tasks**
- Recreate run task integrations
- Update webhook endpoints
- Test run task execution

**2.6 Create Projects**
- Create projects mirroring existing organizations
- Apply naming conventions
- Configure project settings

**2.7 Policies and Policy Sets**
- Migrate Sentinel/OPA policies
- Recreate policy sets
- Assign to appropriate projects

### Phase 3: Team and Access Configuration

**3.1 Create Teams**
- Create teams in central organization
- Mirror existing team structures
- Consider consolidation opportunities

**3.2 Permission Mapping**
- Map old org-level permissions to new project roles
- Assign teams to projects
- Grant appropriate access levels

**Permission Mapping Guide**:
- Organization "Manage Projects" → Project "Admin"
- Organization "Manage Workspaces" → Project "Maintain"
- Organization "Read" → Project "Read"
- Custom permissions require individual evaluation

### Phase 4: Workspace Migration

**4.1 Migration Tool Setup**
Install `tfm` (Terraform Migration) tool:
```bash
# Community-supported migration utility
# Available on GitHub
```

**4.2 Workspace Migration Process**
```bash
# Example tfm command structure
tfm migrate \
  --source-org <old-org> \
  --source-token <old-token> \
  --dest-org <new-org> \
  --dest-project <project-name> \
  --dest-token <new-token> \
  --workspace <workspace-name>
```

**4.3 Migration Scope**
What gets migrated:
- Workspace configuration
- State files
- Variable definitions (non-sensitive)
- Terraform version
- VCS connections
- Notification configurations

What requires manual handling:
- Sensitive variable values
- Run history (cannot migrate)
- Team permissions (reconfigure)

**4.4 Post-Migration Configuration**
- Verify state integrity
- Re-enter sensitive variables
- Configure run triggers
- Update notification destinations
- Test workspace functionality

### Phase 5: Post-Migration

**5.1 Application Updates**
- Update module sources pointing to old registry
- Update remote state references
- Update API endpoints in automation
- Update documentation

**5.2 Validation**
- Run test plans in migrated workspaces
- Verify VCS webhooks trigger correctly
- Test policy enforcement
- Validate run tasks execute properly
- Confirm notifications deliver

**5.3 Decommission Legacy**
- Lock old workspaces (prevent changes)
- Restrict access to legacy organizations
- Archive documentation
- Schedule deletion after grace period

## Important Considerations

### Workspace Naming
**Challenge**: Workspace names must be globally unique within organization.

**Solutions**:
- Use project prefixes: `[project]-[workspace]`
- Implement consistent naming convention early
- Resolve conflicts before migration
- Document naming strategy

### Sensitive Variables
**Limitation**: Sensitive variable values cannot be programmatically exported.

**Process**:
1. Document all sensitive variables per workspace
2. Re-enter values manually after migration
3. Consider using Vault for centralized secrets
4. Verify values before first run

### Run History
**Limitation**: Historical run data cannot migrate.

**Mitigation**:
- Export reports before migration if needed
- Maintain read-only access to old org temporarily
- Archive important run outputs
- Plan for new baseline after migration

### tfm Tool Status
**Important**: The `tfm` tool is community-supported, not officially backed by HashiCorp.

**Recommendations**:
- Test thoroughly in non-production
- Review tool documentation
- Have manual migration fallback plan
- Report issues to community

## Required Resources

### Prerequisites
- Active HCP Terraform or Terraform Enterprise account
- API tokens with organization owner permissions
- `tfm` migration utility installed
- Bash environment
- Network access to Terraform APIs

### Team Access
- Organization owner in both source and destination
- Project admin permissions
- Ability to create teams and assign permissions

## Roles and Responsibilities

### Platform Team
- **Planning**: Create migration roadmap
- **Discovery**: Document current state
- **Communication**: Coordinate with stakeholders
- **Execution**: Perform migration steps
- **Validation**: Verify successful migration
- **Policy Updates**: Update Vault policies if applicable

### Application Teams
- **Code Updates**: Modify module and state references
- **Testing**: Validate workspace functionality
- **Documentation**: Update team documentation
- **Training**: Learn new project structure

## Best Practices

1. **Pilot Migration**: Start with non-critical workspaces
2. **Naming Convention**: Establish clear naming early
3. **Communication**: Keep stakeholders informed
4. **Documentation**: Document every decision and change
5. **Testing**: Validate each phase before proceeding
6. **Backup**: Maintain fallback access to legacy org
7. **Automation**: Script repetitive tasks where possible
8. **Validation**: Verify functionality after each migration batch

## Success Metrics

- All workspaces successfully migrated
- No loss of state or configuration
- Improved team collaboration
- Reduced administrative overhead
- Successful policy enforcement
- Functional VCS integrations
- Positive team feedback

## Common Challenges and Solutions

### Challenge 1: Workspace Name Conflicts
**Solution**: Implement prefixing strategy and resolve conflicts proactively.

### Challenge 2: Complex Permission Structures
**Solution**: Simplify and consolidate where possible; document complex mappings.

### Challenge 3: High Number of Sensitive Variables
**Solution**: Consider Vault integration; batch re-entry process.

### Challenge 4: VCS Webhook Failures
**Solution**: Verify OAuth apps, reconfigure webhooks, test thoroughly.

## Key Takeaways

- Projects reduce operational overhead compared to multiple organizations
- Careful planning prevents migration issues
- Manual sensitive variable handling required
- `tfm` tool accelerates migration but needs testing
- Workspace naming requires upfront consideration
- Projects align with Terraform's future direction
- Migration enables better RBAC and policy management

## Next Steps

1. Review current organization structure
2. Create migration plan and timeline
3. Set up pilot environment
4. Execute pilot migration
5. Document lessons learned
6. Plan full migration rollout
7. Communicate timeline to stakeholders
8. Execute migration in phases
