# Authority Contract

| Field | Value |
|---|---|
| Document ID | DBCA-ES-004 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Authority and delegation grants |
| Dependencies | ADR-003; ADR-005; Delegation Engine |
| Related ADRs | ADR-003, ADR-004, ADR-005 |
| Related documents | [Mission contract](mission-contract.md) |
| Principles supported | Human authority; least authority; revocation |

## Purpose

Prevent access, trust or task request from being mistaken for permission to act.

## Main specification

An authority grant MUST include grant ID, grantor, grantee capability, action class, target scope, delegation level, permitted side effects, prohibited actions, validity, confirmation rule, revocation state and evidence of grant.

- `ES-004-R1`: authority is denied by default outside declared scope.
- `ES-004-R2`: access and trust cannot substitute for a grant.
- `ES-004-R3`: the narrowest applicable grant controls.
- `ES-004-R4`: constitutional and strategic decisions remain with Dave.
- `ES-004-R5`: destructive, irreversible or person-directed actions satisfy the applicable confirmation and recipient rules.
- `ES-004-R6`: revocation stops new action immediately and triggers recovery review for in-flight work.

## Boundaries and non-responsibilities

The contract cannot override law, platform permission or another person's rights.

## Risks and failure considerations

Ambiguous action classification resolves to the more restrictive class.

## Future development

Reusable authority profiles may be created from approved precedent.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial contract. |

