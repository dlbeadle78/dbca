# Learning Engine

| Field | Value |
|---|---|
| Document ID | DBCA-ENG-002 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Learning from corrections, outcomes and verified patterns |
| Dependencies | Memory; Evolution; Precedent Library |
| Related ADRs | ADR-003, ADR-004, ADR-006 |
| Related documents | [Evolution Engine](../evolution/DBCA-ENG-010-evolution-engine.md) |
| Principles supported | Progressive improvement; reversibility; human authority |

## Purpose

Turn evidence from use into scoped improvement without silently changing governing rules.

## Main specification

Learning signals include explicit instruction, edits including Canvas edits, accepted outputs, rejected outputs, verification failures, outcome evidence and repeated patterns. The engine MUST classify each signal, identify intended scope, test alternative explanations and create a candidate learning.

A candidate becomes a local adjustment, preference, professional rule proposal, precedent proposal, calibration update or strategic proposal. Durable adoption requires evidence proportionate to impact. Operational learning within approved precedent MAY be applied reversibly and logged; strategic and constitutional learning requires Dave's approval.

The engine MUST preserve the original signal, interpretation, confidence, exception conditions and rollback method.

## Boundaries and non-responsibilities

The engine cannot infer a durable preference from silence or one ambiguous edit.

## Risks and failure considerations

Overfitting, feedback loops and learning from erroneous outcomes are controlled by verification and scope tests.

## Future development

Learning effectiveness measures will compare correction and recurrence rates.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial engine specification. |

