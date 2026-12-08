# Contract shapes in the snapshot

**Snapshot / référence : 2026-12-07.** Reference API and assembly/command descriptors; return-chain target is not evidence of deployment.

Static extract of checked-in descriptors, not a validator. Nested constraints, references, composed schemas and native behavior must be checked in the original files.

[Related reference](API-Reference) · [Home](Home)

## `docs/technical-reference/openapi.json`

SHA-256: `d0664a1ae115ac1d6478bbbf4afa327bcb77daa92628f5364283b0017847467a`

OpenAPI `3.1.0` — Katalyse Native API; version `2.0.0`. Routes below are declarations, not live checks.

| Method | Path | Operation / summary | Declared response codes |
|---|---|---|---|
| GET | `/assemblies` | listAssemblies | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces` | listWorkspace | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces` | createWorkspace | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{id}` | getWorkspace | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{id}/revisions` | reviseWorkspace | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{id}/transitions` | transitionWorkspace | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/access-requests` | listAccessRequest | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/access-requests` | createAccessRequest | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/access-requests/{id}` | getAccessRequest | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/access-requests/{id}/revisions` | reviseAccessRequest | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/access-requests/{id}/transitions` | transitionAccessRequest | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/agreement-refs` | listCooperationAgreementRef | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/agreement-refs` | createCooperationAgreementRef | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/agreement-refs/{id}` | getCooperationAgreementRef | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/agreement-refs/{id}/revisions` | reviseCooperationAgreementRef | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/agreement-refs/{id}/transitions` | transitionCooperationAgreementRef | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/analysis-plans` | listAnalysisPlan | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/analysis-plans` | createAnalysisPlan | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/analysis-plans/{id}` | getAnalysisPlan | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/analysis-plans/{id}/revisions` | reviseAnalysisPlan | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/analysis-plans/{id}/transitions` | transitionAnalysisPlan | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/builds` | listBuildRun | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/builds` | createBuildRun | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/builds/{id}` | getBuildRun | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/builds/{id}/revisions` | reviseBuildRun | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/builds/{id}/transitions` | transitionBuildRun | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/capability-observations` | listCapabilityObservation | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/capability-observations` | createCapabilityObservation | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/capability-observations/{id}` | getCapabilityObservation | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/capability-observations/{id}/revisions` | reviseCapabilityObservation | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/capability-observations/{id}/transitions` | transitionCapabilityObservation | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/captures` | listCaptureIntent | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/captures` | createCaptureIntent | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/captures/{id}` | getCaptureIntent | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/captures/{id}/revisions` | reviseCaptureIntent | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/captures/{id}/transitions` | transitionCaptureIntent | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/citation-checks` | listCitationCheck | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/citation-checks` | createCitationCheck | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/citation-checks/{id}` | getCitationCheck | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/citation-checks/{id}/revisions` | reviseCitationCheck | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/citation-checks/{id}/transitions` | transitionCitationCheck | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/claims` | listClaim | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/claims` | createClaim | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/claims/{id}` | getClaim | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/claims/{id}/revisions` | reviseClaim | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/claims/{id}/transitions` | transitionClaim | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/context-bundles` | listContextBundle | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/context-bundles` | createContextBundle | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/context-bundles/{id}` | getContextBundle | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/context-bundles/{id}/revisions` | reviseContextBundle | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/context-bundles/{id}/transitions` | transitionContextBundle | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/corpus-bindings` | listCorpusBinding | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/corpus-bindings` | createCorpusBinding | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/corpus-bindings/{id}` | getCorpusBinding | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/corpus-bindings/{id}/revisions` | reviseCorpusBinding | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/corpus-bindings/{id}/transitions` | transitionCorpusBinding | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/dependency-observations` | listDependencyObservation | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/dependency-observations` | createDependencyObservation | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/dependency-observations/{id}` | getDependencyObservation | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/dependency-observations/{id}/revisions` | reviseDependencyObservation | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/dependency-observations/{id}/transitions` | transitionDependencyObservation | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/design-changes` | listDesignChange | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/design-changes` | createDesignChange | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/design-changes/{id}` | getDesignChange | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/design-changes/{id}/revisions` | reviseDesignChange | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/design-changes/{id}/transitions` | transitionDesignChange | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/designs` | listEngineeringDesign | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/designs` | createEngineeringDesign | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/designs/{id}` | getEngineeringDesign | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/designs/{id}/revisions` | reviseEngineeringDesign | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/designs/{id}/transitions` | transitionEngineeringDesign | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/deviations` | listDeviation | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/deviations` | createDeviation | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/deviations/{id}` | getDeviation | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/deviations/{id}/revisions` | reviseDeviation | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/deviations/{id}/transitions` | transitionDeviation | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/disputes` | listDispute | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/disputes` | createDispute | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/disputes/{id}` | getDispute | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/disputes/{id}/revisions` | reviseDispute | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/disputes/{id}/transitions` | transitionDispute | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/events` | listEvents | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/experiments` | listExperiment | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/experiments` | createExperiment | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/experiments/{id}` | getExperiment | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/experiments/{id}/revisions` | reviseExperiment | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/experiments/{id}/transitions` | transitionExperiment | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/fabrication-plans` | listFabricationPlan | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/fabrication-plans` | createFabricationPlan | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/fabrication-plans/{id}` | getFabricationPlan | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/fabrication-plans/{id}/revisions` | reviseFabricationPlan | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/fabrication-plans/{id}/transitions` | transitionFabricationPlan | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/hypotheses` | listHypothesis | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/hypotheses` | createHypothesis | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/hypotheses/{id}` | getHypothesis | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/hypotheses/{id}/revisions` | reviseHypothesis | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/hypotheses/{id}/transitions` | transitionHypothesis | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/inspections` | listInspection | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/inspections` | createInspection | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/inspections/{id}` | getInspection | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/inspections/{id}/revisions` | reviseInspection | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/inspections/{id}/transitions` | transitionInspection | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/manifests` | listReproducibilityManifest | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/manifests` | createReproducibilityManifest | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/manifests/{id}` | getReproducibilityManifest | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/manifests/{id}/revisions` | reviseReproducibilityManifest | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/manifests/{id}/transitions` | transitionReproducibilityManifest | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/observations` | listObservation | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/observations` | createObservation | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/observations/{id}` | getObservation | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/observations/{id}/revisions` | reviseObservation | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/observations/{id}/transitions` | transitionObservation | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/protocols` | listProtocol | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/protocols` | createProtocol | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/protocols/{id}` | getProtocol | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/protocols/{id}/revisions` | reviseProtocol | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/protocols/{id}/transitions` | transitionProtocol | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/replications` | listReplicationAttempt | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/replications` | createReplicationAttempt | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/replications/{id}` | getReplicationAttempt | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/replications/{id}/revisions` | reviseReplicationAttempt | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/replications/{id}/transitions` | transitionReplicationAttempt | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/requirements` | listRequirement | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/requirements` | createRequirement | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/requirements/{id}` | getRequirement | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/requirements/{id}/revisions` | reviseRequirement | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/requirements/{id}/transitions` | transitionRequirement | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/resource-offers` | listResourceOffer | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/resource-offers` | createResourceOffer | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/resource-offers/{id}` | getResourceOffer | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/resource-offers/{id}/revisions` | reviseResourceOffer | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/resource-offers/{id}/transitions` | transitionResourceOffer | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/reviews` | listReview | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/reviews` | createReview | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/reviews/{id}` | getReview | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/reviews/{id}/revisions` | reviseReview | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/reviews/{id}/transitions` | transitionReview | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/run-comparisons` | listRunComparison | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/run-comparisons` | createRunComparison | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/run-comparisons/{id}` | getRunComparison | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/run-comparisons/{id}/revisions` | reviseRunComparison | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/run-comparisons/{id}/transitions` | transitionRunComparison | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/runs` | listExecutionRun | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/runs` | createExecutionRun | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/runs/{id}` | getExecutionRun | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/runs/{id}/revisions` | reviseExecutionRun | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/runs/{id}/transitions` | transitionExecutionRun | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/sample-custody` | listSampleCustody | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/sample-custody` | createSampleCustody | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/sample-custody/{id}` | getSampleCustody | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/sample-custody/{id}/revisions` | reviseSampleCustody | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/sample-custody/{id}/transitions` | transitionSampleCustody | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/search-sessions` | listSearchSession | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/search-sessions` | createSearchSession | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/search-sessions/{id}` | getSearchSession | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/search-sessions/{id}/revisions` | reviseSearchSession | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/search-sessions/{id}/transitions` | transitionSearchSession | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/studies` | listStudy | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/studies` | createStudy | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/studies/{id}` | getStudy | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/studies/{id}/revisions` | reviseStudy | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/studies/{id}/transitions` | transitionStudy | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/substitutions` | listSubstitution | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/substitutions` | createSubstitution | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/substitutions/{id}` | getSubstitution | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/substitutions/{id}/revisions` | reviseSubstitution | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/substitutions/{id}/transitions` | transitionSubstitution | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/verification-cases` | listVerificationCase | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/verification-cases` | createVerificationCase | 201, 400, 401, 403, 404, 409, 422, 429, 503 |
| GET | `/workspaces/{workspace_id}/verification-cases/{id}` | getVerificationCase | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/verification-cases/{id}/revisions` | reviseVerificationCase | 200, 400, 401, 403, 404, 409, 422, 429, 503 |
| POST | `/workspaces/{workspace_id}/verification-cases/{id}/transitions` | transitionVerificationCase | 200, 400, 401, 403, 404, 409, 422, 429, 503 |

## `docs/contracts/assembly-manifest.schema.json`

SHA-256: `c375a2ec11fa821e6e3d81dcc3b5eb6f4d21ea490f76b7775db3c81a66f223ab`

- `title`: `"Katalyse assembly manifest — target"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `assembly_id` | yes | type="string"; minLength=1; maxLength=256 |
| `revision` | yes | type="integer"; minimum=1 |
| `kind` | yes | enum=["technology","corpus","combined"] |
| `source` | yes | type="string"; format="uri" |
| `version` | yes | type="string"; minLength=1; maxLength=256 |
| `digest` | yes | type="string"; pattern="^sha256:[0-9a-f]{64}$" |
| `license_evidence` | yes | type="array"; minItems=1; items: type="string" |
| `maintainer_credit` | yes | type="array"; minItems=1; items: type="string" |
| `adapter_version` | yes | type="string"; minLength=1; maxLength=256 |
| `field_authority` | yes | type="object"; additionalProperties={"type":"string","minLength":1,"maxLength":256} |
| `capabilities` | yes | type="array"; minItems=1; items: type="string" |
| `contracts` | yes | type="object"; additionalProperties=false |
| `rights_profile_ref` | yes | type="string"; minLength=1; maxLength=256 |
| `qualification_state` | yes | enum=["candidate","assessed","controlled_test","qualified","admitted","suspended","retired"] |
| `evidence_refs` | yes | type="array"; items: type="string" |
| `limits` | no | type="object" |
| `network_allowlist` | no | type="array"; items: type="string" |
| `secret_refs` | no | type="array"; items: type="string" |
| `artifact_formats` | no | type="array"; items: type="string" |

## `docs/contracts/native-command.schema.json`

SHA-256: `afb1041ab48f77baed818b945a0cd45641d8335f1cba7de38502e5dabe69aea0`

- `title`: `"Katalyse native command envelope — target"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `command_id` | yes | type="string"; format="uuid" |
| `action` | yes | enum=["protocol.submit_review","protocol.approve","experiment.start","experiment.abort","observation.correct","design.seal","run.cancel","capture.submit","review.submit","manifest.seal","manifest.request_publication","access.request_reservation","access.cancel","assembly.suspend"] |
| `target` | yes | type="object"; additionalProperties=false |
| `workspace_id` | yes | type="string"; format="uuid" |
| `payload` | yes | type="object" |
