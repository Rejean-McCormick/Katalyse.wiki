# Architecture

> **December 15, 2026 development qualification:** The local FakePlant Konnaxion–Katalyse signed draft exchange and owner readback are now qualified. This is a bounded development connection, not production owner admission. See [FakePlant Development Integration](FakePlant-Development-Integration).

The executed development path is Konnaxion owner context → Katalyse scoped workspace/cycle/job → reviewed projection → project resource proposal → explicit owner feedback. Orgo supplies canonical task references for the video pilot; IK binds messages/receipts and C0 records draft contracts. The diagram below still represents the full target, including not-yet-admitted custody, reference and governance owners.

## Workbench and owner-preserving return

Keen Konnect remains the stable project core. Katalyse local workspaces, assemblies, studio jobs and return candidates are not a second Project authority. An owner reference and verified access are required; a deep-link parameter alone is not membership. A scope switch must clear stale permissions, subscriptions and selected work.

The target captures output through Stockage with owner receipts and Kristal semantics where relevant, then publishes scoped committed facts to the project timeline. Review and release are separate. The current 0.3 return architecture must be read alongside the executable 0.2 baseline, not as proof of the target bilateral integrations. An owner outage means stale/unavailable projections and no new privileged effects; a crashed attempt needs reconciliation before repeating any external effect. See [Workbench Delivery and Return Gates](Workbench-Delivery-and-Return-Gates).

### Snapshot code landmarks (static review)

- `backend/katalyse/workbench.py` — `terms`, `Workbench`
- `backend/katalyse/workbench_api.py` — `Input`, `Subject`, `SubmitJob`, `CorpusImport`
- `backend/katalyse/loop.py` — `check`, `hashof`, `Loop`
- `backend/katalyse/owners.py` — `OwnerPort`, `UnqualifiedOwnerPort`, `DemoOwnerPort`
- `backend/katalyse/jobs.py` — `environment`, `validate_result`, `run_tool`, `run_isolated`
- `tests/test_workbench.py` — `test_specialized_tools`, `test_worker_queue`, `test_cancellation_fences_commit`, `test_corpus_notes_pack`
- `tests/test_loop.py` — `test_recursive_return`

Owner documentation: `docs/03_ARCHITECTURE.md`, `docs/operations/QUALIFIED_RUNTIME.md`. Test files are present in the snapshot; their execution was not repeated for this wiki review.

> **v0.3.0 architecture update:** Keen Konnect is the stable canonical core. Katalyse consumes project context, performs iterative specialized work, and prepares structured, traceable return candidates for Konstruct, Stockage and Kompendio. No structural refactoring. See [Knowledge Return Loop](Knowledge-Return-Loop). Older v0.2 implementation details remain historical baseline.

## Target and implementation

The target is a modular application with a unified workbench, domain services, execution workers, owner adapters and a private working area. Konnaxion retains Keen Konnect; Katalyse extends it rather than extracting it. The current implementation uses FastAPI, SQLAlchemy, SQLite (local), fixed-function Python workers, a no-build JavaScript UI and optional React/TypeScript source. PostgreSQL is the intended database profile, not a qualified runtime claim. Earlier target documents mention Django/DRF as a proposal; v0.2.0 actually uses FastAPI.

```mermaid
flowchart TD
    K[Konnaxion / Keen Konnect] <-->|Verified context and owner contracts| W[Katalyse Workbench]
    W --> S[Eight Studios]
    S --> D[(Operational metadata)]
    S --> J[Jobs and workers]
    J --> A[Admitted technology and corpus assemblies]
    S --> ST[Stockage / Kristal]
    S --> KP[Kompendio]
    S --> P[Konfid / kOA]
    J --> IK[Interaction Kernel - adopted profiles]
```

This is the target relationship map, not a live integration diagram.

## Authority boundaries

| Object | Owner |
|---|---|
| Identity and trust | kOA / adopted identity provider |
| World, persona, context | Worlds |
| Project and membership | Konstruct |
| EkoH rating and visibility | EkoH |
| Canonical artifact custody | Stockage |
| Logical identity and provenance contract | Kristal |
| Reference intelligence | Kompendio |
| Specialized study, design, experiment and review | Katalyse |
| Tool-native object or physical booking | Declared tool/resource owner |
| Policy decision and audit | Konfid / kOA per adopted contracts |
| Delegated operational task | Orgo |

## Design invariants

One owner per authoritative lifecycle. No cross-owner database writes. World context is not project authorization. Cache and index are not authority. A blob digest is not a Kristal identity. Execution is not validation or recognition. An accepted command is not a completed external effect. Missing, denied and unavailable states are distinct. Greenfield freedom does not excuse deletion of future real data.

Canonical sources: `docs/02_INVARIANTS.md`, `docs/03_ARCHITECTURE.md`, `docs/foundations/KEEN_KONNECT.md`. See [Koali Integrations](Koali-Integrations).
