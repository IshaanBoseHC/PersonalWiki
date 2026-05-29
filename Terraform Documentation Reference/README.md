# Terraform Documentation Reference

This folder contains organized reference documentation for HashiCorp Terraform, created from [developer.hashicorp.com/terraform](https://developer.hashicorp.com/terraform) and the Validated Patterns collection.

## Contents

### Core Documentation

1. **[01-Introduction-and-Core-Concepts.md](./01-Introduction-and-Core-Concepts.md)**
   - What Terraform is and how it works
   - Three-stage workflow (Write, Plan, Apply)
   - Key features and use cases
   - Declarative approach concepts

2. **[02-CLI-Commands-Reference.md](./02-CLI-Commands-Reference.md)**
   - Complete CLI command reference
   - Core commands: init, plan, apply, destroy
   - Inspection commands: show, state, output, graph
   - Code management: fmt, validate, console
   - Detailed flags and options for each command

3. **[03-Configuration-Language.md](./03-Configuration-Language.md)**
   - Core language elements: resources, variables, data sources, outputs, modules
   - Syntax basics: blocks, arguments, expressions
   - Expression types and capabilities
   - Resource lifecycle management

4. **[04-State-Management.md](./04-State-Management.md)**
   - What state is and why it matters
   - State storage recommendations
   - State inspection and modification
   - Remote state and integration
   - Best practices for state management

5. **[05-Providers.md](./05-Providers.md)**
   - What providers are and how they work
   - Provider configuration mechanisms
   - Using multiple providers
   - Version constraints and best practices

6. **[06-Modules.md](./06-Modules.md)**
   - Module concepts and hierarchy
   - Root vs child modules
   - Module sources (local, registry, VCS, private)
   - Implementation workflow
   - Best practices for module development

7. **[07-HCP-Terraform.md](./07-HCP-Terraform.md)**
   - HCP Terraform (formerly Terraform Cloud) overview
   - Core features: state management, VCS integration, workspaces
   - Access controls and policy enforcement
   - Differences from CLI-only usage
   - Deployment models (SaaS vs Enterprise)

### Validated Patterns

8. **[08-Validated-Patterns-Overview.md](./08-Validated-Patterns-Overview.md)**
   - Complete overview of 12 validated patterns
   - Organized by category:
     - Migration & Modernization
     - Security & Credentials Management
     - Lifecycle & Maintenance
     - Infrastructure Architecture
     - Deployment Automation & Integration
   - Pattern selection guide and learning path

## How to Use This Reference

### Quick Command Lookup
Go to **02-CLI-Commands-Reference.md** for command syntax and flags.

### Understanding Concepts
Start with **01-Introduction-and-Core-Concepts.md** for fundamentals, then dive into specific topics.

### Solving Specific Problems
- **Migration challenges**: See Validated Patterns (08)
- **Security concerns**: State Management (04) and Validated Patterns (08)
- **Team collaboration**: HCP Terraform (07)
- **Code organization**: Modules (06)
- **Provider issues**: Providers (05)

### Learning Path

**Beginner**:
1. Introduction and Core Concepts
2. CLI Commands Reference (focus on init, plan, apply)
3. Configuration Language basics

**Intermediate**:
1. State Management
2. Providers
3. Modules
4. Validated Patterns (shorter ones)

**Advanced**:
1. HCP Terraform
2. Validated Patterns (architecture patterns)
3. Advanced state management
4. Custom provider development

## Source

All documentation is summarized from official HashiCorp Terraform documentation:
- Main docs: https://developer.hashicorp.com/terraform
- Validated Patterns: https://developer.hashicorp.com/validated-patterns/terraform

**Last Updated**: February 2026

## Notes

- This is a reference summary, not a complete reproduction of official documentation
- Always refer to official docs for the most current information
- Focus is on conceptual understanding and quick reference
- Code examples are illustrative; test in your environment
