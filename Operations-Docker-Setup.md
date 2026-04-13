# Docker Setup

## Development

The repository ships a `docker-compose.yml` for local development and integration testing. It starts PostgreSQL, Redis, and Meilisearch with tmpfs storage and health checks.

```yaml
# docker-compose.yml (development / testing)
services:
  postgres:
    image: postgres:16
    ports:
      - "5433:5432"
    environment:
      POSTGRES_USER: moca
      POSTGRES_PASSWORD: moca_test
      POSTGRES_DB: moca_test

  redis:
    image: redis:7
    ports:
      - "6380:6379"

  meilisearch:
    image: getmeili/meilisearch:v1.12
    ports:
      - "7700:7700"
```

Start all services:

```bash
docker compose up -d
```

## Production Docker Images

Pre-built images are published to the GitHub Container Registry on every release:

```bash
docker pull ghcr.io/osama1998h/moca/moca-server:latest
docker pull ghcr.io/osama1998h/moca/moca-worker:latest
docker pull ghcr.io/osama1998h/moca/moca-scheduler:latest
docker pull ghcr.io/osama1998h/moca/moca-outbox:latest
docker pull ghcr.io/osama1998h/moca/moca:latest
```

All production images use a distroless base for minimal attack surface and image size.

## Building Custom Images

Multi-stage Dockerfiles support targeted builds via `--target`:

```bash
# Build only the server image
docker build --target moca-server -t my-org/moca-server:v1.0.0 .

# Build the worker image
docker build --target moca-worker -t my-org/moca-worker:v1.0.0 .

# Build the CLI image
docker build --target moca -t my-org/moca:v1.0.0 .
```

## Generate Docker Configs

Use the `moca generate docker` command to produce a `Dockerfile` and `docker-compose.yml` tailored to your project:

```bash
moca generate docker
```

This outputs both files into your project root, pre-configured with your site names, environment variables, and resource limits.

## Docker Compose Production Example

The repository ships a `docker-compose.example.yml` that demonstrates a full production stack (all five Moca processes plus PostgreSQL, Redis, and Meilisearch) with named volumes, health checks, and restart policies.

Copy it as a starting point:

```bash
cp docker-compose.example.yml docker-compose.yml
```

For a complete walkthrough of running Moca with Docker Compose in production — including environment configuration, scaling workers, data persistence, and upgrades — see the [Docker Deployment Guide](Operations-Deployment-Docker).
