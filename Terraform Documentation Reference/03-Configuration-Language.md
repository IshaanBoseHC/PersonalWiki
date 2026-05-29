# Terraform Configuration Language

## Core Elements

### Resources
The primary focus of Terraform language. Resources represent infrastructure objects you want to create and manage.

**Structure:**
- Resource type (determined by provider)
- Local name for reference
- Arguments that configure the resource's behavior

**Key Meta-Arguments:**
- `count` — Create multiple resource instances
- `for_each` — Iterate over collections to create resources
- `depends_on` — Explicitly define resource dependencies
- `lifecycle` — Control creation, updating, and destruction behavior
- `provider` — Specify which provider configuration to use
- `providers` — Pass multiple provider configurations (for modules)

### Variables
Enable parameterization, allowing values to be passed into configurations rather than hardcoded.

### Data Sources
Query and retrieve infrastructure information without creating new resources.

### Outputs
Expose values from your configuration for external use or display.

### Modules
Package reusable configuration blocks for organizational and reuse purposes.

## Syntax Basics

### Blocks
Containers for other content that usually represent the configuration of some kind of object, like a resource.

### Arguments
Assignments that pair names with values within blocks.

### Expressions
Representations of values, whether literal or derived through references and combinations.

## Expressions Overview

### Core Concept
Expressions refer to or compute values within a configuration, ranging from simple literals to complex operations.

### Key Expression Types

**References**: Access named values such as variables and resource attributes.

**Operators**: Support arithmetic, comparison, and logical operations.

**Functions**: Built-in functions for:
- String manipulation
- Collection operations
- Encoding/decoding
- Date/time calculations
- Cryptographic hashing

**Conditionals**: Ternary syntax `condition ? true_value : false_value`

**For Expressions**: Transform data types, e.g., `[for s in var.list : upper(s)]`

**Splat Expressions**: Extract collections using syntax like `var.list[*].id`

**Dynamic Blocks**: Create multiple repeatable nested blocks programmatically.

## Resource Lifecycle

When you apply a configuration, Terraform:
- Creates new resources
- Destroys resources no longer in configuration
- Updates changed resources in-place when possible
- Recreates resources that can't be updated due to API limitations
- Synchronizes the state file with actual infrastructure
