# Security and governance

## Current security boundary

The v0.2.0 build is a local demo. It supports explicit configured bearer tokens, synthetic scopes, local revision and state guards, and fail-closed external owner effects. It does not implement production authentication or institutional policy enforcement. The worker uses bounded fixed functions in a separate process, not a secure arbitrary-code sandbox. Never expose the demo publicly or entrust it with confidential information or hazardous equipment.

## Development IK and project-flow boundary (December 15)

The FakePlant draft transport uses temporary peer keys, exact pinned profiles, a single selected project/World/release lane, owner context, signature verification, expiry and idempotency. Negative tests rejected altered signatures, expired lanes, author self-review and unauthorized project access. The browser pilot uses distinct explicit demo roles, not independent real identity. Minimal disclosure excludes personal dossiers and Orgo credentials. Historical readback verifies persisted envelopes and receipts without recreating expired transport keys; it cannot reauthenticate destroyed MAC evidence. Production identity, policy and workload isolation remain open. See [FakePlant Development Integration](FakePlant-Development-Integration).

## Target

Konfid and kOA retain the authorization and policy decision boundaries. Identity, scope, context, authorization, approval, execution and audit remain distinct. World membership alone is not project authorization. Search, projections, previews and export are subject to current permissions. Revocation invalidates derived access. Institutions retain custody and governance authority.

Research safeguards include ethics/safety gates, conflict disclosure, sensitive-data minimization, controlled access and retention, separate publication rights, traceable deviations and independent review. No equipment interlock is bypassed by generic automation. EkoH ratings and votes are advisory, not proof of validity.

Public search is opt-in only; do not disclose confidential research terms. No license is inferred from public visibility. See [Kintsugi and Corpora](Kintsugi-and-Corpora), [Koali Integrations](Koali-Integrations) and `docs/12_SECURITY.md`.

## Référence propriétaire — snapshot du 7 décembre 2026

Target governance and local enforcement; no production authorization implied.

### Enforcement and evidence

Authenticate actor and workload; validate request scope and state; resolve applicable decision; verify obligations and approval; perform permitted action; commit minimized evidence and correlation. Audit records include actor/workload refs, action, resource/revision, decision/approval refs, timestamp, reason and outcome, not raw scientific data or secrets. Separate local atomic event from Audit Broker receipt and reconciliation. Security response uses owner-approved Konfid/kOA workflows; local containment (disable session, quarantine, cancel queued job) only within delegated authority. Emergency local admin recovery is protected, audited and tested; never fabricate identity. Existing valid sessions can operate under local session policy; new SSO may fail cleanly. Federated-only tenant policy still requires controlled administrative recovery.

Source du dépôt : `docs/12_SECURITY.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
