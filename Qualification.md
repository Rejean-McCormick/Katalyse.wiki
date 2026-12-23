# Qualification and evidence

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** Katalyse materializes a workspace/cycle/job and a digested projection; owner review, return, decision and canonical admission are distinct. No self-approval or implicit publication. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


> **December 15, 2026 development qualification:** The local FakePlant Konnaxion–Katalyse signed draft exchange and owner readback are now qualified. This is a bounded development connection, not production owner admission. See [FakePlant Development Integration](FakePlant-Development-Integration).

## Recorded December 11–15 development qualification

| Native KoaDiag validation | Result | Scope |
|---|---|---|
| `native-katalyse-tests` | PASS | Owner-native suite, recorded Dec 15 |
| `native-katalyse-fakeplant-return` | PASS | Operator-mediated FakePlant return, recorded Dec 15 |
| `native-katalyse-ik-dev-readback` | PASS | Dec 15 intermediate historical readback; 3 exchanges, 6 receipts, 2 owner stores, no duplicates |
| `native-konnaxion-fakeplant-ekoh-readback` | PASS | 6 searches, 2 teams, 5 Orgo links, historical Katalyse proposal |
| `native-konnaxion-fakeplant-industrial-readback` | PASS | 7 searches, 4 members, 4 Orgo links; no Katalyse run |

The dated owner report EkoH-Cloture-Fix01-20261215-114304-dadee463 records exit code 0 for the corrected historical IK readback. Historical contract validation no longer requires a live temporary lane; owner stores and bindings remain verified, and MAC evidence is historical only. Earlier reports capture signature tamper, expiry, replay and reviewer denial. Neither production admission nor independent scientific validation has been asserted. No tests were rerun for this wiki update.

> **v0.3.0 architecture update:** Keen Konnect is the stable canonical core. Katalyse consumes project context, performs iterative specialized work, and prepares structured, traceable return candidates for Konstruct, Stockage and Kompendio. No structural refactoring. See [Knowledge Return Loop](Knowledge-Return-Loop). Older v0.2 implementation details remain historical baseline.

## Recorded v0.3.0 local validation

> Source: `docs/implementation/V03_RETURN_LOOP_VALIDATION.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

`KATALYSE_DATABASE_URL=sqlite:///:memory: python -m pytest -q --disable-warnings`: 40 tests passed. `node --check frontend/loop.js`: passed. No browser rendering, PostgreSQL, external owner connectivity, React build, deployment or scientific qualification was tested. The new draft tool does not infer scientific findings.

## Recorded v0.2.0 development validation

**39 passed in 8.87s** in the recorded build environment. This wiki generation does not rerun the tests.

| Evidence | Recorded result |
|---|---|
| Local tool examples | 26 covered |
| Worker | Spawned process, persisted queue and fencing exercised |
| Local security | Scope checks and export rights exercised |
| Notes and corpora | Revision history, local search and citations exercised |
| Working pack | Digest verification exercised |
| IK | Pinned profile evidence checked |
| Default JavaScript | Syntax checked |
| React | Build blocked by npm registry DNS |
| PostgreSQL / Docker | Not tested |
| Live metadata | Not tested |
| Koali owner adoption | Not tested |

Reproduce local checks from the repo root after installing dependencies:

```sh
pytest -q
node --check frontend/app.js
node --check frontend/workbench.js
```

## Target qualification

Release qualification requires functional Studio journeys, negative authorization cases, owner contract conformance, live inter-repo effects and receipts, recovery drills, performance, browser/accessibility tests, license admission and evidence traceability. Record each check against an exact source version and runtime configuration. Passing unit tests is not production admission.

Canonical requirements and cases reside under `docs/qualification/`; the recorded build evidence is `docs/implementation/validation-report.json`. See [Implementation Status](Implementation-Status).
