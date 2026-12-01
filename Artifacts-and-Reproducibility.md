# Artifacts and reproducibility

## Working results in v0.2.0

Jobs record parameters, environment package versions and digests; notes retain immutable revisions with `If-Match` concurrency; local documents preserve source metadata. Exports select documents, notes and jobs explicitly. A working pack contains a SHA-256 manifest and can be checked without extracting or executing contents:

```sh
python scripts/verify-working-pack.py path.zip
```

The `katalyse.local-working-pack/1` format is not a Kristal artifact or a Stockage release. Digests verify bytes, not licensing, truth, authorization, semantic identity or completeness.

## Target lifecycle

Stage permitted outputs → inspect/quarantine as required → request Stockage capture with idempotency → receive verified committed resource and revision → associate logical Kristal artifact and materialization references → permit governed transfer and replay.

Logical identity is distinct from the blob, representation and transport pack. Repacking is not a scientific revision. A restore is not a history rewrite. Preserve epistemic provenance separately from computation/build provenance. Capture the exact inputs, code/method, environment, configuration, random seeds, references, limitations and unavailable dependencies. Restricted datasets may remain with an authorized custodian and be represented by controlled references.

Distinguish repeatability, independent replication and adaptation. Validation and publication remain independent of execution and capture.

Canonical sources: `docs/09_ARTIFACTS.md`, `docs/foundations/KEEN_KONNECT.md`, `docs/integrations/kristal-framework.md`. See [Validation Studio](Validation-Studio).
