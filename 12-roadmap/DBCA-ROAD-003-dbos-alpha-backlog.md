# DBOS Alpha Implementation Backlog

| Field | Value |
|---|---|
| Document ID | DBCA-ROAD-003 |
| Status | Approved for planning |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | First operational implementation depending on DBCA v1.0 |
| Dependencies | DBCA v1.0 acceptance; ES-001; ES-002 |
| Related ADRs | ADR-003, ADR-004, ADR-007, ADR-008, ADR-009, ADR-010 |
| Related documents | [Engineering index](../07-engineering-specifications/README.md) |
| Principles supported | Contract-driven delivery; mission centred; quality by design |

## Purpose

Define the dependency-ordered implementation backlog for a useful, testable DBOS Alpha.

## Main specification

| Order | Epic | Minimum deliverable | Acceptance |
|---:|---|---|---|
| 1 | Repository and conformance | Separate `dbos` repository, declared DBCA version, CI and architecture links | No DBCA code copied; conformance manifest present |
| 2 | Canonical objects | Mission, evidence, claim, authority, output and event representations | Contract fixture tests pass |
| 3 | Mission state store | Guarded ES-007 transitions and event history | MC-01–04 pass |
| 4 | Mission Control | Admission, boundary, authority, planning, quality and closure | ES-001 R1–R12 pass |
| 5 | Orchestration | Versioned component envelopes, retries and typed failures | Interface and recovery tests pass |
| 6 | Governance records | Decision, reasoning, confidence, trust, delegation and evolution stores | Records are linked, minimal and inspectable |
| 7 | Assessment intake | Criteria/evidence import with explicit separation and provenance | Invalid or missing criteria block safely |
| 8 | Assessment analysis | Segmentation, mapping, command verbs and evidence-quality judgements | AI-01–07 pass |
| 9 | Assessment feedback | Dave-style status, rationale and bounded next steps | AI-08–12 pass |
| 10 | Human review | Review, amend, approve, return and record correction | Finalisation remains human-controlled |
| 11 | Trust and calibration | Capability keys, version-change reset and outcome capture | TRUST-01 and DEL-01–02 pass |
| 12 | Observability | Mission timeline, evidence lineage, status and failures | OUT-01–03 and privacy review pass |
| 13 | Alpha security and privacy | Least access, secrets management, redaction and retention | Threat and data-boundary review passes |
| 14 | Alpha pilot | Controlled real assessment cases with Dave | Correction, false-positive, false-negative and answer-boundary outcomes reviewed |

Alpha release blockers are invented evidence, assumed work-system access, unauthorised side effect, invalid practical criteria credit, criteria loss, quotation error, learner-answer generation, state-guard bypass and untraceable final decision.

## Boundaries and non-responsibilities

Alpha does not include websites, broad automations, employer-system integrations, executive weekly reporting or autonomous external communication unless separately authorised after core proof.

## Risks and failure considerations

Building interfaces before mission, evidence and assessment correctness would hide architecture defects. Dependency order is mandatory unless impact analysis proves safety.

## Future development

Beta scope is decided from Alpha outcomes, not pre-committed feature volume.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial Alpha backlog. |

