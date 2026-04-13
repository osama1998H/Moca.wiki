# CLI Commands Reference

> All 24 command groups, global flags, and context resolution.

## Global Flags

| Flag | Description |
|------|-------------|
| `--site` | Target site name |
| `--format` | Output format: `text`, `json`, `table` |
| `--verbose` | Verbose output |
| `--quiet` | Suppress non-essential output |

## Context Resolution

The CLI automatically detects context:
1. `--site` flag (highest priority)
2. `MOCA_SITE` environment variable
3. `.moca/current_site` file
4. Single-site projects auto-select

## Command Groups

### Project & Site Management

| Command | Description |
|---------|-------------|
| `moca init <name>` | Initialize a new Moca project |
| `moca site create <name>` | Create a new site (schema + seed) |
| `moca site drop <name>` | Drop a site and its schema |
| `moca site list` | List all sites |
| `moca site use <name>` | Set default site |
| `moca site info` | Show site details |

### App Management

| Command | Description |
|---------|-------------|
| `moca app new <name>` | Scaffold a new app |
| `moca app install <name>` | Install app on site |
| `moca app remove <name>` | Remove app |
| `moca app list` | List installed apps |
| `moca app update <name>` | Update app |
| `moca app get <url>` | Download app from git |

### Development

| Command | Description |
|---------|-------------|
| `moca serve` | Start dev server (API + worker + scheduler) |
| `moca dev bench --site <site>` | Run live PostgreSQL / Redis microbenchmarks with percentile output |
| `moca dev profile` | Capture `pprof` profiles from a running server |
| `moca desk install` | Install desk npm dependencies |
| `moca desk dev` | Start Vite dev server with HMR |
| `moca desk update` | Update @osama1998h/desk package |
| `moca build desk` | Production build of desk |
| `moca build app <name>` | Verify an app compiles in the workspace |
| `moca build server` | Compile `moca-server` with installed apps included |

### Database

| Command | Description |
|---------|-------------|
| `moca db migrate` | Run pending migrations |
| `moca db rollback` | Rollback last migration |
| `moca db console` | Open psql console |
| `moca db seed` | Seed fixtures |
| `moca db diff` | Show pending schema changes |

### User Management

| Command | Description |
|---------|-------------|
| `moca user add <email>` | Create user |
| `moca user set-password <email>` | Set user password |
| `moca user add-role <email> <role>` | Assign role to user |
| `moca user list` | List users |

### Configuration

| Command | Description |
|---------|-------------|
| `moca config get <key>` | Read config value |
| `moca config set <key> <value>` | Write config value |
| `moca config list` | List all config keys |
| `moca config validate` | Validate configuration |

### Backup

| Command | Description |
|---------|-------------|
| `moca backup create` | Create site backup |
| `moca backup restore <file>` | Restore from backup |
| `moca backup list` | List backups |
| `moca backup verify <file>` | Validate backup checksum / gzip / SQL structure |
| `moca backup schedule` | Configure automated backups |

`moca backup create --encrypt` writes an encrypted `.enc` backup file. The key is resolved from `--encryption-key`, `backup.encryption_key`, or `MOCA_ENCRYPTION_KEY`.

### Queue & Events

| Command | Description |
|---------|-------------|
| `moca queue status` | Queue health |
| `moca queue list` | List pending jobs |
| `moca queue retry` | Retry failed jobs |
| `moca queue purge` | Clear queue |
| `moca events tail` | Stream events |
| `moca events replay` | Replay events |

### Search

| Command | Description |
|---------|-------------|
| `moca search rebuild` | Full index rebuild |
| `moca search status` | Index sync status |
| `moca search query <term>` | Test search query |

### Monitoring

| Command | Description |
|---------|-------------|
| `moca doctor` | Run project, infrastructure, and optional per-site health checks |
| `moca monitor metrics` | Fetch raw Prometheus metrics from `http://localhost:<port>/metrics` |
| `moca monitor audit` | Query the site audit log with filters for user, DocType, action, and time |
| `moca monitor live` | Placeholder command that points to metrics, queue, and audit alternatives |
| `moca log tail` | Stream structured logs from server, worker, and scheduler processes |

Operational notes:

- `moca doctor --site <site>` adds schema, search-index, and queue checks for that site
- `moca dev profile` requires `development.enable_pprof: true` on the server
- `moca monitor metrics` assumes the default `/metrics` path
- `moca monitor live` does not launch a TUI dashboard yet

### Infrastructure Generation

| Command | Description |
|---------|-------------|
| `moca generate caddy` | Generate Caddy reverse proxy config |
| `moca generate nginx` | Generate NGINX config |
| `moca generate systemd` | Generate systemd service files |
| `moca generate docker` | Generate Dockerfile and docker-compose |

## Related

- [Configuration Reference](Reference-Configuration)
- [Quick Start Guide](Guide-Getting-Started)
