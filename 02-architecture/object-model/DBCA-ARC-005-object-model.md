# Object Model

| Field | Value |
|---|---|
| Document ID | DBCA-ARC-005 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Canonical logical objects and relationships |
| Dependencies | Glossary; ADR-007; ADR-008 |
| Related ADRs | ADR-001, ADR-002, ADR-007, ADR-008 |
| Related documents | [contracts index](../../07-engineering-specifications/contracts/README.md) |
| Principles supported | Typed objects; traceability; separation of concerns |

## Purpose

Provide a shared vocabulary for component contracts.

## Main specification

Canonical objects are: `Mission`, `WorkItem`, `Outcome`, `AcceptanceCondition`, `Actor`, `Role`, `AuthorityGrant`, `EvidenceItem`, `Claim`, `Verification`, `Decision`, `Assumption`, `Unknown`, `Capability`, `Skill`, `Method`, `Framework`, `Standard`, `Workflow`, `TrustRecord`, `DelegationGrant`, `Precedent`, `EvolutionEntry`, `Artefact` and `Event`.

Every object MUST have a stable identifier, type, version, owner or origin, lifecycle state, timestamps and provenance where applicable. Relations MUST be explicit: a claim is `supported-by` evidence; a decision `relies-on` claims; a work item `uses` capability; a capability `uses` skills, methods, frameworks and engines; an artefact `satisfies` acceptance conditions.

Objects MUST be immutable in meaning. Corrections create a new version and preserve superseded state. Identifiers MUST not encode mutable meaning.

## Boundaries and non-responsibilities

This is a logical model, not a database schema or programming-language class design.

## Risks and failure considerations

Uncontrolled object proliferation creates duplication. A new core object requires distinct lifecycle or invariant evidence.

## Future development

DBOS may create physical projections and indexes without changing canonical semantics.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial model. |

