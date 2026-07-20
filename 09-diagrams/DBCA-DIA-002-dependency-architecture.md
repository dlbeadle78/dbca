# Dependency Architecture

| Field | Value |
|---|---|
| Document ID | DBCA-DIA-002 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Major logical layers and dependency direction |
| Dependencies | ARC-001 |
| Related ADRs | ADR-007, ADR-008 |
| Related documents | [Architecture index](../02-architecture/README.md) |
| Principles supported | Clear authority; loose coupling; mission centred |

## Purpose

Show how governance controls delivery through coordination and contracts.

## Main specification

```mermaid
flowchart TD
    GOV["Governance: Constitution and Identity"] --> COORD["Coordination: Mission Control and Portfolio"]
    COORD --> PI["Professional Intelligence: capabilities and methods"]
    PI --> ENG["Core Engines: evidence, reasoning and trust"]
    ENG --> DEL["Standards and Workflows"]
    DEL --> SPEC["Engineering Contracts and Tests"]
```

All layers inherit governance. The diagram is a control view; data may pass between contracted components without reversing authority.

## Boundaries and non-responsibilities

This view omits internal components for readability.

## Risks and failure considerations

The linear view can hide feedback. Outcome learning returns through controlled Evolution, not direct rule mutation.

## Future development

Component views belong in DBOS when implementation choices exist.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial diagram. |

