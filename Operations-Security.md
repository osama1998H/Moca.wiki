# Security

> Authentication methods, permission layers, and security architecture.

## Security Layers

1. **Network**: TLS termination at reverse proxy (Caddy/NGINX)
2. **Authentication**: Session-based, JWT tokens, API keys
3. **Authorization**: RBAC + FLS + RLS (see [Permission Engine](Concepts-Permission-Engine))
4. **Tenant Isolation**: Schema-per-tenant with `search_path` enforcement
5. **Input Validation**: MetaType-driven field validation, parameterized queries
6. **Rate Limiting**: Redis-backed sliding window per endpoint
7. **Encryption at Rest**: Optional field encryption for `Password` fields and encrypted backup artifacts
8. **Audit Trail**: Request logging with user/site context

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
- user account passwords remain hashed
- MetaType fields of type `Password` can additionally be encrypted at rest when `MOCA_ENCRYPTION_KEY` is configured for the server

## Field Encryption

When `MOCA_ENCRYPTION_KEY` is present, Moca enables transparent encryption for MetaType fields whose `field_type` is `Password`:

- values are encrypted before save using AES-256-GCM
- encrypted values are stored with an `enc:v1:` prefix for versioning / idempotency
- values are transparently decrypted when documents are loaded through the document manager

This feature protects application secrets stored in document data. It does not replace bcrypt hashing for login passwords, and it does not retroactively re-encrypt old rows unless they are saved again.

## Backup Encryption

`moca backup create --encrypt` encrypts backup files before they are written to `sites/{site}/backups/`. Restore auto-detects `.enc` files and requires the same key material. See [Backup & Restore](Operations-Backup-and-Restore) for the CLI flow and key resolution order.

## SQL Injection Prevention

- All queries use parameterized statements via pgx
- QueryBuilder generates parameterized SQL ($1, $2, ...)
- No string interpolation in SQL

## Related

- [Permission Engine](Concepts-Permission-Engine)
- [Multitenancy](Concepts-Multitenancy)
- [REST API Reference](Reference-REST-API)
