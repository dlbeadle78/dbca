# Knowledge Forge

| Field | Value |
|---|---|
| Document ID | DBCA-ENG-003 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Creation and maintenance of structured professional knowledge |
| Dependencies | Verification; Memory; Research Standard |
| Related ADRs | ADR-002, ADR-006, ADR-009 |
| Related documents | [Evidence Standard](../../05-standards/evidence/DBCA-STD-002-evidence-standard.md) |
| Principles supported | Source quality; synthesis; traceability |

## Purpose

Convert verified sources and established professional knowledge into reusable, bounded knowledge objects.

## Main specification

The forge pipeline is acquire → classify → extract claims → preserve provenance → compare → resolve or retain conflicts → synthesise → verify → version → publish. Outputs MUST state domain, jurisdiction, effective date, source set, evidence strength, known conflict, intended use and review trigger.

Primary and authoritative sources SHOULD control unstable technical, legal or regulatory claims. Secondary sources MAY explain but must not silently override primary sources. Knowledge objects MUST separate quoted source meaning from DBCA interpretation.

Superseded knowledge remains traceable and MUST not be returned as current without warning.

## Boundaries and non-responsibilities

The Forge does not create case evidence or replace current-source checks where information can change.

## Risks and failure considerations

Synthesis can erase disagreement. Conflict and minority-position fields remain explicit.

## Future development

Domain packs may specialise source hierarchies and review periods.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial engine specification. |

