# Evolution Log Specification

| Field | Value |
|---|---|
| Document ID | DBCA-REC-001 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Applied and proposed improvements |
| Dependencies | Evolution Engine; Constitution Article 6 |
| Related ADRs | ADR-003, ADR-004, ADR-006, ADR-009 |
| Related documents | [Ledger template](../../10-templates/ledger-entry-template.md) |
| Principles supported | Reversibility; accountability; progressive improvement |

## Purpose

Record why and how behaviour or architecture changed and whether the change worked.

## Main specification

Each entry MUST include change ID, trigger, classification, evidence, old and new behaviour, scope, authority, affected versions and contracts, risk, reversibility, rollback, validation plan, implementation state, outcome and trust impact. Operational changes within precedent record the precedent ID. Architectural changes link an ADR and impact analysis.

States are proposed, approved, active, validating, retained, rolled-back and superseded. No active change is deleted; corrections create versions.

## Boundaries and non-responsibilities

The log does not itself approve change or store case evidence.

## Risks and failure considerations

Logging without outcome review creates permanent experiments. Every active change needs a review trigger.

## Future development

DBOS may generate entries automatically from controlled configuration changes.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial specification. |

