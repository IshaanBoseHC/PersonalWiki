# Deploy Azure Landing Zone with Terraform

**Duration**: 35 minutes | **Edition**: Open Source | **Difficulty**: Advanced

## Overview

This validated pattern provides a comprehensive framework for deploying an Azure Landing Zone using Terraform, following Microsoft's Cloud Adoption Framework (CAF) best practices. The pattern addresses the foundational infrastructure setup required for enterprise Azure deployments, including management groups, subscriptions, policies, networking, identity, and governance.

## Problem Statement

Organizations moving to Azure face complex infrastructure challenges:
- Lack of consistent governance and security baselines
- Complexity in multi-subscription management
- Absence of centralized identity and access management
- Inconsistent networking and connectivity patterns
- Difficulty enforcing compliance and regulatory requirements
- Manual processes leading to configuration drift
- Limited scalability for future growth
- Unclear separation of concerns between workloads

Without a well-architected landing zone:
- Security vulnerabilities and compliance gaps emerge
- Operational complexity increases exponentially
- Costs become difficult to track and optimize
- Teams struggle with inconsistent patterns
- Scalability challenges arise as adoption grows
- Recovery and disaster response capabilities are limited

## Key Concepts

### Azure Landing Zone Architecture

**Core Components**:

```
Enterprise Scale Landing Zone
├── Management Groups (Organizational hierarchy)
├── Subscriptions (Workload isolation)
├── Policy Definitions (Governance and compliance)
├── Role Assignments (Identity and access)
├── Hub-Spoke Network (Connectivity)
├── Management and Monitoring (Observability)
└── Security Center (Security posture)
```

### Management Group Hierarchy

```
Root Management Group
├── Platform
│   ├── Management (Monitoring, logs, automation)
│   ├── Connectivity (Hub network, VPN/ExpressRoute)
│   └── Identity (AD DS, privileged access)
└── Landing Zones
    ├── Corp (Internal workloads with connectivity)
    └── Online (External-facing applications)
```

### Design Principles

**Subscription Democratization**: Enable application teams to provision their own subscriptions

**Policy-Driven Governance**: Automated compliance through Azure Policy

**Single Control Plane**: Unified management through Azure Resource Manager

**Application-Centric**: Design around application lifecycle and team autonomy

**Hybrid Integration**: Seamless on-premises and cloud integration

## Prerequisites

### Technical Requirements
- Terraform CLI (1.0+)
- Azure CLI installed and configured
- Azure subscription with appropriate permissions
- Version control system (Git)
- Understanding of Azure Resource Manager

### Access Requirements
- Azure Active Directory Global Administrator or Owner permissions
- Permissions to create management groups
- Ability to create and manage subscriptions
- Rights to create service principals
- Policy assignment permissions

### Knowledge Requirements
- Azure fundamentals and services
- Terraform basics and Azure provider
- Networking concepts (VNet, subnets, routing)
- Azure Policy and RBAC
- Azure Active Directory concepts

## Landing Zone Components

### Component 1: Management Groups

**Purpose**: Organize subscriptions into hierarchical structure for governance

**Terraform Implementation**:
```hcl
# management_groups.tf
resource "azurerm_management_group" "root" {
  display_name = var.root_management_group_name

  lifecycle {
    prevent_destroy = true
  }
}

resource "azurerm_management_group" "platform" {
  display_name               = "Platform"
  parent_management_group_id = azurerm_management_group.root.id
}

resource "azurerm_management_group" "management" {
  display_name               = "Management"
  parent_management_group_id = azurerm_management_group.platform.id
}

resource "azurerm_management_group" "connectivity" {
  display_name               = "Connectivity"
  parent_management_group_id = azurerm_management_group.platform.id
}

resource "azurerm_management_group" "identity" {
  display_name               = "Identity"
  parent_management_group_id = azurerm_management_group.platform.id
}

resource "azurerm_management_group" "landing_zones" {
  display_name               = "Landing Zones"
  parent_management_group_id = azurerm_management_group.root.id
}

resource "azurerm_management_group" "corp" {
  display_name               = "Corp"
  parent_management_group_id = azurerm_management_group.landing_zones.id
}

resource "azurerm_management_group" "online" {
  display_name               = "Online"
  parent_management_group_id = azurerm_management_group.landing_zones.id
}

# Subscription associations
resource "azurerm_management_group_subscription_association" "management" {
  management_group_id = azurerm_management_group.management.id
  subscription_id     = var.management_subscription_id
}

resource "azurerm_management_group_subscription_association" "connectivity" {
  management_group_id = azurerm_management_group.connectivity.id
  subscription_id     = var.connectivity_subscription_id
}
```

### Component 2: Azure Policies

**Purpose**: Enforce organizational standards and assess compliance

**Policy Definitions**:
```hcl
# policies.tf

# Require tags on resources
resource "azurerm_policy_definition" "require_tags" {
  name         = "require-tags"
  policy_type  = "Custom"
  mode         = "Indexed"
  display_name = "Require specific tags on resources"

  metadata = jsonencode({
    category = "Tags"
  })

  policy_rule = jsonencode({
    if = {
      allOf = [
        {
          field  = "type"
          equals = "Microsoft.Resources/subscriptions/resourceGroups"
        },
        {
          anyOf = [
            {
              field  = "tags['Environment']"
              exists = false
            },
            {
              field  = "tags['CostCenter']"
              exists = false
            },
            {
              field  = "tags['Owner']"
              exists = false
            }
          ]
        }
      ]
    }
    then = {
      effect = "deny"
    }
  })
}

# Enforce encryption at rest
resource "azurerm_policy_definition" "enforce_encryption" {
  name         = "enforce-storage-encryption"
  policy_type  = "Custom"
  mode         = "All"
  display_name = "Enforce encryption for storage accounts"

  policy_rule = jsonencode({
    if = {
      allOf = [
        {
          field  = "type"
          equals = "Microsoft.Storage/storageAccounts"
        },
        {
          field  = "Microsoft.Storage/storageAccounts/enableBlobEncryption"
          equals = false
        }
      ]
    }
    then = {
      effect = "deny"
    }
  })
}

# Allowed locations policy
resource "azurerm_policy_definition" "allowed_locations" {
  name         = "allowed-locations"
  policy_type  = "Custom"
  mode         = "All"
  display_name = "Allowed locations for resources"

  parameters = jsonencode({
    allowedLocations = {
      type = "Array"
      metadata = {
        description = "The list of allowed locations for resources"
        displayName = "Allowed locations"
      }
    }
  })

  policy_rule = jsonencode({
    if = {
      not = {
        field = "location"
        in    = "[parameters('allowedLocations')]"
      }
    }
    then = {
      effect = "deny"
    }
  })
}

# Policy assignments
resource "azurerm_management_group_policy_assignment" "require_tags" {
  name                 = "require-tags-assignment"
  management_group_id  = azurerm_management_group.landing_zones.id
  policy_definition_id = azurerm_policy_definition.require_tags.id
  display_name         = "Require tags on all resources"
  enforce              = true
}

resource "azurerm_management_group_policy_assignment" "allowed_locations" {
  name                 = "allowed-locations"
  management_group_id  = azurerm_management_group.root.id
  policy_definition_id = azurerm_policy_definition.allowed_locations.id
  display_name         = "Restrict resource locations"

  parameters = jsonencode({
    allowedLocations = {
      value = var.allowed_azure_regions
    }
  })
}

# Azure Security Benchmark initiative
resource "azurerm_management_group_policy_assignment" "security_benchmark" {
  name                 = "azure-security-benchmark"
  management_group_id  = azurerm_management_group.root.id
  policy_definition_id = "/providers/Microsoft.Authorization/policySetDefinitions/1f3afdf9-d0c9-4c3d-847f-89da613e70a8"
  display_name         = "Azure Security Benchmark"
  enforce              = true
}
```

### Component 3: Hub Network Architecture

**Purpose**: Centralized connectivity and shared services

**Hub Network Implementation**:
```hcl
# hub_network.tf

# Hub Virtual Network
resource "azurerm_virtual_network" "hub" {
  name                = "${var.prefix}-hub-vnet"
  location            = var.location
  resource_group_name = azurerm_resource_group.connectivity.name
  address_space       = [var.hub_vnet_address_space]

  tags = merge(
    var.default_tags,
    {
      Purpose = "Hub Network"
    }
  )
}

# Subnets in Hub
resource "azurerm_subnet" "gateway_subnet" {
  name                 = "GatewaySubnet"
  resource_group_name  = azurerm_resource_group.connectivity.name
  virtual_network_name = azurerm_virtual_network.hub.name
  address_prefixes     = [var.gateway_subnet_address_prefix]
}

resource "azurerm_subnet" "firewall_subnet" {
  name                 = "AzureFirewallSubnet"
  resource_group_name  = azurerm_resource_group.connectivity.name
  virtual_network_name = azurerm_virtual_network.hub.name
  address_prefixes     = [var.firewall_subnet_address_prefix]
}

resource "azurerm_subnet" "bastion_subnet" {
  name                 = "AzureBastionSubnet"
  resource_group_name  = azurerm_resource_group.connectivity.name
  virtual_network_name = azurerm_virtual_network.hub.name
  address_prefixes     = [var.bastion_subnet_address_prefix]
}

# Azure Firewall
resource "azurerm_public_ip" "firewall" {
  name                = "${var.prefix}-firewall-pip"
  location            = var.location
  resource_group_name = azurerm_resource_group.connectivity.name
  allocation_method   = "Static"
  sku                 = "Standard"
}

resource "azurerm_firewall" "hub" {
  name                = "${var.prefix}-firewall"
  location            = var.location
  resource_group_name = azurerm_resource_group.connectivity.name
  sku_name            = "AZFW_VNet"
  sku_tier            = "Standard"

  ip_configuration {
    name                 = "configuration"
    subnet_id            = azurerm_subnet.firewall_subnet.id
    public_ip_address_id = azurerm_public_ip.firewall.id
  }
}

# Azure Bastion
resource "azurerm_public_ip" "bastion" {
  name                = "${var.prefix}-bastion-pip"
  location            = var.location
  resource_group_name = azurerm_resource_group.connectivity.name
  allocation_method   = "Static"
  sku                 = "Standard"
}

resource "azurerm_bastion_host" "hub" {
  name                = "${var.prefix}-bastion"
  location            = var.location
  resource_group_name = azurerm_resource_group.connectivity.name

  ip_configuration {
    name                 = "configuration"
    subnet_id            = azurerm_subnet.bastion_subnet.id
    public_ip_address_id = azurerm_public_ip.bastion.id
  }
}

# VPN Gateway (optional)
resource "azurerm_public_ip" "vpn_gateway" {
  count               = var.enable_vpn_gateway ? 1 : 0
  name                = "${var.prefix}-vpn-gateway-pip"
  location            = var.location
  resource_group_name = azurerm_resource_group.connectivity.name
  allocation_method   = "Static"
  sku                 = "Standard"
}

resource "azurerm_virtual_network_gateway" "vpn" {
  count               = var.enable_vpn_gateway ? 1 : 0
  name                = "${var.prefix}-vpn-gateway"
  location            = var.location
  resource_group_name = azurerm_resource_group.connectivity.name

  type     = "Vpn"
  vpn_type = "RouteBased"

  active_active = false
  enable_bgp    = true
  sku           = "VpnGw2"

  ip_configuration {
    name                          = "vnetGatewayConfig"
    public_ip_address_id          = azurerm_public_ip.vpn_gateway[0].id
    private_ip_address_allocation = "Dynamic"
    subnet_id                     = azurerm_subnet.gateway_subnet.id
  }
}
```

### Component 4: Spoke Networks

**Purpose**: Isolated workload networks with hub connectivity

**Spoke Network Module** (`modules/spoke-network/main.tf`):
```hcl
resource "azurerm_virtual_network" "spoke" {
  name                = "${var.spoke_name}-vnet"
  location            = var.location
  resource_group_name = var.resource_group_name
  address_space       = [var.address_space]

  tags = var.tags
}

resource "azurerm_subnet" "workload" {
  name                 = "workload-subnet"
  resource_group_name  = var.resource_group_name
  virtual_network_name = azurerm_virtual_network.spoke.name
  address_prefixes     = [var.workload_subnet_address_prefix]

  service_endpoints = var.service_endpoints
}

# VNet Peering to Hub
resource "azurerm_virtual_network_peering" "spoke_to_hub" {
  name                         = "${var.spoke_name}-to-hub"
  resource_group_name          = var.resource_group_name
  virtual_network_name         = azurerm_virtual_network.spoke.name
  remote_virtual_network_id    = var.hub_vnet_id
  allow_virtual_network_access = true
  allow_forwarded_traffic      = true
  allow_gateway_transit        = false
  use_remote_gateways          = var.use_remote_gateway
}

resource "azurerm_virtual_network_peering" "hub_to_spoke" {
  name                         = "hub-to-${var.spoke_name}"
  resource_group_name          = var.hub_resource_group_name
  virtual_network_name         = var.hub_vnet_name
  remote_virtual_network_id    = azurerm_virtual_network.spoke.id
  allow_virtual_network_access = true
  allow_forwarded_traffic      = true
  allow_gateway_transit        = true
  use_remote_gateways          = false
}

# Route Table for forced tunneling through firewall
resource "azurerm_route_table" "spoke" {
  name                          = "${var.spoke_name}-rt"
  location                      = var.location
  resource_group_name           = var.resource_group_name
  disable_bgp_route_propagation = false

  route {
    name                   = "default-via-firewall"
    address_prefix         = "0.0.0.0/0"
    next_hop_type          = "VirtualAppliance"
    next_hop_in_ip_address = var.firewall_private_ip
  }

  tags = var.tags
}

resource "azurerm_subnet_route_table_association" "workload" {
  subnet_id      = azurerm_subnet.workload.id
  route_table_id = azurerm_route_table.spoke.id
}

# Network Security Group
resource "azurerm_network_security_group" "spoke" {
  name                = "${var.spoke_name}-nsg"
  location            = var.location
  resource_group_name = var.resource_group_name

  tags = var.tags
}

resource "azurerm_subnet_network_security_group_association" "workload" {
  subnet_id                 = azurerm_subnet.workload.id
  network_security_group_id = azurerm_network_security_group.spoke.id
}

output "vnet_id" {
  value = azurerm_virtual_network.spoke.id
}

output "vnet_name" {
  value = azurerm_virtual_network.spoke.name
}

output "workload_subnet_id" {
  value = azurerm_subnet.workload.id
}
```

### Component 5: Management and Monitoring

**Purpose**: Centralized logging, monitoring, and automation

**Implementation**:
```hcl
# management.tf

# Log Analytics Workspace
resource "azurerm_log_analytics_workspace" "management" {
  name                = "${var.prefix}-law"
  location            = var.location
  resource_group_name = azurerm_resource_group.management.name
  sku                 = "PerGB2018"
  retention_in_days   = var.log_retention_days

  tags = var.default_tags
}

# Diagnostic Settings for Activity Logs
resource "azurerm_monitor_diagnostic_setting" "subscription" {
  name                       = "subscription-diagnostics"
  target_resource_id         = data.azurerm_subscription.current.id
  log_analytics_workspace_id = azurerm_log_analytics_workspace.management.id

  enabled_log {
    category = "Administrative"
  }

  enabled_log {
    category = "Security"
  }

  enabled_log {
    category = "Alert"
  }

  enabled_log {
    category = "Policy"
  }

  metric {
    category = "AllMetrics"
    enabled  = false
  }
}

# Azure Automation Account
resource "azurerm_automation_account" "management" {
  name                = "${var.prefix}-automation"
  location            = var.location
  resource_group_name = azurerm_resource_group.management.name
  sku_name            = "Basic"

  identity {
    type = "SystemAssigned"
  }

  tags = var.default_tags
}

# Link Automation Account to Log Analytics
resource "azurerm_log_analytics_linked_service" "automation" {
  resource_group_name = azurerm_resource_group.management.name
  workspace_id        = azurerm_log_analytics_workspace.management.id
  read_access_id      = azurerm_automation_account.management.id
}

# Azure Monitor Action Group
resource "azurerm_monitor_action_group" "operations" {
  name                = "${var.prefix}-operations-ag"
  resource_group_name = azurerm_resource_group.management.name
  short_name          = "ops"

  email_receiver {
    name          = "operations-team"
    email_address = var.operations_email
  }
}

# Azure Security Center
resource "azurerm_security_center_subscription_pricing" "defender_for_servers" {
  tier          = "Standard"
  resource_type = "VirtualMachines"
}

resource "azurerm_security_center_subscription_pricing" "defender_for_storage" {
  tier          = "Standard"
  resource_type = "StorageAccounts"
}

resource "azurerm_security_center_subscription_pricing" "defender_for_sql" {
  tier          = "Standard"
  resource_type = "SqlServers"
}

resource "azurerm_security_center_workspace" "management" {
  scope        = "/subscriptions/${data.azurerm_subscription.current.subscription_id}"
  workspace_id = azurerm_log_analytics_workspace.management.id
}

resource "azurerm_security_center_contact" "management" {
  email = var.security_contact_email
  phone = var.security_contact_phone

  alert_notifications = true
  alerts_to_admins    = true
}
```

### Component 6: Identity and Access Management

**Purpose**: RBAC and service principal management

**Implementation**:
```hcl
# rbac.tf

# Custom role for landing zone contributors
resource "azurerm_role_definition" "landing_zone_contributor" {
  name        = "Landing Zone Contributor"
  scope       = azurerm_management_group.landing_zones.id
  description = "Can manage resources within landing zone subscriptions"

  permissions {
    actions = [
      "*/read",
      "Microsoft.Resources/subscriptions/resourceGroups/*",
      "Microsoft.Compute/*",
      "Microsoft.Storage/*",
      "Microsoft.Network/*",
      "Microsoft.Sql/*",
    ]

    not_actions = [
      "Microsoft.Authorization/*/Delete",
      "Microsoft.Authorization/*/Write",
      "Microsoft.Authorization/elevateAccess/Action",
    ]
  }

  assignable_scopes = [
    azurerm_management_group.landing_zones.id,
  ]
}

# Platform team role assignment
resource "azurerm_role_assignment" "platform_team" {
  scope                = azurerm_management_group.platform.id
  role_definition_name = "Contributor"
  principal_id         = var.platform_team_group_id
}

# Security team role assignment
resource "azurerm_role_assignment" "security_team" {
  scope                = azurerm_management_group.root.id
  role_definition_name = "Security Admin"
  principal_id         = var.security_team_group_id
}

# Application team role assignments
resource "azurerm_role_assignment" "app_teams" {
  for_each = var.application_teams

  scope              = azurerm_management_group.corp.id
  role_definition_id = azurerm_role_definition.landing_zone_contributor.role_definition_resource_id
  principal_id       = each.value.group_id
}
```

## Deployment Process

### Phase 1: Bootstrap

**Initial Setup**:
```bash
#!/bin/bash
# bootstrap.sh - Initial landing zone setup

# Authenticate to Azure
az login

# Set subscription
az account set --subscription "Management Subscription"

# Create service principal for Terraform
az ad sp create-for-rbac \
  --name "terraform-landing-zone" \
  --role "Owner" \
  --scopes "/providers/Microsoft.Management/managementGroups/root"

# Create backend storage account
az group create \
  --name "terraform-state-rg" \
  --location "eastus"

az storage account create \
  --name "terraformstate${RANDOM}" \
  --resource-group "terraform-state-rg" \
  --location "eastus" \
  --sku Standard_LRS \
  --encryption-services blob

az storage container create \
  --name "tfstate" \
  --account-name "terraformstate${RANDOM}"
```

### Phase 2: Core Infrastructure

**Deployment Order**:
```hcl
# terraform.tf
terraform {
  required_version = ">= 1.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0"
    }
    azuread = {
      source  = "hashicorp/azuread"
      version = "~> 2.0"
    }
  }

  backend "azurerm" {
    resource_group_name  = "terraform-state-rg"
    storage_account_name = "terraformstateXXXXX"
    container_name       = "tfstate"
    key                  = "landing-zone.tfstate"
  }
}

provider "azurerm" {
  features {}
}
```

**Deployment Commands**:
```bash
# Initialize
terraform init

# Plan - Review carefully
terraform plan -out=landing-zone.tfplan

# Apply in stages
# Stage 1: Management Groups
terraform apply -target=azurerm_management_group.root
terraform apply -target=azurerm_management_group.platform
terraform apply -target=azurerm_management_group.landing_zones

# Stage 2: Policies
terraform apply -target=azurerm_policy_definition

# Stage 3: Core Infrastructure
terraform apply landing-zone.tfplan
```

### Phase 3: Spoke Deployment

**Spoke Configuration** (`environments/dev/main.tf`):
```hcl
module "dev_spoke" {
  source = "../../modules/spoke-network"

  spoke_name                      = "dev"
  location                        = var.location
  resource_group_name             = azurerm_resource_group.dev.name
  address_space                   = "10.1.0.0/16"
  workload_subnet_address_prefix  = "10.1.1.0/24"
  hub_vnet_id                     = data.terraform_remote_state.hub.outputs.hub_vnet_id
  hub_vnet_name                   = data.terraform_remote_state.hub.outputs.hub_vnet_name
  hub_resource_group_name         = data.terraform_remote_state.hub.outputs.hub_resource_group_name
  firewall_private_ip             = data.terraform_remote_state.hub.outputs.firewall_private_ip
  use_remote_gateway              = true

  service_endpoints = [
    "Microsoft.Storage",
    "Microsoft.Sql",
    "Microsoft.KeyVault"
  ]

  tags = {
    Environment = "Development"
    ManagedBy   = "Terraform"
  }
}
```

## Testing and Validation

### Compliance Testing

**Azure Policy Compliance Check**:
```bash
# Check policy compliance
az policy state list \
  --management-group "landing-zones" \
  --filter "complianceState eq 'NonCompliant'" \
  --query "[].{Policy:policyDefinitionName, Resource:resourceId, State:complianceState}" \
  --output table
```

### Network Connectivity Testing

**Test Script**:
```bash
#!/bin/bash
# test-connectivity.sh

# Test spoke-to-hub connectivity
echo "Testing spoke-to-hub connectivity..."
az network vnet peering list \
  --resource-group dev-spoke-rg \
  --vnet-name dev-vnet \
  --query "[].{Name:name, State:peeringState}" \
  --output table

# Test firewall routing
echo "Testing firewall routes..."
az network route-table route list \
  --resource-group dev-spoke-rg \
  --route-table-name dev-rt \
  --output table

# Test DNS resolution
echo "Testing DNS resolution..."
az network private-dns link vnet list \
  --resource-group connectivity-rg \
  --zone-name privatelink.database.windows.net \
  --output table
```

## Common Challenges and Solutions

### Challenge 1: Management Group Hierarchy Changes

**Problem**: Need to reorganize management group structure

**Solution**:
```hcl
# Use moved blocks to avoid recreation
moved {
  from = azurerm_management_group.old_structure
  to   = azurerm_management_group.new_structure
}

# Update parent relationships carefully
# Test in non-production first
```

### Challenge 2: Policy Assignment Conflicts

**Problem**: Conflicting policies cause resource deployment failures

**Solution**:
- Review policy assignments at each management group level
- Use policy exemptions for valid exceptions
- Test policies in non-production environments
- Implement gradual policy rollout

### Challenge 3: Networking Complexity

**Problem**: Complex routing and connectivity requirements

**Solution**:
- Document network topology clearly
- Use network diagrams
- Implement naming conventions
- Test connectivity thoroughly
- Monitor network performance

## Best Practices Summary

1. **Start Small**: Deploy incrementally, validate each phase
2. **Document Everything**: Maintain architecture diagrams and documentation
3. **Test Policies**: Validate policies in non-production first
4. **Automate Compliance**: Use Azure Policy for governance
5. **Monitor Continuously**: Implement comprehensive monitoring
6. **Plan for Scale**: Design for future growth
7. **Secure by Default**: Implement security controls from the start
8. **Cost Management**: Tag resources for cost tracking
9. **Disaster Recovery**: Plan and test recovery procedures
10. **Training**: Ensure teams understand landing zone concepts

## Key Takeaways

- Landing zones provide foundational infrastructure for Azure adoption
- Management groups enable hierarchical governance
- Azure Policy automates compliance enforcement
- Hub-spoke topology provides secure, scalable networking
- Phased deployment reduces risk
- Testing and validation are critical
- Documentation supports long-term maintenance
- Landing zones evolve with organizational needs
- Security and compliance are built-in, not added later
- Proper planning prevents future rework

## Next Steps

1. Review Microsoft Cloud Adoption Framework
2. Design management group hierarchy
3. Define governance requirements
4. Plan network topology
5. Set up Terraform backend
6. Deploy management groups and policies
7. Implement hub network
8. Deploy first spoke network
9. Validate connectivity and compliance
10. Document architecture and processes
11. Train platform teams
12. Onboard application teams
13. Implement monitoring and alerting
14. Regular review and optimization
