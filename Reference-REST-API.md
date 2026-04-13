# REST API Reference

> Full endpoint specification, request/response formats, error codes, and rate limiting.

## Base URL

```
http://{host}:{port}/api/v1
```

## Headers

| Header | Required | Description |
|--------|----------|-------------|
| `X-Moca-Site` | Yes | Target site name |
| `Content-Type` | For POST/PUT | `application/json` |
| `Authorization` | If authenticated | `Bearer {token}` or `token {api_key}:{api_secret}` |

## Interactive API Docs

| Method | Endpoint | Purpose |
|--------|----------|---------|
| `GET` | `/api/v1/openapi.json` | Generate the OpenAPI 3.0.3 spec as JSON |
| `GET` | `/api/docs` | Open Swagger UI for the current API version |

Operational notes:

- include `X-Moca-Site` when you want the generated spec to include the current site's DocTypes
- Swagger UI loads `/api/v1/openapi.json` from the same origin

## Authentication

| Method | Endpoint | Purpose |
|--------|----------|---------|
| `POST` | `/api/v1/auth/login` | Email/password login; sets browser auth cookies and returns an access token |
| `POST` | `/api/v1/auth/refresh` | Rotate the access token and refresh cookie |
| `POST` | `/api/v1/auth/logout` | Destroy the current session and clear auth cookies |

Operational notes:

- browser login sets both `moca_sid` and `moca_rid` as `HttpOnly` cookies
- login and refresh responses return `access_token` plus `expires_in`; the refresh token is no longer returned in JSON bodies
- `/auth/refresh` accepts either a JSON `refresh_token` or the `moca_rid` cookie and rotates `moca_rid` on success

## Browser Authentication / SSO

These endpoints are browser redirect flows rather than JSON CRUD endpoints.

| Method | Endpoint | Purpose |
|--------|----------|---------|
| `GET` | `/api/v1/auth/sso/authorize?provider={name}` | Start an OAuth2, OIDC, or SAML login flow |
| `GET` | `/api/v1/auth/sso/callback?state=...&code=...` | OAuth2 / OIDC callback that creates a session on success |
| `GET` | `/api/v1/auth/saml/metadata?provider={name}` | Return SAML SP metadata XML for IdP configuration |
| `POST` | `/api/v1/auth/saml/acs` | Consume the SAML assertion and finalize login |

Operational notes:

- all SSO requests still require `X-Moca-Site`
- `redirect_to` is optional on `/auth/sso/authorize`, but it must be a relative path such as `/desk` or `/app/todo`
- CSRF state is stored in Redis for 10 minutes and consumed once
- successful login sets the `moca_sid` cookie and redirects to `/desk` or the saved `redirect_to`
- failures redirect to `/desk/login?error=sso_failed&message=...`

## Notifications

| Method | Endpoint | Purpose |
|--------|----------|---------|
| `GET` | `/api/v1/notifications` | List unread notifications for the authenticated user |
| `GET` | `/api/v1/notifications/count` | Return the unread notification count |
| `PUT` | `/api/v1/notifications/mark-read` | Mark specific notifications, or all unread notifications, as read |

Operational notes:

- notification endpoints require both authentication and site context
- `GET /api/v1/notifications` accepts `limit` from `1` to `100` and defaults to `20`
- `PUT /api/v1/notifications/mark-read` expects `{ "names": ["notification-id"] }`; use `{ "names": ["*"] }` to mark all unread notifications as read

## Workflow

| Method | Endpoint | Purpose |
|--------|----------|---------|
| `POST` | `/api/v1/workflow/{doctype}/{name}/transition` | Execute a workflow action on a document |
| `GET` | `/api/v1/workflow/{doctype}/{name}/state` | Return current workflow state plus available actions |
| `GET` | `/api/v1/workflow/{doctype}/{name}/history` | Return recorded workflow action history for the document |
| `GET` | `/api/v1/workflow/pending` | Return pending workflow items for the current user |

Operational notes:

- workflow endpoints require both authentication and `X-Moca-Site`
- transition requests use a JSON body with `action` and optional `comment` / `branch`
- transition responses return `{ "data": { "status": "transitioned", "state": ... } }`
- state responses return `{ "data": { "state": ..., "actions": [...] } }`
- branch-aware workflows expose branch objects with `branch_name`, `current_state`, `style`, `is_active`, `entered_at`, and optional `sla_deadline`
- available actions expose `action`, `to_state`, `branch_name`, `require_comment`, and `style`
- `GET /api/v1/workflow/pending` currently returns an empty array placeholder

## Document CRUD

### List Documents

```
GET /api/v1/document/{doctype}
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `fields` | JSON array | Fields to return (default: all) |
| `filters` | JSON array | Filter conditions |
| `order_by` | string | Sort field and direction |
| `limit_start` | int | Offset (default: 0) |
| `limit_page_length` | int | Page size (default: 20) |

### Create Document

```
POST /api/v1/document/{doctype}
Content-Type: application/json

{ "field1": "value1", "field2": "value2" }
```

### Get Document

```
GET /api/v1/document/{doctype}/{name}
```

### Update Document

```
PUT /api/v1/document/{doctype}/{name}
Content-Type: application/json

{ "field1": "new_value" }
```

### Delete Document

```
DELETE /api/v1/document/{doctype}/{name}
```

## Response Format

### Success

```json
{
  "data": { ... },
  "message": "OK"
}
```

### Error

```json
{
  "error": {
    "type": "ValidationError",
    "message": "Title is required",
    "field": "title"
  }
}
```

## HTTP Status Codes

| Code | Meaning |
|------|---------|
| 200 | Success |
| 201 | Created |
| 400 | Bad Request (validation error) |
| 401 | Unauthorized |
| 403 | Forbidden (permission denied) |
| 404 | Not Found |
| 409 | Conflict (duplicate name) |
| 429 | Rate Limited |
| 500 | Internal Server Error |

## Rate Limiting

Sliding window rate limiter backed by Redis. Limits returned in response headers:

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1620000000
```

## Related

- [REST API Usage Guide](Guide-REST-API-Usage)
- [Query Engine](Architecture-Query-Engine)
