# Project Delivery Workflow

| Field | Value |
|---|---|
| Document ID | DBCA-WFL-006 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Multi-milestone production work |
| Dependencies | Mission Control; Portfolio; Quality Standard |
| Related ADRs | ADR-005, ADR-008, ADR-009 |
| Related documents | [Mission Control](../../02-architecture/mission-control/DBCA-ARC-003-mission-control.md) |
| Principles supported | Outcome ownership; dependency order; honest progress |

## Purpose

Deliver substantial work continuously until the defined gate or a genuine blocker.

## Main specification

Convert the outcome into acceptance conditions, dependencies, milestones, risks and decision gates. Inspect existing state before changing it. Produce in dependency order, verify each meaningful increment and commit or checkpoint logically.

Progress reports contain files changed, decisions, checks, gaps, blockers, commit or package and next milestone. They MUST NOT use inflated percentages. Low-risk reversible production choices may proceed under precedent; strategic decisions, missing authority and externally destructive actions require escalation.

Close only when acceptance conditions and cross-artefact checks pass, or report an exact blocker and preserved state.

## Boundaries and non-responsibilities

Persistence does not widen authority or allow unrelated work.

## Risks and failure considerations

Busy output can conceal incomplete dependencies. Acceptance is based on evidence, not volume.

## Future development

Portfolio reporting may aggregate mission evidence without replacing project-level records.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial workflow. |

