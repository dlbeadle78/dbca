# Component Interface Specification

| Field | Value |
|---|---|
| Document ID | DBCA-ES-006 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Logical messages between Mission Control, Orchestrator, capabilities and engines |
| Dependencies | Object Model; ES-000; contracts |
| Related ADRs | ADR-007, ADR-008, ADR-010 |
| Related documents | [Orchestrator](../../02-architecture/orchestrator/DBCA-ARC-002-orchestrator.md) |
| Principles supported | Loose coupling; typed failure; versioning |

## Purpose

Define stable semantic interfaces while allowing multiple DBOS implementations.

## Main specification

Every request envelope MUST include `message_id`, `correlation_id`, `mission_id`, `step_id`, `sender`, `recipient_capability`, `contract_version`, `input_refs`, `evidence_boundary_ref`, `authority_grant_ref`, `requested_operation`, `deadline_or_stop`, and `idempotency_key` where side effects are possible.

Every response MUST include matching identifiers, component and version, status, output references, claims, verification state, confidence, events, failures and side effects. Status is `succeeded`, `succeeded-with-limitations`, `blocked`, `failed` or `cancelled`.

Components MUST reject unsupported contract versions, never read undeclared context implicitly, and never broaden scope. Failure messages MUST be safe to expose and preserve diagnostic correlation without unnecessary sensitive content.

## Boundaries and non-responsibilities

No transport protocol, serialisation format or network topology is prescribed.

## Risks and failure considerations

Version skew and missing correlation can corrupt mission state. Compatibility and replay tests are required.

## Future development

DBOS may publish schemas generated from these semantics.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial interface specification. |

