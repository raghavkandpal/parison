# Parison documentation

Documentation is grouped by the version it describes. Released-version folders are historical records; active planning lives under the next version.

Start with [the current development state](CURRENT.md) for the active version and next gate.

## 2.4 — ten-feature migration verification train — research

- [Workbench icon](2.4/321-workbench-icon.md)

- [Ten-feature research, PostgreSQL lifecycle support, scope and acceptance gates](2.4/275-ten-feature-research-and-roadmap.md)

- [N-table acquisition prerequisites and continuation handoff](2.4/276-collection-acquisition-prerequisites.md)
- [Frozen PostgreSQL collection contract](2.4/277-postgresql-collection-contract.md)
- [Explicit PostgreSQL collection version and capability matrix](2.4/278-postgresql-capability-matrix.md)
- [Collection schemas and canonical fixture checkpoint](2.4/279-collection-wire-checkpoint.md)
- [Collection offline verifier checkpoint](2.4/280-collection-verifier-checkpoint.md)
- [PostgreSQL collection acquisition operator notes](2.4/281-collection-acquisition-operator-notes.md)
- [Collection live qualification and measured budget](2.4/282-collection-budget-and-qualification.md)
- [Feature 2 PostgreSQL representation assessment research](2.4/283-representation-assessment-research.md)
- [Feature 2 same-snapshot representation and assessment contract](2.4/284-representation-assessment-contract.md)
- [Feature 2 structural schemas and canonical wire checkpoint](2.4/285-representation-wire-checkpoint.md)
- [Feature 2 offline collection-v2 verification](2.4/286-representation-offline-verification.md)
- [Feature 2 same-snapshot collection-v2 capture](2.4/287-representation-capture-checkpoint.md)
- [Feature 2 offline assessment, replay and CLI qualification](2.4/288-representation-assessment-runtime.md)
- [Feature 2 integration and feature 3 contract handoff](2.4/289-feature2-integration-handoff.md)
- [Feature 3 composite/text-key discovery research](2.4/290-composite-key-discovery-research.md)
- [Feature 3 exact hash-bucket discovery contract](2.4/291-composite-key-discovery-contract.md)
- [Feature 3 schemas, key vectors and wire checkpoint](2.4/292-key-discovery-wire-checkpoint.md)
- [Feature 3 bounded hash evidence integrity reader](2.4/293-hash-integrity-reader-checkpoint.md)
- [Feature 3 exact hash discovery execution](2.4/294-hash-discovery-execution-checkpoint.md)
- [Feature 4 recoverable partition session research](2.4/295-partition-recovery-research.md)
- [Feature 4 recoverable partition session contract](2.4/296-partition-recovery-contract.md)
- [Feature 4 recovery continuation and next structural gate](2.4/297-partition-recovery-continuation.md)
- [Feature 4 session structures and reference corpus](2.4/298-partition-session-wire-checkpoint.md)
- [Native hash metadata-change guard correction](2.4/299-native-hash-change-time-guard.md)
- [Feature 4 read-ownership prerequisite](2.4/300-partition-session-read-ownership.md)
- [Feature 4 session reader continuation](2.4/301-partition-session-reader-continuation.md)

- [Private recorded session metadata validation](2.4/302-partition-session-semantic-metadata.md)
- [Bounded retained-session preview](2.4/303-partition-session-preview.md)
- [Read-ownership namespace guard correction](2.4/304-session-namespace-guard.md)
- [Tiered CI gates before continuing 2.4](2.4/305-tiered-ci-qualification.md)
- [Private mutating session ownership](2.4/306-session-mutation-ownership.md)
- [Recognition under existing session ownership](2.4/308-locked-session-recognition.md)
- [Bounded abandonment journal staging](2.4/309-abandonment-journal-staging.md)
- [Next-slot discard identity race and native research gate](2.4/310-session-discard-identity-research.md)
- [Native identity-removal assessment and Windows prototype gate](2.4/311-native-identity-removal-assessment.md)
- [Isolated Windows disposition native experiment](2.4/312-windows-disposition-prototype.md)
- [Windows mapped-file and close-refusal experiments](2.4/313-windows-mapping-and-close-experiment.md)
- [Complete session mutation protocol audit](2.4/314-session-mutation-protocol-audit.md)
- [Unselected cooperating-owner profile proposal](2.4/315-session-interference-profile-decision-draft.md)
- [Independent tool audit and recommendations](2.4/316-tool-audit-and-recommendations.md)
- [Required post-feature engineering release gate](2.4/317-post-feature-engineering-release-gate.md)
- [Darwin FSRef mutation-boundary evidence](2.4/318-fsref-mutation-boundary-evidence.md)
- [Codex development harness and local setup](2.4/319-codex-development-harness.md)
- [Planner, generator and evaluator sprint workflow](2.4/320-planner-generator-evaluator-workflow.md)

- [Product clarity feasibility and cause-and-effect audit (analysis only)](2.4/307-product-clarity-cause-and-effect-audit.md)

## 2.3 — six-feature PostgreSQL rehearsal train — released

- [2.3.0 release assets and checksums](https://github.com/raghavkandpal/parison/releases/tag/2.3.0)

- [Fast differences and defensible cutover evidence: chosen first target and gates](2.2/244-fast-diff-and-cutover-evidence-direction.md)
- [PostgreSQL evidence ingress primary-source research](2.3/245-postgresql-ingress-research.md)
- [2.3 six-feature roadmap and acceptance gates](2.3/246-six-feature-roadmap.md)
- [PostgreSQL one-table ingress contract](2.3/247-postgresql-one-table-ingress-contract.md)
- [One-table ingress implementation and operator commands](2.3/248-one-table-ingress-implementation.md)
- [Coordinated two-table PostgreSQL snapshot research](2.3/249-multi-table-snapshot-research.md)
- [PostgreSQL coordinated two-table acquisition contract](2.3/250-postgresql-pair-acquisition-contract.md)
- [Coordinated PostgreSQL pair operator notes](2.3/251-postgresql-pair-operator-notes.md)
- [Pair acquisition budget checkpoint](2.3/252-pair-acquisition-budget-checkpoint.md)
- [Exact partition discovery research](2.3/253-partition-discovery-research.md)
- [Exact partition discovery contract and adversarial gate](2.3/254-partition-discovery-contract.md)
- [Exact partition discovery operator notes](2.3/255-partition-discovery-operator-notes.md)
- [Exact partition discovery budget checkpoint](2.3/256-partition-discovery-budget-checkpoint.md)
- [Selective exact investigation research](2.3/257-selective-investigation-research.md)
- [Selective exact investigation contract and adversarial gate](2.3/258-selective-investigation-contract.md)
- [Selective exact investigation operator notes](2.3/259-selective-investigation-operator-notes.md)
- [Selective investigation budget checkpoint](2.3/260-selective-investigation-budget-checkpoint.md)
- [PostgreSQL 16→18 rehearsal research](2.3/261-postgresql-rehearsal-research.md)
- [PostgreSQL rehearsal contract and adversarial gate](2.3/262-postgresql-rehearsal-contract.md)
- [PostgreSQL rehearsal operator notes](2.3/263-postgresql-rehearsal-operator-notes.md)
- [PostgreSQL rehearsal budget checkpoint](2.3/265-postgresql-rehearsal-budget-checkpoint.md)
- [Feature 5 integration checkpoint](2.3/266-postgresql-rehearsal-integration.md)
- [Portable decision dossier research](2.3/267-decision-dossier-research.md)
- [Portable decision dossier contract and adversarial gate](2.3/268-decision-dossier-contract.md)
- [Portable decision dossier operator notes](2.3/269-decision-dossier-operator-notes.md)
- [CLI consolidation follow-up after dossier](2.3/270-cli-consolidation-followup.md)
- [Decision dossier implementation checkpoint](2.3/271-decision-dossier-implementation.md)
- [2.3.0 release checklist](2.3/272-release-checklist.md)
- [Additive CLI command-alias contract](2.3/273-cli-command-alias-contract.md)
- [Task-oriented 2.3 command operator notes](2.3/274-cli-consolidation-operator-notes.md)

## 2.2 — six-feature verification train — released

- [2.2.0 release assets and checksums](https://github.com/raghavkandpal/parison/releases/tag/2.2.0)
- [2.2.0 release checklist](2.2/243-release-checklist.md)
- [Complete reconciliation workflow and typed handoff contract](2.2/242-reconciliation-handoff-contract.md)
- [Verified suite rehearsal series contract](2.2/241-suite-series-contract.md)

- [Workbench policy-change review contract](2.2/240-workbench-policy-review-contract.md)

- [Recoverable suites continuation](2.2/239-recovery-session-handoff.md)

- [Recoverable suite execution contract and implementation](2.2/238-recoverable-suite-execution-contract.md)
- [Workbench suite-v2 authoring contract](2.2/237-workbench-suite-authoring-contract.md)
- [Dataset evidence v2 implementation contract](2.2/236-dataset-evidence-v2-contract.md)

- [Reconciliation count verification contract](2.2/235-reconciliation-count-verification.md)

- [Six-feature contracts and acceptance gates](2.2/233-contracts-and-acceptance.md)
- [Initial repository and verifier qualification](2.2/234-initial-qualification.md)

- [Original five-feature research and plan](2.2/229-five-feature-research-and-plan.md)
- [Five additional capabilities: expanded ten-feature proposal](2.2/230-additional-five-feature-research.md)
- [Independent blind feature review](2.2/231-independent-feature-review.md)
- [Accepted six-feature roadmap and next-session handoff](2.2/232-accepted-roadmap.md)

## 1.9 — released

- [Structured field-selection research](1.9/187-structured-field-selection-research.md)
- [1.9 roadmap](1.9/188-roadmap.md)
- [JSON field-projection contract](1.9/189-json-field-projection-contract.md)
- [JSON field-projection engineering checkpoint](1.9/190-json-field-projection-engineering-checkpoint.md)
- [XML field-projection contract](1.9/191-xml-field-projection-contract.md)
- [XML field-projection engineering checkpoint](1.9/192-xml-field-projection-engineering-checkpoint.md)
- [XLSX defined-name projection contract](1.9/193-xlsx-defined-name-contract.md)
- [XLSX defined-name engineering checkpoint](1.9/194-xlsx-defined-name-engineering-checkpoint.md)
- [Combined structured-selection qualification](1.9/195-combined-structured-selection-qualification.md)
- [1.9.0 release checklist](1.9/196-release-checklist.md)

## 2.0 — Workbench

- [Verification workbench product research](2.0/194-verification-workbench-product-research.md)
- [Verification workbench development direction](2.0/195-verification-workbench-development-direction.md)
- [Workbench delivery research](2.0/196-workbench-delivery-research.md)
- [Verified navigator contract](2.0/197-verified-navigator-contract.md)
- [Verified navigator engineering checkpoint](2.0/198-verified-navigator-engineering-checkpoint.md)
- [Workbench plan-builder contract](2.0/199-plan-builder-contract.md)
- [Workbench plan-builder engineering checkpoint](2.0/200-plan-builder-engineering-checkpoint.md)
- [Unified Workbench interface decision](2.0/201-unified-workbench-interface-decision.md)
- [Unified Workbench host checkpoint](2.0/202-unified-workbench-host-checkpoint.md)
- [Unified Workbench verified Results checkpoint](2.0/203-unified-workbench-results-checkpoint.md)
- [Unified Workbench Plans checkpoint](2.0/204-unified-workbench-plans-checkpoint.md)
- [Edited-plan validation checkpoint](2.0/205-edited-plan-validation-checkpoint.md)
- [Workbench Impeccable UI audit](2.0/206-workbench-impeccable-audit.md)
- [Workbench UI refinement checkpoint](2.0/207-workbench-ui-refinement-checkpoint.md)
- [Workbench host lifecycle checkpoint](2.0/208-workbench-host-lifecycle-checkpoint.md)
- [Workbench run, history and investigation contract](2.0/209-workbench-run-history-contract.md)
- [Workbench state review and next plan](2.0/210-workbench-state-review-and-next-plan.md)
- [Workbench structured locator fix checkpoint](2.0/211-workbench-structured-locator-fix.md)
- [Workbench schema controls and input handoff](2.0/212-workbench-plan-controls-checkpoint.md)
- [Workbench guide reconciliation](2.0/213-workbench-guide-reconciliation.md)
- [Workbench post-publication status](2.0/214-workbench-postpublication-status.md)
- [Workbench integration checkpoint](2.0/215-workbench-integration-checkpoint.md)
- [Workbench Compare integrity gate](2.0/216-workbench-compare-integrity.md)
- [Workbench stalled-client bound](2.0/217-workbench-stalled-client-bound.md)
- [Combined Workbench review and usability qualification](2.0/218-workbench-combined-review.md)
- [2.0.0 release checklist](2.0/219-release-checklist.md)

## 2.1 — Workbench suite train — released

- [Suite rehearsal and evidence handoff research and plan](2.1/220-workbench-release-train-research-and-plan.md)
- [Workbench suite plan review contract](2.1/221-workbench-suite-plan-contract.md)
- [Workbench bounded suite rehearsal contract](2.1/222-workbench-suite-rehearsal-contract.md)
- [Workbench verified suite handoff contract](2.1/223-workbench-handoff-contract.md)
- [2.1 release qualification research](2.1/224-release-qualification-research.md)
- [2.1.0 release checklist](2.1/225-release-checklist.md)
- [2.1 train expansion research](2.1/226-release-train-expansion-research.md)
- [Repeated suite comparison contract and implementation checkpoint](2.1/227-suite-comparison-contract.md)
- [Failed suite member investigation contract](2.1/228-suite-investigation-contract.md)

## 1.8 — released

- [Structured record projection research](1.8/176-structured-record-projection-research.md)
- [1.8 roadmap](1.8/177-roadmap.md)
- [JSON document projection contract](1.8/178-json-document-projection-contract.md)
- [JSON document engineering checkpoint](1.8/179-json-document-engineering-checkpoint.md)
- [XML record projection contract](1.8/180-xml-record-projection-contract.md)
- [XML record engineering checkpoint](1.8/181-xml-record-engineering-checkpoint.md)
- [XLSX named-table projection research](1.8/182-xlsx-named-table-projection-research.md)
- [XLSX named-table projection contract](1.8/183-xlsx-named-table-projection-contract.md)
- [XLSX named-table engineering checkpoint](1.8/184-xlsx-named-table-engineering-checkpoint.md)
- [Combined parser-train qualification](1.8/185-combined-parser-train-qualification.md)
- [1.8.0 release checklist](1.8/186-release-checklist.md)

## 1.7 — released

- [Aggregate SQLite execution research](1.7/171-aggregate-sqlite-research.md)
- [1.7 roadmap](1.7/172-roadmap.md)
- [SQLite aggregate execution contract](1.7/173-aggregate-sqlite-contract.md)
- [1.7.0 release checklist](1.7/174-release-checklist.md)
- [1.7 engineering checkpoint](1.7/175-engineering-checkpoint.md)

## User guide

- [Task-oriented user guide](user-guide.md)
- [Generated CLI command reference](command-reference.md)

## 1.6 — released

- [Current workflow and command-reference research](1.6/165-current-workflow-research.md)
- [1.6 roadmap](1.6/166-roadmap.md)
- [1.6 engineering checkpoint](1.6/167-engineering-checkpoint.md)
- [1.6.0 release checklist](1.6/168-release-checklist.md)
- [XLSX values projection research](1.6/169-xlsx-values-projection-research.md)
- [XLSX values projection contract](1.6/170-xlsx-values-projection-contract.md)

## Pre-1.5 repository maintenance

- [Repository quality and layout plan](157-repository-quality-and-layout-plan.md)
- [Repository maintenance checkpoint](158-repository-maintenance-checkpoint.md)

## 1.5 — released

- [Deterministic discrepancy analysis research](1.5/159-discrepancy-analysis-research.md)
- [1.5 roadmap](1.5/160-roadmap.md)
- [`discrepancy-analysis-v1` contract](1.5/161-discrepancy-analysis-contract.md)
- [Discrepancy analysis guide](1.5/162-discrepancy-analysis-guide.md)
- [1.5 engineering checkpoint](1.5/163-engineering-checkpoint.md)
- [1.5.0 release checklist](1.5/164-release-checklist.md)

## 1.4 — released

- [Dataset manifests and reproducibility research](1.4/152-dataset-manifest-and-reproducibility-research.md)
- [1.4 roadmap](1.4/153-roadmap.md)
- [`dataset-manifest-v1` and `reproducibility-diagnostic-v1` contract](1.4/154-dataset-manifest-and-reproducibility-contract.md)
- [1.4 engineering checkpoint](1.4/155-engineering-checkpoint.md)
- [1.4.0 release checklist](1.4/156-release-checklist.md)

## 1.3 — released

- [Time alignment and multi-dataset reconciliation research](1.3/147-time-alignment-and-multi-dataset-reconciliation-research.md)
- [1.3 roadmap](1.3/148-roadmap.md)
- [`time-alignment-v1` and `reconciliation-v1` contract](1.3/149-time-alignment-and-reconciliation-contract.md)
- [1.3 engineering checkpoint](1.3/150-engineering-checkpoint.md)
- [1.3.0 release checklist](1.3/151-release-checklist.md)

## 1.2 — released

- [Schema evolution and policy-diff research](1.2/141-schema-evolution-and-policy-diff-research.md)
- [1.2 roadmap](1.2/142-roadmap.md)
- [`schema-evolution-v1` and `policy-diff-v1` contract](1.2/143-schema-evolution-and-policy-diff-contract.md)
- [1.2 engineering checkpoint](1.2/145-engineering-checkpoint.md)
- [1.2.0 release checklist](1.2/146-release-checklist.md)

## 1.1 — included in 1.2 release

- [Cross-format semantic projection research](1.1/137-cross-format-semantic-projection-research.md)
- [1.1 roadmap](1.1/138-roadmap.md)
- [`semantic-scalar-v1` contract](1.1/139-semantic-scalar-contract.md)
- [Cross-format semantic scalar guide](1.1/140-semantic-scalar-guide.md)
- [1.1 engineering checkpoint](1.1/144-engineering-checkpoint.md)

## 1.0 — released

- [1.0 roadmap](1.0/135-roadmap.md)
- [1.0.0 release checklist](1.0/136-release-checklist.md)
- [Consolidated 1.x workflow and command guide](0.19/131-user-guide.md)

## Future direction research

- [Post-1.0 product direction](0.20/134-post-1.0-direction-research.md)
- [Verification workbench product research](2.0/194-verification-workbench-product-research.md)
- [Verification workbench development direction](2.0/195-verification-workbench-development-direction.md)

## 0.19 — released

- [0.19 consolidated workflow and command guide](0.19/131-user-guide.md)
- [Performance-gap decision for 1.0](0.19/132-performance-gap-decision.md)
- [Non-CSV and document input research](0.19/124-non-csv-input-research.md)
- [0.19 roadmap](0.19/125-roadmap.md)
- [Compatibility contract](0.19/126-compatibility-contract.md)
- [Machine-qualified performance envelope](0.19/127-performance-envelope.md)
- [1.0 readiness checklist](0.19/128-1.0-readiness-checklist.md)
- [0.19 engineering checkpoint](0.19/129-engineering-checkpoint.md)
- [Direct-human workflow rehearsal](0.19/130-human-workflow-rehearsal.md)
- [0.19.0 release checklist](0.19/133-release-checklist.md)

## 0.18 — released

- [0.18 roadmap](0.18/120-roadmap.md)
- [SQLite keyed execution contract](0.18/121-keyed-engine-contract.md)
- [SQLite keyed-engine engineering checkpoint](0.18/122-engineering-checkpoint.md)
- [0.18.0 release checklist](0.18/123-release-checklist.md)

## 0.17 — released

- [Signing and evidence-handoff research](0.17/113-signing-research.md)
- [0.17 roadmap](0.17/114-roadmap.md)
- [Evidence Statement contract](0.17/115-statement-contract.md)
- [Evidence handoff guide](0.17/116-evidence-handoff-guide.md)
- [Cutover evidence report contract](0.17/117-cutover-report-contract.md)
- [0.17 engineering checkpoint](0.17/118-engineering-checkpoint.md)
- [0.17.0 release checklist](0.17/119-release-checklist.md)

## 0.16 — released

- [0.16 roadmap](0.16/107-roadmap.md)
- [`parison init` contract](0.16/108-project-init-contract.md)
- [Project initialization guide](0.16/109-project-init-guide.md)
- [Orchestrator integration guide](0.16/110-orchestrator-integration-guide.md)
- [0.16 engineering checkpoint](0.16/111-engineering-checkpoint.md)
- [0.16.0 release checklist](0.16/112-release-checklist.md)

## 0.15 — released

- [0.15 roadmap](0.15/100-roadmap.md)
- [Catalog history and safe diff contract](0.15/101-catalog-history-contract.md)
- [Rehearsal history guide](0.15/102-user-guide.md)
- [0.15 engineering checkpoint](0.15/103-engineering-checkpoint.md)
- [Product direction and release arc](0.15/104-product-direction-and-release-arc.md)
- [0.15.0 release checklist](0.15/106-release-checklist.md)

## 0.14 — released

- [Real-world applications and adoption research](0.14/94-real-world-application-research.md)
- [0.14 roadmap](0.14/95-roadmap.md)
- [SQLite multiset execution contract](0.14/96-spill-engine-contract.md)
- [Large local multiset comparison guide](0.14/97-user-guide.md)
- [SQLite multiset engineering checkpoint](0.14/98-engineering-checkpoint.md)
- [0.14.0 release checklist](0.14/99-release-checklist.md)

## 0.13 — released

- [0.13 roadmap](0.13/96-roadmap.md)
- [Local catalog contract](0.13/97-catalog-contract.md)
- [Authoring and local catalog guide](0.13/98-user-guide.md)
- [0.13.0 release checklist](0.13/99-release-checklist.md)

## 0.12 — released

- [Boundary rationale and direction](0.12/88-boundaries-and-direction.md)
- [0.12 roadmap](0.12/89-roadmap.md)
- [Bounded local concurrency contract](0.12/90-concurrency-contract.md)
- [0.12 engineering checkpoint](0.12/91-engineering-checkpoint.md)
- [Bounded local concurrency user guide](0.12/92-user-guide.md)
- [Bounded concurrent interruption design](0.12/93-bounded-interruption-design.md)
- [Post-0.12 feature opportunity research](0.12/94-feature-opportunity-research.md)
- [0.12.0 release checklist](0.12/95-release-checklist.md)

## 0.11 — released

- [Scalable-suite research](0.11/82-scalable-suite-research.md)
- [0.11 roadmap](0.11/83-roadmap.md)
- [Scalable suite v2 contract](0.11/84-scalable-suite-contract.md)
- [Scalable suite user guide](0.11/85-user-guide.md)
- [0.11 release checklist](0.11/86-release-checklist.md)
- [0.11 engineering checkpoint](0.11/87-engineering-checkpoint.md)

## 0.10 — released

- [Comparison-suite research](0.10/76-suite-research.md)
- [0.10 roadmap](0.10/77-roadmap.md)
- [Suite-v1 contract](0.10/78-suite-contract.md)
- [Comparison suite user guide](0.10/79-suite-user-guide.md)
- [0.10 release checklist](0.10/80-release-checklist.md)
- [0.10 engineering checkpoint](0.10/81-engineering-checkpoint.md)

## 0.9 — released

- [0.9 roadmap](0.9/71-roadmap.md)
- [0.9 investigation guide](0.9/72-investigation-guide.md)
- [0.9 release checklist](0.9/73-release-checklist.md)
- [Investigation contract](0.9/74-investigation-contract.md)
- [0.9 engineering checkpoint](0.9/75-engineering-checkpoint.md)

## 0.8 — released

- [Multiset comparison research](0.8/64-multiset-research.md)
- [0.8 roadmap](0.8/65-roadmap.md)
- [Multiset-v1 comparison contract](0.8/66-multiset-contract.md)
- [Canonical row encoding research](0.8/67-canonical-row-encoding-research.md)
- [Multiset comparison user guide](0.8/68-user-guide.md)
- [0.8 release checklist](0.8/69-release-checklist.md)
- [0.8 engineering checkpoint](0.8/70-engineering-checkpoint.md)

## 0.7 — released

- [0.7 roadmap](0.7/58-roadmap.md)
- [Aggregate-v1 contract research](0.7/59-aggregate-research.md)
- [Aggregate-v1 comparison contract](0.7/60-aggregate-contract.md)
- [Aggregate comparison user guide](0.7/61-user-guide.md)
- [0.7 engineering checkpoint](0.7/62-engineering-checkpoint.md)
- [0.7.0 release checklist](0.7/63-release-checklist.md)

## 0.6 — released

- [0.6 roadmap](0.6/54-roadmap.md)
- [Record-validation contract](0.6/55-record-validation-contract.md)
- [0.6 engineering checkpoint](0.6/56-engineering-checkpoint.md)
- [0.6.0 release checklist](0.6/57-release-checklist.md)

## 0.5 — released

- [0.5 roadmap](0.5/47-roadmap.md)
- [Compressed-input contract](0.5/48-compressed-input-contract.md)
- [0.5 engineering verification](0.5/49-engineering-verification.md)
- [0.5.0 release checklist](0.5/50-release-checklist.md)
- [Delimited-text contract](0.5/51-delimited-text-contract.md)
- [Null-token contract](0.5/52-null-token-contract.md)
- [0.5 user guide](0.5/53-user-guide.md)

## 0.4 — released record

- [0.4 roadmap](0.4/36-roadmap.md)
- [Structured preflight diagnostics](0.4/37-structured-preflight-diagnostics.md)
- [Effective policy explanation](0.4/38-policy-explanation.md)
- [Versioned JSON Schemas](0.4/39-json-schemas.md)
- [Effective-policy fingerprint](0.4/40-policy-fingerprint.md)
- [CI policy lock](0.4/41-ci-policy-lock.md)
- [Bundle verification hardening](0.4/42-bundle-verification.md)
- [Publication failure handling](0.4/43-publication-failures.md)
- [Machine-readable verification](0.4/44-machine-readable-verification.md)
- [0.4 engineering verification](0.4/45-engineering-verification.md)
- [0.4.0 release checklist](0.4/46-release-checklist.md)

## 0.3 — released record

- [Explicit column-mapping contract](0.3/28-column-mapping-contract.md)
- [Autonomous roadmap](0.3/29-roadmap.md)
- [Partitioned-input contract](0.3/30-partitioned-input-contract.md)
- [String-normalization contract](0.3/31-normalization-contract.md)
- [Input-preflight contract](0.3/32-input-preflight-contract.md)
- [0.3 user guide](0.3/33-user-guide.md)
- [0.3 engineering verification](0.3/34-engineering-verification.md)
- [0.3.0 release checklist](0.3/35-release-checklist.md)

## 0.2 — released record

- [Step-by-step user guide](0.2/27-user-guide.md)
- [Product research](0.2/18-0.2-product-research.md)
- [Implementation agenda](0.2/19-0.2-agenda.md)
- [GitHub Actions reference](0.2/20-github-actions.md)
- [Autonomous implementation roadmap](0.2/21-autonomous-roadmap.md)
- [Recipe draft contract](0.2/22-recipe-draft-contract.md)
- [JSON Lines input contract](0.2/23-json-lines-contract.md)
- [SQLite read-only input contract](0.2/24-sqlite-contract.md)
- [Engineering verification](0.2/25-engineering-verification.md)
- [Human-results checklist](0.2/26-human-results-checklist.md)

## 0.1 — released record

- [Product thesis](0.1/01-product-thesis.md)
- [Competitors and existing tools](0.1/02-competitors.md)
- [Historical market and monetization research](0.1/03-market-and-monetization.md)
- [Workflows and usability](0.1/04-workflows-and-usability.md)
- [Comparison semantics](0.1/05-comparison-semantics.md)
- [Architecture](0.1/06-proposed-architecture.md)
- [Security and data handling](0.1/07-security-and-data-handling.md)
- [AI resilience research](0.1/08-ai-development-and-optional-ai.md)
- [Validation and delivery](0.1/09-validation-and-delivery.md)
- [Sources and evidence gaps](0.1/10-sources-and-evidence.md)
- [Engine compatibility spike](0.1/11-engine-compatibility-spike.md)
- [Performance optimization](0.1/12-performance-optimization-plan.md)
- [Tested support envelope](0.1/13-tested-support-envelope.md)
- [Built evidence review](0.1/14-built-evidence-review.md)
- [Unfamiliar-user test](0.1/15-unfamiliar-user-test.md)
- [Name-clearance screen](0.1/16-name-clearance-screen.md)
- [Release verification](0.1/17-release-candidate-verification.md)
- [Human-results checklist](0.1/18-human-results-checklist.md)

The 0.1 Mermaid diagrams have [PNG versions](0.1/diagrams/README.md) for viewers without Mermaid support.
