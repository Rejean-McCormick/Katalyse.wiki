# Architecture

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
