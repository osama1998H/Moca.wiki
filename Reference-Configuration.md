# Configuration Reference

> Full `moca.yaml` reference with every top-level key, defaults, and environment variables.

## Complete moca.yaml Structure

```yaml
# Project metadata
project:
  name: my-project
  version: 1.0.0

# PostgreSQL connection
database:
  host: localhost          # ${DB_HOST:-localhost}
  port: 5432               # ${DB_PORT:-5432}
  user: moca               # ${DB_USER:-moca}
  password: ""             # ${DB_PASSWORD}
  name: moca_dev           # ${DB_NAME:-moca_dev}
  pool_size: 20            # Max connections per tenant pool
  ssl_mode: disable        # disable, require, verify-ca, verify-full

# Redis connection
redis:
  host: localhost          # ${REDIS_HOST:-localhost}
  port: 6379               # ${REDIS_PORT:-6379}
  password: ""             # ${REDIS_PASSWORD}

# Meilisearch connection
meilisearch:
  host: localhost          # ${MEILI_HOST:-localhost}
  port: 7700               # ${MEILI_PORT:-7700}
  api_key: ""              # ${MEILI_API_KEY}

# Kafka connection (optional)
kafka:
  brokers: []              # ["localhost:9092"]
  enabled: false

# S3/MinIO storage (optional)
storage:
  endpoint: ""             # MinIO/S3 endpoint
  access_key: ""
  secret_key: ""
  bucket: ""
  region: ""

# Development settings
development:
  desk_port: 3000          # Vite dev server port
  api_port: 8000           # API server port
  hot_reload: true         # Enable file watching

# Deployment settings
deployment:
  environment: development # development, staging, production
  workers: 2               # Number of worker processes
```

## Environment Variable Expansion

All string values support `${VAR}` and `${VAR:-default}` syntax.

## Per-Site Overrides

Site-specific configuration in `sites/{site}/site_config.yaml` is merged on top of project config.

## Backup Encryption Key Resolution

The backup CLI reads the encryption key for encrypted backup create and restore operations in this order:

1. `--encryption-key`
2. `backup.encryption_key` in `moca.yaml`
3. `MOCA_ENCRYPTION_KEY`

Example:

```yaml
backup:
  encryption_key: ${MOCA_ENCRYPTION_KEY}
```

This key is used by `moca backup create --encrypt` and by restore operations against `.enc` backup files. Field encryption for `Password` document fields is enabled from the `MOCA_ENCRYPTION_KEY` environment variable on the server side.

## Notification Delivery

`notification.email` configures the sender used by document-triggered notifications.

```yaml
notification:
  email:
    provider: smtp
    smtp:
      host: smtp.example.com
      port: 587
      user: ${SMTP_USER}
      password: ${SMTP_PASSWORD}
      from_name: Moca
      from_addr: no-reply@example.com
      use_tls: true
```

- `provider: smtp` (or omitting `provider`) uses `notification.email.smtp`; `port` defaults to `587`
- `provider: ses` uses `notification.email.ses.region` and `notification.email.ses.from_addr`, but SMTP is the practical delivery path today
- when no email provider is configured, Moca keeps notifications in-app only
- SMTP `user` and `password` support the same `${ENV_VAR}` interpolation as the rest of `moca.yaml`

## Related

- [Configuration Guide](Guide-Configuration)
- [CLI Commands](Reference-CLI-Commands)
