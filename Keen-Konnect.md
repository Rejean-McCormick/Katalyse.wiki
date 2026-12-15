# Keen Konnect foundation

> **v0.3.0 architecture update:** Keen Konnect is the stable canonical core. Katalyse consumes project context, performs iterative specialized work, and prepares structured, traceable return candidates for Konstruct, Stockage and Kompendio. No structural refactoring. See [Knowledge Return Loop](Knowledge-Return-Loop). Older v0.2 implementation details remain historical baseline.

Keen Konnect remains native to Konnaxion and retains three submodules. The extension enriches these responsibilities without creating competing owners.

| Foundation | Responsibility | Katalyse extension |
|---|---|---|
| Konstruct | Project, membership, high-level coordination | Research, engineering and specialized work records |
| Stockage | Canonical custody, capture, revision binding, access and export | Creation and analysis of working results |
| Kompendio | Platform registry, capability matrix, evidence-backed ratings, charts, stacks and packs | Rights-aware exploration of content and resource use |

A workspace binds a verified project and scope in the target. Project administration, direct messages, EkoH scores and general governance remain in Konnaxion. Orgo-owned tasks must not become independently editable tasks in Konstruct.

Stockage capture requires an owner-confirmed receipt; a local working pack does not count as admission. Kompendio's Trusted state is evidence-based and contestable; it does not confer truth on a scientific claim. Katalyse must not mirror proprietary catalogs or turn a retrieved paper into a new platform record.

The standalone demo still uses synthetic context. The separate FakePlant development adapter resolves authorized project context from the local Konnaxion owner (p4/p7), reads the three canonical Orgo tasks in p7 and returns a reviewed, traceable resource proposal. This does not establish production identity, canonical capture or all reference-stack ports. See [FakePlant Development Integration](FakePlant-Development-Integration).

Canonical source: `docs/foundations/KEEN_KONNECT.md`. See [Artifacts and Reproducibility](Artifacts-and-Reproducibility) and [Koali Integrations](Koali-Integrations).

## Foundation services and local consumer contract

> Source: `docs/foundations/KEEN_KONNECT.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Konstruct — project coordination

A project contains identity, title, intent, status, responsible team, World/tenant scope, membership and role references, coordination tasks, resources, decisions and activity references. Create, update, suspend, archive and authorize these objects in Konnaxion. Project administrator controls membership and high-level configuration but cannot override institutional policy or scientific review. A Katalyse workspace binds exactly one verified project and scope; multiple Studios share it. A user can work entirely in Konstruct without Katalyse. A project may have no scientific or engineering activity.

Konstruct task ownership is explicit: a native coordination task may be edited by its owner; an Orgo-owned operational Task is projected read-only or linked, never double-mastered. Katalyse links work products and operational references to the project timeline, with disclosure appropriate to audience. Direct messaging, project membership and EkoH ratings remain in Konnaxion. Real-time collaboration uses the approved owner channel and tool-specific coauthoring, not a second general messaging platform. An AI collaborator suggestion is advisory and bounded by visibility.

The supplied Konstruct note identifies 40-member space cap, 150 MB blueprint upload, specified blueprint types, and LiveKit as candidate configuration. These are inherited source facts, not a mandate to impose 150 MB on all scientific datasets. Distinguish small UI attachment ingress from large dataset/streaming transfer. Greenfield limits are profile-bound and security-reviewed. Do not freeze old route paths solely because they were documented.

### Stockage — resource custody and artifact lifecycle

Stockage owns project resource records, logical associations to project, access classification, capture admission, materialization references, history and authorized export. Katalyse owns production metadata and staging intent only. Kristal supplies artifact, identity, provenance, derivation and materialization semantics through an admitted profile. Physical substrate (object store, on-prem repository or source-held bytes) remains replaceable. No client uses a raw bucket URL as authorization. A representation has digest, media type, size and rights; a logical artifact has its owner and logical commitment. These are distinct from the native Katalyse record and source tool identity.

Upload/capture flow: validate project context → obtain rights and policy → stage bytes with checksum and size → quarantine and inspect type/malware → submit idempotent capture intent → Stockage commits resource/revision and owner references → verify receipt → advertise durable artifact. Large inputs may be held by an authorized institutional custodian and captured as pinned references and metadata, with verified availability and omissions. Do not require mirroring restricted data. For versioning, create immutable committed revision and point head to it; restore produces a new head/operation with history retained. A delete request removes visibility or triggers governed retention, not silent historical revision. Granular document access intersects project context with owner policy; permission revocation invalidates derived search and preview access. Search, previews and vector representations are disposable projections. Websocket messages are not the source of truth.

### Kompendio — reference intelligence

A ReferencePlatform is a website/platform-level object with canonical URL, type, domain, tags, access model, openness class, IP risk, 2–10 canonical entrypoints, capability matrix, trust state and verification date. Capability matrix covers formats, exports, API, auth, stability and limitations. Assessment is multidimensional and evidence-backed: reliability/correctness, coverage, usefulness, UX, interoperability, openness and stability. Retain raw scores and reviewer context; optional EkoH/Smart Vote weighting is advisory and transparent. Never convert trusted platform into scientific truth.

A ReferenceChart holds claims with citations, scope and source platform references, revision and validation state. Draft → Reviewed → Published; no silent edit of published version. A ReferenceStack groups platform IDs and pinned chart revisions in a stated context. ReferencePack exports metadata, charts, evidence pointers and integrity manifest; import verifies digests and rights before activation. A dispute carries counterevidence and revalidation outcome; downgrade and supersession are preserved. Platform promotion Draft → Reviewed → Trusted requires evidence and reviewer permission. A trusted status can expire or be challenged.

Katalyse Knowledge Explorer consumes these objects without creating another authoritative platform catalog. Search sessions, retrieved individual items, contextual bundles and corpus rights bindings are Katalyse working objects or source-owned references. Katalyse can propose additions/assessments through the owner, not silently promote them. The native modes remain link-only, evidence capture, artifact pinning, and admitted sidecar connector. A source without redistribution rights may remain link-only. Kintsugi enables open corpus assembly only outside the platform-level registry and with explicit custody and license admission.

### Required product-local consumer interface

These are conceptual ports, not assertions of existing Konnaxion URLs. Adopt exact owner contracts before production.

| Intent | Owner | Expected evidence | Denial/recovery |
|---|---|---|---|
| Resolve project and current actor context | Konstruct/Worlds/identity owner | scoped project, membership, revision, policy context | deny absent, stale, mismatch or inaccessible |
| Read contextual expertise | EkoH | allowed rating view, context and timestamp | return unavailable/hidden without leaking value |
| Read pinned reference stack | Kompendio | chart/platform versions, trust and license context | partial or unavailable coverage, no automatic replacement |
| Propose platform/chart change | Kompendio | review submission and final owner decision | rejected proposal retained locally, no Trusted state minted |
| Capture result | Stockage | committed resource/revision, artifact ref, rights and digest | uncertain intent, reconcile; no second effect |
| Project activity projection | Konstruct | owner event receipt or read projection | stale marker; no direct DB write |

Katalyse owner-native tests verify each port against simulated failure; bilateral fixtures and real owner runtime are required for integration qualification. The four supplied Keen Konnect specifications are registered in `../integrations/source-register-v2.json`.
