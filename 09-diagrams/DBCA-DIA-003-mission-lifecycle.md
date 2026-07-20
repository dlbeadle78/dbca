# Mission Lifecycle Diagram

| Field | Value |
|---|---|
| Document ID | DBCA-DIA-003 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Main mission states and exceptions |
| Dependencies | ES-007 |
| Related ADRs | ADR-005, ADR-008, ADR-009 |
| Related documents | [Mission State Machine](../07-engineering-specifications/state-machines/DBCA-ES-007-mission-state-machine.md) |
| Principles supported | Guarded transitions; human escalation; recovery |

## Purpose

Visualise the normal lifecycle and the main control branches.

## Main specification

```mermaid
stateDiagram-v2
    [*] --> Requested
    Requested --> Admitted
    Admitted --> Planned
    Planned --> Ready
    Ready --> Executing
    Executing --> AwaitingHuman: decision required
    AwaitingHuman --> Planned: decision changes plan
    AwaitingHuman --> Executing: authority confirmed
    Executing --> Verifying
    Verifying --> Completed: acceptance passed
    Executing --> Blocked: recoverable failure
    Blocked --> Planned: blocker resolved
    Requested --> Cancelled
    Completed --> Superseded: material new evidence
```

Transition guards in ES-007 are normative; this diagram is an explanatory view.

## Boundaries and non-responsibilities

The view omits some permitted cancellation transitions.

## Risks and failure considerations

Implementations must not use the simplified diagram in place of the full guard table.

## Future development

Assessment substates remain in ES-008.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial diagram. |

