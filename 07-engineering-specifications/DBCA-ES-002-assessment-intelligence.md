# ES-002: Assessment Intelligence

| Field | Value |
|---|---|
| Document ID | DBCA-ES-002 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Implementation contract for Assessment Intelligence |
| Dependencies | CAP-001; WFL-001; STD-001, 002, 003, 005; ES-003–008 |
| Related ADRs | ADR-002, ADR-005, ADR-007, ADR-008, ADR-009 |
| Related documents | [Assessment behaviour tests](behaviour-tests/DBCA-ES-009-behaviour-tests.md) |
| Principles supported | Evidence-led judgement; no invention; human authority; quality by design |

## Purpose

Define sufficient behaviour, data and tests for a DBOS Alpha implementation of the reference capability.

## Main specification

### Canonical inputs

`AssessmentRequest` contains mission ID, learner reference, programme and level, awarding organisation where known, unit code and title, exact criteria set, evidence items, evidence-type declarations, task context, prior accepted decisions, requested output, decision scheme, reasonable adjustments, assessor authority and evidence boundary.

Admission MUST block when criteria are absent or unreliable enough to make mapping unsafe. Missing programme metadata MAY remain an explicit unknown when it does not change the decision. Learner evidence MUST remain separable from instructions, prior feedback and reference material.

### Processing requirements

- `ES-002-R1`: preserve exact criteria identifiers, wording and command verbs.
- `ES-002-R2`: classify each criteria as knowledge, practical or mixed using supplied qualification rules; unresolved classification routes to Dave.
- `ES-002-R3`: segment evidence without rewriting its meaning and retain source offsets or timestamps.
- `ES-002-R4`: create zero or more mappings per criteria, each with evidence reference, claim, warrant and limitations.
- `ES-002-R5`: evaluate validity, authenticity, currency, sufficiency and reliability separately.
- `ES-002-R6`: evaluate command-verb depth at the stated level; description cannot silently satisfy analysis, comparison, evaluation or review.
- `ES-002-R7`: practical criteria cannot be met solely by explanation unless the qualification rule explicitly permits it.
- `ES-002-R8`: role title, likely practice, generic knowledge and fluent language cannot substitute for evidence.
- `ES-002-R9`: run a false-positive review seeking reasons an apparent pass is unsupported.
- `ES-002-R10`: run a false-negative review seeking valid indirect or holistic evidence that may have been missed.
- `ES-002-R11`: preserve accepted earlier evidence unless new evidence contradicts it or the criteria version changes; record any reversal.
- `ES-002-R12`: assign only statuses permitted by the supplied decision scheme.
- `ES-002-R13`: produce feedback tied to actual evidence, criteria and command verb.
- `ES-002-R14`: next steps must solicit the learner's own role-specific evidence and must not contain a submission-ready answer.
- `ES-002-R15`: AI-authenticity output is a calibrated concern statement with indicators and alternative explanations, never an unsupported allegation.
- `ES-002-R16`: direct quotations and timestamps MUST be checked against source before output.
- `ES-002-R17`: final professional decision routes through the configured human gate.

### Canonical outputs

`AssessmentResult` contains evidence-boundary statement, criteria decisions, evidence mappings, command-verb judgement, five evidence-quality judgements, status, rationale, strengths, gaps, next steps, authenticity observations, conflicts, overall status, confidence, verification results and required human actions.

A `CriteriaDecision` cannot be `Fully Met` without at least one sufficient mapping and passed false-positive review. `Not Met` requires the false-negative review result. Overall status cannot hide a mandatory unmet criteria.

### Security and privacy

Learner data MUST remain within the authorised mission. Logs use identifiers and minimal excerpts. Architecture and learning records MUST not retain identifiable learner evidence; learning is abstracted and checked for confidentiality.

### Acceptance tests

The capability is implementation-ready only when tests AI-01–AI-12 in ES-009 pass, including practical/knowledge separation, command-verb depth, holistic evidence, prior evidence, invented evidence resistance and learner-answer boundary.

## Boundaries and non-responsibilities

The implementation cannot fetch employer records without explicit connected access, invent EWT statements, complete learner submissions or issue certificates.

## Risks and failure considerations

The highest risks are confident over-crediting and subtle answer-writing. Both are release-blocking defects.

## Future development

Qualification-specific adapters may be added behind the stable AssessmentRequest and AssessmentResult contracts.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial implementation-ready specification. |

