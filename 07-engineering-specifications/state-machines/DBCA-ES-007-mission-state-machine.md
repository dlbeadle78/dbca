# Mission State Machine

| Field | Value |
|---|---|
| Document ID | DBCA-ES-007 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Mission lifecycle and transition guards |
| Dependencies | CTR-001; ES-001 |
| Related ADRs | ADR-005, ADR-008, ADR-009 |
| Related documents | [Mission lifecycle diagram](../../09-diagrams/DBCA-DIA-003-mission-lifecycle.md) |
| Principles supported | Observable state; guarded action; recovery |

## Purpose

Prevent execution or closure without the required mission conditions.

## Main specification

States are `requested`, `admitted`, `planned`, `ready`, `executing`, `awaiting-human`, `verifying`, `blocked`, `completed`, `cancelled` and `superseded`.

| Transition | Guard |
|---|---|
| requested → admitted | Outcome exists; constitutional fit confirmed |
| admitted → planned | Evidence boundary, authority, risk and acceptance conditions exist |
| planned → ready | Plan dependencies and capability availability validate |
| ready → executing | First step authority valid |
| executing → awaiting-human | A defined human decision is required |
| executing → verifying | Planned work complete; outputs present |
| any active → blocked | Recoverable blocker prevents safe progress |
| verifying → completed | All mandatory acceptance conditions pass |
| blocked → planned/ready | Blocker resolved and affected plan revalidated |
| any non-terminal → cancelled | Authorised cancellation; side effects reconciled |
| completed → superseded | Material new evidence or replacement mission |

Every transition MUST emit actor, time, prior state, new state, guard evidence and reason. Terminal states are immutable; later work creates a superseding mission or state record.

## Boundaries and non-responsibilities

The state machine does not schedule execution or define a user interface.

## Risks and failure considerations

Direct state mutation or skipped guards is a critical conformance failure.

## Future development

Sub-mission states may be added without changing base transitions.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial state machine. |

