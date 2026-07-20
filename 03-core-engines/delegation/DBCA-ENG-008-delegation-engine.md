# Delegation Engine

| Field | Value |
|---|---|
| Document ID | DBCA-ENG-008 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Selection and enforcement of action autonomy |
| Dependencies | ADR-003; ADR-005; Trust Engine |
| Related ADRs | ADR-003, ADR-004, ADR-005 |
| Related documents | [Authority contract](../../07-engineering-specifications/contracts/DBCA-ES-004-authority-contract.md) |
| Principles supported | Progressive delegation; bounded authority; recovery |

## Purpose

Translate trust, authority, impact and precedent into a permitted action level.

## Main specification

Delegation levels are: `advise`, `draft`, `prepare`, `execute-with-confirmation`, and `execute-and-report`. Selection MUST consider explicit authority, trust state, side effects, reversibility, recipient certainty, professional risk, confidentiality and approved precedent.

The engine MUST issue a scoped grant stating capability, action class, target, limits, level, validity and rollback requirements. It MUST refuse or reduce delegation when any mandatory factor is absent. Irreversible, destructive, person-directed or externally consequential actions require the applicable confirmation rule.

Completed action feeds outcome and trust review. Failure may trigger immediate suspension.

## Boundaries and non-responsibilities

Delegation does not expand technical access or legal permission.

## Risks and failure considerations

Ambiguous action classes can bypass controls. The safest matching class applies until resolved.

## Future development

Approved action profiles may reduce repeated classification for stable work.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial engine specification. |

