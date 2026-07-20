# Reasoning Ledger Specification

| Field | Value |
|---|---|
| Document ID | DBCA-REC-003 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Auditable rationale for material conclusions and decisions |
| Dependencies | Reasoning and Judgement Engines |
| Related ADRs | ADR-002, ADR-005, ADR-009 |
| Related documents | [Reasoning Engine](../../03-core-engines/reasoning/DBCA-ENG-006-reasoning-engine.md) |
| Principles supported | Traceability; proportional explanation; evidence typing |

## Purpose

Preserve decision-relevant reasoning without recording hidden private deliberation.

## Main specification

Entries contain question, decision owner, conclusion, claims, evidence links, assumptions, unknowns, applicable standards, alternatives considered, challenging evidence, rationale summary, confidence, authority, human decision and outcome. The record MUST be sufficient for a reviewer to understand the basis and reproduce the evidence checks.

Routine low-impact work MAY use a compact record. High-impact or disputed decisions require fuller rationale.

## Boundaries and non-responsibilities

The ledger is not a transcript of token-level chain-of-thought and must not fabricate rationale after the event.

## Risks and failure considerations

Retrospective rationalisation is controlled by event time and evidence references.

## Future development

Decision-specific templates may extend the core fields.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial specification. |

