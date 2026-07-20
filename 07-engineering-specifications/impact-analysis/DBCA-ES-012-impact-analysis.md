# Impact Analysis Specification

| Field | Value |
|---|---|
| Document ID | DBCA-ES-012 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Proposed change and late-evidence impact assessment |
| Dependencies | Evolution Engine; Object Model; document register |
| Related ADRs | ADR-004, ADR-006, ADR-007, ADR-010 |
| Related documents | [Traceability Matrix](../../14-appendices/DBCA-APP-002-traceability-matrix.md) |
| Principles supported | Controlled change; trust revalidation; simplicity |

## Purpose

Identify downstream effects before a change is approved or a conclusion remains in force.

## Main specification

An impact analysis MUST identify trigger, changed object, old and proposed semantics, constitutional fit, direct and transitive dependencies, contracts, tests, capabilities, trust records, data or evidence migrations, security/privacy, operational effect, reversibility and release classification.

Late evidence analysis additionally identifies claims, decisions, missions and outputs whose scope and effective time overlap the evidence. Affected owners and users receive an explicit correction or supersession where reliance may change.

The analysis MUST consider removal and simplification before addition. A change cannot be called non-breaking solely because file names or interfaces remain the same.

## Boundaries and non-responsibilities

Impact analysis supports but does not approve strategic or constitutional change.

## Risks and failure considerations

Missing traceability hides downstream impact. Unresolved dependencies block approval.

## Future development

DBOS may automate dependency discovery while human judgement resolves meaning.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial specification. |

