# Terraform Modules

## What Are Modules?

Modules serve as reusable containers organizing multiple resources managed together. They enable standardization and predictability when provisioning similar infrastructure patterns across environments.

## Module Hierarchy

### Root Module
Every Terraform workspace contains a **root module**—the configuration in the workspace's root directory.

### Child Modules
When you define `module` blocks, you're creating **child modules** that the root module calls during application.

**Characteristics:**
- Root module can invoke child modules multiple times
- Modules can be nested (child modules calling their own child modules)
- Terraform manages all resulting resources as part of the unified configuration

## Module Sources

Modules can load from various locations:
- **Local file systems** — Development and testing
- **Terraform Registry** — Public community and HashiCorp-maintained modules
- **VCS repositories** — Git, GitHub, GitLab, Bitbucket
- **Private registries** — Available through HCP Terraform and Terraform Enterprise
- **S3 buckets** — For private storage

## Implementation Workflow

### 1. Develop
Developers structure resources into reusable modules following standard patterns with documentation.

### 2. Distribute
Modules publish to:
- Public or private registries
- S3 buckets
- GitHub repositories

### 3. Provision
Consumers implement modules using `module` blocks, calling published versions from supported sources.

## Module Structure

A typical module contains:
- Resource definitions
- Variables (inputs)
- Outputs (return values)
- Documentation (README)
- Examples

## Benefits

- **Code Reuse**: Write once, use many times
- **Standardization**: Ensure consistent infrastructure patterns
- **Abstraction**: Hide complexity behind simple interfaces
- **Team Collaboration**: Share infrastructure patterns across teams
- **Version Control**: Track module versions for stability

## Best Practices

1. **Single Purpose**: Each module should have a clear, focused purpose
2. **Documentation**: Include README with usage examples
3. **Versioning**: Use semantic versioning for modules
4. **Variables**: Provide sensible defaults where possible
5. **Outputs**: Export useful values for module consumers
6. **Testing**: Test modules before publishing
