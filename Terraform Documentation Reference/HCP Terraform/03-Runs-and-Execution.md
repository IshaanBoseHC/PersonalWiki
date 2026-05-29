# HCP Terraform: Runs & Execution

## Overview

HCP Terraform manages infrastructure changes through structured runs executed in remote environments. The system provides multiple methods to initiate and control runs, comprehensive lifecycle management, and sophisticated policy enforcement capabilities to ensure organizational compliance and best practices.

**Key Principle**: All runs execute in managed cloud infrastructure rather than local machines, providing consistent environments, built-in state management, and comprehensive audit trails.

---

## Table of Contents

1. [Run Lifecycle](#run-lifecycle)
2. [Run States and Transitions](#run-states-and-transitions)
3. [Run Modes](#run-modes)
4. [Remote Operations](#remote-operations)
5. [Policy Enforcement](#policy-enforcement)
6. [Cost Estimation](#cost-estimation)
7. [Run Environment](#run-environment)
8. [Approvals and Confirmations](#approvals-and-confirmations)
9. [Notifications](#notifications)
10. [Run Management Actions](#run-management-actions)
11. [Best Practices](#best-practices)

---

## Run Lifecycle

### Overview of the Execution Pipeline

A run progresses through distinct stages from initiation through completion. Each stage represents a logical phase in the infrastructure change process:

1. **Initiation** → Configuration sourced and queued
2. **Pre-Planning** → External validations and setup
3. **Planning** → Terraform plan execution
4. **Policy Review** → Compliance and governance checks
5. **Cost Analysis** → Resource cost estimation
6. **Approval** → Manual or automatic authorization
7. **Pre-Apply** → Final validations before changes
8. **Apply** → Infrastructure provisioning
9. **Post-Apply** → Monitoring and cleanup

### User Interactions with Runs

Users can view and interact with runs through the HCP Terraform UI with access to:

- **Current run status** - Real-time progress indication
- **Associated code commit** - Linked VCS commit information
- **Plan output** - terraform plan command output
- **Apply output** - terraform apply command output
- **Contextual actions** - Available based on run state

---

## Run States and Transitions

### Complete State Diagram

```
                              START
                                │
                                ▼
                    ┌──────────────────────┐
                    │     PENDING          │
                    │ (Queued, waiting)    │
                    └──────────┬───────────┘
                               │
                ┌──────────────┼──────────────┐
                │              │              │
         (User Discards)  (First in Queue)    │
                │              │              │
           DISCARDED        ▼              (continues)
                        ┌──────────────────┐
                        │    FETCHING      │
                        │ (VCS retrieval)  │
                        └──────┬───────────┘
                               │
                    ┌──────────┼──────────┐
                    │          │          │
              (Error)      (Success)      │
                    │          │          │
              PLAN ERRORED    ▼          (continues)
                        ┌─────────────────┐
                        │  PRE-PLAN       │
                        │ (Run tasks)     │
                        └────────┬────────┘
                                 │
         ┌───────────────────────┼───────────────────┐
         │                       │                   │
    (Mandatory           (Advisory Tasks)      (No Tasks/Pass)
     Tasks Failed)        Failed + Pass             │
         │                       │                   │
    PLAN ERRORED          ▼                         ▼
                    ┌──────────────────┐    ┌──────────────────┐
                    │    PLANNING      │    │    PLANNING      │
                    │ (terraform plan) │    │ (terraform plan) │
                    └────────┬─────────┘    └────────┬─────────┘
                             │                       │
            ┌────────────────┼───────────────────────┼─────────┐
            │                │                       │         │
       (Cancelled)       (Failed)            (No Changes)   (Changes)
            │                │                       │         │
       CANCELLED        PLAN ERRORED          PLANNED &      ▼
                                            FINISHED    ┌──────────────┐
                                                         │ NEEDS CONFIRM│
                                                         └──────┬───────┘
                                                                │
                                          ┌─────────────────────┼─────────┐
                                          │                     │         │
                                  (Cost Est. Enabled)   (No Cost Est)  (User
                                          │                     │      Rejects)
                                          ▼                     ▼         │
                                   ┌────────────┐      ┌──────────────┐  │
                                   │ COST       │      │ POST-PLAN    │  │
                                   │ ESTIMATING │      │ (Run tasks)  │  │
                                   └─────┬──────┘      └──────┬───────┘  │
                                         │                    │          │
                                         ▼                    ▼          │
                                   ┌────────────┐      ┌──────────────┐  │
                                   │ COST       │      │ OPA POLICY   │  │
                                   │ ESTIMATED  │      │ CHECK        │  │
                                   └─────┬──────┘      └──────┬───────┘  │
                                         │                    │          │
                                   (Policies Enabled)    (Continue)     │
                                         │                    ▼          │
                                         └──────────▶  ┌──────────────┐  │
                                                      │ SENTINEL     │  │
                                                      │ POLICY CHECK │  │
                                                      └──────┬───────┘  │
                                                             │          │
                                          ┌──────────────────┼──────┐   │
                                          │                  │      │   │
                                    (All Pass)        (Soft Mand.  │   │
                                          │            Failed)     │   │
                                          ▼            │           │   │
                                   ┌────────────┐      ▼           │   │
                                   │PRE-APPLY   │  POLICY OVERRIDE │   │
                                   │(Run Tasks) │      │           │   │
                                   └─────┬──────┘      │           │   │
                                         │     (User Override)     │   │
                                         │      │                  │   │
                                         │      ▼                  │   │
                                         └──────▶┌──────────────┐  │   │
                                              │ APPLYING       │  │   │
                                              │ (terraform     │  │   │
                                              │  apply)        │  │   │
                                              └─────┬──────────┘  │   │
                                                    │             │   │
                                    ┌───────────────┼─────────┐   │   │
                                    │               │         │   │   │
                                (Success)      (Failed)  (Cancelled) │
                                    │               │         │   │   │
                                    ▼               ▼         ▼   ▼   ▼
                            ┌─────────────┐  ┌──────────┐  ┌───────────┐
                            │ POST-APPLY  │  │APPLY     │  │ DISCARDED │
                            │(Run Tasks)  │  │ERRORED   │  │           │
                            └──────┬──────┘  └──────────┘  └───────────┘
                                   │
                                   ▼
                            ┌─────────────┐
                            │  APPLIED    │
                            │ (Success)   │
                            └─────────────┘
```

### State Descriptions

#### Queueing and Fetching
- **PENDING**: HCP Terraform hasn't started action on a run yet. The system processes each workspace's runs sequentially in the order they were queued until prior runs complete.
- **FETCHING**: Configuration retrieval from version control occurs before planning begins (VCS-driven runs only).

#### Pre-Planning
- **PRE-PLAN**: External systems validate run prerequisites via run tasks. Tasks have 10 minutes to return a status of passed, running, or failed.

#### Planning
- **PLANNING**: Active execution of the `terraform plan` operation on the configuration.
- **NEEDS CONFIRMATION**: Plan complete and awaiting human approval or rejection before proceeding to apply.

#### Cost Analysis
- **COST ESTIMATING**: Resource cost calculation in progress (requires enabled cost estimation).
- **COST ESTIMATED**: Estimation completed successfully.

#### Policy Checks
- **OPA POLICY CHECK**: Validating plan against Open Policy Agent policy sets.
- **POLICY OVERRIDE**: Mandatory policy violation requires manual override authorization from authorized users.
- **SENTINEL POLICY CHECK**: Evaluating plan compliance with organization Sentinel policies.

#### Pre-Apply
- **PRE-APPLY**: Run tasks execute final validations before infrastructure changes. Failures in advisory tasks don't halt the run.

#### Apply Phase
- **APPLYING**: Active execution of `terraform apply` to provision infrastructure.
- **POST-APPLY**: Final monitoring and cleanup tasks run after successful apply; failures don't halt the run.

#### Terminal States
- **APPLIED**: Infrastructure provisioning succeeded; workspace state updated.
- **PLANNED AND FINISHED**: Plan showed no changes; no apply was needed or requested.
- **PLAN ERRORED**: Planning failed or mandatory policy violation occurred; run cannot proceed.
- **APPLY ERRORED**: Apply command execution failed; infrastructure not provisioned.
- **DISCARDED**: User rejected run progression.
- **CANCELED**: User interrupted plan or apply execution.

---

## Run Modes

HCP Terraform supports four primary run initiation methods, each optimized for different workflows:

### 1. UI/VCS-Driven Runs

**Overview**: Automatically triggered through version control system integration and manual UI actions.

#### Automatic VCS Triggering

When a workspace links to a VCS repository branch:

1. HCP Terraform registers webhooks with the VCS provider
2. Pushes to the connected branch automatically queue runs
3. Pull requests trigger speculative plans with status checks posted to the PR
4. Plan links appear in PR comments for inline review

**Key Characteristic**: A workspace with no runs will not accept new runs via VCS webhook. At least one manual run is required first.

#### Manual UI Triggering

Users can initiate runs through the UI:

1. Click **+ New run** in the workspace
2. Select desired run mode
3. Manual runs use the workspace's **current configuration version** rather than fetching the latest VCS commit

#### Plan Confirmation Workflow

- **Default Behavior**: Plans require manual approval before applying
- **Users can**:
  - Click **Confirm & Apply** to proceed with infrastructure changes
  - Click **Discard Plan** to cancel the run
- **Auto-Apply Option**: Enable automatic application of error-free plans (certain scenarios bypass this)

#### Debugging Plans

- Click **Additional planning options** during run creation
- Activates debugging mode equivalent to setting `TF_LOG=TRACE`
- Captures detailed execution logs for troubleshooting

#### Speculative Plans

- Automatically executed for pull requests against the connected branch
- No infrastructure changes applied
- Plan output linked directly in PR for review
- Enables "shift left" security and compliance checking

### 2. API-Driven Runs

**Overview**: Programmatic run creation via HCP Terraform's REST API for CI/CD pipeline integration.

#### Key Characteristics

- Workspaces are **not directly associated** with a VCS repo
- Runs are **not driven** by webhooks on VCS provider
- External tooling (CI systems, custom scripts) determines when runs should occur
- Enables configurations from **unsupported version control systems**
- Allows automatic Terraform generation from alternative data sources

#### API Workflow: Six-Step Process

**Step 1: Define Variables**
```
- Content directory path
- Organization name
- Workspace name
- API token for authentication
```

**Step 2: Package Configuration**
```bash
tar -czf configuration.tar.gz -C /path/to/config .
```
Creates a compressed `.tar.gz` archive with configuration as the tar root.

**Step 3: Retrieve Workspace ID**
```
GET /api/v2/organizations/{org}/workspaces/{workspace}
```
Query the organizations/workspaces endpoint to obtain the workspace identifier.

**Step 4: Create Configuration Version**
```
POST /api/v2/workspaces/{id}/configuration-versions
```
Establish a new version and receive upload URL.

**Step 5: Upload Content**
```
PUT {upload-url}
```
Upload the archived configuration to the provided upload URL.

**Step 6: Cleanup**
```bash
rm configuration.tar.gz
```
Remove temporary files after successful upload.

#### API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/v2/organizations/{org}/workspaces/{workspace}` | GET | Workspace lookup |
| `/api/v2/workspaces/{id}/configuration-versions` | POST | Create configuration version |
| `{upload-url}` (dynamic) | PUT | Upload configuration archive |

#### Use Cases

- CI/CD pipeline integration without VCS webhook dependency
- GitOps workflows with custom orchestration
- Infrastructure templates generated from dynamic sources
- Organizations using unsupported VCS platforms

### 3. CLI-Driven Runs

**Overview**: Local execution initiated through Terraform CLI commands, supporting both remote and saved plan workflows.

#### Authentication

```bash
terraform login
```

Authenticates the local CLI with HCP Terraform. Credentials stored in `~/.terraform.d/credentials.tfrc.json`.

**Alternative Authentication**:
```bash
# Via environment variable
export TF_TOKEN_app_terraform_io="<token>"

# Via CLI config file
```

#### Configuration: Cloud Block

```hcl
terraform {
  cloud {
    organization = "my-org"

    workspaces {
      name = "my-workspace"
    }
  }
}
```

**Environment Variables** (for non-interactive setups):
```bash
export TF_CLOUD_ORGANIZATION="my-org"
export TF_WORKSPACE="my-workspace"
```

#### Run Types

##### Speculative Plans

```bash
terraform plan
```

**Characteristics**:
- Executes exploratory planning in HCP Terraform
- Does not apply changes
- Developers quickly check results of edits
- Sensitive local variables not exposed
- No impact on remote state

##### Remote Applies

```bash
terraform apply
```

**Characteristics**:
- Triggers full plan-and-apply workflows
- Workspaces without VCS connections supported
- Replaces traditional local CLI workflows
- Executes remotely while leveraging workspace variables and policies
- Configuration directories upload automatically

##### Saved Plans

```bash
# Terraform CLI v1.6.0+ required
terraform plan -out=tfplan

# Review and inspect
terraform show tfplan

# Apply the saved plan
terraform apply tfplan
```

**Characteristics**:
- Separates planning and application phases
- Plan file created locally, applied later
- Enables inspection and validation between phases
- Requires Terraform CLI v1.6.0 or later

#### Configuration Management

**File Exclusions**: Use `.terraformignore` to exclude files from upload
```
# .terraformignore
.git/
*.log
*.backup
.env
```

**Non-Interactive Workflows**:
```bash
terraform apply -auto-approve
```

Note: API-driven approach recommended for automation.

#### Output and Policy Results

- Terraform output streams in terminal
- Policy results display inline for Sentinel frameworks
- Full plan and apply logs accessible via UI

### 4. Speculative Plans

**Purpose**: Non-binding exploratory runs used for pre-commit validation.

**Triggering**:
- Pull requests to VCS-connected branches
- CLI `terraform plan` commands in CLI-driven workflows
- Manual initiation via UI

**Characteristics**:
- Execute complete plan phase
- Do not apply infrastructure changes
- Results shared with development team
- Enable early feedback on proposed changes
- No state modifications

---

## Remote Operations

### What Executes Remotely

All Terraform operations execute in HCP Terraform's managed cloud infrastructure:

- **Terraform plan** execution
- **Terraform apply** provisioning
- **State file management**
- **Variable interpolation**
- **Provider interactions**
- **Policy evaluations**
- **Cost estimations**

### Advantages of Remote Execution

| Advantage | Benefit |
|-----------|---------|
| **Consistency** | Identical environments across all runs |
| **State Management** | Centralized, versioned state with locking |
| **Audit Trails** | Complete run history and user attribution |
| **Security** | No local credentials or secrets exposure |
| **Scalability** | Handle large infrastructure changes reliably |
| **Compliance** | Meet regulatory requirements for infrastructure changes |

### Workspace Locking

Administrators can prevent new runs by locking workspaces.

**Important Note**: Workspace locking does NOT affect:
- **Plan-only runs** - Cannot affect infrastructure resources
- **Planning stages of saved plan runs** - Cannot modify infrastructure

**Behavior When Locked**:
- New runs remain in PENDING status
- Locks persist until explicit unlock
- Existing runs in progress continue normally

**Use Cases**:
- Maintenance windows
- Emergency freeze on changes
- Disaster recovery procedures
- Manual state corrections

---

## Policy Enforcement

### Overview

HCP Terraform policies are rules for Terraform runs that validate infrastructure plans comply with security rules and organizational best practices, enabling infrastructure governance and standards enforcement.

### Policy Framework Options

1. **Sentinel** - HashiCorp Policy as Code language
2. **OPA** - Open Policy Agent for policy specification
3. **HashiCorp-Maintained Policies** - Pre-written Sentinel policies

### Policy Sets Structure

Policies organize into collections called policy sets with application scopes:

- **Global**: Apply to all workspaces in the organization
- **Project-Specific**: Apply to workspaces within a project
- **Workspace-Specific**: Apply to individual workspaces
- **Exclusions**: Specific workspaces excluded from enforcement

**Framework Consistency**: Single policy set must use one framework (Sentinel or OPA), but multiple policy set types can apply to the same workspace.

### Enforcement Levels

Policy failures trigger different consequences based enforcement level:

#### Advisory

- **Impact**: Informational only
- **Run Progression**: Always continues
- **User Action**: None required
- **Use Case**: Best practices and recommendations

#### Soft-Mandatory

- **Impact**: Run pauses at policy check stage
- **User Action**: User with `override-policy` permission can override
- **Run Progression**: Continues after override OR fails if no override
- **Use Case**: Important policies that may need exceptions

#### Mandatory

- **Impact**: Run fails immediately
- **User Action**: No override possible
- **Run Progression**: Run terminated
- **Use Case**: Critical compliance and security requirements

### Policy Evaluation Workflow

```
Plan Completed
    ↓
Policy Sets Applied
    ├─ OPA Policies Evaluated
    └─ Sentinel Policies Evaluated
    ↓
Results Displayed in UI
    ├─ Advisory: Continue (informational)
    ├─ Soft-Mandatory: Override available
    └─ Mandatory: Run fails (no override)
    ↓
(If Soft-Mandatory & Failed)
User with override permission decides:
    ├─ APPROVE: Override & proceed to apply
    └─ REJECT: Discard run
```

### Policy Set Configuration

**Availability by Tier**:
- **Free**: 1 policy set with up to 5 policies
- **Standard/Premium**: Multiple policy sets, VCS-connected repos, API management

**Management Options**:
- UI-based policy creation
- VCS repository-connected policies
- API-based policy management

---

## Cost Estimation

### Overview

HCP Terraform integrates cost analysis into planning phases, surfacing projected resource expenses before infrastructure application.

### Supported Providers

- **AWS** - EC2, RDS, storage, and other resources
- **GCP** - Compute, storage, networking resources
- **Azure** - Virtual machines, storage, databases

### Workflow

1. **Plan Execution**: Terraform plan runs normally
2. **Cost Analysis**: For each resource in plan:
   - Query provider pricing APIs
   - Calculate monthly estimated costs
   - Aggregate to workspace-level estimate
3. **Display**: Cost estimate shown in UI and CLI output
4. **Comparison**: Previous and new costs displayed side-by-side
5. **Apply**: User proceeds or rejects based on cost impact

### State Flow

```
NEEDS CONFIRMATION
    ↓
    ├─ Cost Estimation Enabled?
    │   ├─ YES: COST_ESTIMATING
    │   │   ↓
    │   │   COST_ESTIMATED
    │   │   ↓
    │   └─→ OPA_POLICY_CHECK
    │
    └─ NO: POST-PLAN (run tasks)
        ↓
        OPA_POLICY_CHECK
```

### Key Information

- **Estimation Timing**: Occurs after successful plan
- **Accuracy**: Based on public provider pricing; actual costs may vary
- **Coverage**: Managed resources only; data sources excluded
- **Use Cases**: Budget impact review, cost anomaly detection, resource optimization

---

## Run Environment

### Execution Context

Remote run environments provide consistent infrastructure for all Terraform operations:

#### Environment Specifications

- **Terraform Version**: Workspace-configured or auto-selected version
- **Working Directory**: Configuration uploaded and extracted
- **Provider Access**: Credentials from workspace variables injected
- **System Tools**: Standard Linux utilities available
- **Custom Software**: Install via run tasks or pre-configured images

#### Variable Injection

```hcl
# Automatically available in run environment
variable "environment" {
  default = "production"
}

variable "api_key" {
  sensitive = true
  # Value injected from workspace variable
}
```

#### Workspace Variables

- **Terraform Variables**: Injected as `.tfvars`
- **Environment Variables**: Set in run process
- **Sensitive Variables**: Redacted in logs
- **Organization Variables**: Inherited by workspaces

#### Configuration Upload

- Configuration directories uploaded automatically
- Use `.terraformignore` for exclusions
- Compressed for efficient transfer
- Extracted in isolated run environment

#### Logging and Debugging

```bash
# Enable detailed logging
export TF_LOG=TRACE
export TF_LOG_PATH=/tmp/terraform.log
```

Logs capture:
- Resource provisioning details
- API interactions
- Policy evaluations
- State operations
- Error traces

---

## Approvals and Confirmations

### Approval Workflow

Approvals govern progression from planning to apply phases.

#### Manual Approval (Default)

```
PLANNING
    ↓
NEEDS_CONFIRMATION
    ├─ User with approve permission sees run
    │   ├─ Click "Confirm & Apply" → APPLYING
    │   └─ Click "Discard Plan" → DISCARDED
```

**Requirements**:
- User must have `read`, `apply`, and `confirm-apply` workspace permissions
- Plan must complete successfully
- Policies must pass (if configured)

#### Auto-Apply Option

```
NEEDS_CONFIRMATION
    ├─ Auto-apply enabled?
    │   ├─ YES: Auto-transitions to APPLYING
    │   └─ NO: Waits for manual confirmation
```

**Conditions for Auto-Apply**:
- Workspace setting: "Auto apply" enabled
- Plan shows changes
- All policies pass (if applicable)
- No policy overrides needed

**Scenarios Bypassing Auto-Apply**:
- Soft-mandatory or mandatory policy failures
- VCS pull request contexts
- Manually requested plans with explicit review needs

### Policy Override Approval

For soft-mandatory policy failures:

```
POLICY_OVERRIDE (Soft-Mandatory Failed)
    │
    ├─ User with override permission decides:
    │   ├─ APPROVE: Override & APPLYING
    │   └─ REJECT: DISCARDED
```

**Required Permissions**: `override-policy` workspace permission

**Audit Trail**:
- Override action logged with user attribution
- Reason for override recordable
- Integration with compliance systems

---

## Notifications

### Run Event Notifications

Notifications alert users to important run state changes and milestones.

### Notification Types

| Event | Trigger | Default Recipient |
|-------|---------|-------------------|
| Run Created | New run initiated | Run initiator |
| Plan Started | Planning phase begins | Workspace team |
| Plan Completed | Planning phase ends | Workspace team |
| Requires Confirmation | Plan awaits approval | Workspace admins |
| Apply Started | Apply phase begins | Workspace team |
| Apply Completed | Apply phase ends | Workspace team |
| Error Occurred | Plan or apply failed | Run initiator, admins |
| Policy Failed | Policy check failed | Workspace admins |

### Delivery Methods

- **Email**: Default notifications
- **Webhooks**: Custom integrations (Premium tier)
- **VCS Comments**: PR status checks and comments
- **Slack**: Via integrations (Premium tier)
- **PagerDuty**: Incident integration (Premium tier)

### Configuration

**Workspace-Level**:
- Enable/disable email notifications
- Notification distribution list
- Approval flow customization

**Organization-Level**:
- Global notification settings
- Integration configurations
- Default notification preferences

---

## Run Management Actions

### Available Actions by Run State

The HCP Terraform UI provides contextual actions based on run state:

| Action | Available States | Effect |
|--------|------------------|--------|
| **Confirm & Apply** | NEEDS_CONFIRMATION | Transitions to APPLYING |
| **Discard Plan** | NEEDS_CONFIRMATION | Transitions to DISCARDED |
| **Override & Continue** | POLICY_OVERRIDE | Bypasses soft-mandatory failures |
| **Cancel Run** | PLANNING, APPLYING | Halts active operation |
| **Force Cancel Run** | Any active state | Emergency termination (admin-only) |
| **Discard Run** | PENDING, PLAN_ERRORED | Cancels pending runs |
| **Retry Run** | Completed plan-only runs | Re-executes exploration |
| **Unlock Workspace** | (Global action) | Removes workspace lock |

### Action Permissions

```
Confirm & Apply
  ├─ Requires: read, apply, confirm-apply
  └─ Effect: Progresses to apply phase

Override & Continue
  ├─ Requires: override-policy permission
  └─ Effect: Bypasses soft-mandatory policy failures

Cancel Run
  ├─ Requires: read, apply permissions
  └─ Effect: Stops plan or apply in progress

Discard Run
  ├─ Requires: read, apply permissions
  └─ Effect: Cancels pending/error runs

Force Cancel (Admin)
  ├─ Requires: admin workspace permission
  └─ Effect: Emergency termination for stuck runs
```

### Run Viewing

- **View Run Status**: Real-time progress display
- **View Plan Output**: Detailed terraform plan results
- **View Apply Output**: Infrastructure change details
- **View Policy Results**: Pass/fail status for policies
- **View Cost Estimate**: Projected resource costs
- **Download Logs**: Full run execution logs
- **Export Results**: JSON export of run data

---

## Best Practices

### Planning and Organization

1. **Use Appropriate Run Mode**:
   - VCS-driven: Standard GitOps workflows
   - API-driven: CI/CD pipeline automation
   - CLI-driven: Local testing and development
   - Speculative: Pre-commit validation

2. **Configure Meaningful Run Descriptions**:
   ```hcl
   # Terraform configuration comments
   # Helps team understand infrastructure intent
   resource "aws_instance" "web" {
     # Associated with run tickets: INFRA-123, INFRA-124
   }
   ```

3. **Implement Progressive Policy Enforcement**:
   - Start with **Advisory** policies
   - Graduate to **Soft-Mandatory** for important rules
   - Reserve **Mandatory** for critical compliance

### Security and Compliance

4. **Leverage Workspace Locking**:
   - Lock during maintenance windows
   - Prevent concurrent infrastructure changes
   - Document lock duration and reason

5. **Implement Run Task Validations**:
   - Pre-plan validations: Configuration security checks
   - Post-apply monitoring: Compliance validation
   - Error handling: Automated rollback triggers

6. **Sensitive Variable Management**:
   - Mark sensitive variables appropriately
   - Use workspace variables, not in code
   - Rotate credentials regularly
   - Audit variable access patterns

### Performance Optimization

7. **Optimize Configuration Uploads**:
   - Use `.terraformignore` to exclude unnecessary files
   - Avoid large binary files in configuration
   - Cache dependency downloads in image

8. **Manage Run Concurrency**:
   - Queue runs efficiently
   - Monitor workspace lock contention
   - Use separate workspaces for parallel work

9. **Cost Monitoring**:
   - Review cost estimates before apply
   - Track resource cost trends
   - Implement cost optimization policies

### Operational Excellence

10. **Establish Run Approval Workflows**:
    - Document approval requirements
    - Configure team permissions appropriately
    - Implement policy override audit trails

11. **Monitor and Alert**:
    - Configure notifications for critical events
    - Integrate with incident management
    - Track run failure patterns

12. **Maintain Audit Trails**:
    - Archive run logs
    - Document policy exceptions
    - Track infrastructure changes

13. **Run Cleanup**:
    - Discard unnecessary speculative runs
    - Archive completed runs
    - Manage workspace state hygiene

---

## Complete Example: Full Run Workflow

### Scenario: AWS EC2 Infrastructure Update

#### Step 1: Developer Creates Pull Request

```hcl
# main.tf changes
resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t3.large"  # Updated from t3.medium

  tags = {
    Name = "production-web-server"
  }
}
```

#### Step 2: VCS Webhook Triggers Speculative Plan

- PR pushes to `develop` branch
- GitHub webhook notifies HCP Terraform
- Workspace receives run notification

**Run State Progression**:
```
PENDING → FETCHING → PRE-PLAN → PLANNING
```

#### Step 3: Plan Shows Resource Changes

```
Terraform will perform the following actions:

  # aws_instance.web will be updated in-place
  ~ resource "aws_instance.web" {
        ami           = "ami-0c55b159cbfafe1f0"
      ~ instance_type = "t3.medium" → "t3.large"
        tags          = {
            "Name" = "production-web-server"
        }
    }

Plan: 0 to add, 1 to change, 0 to destroy.

Cost estimate: $42.50/month (current: $20.00/month)
```

#### Step 4: Policies Evaluate

**Policy 1: Instance Size Limits** (Soft-Mandatory)
```
Status: PASSED
Instance type t3.large is within approved limits.
```

**Policy 2: Production Tag Requirements** (Mandatory)
```
Status: PASSED
Production resource properly tagged.
```

**State Progression**:
```
NEEDS_CONFIRMATION → OPA_POLICY_CHECK → SENTINEL_POLICY_CHECK
```

#### Step 5: Cost Review

```
Estimated Monthly Cost Change:
  Current: $20.00
  Proposed: $42.50
  Difference: +$22.50 (+112.5%)
```

Developer adds comment: "Approved by ops team for production scaling"

#### Step 6: Team Lead Confirms

- Reviews plan output
- Confirms policies passed
- Reviews cost impact
- Clicks "Confirm & Apply"

**State Progression**:
```
NEEDS_CONFIRMATION → PRE-APPLY → APPLYING
```

#### Step 7: Infrastructure Changes Applied

```
aws_instance.web: Modifying... [id=i-0123456789abcdef0]
aws_instance.web: Modifications complete after 2m30s

Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
```

**Final State**: `APPLIED`

#### Step 8: Post-Apply Tasks Execute

- Compliance verification run task
- Monitoring configuration update
- Notification sent to #infrastructure Slack channel

**State**: `POST-APPLY → APPLIED`

---

## Related Documentation

- [Run States Reference](https://developer.hashicorp.com/terraform/cloud-docs/run/states)
- [UI-Driven Runs](https://developer.hashicorp.com/terraform/cloud-docs/run/ui)
- [API-Driven Runs](https://developer.hashicorp.com/terraform/cloud-docs/run/api)
- [CLI-Driven Runs](https://developer.hashicorp.com/terraform/cloud-docs/run/cli)
- [Policy Enforcement](https://developer.hashicorp.com/terraform/cloud-docs/policy-enforcement)
- [Run Tasks](https://developer.hashicorp.com/terraform/cloud-docs/run-tasks)
- [Workspace Locks](https://developer.hashicorp.com/terraform/cloud-docs/workspaces#locking)

---

**Last Updated**: February 2026
**Source**: HCP Terraform Cloud Documentation
**Scope**: HCP Terraform runs, execution models, and lifecycle management
