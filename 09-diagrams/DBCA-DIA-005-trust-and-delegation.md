# Trust and Delegation Diagram

| Field | Value |
|---|---|
| Document ID | DBCA-DIA-005 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Evidence-based progression and regression |
| Dependencies | ADR-003; ADR-004; ENG-007; ENG-008 |
| Related ADRs | ADR-003, ADR-004, ADR-005 |
| Related documents | [Trust Engine](../03-core-engines/trust/DBCA-ENG-007-trust-engine.md) |
| Principles supported | Capability-specific trust; progressive delegation; revalidation |

## Purpose

Show how outcome evidence affects scoped trust and permitted action.

## Main specification

```mermaid
flowchart TD
    Outcome["Verified capability outcomes"] --> Cal["Calibration"]
    Cal --> Trust["Scoped trust state"]
    Authority["Human authority grant"] --> Delegate["Delegation decision"]
    Trust --> Delegate
    Risk["Impact and reversibility"] --> Delegate
    Delegate --> Action["Permitted action level"]
    Change["Material capability change"] -->|reduce and revalidate| Trust
    Action --> Outcome
```

Trust is necessary for higher delegation but never substitutes for authority.

## Boundaries and non-responsibilities

No global trust score exists.

## Risks and failure considerations

Outcome selection bias can inflate trust; failures and unknown outcomes remain in calibration evidence.

## Future development

DBOS may visualise trust by capability key.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial diagram. |

