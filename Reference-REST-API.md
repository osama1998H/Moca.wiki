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
