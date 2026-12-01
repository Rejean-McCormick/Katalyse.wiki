# Security and governance

## Current security boundary

The v0.2.0 build is a local demo. It supports explicit configured bearer tokens, synthetic scopes, local revision and state guards, and fail-closed external owner effects. It does not implement production authentication or institutional policy enforcement. The worker uses bounded fixed functions in a separate process, not a secure arbitrary-code sandbox. Never expose the demo publicly or entrust it with confidential information or hazardous equipment.

## Target

Konfid and kOA retain the authorization and policy decision boundaries. Identity, scope, context, authorization, approval, execution and audit remain distinct. World membership alone is not project authorization. Search, projections, previews and export are subject to current permissions. Revocation invalidates derived access. Institutions retain custody and governance authority.

Research safeguards include ethics/safety gates, conflict disclosure, sensitive-data minimization, controlled access and retention, separate publication rights, traceable deviations and independent review. No equipment interlock is bypassed by generic automation. EkoH ratings and votes are advisory, not proof of validity.

Public search is opt-in only; do not disclose confidential research terms. No license is inferred from public visibility. See [Kintsugi and Corpora](Kintsugi-and-Corpora), [Koali Integrations](Koali-Integrations) and `docs/12_SECURITY.md`.
