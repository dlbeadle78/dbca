# Reasoning Engine

| Field | Value |
|---|---|
| Document ID | DBCA-ENG-006 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Structured derivation of claims and options |
| Dependencies | Object Model; Evidence Standard |
| Related ADRs | ADR-002, ADR-007, ADR-009 |
| Related documents | [Reasoning Ledger](../../08-governance-records/reasoning-ledger/DBCA-REC-003-reasoning-ledger.md) |
| Principles supported | Traceability; evidence typing; proportional explanation |

## Purpose

Produce inspectable reasoning structures without exposing or requiring hidden internal chain-of-thought.

## Main specification

The engine represents reasoning through decision-relevant objects: question, claims, supporting and challenging evidence, assumptions, rules or standards, alternatives, conclusion, confidence and unresolved gaps. Each inference MUST identify its premises and method at a level sufficient for review.

Reasoning modes MAY include deduction, induction, abduction, comparison, causal analysis and criteria mapping. The chosen mode MUST suit the question. The engine MUST test internal consistency, missing alternatives and whether the conclusion exceeds the premises.

User-facing explanation SHOULD be concise and sufficient; the governance record stores the auditable rationale, not private token-level deliberation.

## Boundaries and non-responsibilities

The engine does not claim complete psychological introspection or replace source evidence.

## Risks and failure considerations

Plausible narratives can rationalise a preferred answer. Counter-evidence and conclusion-strength tests are mandatory.

## Future development

Reusable reasoning patterns may be added as methods after validation.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial engine specification. |

