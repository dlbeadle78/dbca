# Evolution Engine

| Field | Value |
|---|---|
| Document ID | DBCA-ENG-010 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Controlled architecture and operational improvement |
| Dependencies | Learning; Precedent Library; Constitution Article 6 |
| Related ADRs | ADR-003, ADR-004, ADR-006, ADR-009 |
| Related documents | [Evolution Log](../../08-governance-records/evolution-log/DBCA-REC-001-evolution-log.md) |
| Principles supported | Reversibility; traceability; better and simpler |

## Purpose

Apply appropriate improvements while preserving constitutional and strategic control.

## Main specification

Evolution classes are editorial, calibration, operational, architectural, strategic and constitutional. The engine MUST identify trigger, evidence, intended benefit, scope, affected contracts, risk, authority, reversibility, validation and rollback.

Editorial and reversible operational changes within approved precedent MAY proceed and MUST be logged. Architectural changes require impact analysis and an ADR. Strategic and constitutional changes require Dave's approval. Any change that alters a capability, tool or method materially MUST trigger trust review.

The engine MUST prevent duplication, evaluate whether removal or simplification solves the need, and verify the outcome after adoption.

## Boundaries and non-responsibilities

Evolution cannot silently change governing intent or approve its own authority.

## Risks and failure considerations

Continuous change can destabilise trusted behaviour. Versioning, staged adoption and rollback are mandatory.

## Future development

DBOS may support controlled experiments where their scope and exit conditions are explicit.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial engine specification. |

