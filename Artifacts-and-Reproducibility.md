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

## Référence propriétaire — snapshot du 7 décembre 2026

Logical target protocol, not an upstream wire schema.

### Capture protocol (logical sequence, not upstream wire schema)

1. Bind local work revision, input refs, producing actor/tool, rights and expected capture target. Stage outputs in isolated scratch; scan, check type/size and calculate byte digest.
2. Resolve project access and policy obligations, then submit idempotent capture intent to Stockage by its adopted interface. Data can stream to an authorized staging path; no permanent public URLs or direct cross-owner DB writes.
3. Stockage verifies custody metadata and bytes. When logical Kristal semantics are required, use owner-supported artifact/state profile and exact commitments; any DaaT mapping is explicit and reports losses. Keep source-native shape where appropriate.
4. Verify authoritative receipt and bind local output to canonical artifact/revision, representation and rights. Until receipt is verified, show pending or uncertain, never published.
5. Commit local binding and evidence, emit correlated committed event and release scratch only after successful reconciliation/retention rule.

Raw data, processed data, code, model, design, notebook, methods, observations, references and review evidence can be captured independently. Source capture and epistemic claim are separate links. An artifact can have multiple physical representations, each with format, digest and location policy; re-encoding/repacking is not automatically a logical revision. Restore creates explicit head change, not history rewrite. Access revocation affects resolution/custody, not a false claim that artifact never existed.

Source du dépôt : `docs/09_ARTIFACTS.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
