# Decision Record Specification

| Field | Value |
|---|---|
| Document ID | DBCA-REC-005 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Mission, operational and strategic decisions |
| Dependencies | Judgement Engine; Human Authority |
| Related ADRs | ADR-005, ADR-007 |
| Related documents | [ADR index](../../01-adrs/README.md) |
| Principles supported | Accountability; decision ownership; traceability |

## Purpose

Record decisions that matter without misusing ADRs for routine mission choices.

## Main specification

A decision record contains decision ID, class, question, owner, options, evidence and reasoning references, constraints, chosen option, rationale, authority, effective time, affected missions, review trigger and outcome. Strategic and constitutional decisions link the relevant ADR or approval.

Operational records MAY be compact. A decision that changes architecture belongs in an ADR; a reusable operational decision may also become a precedent after approval.

## Boundaries and non-responsibilities

The record does not convert a recommendation into Dave's decision without confirmation.

## Risks and failure considerations

Missing decision ownership causes false authority. Owner and decision state are mandatory.

## Future development

Decision views may connect Portfolio and Executive reporting in DBOS.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial specification. |

