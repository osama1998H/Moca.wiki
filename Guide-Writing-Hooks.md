# Writing Hooks

> Register hooks in `hooks.go`, priority ordering, dependency declarations, and event types.

## Overview

Hooks let apps react to document events, add scheduled jobs, and inject API middleware. They are registered in your app's `hooks.go` file.

## Document Event Hooks

```go
package myapp

import (
    "github.com/osama1998H/moca/pkg/hooks"
    "github.com/osama1998H/moca/pkg/document"
)

func init() {
    // Run before every Sales Order save
    hooks.Register(hooks.Hook{
        Event:    "BeforeSave",
        DocType:  "Sales Order",
        Handler:  calculateTotal,
        Priority: 10,
    })

    // Run after insert
    hooks.Register(hooks.Hook{
        Event:   "AfterInsert",
        DocType: "Sales Order",
        Handler: sendNotification,
        Priority: 20,
    })
}

func calculateTotal(doc *document.DynamicDoc) error {
    // Business logic here
    return nil
}
```

## Available Events

`BeforeInsert`, `AfterInsert`, `BeforeUpdate`, `AfterUpdate`, `BeforeSave`, `AfterSave`, `Validate`, `BeforeDelete`, `AfterDelete`, `OnTrash`, `BeforeSubmit`, `OnSubmit`, `AfterSubmit`, `BeforeCancel`, `OnCancel`, `AfterCancel`

## Priority & Dependencies

- **Priority**: Lower number runs first (10 before 20)
- **Dependencies**: Declare hooks that must run before yours

```go
hooks.Register(hooks.Hook{
    Event:      "BeforeSave",
    DocType:    "Sales Order",
    Handler:    applyDiscount,
    Priority:   20,
    DependsOn:  []string{"calculateTotal"},  // Must run after calculateTotal
})
```

## Scheduler Hooks

```go
hooks.RegisterScheduler(hooks.SchedulerHook{
    Name:     "send_daily_digest",
    Cron:     "0 9 * * *",       // Every day at 9am
    Handler:  sendDailyDigest,
})
```

## Related

- [Hook Registry](Concepts-Hook-Registry)
- [Document Runtime](Architecture-Document-Runtime)
- [Creating Your First App](Guide-Creating-Your-First-App)
