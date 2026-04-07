# Desk Architecture

> Providers, FormView/ListView rendering, component library, and metadata-driven UI.

## Overview

Moca Desk is a React 19 application that renders forms, lists, dashboards, and reports entirely from MetaType definitions. No hardcoded forms -- field order, visibility, defaults, and validation all come from the MetaType.

## Technology Stack

- **React 19** with TypeScript
- **Vite** for build and HMR
- **TailwindCSS v4** + **shadcn/ui** components
- **TanStack Query** for data fetching and caching
- **Zustand** for state management
- **Socket.io** for WebSocket real-time updates

## Provider Architecture

The app wraps in nested context providers:

```
AuthProvider        -- User session, login/logout
  MetaProvider      -- MetaType definitions cache
    DocProvider     -- Document CRUD state
      WebSocketProvider -- Real-time updates
        PermissionProvider -- User permissions
          I18nProvider     -- Internationalization
            ThemeProvider  -- Theme configuration
```

## Key Pages

| Page | Route | Purpose |
|------|-------|---------|
| `Login` | `/desk/login` | Authentication |
| `DeskHome` | `/desk/` | Home dashboard |
| `FormView` | `/desk/app/{doctype}/{name}` | Document form |
| `ListView` | `/desk/app/{doctype}` | Document list |
| `DashboardView` | `/desk/dashboard/{name}` | Custom dashboard |
| `ReportView` | `/desk/report/{name}` | Report execution |

## FormView Rendering

1. Load MetaType definition via `useMetaType(doctypeName)`
2. Parse layout (Section Break, Column Break, Tab Break)
3. Render each field via `FieldRenderer` component
4. `FieldRenderer` maps `fieldtype` to the appropriate component (80+ field components)
5. Conditional visibility evaluated via `depends_on` expressions

## ListView Rendering

1. Load MetaType to determine `in_list_view` fields
2. Fetch documents via `useDocList()` with filters and pagination
3. Render as a data table with sortable columns
4. Standard filters from `in_standard_filter` fields

## Custom Hooks

| Hook | Purpose |
|------|---------|
| `useAuth()` | Login, logout, current user |
| `useMetaType(name)` | Load MetaType definition |
| `useDocument(doctype, name)` | Load/save/delete a document |
| `useDocList(doctype, options)` | Load filtered document list |
| `useWebSocket()` | Subscribe to real-time events |
| `useRealtimeDoc()` | Real-time document updates |
| `useDeskConfig()` | Access DeskConfig |

## Related

- [Desk Getting Started](Desk-Getting-Started)
- [Extensions](Desk-Extensions)
- [Theme Customization](Desk-Theme-Customization)
- [MetaType System](Architecture-MetaType-System)
