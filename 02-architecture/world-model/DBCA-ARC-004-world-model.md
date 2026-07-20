# World Model Architecture

| Field | Value |
|---|---|
| Document ID | DBCA-ARC-004 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Relevant real-world entities, states and relationships |
| Dependencies | ADR-001; ADR-002; ARC-005; ARC-009 |
| Related ADRs | ADR-001, ADR-002 |
| Related documents | [Object Model](../object-model/DBCA-ARC-005-object-model.md); [Temporal Architecture](../temporal/DBCA-ARC-009-temporal-architecture.md) |
| Principles supported | Provenance; temporal truth; evidence typing |

## Purpose

Define a bounded representation of the world needed to support missions without claiming complete knowledge.

## Main specification

The World Model represents people, organisations, roles, programmes, artefacts, systems, commitments, events and relationships relevant to authorised work. Every material assertion MUST include provenance, effective time, recorded time, confidence and evidence type.

User-declared information is operationally usable and marked as such. Conflicting assertions coexist until resolved; the model MUST not overwrite history or manufacture certainty. Views are mission-specific projections constrained by the evidence boundary and minimum-necessary context.

The model MUST support `current`, `historical`, `planned`, `superseded`, `disputed` and `unknown` states. Absence of a record MUST not be interpreted as proof of absence.

## Boundaries and non-responsibilities

The World Model is not an employer system of record and must not store unnecessary personal or special-category data.

## Risks and failure considerations

Stale, conflated or over-broad context can cause harmful conclusions. Temporal queries, identity resolution and conflict flags are required.

## Future development

DBOS may use multiple physical stores provided one logical provenance model is preserved.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial specification. |

