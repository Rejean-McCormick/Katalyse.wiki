# Product and scope

> **December 15, 2026 development qualification:** The local FakePlant Konnaxion–Katalyse signed draft exchange and owner readback are now qualified. This is a bounded development connection, not production owner admission. See [FakePlant Development Integration](FakePlant-Development-Integration).

> **v0.3.0 architecture update:** Keen Konnect is the stable canonical core. Katalyse consumes project context, performs iterative specialized work, and prepares structured, traceable return candidates for Konstruct, Stockage and Kompendio. No structural refactoring. See [Knowledge Return Loop](Knowledge-Return-Loop). Older v0.2 implementation details remain historical baseline.

Katalyse connects coordinated human activity to scientific and technical production. Researchers, engineers, laboratory operators, fabricators, analysts and reviewers work in a common project context without needing to replace their specialized tools.

## Target workflow

Discover knowledge and capabilities → establish a project and reference stack → define methods and requirements → execute an admitted workflow → preserve results and their conditions → review or replicate independently → transfer knowledge and capability.

## Product boundary

Katalyse owns specialized work records and their lifecycle. Konstruct owns projects and teams; Stockage owns canonical custody; Kompendio owns reference platforms, assessments, charts, stacks and packs. Konnaxion owns the high-level human articulation surface, including communication and EkoH context. Katalyse is one application, not eight new products.

Kintsugi assemblies make existing technologies and corpora usable under explicit contracts. Katalyse does not by default implement a CAD kernel, LIMS, HPC scheduler, identity provider, policy engine, universal crawler or truth oracle. It does not assume that open access implies permission to redistribute.

## Success

A recipient can understand the method, inspect available evidence, distinguish unavailable information, reproduce or challenge results where feasible and continue work without inappropriate terminal dependence on the originating hub. Activity counts alone do not demonstrate scientific value or durable capability.

Canonical source: `docs/01_PRODUCT.md`. See [Architecture](Architecture) and [Capability Observatory](Capability-Observatory).

## Référence propriétaire — snapshot du 7 décembre 2026

Repository-reported local v0.3.0 validation only.

### v0.3.0 local validation

`KATALYSE_DATABASE_URL=sqlite:///:memory: python -m pytest -q --disable-warnings`: 40 tests passed. `node --check frontend/loop.js`: passed. No browser rendering, PostgreSQL, external owner connectivity, React build, deployment or scientific qualification was tested. The new draft tool does not infer scientific findings.

Source du dépôt : `docs/implementation/V03_RETURN_LOOP_VALIDATION.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
