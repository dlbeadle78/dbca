# DBCA Release Plan

| Field | Value |
|---|---|
| Document ID | DBCA-ROAD-002 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | DBCA lifecycle after v1.0 baseline |
| Dependencies | Constitution Article 12; CONTRIBUTING.md |
| Related ADRs | ADR-004, ADR-006, ADR-007, ADR-010 |
| Related documents | [DBOS Alpha Backlog](DBCA-ROAD-003-dbos-alpha-backlog.md) |
| Principles supported | Controlled evolution; semantic versioning; trust revalidation |

## Purpose

Define release classes and gates for maintaining DBCA after the baseline.

## Main specification

Patch releases clarify or correct without changing normative meaning. Minor releases add backwards-compatible architecture, methods, tests or profiles. Major releases change constitutional, identity, core contract or incompatible semantics.

Every release MUST update the changelog, document register, traceability matrix and validation report. Minor and major releases require impact analysis. Affected capabilities and tools require trust review. Constitutional change additionally requires Dave's explicit approval and an accepted ADR.

Release gates are: proposal → impact → production → internal validation → Dave approval where required → tagged baseline → DBOS adoption plan. DBOS may remain on an earlier supported DBCA version but must declare it.

## Boundaries and non-responsibilities

This plan does not set DBOS deployment cadence.

## Risks and failure considerations

Frequent major change undermines trust. Prefer removal, clarification and backwards-compatible extension.

## Future development

Supported-version policy will follow operational evidence from DBOS Alpha.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial release plan. |

