# Terraform CLI Commands Reference

## Core Provisioning Commands

### `terraform init`
Initializes working directories by downloading necessary provider plugins and preparing the environment.

### `terraform plan`
Generates an execution plan showing what changes Terraform will make to infrastructure.

**Key Flags:**
- `-destroy` — Creates a plan to destroy all remote objects
- `-refresh-only` — Updates state to match external changes without modifying infrastructure
- `-out=FILENAME` — Saves plan to a file for later execution
- `-var 'NAME=VALUE'` — Sets input variable values
- `-var-file=FILENAME` — Loads variables from a file
- `-target=ADDRESS` — Focuses planning on specific resources
- `-replace=ADDRESS` — Plans resource replacement
- `-detailed-exitcode` — Returns granular exit codes (0=no changes, 1=error, 2=changes)
- `-json` — Outputs machine-readable JSON format
- `-parallelism=n` — Limits concurrent operations (default: 10)

**Common Use Cases:**
1. Preview changes before applying
2. Save plans for automation using `-out=tfplan`
3. Target specific resources with `-target` (use cautiously)
4. Pass configuration values via `-var` or `-var-file`

### `terraform apply`
Executes operations proposed in a Terraform plan to create, update, or destroy infrastructure.

**Key Flags:**
- `-auto-approve` — Skips interactive approval before applying
- `-var` — Sets input variables at runtime
- `-var-file` — Loads variable values from a file
- `-parallelism=n` — Limits concurrent operations (default: 10)
- `-replace=resource` — Forces recreation of specified resource instances
- `-lock=false` — Disables state locking (dangerous in multi-user environments)
- `-json` — Enables machine-readable JSON output

**Workflows:**
- **Automatic Plan Mode**: Running without a saved plan file automatically generates an execution plan and prompts for approval
- **Saved Plan Mode**: Passing a pre-saved plan file performs operations without prompting—ideal for automation

⚠️ **Security Warning**: Using `-auto-approve` requires strict access controls

### `terraform destroy`
Removes all infrastructure managed by Terraform configuration.

## Infrastructure Inspection

### `terraform show`
Displays current state and resource details.

### `terraform state`
Query and manage state information about managed resources.
- `terraform state list` — List resources in state
- `terraform state show` — Show resource details

### `terraform output`
Retrieves output values defined in configuration.

### `terraform graph`
Visualizes resource dependencies.

## Code Management

### `terraform fmt`
Formats configuration files for consistency.

### `terraform validate`
Checks configuration syntax and validity.

### `terraform console`
Interactive environment for evaluating expressions and experimenting with Terraform functions.

## State Operations

Commands for managing state:
- `state mv` — Move resources in state
- `state rm` — Remove resources from state
- `state pull` — Pull remote state
- `state push` — Push state to remote backend
- `force-unlock` — Manually unlock state

## Authentication

### `terraform login` / `terraform logout`
Manage API credentials for remote backends and registries.
