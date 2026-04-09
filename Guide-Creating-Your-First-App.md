# Creating Your First App

> Scaffold an app with `moca app new`, define DocTypes, write hooks, and install.

## Scaffold a New App

```bash
moca app new todo
```

This creates:

```
apps/todo/
├── go.mod
├── manifest.yaml
├── hooks.go
└── modules/
    └── todo/
        └── doctypes/
```

The app is automatically added to `go.work`. The scaffolded `hooks.go` file also registers the app's `Initialize()` function so `moca serve` and `moca build server` can load its hooks and controllers automatically.

## Define a DocType

Create `apps/todo/modules/todo/doctypes/todo_item/todo_item.json`:

```json
{
  "name": "Todo Item",
  "module": "Todo",
  "naming": "autoincrement",
  "fields": [
    { "fieldname": "title", "fieldtype": "Data", "label": "Title", "reqd": 1 },
    { "fieldname": "status", "fieldtype": "Select", "label": "Status", "options": "Open\nCompleted", "default": "Open" },
    { "fieldname": "due_date", "fieldtype": "Date", "label": "Due Date" },
    { "fieldname": "priority", "fieldtype": "Select", "label": "Priority", "options": "Low\nMedium\nHigh", "default": "Medium" }
  ],
  "permissions": [
    { "role": "System Manager", "read": 1, "write": 1, "create": 1, "delete": 1 }
  ]
}
```

## Write Hooks

Edit `apps/todo/hooks.go`:

```go
package todo

import (
    "time"

    "github.com/osama1998H/moca/pkg/apps"
    "github.com/osama1998H/moca/pkg/document"
    "github.com/osama1998H/moca/pkg/hooks"
)

func init() {
    apps.MustRegisterInit("todo", Initialize)
}

func Initialize(cr *document.ControllerRegistry, hr *hooks.HookRegistry) {
    hr.Register("Todo Item", document.EventValidate, hooks.PrioritizedHandler{
        AppName: "todo",
        Handler: func(ctx *document.DocContext, doc document.Document) error {
            if doc.Get("status") == "Completed" && doc.Get("due_date") == nil {
                if err := doc.Set("due_date", time.Now().Format("2006-01-02")); err != nil {
                    return err
                }
            }
            return nil
        },
        Priority: 10,
    })
}
```

## Install the App

```bash
moca app install todo --site mysite
moca db migrate --site mysite
moca build app todo
```

## Add Desk Extensions (Optional)

```bash
moca app new todo --desk   # If you want frontend extensions
```

See [Creating Desk Extensions](Desk-Extensions) for adding custom UI components.

## Related

- [Defining MetaTypes](Guide-Defining-MetaTypes)
- [Writing Hooks](Guide-Writing-Hooks)
- [App System](Concepts-App-System)
- [CLI Commands](Reference-CLI-Commands)
