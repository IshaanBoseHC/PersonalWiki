# HCP Terraform VCS Integration

**Last Updated:** February 2026
**Source:** HashiCorp Official Documentation

## Table of Contents
1. [Overview](#overview)
2. [Supported VCS Providers](#supported-vcs-providers)
3. [Core Concepts](#core-concepts)
4. [GitHub Setup](#github-setup)
5. [GitHub App Setup](#github-app-setup)
6. [OAuth Configuration](#oauth-configuration)
7. [Webhooks](#webhooks)
8. [SSH Keys and Submodules](#ssh-keys-and-submodules)
9. [Branch Strategies](#branch-strategies)
10. [Multi-Provider Support](#multi-provider-support)
11. [Troubleshooting](#troubleshooting)

---

## Overview

HCP Terraform integrates with Version Control Systems (VCS) to enable automatic Terraform runs when infrastructure code changes are committed. When workspaces or Stacks link to a repository, HCP Terraform automatically initiates Terraform runs when changes are committed to the specified branch, and pull requests trigger speculative plans to preview infrastructure changes before merging.

### Key Benefits

- **Automated Runs**: Code changes trigger automatic Terraform runs
- **Speculative Plans**: Pull requests generate plan previews for code review
- **Webhook Monitoring**: Real-time repository activity tracking
- **OAuth Integration**: Secure, standard authentication mechanism
- **SSH Support**: Access to private repositories and submodules

---

## Supported VCS Providers

HCP Terraform supports 11 VCS platforms across multiple editions:

### Cloud Platforms (IPv4 and IPv6 Support)

1. **GitHub.com (GitHub App)** - HCP Terraform Only
   - Preconfigured HashiCorp GitHub App
   - No organization-level OAuth configuration required
   - Per-user authorization

2. **GitHub.com (OAuth)** - HCP Terraform & TFE
   - Custom OAuth application
   - Organization-level OAuth configuration
   - Fine-grained access control

3. **GitHub Enterprise** - HCP Terraform & TFE
   - On-premises GitHub installation
   - SSH key or OAuth support

4. **GitLab.com** - HCP Terraform & TFE
   - SaaS GitLab platform

5. **GitLab EE and CE** - HCP Terraform & TFE
   - Self-hosted GitLab Enterprise Edition and Community Edition

6. **Bitbucket Cloud** - HCP Terraform & TFE
   - SaaS Bitbucket platform

7. **Bitbucket Data Center** - HCP Terraform & TFE
   - On-premises Bitbucket installation
   - SSH keys required

8. **Azure DevOps Services (OAuth)** - HCP Terraform & TFE
   - Azure cloud-based DevOps

9. **Azure DevOps Services (PAT)** - HCP Terraform & TFE
   - Personal Access Token authentication

10. **Azure DevOps Server** - HCP Terraform & TFE
    - On-premises Azure DevOps
    - SSH keys required

---

## Core Concepts

### How HCP Terraform Uses VCS Access

When you connect a VCS provider to HCP Terraform, the platform gains access to:
- Repository contents (infrastructure code)
- Commit history and branch information
- Pull request metadata
- Repository events via webhooks

This access enables:
- Automated repository cloning during Terraform runs
- Speculative plan generation for pull requests
- Automatic run triggering on branch updates
- Workspace VCS settings management

### VCS Events and Monitoring

HCP Terraform monitors VCS events through webhooks:
- **Commit Events**: Trigger runs for linked workspaces/Stacks
- **Pull Request Events**: Generate speculative plans displayed on PR pages
- **Event Visibility**: Organizations can view and track VCS events in HCP Terraform

### Scope Management

Organizations can configure multiple VCS connections simultaneously and scope access by:
- Project boundaries
- Repository selection
- Organization-level permissions
- Individual team access levels

---

## GitHub Setup

### GitHub.com OAuth (Custom Application)

This method uses a custom OAuth application registered on GitHub and requires organization-level configuration.

#### Prerequisites

- GitHub organization or personal account with administrative access
- HCP Terraform organization with admin permissions
- A dedicated GitHub service account (recommended for production)

#### Step 1: Initiate Connection in HCP Terraform

1. Sign into HCP Terraform
2. Navigate to your organization settings
3. Go to **Settings** → **Providers**
4. Click **Add a VCS provider**
5. Select **GitHub**, then choose **GitHub.com (Custom)**
6. Leave this page open; you'll need the callback URL in subsequent steps

#### Step 2: Create OAuth Application on GitHub

**Option A: Automated Setup (Recommended)**
- Click the link provided on HCP Terraform page to pre-fill GitHub OAuth settings

**Option B: Manual Registration**

1. Log into GitHub as the account HCP Terraform should use
   - **Important**: Use a dedicated service account with admin access to repositories
   - This account must have administrative permissions for shared repositories where webhooks need creation

2. Navigate to GitHub Settings:
   - Click profile icon → **Settings**
   - Go to **Developer settings** → **OAuth Apps**
   - Click **New OAuth App**

3. Fill in the OAuth App form:
   - **Application Name**: `HCP Terraform (your organization name)`
   - **Homepage URL**: `https://app.terraform.io`
   - **Authorization Callback URL**: Paste the value from HCP Terraform page
   - **Application Description**: (optional) `HCP Terraform VCS Integration for Organization`

4. Click **Register application**

5. Generate credentials:
   - Note the **Client ID** (displayed on app page)
   - Click **Generate a new client secret**
   - Store the **Client Secret** securely (only displayed once)

#### Step 3: Configure Provider in HCP Terraform

1. Return to HCP Terraform VCS provider page
2. Enter **Client ID** from GitHub OAuth app
3. Enter **Client Secret** from GitHub OAuth app
4. Click **Connect and continue**
5. Browser redirects to GitHub authorization page
6. Review and approve permissions
7. Authorize HCP Terraform access
8. If OAuth access restrictions exist on your organization:
   - Click **Request** for relevant organizations
   - GitHub admins must approve via email

#### Step 4: Configure Advanced Settings (Optional)

**Scope Configuration:**
- **Scope**: Select repositories the connection can access
  - All repositories (default)
  - Specific projects/organizations
  - Limit access for security

**SSH Keypair** (Optional):
- Only needed if repositories use SSH submodules
- SSH key must have empty passphrase
- Never use personal SSH keys; create dedicated service keys

#### Step 5: Verify Connection

After setup completes:
- Provider appears in organization's VCS settings
- You can now connect workspaces to repositories
- Webhooks automatically created when workspace connects to repository

#### Important Security Considerations

- GitHub account used must have admin access to repositories
- Store Client Secret securely (never commit to repositories)
- Use dedicated service accounts for production
- SSH keys must have empty passphrases
- Regularly audit connected repositories and permissions

---

## GitHub App Setup

### GitHub App (Preconfigured by HashiCorp)

This method uses HashiCorp's preconfigured GitHub App, requiring no organization-level OAuth setup.

**Availability**: HCP Terraform only (not available on Terraform Enterprise)

#### Benefits

- **Zero Configuration**: No OAuth app setup required
- **Per-User Authorization**: Individual users grant access
- **Simplified Onboarding**: Ideal for new users and distributed teams
- **Flexible Access**: Different team members see different available repositories based on GitHub access

#### Authorization Process

1. **First-Time Setup**:
   - User selects GitHub on "Connect to a version control provider" screen
   - Authorization popup appears
   - User authorizes HCP Terraform with GitHub account

2. **App Installation**:
   - Each GitHub organization or personal account must install Terraform Cloud app
   - Can install globally or for specific repositories
   - Grants HCP Terraform permission to access repository contents and events

#### Managing App Permissions

**Via GitHub Interface:**
1. GitHub Settings → **Applications** → **Installed GitHub Apps**
2. Select **Configure** for Terraform Cloud
3. Adjust which repositories the app can access

**Via HCP Terraform:**
1. When creating new workspaces or Stacks
2. Select "Add another organization"
3. Adjust app access scope

#### Access Model

- User authentication: Individual GitHub credentials
- Access permissions: Based on user's GitHub organization memberships
- Visibility: Different team members see different available repositories
- Fine-grained: Control through GitHub's standard permission system

---

## OAuth Configuration

### OAuth Workflow for HCP Terraform

OAuth configuration in HCP Terraform differs from standard OAuth user flows because each organization operates as a separate OAuth application.

#### Registration and Authentication Flow

1. **Organization Registration**: Each HCP Terraform organization registers as an OAuth application with the VCS provider
2. **Credentials Exchange**: Organization obtains Client ID and Client Secret
3. **Callback Setup**: HCP Terraform provides callback URL to VCS provider
4. **Authorization**: Organization admins authorize OAuth scope
5. **Token Exchange**: HCP Terraform exchanges authorization code for access token
6. **Repository Access**: Platform uses token to access repository resources

#### Token Management

- **Token Storage**: HCP Terraform securely stores access tokens
- **Token Refresh**: Platform automatically refreshes expiring tokens
- **Token Revocation**: Can be revoked through VCS provider settings
- **Scope Limitations**: Tokens limited to permissions defined in OAuth app registration

### Skip OAuth with API Authentication

Alternative to OAuth configuration:
- Skip OAuth setup
- Authenticate using personal access token
- Configure via HCP Terraform API
- Suitable for CI/CD integration and automation

---

## Webhooks

### How Webhooks Work

HCP Terraform uses webhooks to monitor repository activity in real-time:

**Commit Webhooks:**
- Triggered when code is pushed to monitored branch
- Automatically initiates Terraform run in connected workspace
- Provides infrastructure preview before merge

**Pull Request Webhooks:**
- Triggered when PR is opened or updated
- Generates speculative plan
- Displays plan preview on PR page for code review
- Enables informed review before merge

### Webhook Automatic Management

- Webhooks automatically created when workspace connects to repository
- Require GitHub account with repository admin access
- Automatically managed by HCP Terraform (no manual configuration)
- If deleted, automatically recreated on next run trigger

### Webhook Events

**Monitored Events:**
- Push to tracked branch
- Pull request creation and updates
- Repository settings changes (for TFE)

**Webhook Payload:**
- Commit SHA and message
- Branch information
- Author details
- Repository metadata

### Webhook Troubleshooting

**Webhook Not Triggering:**
- Verify repository connected to correct workspace
- Confirm branch name matches workspace VCS branch setting
- Check GitHub account has repository admin access
- Verify webhook still exists in GitHub repository settings
- Check HCP Terraform organization has valid VCS connection

**VCS Event Monitoring:**
- Organizations can view VCS events in HCP Terraform UI
- Events show webhook delivery status
- Logs help diagnose connectivity issues

---

## SSH Keys and Submodules

### When SSH Keys Are Required

**Most VCS Providers**: Use OAuth tokens exclusively (GitHub, GitLab, Bitbucket Cloud)

**SSH Key Requirements:**
- **Azure DevOps Server**: SSH keys required for repository access
- **Bitbucket Data Center**: SSH keys required for repository access
- **Optional for Others**: SSH support for cloning Git submodules from private repositories

### SSH Key Configuration

**Key Generation:**
1. Generate SSH key pair with empty passphrase
2. Never use personal SSH keys; create dedicated service keys
3. Store private key securely in HCP Terraform

**HCP Terraform SSH Key Setup:**
1. Go to organization settings
2. Navigate to VCS provider settings
3. Configure SSH key for provider
4. Add public key to VCS provider user account

**Git Submodule Access:**
- Optional feature for most providers
- Enables cloning private repository submodules
- Requires SSH key with access to submodule repositories
- Configure in workspace VCS settings

### SSH Key Security

- **Passphrase**: Must be empty for automation
- **Access Control**: Limited to necessary repositories only
- **Rotation**: Periodically rotate keys for security
- **Audit**: Track which systems have key access

---

## Branch Strategies

### Branch Triggering

**Default Behavior:**
- Workspaces connect to specific branch (typically `main` or `master`)
- Commits to tracked branch trigger automatic runs
- Other branches do not trigger runs (no run queuing)

**Pull Request Behavior:**
- PRs against tracked branch trigger speculative plans
- Plans visible on PR page for review
- Merging PR triggers actual run on main branch

### Branch Configuration

**Workspace VCS Settings:**
- Select branch when connecting workspace to repository
- Can update branch after initial connection
- Branch change only affects new runs (existing runs unaffected)

**Multiple Branches:**
- Create separate workspaces for different branches
- Each workspace can run independently
- Useful for development, staging, production environments

### PR Speculative Plans

**Purpose:**
- Preview infrastructure changes before merge
- Enable informed code review
- Prevent breaking changes in production

**Workflow:**
1. Developer creates pull request
2. Webhook triggers speculative plan in linked workspace
3. Plan outputs appear on PR page
4. Team reviews plan and code
5. Upon approval, PR merged to main branch
6. Merge triggers actual Terraform run

---

## Multi-Provider Support

### Multiple VCS Connections

**Organizations can configure:**
- Multiple VCS provider types simultaneously
- Multiple instances of same provider
- Different OAuth apps for different access scopes
- Separate connections for different projects

### Scoping by Project

**Project-Level Access Control:**
- Link VCS providers to specific projects
- Control which projects can use specific repositories
- Implement least-privilege access
- Isolate workspaces by project and VCS access

**Workspace Configuration:**
- Each workspace connects to single VCS repository branch
- Multiple workspaces can connect to same repository
- Different workspaces can use different VCS providers

### Use Cases for Multiple Providers

1. **Team Isolation**: Different teams use different GitHub organizations
2. **Security Boundaries**: Separate VCS access for different environments
3. **Provider Migration**: Maintain connection during VCS provider transition
4. **Contractor Access**: Limited OAuth app for external contributors

---

## Troubleshooting

### Common VCS Connection Issues

#### Connection Establishment Issues

**Problem**: OAuth application not connecting
- **Solution**: Verify Client ID and Client Secret are correct
- **Solution**: Check GitHub OAuth app still exists and hasn't been deleted
- **Solution**: Confirm callback URL matches exactly (check for trailing slashes)

**Problem**: "Unauthorized" or permission denied errors
- **Solution**: Verify GitHub account has repository admin access
- **Solution**: Check OAuth app permissions include required scopes
- **Solution**: Confirm organization hasn't restricted OAuth access

**Problem**: Webhook creation fails
- **Solution**: Ensure GitHub account has admin access to repository
- **Solution**: Verify repository isn't archived (archived repos can't receive webhooks)
- **Solution**: Check organization webhook limits haven't been exceeded

#### Webhook and Run Issues

**Problem**: Commits don't trigger runs
- **Solution**: Verify workspace VCS branch matches commit branch
- **Solution**: Check webhook exists in GitHub repository settings
- **Solution**: Confirm VCS connection still active in HCP Terraform
- **Solution**: Verify HCP Terraform can access repository (check VCS events for errors)

**Problem**: Pull request plans not appearing
- **Solution**: PR must target workspace's configured branch
- **Solution**: Verify workspace has "auto-apply" or "manual" run mode configured
- **Solution**: Check PR hasn't been marked as draft (drafts don't trigger plans)

**Problem**: SSH key errors with submodules
- **Solution**: Verify SSH key has access to submodule repositories
- **Solution**: Check SSH key passphrase is empty
- **Solution**: Confirm SSH key is valid and not expired

#### Authentication Failures

**Problem**: "Authentication failed" when pulling code
- **Solution**: Regenerate GitHub OAuth app credentials if compromised
- **Solution**: Verify token hasn't been revoked in GitHub
- **Solution**: Check VCS provider credentials still valid in HCP Terraform settings

**Problem**: "Access denied" to private repositories
- **Solution**: Verify OAuth app has been installed on target GitHub organization
- **Solution**: Check repository isn't restricted to specific collaborators
- **Solution**: Confirm GitHub account used has sufficient permissions

### Debugging VCS Events

**Access VCS Event Logs:**
1. HCP Terraform organization settings
2. Navigate to VCS events section
3. View recent webhook deliveries and status
4. Check delivery payloads and error messages

**Check GitHub Webhook Logs:**
1. Repository settings → **Webhooks**
2. Select Terraform Cloud webhook
3. View recent deliveries
4. Check response codes and payloads

**Common Event Failures:**
- **401 Unauthorized**: HCP Terraform credentials expired
- **403 Forbidden**: Missing repository permissions
- **404 Not Found**: Repository deleted or moved
- **500 Server Error**: Temporary HCP Terraform service issue

### Best Practices for Troubleshooting

1. **Verify Basics First**:
   - Check VCS provider connection exists in HCP Terraform
   - Confirm workspace has VCS connection configured
   - Verify repository branch matches workspace configuration

2. **Review VCS Events**:
   - Check HCP Terraform VCS event logs
   - Review GitHub webhook delivery logs
   - Match timestamps to identify failure point

3. **Test Connectivity**:
   - Manually trigger run to test VCS access
   - Create test PR to verify speculative plans
   - Verify SSH keys with SSH command if applicable

4. **Check Permissions**:
   - Confirm GitHub account has required admin access
   - Verify OAuth app has correct permissions
   - Check organization webhook restrictions

5. **Monitor Security Events**:
   - Review GitHub OAuth app access logs
   - Check for suspicious webhook activity
   - Audit VCS provider access regularly

---

## Best Practices

### Security Best Practices

1. **Use Dedicated Accounts**: Create service accounts for VCS integration
2. **Limit Permissions**: Configure OAuth scopes for minimum necessary access
3. **Rotate Credentials**: Regularly update Client Secrets and SSH keys
4. **Audit Access**: Monitor VCS provider connections and webhook activity
5. **Secure Secrets**: Never commit Client Secrets or SSH keys to repositories

### Operational Best Practices

1. **Branch Strategy**: Use clear branch naming for production environments
2. **PR Workflow**: Leverage speculative plans for informed code review
3. **Multiple Workspaces**: Separate workspaces for different branches/environments
4. **Testing**: Thoroughly test VCS connection in non-production first
5. **Documentation**: Document your organization's VCS integration setup

### Disaster Recovery

1. **Backup Credentials**: Store OAuth credentials securely (password manager)
2. **Alternative Access**: Configure API tokens as backup authentication method
3. **Webhook Recovery**: Reconnect workspace to recreate webhooks if needed
4. **Access Rotation**: Update credentials when team members leave

---

## References

- [Official HCP Terraform VCS Documentation](https://developer.hashicorp.com/terraform/cloud-docs/vcs)
- [GitHub OAuth Integration Guide](https://developer.hashicorp.com/terraform/cloud-docs/vcs/github)
- [GitHub App Setup](https://developer.hashicorp.com/terraform/cloud-docs/vcs/github-app)
- [HCP Terraform API Documentation](https://developer.hashicorp.com/terraform/cloud-docs/api-docs)
- [Terraform Cloud - VCS Events](https://developer.hashicorp.com/terraform/cloud-docs/vcs)

---

**Document Version**: 1.0
**Last Updated**: February 2026
**Status**: Current
