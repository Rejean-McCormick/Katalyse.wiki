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
