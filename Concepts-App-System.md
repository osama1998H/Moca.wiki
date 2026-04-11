# App System

> AppManifest, Go workspace composition, app installation, and the builtin core package.

Moca apps are modular Go packages that contribute DocTypes, document controllers, hooks, CLI commands, and Desk extensions to the framework.

## App Structure

```
apps/crm/
├── go.mod              # Go module
├── manifest.yaml       # App metadata (name, version, dependencies)
├── hooks.go            # init() registration + Initialize(cr, hr)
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

## Runtime Registration

Each app exposes an `Initialize(cr, hr)` function that receives the shared document controller registry and hook registry. The app then registers that initializer from its package `init()` function:

```go
package crm

import (
    "github.com/osama1998H/moca/pkg/apps"
    "github.com/osama1998H/moca/pkg/document"
    "github.com/osama1998H/moca/pkg/hooks"
)

func init() {
    apps.MustRegisterInit("crm", Initialize)
}

func Initialize(cr *document.ControllerRegistry, hr *hooks.HookRegistry) {
    // Register controller overrides and hooks here.
    _ = cr
    _ = hr
}
```

At runtime:

- `moca serve` constructs the shared registries, then calls `apps.InitializeAll(...)`
- `moca build server` generates `cmd/moca-server/app_imports.go` with blank imports for installed apps so their `init()` functions run in the compiled binary
- the builtin `pkg/builtin/core` app registers itself the same way, so core hooks and controllers are always loaded

This means app code becomes active when the package is imported and its initializer is registered. You do not wire app hooks manually inside `cmd/moca-server/main.go`.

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
moca build app crm            # Verify the app compiles in the workspace
moca build server             # Compile moca-server with installed apps included
```

## Core App

The builtin `pkg/builtin/core` package ships with the framework and provides 11 foundational DocTypes:

| DocType | Purpose |
|---------|---------|
| DocType | Meta-definition (schema for schemas) |
| DocField | Field definition (child of DocType) |
| DocPerm | Permission rules (child of DocType) |
| User | User entity (email, password, roles) |
| Role | Role with permission rules |
| HasRole | User-Role join table |
| ModuleDef | Module grouping for DocTypes |
| SSOProvider | External identity provider configuration |
| Notification | In-app notification records for users |
| NotificationSettings | Per-DocType notification rules |
| SystemSettings | System-wide settings (singleton) |

These are auto-seeded into every new site.

## Related

- [Creating Your First App](Guide-Creating-Your-First-App)
- [Hook Registry](Concepts-Hook-Registry)
- [Desk Extensions](Desk-Extensions)
