# Resource Exchange

## v0.2.0 implementation

Interval subtraction, qualitative before/after comparison across ten capability dimensions.

**Remaining target work:** Live calendars, owner-confirmed reservations, agreements and federated exchange.

### Registered tools

- `exchange.windows`
- `exchange.capability`

Tool samples are available in [Tools and Execution](Tools-and-Execution).

---

## v0.3.0: how this Studio participates in the return cycle

This Studio retains its v0.2 native objects and tools. The local workbench now lets an authorized operator select evidence from existing jobs, notes, corpora and native objects, prepare an explicit reviewed return candidate, and link a successor intention. The standalone Studio does not dispatch the candidate directly; the separate [FakePlant development adapter](FakePlant-Development-Integration) qualifies a project-level signed return, not a Studio-specific external admission. The Studio does not replace Keen Konnect, Stockage, Kompendio or an operational authority. A reviewed candidate remains `not_dispatched`, `owner_acceptance=false`, `canonical_artifact=false`. The return is not scientific validation. See [Knowledge Return Loop](Knowledge-Return-Loop) and [Implementation Status](Implementation-Status) for the exact local gates and reported tests.

## Complete target specification (not fully implemented)

### Purpose and scope

Move from discovery of technical resources to owner-authorized access, execution and transfer across institutions. The owner of the physical or computational resource remains authoritative over availability and safety.

### Roles and authority

Resource custodian publishes offers and constraints; applicant submits purpose and interval; institutional authority approves agreement; operator validates safety and training; booking owner confirms reservation; assessor records capability outcomes.

### End-to-end user journey

Find offer through Kompendio-linked resource projection; check capability, geography/remote access, prerequisites and evidence; request interval and purpose; collect required approvals; reserve through owner; confirm before use; record actual usage and incidents; close and link transfer/maintenance evidence to Observatory.

### Interface specification

Offer directory shows custodian, capability, access modes, restrictions, last verification and availability source. Request form separates desired window, time zone, purpose, training, terms and agreement. Booking panel distinguishes pending approval, owner-confirmed reservation and active use. Institutional dashboard shows commitments and capability trajectories without global ranking.

### Functional services and business invariants

1. Offers reference a custodian and owner schedule; a displayed availability estimate is not a booking.

2. A request, policy approval, owner reservation and actual execution are separate states; no local success without owner receipt.

3. Overlapping reservations must be resolved atomically by resource owner; local lock alone is not sufficient across institutions.

4. Agreement reference does not itself grant permission; current scope, identity and authorization checked before use.

5. Cancellation, expiry or revocation may require owner reconciliation and safe local stop; preserve permitted history.

6. Capability and dependency observations are separate, evidence-based vectors; no universal score or inferred lack of capability from missing data.

### Native objects, lifecycle and API

All routes are workspace-scoped. The repository files `docs/technical-reference/openapi.json` and `docs/technical-reference/domain-catalog.json` govern exact shape. All create/transition requests are authorized server-side, revision-guarded and logged; this document does not define a foreign wire protocol.

**Transition rule for every object below.** Each transition requires exact prior revision and state; sensitive transitions additionally require an owner decision, receipt or verified evidence as specified above. Local changes are proposals, not evidence of external success.

### `ResourceOffer`

Initial state: `draft`. Collection: `GET/POST /workspaces/{workspace_id}/resource-offers`; detail and transition endpoints use the immutable local UUID.

| Field | Type | Create rule |
|---|---|---|
| `custodian_ref` | `ref` | required |
| `resource_type` | `text` | required |
| `capability` | `text` | required |
| `location` | `text` | required |
| `access_conditions` | `text` | required |
| `owner_schedule_ref` | `ref` | required |



Allowed transitions: `draft → published`, `published → retired`, `published → suspended`, `suspended → published`.


### `AccessRequest`

Initial state: `requested`. Collection: `GET/POST /workspaces/{workspace_id}/access-requests`; detail and transition endpoints use the immutable local UUID.

| Field | Type | Create rule |
|---|---|---|
| `offer_ref` | `ref` | required |
| `purpose` | `text` | required |
| `requested_start` | `date` | required |
| `requested_end` | `date` | required |
| `constraints` | `text` | required |
| `decision_ref` | `ref` | server/guarded transition |
| `reservation_ref` | `ref` | server/guarded transition |



Allowed transitions: `active → ended`, `approved → reserved`, `assessed → approved`, `assessed → denied`, `requested → assessed`, `reserved → active`, `reserved → cancelled`, `reserved → expired`.


### `CooperationAgreementRef`

Initial state: `proposed`. Collection: `GET/POST /workspaces/{workspace_id}/agreement-refs`; detail and transition endpoints use the immutable local UUID.

| Field | Type | Create rule |
|---|---|---|
| `party_refs` | `refs` | required |
| `signed_agreement_ref` | `ref` | required |
| `terms_version` | `text` | required |
| `valid_from` | `date` | required |
| `valid_until` | `date` | required |
| `authorized_scopes` | `texts` | required |



Allowed transitions: `proposed → verified`, `verified → expired`, `verified → revoked`.


### `CapabilityObservation`

Initial state: `draft`. Collection: `GET/POST /workspaces/{workspace_id}/capability-observations`; detail and transition endpoints use the immutable local UUID.

| Field | Type | Create rule |
|---|---|---|
| `subject_ref` | `ref` | required |
| `function` | `text` | required |
| `dimension` | `enum(operate,diagnose,maintain,interpret,validate,adapt,govern,transmit,remember,reconfigure)` | required |
| `context` | `text` | required |
| `finding` | `text` | required |
| `evidence_refs` | `refs` | required |
| `assessor_ref` | `ref` | required |
| `observed_at` | `date` | required |
| `uncertainty` | `text` | required |



Allowed transitions: `draft → recorded`, `recorded → reviewed`.


### `DependencyObservation`

Initial state: `draft`. Collection: `GET/POST /workspaces/{workspace_id}/dependency-observations`; detail and transition endpoints use the immutable local UUID.

| Field | Type | Create rule |
|---|---|---|
| `subject_ref` | `ref` | required |
| `function` | `text` | required |
| `dependency_type` | `text` | required |
| `provider_ref` | `ref` | required |
| `alternatives` | `text` | required |
| `switching_cost` | `text` | required |
| `evidence_refs` | `refs` | required |
| `observed_at` | `date` | required |



Allowed transitions: `draft → recorded`, `recorded → reviewed`.


### Kintsugi assembly and Koali integration

Owner booking systems, HPC schedulers and InvenTree for appropriate inventory; use connectors rather than create universal inventory. Orgo manages operational obligations where designated; Konstruct holds project coordination.

### Artifact and provenance lifecycle

Offer revision, request, approval/denial, agreement reference, owner reservation receipt, usage and transfer evidence, capability/dependency observations.

The capture workflow records the staged digest, rights, local revision and requested Stockage operation. It awaits the canonical receipt before advertising a durable artifact. Any semantic graph is authored by the qualified owner and profile, not by a Studio CRUD route.

### Failure modes and recovery

Owner schedule unreachable: show unknown, do not confirm. Reservation response lost: reconcile using idempotency and owner lookup. Agreement expires: deny new use and request safe handling of active work according to owner policy.

### Qualification

### QC-08-01 — Overlapping reservation

Given: Two projects request the same exclusive resource interval.

Expected: Owner confirms at most one reservation; other receives conflict or alternate offer.

### QC-08-02 — Expired agreement

Given: Attempt to start usage after agreement expiry.

Expected: Current authorization fails, reservation alone cannot grant access.

### QC-08-03 — Capability missingness

Given: Compare baseline with no evidence to observed capability.

Expected: Missingness shown, not zero; no aggregate rank or automatic causal claim.

Source: `docs/studios/exchange.md`.
