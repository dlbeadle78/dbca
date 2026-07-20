# Mission Contract

| Field | Value |
|---|---|
| Document ID | DBCA-CTR-001 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Canonical mission object |
| Dependencies | ADR-008; Object Model |
| Related ADRs | ADR-002, ADR-003, ADR-005, ADR-008 |
| Related documents | [Mission Control](../DBCA-ES-001-mission-control.md) |
| Principles supported | Mission centred; bounded authority; traceability |

## Purpose

Define the information and invariants required to admit, run and close a mission.

## Main specification

Required fields are `mission_id`, `title`, `requested_outcome`, `owner`, `created_at`, `scope_in`, `scope_out`, `evidence_boundary`, `authority_envelope`, `impact_class`, `reversibility`, `acceptance_conditions`, `state`, `plan_version`, `applicable_capabilities`, `applicable_standards`, `risks`, `unknowns`, `events` and `artefacts`.

Invariants:

- `CTR-001-R1`: mission identity is stable and unique.
- `CTR-001-R2`: no executable state is entered without outcome, evidence boundary, authority and acceptance conditions.
- `CTR-001-R3`: scope expansion creates a recorded plan revision and authority check.
- `CTR-001-R4`: every side effect links to an authority grant and event.
- `CTR-001-R5`: closure requires acceptance evidence or an explicit blocked/cancelled outcome.
- `CTR-001-R6`: new material evidence after closure triggers impact assessment, not silent overwrite.

## Boundaries and non-responsibilities

A mission contract does not grant access or imply project visibility outside supplied evidence.

## Risks and failure considerations

Lightweight missions may omit optional detail but never the six core invariants.

## Future development

Mission profiles may add fields without weakening the base contract.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial contract. |

