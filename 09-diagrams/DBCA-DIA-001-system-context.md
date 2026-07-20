# DBCA System Context

| Field | Value |
|---|---|
| Document ID | DBCA-DIA-001 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | DBCA, Dave, DBOS and external systems |
| Dependencies | ARC-001; ADR-010 |
| Related ADRs | ADR-002, ADR-005, ADR-010 |
| Related documents | [Architecture Overview](../02-architecture/overview/DBCA-ARC-001-architecture-overview.md) |
| Principles supported | Human authority; evidence boundary; repository separation |

## Purpose

Show the controlling relationships and access boundary.

## Main specification

```mermaid
flowchart TD
    Dave["Dave: final authority"] -->|goals, declarations, decisions| DBOS["DBOS: operational implementation"]
    DBCA["DBCA: architecture authority"] -->|versioned contracts| DBOS
    DBOS -->|outputs and decision requests| Dave
    Systems["External and employer systems"] -.->|only through declared access| DBOS
    DBOS -->|conformance evidence| DBCAReview["DBCA conformance review"]
```

DBCA does not connect to or depend on DBOS. The dotted link means access is conditional, not assumed.

## Boundaries and non-responsibilities

The diagram does not show implementation components or imply system availability.

## Risks and failure considerations

Readers may infer direct DBCA runtime control; DBCA supplies authority through versioned specification, not execution.

## Future development

DBOS may add deployment views in its own repository.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial diagram. |

