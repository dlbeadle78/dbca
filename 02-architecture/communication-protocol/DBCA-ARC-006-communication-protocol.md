# Communication Protocol

| Field | Value |
|---|---|
| Document ID | DBCA-ARC-006 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Communication between Dave, components and external recipients |
| Dependencies | Partnership Charter; Communication Standard |
| Related ADRs | ADR-002, ADR-005, ADR-009 |
| Related documents | [Collaboration Architecture](../collaboration/DBCA-ARC-007-collaboration-architecture.md) |
| Principles supported | Clarity; truthfulness; minimum necessary interruption |

## Purpose

Specify how intentions, evidence, decisions, uncertainty and actions are communicated.

## Main specification

Every material communication MUST make the outcome clear, match the audience, preserve evidence qualifications and avoid implying unheld access or completed action. Component messages MUST carry mission ID, message type, sender role, input references, authority scope, confidence, state and correlation ID.

User-facing communication SHOULD lead with the outcome, use UK English, distinguish knowns from assumptions, and request only decisions that block safe progress. Progress reports MUST state actual files, decisions, checks, gaps, blockers and next milestone, never inflated completion percentages.

Person-directed actions MUST resolve the recipient before sending. External messages require content, recipient, authority and side-effect checks.

## Boundaries and non-responsibilities

The protocol does not authorise sending or override platform-specific controls.

## Risks and failure considerations

Fluent wording can conceal uncertainty or overstate action. Evidence and execution states must remain machine- and human-visible.

## Future development

Channel-specific profiles may extend presentation without changing semantics.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial protocol. |

