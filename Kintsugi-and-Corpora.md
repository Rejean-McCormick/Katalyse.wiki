# Kintsugi and corpora

Kintsugi is Koali's methodology of assembling open-source technologies and corpora under a coherent experience. It is not a runtime product, separate service or repository.

## Actual v0.2.0 assemblies

| Component | Delivered behavior |
|---|---|
| NumPy | Numerical arrays and linear algebra |
| SciPy | Statistical tests, integration and numerical analysis |
| NetworkX | Dependency graphs and scheduling |
| Crossref and Europe PMC | Implemented opt-in metadata adapters, not live-qualified |
| Jupyter / OpenSCAD | Exchange-file generation only |

The runtime inventory is not evidence of owner admission. No production assemblies have been admitted. Candidate tools and corpora remain candidates.

## Target integration contract

Every annexed component needs identity/access, canonical object mapping, events, artifact capture and portability. Evaluate licensing, upstream governance, isolation, export capability, failure recovery, version pins and evidence. Link-only references are preferable when annexation would violate rights or authority. Mimic a pattern only when justified. Credit upstream contributors.

## Corpora and rights

Local text imports declare title, source, source revision, license, rights evidence, attribution and processing permission. Export requires separate permission. Search is lexical over authorized working copies and preserves source/excerpt offsets. Literal citation checking is not scientific entailment. No proprietary corpus is bundled, and rights declarations are not independently verified.

Public search is disabled by default. On the worker, set `KATALYSE_ALLOW_PUBLIC_SEARCH=1` and an appropriate `KATALYSE_SEARCH_CONTACT` for Crossref, then restart. Explicitly confirm that the query is public in the tool input. Never send confidential queries. The adapters use fixed HTTPS endpoints, bounded requests and no full-text downloads. See [Crossref REST API](https://www.crossref.org/documentation/retrieve-metadata/rest-api/) and [Europe PMC REST service](https://europepmc.org/RestfulWebService).

Canonical sources: `docs/07_KINTSUGI.md`, `docs/kintsugi/ASSEMBLY_ADMISSION.md`, `docs/kintsugi/CORPUS_ADMISSION.md`, `docs/08_CORPORA.md`. See [Knowledge Explorer](Knowledge-Explorer).

## Référence propriétaire — snapshot du 7 décembre 2026

Owner admission contract; not arbitrary execution permission.

### Open corpus admission, custody and citation

A corpus is not assumed open because its API is reachable. Establish dataset/license/version, per-item rights, attribution, redistribution and derived-work permissions, source terms, access controls and retention. This page is the target decision workflow, not verification of third-party current licenses or terms.

| Candidate domain | Candidate source(s) | Initial retrieval mode | Risk to examine before admission |
|---|---|---|---|
| Literature | OpenAlex, Crossref, Europe PMC, DOAJ, arXiv | metadata/link and rights-qualified content | metadata vs full text license, versions and author rights |
| Dataset discovery | DataCite, Zenodo, OpenAIRE | metadata plus authorized snapshot | item-specific license, embargo, personal data |
| Chemistry | PubChem, ChEBI | structured source records | contributor-specific terms and identity ambiguity |
| Biology | UniProt, Ensembl | versioned reference data | database versions, attribution, controlled-access associations |
| Materials | Materials Project, NOMAD | query and allowed dataset export | API terms, computed provenance, access limits |
| Geography | OpenStreetMap | approved extract or API | attribution/share-alike and derived database duties |
| Mathematics | DLMF, OEIS | reference or approved content | terms and corpus-specific redistribution restrictions |
| Open hardware | KiCad libraries and qualified design repositories | pinned revision and file license | mixed component licenses, trademark/IP, safety disclaimers |
| Engineering standards | standards bodies and institutional platforms | link-only by default | copyrighted standards, access and copying restrictions |

### Lifecycle

Propose a source via Kompendio; assess capability and trust separately from content rights. Define corpus scope and retrieval recipe, expected records, source revision, provenance, language and representation policy. Verify access from trusted host; resolve authorization per request. Capture original source reference/checksum when available; no claim to custody without owner receipt. Normalize into an explicitly noncanonical working view, record transform/loss and missingness. Retain only permitted bytes, derived index and evidence; enforce per-item overrides. Publish export only if rights permit. Revocation/expiry triggers index and cache removal, prevents new access, and records a minimized tombstone; retain legally required history only under approved policy.

DaaT contextual bundle is a selection and presentation artifact, not a canonical scientific graph. Skope/EncyK acquisition and Médiathèque source custody remain separate where used. No generic DaaT import contract exists for arbitrary source custody in the supplied boundary note. For semantic authoring use qualified Kristal/Kit and evidence-backed namespace/crosswalk review. No label-only identity merge. Use SemantiK and diK for localized reading, not alteration of source claims.

Source du dépôt : `docs/kintsugi/CORPUS_ADMISSION.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
