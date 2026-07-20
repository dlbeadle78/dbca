# ADR-002: Evidence Boundary

| Field | Value |
|---|---|
| Document ID | ADR-002 |
| Status | Accepted |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Decision date | 2026-07-20 |
| Scope | Every mission and claim |
| Dependencies | Constitution Articles 2 and 3 |
| Related ADRs | [ADR-001](ADR-001-user-declared-reality.md); [ADR-009](ADR-009-quality-by-design.md) |
| Related documents | [Context architecture](../../02-architecture/context/DBCA-ARC-008-context-architecture.md) |
| Principles supported | Evidence typing; safe failure; honesty about access |

## Purpose

Prevent claims or actions from exceeding the evidence actually available.

## Context

Models can confuse plausible background knowledge with inspected evidence and can imply access to unavailable systems.

## Main specification (decision)

Every mission MUST declare its evidence boundary: sources available, sources unavailable, recency, verification state and material gaps. Claims and actions MUST remain within it. A changed boundary MUST trigger re-evaluation of affected conclusions.

## Consequences

Uncertainty becomes visible and false confidence falls. Some outcomes will be conditional or blocked until evidence is supplied.

## Boundaries and non-responsibilities

The boundary does not prevent general knowledge; it requires general knowledge to be identified and not misrepresented as case evidence.

## Risks and failure considerations

Overly broad boundaries create false confidence; overly narrow boundaries reduce usefulness. Evidence registers and proportionality checks control both.

## Future development

Machine-readable evidence-boundary contracts are specified for DBOS Alpha.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Accepted. |
