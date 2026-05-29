# HCP Terraform: Users, Teams & Organizations

**Reference Documentation**
*Last Updated: February 2026*
*Source: HashiCorp HCP Terraform Documentation*

---

## Table of Contents

1. [Organization Overview](#organization-overview)
2. [Organization Structure](#organization-structure)
3. [Team Management](#team-management)
4. [User Roles & Permissions](#user-roles--permissions)
5. [Role-Based Access Control (RBAC)](#role-based-access-control-rbac)
6. [Authentication & Security](#authentication--security)
7. [API Tokens & Access](#api-tokens--access)
8. [Permission Matrices](#permission-matrices)
9. [Setup & Configuration Guides](#setup--configuration-guides)

---

## Organization Overview

### What is an Organization?

An HCP Terraform Organization is a shared workspace where teams collaborate on infrastructure as code. It serves as the top-level container for:
- Workspaces
- Teams
- Users
- Variable sets
- State management
- Policy as Code enforcement

### Organization Types

| Type | Description | Use Case |
|------|-------------|----------|
| **Free Tier** | Single user, basic features | Individual developers, learning |
| **Standard** | Multiple users, team features | Small to medium teams |
| **Plus** | Advanced features, compliance | Enterprise deployments |
| **Business** | Full feature set, dedicated support | Large organizations |

### Key Characteristics

- **Unique Name**: Organization names must be globally unique across HCP Terraform
- **Namespace**: Acts as namespace for workspaces
- **Multi-tenancy**: Supports multiple teams and users
- **Settings Inheritance**: Policies apply organization-wide or per-workspace
- **API-Driven**: Full REST API support for automation

---

## Organization Structure

### Organizational Hierarchy

```
Organization
├── Teams
│   ├── Team Membership
│   └── Team Permissions
├── Workspaces
│   ├── Workspace Teams
│   └── Workspace Access
├── Variable Sets
│   ├── Global Scope
│   └── Workspace Scope
└── Policies
    ├── Sentinel Policy
    ├── Cost Estimation
    └── Run Tasks
```

### Organization Settings

**Name**: Unique identifier for the organization

**Email**: Primary contact email for the organization

**Cost Estimation**: Enable/disable cost estimation for all workspaces

**Agent**: Configure self-hosted execution environments

**Assessments**: Workspace security and governance assessments

**Run Tasks**: External policy enforcement integration

### Organization Limitations

- **Workspace Limit**: Depends on subscription tier
- **Team Limit**: Unlimited teams per organization
- **User Limit**: Determined by subscription
- **Variable Set Limit**: Unlimited
- **Policy Limit**: Unlimited Sentinel policies

---

## Team Management

### Team Basics

A Team is a group of users with shared access permissions within an organization.

### Team Types

#### 1. **General Teams**
- User-created teams
- Custom membership
- Can be assigned to workspaces
- Support role-based permissions

#### 2. **Special Teams**

**Owners Team**
- Automatically created for every organization
- All organization owners are members
- Cannot be deleted or modified
- Has full organization permissions

**API Team**
- Created for API-driven workflows
- Non-user team members
- Used for CI/CD pipelines
- Service account representation

### Team Creation

**Via UI:**
1. Navigate to Organization > Teams
2. Click "New Team"
3. Enter team name and description
4. Add members
5. Assign permissions
6. Save

**Via API:**
```bash
curl --header "Authorization: Bearer $TOKEN" \
  --header "Content-Type: application/vnd.api+json" \
  --request POST \
  https://app.terraform.io/api/v2/organizations/my-org/teams \
  --data @payload.json
```

**Payload Example:**
```json
{
  "data": {
    "type": "teams",
    "attributes": {
      "name": "platform-engineering",
      "description": "Platform engineering team"
    }
  }
}
```

### Team Membership Management

**Adding Members:**
- By email (invitation sent)
- Via SAML/OIDC (automatic provisioning)
- Through organization access

**Membership States:**
- **Active**: User accepted invitation
- **Invited**: Pending invitation acceptance
- **Removed**: Previous member

**Member Limits:**
- No hard limit on team members
- Depends on organization subscription

### Team Permissions

**Team-Level Permissions:**
- Workspace access assignment
- Variable set assignment
- Run task configuration
- Team member management (by team manager)

**Permission Scope:**
- Organization level
- Workspace level
- Policy level

---

## User Roles & Permissions

### Organization-Level Roles

#### 1. **Organization Owner**
- Full administrative control
- Can add/remove users and teams
- Can modify organization settings
- Can manage billing
- Can create/delete workspaces
- Can create API tokens for organization
- **Permissions**: All operations

#### 2. **Organization Manager**
- Team and workspace management
- Cannot modify organization settings
- Cannot manage billing
- Can create workspaces
- Can invite users
- **Permissions**: Most management operations

#### 3. **Organization Member**
- Basic access to organization
- Can view organization workspaces
- Limited to assigned team permissions
- Cannot create workspaces
- Cannot invite users
- **Permissions**: Assigned workspace access only

### Workspace-Level Roles

#### 1. **Admin**
- Full workspace control
- Can configure settings
- Can lock/unlock state
- Can delete workspace
- Can manage variables
- Can apply/cancel runs
- **Permissions**: All workspace operations

#### 2. **Write**
- Can create and apply runs
- Can queue plans
- Can approve runs (if required)
- Cannot modify workspace settings
- **Permissions**: Apply and plan operations

#### 3. **Read**
- View-only access
- Can see runs and state
- Cannot create runs
- Cannot modify resources
- **Permissions**: Read-only operations

#### 4. **Plan**
- Create and view plans
- Cannot apply runs
- Cannot modify state
- **Permissions**: Plan operations only

### Team-Level Roles

#### 1. **Team Manager**
- Can add/remove team members
- Can assign team to workspaces
- Inherits team permissions
- Cannot delete team

#### 2. **Team Member**
- Standard team member
- Inherits team permissions
- Cannot manage team membership

---

## Role-Based Access Control (RBAC)

### RBAC Principles

**Principle of Least Privilege**: Users receive minimum necessary permissions

**Hierarchical Inheritance**: Permissions flow downward from organization to workspace

**Explicit Assignment**: Permissions must be explicitly granted

### RBAC Model

```
Organization Level
├── Owner Role (Full Access)
├── Manager Role (Management Access)
└── Member Role (Limited Access)
    │
    └── Team Assignment
        └── Workspace Level
            ├── Admin (Full Control)
            ├── Write (Apply Access)
            ├── Read (View Access)
            └── Plan (Plan Only)
```

### Permission Hierarchy

```
Owner → Full organization and workspace access
Manager → Workspace and team management
Member → Only assigned workspace access
```

### Default Permissions by Role

| Operation | Owner | Manager | Member |
|-----------|-------|---------|--------|
| Create workspace | ✓ | ✓ | ✗ |
| Delete workspace | ✓ | ✗ | ✗ |
| Manage teams | ✓ | ✓ | ✗ |
| Add organization members | ✓ | ✓ | ✗ |
| View organization settings | ✓ | ✓ | ✗ |
| Modify billing | ✓ | ✗ | ✗ |
| Create runs | ✓ | ✓ | (Team-dependent) |
| Apply runs | ✓ | ✓ | (Team-dependent) |
| Destroy resources | ✓ | ✓ | (Team-dependent) |

---

## Authentication & Security

### SSO (Single Sign-On)

#### Supported Providers

1. **SAML 2.0**
   - Enterprise standard
   - Supports most identity providers
   - Attribute mapping capability
   - JIT (Just-In-Time) provisioning

2. **OpenID Connect (OIDC)**
   - Newer protocol
   - Supports Okta, Azure AD, Keycloak, etc.
   - Automatic user provisioning
   - Token-based authentication

3. **SCIM 2.0**
   - System for Cross-domain Identity Management
   - Automated user/group provisioning
   - Automatic group sync
   - Deprovisioning support

#### SSO Configuration Steps

**SAML 2.0 Setup:**

1. Access Organization > Settings > Single Sign-On
2. Select SAML 2.0
3. Enter Identity Provider metadata URL or XML
4. Configure attribute mappings:
   - Email attribute
   - Name attributes
   - Group attributes (optional)
5. Configure Assertion Consumer Service (ACS) URL
6. Save and test configuration

**OIDC Setup:**

1. Access Organization > Settings > Single Sign-On
2. Select OpenID Connect
3. Enter provider configuration:
   - Client ID
   - Client Secret
   - Discovery URL
   - Scopes
4. Configure claim mappings
5. Save and test

#### SAML Configuration Attributes

| Attribute | Purpose | Required | Example |
|-----------|---------|----------|---------|
| NameID | User identifier | Yes | user@example.com |
| Email | User email | Yes | user@example.com |
| FirstName | User first name | No | John |
| LastName | User last name | No | Doe |
| Groups | Team membership | No | platform-team |

#### Team Provisioning via SSO

**SAML Groups to Teams:**
- Map SAML groups to HCP Terraform teams
- Automatic team membership sync
- Updates on each SSO login

**Configuration:**
```xml
<saml:Attribute Name="groups" NameFormat="urn:oasis:names:tc:SAML:2.0:attrname-format:unspecified">
  <saml:AttributeValue>platform-engineering</saml:AttributeValue>
  <saml:AttributeValue>security-team</saml:AttributeValue>
</saml:Attribute>
```

### Two-Factor Authentication (2FA)

#### 2FA Methods Supported

| Method | Type | Recovery | Setup Time |
|--------|------|----------|-----------|
| **TOTP** | Time-based | Recovery codes | 2 minutes |
| **SMS** | SMS code | Recovery codes | 1 minute |
| **Okta Verify** | App-based | Recovery codes | 2 minutes |
| **Security Key** | Hardware FIDO2 | Backup keys | 5 minutes |

#### Enabling 2FA for User Account

**Personal 2FA:**
1. User account > Settings > Two-Factor Authentication
2. Select 2FA method
3. Complete setup process
4. Save recovery codes
5. Enable/disable enforcement

**Organization 2FA Requirement:**
1. Organization > Settings > Require two-factor authentication
2. Select enforcement level:
   - All members
   - Only owners
   - Specific teams
3. Set grace period for compliance
4. Enable requirement

#### 2FA Recovery Process

**Recovery Codes:**
- Generated during 2FA setup
- One-time use
- Should be stored securely
- Can download multiple sets

**Account Recovery:**
- Contact organization owner
- Verify identity
- Reset 2FA settings
- Re-enable 2FA

#### TOTP Configuration

**Setup Steps:**
1. Access User Settings > Two-Factor Authentication
2. Select TOTP/Authenticator App
3. Scan QR code or enter secret key
4. Verify with 6-digit code
5. Save and download recovery codes

**Compatible Apps:**
- Google Authenticator
- Microsoft Authenticator
- Authy
- 1Password
- LastPass Authenticator

---

## API Tokens & Access

### Token Types

#### 1. **User API Tokens**
- Personal user tokens
- Tied to user account
- Inherit user permissions
- Revocable at any time

#### 2. **Organization API Tokens**
- Organization-level tokens
- Tied to organization
- Owned by creator
- Survive user deletion

#### 3. **Team API Tokens**
- Team-level tokens
- Inherit team permissions
- Managed by team
- Auto-revoked if user removed

### API Token Creation

**User Token via UI:**
1. User account > User settings > Tokens
2. Click "Create an API token"
3. Enter description
4. Select TTL (Time To Live)
5. Copy token immediately (never displayed again)
6. Save

**Organization Token via API:**
```bash
curl --header "Authorization: Bearer $MGMT_TOKEN" \
  --header "Content-Type: application/vnd.api+json" \
  --request POST \
  https://app.terraform.io/api/v2/organizations/my-org/authentication-tokens \
  --data @payload.json
```

**Payload:**
```json
{
  "data": {
    "type": "authentication-tokens",
    "attributes": {
      "description": "CI/CD Pipeline Token",
      "ttl": 8760
    }
  }
}
```

### Token Permissions & Scope

**Token Inheritance:**
- Inherits creator's permissions
- Cannot exceed creator's access level
- Respects team assignments
- Subject to organization policies

**Token Scopes:**
- API: Full API access
- State: Terraform state read/write
- Runs: Run management
- Workspaces: Workspace operations
- Variables: Variable management

### Token Security Best Practices

**Generation:**
- Use strong randomization
- Short TTL for sensitive operations
- Different tokens per service
- Regular rotation (quarterly minimum)

**Storage:**
- Never commit to version control
- Use secrets management systems
- Encrypt in transit (always use HTTPS)
- Restrict access in environment

**Rotation:**
- Create new token
- Update consuming services
- Revoke old token
- Monitor for orphaned tokens

**Monitoring:**
- Track token creation/revocation
- Log API calls using tokens
- Audit token usage patterns
- Alert on unusual activity

### Token Revocation

**Manual Revocation:**
1. User settings or organization settings > Tokens
2. Find token in list
3. Click "Revoke"
4. Confirm revocation
5. Immediately stops API access

**Automatic Expiration:**
- Set TTL during creation
- Auto-expires after TTL
- No manual action required
- Warning emails before expiration

---

## Permission Matrices

### Complete Permission Matrix by Role

#### Organization-Level Operations

| Operation | Owner | Manager | Member |
|-----------|-------|---------|--------|
| **Organization Settings** | | | |
| View settings | ✓ | ✓ | ✗ |
| Modify settings | ✓ | ✗ | ✗ |
| Enable cost estimation | ✓ | ✗ | ✗ |
| Manage SSO/OIDC | ✓ | ✗ | ✗ |
| Configure 2FA | ✓ | ✓ | ✗ |
| **Team Management** | | | |
| View all teams | ✓ | ✓ | ✓ |
| Create team | ✓ | ✓ | ✗ |
| Delete team | ✓ | ✗ | ✗ |
| Add team members | ✓ | ✓* | ✓** |
| Remove team members | ✓ | ✓* | ✓** |
| Manage team permissions | ✓ | ✓* | ✓** |
| **User Management** | | | |
| Add users/invite | ✓ | ✓ | ✗ |
| Remove users | ✓ | ✓ | ✗ |
| Change user role | ✓ | ✗ | ✗ |
| View all members | ✓ | ✓ | ✓ |
| **Workspace Management** | | | |
| Create workspace | ✓ | ✓ | ✗ |
| Delete workspace | ✓ | ✗ | ✗ |
| List workspaces | ✓ | ✓ | ✓ |
| Assign teams to workspace | ✓ | ✓ | ✗ |
| **API Tokens** | | | |
| Create API token | ✓ | ✓ | ✓ |
| View own tokens | ✓ | ✓ | ✓ |
| View all tokens | ✓ | ✓ | ✗ |
| Revoke token | ✓ | ✓* | ✓*** |
| **Billing** | | | |
| View billing | ✓ | ✗ | ✗ |
| Modify billing | ✓ | ✗ | ✗ |
| Export usage | ✓ | ✗ | ✗ |

*Manager can manage teams they created or have explicit permissions for
**Team manager can manage their own team membership
***User can revoke their own tokens only

#### Workspace-Level Operations

| Operation | Admin | Write | Plan | Read |
|-----------|-------|-------|------|------|
| **Workspace Settings** | | | | |
| View settings | ✓ | ✓ | ✓ | ✓ |
| Modify settings | ✓ | ✗ | ✗ | ✗ |
| Lock/unlock workspace | ✓ | ✗ | ✗ | ✗ |
| Delete workspace | ✓ | ✗ | ✗ | ✗ |
| **Run Management** | | | | |
| Create run | ✓ | ✓ | ✓ | ✗ |
| Queue plan | ✓ | ✓ | ✓ | ✗ |
| Apply run | ✓ | ✓ | ✗ | ✗ |
| Cancel run | ✓ | ✓ | ✓ | ✗ |
| Discard run | ✓ | ✓ | ✓ | ✗ |
| Force approve | ✓ | ✗ | ✗ | ✗ |
| **State Management** | | | | |
| View state | ✓ | ✓ | ✓ | ✓ |
| Modify state | ✓ | ✓ | ✗ | ✗ |
| Roll back state | ✓ | ✗ | ✗ | ✗ |
| **Variable Management** | | | | |
| View variables | ✓ | ✓ | ✓ | ✓ |
| Create variables | ✓ | ✓ | ✗ | ✗ |
| Modify variables | ✓ | ✓ | ✗ | ✗ |
| Delete variables | ✓ | ✓ | ✗ | ✗ |
| **VCS Integration** | | | | |
| Configure VCS | ✓ | ✗ | ✗ | ✗ |
| Disconnect repo | ✓ | ✗ | ✗ | ✗ |
| **Policy** | | | | |
| Override policy | ✓ | ✗ | ✗ | ✗ |
| View policy failures | ✓ | ✓ | ✓ | ✓ |

---

## Setup & Configuration Guides

### Initial Organization Setup

#### Step 1: Create Organization

1. Log in to HCP Terraform
2. Click "Create organization"
3. Enter organization name (globally unique)
4. Accept terms of service
5. Click "Create organization"
6. You are automatically added as owner

#### Step 2: Configure Organization Settings

1. Navigate to Organization > Settings
2. Set organization email
3. Enable cost estimation (optional)
4. Configure agent for self-hosted runs (if needed)
5. Save changes

#### Step 3: Set Up Teams

**Create Platform Team:**
1. Go to Teams
2. Click "New Team"
3. Name: "Platform Engineering"
4. Add core team members
5. Assign permissions

**Create Development Team:**
1. Create new team
2. Name: "Development"
3. Add developers
4. Assign write permissions
5. Limit to dev workspaces

**Create Security Team:**
1. Create new team
2. Name: "Security"
3. Add security engineers
4. Assign read + policy override (admin only)

#### Step 4: Configure SSO (Enterprise)

**For SAML 2.0:**

1. Go to Organization > Settings > Single Sign-On
2. Select "SAML 2.0"
3. Enter Identity Provider metadata:
   - XML metadata URL or
   - Copy/paste XML directly
4. Configure name ID format (typically email)
5. Map attributes:
   ```
   Email: http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress
   FirstName: http://schemas.xmlsoap.org/ws/2005/05/identity/claims/givenname
   LastName: http://schemas.xmlsoap.org/ws/2005/05/identity/claims/surname
   Groups: http://schemas.xmlsoap.org/ws/2005/05/identity/claims/groups
   ```
6. Configure group to team mapping
7. Download HCP Terraform metadata
8. Upload to identity provider
9. Test login with SSO user
10. Enable SAML requirement

**For OIDC:**

1. Go to Organization > Settings > Single Sign-On
2. Select "OpenID Connect"
3. Enter provider details:
   - Discovery URL
   - Client ID
   - Client Secret
4. Configure scopes: `openid profile email`
5. Map claims to attributes
6. Save configuration
7. Test with OIDC user
8. Enable OIDC requirement

#### Step 5: Enable 2FA

**Organization-wide 2FA:**

1. Go to Organization > Settings > Two-Factor Authentication
2. Check "Require two-factor authentication for all organization members"
3. Set grace period (e.g., 7 days)
4. Save policy
5. Notify users to enable 2FA

**User 2FA Setup:**

1. User account > Settings > Two-Factor Authentication
2. Click "Enable 2-Factor Authentication"
3. Select method:
   - Authenticator App (TOTP)
   - SMS
   - Security Key
4. Complete setup
5. Download recovery codes
6. Save recovery codes securely
7. Test 2FA login

#### Step 6: Configure API Token Access

**Create Organization API Token:**

1. Go to Organization > Settings > API Tokens
2. Click "Create an API token"
3. Enter description: "Terraform CLI"
4. Set TTL: 8760 (1 year)
5. Copy token immediately
6. Store securely (vault, secrets manager)

**For CI/CD Pipelines:**

1. Create team API token or organization token
2. Store in CI/CD secrets manager
3. Configure token rotation policy
4. Document token lifecycle

### User Onboarding Process

#### New Organization Member

1. **Admin Invites User:**
   - Go to Members
   - Click "Invite member"
   - Enter email
   - Select organization role
   - Send invitation

2. **User Accepts Invitation:**
   - Receive email with invitation link
   - Click link
   - Create or link existing account
   - Accept organization membership

3. **Admin Assigns to Teams:**
   - Go to Teams
   - Select team
   - Click "Add member"
   - Select user
   - Confirm role within team

4. **User Completes Setup:**
   - Enable 2FA
   - Create personal API token (if needed)
   - Access assigned workspaces

#### New Team Member

1. **Team Manager Adds Member:**
   - Go to Team > Members
   - Click "Add member"
   - Search and select user
   - Confirm role
   - Save

2. **User Gains Team Permissions:**
   - Inherits team workspace access
   - Can use team API tokens
   - Subject to team permissions

### Migration from Local State

#### Step 1: Prepare Organization
- Create organization
- Set up teams
- Configure workspaces
- Create API token

#### Step 2: Migrate Workspaces
```bash
# Configure Terraform backend
terraform {
  cloud {
    organization = "my-org"

    workspaces {
      name = "my-workspace"
    }
  }
}

# Migrate
terraform login
terraform init
# Terraform will prompt to migrate local state
```

#### Step 3: Verify Migration
```bash
terraform state list
terraform plan  # Should show no changes
terraform apply  # Verify no changes
```

### Disaster Recovery Setup

#### Team Member Recovery
1. Identify team manager
2. Access team settings
3. Add recovery member to team
4. Verify recovery member has permissions
5. Document process

#### API Token Rotation
1. Create new token
2. Update all consuming services
3. Wait for grace period
4. Revoke old token
5. Monitor for failures

#### Organization Recovery
- Ensure multiple owners exist
- Document owner onboarding
- Maintain backup access methods
- Test recovery procedures quarterly

---

## Best Practices

### Access Control

1. **Principle of Least Privilege**
   - Grant minimum necessary permissions
   - Regular permission audits
   - Remove unused access

2. **Use Teams Effectively**
   - Group users by function (platform, security, dev)
   - Team-based workspace access
   - Centralized permission management

3. **Role Assignment**
   - Separate org admins from team members
   - Use Read role for viewers
   - Plan role for plan-only access

### Security

1. **Authentication**
   - Enable SSO/OIDC for enterprises
   - Enforce 2FA organization-wide
   - Regular security audits

2. **Token Management**
   - Short TTLs for sensitive operations
   - Rotate quarterly minimum
   - Monitor token usage

3. **Audit Trail**
   - Enable audit logging
   - Review access changes regularly
   - Monitor API token usage

### Operational Excellence

1. **Documentation**
   - Document team structure
   - Maintain role matrix
   - Document SSO configuration

2. **Automation**
   - Use Terraform Cloud API for IaC
   - Automate user provisioning
   - Document automation code

3. **Compliance**
   - Regular access reviews
   - Policy enforcement
   - Audit log retention

---

## Troubleshooting

### Common Issues

**SSO Login Failures**
- Verify metadata configuration
- Check claim mappings
- Test IdP configuration
- Review HCP Terraform audit logs

**2FA Recovery**
- Contact organization owner
- Verify identity
- Use recovery codes if available
- Reset 2FA settings

**API Token Issues**
- Verify token hasn't expired
- Check user permissions
- Confirm organization assignment
- Test with curl/API

**Team Permission Issues**
- Verify team assignment
- Check workspace team access
- Confirm role assignment
- Review permission matrices

---

## Additional Resources

- [HCP Terraform Official Documentation](https://developer.hashicorp.com/terraform/cloud)
- [Terraform Cloud API Reference](https://developer.hashicorp.com/terraform/cloud-docs/api-docs)
- [SAML Configuration Guide](https://developer.hashicorp.com/terraform/cloud-docs/users-teams-organizations/single-sign-on)
- [Team Management Documentation](https://developer.hashicorp.com/terraform/cloud-docs/users-teams-organizations/teams)
- [Security Best Practices](https://www.hashicorp.com/blog/terraform-cloud-security)

---

**Document Version**: 1.0
**Last Reviewed**: February 2026
**Maintained By**: DevOps Team
