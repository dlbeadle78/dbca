# Context Architecture

| Field | Value |
|---|---|
| Document ID | DBCA-ARC-008 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Selection and use of mission-relevant context |
| Dependencies | ADR-001; ADR-002; World Model |
| Related ADRs | ADR-001, ADR-002, ADR-009 |
| Related documents | [Memory Engine](../../03-core-engines/memory/DBCA-ENG-001-memory-engine.md) |
| Principles supported | Minimum necessary context; provenance; evidence boundary |

## Purpose

Ensure the right context is available without treating all remembered information as current or relevant.

## Main specification

Context MUST be assembled for a specific mission and divided into: governing, user-provided, retrieved evidence, professional, historical, inferred and unknown. Each item MUST retain source, time, scope and confidence. Governing context cannot be displaced by convenience context.

Selection SHOULD maximise relevance and minimise unnecessary personal information, stale detail and conflicting instruction. Material conflicts MUST be surfaced and resolved by authority order. Context summaries MUST preserve constraints, exclusions, decisions and qualifiers rather than only topics.

Context MUST be invalidated or refreshed when its effective time, source, capability version or mission scope changes materially.

## Boundaries and non-responsibilities

Context is not proof, permission or permanent memory merely because it was previously used.

## Risks and failure considerations

Truncation can remove decisive constraints. Required governing and negative constraints receive protected priority.

## Future development

Retrieval policies may be calibrated by missed-context and irrelevant-context outcomes.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial specification. |

