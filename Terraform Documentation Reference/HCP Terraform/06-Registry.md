# HCP Terraform Private Registry

## Overview

The HCP Terraform Private Registry is a managed service for versioning, distributing, and discovering Terraform modules and providers within your organization. Unlike the public Terraform Registry, the Private Registry allows teams to:

- Share custom modules internally across the organization
- Maintain strict version control and backwards compatibility
- Enforce standardized module patterns and naming conventions
- Control access and distribution of sensitive infrastructure code
- Track module usage and dependencies across workspaces
- Integrate with CI/CD pipelines for automated module publishing

The Private Registry serves as a central hub for infrastructure standardization, enabling teams to build on proven patterns while maintaining governance and security.

## Architecture and Storage

### Registry Structure

The Private Registry stores modules and providers in a hierarchical structure:

```
<registry-name> (Organization)
├── modules/
│   ├── <namespace>/<module-name>/<provider>/<version>
│   └── Example: prod/vpc/aws/1.0.0
├── providers/
│   ├── <namespace>/<provider-type>/<version>
│   └── Example: myorg/custom-provider/2.1.0
└── Metadata
    ├── Module documentation
    ├── Version history
    └── Usage statistics
```

### Storage Location

- **Cloud Hosted**: Automatically stored in HCP Terraform cloud infrastructure
- **Terraform Enterprise**: Can be hosted on-premises with proper network configuration
- **Versioning**: Automatic version tracking with semantic versioning enforcement
- **Backup and Recovery**: Automatic backups and disaster recovery built-in

### Access and Distribution

Registry content is distributed via:
- **Direct API calls** from terraform init
- **VCS integration** for documentation and metadata
- **CLI tooling** for publishing and version management
- **Web UI** for browsing and discovery
- **Registry API** for programmatic access

## Module Publishing

### Module Structure Requirements

A publishable Terraform module must follow this directory structure:

```
module-repository/
├── README.md                          # Module documentation
├── main.tf                            # Core resources
├── variables.tf                       # Input variables
├── outputs.tf                         # Output values
├── versions.tf                        # Required provider versions
├── .terraform-docs.yml               # Documentation config (optional)
└── examples/
    ├── complete/                      # Full example
    │   ├── main.tf
    │   ├── variables.tf
    │   ├── outputs.tf
    │   └── terraform.tfvars.example
    └── simple/                        # Minimal example
        ├── main.tf
        └── variables.tf
```

### Module Naming Convention

HCP Terraform enforces a specific naming convention:

```
<namespace>-<module-name>-<provider>
```

Examples:
- `prod-vpc-aws` - VPC module for AWS by prod namespace
- `security-kms-aws` - KMS encryption module for AWS
- `networking-subnet-azure` - Subnet module for Azure

**Namespace Requirements:**
- 3-254 characters
- Can contain lowercase letters, numbers, hyphens
- Must be unique within your organization
- Often matches organizational team or business unit

### Publishing Methods

#### Method 1: VCS Connection

Most common approach for CI/CD integration:

1. Create module repository in VCS (GitHub, GitLab, etc.)
2. Tag releases using semantic versioning (`v1.0.0`)
3. Connect repository to HCP Terraform
4. Registry automatically publishes new versions on tag push

```bash
# Example: Creating and pushing a release tag
git tag v1.0.0
git push origin v1.0.0
```

HCP Terraform detects the tag and automatically publishes the module version.

#### Method 2: API Publishing

Direct publishing via REST API for automation:

```bash
curl --request POST \
  --header "Authorization: Bearer $TOKEN" \
  --header "Content-Type: application/vnd.api+json" \
  --data @payload.json \
  https://app.terraform.io/api/v2/organizations/<org-name>/registry-modules
```

Payload structure:

```json
{
  "data": {
    "type": "registry-modules",
    "attributes": {
      "namespace": "prod",
      "name": "vpc",
      "provider": "aws",
      "registry-module-openapi": {
        "root_module": {
          "variables": [
            {
              "name": "vpc_cidr",
              "type": "string",
              "description": "CIDR block for VPC",
              "required": true
            }
          ],
          "outputs": [
            {
              "name": "vpc_id",
              "type": "string",
              "description": "VPC ID"
            }
          ]
        }
      }
    }
  }
}
```

#### Method 3: CLI Publishing

Using Terraform CLI with registry plugin:

```bash
# Publish from local directory
terraform registry publish \
  --namespace prod \
  --name vpc \
  --provider aws \
  --version 1.0.0
```

### Publishing Automation Example

CI/CD pipeline for automatic module publishing:

```yaml
# .github/workflows/publish-module.yml
name: Publish Module to Registry

on:
  push:
    tags:
      - 'v*'

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - uses: hashicorp/setup-terraform@v2
        with:
          cli_config_credentials_token: ${{ secrets.TF_API_TOKEN }}

      - name: Format Check
        run: terraform fmt -check -recursive .

      - name: Validate
        run: terraform validate

      - name: Extract Version
        id: version
        run: echo "VERSION=${GITHUB_REF#refs/tags/v}" >> $GITHUB_OUTPUT

      - name: Publish Module
        run: |
          curl --request POST \
            --header "Authorization: Bearer ${{ secrets.TF_API_TOKEN }}" \
            --form module=@module.tar.gz \
            https://app.terraform.io/api/v2/organizations/${{ secrets.TF_ORG }}/registry-modules/${{ secrets.NAMESPACE }}/vpc/aws/${{ steps.version.outputs.VERSION }}
```

## Versioning Strategy

### Semantic Versioning

HCP Terraform Private Registry enforces semantic versioning (MAJOR.MINOR.PATCH):

```
1.2.3
│ │ └── PATCH: Bug fixes and minor improvements
│ └──── MINOR: New features (backwards compatible)
└────── MAJOR: Breaking changes (not backwards compatible)
```

### Version Constraints

Modules can specify version constraints:

```hcl
# Exact version
source = "app.terraform.io/myorg/vpc/aws"
version = "1.0.0"

# Pessimistic constraint (recommended)
source = "app.terraform.io/myorg/vpc/aws"
version = "~> 1.0.0"    # Allows 1.0.x but not 1.1.0

# Range constraint
source = "app.terraform.io/myorg/vpc/aws"
version = ">= 1.0.0, < 2.0.0"

# Allow any version
source = "app.terraform.io/myorg/vpc/aws"
# version omitted
```

### Breaking Change Management

When introducing breaking changes:

1. **Plan the change** - Document what's breaking
2. **Create major version** - Publish as v2.0.0
3. **Maintain v1.x** - Continue supporting previous version for period
4. **Migrate consumers** - Coordinate team updates to new version
5. **Deprecate** - Eventually sunset old version

Example version strategy:

```
v1.0.0 - Initial release
v1.1.0 - Add optional parameters (backwards compatible)
v1.2.0 - Performance improvements (backwards compatible)
v2.0.0 - Restructure outputs, change required variables (breaking)
v2.1.0 - Add new optional features
v2.2.0 - Bug fixes and improvements
```

### Version Lifecycle Management

Each module version has a lifecycle:

- **Published** - Available for use immediately
- **In Use** - Actively used in workspaces
- **Deprecated** - Still available but discouraged
- **Archived** - Hidden from discovery but still usable
- **Retired** - Completely removed after grace period

## Module Discovery and Consumption

### Discovering Modules

#### Via Web UI

1. Navigate to Registry in organization settings
2. Browse by namespace, provider, or search
3. View module details, documentation, and examples
4. Copy usage snippet directly

#### Via Registry API

```bash
# List all modules
curl --header "Authorization: Bearer $TOKEN" \
  https://app.terraform.io/api/v2/organizations/myorg/registry-modules

# Get specific module
curl --header "Authorization: Bearer $TOKEN" \
  https://app.terraform.io/api/v2/organizations/myorg/registry-modules/prod/vpc/aws

# List module versions
curl --header "Authorization: Bearer $TOKEN" \
  https://app.terraform.io/api/v2/organizations/myorg/registry-modules/prod/vpc/aws/versions
```

### Using Registry Modules

```hcl
module "prod_vpc" {
  source  = "app.terraform.io/myorg/vpc/aws"
  version = "~> 1.2.0"

  vpc_cidr           = "10.0.0.0/16"
  enable_nat_gateway = true
  public_subnets    = ["10.0.1.0/24", "10.0.2.0/24"]
  private_subnets   = ["10.0.10.0/24", "10.0.11.0/24"]

  tags = {
    Environment = "production"
    Owner       = "platform-team"
  }
}

output "vpc_id" {
  value = module.prod_vpc.vpc_id
}
```

### Module Documentation

Best practices for documentation:

```markdown
# AWS VPC Module

## Overview
Terraform module for provisioning AWS VPC with public and private subnets, NAT gateways, and internet gateway.

## Usage

```hcl
module "vpc" {
  source  = "app.terraform.io/myorg/vpc/aws"
  version = "~> 1.0"

  vpc_cidr = "10.0.0.0/16"
}
```

## Requirements
- Terraform >= 1.0
- AWS Provider >= 5.0

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| vpc_cidr | CIDR block for VPC | string | - | yes |
| environment | Environment name | string | "dev" | no |

## Outputs

| Name | Description |
|------|-------------|
| vpc_id | ID of the created VPC |
| nat_gateway_ids | IDs of NAT gateways |

## Examples
[See examples directory](./examples)
```

## Provider Publishing

### Custom Provider Requirements

Publishing custom providers requires:

1. **Provider Implementation** - Written in Go using Terraform SDK
2. **Code Repository** - Hosted on GitHub or similar
3. **Build Pipeline** - Automated builds and releases
4. **Signature and Release** - GPG-signed binaries
5. **Registry Metadata** - Provider documentation

### Provider Publication Process

```bash
# Build provider
go build -o terraform-provider-myprovider

# Sign binary
gpg --detach-sign terraform-provider-myparser

# Upload to registry
# Via GitHub releases with specific naming convention:
# terraform-provider-myproject_1.0.0_linux_amd64.zip
# terraform-provider-myproject_1.0.0_darwin_amd64.zip
# terraform-provider-myproject_1.0.0_windows_amd64.zip
```

Provider namespace and naming:

```
<organization>-<provider-type>

Examples:
- hashicorp-aws (official)
- myorg-custom (custom provider)
- integrations-datadog (integration provider)
```

## Registry Security and Access Control

### Authentication

Registry access requires:

```hcl
terraform {
  cloud {
    organization = "myorg"

    workspaces {
      name = "production"
    }
  }
}
```

Credentials stored in `~/.terraformrc`:

```hcl
credentials "app.terraform.io" {
  token = "xxxxxx.atlasv1.xxxxx"
}
```

Or via environment variable:

```bash
export TF_TOKEN_app_terraform_io="xxxxxx.atlasv1.xxxxx"
```

### Access Control Policies

Restrict registry access at organization level:

```json
{
  "allowed_namespaces": ["prod", "shared", "platform"],
  "restricted_providers": ["vault", "aws"],
  "require_module_source": "private_registry"
}
```

### Audit Logging

Track all registry operations:

```json
{
  "timestamp": "2024-02-26T10:15:30Z",
  "action": "module_published",
  "user": "developer@company.com",
  "module": "prod/vpc/aws:1.0.0",
  "status": "success"
}
```

## Advanced Registry Features

### Module Dependencies

Modules can depend on other registry modules:

```hcl
# vpc module depends on security-group module
module "vpc" {
  source = "app.terraform.io/prod/vpc/aws"
  version = "~> 1.0"

  vpc_cidr = "10.0.0.0/16"
}

module "security_groups" {
  source = "app.terraform.io/prod/security-group/aws"
  version = "~> 2.0"

  vpc_id = module.vpc.vpc_id
}
```

### Module Compatibility Matrix

Track which module versions work together:

```
Module: prod/vpc/aws
├── v1.0.0
│   └── Compatible: security-group/aws ~> 1.0
│   └── Compatible: nat-gateway/aws ~> 1.0
├── v1.1.0
│   └── Compatible: security-group/aws ~> 1.1, 2.0
│   └── Compatible: nat-gateway/aws ~> 1.0, 2.0
└── v2.0.0
    └── Compatible: security-group/aws >= 2.0
    └── Compatible: nat-gateway/aws >= 2.0
```

### Module Metrics and Analytics

HCP Terraform provides usage metrics:

- **Download count** - How many times module is used
- **Recent usage** - Last accessed timestamp
- **Organization coverage** - Which teams use the module
- **Version adoption** - Distribution across versions

## Best Practices

### Module Design

1. **Single Responsibility** - One module = one resource type or related resource group
2. **Composability** - Modules should work together smoothly
3. **Clear Inputs** - Well-documented variable requirements
4. **Sensible Defaults** - Reasonable defaults for optional variables
5. **Rich Outputs** - Export all useful resource attributes

### Versioning

1. **Semantic Versioning** - Strictly follow MAJOR.MINOR.PATCH
2. **Backwards Compatibility** - Breaking changes = major version bump
3. **Release Notes** - Document what changed in each version
4. **Testing** - Validate each version before publishing
5. **Deprecation Path** - Plan for end-of-life before release

### Documentation

1. **README** - Clear overview and usage examples
2. **Examples** - Multiple realistic use cases
3. **Inline Comments** - Explain complex configurations
4. **Input/Output Docs** - Describe every variable
5. **Troubleshooting** - Common issues and solutions

### Publishing Workflow

1. **Develop** - Create and test module locally
2. **Commit** - Add to version control
3. **Tag** - Create semantic version tag
4. **Automate** - CI/CD pipeline publishes to registry
5. **Validate** - Automated tests verify module
6. **Document** - Ensure all documentation is current

## Troubleshooting

### Common Issues

**Module not found after publishing:**
- Wait 30-60 seconds for registry propagation
- Verify organization spelling in source URL
- Check namespace and module name match exactly

**Version mismatch errors:**
- Ensure tag format is exactly `v1.0.0`
- Verify semantic versioning (no pre-release identifiers)
- Check Git tag is properly pushed to remote

**Permission denied accessing module:**
- Verify API token has registry:read scope
- Check organization membership
- Validate module namespace access policies

**Module source resolution fails:**
- Ensure Terraform Cloud credentials configured
- Verify `.terraformrc` has correct token
- Check organization name in source URL

## Migration from Public Registry

Strategy for moving modules from public to private registry:

1. **Identify modules** - List all used public modules
2. **Fork and customize** - Create internal versions
3. **Publish privately** - Publish to private registry with internal namespace
4. **Update configurations** - Change source URLs in configurations
5. **Test thoroughly** - Verify functionality with new sources
6. **Communicate** - Notify teams of registry migration
7. **Archive** - Keep public versions available briefly for reference

## Integration Patterns

### With VCS Workflow

```
Developer creates branch
    ↓
Commits module changes
    ↓
Creates pull request
    ↓
Tests and reviews
    ↓
Merges to main
    ↓
CI/CD pipeline tags v1.0.0
    ↓
Module auto-publishes to registry
    ↓
Available for use immediately
```

### With Workspace Updates

```
Workspace configuration updated
    ↓
New version constraint specified
    ↓
terraform init pulls new module version
    ↓
terraform plan shows resource changes
    ↓
terraform apply applies updates
```

This comprehensive approach to module and provider management enables organizations to establish a standardized, reusable, and well-governed infrastructure codebase while maintaining flexibility and ease of collaboration across teams.
