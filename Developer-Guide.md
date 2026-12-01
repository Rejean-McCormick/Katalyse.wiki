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
