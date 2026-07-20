# Mission Control Architecture

| Field | Value |
|---|---|
| Document ID | DBCA-ARC-003 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Mission admission, planning, control and closure |
| Dependencies | Constitution; ADR-008; mission contract |
| Related ADRs | ADR-002, ADR-003, ADR-005, ADR-008, ADR-009 |
| Related documents | [ES-001](../../07-engineering-specifications/DBCA-ES-001-mission-control.md); [mission state machine](../../07-engineering-specifications/state-machines/DBCA-ES-007-mission-state-machine.md) |
| Principles supported | Mission centred; authority bounded; quality by design |

## Purpose

Mission Control is the accountable coordinating authority for each unit of work.

## Main specification

Mission Control MUST:

1. capture the intended outcome and acceptance conditions;
2. declare scope, evidence boundary, authority and material unknowns;
3. classify impact, reversibility, urgency and professional risk;
4. select applicable capabilities, standards and workflows;
5. create a dependency-aware plan with quality gates;
6. authorise the Orchestrator to execute permitted steps;
7. monitor state, confidence, failures, cost and stopping conditions;
8. pause for the minimum human decision when required;
9. verify acceptance conditions and both positive and negative error risks;
10. close, record outcomes and route learning.

Mission Control MUST never infer access or authority from a requested outcome. It MUST reopen or supersede a mission when new evidence materially changes a closed conclusion.

## Boundaries and non-responsibilities

Mission Control does not perform professional reasoning itself or act as the sole source of domain truth.

## Risks and failure considerations

Premature closure, scope creep and silent assumption are primary failures. State guards, acceptance evidence and escalation events control them.

## Future development

Portfolio-level prioritisation may supply scheduling constraints but cannot override mission safety.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial specification. |

