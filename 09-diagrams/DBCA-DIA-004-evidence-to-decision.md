# Evidence-to-Decision Diagram

| Field | Value |
|---|---|
| Document ID | DBCA-DIA-004 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Evidence, claim, verification and decision lineage |
| Dependencies | ES-003; Reasoning and Judgement Engines |
| Related ADRs | ADR-001, ADR-002, ADR-009 |
| Related documents | [Evidence Contract](../07-engineering-specifications/contracts/DBCA-ES-003-evidence-contract.md) |
| Principles supported | Provenance; evidence typing; dual-error review |

## Purpose

Show the traceable path from source material to accepted output.

## Main specification

```mermaid
flowchart LR
    E["Evidence items"] --> C["Typed claims"]
    C --> V["Verification"]
    V --> R["Reasoning and alternatives"]
    R --> J["Judgement"]
    J --> Q["Quality and dual-error review"]
    Q --> O["Output and acceptance evidence"]
```

Challenging evidence can enter at the claim, verification or review stage. Human authority applies at the judgement gate where required.

## Boundaries and non-responsibilities

The path is not always linear and does not imply that more evidence automatically means a positive decision.

## Risks and failure considerations

Collapsing evidence and claim destroys provenance and fails ES-003.

## Future development

DBOS may provide an interactive lineage view.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial diagram. |

