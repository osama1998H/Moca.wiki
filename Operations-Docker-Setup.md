# Docker Setup

> **Status:** Production Docker configuration is planned for MS-21 (Deployment). Documentation will be expanded when the milestone is complete.

## Overview

Moca will provide production-ready Docker images and Compose configurations for containerized deployments.

## Planned Scope

- Multi-stage Dockerfile for Go binaries
- Docker Compose for production (server, worker, scheduler, outbox, PostgreSQL, Redis, Meilisearch)
- `moca generate docker` command
- Kubernetes manifests via `moca generate k8s`
- Health check integration

## Development Docker

For local development Docker setup, see [Docker Development Guide](Guide-Docker-Development).

## Related

- [Roadmap Milestone Status](Roadmap-Milestone-Status)
- [Deployment](Operations-Deployment)
- [Docker Development Guide](Guide-Docker-Development)
