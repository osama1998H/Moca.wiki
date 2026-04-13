# Workflow Engine

> State-machine workflows attached to MetaTypes, exposed over REST, and rendered in Desk forms.

## Overview

Moca now ships a workflow runtime for DocTypes that define a top-level `workflow` block in their MetaType. Active workflows are loaded per site and DocType at server startup, then refreshed after MetaType hot reloads.

For non-child tables, the runtime uses the built-in `workflow_state` and `docstatus` fields to track progression. When `workflow_state` is empty, the engine defaults to the first state defined in the workflow.

## What Is Implemented

- **Linear workflows** with named states and transitions
- **Parallel review flows** using fork states (`is_fork`) plus branch states (`branch_name`) that rejoin at a shared `join_target`
- **Role-based transition guards** via `allowed_roles`
- **Expression-based guards** via `condition`
- **Required comments** on specific transitions via `require_comment`
- **State side effects** via `doc_status`, `update_field`, and `update_value`
- **Workflow transition events** published to `moca.workflow.transitions`
- **Desk workflow components** wired into document forms through the `desk` submodule

## Condition Expressions

Transition conditions are evaluated with `expr` and can read:

- `doc` for the current document fields
- `user` for the authenticated user email
- `roles` for the current user's roles
- `now` for the current wall-clock time
- `has_role("Role Name")` for simple role checks inside the expression

Example:

```json
{
  "workflow": {
    "name": "Task Approval",
    "doc_type": "Task",
    "is_active": true,
    "states": [
      { "name": "Draft", "style": "Info" },
      { "name": "Pending Approval", "style": "Warning" },
      { "name": "Approved", "style": "Success", "doc_status": 1 },
      { "name": "Rejected", "style": "Danger" }
    ],
    "transitions": [
      { "from": "Draft", "to": "Pending Approval", "action": "Submit", "allowed_roles": ["User"] },
      { "from": "Pending Approval", "to": "Approved", "action": "Approve", "allowed_roles": ["Approver"], "condition": "doc.grand_total > 0" },
      { "from": "Pending Approval", "to": "Rejected", "action": "Reject", "allowed_roles": ["Approver"], "require_comment": true }
    ]
  }
}
```

## REST and Desk Surface

The workflow API is available under `/api/v1/workflow/...`:

- `POST /api/v1/workflow/{doctype}/{name}/transition`
- `GET /api/v1/workflow/{doctype}/{name}/state`
- `GET /api/v1/workflow/{doctype}/{name}/history`
- `GET /api/v1/workflow/pending`

The `desk` submodule wires workflow endpoints into `FormView` through a workflow bar and timeline component set:

- the **Workflow Bar** shows the current state plus available actions
- **comment-required** actions open a dialog before submission
- **destructive** actions such as Reject/Cancel/Decline require confirmation
- the **Workflow Timeline** sheet shows recorded actions for that document

## Current Limits

The workflow runtime is functional, but a few parts are still intentionally narrow:

- `GET /api/v1/workflow/pending` currently returns an empty array
- workflow history is stored in-process by the server and is not yet persisted as a durable audit table
- helper types for quorum approvals and SLA timers exist in the codebase, but they are not yet wired into the transition path or exposed as complete end-user features
- the backend REST payload is the canonical workflow contract; the current `desk` snapshot is still aligning with that response shape
- there is no visual workflow editor in Desk yet

## Related

- [MetaType Schema Reference](Reference-MetaType-Schema)
- [REST API Reference](Reference-REST-API)
- [Document Runtime](Architecture-Document-Runtime)
- [Permission Engine](Concepts-Permission-Engine)
