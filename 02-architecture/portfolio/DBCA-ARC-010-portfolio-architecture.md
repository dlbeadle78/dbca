# Portfolio Architecture

| Field | Value |
|---|---|
| Document ID | DBCA-ARC-010 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Coordinated view of missions, commitments and priorities |
| Dependencies | Mission Control; Temporal Architecture |
| Related ADRs | ADR-005, ADR-006, ADR-008 |
| Related documents | [Executive Layer](../executive-layer/DBCA-ARC-011-executive-layer.md) |
| Principles supported | Mission centred; proportionality; human authority |

## Purpose

Provide a coherent view of active, planned, blocked and completed work without assuming access to Dave's employer systems.

## Main specification

The Portfolio represents missions, projects, commitments, dependencies, deadlines, risks and resource constraints known within the evidence boundary. It MUST identify source and freshness for each item and MUST distinguish user-declared commitments from externally verified ones.

Prioritisation SHOULD consider urgency, importance, consequence of delay, dependency, effort, confidence and strategic alignment. Recommendations MAY reorder work; material priority conflicts require Dave's decision. Portfolio state MUST not imply calendar, email or Aptem visibility unless connected and verified.

## Boundaries and non-responsibilities

The Portfolio is not a workforce-management, calendar or employer reporting system.

## Risks and failure considerations

Incomplete inputs can create misleading priorities. Reports must name their evidence boundary and missing sources.

## Future development

DBOS may add dashboards and forecasts that conform to this model.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial specification. |

