# Knowledge Explorer

## v0.2.0 implementation

Authorized text working copies, lexical search, exact quotations, Crossref/Europe PMC metadata adapter.

**Remaining target work:** DaaT/Kompendio owner adoption, full semantic and federated corpus pipeline, custody, rights verification.

### Registered tools

- `explorer.metadata-search`

Tool samples are available in [Tools and Execution](Tools-and-Execution).

---

## v0.3.0: how this Studio participates in the return cycle

This Studio retains its v0.2 native objects and tools. The local workbench now lets an authorized operator select evidence from existing jobs, notes, corpora and native objects, prepare an explicit reviewed return candidate, and link a successor intention. The standalone Studio does not dispatch the candidate directly; the separate [FakePlant development adapter](FakePlant-Development-Integration) qualifies a project-level signed return, not a Studio-specific external admission. The Studio does not replace Keen Konnect, Stockage, Kompendio or an operational authority. A reviewed candidate remains `not_dispatched`, `owner_acceptance=false`, `canonical_artifact=false`. The return is not scientific validation. See [Knowledge Return Loop](Knowledge-Return-Loop) and [Implementation Status](Implementation-Status) for the exact local gates and reported tests.

## Complete target specification (not fully implemented)

### Purpose and scope

Enable rights-aware exploration of scientific and technical materials without turning Kompendio into a crawler or inventing a second source custody or semantic identity authority.

### Roles and authority

Researcher selects sources; curator maintains Kompendio platform assessment; source custodian controls disclosure; corpus steward approves license and ingestion; semantic reviewer approves crosswalk proposals; users review AI-generated synthesis.

### End-to-end user journey

Select project and pinned Reference Stack; filter sources by access, type and trust; plan bounded query; use admitted DaaT information bridge or owner connector; show result references, retrieval coverage and rights; select permitted items; build contextual bundle; verify citations; request custody/capture or semantic authoring through appropriate owner; link result to study.

### Interface specification

Source selector shows canonical entrypoints, capability matrix, evidence-backed assessment and last verification. Search panel shows query plan, filters, per-source status, continuation and excluded scope. Results distinguish source, snapshot, representation, license and access; citation inspector shows exact evidence and missingness. Bundle builder previews rights and budget; AI output marked untrusted and citations checked.

### Functional services and business invariants

1. Kompendio retains platform-level registry, assessments, chart and stack versions; a retrieved paper is not a new canonical platform.

2. DaaT information bridge can prepare contextual bundles; no automatic Kristal publication or semantic recognition from a bundle.

3. Skope/EncyK acquisition and Médiathèque custody are distinct: an accepted receipt is not read authorization; owner-approved disclosure required.

4. Index only permitted fields; filter at query and retrieval, including snippets, facets, counts and cached embeddings.

5. Unknown license or rights blocks mirroring/redistribution; link-only metadata if allowed. Keep source-specific limits and attribution.

6. Lexical candidate, external Q/P and internal KQ/KP remain distinct; no exactMatch without evidence and accepted owner decision.

### Native objects, lifecycle and API

All routes are workspace-scoped. The repository files `docs/technical-reference/openapi.json` and `docs/technical-reference/domain-catalog.json` govern exact shape. All create/transition requests are authorized server-side, revision-guarded and logged; this document does not define a foreign wire protocol.

**Transition rule for every object below.** Each transition requires exact prior revision and state; sensitive transitions additionally require an owner decision, receipt or verified evidence as specified above. Local changes are proposals, not evidence of external success.

### `CorpusBinding`

Initial state: `draft`. Collection: `GET/POST /workspaces/{workspace_id}/corpus-bindings`; detail and transition endpoints use the immutable local UUID.

| Field | Type | Create rule |
|---|---|---|
| `source_platform_ref` | `ref` | required |
| `source_revision` | `text` | required |
| `license_evidence_ref` | `ref` | required |
| `retrieval_recipe` | `text` | required |
| `rights_profile` | `ref` | required |



Allowed transitions: `admitted → retired`, `admitted → suspended`, `draft → in_review`, `in_review → admitted`, `in_review → rejected`, `suspended → admitted`.


### `SearchSession`

Initial state: `planned`. Collection: `GET/POST /workspaces/{workspace_id}/search-sessions`; detail and transition endpoints use the immutable local UUID.

| Field | Type | Create rule |
|---|---|---|
| `query` | `text` | required |
| `binding_refs` | `refs` | required |
| `max_results` | `int` | required |
| `purpose` | `text` | required |



Allowed transitions: `planned → cancelled`, `planned → running`, `running → complete`, `running → failed`, `running → partial`.


### `ContextBundle`

Initial state: `draft`. Collection: `GET/POST /workspaces/{workspace_id}/context-bundles`; detail and transition endpoints use the immutable local UUID.

| Field | Type | Create rule |
|---|---|---|
| `search_id` | `uuid` | required |
| `selected_refs` | `refs` | required |
| `rights_refs` | `refs` | required |
| `coverage` | `text` | server/guarded transition |
| `omissions` | `texts` | required |



Allowed transitions: `draft → reviewed`, `reviewed → draft`, `reviewed → sealed`, `sealed → withdrawn`.


### `CitationCheck`

Initial state: `recorded`. Collection: `GET/POST /workspaces/{workspace_id}/citation-checks`; detail and transition endpoints use the immutable local UUID.

| Field | Type | Create rule |
|---|---|---|
| `bundle_id` | `uuid` | required |
| `claim` | `text` | required |
| `source_ref` | `ref` | required |
| `finding` | `enum(supported,contradicted,unverifiable)` | required |
| `reason` | `text` | required |



Allowed transitions: `recorded → reviewed`.


### Kintsugi assembly and Koali integration

DaaT information bridge candidate; OpenSearch or authorized source search; corpus candidates OpenAlex, Crossref, DataCite, arXiv, Europe PMC, Zenodo, PubChem, ChEBI, UniProt and NOMAD. Verify per-source rights and actual endpoints before enabling; no assumption all content is openly redistributable.

### Artifact and provenance lifecycle

Query plan, source selection, snapshot/reference, rights decision, retrieval receipt, coverage, citation evidence, contextual bundle and review.

The capture workflow records the staged digest, rights, local revision and requested Stockage operation. It awaits the canonical receipt before advertising a durable artifact. Any semantic graph is authored by the qualified owner and profile, not by a Studio CRUD route.

### Failure modes and recovery

Source API unavailable: return partial coverage and reason, not zero matches. Stale access: remove cached visibility and deny retrieval. Prompt injection in retrieved text: treat as data, no execution or credentials. Invalid citation: flag and block verified synthesis.

### Qualification

### QC-07-01 — Partial source failure

Given: One of three source connectors times out.

Expected: Two sources remain visible; the third is marked unavailable and coverage is partial.

### QC-07-02 — Restricted snippet

Given: Search for a term occurring only in another scope.

Expected: No result, count, snippet or facet reveals it.

### QC-07-03 — Lexical collision

Given: Two KQ entities share a label and one external Q candidate.

Expected: No merge or exactMatch; reviewer sees distinct namespaces and evidence.

Source: `docs/studios/explorer.md`.

For knowledge return, preserve missingness, rights, uncertainty and provenance; scope denial, stale evidence and disclosure review are local return-cycle gates, not independent qualification of the federated corpus pipeline. See [Knowledge Return Loop](Knowledge-Return-Loop).
