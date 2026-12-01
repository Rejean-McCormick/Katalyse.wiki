# API reference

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
