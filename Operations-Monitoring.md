# Monitoring

> **Status:** Full observability is planned for MS-24 (Observability, Metrics, Profiling). Documentation will be expanded when the milestone is complete.

## Overview

Moca provides health checks, structured logging, and Prometheus metrics for production monitoring.

## Currently Available

- **Health checks**: `/health`, `/health/ready`, `/health/live`
- **Structured logging**: slog-based with site/user/request_id context
- **CLI diagnostics**: `moca doctor` checks connectivity and dependencies

## Planned Scope (MS-24)

- Prometheus metrics (HTTP requests, document ops, cache hits, queue jobs, DB queries)
- OpenTelemetry distributed tracing
- `moca monitor live` real-time dashboard
- `moca monitor metrics` export
- Grafana dashboard templates
- CPU/memory profiling endpoints

## Related

- [Roadmap Milestone Status](Roadmap-Milestone-Status)
- [System Overview](Architecture-Overview)
