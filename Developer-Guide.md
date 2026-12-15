# Developer guide

> **v0.3.0 architecture update:** Keen Konnect is the stable canonical core. Katalyse consumes project context, performs iterative specialized work, and prepares structured, traceable return candidates for Konstruct, Stockage and Kompendio. No structural refactoring. See [Knowledge Return Loop](Knowledge-Return-Loop). Older v0.2 implementation details remain historical baseline.

## Repository map

| Path | Purpose |
|---|---|
| `backend/katalyse/` | FastAPI application, persistence, domain kernel, guards |
| `backend/katalyse/studios/` | Specialized fixed-function tools and format exporters |
| `backend/katalyse/jobs.py`, `worker.py` | Persistent execution and worker lifecycle |
| `backend/katalyse/workbench.py`, `workbench_api.py` | Notes, corpus, jobs, exports and typed endpoints |
| `frontend/` | Default no-build client and optional React source |
| `contracts/upstream/` | Read-only source-locked IK evidence |
| `toolchains/`, `corpora/` | Candidate registries |
| `docs/` | Canonical target and implementation notes |
| `tests/` | Local tests |

## Development rules

Read `AGENTS.md`, `README.md` and `IMPLEMENTATION_STATUS.md` before changing code. Preserve the ownership boundaries, schema validity, scope enforcement, immutable revisions and idempotence. Do not mint fake receipts or pretend a candidate is an admitted assembly. Upstream contracts are owned by their original repositories. Greenfield allows redesign of obsolete pre-production structures; future real data requires appropriate retention and migration.

When extending a Studio, specify behavior, input/output schemas, state guards, role/scope checks, failure semantics, evidence and tests. Add tools through the Studio registry and include a bounded sample input. Update the implementation status and runtime catalog together. For UI changes keep localization and accessibility explicit; current localization is partial.

The wiki is not a second normative spec. Update canonical `/docs` first, then refresh the relevant wiki pages. See [Qualification](Qualification).

## Référence propriétaire — snapshot du 7 décembre 2026

Repository qualification boundary.

### Qualified deployment and operational runbook

The target supports composed Konnaxion/Koali Spaces, dedicated institutional Katalyse and restricted-network profiles. All preserve owner authority; a standalone process is not a substitute identity, policy or project authority. Profiles specify exact dependencies, runtime image digests, network policy and admitted capabilities; no unqualified sidecar is enabled.

### Deployment design

Use stateless web/API instances, PostgreSQL transactional metadata, bounded worker queues, isolated compute runners, temporary quarantine storage and disposable search/cache projections. Stockage and owner repositories hold durable artifacts. Separate browser/public endpoints from operator/worker interfaces. Use a reverse proxy with TLS, approved OIDC profile and explicit CSRF/cookie policies. Workload identity distinct from user; secret manager, least privilege and rotation. Restricted deployments can read explicitly permitted local pinned material and perform admitted local operations; no privileged remote effect without owner policy. Record disconnected status and reconcile before resuming remote effects. High-risk instrument actions remain with local owner interlocks and authorization.

Source du dépôt : `docs/operations/QUALIFIED_RUNTIME.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).

## Development integration landmarks

`backend/katalyse/integrations/katalyse_ik.py` and `katalyse_ik_common.py` implement the bounded draft lane; `scripts/qualify-fakeplant-ik.py` verifies historical evidence without calling the active-lane authorization guard. Keep runtime authorization/expiry/signature logic separate from historical readback. The default UI consumes the shared Facet registry; see [Facet Interface](Facet-Interface). Do not edit existing pinned contracts or activate profiles to make a diagnostic pass. See [FakePlant Development Integration](FakePlant-Development-Integration).
