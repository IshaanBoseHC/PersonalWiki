# HCP Terraform Policy and Compliance

## Overview

Policy and Compliance in HCP Terraform provides organizations with tools to enforce infrastructure governance, maintain security standards, and ensure regulatory compliance across all infrastructure-as-code deployments. Rather than relying on manual reviews or external tools, policies are codified and automatically enforced as part of the Terraform workflow.

HCP Terraform supports multiple policy-as-code frameworks:

- **Sentinel** - HashiCorp's native policy language designed for infrastructure automation
- **OPA/Rego** - Open Policy Agent, a flexible, general-purpose policy engine
- **Policy Sets** - Collections of policies applied together to workspaces
- **Enforcement Levels** - Mandatory, advisory, and informational policy enforcement

This comprehensive approach enables organizations to build compliant infrastructure by design rather than by manual enforcement.

## Policy-as-Code Fundamentals

### What is Policy-as-Code?

Policy-as-code means expressing organizational rules, standards, and compliance requirements as executable code that runs automatically during infrastructure deployments. Benefits include:

1. **Automation** - Policies enforce automatically without manual intervention
2. **Consistency** - Same rules applied uniformly across all infrastructure
3. **Auditability** - Complete record of policy evaluation for compliance
4. **Declarative** - Express intent clearly in human-readable code
5. **Version Control** - Policies tracked and versioned like code
6. **Rapid Response** - Policy updates take effect immediately

### Policy Lifecycle in HCP Terraform

```
Policy created and tested
    ↓
Policy versioned in VCS
    ↓
Added to Policy Set
    ↓
Policy Set applied to Workspaces
    ↓
Policy evaluated during terraform plan
    ↓
Result blocks or allows terraform apply
    ↓
Audit log records evaluation and decision
```

## Sentinel Policy Language

### Overview

Sentinel is HashiCorp's policy language designed specifically for infrastructure automation. It provides:

- Simple, readable syntax similar to Python
- Built-in functions for infrastructure introspection
- Import system for code reuse
- Integration with Terraform plan and state data
- Multiple evaluation contexts

### Sentinel Language Basics

#### Variables and Data Types

```sentinel
# Strings
var environment = "production"
var region = "us-west-2"

# Numbers
var min_instances = 2
var max_cost_per_month = 10000

# Booleans
var require_encryption = true

# Lists
var allowed_regions = ["us-west-2", "us-east-1", "eu-west-1"]

# Maps
var tag_requirements = {
  "Environment": "required",
  "Owner": "required",
  "CostCenter": "required"
}
```

#### Conditionals

```sentinel
# Basic if statement
if resource.type == "aws_instance" {
  print("Found EC2 instance")
}

# If-else
if resource.tags["Production"] == true {
  enforcement_level = "mandatory"
} else {
  enforcement_level = "advisory"
}

# If-else if-else
if region == "us-west-2" {
  max_instances = 50
} else if region == "us-east-1" {
  max_instances = 100
} else {
  max_instances = 10
}
```

#### Loops and Iteration

```sentinel
# For loops
for resources as resource_list {
  for resource_list as resource {
    if resource.type == "aws_instance" {
      print("Instance:", resource.address)
    }
  }
}

# Filter with list comprehension
instances = [resource for resource in resources
  if resource.type == "aws_instance"
]

# Check all resources
all_compliant = true
for instances as instance {
  if instance.tags["Owner"] == undefined {
    all_compliant = false
    break
  }
}
```

#### Functions

```sentinel
# Define custom function
define validate_tags(resource) {
  required_tags = ["Environment", "Owner", "CostCenter"]

  for required_tags as tag {
    if resource.tags[tag] == undefined {
      return false
    }
  }
  return true
}

# Use function
if not validate_tags(resource) {
  print("Missing required tags:", resource.address)
}
```

### Common Sentinel Patterns

#### Enforcing Required Tags

```sentinel
import "tfplan/v2" as tfplan

# Get all resources planned for creation or update
to_create = filter tfplan.resource_changes as address, rc {
  rc.change.actions contains "create" or
  rc.change.actions contains "update"
}

# Required tags
required_tags = ["Environment", "Owner", "Project", "CostCenter"]

# Validate tags on each resource
validate_tags = rule {
  all to_create as address, resource_change {
    all required_tags as tag {
      resource_change.change.after["tags"][tag] != null
    }
  }
}

main = rule {
  validate_tags
}
```

#### Restricting Resource Types

```sentinel
import "tfplan/v2" as tfplan

# Get all resources in plan
all_resources = tfplan.resource_changes

# Restricted resources
restricted = [
  "aws_db_instance",
  "aws_redshift_cluster",
  "aws_elasticsearch_domain"
]

# Ensure no restricted resources
no_restricted_resources = rule {
  all all_resources as address, rc {
    rc.type not in restricted
  }
}

main = rule {
  no_restricted_resources
}
```

#### Enforcing Encryption

```sentinel
import "tfplan/v2" as tfplan

# Get all S3 buckets
s3_buckets = filter tfplan.resource_changes as address, rc {
  rc.type == "aws_s3_bucket"
}

# Enforce encryption
encrypted_buckets = rule {
  all s3_buckets as address, bucket {
    bucket.change.after["server_side_encryption_configuration"] != null
  }
}

main = rule {
  encrypted_buckets
}
```

#### Cost Control

```sentinel
import "tfplan/v2" as tfplan
import "tfstate/v2" as tfstate

# Get all EC2 instances
ec2_instances = filter tfplan.resource_changes as address, rc {
  rc.type == "aws_instance"
}

# Get current count from state
current_instance_count = length(tfstate.resources.aws_instance)

# Limit new instances in production
limit_prod_instances = rule {
  all ec2_instances as address, instance {
    if instance.change.after["tags"]["Environment"] == "production" {
      current_instance_count + 1 <= 50
    } else {
      true
    }
  }
}

main = rule {
  limit_prod_instances
}
```

### Sentinel Imports

Sentinel provides several import modules for accessing Terraform data:

#### tfplan/v2 - Terraform Plan Data

```sentinel
import "tfplan/v2" as tfplan

# Access plan data
resources = tfplan.resource_changes
variables = tfplan.variables
outputs = tfplan.outputs
```

#### tfstate/v2 - Terraform State Data

```sentinel
import "tfstate/v2" as tfstate

# Access current state
state_resources = tfstate.resources
state_outputs = tfstate.outputs
```

#### tfconfig/v2 - Terraform Configuration

```sentinel
import "tfconfig/v2" as tfconfig

# Access configuration
module_definitions = tfconfig.modules
resource_types = tfconfig.resources
```

#### Built-in Functions

```sentinel
# String functions
length(string)
split(string, separator)
join(list, separator)
contains(string, substring)

# Type checking
type(value)
is_null(value)
is_undefined(value)

# Arithmetic
min(a, b)
max(a, b)
abs(number)

# List operations
append(list, element)
remove(list, index)
filter(collection, condition)
```

## OPA/Rego Policy Language

### Overview

Open Policy Agent (OPA) is a general-purpose, open-source policy engine that uses the Rego language. Benefits:

- Language-agnostic - Use same policies across different systems
- Powerful query language - Rego is designed for policy evaluation
- Extensive ecosystem - Large community and pre-built policies
- Reusable across tools - Use for infrastructure, Kubernetes, APIs, etc.

### Rego Language Basics

#### Basic Rules

```rego
package terraform

# Simple allow rule
allow {
  input.resource_type == "aws_instance"
}

# Rule with negation
no_public_s3 {
  input.s3_bucket.public_access_block == true
}

# Rule with conditions
require_encryption {
  encryption := input.resource.encryption_settings
  encryption != null
}
```

#### Compound Rules

```rego
package terraform

# Rule with multiple conditions (AND logic)
compliant_instance {
  input.resource.instance_type != "t2.micro"
  input.resource.monitoring_enabled == true
  input.resource.tags.Environment != null
}

# Rule with OR logic (multiple rules with same name)
valid_region {
  input.region == "us-west-2"
}

valid_region {
  input.region == "us-east-1"
}

valid_region {
  input.region == "eu-west-1"
}
```

#### Iteration and Aggregation

```rego
package terraform

# Iterate over resources
compliant_resources[resource.name] {
  resource := input.resources[_]
  resource.encrypted == true
  resource.tags.Environment != null
}

# Count violations
violation_count := count([resource |
  resource := input.resources[_]
  resource.encrypted != true
])

# Collect all violations
violations[address] {
  address := input.resources[_].address
  input.resources[_].encrypted != true
}
```

### Common OPA/Rego Patterns

#### Enforce Required Tags

```rego
package terraform

# Required tags
required_tags := {"Environment", "Owner", "CostCenter"}

# Check each resource has required tags
resource_has_required_tags {
  tags := input.resource.tags
  satisfied := [tag |
    tag := required_tags[_]
    tags[tag] != null
  ]
  count(satisfied) == count(required_tags)
}

# All resources must have tags
deny["Missing required tags on resource"] {
  not resource_has_required_tags
}
```

#### Restrict by Environment

```rego
package terraform

# Allowed instance types by environment
instance_types := {
  "production": ["t3.medium", "t3.large", "t3.xlarge"],
  "staging": ["t3.small", "t3.medium"],
  "development": ["t2.micro", "t2.small", "t3.small"]
}

deny["Invalid instance type for environment"] {
  environment := input.resource.tags.Environment
  instance_type := input.resource.instance_type
  allowed_types := instance_types[environment]
  instance_type not in allowed_types
}
```

#### Cost Enforcement

```rego
package terraform

# Define hourly costs
cost_per_hour := {
  "t2.micro": 0.0116,
  "t2.small": 0.023,
  "t3.small": 0.0208,
  "t3.medium": 0.0416,
  "t3.large": 0.0832
}

# Enforce budget limits by environment
max_cost_per_resource := {
  "production": 0.10,
  "staging": 0.05,
  "development": 0.03
}

warn["High cost instance"] {
  environment := input.resource.tags.Environment
  instance_type := input.resource.instance_type
  hourly_cost := cost_per_hour[instance_type]
  max_cost := max_cost_per_resource[environment]
  hourly_cost > max_cost
}
```

#### Network Security Validation

```rego
package terraform

# Security group must restrict SSH
deny["SSH access is not restricted"] {
  ingress := input.security_group.ingress[_]
  ingress.from_port == 22
  ingress.to_port == 22
  ingress.cidr_blocks[_] == "0.0.0.0/0"
}

# Load balancer must have HTTPS
deny["Load balancer must enforce HTTPS"] {
  input.resource_type == "aws_lb_listener"
  input.resource.protocol != "HTTPS"
}
```

## Policy Sets

### Overview

A Policy Set is a collection of Sentinel and/or OPA policies that can be applied together to workspaces or organizations. Benefits:

- Group related policies logically
- Apply same policy combination to multiple workspaces
- Version policy sets alongside infrastructure code
- Manage policy enforcement at organization level

### Policy Set Structure

```
policy-set-repository/
├── README.md
├── sentinel.hcl              # Policy set configuration
├── policies/
│   ├── require-tags.sentinel
│   ├── restrict-resources.sentinel
│   ├── encryption.sentinel
│   ├── network-security.rego
│   └── cost-control.rego
├── tests/
│   ├── require-tags_test.sentinel
│   ├── cost-control_test.rego
│   └── test-fixtures/
│       ├── plan-sample-1.json
│       └── state-sample-1.json
└── .terraform.hcl
```

### Policy Set Configuration

```hcl
# sentinel.hcl - Policy set configuration

policy "require-tags" {
  source = "./policies/require-tags.sentinel"
  enforcement_level = "mandatory"
}

policy "encryption" {
  source = "./policies/encryption.sentinel"
  enforcement_level = "mandatory"
}

policy "cost-control" {
  source = "./policies/cost-control.sentinel"
  enforcement_level = "advisory"
}

policy "network-security" {
  source = "./policies/network-security.rego"
  enforcement_level = "mandatory"
}
```

### Creating and Applying Policy Sets

#### Via VCS

1. Create repository for policy set
2. Add Sentinel/OPA policies
3. Connect repository to HCP Terraform
4. Define policy set in UI
5. Attach to workspaces

#### Via API

```bash
# Create policy set
curl --request POST \
  --header "Authorization: Bearer $TOKEN" \
  --header "Content-Type: application/vnd.api+json" \
  --data @policy-set-payload.json \
  https://app.terraform.io/api/v2/organizations/myorg/policy-sets

# Payload
{
  "data": {
    "type": "policy-sets",
    "attributes": {
      "name": "required-policies",
      "description": "Organization-wide required policies",
      "policies-path": "policies/",
      "vcs-repo": {
        "branch": "main",
        "identifier": "myorg/policy-repo"
      }
    }
  }
}
```

#### Attaching to Workspaces

```bash
# Attach policy set to workspace
curl --request POST \
  --header "Authorization: Bearer $TOKEN" \
  --header "Content-Type: application/vnd.api+json" \
  https://app.terraform.io/api/v2/policy-sets/ps-xxxxx/relationships/workspaces \
  --data @attachment.json

# Attachment payload
{
  "data": [
    {
      "type": "workspaces",
      "id": "ws-xxxxx"
    }
  ]
}
```

## Enforcement Levels

### Level Types

HCP Terraform supports three policy enforcement levels:

#### Mandatory

Policy violation blocks `terraform apply`:

```hcl
policy "require-tags" {
  source = "./policies/require-tags.sentinel"
  enforcement_level = "mandatory"
}
```

Behavior:
- Policy evaluated during terraform plan
- Failure prevents apply
- Requires policy change or configuration fix
- Cannot be overridden by users

Use cases:
- Security-critical policies
- Compliance requirements
- Resource naming standards
- Environment-level restrictions

#### Advisory

Policy violation allows apply but generates warning:

```hcl
policy "cost-optimization" {
  source = "./policies/cost-optimization.sentinel"
  enforcement_level = "advisory"
}
```

Behavior:
- Policy evaluated during terraform plan
- Failure shows warning but permits apply
- Users can proceed with notification
- Useful for recommendations

Use cases:
- Cost optimization recommendations
- Best practice suggestions
- Experimental policy testing
- Informational guidelines

#### Informational

Policy evaluated but never fails:

```hcl
policy "usage-reporting" {
  source = "./policies/usage-reporting.sentinel"
  enforcement_level = "informational"
}
```

Behavior:
- Policy evaluated and results logged
- Never blocks or warns
- Pure audit and reporting
- Used for metrics collection

Use cases:
- Usage tracking
- Audit logging
- Metrics collection
- Policy effectiveness measurement

### Enforcement Level Best Practices

```hcl
# Stage 1: New policies start informational
policy "new-validation" {
  source = "./policies/new-validation.sentinel"
  enforcement_level = "informational"  # Observe behavior
}

# Stage 2: After validation period, move to advisory
# policy "new-validation" {
#   enforcement_level = "advisory"      # Warn about issues
# }

# Stage 3: Finally promote to mandatory
# policy "new-validation" {
#   enforcement_level = "mandatory"     # Enforce compliance
# }
```

## Sentinel Policy Testing

### Test Structure

```sentinel
# File: policies/require-tags_test.sentinel

import "tfplan/v2" as tfplan

# Test case: Pass - all resources have required tags
test "pass_all_tags" {
  mock_plan := {
    "resource_changes": {
      "aws_instance": {
        "example": {
          "change": {
            "actions": ["create"],
            "after": {
              "tags": {
                "Environment": "production",
                "Owner": "ops-team",
                "Project": "web-services"
              }
            }
          }
        }
      }
    }
  }

  result := validate_tags(mock_plan)
  assert result is true
}

# Test case: Fail - missing required tags
test "fail_missing_tags" {
  mock_plan := {
    "resource_changes": {
      "aws_instance": {
        "example": {
          "change": {
            "actions": ["create"],
            "after": {
              "tags": {
                "Environment": "production"
                # Missing Owner and Project
              }
            }
          }
        }
      }
    }
  }

  result := validate_tags(mock_plan)
  assert result is false
}
```

### Running Tests

```bash
# Test specific policy
sentinel test policies/require-tags_test.sentinel

# Test all policies
sentinel test policies/

# Verbose output
sentinel test -verbose policies/

# Output:
# Pass - Pass with all tags
# Pass - Fail with missing tags
# Test results: 2 passed, 0 failed
```

## OPA/Rego Testing

### Test Structure

```rego
# File: policies/cost_control_test.rego

package terraform_test

import data.terraform as tf
import rego.v1

test_cost_within_limit if {
  tf.deny["High cost instance"] == false
  tf.input.resource.instance_type == "t3.small"
  tf.input.resource.tags.Environment == "staging"
}

test_cost_exceeds_limit if {
  count(tf.deny["High cost instance"]) > 0
  tf.input.resource.instance_type == "m5.2xlarge"
  tf.input.resource.tags.Environment == "staging"
}
```

### Running OPA Tests

```bash
# Test policies
opa test policies/

# Verbose output
opa test -v policies/

# Test specific file
opa test policies/cost_control_test.rego
```

## Audit Logging and Compliance

### Policy Evaluation Audit Trail

Every policy evaluation is logged:

```json
{
  "timestamp": "2024-02-26T14:30:15Z",
  "organization": "myorg",
  "workspace": "production",
  "run_id": "run-xxxxx",
  "policy_check_id": "pc-xxxxx",
  "policy_set": "required-policies",
  "policies_passed": 12,
  "policies_failed": 1,
  "policies_soft_failed": 2,
  "user": "developer@company.com",
  "vcs_commit": "abc123def456",
  "source": "vcs",
  "details": [
    {
      "policy": "require-tags",
      "enforcement_level": "mandatory",
      "result": "passed",
      "message": "All resources have required tags"
    },
    {
      "policy": "cost-control",
      "enforcement_level": "mandatory",
      "result": "failed",
      "message": "Instance type m5.4xlarge exceeds cost limit"
    }
  ]
}
```

### Accessing Audit Logs

Via Organization Settings:
- Navigate to Organization > Policy > Policy Checks
- View all policy evaluations
- Filter by date, workspace, policy
- Export for compliance reporting

Via API:

```bash
# List policy checks
curl --header "Authorization: Bearer $TOKEN" \
  https://app.terraform.io/api/v2/organizations/myorg/policy-checks

# Get specific policy check
curl --header "Authorization: Bearer $TOKEN" \
  https://app.terraform.io/api/v2/policy-checks/pc-xxxxx
```

## Drift Detection

### Drift Overview

Drift occurs when infrastructure in cloud providers diverges from Terraform state. HCP Terraform provides capabilities to:

- Detect when resources change outside Terraform
- Report drift in UI and logs
- Trigger refreshes to sync state
- Alert on unexpected changes

### Enabling Drift Detection

In workspace settings:

```
Workspace > Settings > Drift Detection
- Enable drift detection: ON
- Drift detection interval: Every 24 hours
- Auto-remediate drift: OFF (can be enabled)
- Drift recovery method: Auto-refresh
```

### Drift Detection Workflow

```
Scheduled check runs
    ↓
Terraform refresh operation
    ↓
Compare current state with plan
    ↓
Detect differences
    ↓
Log drift event
    ↓
Notify stakeholders
    ↓
Option: Auto-run to remediate
```

### Drift Detection Policy

Implement Sentinel policy to respond to drift:

```sentinel
import "tfplan/v2" as tfplan

# Detect resource drift
resource_drifted = rule {
  all tfplan.resource_changes as address, rc {
    rc.change.before != null and
    rc.change.after != null
    implies
    rc.change.before == rc.change.after
  }
}

main = rule {
  resource_drifted or
  print("Warning: Resource drift detected")
}
```

## Policy Development Workflow

### Creating New Policies

1. **Identify Requirement**
   - Compliance requirement
   - Security standard
   - Operational pattern
   - Cost constraint

2. **Draft Policy**
   - Write policy code (Sentinel or Rego)
   - Add documentation
   - Create test cases

3. **Test Locally**
   - Run against test data
   - Verify expected behavior
   - Validate edge cases

4. **Deploy as Informational**
   - Add to policy set
   - Set enforcement_level = "informational"
   - Observe real-world behavior

5. **Monitor and Adjust**
   - Review policy check results
   - Gather team feedback
   - Refine policy rules

6. **Promote to Advisory**
   - Change enforcement_level = "advisory"
   - Monitor warnings
   - Communicate with teams

7. **Enforce as Mandatory**
   - Change enforcement_level = "mandatory"
   - Provide documentation
   - Support team adoption

### Policy Documentation Template

```markdown
# Policy: Require Tags

## Purpose
Ensure all infrastructure resources are tagged for cost allocation and resource tracking.

## Scope
- Applies to: AWS resources
- Workspaces: All production and staging

## Requirements
- All resources must have: Environment, Owner, CostCenter tags
- Tag values must not be empty
- Tag names are case-sensitive

## Enforcement
- Level: Mandatory
- Review: Monthly

## Exceptions
Process for requesting exceptions (rare, documented):
1. Submit request to compliance@company.com
2. Requires manager approval
3. Limited to 30 days
4. Must include business justification

## Examples

### Compliant Configuration
```hcl
resource "aws_instance" "web" {
  ami           = "ami-xxxxx"
  instance_type = "t3.medium"

  tags = {
    Environment = "production"
    Owner       = "platform-team"
    CostCenter  = "engineering"
  }
}
```

### Non-Compliant Configuration
```hcl
resource "aws_instance" "web" {
  ami           = "ami-xxxxx"
  instance_type = "t3.medium"
  # Missing required tags - policy will fail
}
```
```

## Integration Patterns

### With CI/CD

```yaml
# .github/workflows/terraform-plan.yml
name: Terraform Plan with Policy Check

on: [pull_request]

jobs:
  plan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: hashicorp/setup-terraform@v2
        with:
          cli_config_credentials_token: ${{ secrets.TF_API_TOKEN }}

      - name: Terraform Plan
        run: terraform plan -out=plan.tfplan

      - name: Policy Check
        run: |
          # Policy check runs automatically in cloud runs
          # Check results available via API
          curl -H "Authorization: Bearer ${{ secrets.TF_API_TOKEN }}" \
            https://app.terraform.io/api/v2/runs/$RUN_ID/policy-checks
```

### With Approval Workflows

Policy failures can trigger approval workflows:

```hcl
# terraform/main.tf
variable "require_approval_on_policy_warning" {
  default = true
  description = "Require approval when advisory policies fail"
}

# If any advisory policies fail, workspace requires manual approval
# before apply can proceed
```

### Compliance Reporting

Export policy check data for compliance reports:

```bash
# Export all policy checks from past 90 days
curl --header "Authorization: Bearer $TOKEN" \
  "https://app.terraform.io/api/v2/organizations/myorg/policy-checks?filter[created-at][after]=2024-01-01" \
  | jq '.' > policy-checks-report.json
```

## Best Practices

### Policy Design

1. **Single Concern** - One policy = one validation rule
2. **Clear Intent** - Policy names clearly state what they enforce
3. **Flexible** - Allow legitimate exceptions through variables
4. **Testable** - Include comprehensive test cases
5. **Documented** - Clear purpose and examples

### Enforcement Strategy

1. **Start Informational** - Observe behavior before enforcing
2. **Progressive** - Move through advisory before mandatory
3. **Clear Communication** - Explain why policies exist
4. **Support Teams** - Help teams understand requirements
5. **Regular Review** - Assess policy effectiveness

### Testing

1. **Unit Tests** - Test policy logic in isolation
2. **Integration Tests** - Test with actual plans
3. **Edge Cases** - Test boundary conditions
4. **Regression Tests** - Ensure previous behavior maintained
5. **Automated CI/CD** - Run tests on every policy change

## Troubleshooting

### Policy Not Evaluating

- Verify policy set attached to workspace
- Check VCS repository for policy files
- Ensure policy syntax is valid
- Review policy check run status

### False Positives

- Policy too strict - adjust conditions
- Test data incorrect - verify fixtures
- Environment-specific rules needed - add context checks
- Exception process too rigid - document escape valve

### Policy Performance

- Large resource counts - optimize filtering
- Complex rules - break into multiple policies
- Expensive imports - minimize state access
- Reduce evaluation scope - target specific resource types

This comprehensive policy and compliance framework enables organizations to build governed, compliant infrastructure at scale while maintaining the flexibility needed for rapid development.
