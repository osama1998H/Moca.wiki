# Configuration Guide

> `moca.yaml` structure, environment inheritance, env var expansion, and CLI config commands.

## moca.yaml

The primary configuration file at the project root:

```yaml
project:
  name: my-project
  version: 1.0.0

database:
  host: ${DB_HOST:-localhost}
  port: ${DB_PORT:-5432}
  user: ${DB_USER:-moca}
  password: ${DB_PASSWORD}
  name: ${DB_NAME:-moca_dev}
  pool_size: 20

redis:
  host: ${REDIS_HOST:-localhost}
  port: ${REDIS_PORT:-6379}

meilisearch:
  host: ${MEILI_HOST:-localhost}
  port: ${MEILI_PORT:-7700}
  api_key: ${MEILI_API_KEY}

development:
  desk_port: 3000
  api_port: 8000
  hot_reload: true
```

## Environment Variable Expansion

Use `${VAR_NAME}` or `${VAR_NAME:-default}` syntax in YAML values. Variables are expanded at config load time.

## Config Inheritance

Configuration is merged in order (later overrides earlier):

1. **Project** `moca.yaml` (base)
2. **Site** `sites/{site}/site_config.yaml` (per-site overrides)
3. **Environment** variables (highest priority)

## CLI Commands

```bash
moca config get database.host      # Read a config value
moca config set database.host pg   # Write a config value
moca config list                   # List all config keys
moca config validate               # Validate config
moca config diff                   # Compare project vs site config
```

## Related

- [Configuration Reference](Reference-Configuration)
- [Quick Start Guide](Guide-Getting-Started)
