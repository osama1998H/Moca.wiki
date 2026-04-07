# Deployment

> **Status:** This feature is planned for MS-21 (Deployment, Infrastructure Generation, Production Processes). Documentation will be expanded when the milestone is complete.

## Overview

Production deployments run five stateless binaries behind a reverse proxy, with PostgreSQL, Redis, and Meilisearch as backing services.

## Planned Scope

- `moca deploy` commands (setup, update, rollback, promote, status)
- `moca generate` for infrastructure configs (systemd, Caddy, NGINX, Docker, Kubernetes)
- Zero-downtime deployment strategy
- Database migration safety (pre-deploy checks)
- Static asset serving from `desk/dist/`

## Related

- [Roadmap Milestone Status](Roadmap-Milestone-Status)
- [System Overview](Architecture-Overview)
- [Docker Setup](Operations-Docker-Setup)
