# Architecture Overview

| Field | Value |
|---|---|
| Document ID | DBCA-ARC-001 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Whole DBCA logical architecture |
| Dependencies | Constitution; Identity; ADR-008 |
| Related ADRs | ADR-007, ADR-008, ADR-010 |
| Related documents | [Mission Control](../mission-control/DBCA-ARC-003-mission-control.md); [engine index](../../03-core-engines/README.md) |
| Principles supported | Mission centred; contract driven; loose coupling |

## Purpose

Define the layers, authority flow and dependency direction of DBCA.

## Main specification

DBCA has six logical layers:

1. **Governance** controls identity, authority, principles and constitutional limits.
2. **Coordination** uses Mission Control, the Orchestrator, Portfolio and Executive Layer to manage work.
3. **Cognition** supplies memory, learning, knowledge, verification, judgement, reasoning, trust, delegation, calibration and evolution.
4. **Professional intelligence** defines capabilities, skills, methods, frameworks and role context.
5. **Delivery** defines standards and workflows.
6. **Engineering assurance** defines contracts, state machines, tests, recovery and observability.

Dependencies MUST flow from lower authority to higher authority only in the sense of conformance: implementation consumes the rules above it but cannot redefine them. Missions carry outcome, evidence boundary and authority across layers. Components communicate through declared contracts and typed objects.

The architecture MUST preserve the dependency stack: Constitution → Identity → Governance → Mission Control → Portfolio Management → Business Processes → Missions → Capabilities → Skills → Methods → Frameworks → Core Engines → Knowledge → Evidence.

## Boundaries and non-responsibilities

This overview does not choose software, vendors, models, data stores or interfaces.

## Risks and failure considerations

Layer bypass can evade governance. Every mission transition and component output must retain mission, evidence and authority identifiers.

## Future development

Additional reference capabilities may be added after Assessment Intelligence proves the model.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial approved overview. |

