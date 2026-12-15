# Laboratory Studio

## v0.2.0 implementation

Calibration regression, independent uncertainty propagation, measurements/missingness, working log.

**Remaining target work:** ELN integration, instrument custody, calibration authorities, acquisition and scheduling.

### Registered tools

- `laboratory.calibration`
- `laboratory.uncertainty`
- `laboratory.measurements`

Tool samples are available in [Tools and Execution](Tools-and-Execution).

---

## v0.3.0: how this Studio participates in the return cycle

This Studio retains its v0.2 native objects and tools. The local workbench now lets an authorized operator select evidence from existing jobs, notes, corpora and native objects, prepare an explicit reviewed return candidate, and link a successor intention. The standalone Studio does not dispatch the candidate directly; the separate [FakePlant development adapter](FakePlant-Development-Integration) qualifies a project-level signed return, not a Studio-specific external admission. The Studio does not replace Keen Konnect, Stockage, Kompendio or an operational authority. A reviewed candidate remains `not_dispatched`, `owner_acceptance=false`, `canonical_artifact=false`. The return is not scientific validation. See [Knowledge Return Loop](Knowledge-Return-Loop) and [Implementation Status](Implementation-Status) for the exact local gates and reported tests.

## Complete target specification (not fully implemented)

### Purpose and scope

Record controlled execution of laboratory and field procedures, with traceable samples, equipment, calibration, deviations, measurements and safety constraints. No laboratory instrument is controlled solely because it is listed in a project.

### Roles and authority

Lab supervisor admits procedures and instruments; operator executes under assigned scope; sample custodian signs transfers; calibration authority supplies records; safety/ethics authority approves use; reviewers read only permitted evidence.

### End-to-end user journey

Select an approved protocol; verify training, instrument and sample access; reserve resource through Exchange; register samples and chain of custody; capture observations manually or via qualified connector; record deviations and incidents; close the run; send permitted raw data and methods to Stockage and Data Studio.

### Interface specification

Run console with pinned protocol, checklist, operator, safety notices and access expiry. Sample ledger shows custody events and pseudonymous IDs, never protected identities in broad timelines. Instrument panel shows calibration status, units, last owner verification, and read-only mode if control is not admitted. Observation table supports batch ingestion, qualifier, uncertainty, missing value and correction link.

### Functional services and business invariants

1. Run readiness requires pinned protocol, authorized operator, required calibration and safety approval, and valid reservation where applicable.

2. A measurement stores quantity/unit, uncertainty or explicit missingness, timestamp and source; no replacement of missing values with zero.

3. Samples keep owner-scoped pseudonymous IDs, chain-of-custody events and disposal records; biological/participant identifiers are not project-wide metadata.

4. Deviations record reason, time, affected steps and disposition. A deviation does not alter the executed protocol.

5. Instrument control requires owner-approved command capability, interlocks and local supervision; no generic remote actuation from an imported document or AI suggestion.

6. Capture originals under rights; corrections append a new linked observation, not an overwrite.

### Native objects, lifecycle and API

All routes are workspace-scoped. The repository files `docs/technical-reference/openapi.json` and `docs/technical-reference/domain-catalog.json` govern exact shape. All create/transition requests are authorized server-side, revision-guarded and logged; this document does not define a foreign wire protocol.

**Transition rule for every object below.** Each transition requires exact prior revision and state; sensitive transitions additionally require an owner decision, receipt or verified evidence as specified above. Local changes are proposals, not evidence of external success.

### `Experiment`

Initial state: `planned`. Collection: `GET/POST /workspaces/{workspace_id}/experiments`; detail and transition endpoints use the immutable local UUID.

| Field | Type | Create rule |
|---|---|---|
| `protocol_id` | `uuid` | required |
| `protocol_revision` | `int` | required |
| `operator_ref` | `ref` | required |
| `planned_start` | `date` | required |
| `planned_end` | `date` | required |
| `resource_refs` | `refs` | required |
| `safety_ref` | `ref` | optional |



Allowed transitions: `planned → cancelled`, `planned → ready`, `ready → cancelled`, `ready → running`, `running → aborted`, `running → completed`, `running → failed`.


### `Observation`

Initial state: `recorded`. Collection: `GET/POST /workspaces/{workspace_id}/observations`; detail and transition endpoints use the immutable local UUID.

| Field | Type | Create rule |
|---|---|---|
| `experiment_id` | `uuid` | required |
| `observed_at` | `date` | required |
| `property` | `text` | required |
| `quantity` | `number` | optional |
| `unit` | `text` | optional |
| `uncertainty` | `number` | optional |
| `missing_reason` | `text` | optional |
| `instrument_ref` | `ref` | optional |
| `calibration_ref` | `ref` | optional |
| `source_ref` | `ref` | required |
| `corrects_id` | `uuid` | optional |



Allowed transitions: `recorded → superseded`.


### `SampleCustody`

Initial state: `recorded`. Collection: `GET/POST /workspaces/{workspace_id}/sample-custody`; detail and transition endpoints use the immutable local UUID.

| Field | Type | Create rule |
|---|---|---|
| `experiment_id` | `uuid` | required |
| `sample_ref` | `ref` | required |
| `from_custodian` | `ref` | required |
| `to_custodian` | `ref` | required |
| `occurred_at` | `date` | required |
| `condition` | `text` | required |



Allowed transitions: `recorded → acknowledged`, `recorded → disputed`.


### `Deviation`

Initial state: `reported`. Collection: `GET/POST /workspaces/{workspace_id}/deviations`; detail and transition endpoints use the immutable local UUID.

| Field | Type | Create rule |
|---|---|---|
| `experiment_id` | `uuid` | required |
| `protocol_step` | `text` | required |
| `occurred_at` | `date` | required |
| `reason` | `text` | required |
| `impact` | `text` | required |
| `disposition` | `text` | required |



Allowed transitions: `assessed → closed`, `reported → assessed`.


### Kintsugi assembly and Koali integration

eLabFTW or openBIS candidates for ELN/LIMS, instrument vendor-approved APIs, read-only CSV/device exports as baseline. Annex one owner for sample inventory; no mirrored inventory writes.

### Artifact and provenance lifecycle

Pinned protocol, sample custody chain, instrument/calibration reference, observations and correction lineage, deviations, incident reference, closure record.

The capture workflow records the staged digest, rights, local revision and requested Stockage operation. It awaits the canonical receipt before advertising a durable artifact. Any semantic graph is authored by the qualified owner and profile, not by a Studio CRUD route.

### Failure modes and recovery

Calibration expired: readiness fails. Connection lost: mark measurements as incomplete, retain last verified receipt; do not repeat an effect on reconnect without reconciliation. Safety incident: halt or refer to local safety owner, preserve minimized evidence.

### Qualification

### QC-03-01 — Calibration expired

Given: Prepare a run with an expired instrument calibration.

Expected: Run cannot become ready; exact failing prerequisite is displayed.

### QC-03-02 — Observation correction

Given: Correct a recorded measurement.

Expected: Original and correction remain linked, and downstream analyses pin the chosen revision.

### QC-03-03 — Disconnected device

Given: Lose connection during a read or effect.

Expected: Uncertain status is explicit; reconcile before retry and do not fabricate measurements.

Source: `docs/studios/laboratory.md`.
