# Terraform: Introduction and Core Concepts

## What is Terraform?

Terraform is an infrastructure-as-code tool created by HashiCorp that enables teams to define, provision, and manage cloud and on-premises resources through human-readable configuration files.

## Three-Stage Workflow

1. **Write** - Define infrastructure resources across multiple cloud providers
2. **Plan** - Terraform generates an execution plan showing proposed changes
3. **Apply** - Execute the plan to create, update, or destroy resources

## Key Features

- Works with thousands of providers including AWS, Azure, GCP, Kubernetes, and GitHub
- Uses a declarative approach where you specify desired end-state rather than step-by-step instructions
- Maintains a state file as a "source of truth for your environment"
- Supports reusable modules for standardized configurations
- Integrates with version control systems for team collaboration

## Main Use Cases

- Managing low-level infrastructure (compute, storage, networking)
- Managing high-level components (DNS entries, SaaS features)
- Multi-cloud deployments
- Infrastructure versioning and change tracking
- Team-based infrastructure management via HCP Terraform

## How It Works

Terraform interacts with cloud platforms and services through their APIs. The tool builds a dependency graph to intelligently create or modify resources in parallel, enabling efficient provisioning while respecting resource relationships.

## Configuration Language Characteristics

Terraform employs a **declarative approach**, describing intended infrastructure states rather than step-by-step procedures. The ordering of blocks and files generally doesn't affect outcomes—Terraform determines execution order based on explicit and implicit dependencies between resources.

This design philosophy makes configurations readable, maintainable, and predictable compared to imperative alternatives.
