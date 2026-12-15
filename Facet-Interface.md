# Facet interface adoption — December 2026

The default local HTML/JavaScript client of Katalyse v0.3.0 was adapted to the selected Facet 0.8.0 design and the Facet 0.9.4 shared web family. The source adoption pack updates the Katalyse client and kOA-UI registry, not the native domain kernel.

## Design and architecture

- Katalyse is assigned to the `facet-web` family without a separate appearance scope. Central tokens are generated from the design registry; shared CSS is copied without rewriting. The consumer manifest records the archive and asset digests, not an invented Git revision.
- The shell, navigation, login, Studio cards, native record editors, tools and workbench share neutral material and action roles. OS appearance is the default; light/dark can be selected explicitly. Only appearance preference is persisted, not bearer credentials.
- All eight Studios, timeline, assemblies and Knowledge loop remain available. The optional React/TypeScript client is unchanged and experimental. No new color palette, backend semantics, profile activation, authorization or storage migration is implied.
- The owner-provided K logo is supplied by the dedicated logo update for the default shell; no new logo design is asserted.

## Qualification boundaries

The adoption package records design build/validate/check and JavaScript syntax PASS. The source design test suite recorded 56/57, with the same missing baseline PNG before and after; do not claim a perfect suite or independent visual/accessibility certification. The package supports a separate isolated SQLite/Playwright browser check with an API/worker and synthetic data. A successful test of the Keen Konnect project-7 Katalyse flow is evidence of that specific UI, not proof that every Katalyse Studio or the optional React client has been browser-qualified.

No additional multilingual implementation was requested in this campaign: partial French labels continue to be a limitation.

Source: `docs/implementation/FACET_ADOPTION_2026-12-11.md`, `facet-consumer.json`, `frontend/facet/` and the owner-supplied Facet/logo delivery packages. See [Getting Started](Getting-Started), [Implementation Status](Implementation-Status) and [Qualification](Qualification).
