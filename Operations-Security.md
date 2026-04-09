# Security

> Authentication methods, permission layers, and security architecture.

## Security Layers

1. **Network**: TLS termination at reverse proxy (Caddy/NGINX)
2. **Authentication**: Session-based, JWT tokens, API keys
3. **Authorization**: RBAC + FLS + RLS (see [Permission Engine](Concepts-Permission-Engine))
4. **Tenant Isolation**: Schema-per-tenant with `search_path` enforcement
5. **Input Validation**: MetaType-driven field validation, parameterized queries
6. **Rate Limiting**: Redis-backed sliding window per endpoint
7. **Audit Trail**: Request logging with user/site context

## Authentication Methods

| Method | Use Case | Status |
|--------|----------|--------|
| Session (cookie) | Browser-based Desk access | Implemented |
| JWT Bearer token | API access | Implemented |
| API Key + Secret | Server-to-server | Planned (MS-18) |
| OAuth2 | Third-party login | Planned (MS-22) |
| SAML/OIDC SSO | Enterprise login | Planned (MS-22) |

## Password Security

- bcrypt hashing with configurable work factor
- Password policy enforcement (min length, complexity)

## SQL Injection Prevention

- All queries use parameterized statements via pgx
- QueryBuilder generates parameterized SQL ($1, $2, ...)
- No string interpolation in SQL

## Related

- [Permission Engine](Concepts-Permission-Engine)
- [Multitenancy](Concepts-Multitenancy)
- [REST API Reference](Reference-REST-API)
