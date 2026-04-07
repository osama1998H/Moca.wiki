# MetaType Schema Reference

> Complete JSON schema reference for MetaType definitions.

## Top-Level Properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `name` | string | Yes | Unique DocType name (PascalCase) |
| `module` | string | Yes | Module this DocType belongs to |
| `naming` | string | No | Naming strategy (default: `autoincrement`) |
| `fields` | array | Yes | List of field definitions |
| `permissions` | array | No | Permission rules |
| `is_submittable` | bool | No | Enable Submit/Cancel workflow |
| `is_single` | bool | No | Singleton document (settings) |
| `is_child_table` | bool | No | Used as child table only |
| `is_tree` | bool | No | Hierarchical document (parent_name) |
| `title_field` | string | No | Field to use as display title |
| `search_fields` | string | No | Comma-separated fields for search |
| `default_sort_field` | string | No | Default sort field |
| `default_sort_order` | string | No | `ASC` or `DESC` |
| `description` | string | No | DocType description |

## Field Definition Properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `fieldname` | string | Yes | Column name (snake_case) |
| `fieldtype` | string | Yes | One of 35 field types |
| `label` | string | No | Display label |
| `reqd` | int | No | Required (1=yes, 0=no) |
| `unique` | int | No | Unique constraint |
| `default` | any | No | Default value |
| `options` | string | No | Type-specific options (Link target, Select values, etc.) |
| `hidden` | int | No | Hidden from UI |
| `read_only` | int | No | Non-editable in UI |
| `in_list_view` | int | No | Show in list view |
| `in_standard_filter` | int | No | Show in filter sidebar |
| `bold` | int | No | Bold in list view |
| `depends_on` | string | No | JS expression for conditional visibility |
| `mandatory_depends_on` | string | No | JS expression for conditional required |
| `description` | string | No | Help text shown below field |
| `length` | int | No | Max length for Data fields |

## Permission Definition

| Property | Type | Description |
|----------|------|-------------|
| `role` | string | Role name |
| `read` | int | Read permission |
| `write` | int | Write permission |
| `create` | int | Create permission |
| `delete` | int | Delete permission |
| `submit` | int | Submit permission |
| `amend` | int | Amend permission |
| `cancel` | int | Cancel permission |

## Related

- [Field Types Reference](Reference-Field-Types)
- [Defining MetaTypes Guide](Guide-Defining-MetaTypes)
- [MetaType System Architecture](Architecture-MetaType-System)
