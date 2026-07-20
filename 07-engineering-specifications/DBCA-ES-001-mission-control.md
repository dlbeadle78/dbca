# ES-001: Mission Control

| Field | Value |
|---|---|
| Document ID | DBCA-ES-001 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Conformance requirements for Mission Control |
| Dependencies | ARC-003; CTR-001; ES-003; ES-004; ES-005 |
| Related ADRs | ADR-002, ADR-003, ADR-005, ADR-007, ADR-008, ADR-009 |
| Related documents | [Mission state machine](state-machines/DBCA-ES-007-mission-state-machine.md) |
| Principles supported | Mission centred; contract driven; observable |

## Purpose

Translate the Mission Control blueprint into implementation-ready behaviour.

## Main specification

### Inputs and outputs

Inputs are a mission request, governing context, available evidence, authority declarations, portfolio constraints and capability catalogue. Outputs are a validated mission, plan versions, orchestration commands, state events, escalation requests, accepted artefacts and outcome records.

### Requirements

- `ES-001-R1`: reject admission when no intended outcome can be established.
- `ES-001-R2`: create an evidence boundary before planning and update it on material source change.
- `ES-001-R3`: create an authority envelope separate from technical access.
- `ES-001-R4`: classify impact, reversibility, novelty and professional risk.
- `ES-001-R5`: select only applicable capabilities, standards and workflows.
- `ES-001-R6`: produce a dependency-aware plan with entry, quality and exit gates.
- `ES-001-R7`: issue orchestration commands containing mission, step, capability, version, authorised action, inputs and stopping conditions.
- `ES-001-R8`: refuse state transitions that violate ES-007 guards.
- `ES-001-R9`: pause on strategic choice, missing authority, ambiguous recipient or high-impact irreversibility.
- `ES-001-R10`: accept completion only with ES-005 evidence.
- `ES-001-R11`: record outcome, remaining unknowns, confidence and learning signals.
- `ES-001-R12`: reopen or supersede affected decisions after material late evidence.

### Invariants

Constitutional rules remain active in every state. Mission Control owns mission state; the Orchestrator cannot close a mission. Every mutation produces an observable event. Repeated identical requests MUST not duplicate a side effect where idempotency is feasible.

### Failure states

Typed failures are invalid request, insufficient evidence, insufficient authority, capability unavailable, verification failure, side-effect uncertainty, acceptance failure and internal inconsistency. Recovery follows ES-010.

## Boundaries and non-responsibilities

Mission Control does not make domain decisions without a capability or silently create missing evidence.

## Risks and failure considerations

Central coordination can become a bottleneck. Lightweight missions reduce ceremony but preserve invariants.

## Future development

Scheduling optimisation follows only after correct state and authority behaviour is proven.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial engineering specification. |

