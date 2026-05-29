# Integrate HashiCorp Vault with Terraform

**Duration**: 18 minutes | **Edition**: Enterprise | **Difficulty**: Advanced

## Overview

This validated pattern provides a comprehensive approach for integrating HashiCorp Vault with Terraform to manage secrets, credentials, and sensitive data securely. The pattern addresses the critical need for secure secrets management in infrastructure-as-code workflows while eliminating hardcoded credentials and improving security posture.

## Problem Statement

Organizations managing infrastructure with Terraform face significant security challenges:
- Hardcoded secrets in configuration files
- Credentials stored in version control
- Manual credential rotation processes
- Lack of audit trails for secret access
- Credential sprawl across teams and projects
- Compliance and regulatory requirements
- Limited secret lifecycle management
- Security risks from exposed credentials

HashiCorp Vault provides centralized secrets management, dynamic credentials, encryption-as-a-service, and comprehensive audit logging, making it an ideal complement to Terraform workflows.

## Key Benefits of Vault Integration

### Security Enhancement
- **Dynamic Secrets**: Generate credentials on-demand with automatic expiration
- **Encryption**: Encrypt sensitive data before storing in Terraform state
- **Access Control**: Fine-grained policies for secret access
- **Audit Logging**: Complete audit trail of all secret access

### Operational Efficiency
- **Automated Rotation**: Automatic credential rotation without manual intervention
- **Centralized Management**: Single source of truth for all secrets
- **Self-Service**: Teams can access secrets without security team involvement
- **Reduced Sprawl**: Eliminate credential duplication across systems

### Compliance
- **Audit Trails**: Detailed logs for compliance reporting
- **Policy Enforcement**: Automated policy-based access control
- **Secret Versioning**: Track all secret changes over time
- **Compliance Reports**: Generate compliance documentation automatically

## Architecture Overview

### Core Components

**HashiCorp Vault**:
- Central secrets management system
- Provides dynamic secrets, encryption, and access control
- Supports multiple authentication backends
- Offers various secret engines (AWS, Azure, GCP, databases, etc.)

**Terraform Vault Provider**:
- Enables Terraform to interact with Vault
- Reads secrets from Vault
- Manages Vault configuration (optional)
- Supports multiple authentication methods

**Integration Patterns**:
1. **Read-Only Consumer**: Terraform reads secrets from Vault
2. **Vault Manager**: Terraform manages Vault configuration
3. **Dynamic Credentials**: Generate cloud provider credentials dynamically
4. **Encrypted State**: Use Vault for state file encryption

## Prerequisites

### Technical Requirements
- HashiCorp Vault cluster (Enterprise or Open Source)
- Terraform CLI installed (version 1.0+)
- Network access to Vault cluster
- Understanding of Vault concepts (policies, auth methods, secret engines)

### Access Requirements
- Vault authentication credentials (token, AppRole, etc.)
- Appropriate Vault policies for secret access
- Cloud provider permissions (for dynamic secrets)
- Terraform state backend configured

### Knowledge Requirements
- Terraform fundamentals
- Basic Vault concepts and operations
- Understanding of authentication and authorization
- Cloud provider IAM concepts (for dynamic credentials)

## Authentication Methods

### Method 1: Vault Token Authentication

**Use Case**: Development environments, CI/CD pipelines

**Configuration**:
```hcl
provider "vault" {
  address = "https://vault.example.com:8200"
  token   = var.vault_token  # Never hardcode tokens
}
```

**Best Practices**:
- Store token in environment variable: `VAULT_TOKEN`
- Use short-lived tokens
- Rotate tokens regularly
- Never commit tokens to version control

### Method 2: AppRole Authentication

**Use Case**: Production environments, automated systems

**Configuration**:
```hcl
provider "vault" {
  address = "https://vault.example.com:8200"

  auth_login {
    path = "auth/approle/login"

    parameters = {
      role_id   = var.vault_role_id
      secret_id = var.vault_secret_id
    }
  }
}
```

**Benefits**:
- Machine-oriented authentication
- Secret IDs can have limited use counts
- Role-based access control
- Suitable for automation

### Method 3: Cloud Provider Authentication

**AWS Example**:
```hcl
provider "vault" {
  address = "https://vault.example.com:8200"

  auth_login {
    path = "auth/aws/login"

    parameters = {
      role = "terraform-role"
      aws_iam_auth_type = "iam"
    }
  }
}
```

**Benefits**:
- No credential management needed
- Leverages cloud IAM
- Suitable for cloud-native deployments
- Automatic credential lifecycle

### Method 4: Kubernetes Authentication

**Use Case**: Terraform running in Kubernetes

**Configuration**:
```hcl
provider "vault" {
  address = "https://vault.example.com:8200"

  auth_login {
    path = "auth/kubernetes/login"

    parameters = {
      role = "terraform-role"
      jwt  = file("/var/run/secrets/kubernetes.io/serviceaccount/token")
    }
  }
}
```

## Integration Patterns

### Pattern 1: Reading Static Secrets

**Use Case**: Retrieve existing secrets from Vault

**Implementation**:
```hcl
# Read a secret from KV v2 engine
data "vault_kv_secret_v2" "database" {
  mount = "secret"
  name  = "database/production"
}

# Use the secret in Terraform resources
resource "aws_db_instance" "main" {
  engine         = "postgres"
  instance_class = "db.t3.micro"

  username = data.vault_kv_secret_v2.database.data["username"]
  password = data.vault_kv_secret_v2.database.data["password"]
}
```

**Best Practices**:
- Use specific secret paths
- Implement least-privilege access
- Version your secrets (KV v2)
- Document required secret structure

### Pattern 2: Dynamic AWS Credentials

**Use Case**: Generate temporary AWS credentials for Terraform

**Vault Configuration**:
```hcl
# Configure AWS secrets engine in Vault
resource "vault_aws_secret_backend" "aws" {
  access_key = var.aws_access_key
  secret_key = var.aws_secret_key
  region     = "us-east-1"
}

resource "vault_aws_secret_backend_role" "terraform" {
  backend         = vault_aws_secret_backend.aws.path
  name            = "terraform-deployer"
  credential_type = "iam_user"

  policy_document = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = "ec2:*"
      Resource = "*"
    }]
  })
}
```

**Usage in Terraform**:
```hcl
data "vault_aws_access_credentials" "terraform" {
  backend = "aws"
  role    = "terraform-deployer"
  type    = "creds"
}

provider "aws" {
  region     = "us-east-1"
  access_key = data.vault_aws_access_credentials.terraform.access_key
  secret_key = data.vault_aws_access_credentials.terraform.secret_key
}
```

**Benefits**:
- Credentials expire automatically
- No long-lived credentials
- Audit trail of credential usage
- Automatic credential rotation

### Pattern 3: Database Dynamic Credentials

**Use Case**: Generate temporary database credentials

**Vault Configuration**:
```hcl
resource "vault_database_secrets_mount" "postgres" {
  path = "database"

  postgresql {
    name              = "production-postgres"
    connection_url    = "postgresql://{{username}}:{{password}}@postgres.example.com:5432/mydb"
    username          = var.postgres_admin_user
    password          = var.postgres_admin_password
    allowed_roles     = ["terraform-role"]
  }
}

resource "vault_database_secret_backend_role" "terraform" {
  backend = vault_database_secrets_mount.postgres.path
  name    = "terraform-role"
  db_name = vault_database_secrets_mount.postgres.postgresql[0].name

  creation_statements = [
    "CREATE ROLE \"{{name}}\" WITH LOGIN PASSWORD '{{password}}' VALID UNTIL '{{expiration}}';",
    "GRANT SELECT, INSERT, UPDATE ON ALL TABLES IN SCHEMA public TO \"{{name}}\";"
  ]

  default_ttl = 3600
  max_ttl     = 7200
}
```

**Usage**:
```hcl
data "vault_database_credentials" "terraform" {
  backend = "database"
  role    = "terraform-role"
}

provider "postgresql" {
  host     = "postgres.example.com"
  username = data.vault_database_credentials.terraform.username
  password = data.vault_database_credentials.terraform.password
}
```

### Pattern 4: Encryption as a Service

**Use Case**: Encrypt sensitive data in Terraform state

**Implementation**:
```hcl
# Enable transit engine for encryption
resource "vault_mount" "transit" {
  path = "transit"
  type = "transit"
}

resource "vault_transit_secret_backend_key" "terraform" {
  backend = vault_mount.transit.path
  name    = "terraform-encryption"
}

# Encrypt sensitive data
data "vault_transit_encrypt" "sensitive_data" {
  backend   = vault_mount.transit.path
  key       = vault_transit_secret_backend_key.terraform.name
  plaintext = base64encode("sensitive-value")
}

# Store encrypted value
resource "aws_ssm_parameter" "encrypted" {
  name  = "/myapp/encrypted-config"
  type  = "String"
  value = data.vault_transit_encrypt.sensitive_data.ciphertext
}
```

**Benefits**:
- Sensitive data encrypted at rest
- Centralized encryption key management
- Key rotation capabilities
- Audit trail of encryption operations

## Workflow Integration

### Development Workflow

**Step 1: Local Development**
```bash
# Authenticate to Vault
export VAULT_ADDR="https://vault.example.com:8200"
vault login -method=userpass username=developer

# Run Terraform with Vault integration
terraform plan
```

**Step 2: Testing**
```bash
# Verify secret access
terraform plan | grep -i "vault"

# Check for hardcoded secrets
grep -r "password\|secret\|token" *.tf
```

### CI/CD Pipeline Integration

**GitHub Actions Example**:
```yaml
name: Terraform Deploy
on: [push]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2

      - name: Import Secrets from Vault
        uses: hashicorp/vault-action@v2
        with:
          url: https://vault.example.com:8200
          method: approle
          roleId: ${{ secrets.VAULT_ROLE_ID }}
          secretId: ${{ secrets.VAULT_SECRET_ID }}
          secrets: |
            secret/data/terraform/aws access_key | AWS_ACCESS_KEY_ID ;
            secret/data/terraform/aws secret_key | AWS_SECRET_ACCESS_KEY

      - name: Terraform Init
        run: terraform init

      - name: Terraform Apply
        run: terraform apply -auto-approve
```

**GitLab CI Example**:
```yaml
terraform_deploy:
  stage: deploy
  image: hashicorp/terraform:latest
  before_script:
    - export VAULT_ADDR="https://vault.example.com:8200"
    - export VAULT_TOKEN=$(vault write -field=token auth/approle/login role_id=$VAULT_ROLE_ID secret_id=$VAULT_SECRET_ID)
  script:
    - terraform init
    - terraform apply -auto-approve
  only:
    - main
```

## Security Best Practices

### Principle of Least Privilege

**Vault Policy Example**:
```hcl
# Terraform read-only policy
path "secret/data/terraform/*" {
  capabilities = ["read"]
}

path "aws/creds/terraform-deployer" {
  capabilities = ["read"]
}

path "database/creds/terraform-role" {
  capabilities = ["read"]
}

# Deny all other paths
path "*" {
  capabilities = ["deny"]
}
```

### Token Management

**Best Practices**:
- Use short TTLs for tokens (1-24 hours)
- Implement token renewal in long-running processes
- Use periodic tokens for ongoing operations
- Revoke tokens when no longer needed
- Never log or print tokens

**Token Renewal**:
```hcl
# Configure provider with token renewal
provider "vault" {
  address = "https://vault.example.com:8200"
  token   = var.vault_token

  # Skip TLS verification for development only
  skip_tls_verify = var.vault_skip_tls

  # Token renewal
  max_lease_ttl_seconds = 1200
}
```

### Secret Rotation

**Automated Rotation Strategy**:
1. Configure automatic rotation in Vault
2. Use dynamic secrets where possible
3. Implement rotation policies
4. Monitor rotation failures
5. Test rotation procedures regularly

### Network Security

**Configuration**:
- Use TLS for all Vault communications
- Implement network segmentation
- Use private networks for Vault access
- Configure firewall rules
- Enable Vault audit logging

## State Management Considerations

### Sensitive Data in State

**Challenge**: Terraform state may contain sensitive data from Vault

**Solutions**:

**1. Remote State with Encryption**:
```hcl
terraform {
  backend "s3" {
    bucket         = "terraform-state"
    key            = "production/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    kms_key_id     = "arn:aws:kms:us-east-1:ACCOUNT:key/KEY-ID"
  }
}
```

**2. Vault Transit Backend** (Custom):
```hcl
# Use Vault transit engine for state encryption
terraform {
  backend "http" {
    address = "https://vault.example.com:8200/v1/terraform/state"
    lock_address = "https://vault.example.com:8200/v1/terraform/lock"
    unlock_address = "https://vault.example.com:8200/v1/terraform/unlock"
  }
}
```

**3. Minimize Sensitive Data Exposure**:
```hcl
# Mark outputs as sensitive
output "database_password" {
  value     = data.vault_kv_secret_v2.database.data["password"]
  sensitive = true
}

# Use sensitive variable
variable "vault_token" {
  type      = string
  sensitive = true
}
```

## Common Challenges and Solutions

### Challenge 1: Token Expiration During Long Runs

**Problem**: Vault token expires during lengthy Terraform operations

**Solution**:
```hcl
# Use renewable tokens with longer TTLs
# Or implement AppRole authentication
provider "vault" {
  auth_login {
    path = "auth/approle/login"
    parameters = {
      role_id   = var.vault_role_id
      secret_id = var.vault_secret_id
    }
  }
}
```

### Challenge 2: Vault Unavailability

**Problem**: Vault is unreachable during Terraform execution

**Solution**:
- Implement retry logic in CI/CD pipelines
- Use Vault replication for high availability
- Maintain fallback credentials for emergencies (secured)
- Configure appropriate health checks

### Challenge 3: Secret Structure Mismatch

**Problem**: Secret structure in Vault doesn't match Terraform expectations

**Solution**:
```hcl
# Document expected secret structure
# secret/terraform/aws should contain:
# {
#   "access_key": "AKIAIOSFODNN7EXAMPLE",
#   "secret_key": "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"
# }

locals {
  aws_creds = data.vault_kv_secret_v2.aws.data

  # Validate required keys exist
  access_key = lookup(local.aws_creds, "access_key", null)
  secret_key = lookup(local.aws_creds, "secret_key", null)
}

# Fail fast if secrets missing
resource "null_resource" "validate_secrets" {
  lifecycle {
    precondition {
      condition     = local.access_key != null && local.secret_key != null
      error_message = "Required AWS credentials not found in Vault"
    }
  }
}
```

### Challenge 4: Audit and Compliance

**Problem**: Need detailed audit trails of secret access

**Solution**:
- Enable Vault audit logging
- Configure log aggregation
- Implement monitoring alerts
- Regular audit reviews

**Vault Audit Configuration**:
```bash
# Enable file audit device
vault audit enable file file_path=/vault/logs/audit.log

# Enable syslog audit device
vault audit enable syslog tag="vault" facility="AUTH"
```

## Testing and Validation

### Pre-Deployment Testing

**Validate Vault Connectivity**:
```bash
# Test Vault access
vault status

# List accessible secrets
vault kv list secret/terraform

# Read a test secret
vault kv get secret/terraform/test
```

**Terraform Validation**:
```bash
# Validate configuration
terraform validate

# Check for sensitive data exposure
terraform plan | grep -i "sensitive"

# Verify secret references
terraform state list | grep vault
```

### Integration Testing

**Test Script Example**:
```bash
#!/bin/bash
set -e

echo "Testing Vault integration..."

# Test authentication
export VAULT_ADDR="https://vault.example.com:8200"
vault login -method=approle role_id=$ROLE_ID secret_id=$SECRET_ID

# Test secret access
vault kv get secret/terraform/aws

# Test Terraform plan
terraform init
terraform plan -out=tfplan

# Verify no real secrets in plan file
if grep -q "AKIA" tfplan; then
  echo "ERROR: AWS credentials found in plan file"
  exit 1
fi

echo "Tests passed!"
```

## Monitoring and Observability

### Key Metrics to Monitor

**Vault Metrics**:
- Token TTL and renewal success rate
- Secret access frequency
- Authentication failures
- API response times
- Secret engine performance

**Terraform Metrics**:
- Plan/apply duration
- Secret read latency
- Failure rates
- State operation timing

### Alerting Strategy

**Critical Alerts**:
- Vault cluster unavailability
- Authentication failures exceeding threshold
- Token expiration without renewal
- Unusual secret access patterns

**Warning Alerts**:
- Increasing secret read latency
- Token approaching expiration
- Vault policy violations
- Secret rotation failures

## Migration Path

### Migrating from Hardcoded Secrets

**Phase 1: Assessment**
1. Identify all hardcoded secrets
2. Catalog secret types and usage
3. Define secret naming convention
4. Plan Vault secret structure

**Phase 2: Vault Setup**
1. Install and configure Vault
2. Enable required secret engines
3. Create policies and roles
4. Migrate secrets to Vault

**Phase 3: Terraform Update**
1. Add Vault provider configuration
2. Replace hardcoded values with Vault data sources
3. Test in non-production
4. Update CI/CD pipelines

**Phase 4: Validation**
1. Verify all secrets retrieved from Vault
2. Test rotation procedures
3. Validate audit logs
4. Train team on new workflow

## Best Practices Summary

1. **Never Hardcode Secrets**: Always use Vault data sources
2. **Use Dynamic Secrets**: Prefer dynamic over static secrets
3. **Implement Least Privilege**: Grant minimal necessary permissions
4. **Rotate Regularly**: Automate secret rotation where possible
5. **Audit Everything**: Enable comprehensive audit logging
6. **Test Thoroughly**: Validate Vault integration in non-production
7. **Document Secret Structure**: Clearly document expected secret formats
8. **Monitor Actively**: Set up monitoring and alerting
9. **Plan for Failures**: Implement retry logic and fallbacks
10. **Train Teams**: Ensure all team members understand Vault workflows

## Key Takeaways

- Vault integration significantly improves security posture
- Dynamic secrets eliminate long-lived credential risks
- Multiple authentication methods support various use cases
- Proper planning prevents common pitfalls
- Audit logging provides compliance and troubleshooting capabilities
- State management requires special consideration
- CI/CD integration is straightforward with proper setup
- Testing and monitoring are critical for success
- Migration from hardcoded secrets is achievable in phases
- Team training is essential for successful adoption

## Next Steps

1. Set up Vault cluster (or use HCP Vault)
2. Configure authentication method for your environment
3. Enable required secret engines
4. Create Vault policies for Terraform access
5. Update Terraform configurations to use Vault provider
6. Test integration in development environment
7. Update CI/CD pipelines
8. Migrate secrets from hardcoded values
9. Implement monitoring and alerting
10. Train team on new workflows
11. Document procedures and runbooks
12. Perform regular security audits
