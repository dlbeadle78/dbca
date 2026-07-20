# Assessment State Machine

| Field | Value |
|---|---|
| Document ID | DBCA-ES-008 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Assessment processing states and gates |
| Dependencies | ES-002; WFL-001 |
| Related ADRs | ADR-002, ADR-005, ADR-009 |
| Related documents | [Assessment Intelligence](../DBCA-ES-002-assessment-intelligence.md) |
| Principles supported | Criteria traceability; dual-error review; human gate |

## Purpose

Ensure every decision passes evidence, command-verb and quality gates.

## Main specification

States are `intake`, `criteria-validated`, `evidence-prepared`, `mapped`, `judged`, `dual-reviewed`, `feedback-drafted`, `quality-checked`, `awaiting-assessor`, `finalised`, `resubmission-required` and `blocked`.

No criteria enters `judged` without validated wording and mapping review. No positive decision enters `dual-reviewed` without false-positive challenge; no negative decision without false-negative challenge. No feedback enters `awaiting-assessor` until quotation, timestamp, answer-boundary and status checks pass. Only Dave or an authorised human assessor can move a high-stakes result to `finalised`.

Resubmission creates a linked cycle that imports prior accepted evidence and targets remaining gaps. A criteria-version change returns affected decisions to `criteria-validated`.

## Boundaries and non-responsibilities

The machine does not define awarding-organisation workflow or upload evidence to Aptem.

## Risks and failure considerations

Bulk status assignment that bypasses criteria states is prohibited.

## Future development

Observation and professional-discussion substates may extend evidence preparation.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial state machine. |

