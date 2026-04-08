# App System

> AppManifest, Go workspace composition, app installation, and the builtin core package.

Moca apps are modular Go packages that contribute DocTypes, hooks, CLI commands, and Desk extensions to the framework.

## App Structure

```
apps/crm/
├── go.mod              # Go module
├── manifest.yaml       # App metadata (name, version, dependencies)
├── hooks.go            # Hook registrations
├── modules/
│   └── crm/
│       └── doctypes/
│           ├── lead/
│           │   └── lead.json       # MetaType definition
│           └── opportunity/
│               └── opportunity.json
└── desk/                           # Optional: Desk extensions
    ├── desk-manifest.json
    └── fields/
```

## Go Workspace Composition

Apps are composed via Go workspaces (`go.work`):

```go
// go.work
go 1.26

use (
    .
    ./apps/crm
)
```

This allows installable apps to import framework packages and each other while maintaining independent Go modules. Builtin framework apps such as `pkg/builtin/core` stay inside the root module.

## manifest.yaml

```yaml
name: crm
version: 1.0.0
description: Customer Relationship Management
author: Your Name
dependencies:
  - core >= 1.0.0
auto_install: false
modules:
  - crm
```

## App Lifecycle

```bash
moca app new crm              # Scaffold new app
moca app install crm          # Install app on current site
moca app list                 # List installed apps
moca app remove crm           # Remove app
```

## Core App

The builtin `pkg/builtin/core` package ships with the framework and provides 8 foundational DocTypes:

| DocType | Purpose |
|---------|---------|
| DocType | Meta-definition (schema for schemas) |
| DocField | Field definition (child of DocType) |
| DocPerm | Permission rules (child of DocType) |
| User | User entity (email, password, roles) |
| Role | Role with permission rules |
| HasRole | User-Role join table |
| ModuleDef | Module grouping for DocTypes |
| SystemSettings | System-wide settings (singleton) |

These are auto-seeded into every new site.

## Related

- [Creating Your First App](Guide-Creating-Your-First-App)
- [Hook Registry](Concepts-Hook-Registry)
- [Desk Extensions](Desk-Extensions)
