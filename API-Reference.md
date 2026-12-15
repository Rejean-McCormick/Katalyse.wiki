# API reference

## Snapshot contract reference

[Contract shapes in the snapshot](Snapshot-Contract-Reference). Reference API and assembly/command descriptors; return-chain target is not evidence of deployment.

**Snapshot references:** `docs/technical-reference/openapi.json`, `docs/contracts/assembly-manifest.schema.json`, `docs/contracts/native-command.schema.json`.


> **v0.3.0 architecture update:** Keen Konnect is the stable canonical core. Katalyse consumes project context, performs iterative specialized work, and prepares structured, traceable return candidates for Konstruct, Stockage and Kompendio. No structural refactoring. See [Knowledge Return Loop](Knowledge-Return-Loop). Older v0.2 implementation details remain historical baseline.

The running merged contract is exposed at `/api/openapi.json` and the interactive documentation at `/api/docs`. v0.2.0 records 190 published operations (172 native + 17 workbench + 1 IK inspection). Additional utility routes are outside that published count. Native target schemas and aggregate definitions are in `docs/technical-reference/`.

Demo API requests use `Authorization: Bearer <configured demo token>`. They are not production identity assertions. Native API prefix: `/api/v1`. Workbench prefix: `/api/workbench/v1`.

| Method | Workbench route (relative to prefix) | Purpose |
|---|---|---|
| GET | `/tools` | Tool IDs and samples |
| GET | `/assemblies` | Local inventory |
| GET / POST | `/workspaces/{wid}/jobs` | List / submit |
| GET | `/workspaces/{wid}/jobs/{id}` | Read job |
| GET | `/workspaces/{wid}/jobs/{id}/file` | Authorized exchange file |
| POST | `/workspaces/{wid}/jobs/{id}/cancel` | Cancel |
| GET / POST | `/workspaces/{wid}/corpus` | List / import text |
| GET | `/workspaces/{wid}/corpus/{id}` | Read document |
| GET | `/workspaces/{wid}/search?q=...` | Authorized lexical search |
| POST | `/workspaces/{wid}/citation-check` | Literal quote check |
| GET | `/workspaces/{wid}/notes` | List notes |
| POST | `/workspaces/{wid}/notes/{studio}` | Create note |
| PUT | `/workspaces/{wid}/notes/{studio}/{id}` | Revise with `If-Match` |
| GET | `/workspaces/{wid}/notes/{id}/history` | Revision history |
| POST | `/workspaces/{wid}/export` | Explicitly confirmed pack export |

`GET /api/integrations/v1/ik-profiles` inspects pinned upstream profiles; it does not invoke those profiles.

## Example job

```sh
curl -X POST 'http://127.0.0.1:8000/api/workbench/v1/workspaces/WORKSPACE_UUID/jobs' \
  -H 'Authorization: Bearer YOUR_DEMO_TOKEN' \
  -H 'Idempotency-Key: example-run-1' \
  -H 'Content-Type: application/json' \
  -d '{"tool":"research.randomize","input":{"subjects":["S1","S2","S3","S4"],"groups":["control","treatment"],"seed":42}}'
```

Replace placeholders with the workspace ID and configured token. The accepted job is queued; poll its detail endpoint for state and results. Do not assume acceptance means completion.

Implementation: `backend/katalyse/workbench_api.py`, `api.py`, `jobs.py`. See [Tools and Execution](Tools-and-Execution).

## Local knowledge-return cycle API — v0.3.0

All paths below are relative to `/api/workbench/v1/workspaces/{wid}/cycles`. The handler authenticates the configured principal. Creation requires `Idempotency-Key`; prepare and review require `If-Match`. These are local owner-bound cycle records, not remote Konnaxion mutations.

| Method | Path | Handler purpose |
|---|---|---|
| GET | base | List cycles in the workspace |
| POST | base | Start a cycle (201) |
| GET | `/{id}` | Inspect one cycle |
| POST | `/{id}/draft` | Generate draft from selected evidence |
| POST | `/{id}/prepare` | Prepare return projection; revision guard |
| POST | `/{id}/review` | Review projection; revision guard and exact digest |
| GET | `/{id}/return-package` | Export local return package |
| GET | `/{id}/history` | Read cycle history |

Draft input contains 1–30 evidence references. Review decision is `approve` or `request_changes`, with a `sha256:` projection digest and comment. Preparation contains bounded Konstruct/Stockage/Kompendio candidate sets and explicit disclosure review. Acknowledgment is not owner admission. The route count above is derived from `backend/katalyse/loop_api.py`; no external owner transport or production deployment is inferred. The earlier 190 published operations refer to the v0.2 baseline, not an asserted current live count.

## Scoped development owner adapter (December 2026)

The standalone API inventory and counts above refer to the original local baseline. The additional signed FakePlant adapter uses pinned IK draft profiles for intake, return and feedback. The Konnaxion owner exposes the project workspace flow and scoped project/resource context, alongside the native Katalyse APIs. These are not general public endpoints or production authentication. Inspect running owner OpenAPI/route declarations and pinned contracts rather than infer a new total route count. See [FakePlant Development Integration](FakePlant-Development-Integration).
