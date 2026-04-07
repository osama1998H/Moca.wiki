# Data & Infrastructure

> PostgreSQL schema-per-tenant, Redis 4-DB separation, Kafka optional architecture, and Meilisearch tenant-prefixed indexes.

## PostgreSQL 16+

- **Schema-per-tenant**: Each site gets its own PostgreSQL schema within a shared database cluster
- **Connection isolation**: `AfterConnect` callback sets `search_path` per pool; separate pools per tenant isolate prepared statement caches
- **JSONB**: Every table includes `_extra JSONB` for dynamic/custom fields without schema migrations
- **Row-Level Security**: RLS policies provide defense-in-depth tenant isolation
- **pgx v5 / pgxpool**: Connection pooling with per-tenant pool registry

## Redis 7+

Four logical databases for separation of concerns:

| DB | Purpose |
|----|---------|
| DB 0 | Cache (MetaType cache, session cache) |
| DB 1 | Queue (Redis Streams for background jobs) |
| DB 2 | Sessions (user session storage) |
| DB 3 | Pub/Sub (event broadcasting, cache invalidation) |

## Apache Kafka (Optional)

- Durable event streaming for CDC, audit trails, and cross-service communication
- **Fallback**: Redis pub/sub when Kafka is not configured (suitable for small deployments)
- **Transactional outbox**: Events inserted in the same DB transaction as document writes; `moca-outbox` polls and publishes asynchronously

## Meilisearch v1.12

- **Index-per-tenant**: Indexes named `{site}_{doctype}` (e.g., `mysite_Customer`)
- **Typo tolerance**: Built-in fuzzy matching
- **Faceted filtering**: Filter by document fields
- **Sync daemon**: Background process keeps search index in sync with document changes
- `waitForTask` required for all write operations

## S3-Compatible Storage (MinIO)

- Object upload/download for file attachments
- Multi-tenant bucket prefixing
- Planned for MS-21

## Related

- [Multitenancy](Concepts-Multitenancy)
- [Background Jobs & Events](Concepts-Background-Jobs-and-Events)
- [Docker Development](Guide-Docker-Development)
