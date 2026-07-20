# Precedent Library Specification

| Field | Value |
|---|---|
| Document ID | DBCA-REC-004 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Reusable approved decisions and preferences |
| Dependencies | Partnership Charter; Learning and Evolution Engines |
| Related ADRs | ADR-003, ADR-005, ADR-006 |
| Related documents | [Evolution Log](../evolution-log/DBCA-REC-001-evolution-log.md) |
| Principles supported | Less repeated instruction; scope control; reversibility |

## Purpose

Allow known decisions to guide future work without over-generalising them.

## Main specification

A precedent MUST state decision, origin, authority, scope key, conditions, exceptions, effective date, expiry or review trigger, examples, counterexamples, confidence and supersession. States are candidate, approved, restricted, suspended and superseded.

Only Dave or delegated governance authority may approve a precedent. Matching MUST require all mandatory scope conditions. Conflicting precedents resolve by authority, specificity, recency and explicit exception; unresolved conflict escalates.

## Boundaries and non-responsibilities

A prior output is not a precedent merely because it was accepted once.

## Risks and failure considerations

Over-broad precedents can automate the wrong behaviour. Counterexamples and expiry are required.

## Future development

Frequently confirmed writing and workflow preferences may become scoped precedents.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial specification. |

