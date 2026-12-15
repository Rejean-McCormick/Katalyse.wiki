# Deployment and operations

## Target operational gates and runbooks

> Source: `docs/operations/QUALIFIED_RUNTIME.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Preflight / release gates

- Verify signed release/admission metadata, pinned dependencies, schema and migration baseline for this greenfield target, SBOM, vulnerability report, license review and exact profile.
- Apply current C0 identity/ports and Koali Spaces descriptor; validate audience and redirect allowlist. Expose no agent endpoint or local path in browser descriptor.
- Verify policy, audit, Stockage/Kristal, project context and required owner adapters against bilateral fixtures. Disabled optional capabilities do not block unrelated functionality, but required dependency failure makes affected capability unavailable.
- Run native unit/integration/security/E2E and cross-owner campaigns; retain real evidence and environment. Check least privilege, cross-scope isolation, unauthorized search and replay. No production claim from source inspection.
- Admit installation through existing Capsule/host contract if selected; activation is distinct from package verification. Record release set and actual profile.

### Runbooks

**Owner outage:** mark affected projection stale and capability unavailable, reject new privileged effects. Continue only explicitly authorized independent work. Preserve staged output within bounded retention; reconcile owner receipt when service returns. Avoid global shutdown for unrelated optional source failures.

**Worker crash:** mark attempt uncertain, check owner scheduler, verify whether effect occurred, reconcile capture. Retry new computation attempt only if safe; no repeated instrument effect. Retain logs with secret and personal data redaction.

**Security incident:** restrict affected workload/scope, revoke or rotate credentials through owner, isolate worker, notify responsible authority, preserve minimized audit evidence. No application-local erasure of security evidence. Reopen only after owner decision and tested mitigation.

**Restore drill:** stop writes, verify backup manifest/digests and authority, restore metadata to isolated environment, re-establish owner refs and verify permissions, replay outbox/inbox with deduplication, rebuild search from authorized sources. Do not restore obsolete access grants as current policy. Verify sample project, capture, run and review before activation. External artifacts remain referenced; report missing dependencies. Record measured RPO/RTO rather than asserting a universal SLA.

**Upgrade/rollback:** admit new profile and migration from current product release; historical pre-greenfield artifacts are not required. Preserve new production histories once deployed. Quiesce effects and pin existing runs to prior assembly. Verify rollback compatibility; restore or forward-fix under approved plan, never rewrite scientific evidence. Record separate release and runtime activation state.

### Observability

Per scope and capability, measure request rate/errors, authorization denial, queue delay, timeouts, uncertain operations, capture latency, stale projection age, dependency availability and resource budget. Correlate through local event, owner receipt and audit reference. No raw restricted content in logs/metrics; support operator access only through scoped policy. Operational alerts do not assert scientific quality. Performance and resilience targets must be agreed for each deployment and tested under load. Default body and paging limits in OpenAPI are local proposals; large scientific bytes use governed streaming/staging paths, not JSON request bodies.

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

## Development diagnostic readback (December 15)

Run the registered owner-native KoaDiag steps from the applicable local development configuration with services available: `native-katalyse-tests`, `native-katalyse-fakeplant-return`, `native-katalyse-ik-dev-readback`. The final historical readback uses `scripts/qualify-fakeplant-ik.py` and persisted project-4 evidence, pinned IK contracts and current owner-resource GETs. It needs the previously authorized local owner session, but no active transport lane or fresh signing keys. It does not send new proposals, mutate tasks or restore access. An expired session, changed project, missing evidence or denied resource is a failed/unavailable check, not a reason to bypass authorization. Keep credentials, raw packets and local workbench databases outside the wiki. See [Qualification](Qualification).
