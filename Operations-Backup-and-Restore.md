# Backup & Restore

> Per-tenant PostgreSQL backup/restore, compression, and scheduled backups.

## Overview

Moca provides per-site backup and restore using `pg_dump`/`psql` with gzip compression.

## CLI Commands

```bash
moca backup create                    # Backup current site
moca backup create --site mysite      # Backup specific site
moca backup list                      # List available backups
moca backup restore <file>            # Restore from backup
moca backup verify <file>             # Verify backup integrity
```

## Backup Location

Backups are stored in `sites/{site}/backups/` with timestamped filenames:

```
sites/mysite/backups/
├── 20250408_120000_mysite.sql.gz
├── 20250407_120000_mysite.sql.gz
└── ...
```

## What's Backed Up

- All tables in the site's PostgreSQL schema
- Document data, MetaType definitions, permissions, settings
- Compressed with gzip

## Scheduled Backups

Configure automatic backups via `moca backup schedule` or cron.

## Related

- [CLI Commands](Reference-CLI-Commands)
- [Multitenancy](Concepts-Multitenancy)
