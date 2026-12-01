# Deployment and operations

## Available runtime

The startup scripts run the API and a separate worker using the same local database and demo mode. The Docker Compose development profile declares PostgreSQL, API and worker services. The PostgreSQL/Compose profile has not been executed in release validation. Initialize schema through the API before starting additional workers. Keep secrets outside version control; do not publish demo services to the Internet.

Configuration reference: `.env.example`.

| Variable | Use |
|---|---|
| `KATALYSE_MODE` | `demo` enables synthetic principals; other modes fail closed without qualified identity bridge |
| `KATALYSE_DATABASE_URL` | SQLAlchemy database URL |
| `KATALYSE_DEMO_TOKEN`, `KATALYSE_REVIEWER_TOKEN`, `KATALYSE_OTHER_TOKEN` | Explicit synthetic credentials |
| `KATALYSE_CURSOR_SECRET` | Configure cursor secret |
| `KATALYSE_ALLOW_PUBLIC_SEARCH` | Disabled by default |
| `KATALYSE_SEARCH_CONTACT` | Contact for Crossref requests |

Run an independent worker with `python -m katalyse.worker` (or `--once` for at most one job). See [Getting Started](Getting-Started).

## Production target

Qualified hosted/on-prem profiles require workload identity, secrets management, owner admission, resource quotas, hard isolation where applicable, observability, release gates, backup/restore and recovery evidence. Preserve canonical artifact custody separately from transient scratch and disposable projections. A capsule or package must not bypass release authorization. No production backup/recovery drill is claimed in v0.2.0.

Canonical sources: `docs/17_OPERATIONS.md`, `docs/operations/QUALIFIED_RUNTIME.md`. See [Qualification](Qualification).
