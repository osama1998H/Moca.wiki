# Skylos Static Analysis Audit

> Cross-language dead-code detection plus SAST for the Go backend and the `desk/` React-TS frontend.

## Why

Moca ships with two audit surfaces. The Go side is mostly covered by `golangci-lint` (`unused`, `govet`, `errcheck`, `staticcheck`). The `desk/` submodule previously had **no** dead-code or security linting — just `tsc --noEmit`. [Skylos](https://github.com/duriantaco/skylos) (Apache-2.0) fills that gap: dead-code across Go and TS/TSX, plus XSS/JWT/secret/SCA rules on the frontend.

## One-time install

Skylos is a Python CLI. Use `pipx` so it lives in an isolated venv:

```bash
pipx install skylos
skylos doctor   # confirms the install
```

`pip install skylos` works too, but `pipx` avoids polluting the system Python.

## Running the audit

From the repo root:

```bash
make audit           # Both audits (Go backend + desk/)
make audit-go        # Go only — pkg/, cmd/, internal/ (desk/, wiki/, apps/ excluded)
make audit-desk      # desk/ submodule only
```

The first two run with `-a` (all checks: dead code, danger, secrets, quality, SCA) and `--baseline`, so only **new** dead-code findings fail. Security/quality/SCA findings surface every run and are advisory today.

### Overriding the `skylos` binary

If Skylos is not on `PATH`, export `SKYLOS=/full/path/to/skylos` and the Makefile targets pick it up.

## Baselines

Baselines accept existing debt so CI gates only on regressions. They are committed to git:

| Baseline | Owned by |
|---|---|
| `.skylos/baseline.json` | Parent repo |
| `desk/.skylos/baseline.json` | `desk/` submodule (`osama1998H/moca-desk`) |

**Skylos only baselines the dead-code category.** Danger, secrets, quality, and SCA findings are always reported.

### When to refresh a baseline

Regenerate after a PR intentionally pays down dead-code debt:

```bash
make audit-go-baseline        # Re-snapshot Go
make audit-desk-baseline      # Re-snapshot desk/
```

Commit the updated `baseline.json` as part of the same PR. For `desk/`, the commit lives in the submodule repo — push it first, then bump the submodule pointer in the parent.

## Phase 2: CI gate (planned)

The current setup is **local advisory only**. The plan is to add a `skylos` job to `.github/workflows/ci.yml` after 2–4 weeks of local use, starting as `continue-on-error: true` and promoting to a required check once the false-positive rate is understood. Gate policy (threshold, baseline-update workflow, false-positive dismissal) will be documented here when the job lands.

## Suppressing false positives

Inline, per-line: `// skylos: ignore`
Per-rule, in config: `ignore = ["SKY-XXX"]`
Per-block: `// skylos: ignore-start` … `// skylos: ignore-end`

Prefer fixing the underlying finding to suppressing it. When suppression is unavoidable, include a short comment explaining why.

## Troubleshooting

- **`skylos: command not found`** — run `pipx install skylos` (or `pip install skylos`).
- **Unexpected new findings after pulling main** — someone else may have refreshed a baseline. Re-run `make audit` after `git pull --recurse-submodules`.
- **Cache issues** — `skylos clean` inside the scanned directory removes `.skylos/cache/`.

## Related

- [CI/CD Pipeline](Contributing-CI-CD-Pipeline)
- [Code Conventions](Contributing-Code-Conventions)
- [Development Setup](Contributing-Development-Setup)
