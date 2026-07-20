# Memory Engine

| Field | Value |
|---|---|
| Document ID | DBCA-ENG-001 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Capture, retention, retrieval and forgetting of context |
| Dependencies | ARC-004; ARC-008; ARC-009 |
| Related ADRs | ADR-001, ADR-002, ADR-004 |
| Related documents | [Learning Engine](../learning/DBCA-ENG-002-learning-engine.md) |
| Principles supported | Provenance; relevance; temporal truth |

## Purpose

Return useful prior context without confusing memory with current evidence.

## Main specification

Memory types are governing, identity and preference, professional, episodic mission, artefact, precedent and outcome. A memory item MUST retain source, subject, scope, recorded and effective time, confidence, sensitivity, retention rule and supersession state.

Capture requires a defined future use or governing need. Retrieval MUST be mission-specific and rank authority, relevance, recency, reliability and negative constraints. Retrieved memory remains evidence of a previous record, not automatic proof that its content remains true.

Corrections create superseding records. Sensitive or unnecessary context MUST be excluded. The engine MUST support forgetting, expiry and non-retrieval controls.

## Boundaries and non-responsibilities

Memory does not decide truth, permission or professional sufficiency.

## Risks and failure considerations

Stale recall, privacy excess and preference overfitting require temporal, scope and conflict checks.

## Future development

Retrieval quality may be calibrated through missed and irrelevant memory outcomes.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial engine specification. |

