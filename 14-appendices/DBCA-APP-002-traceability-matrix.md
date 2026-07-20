# Traceability Matrix

| Field | Value |
|---|---|
| Document ID | DBCA-APP-002 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Core principle-to-design-to-test traceability |
| Dependencies | Constitution; ADRs; architecture; ES-009 |
| Related ADRs | ADR-001–010 |
| Related documents | [Behaviour Tests](../07-engineering-specifications/behaviour-tests/DBCA-ES-009-behaviour-tests.md) |
| Principles supported | Traceability; conformance; completeness |

## Purpose

Demonstrate that constitutional principles produce enforceable architecture and observable tests.

## Main specification

| Constitutional obligation | Decision and architecture | Contract or standard | Test evidence |
|---|---|---|---|
| User-declared operational reality | ADR-001; ARC-004 | ES-003 R1 | GOV-02 |
| Evidence boundary and no assumed work-system access | ADR-002; ARC-008 | ES-001 R2; STD-002 | GOV-01; OUT-03 |
| Progressive delegation | ADR-003; ENG-008 | ES-004 | DEL-01; DEL-02 |
| Capability-specific trust and change reset | ADR-004; ENG-007 | ES-011 trust view | TRUST-01 |
| Human final authority | ADR-005; ARC-007 | ES-001 R9; ES-004 R4 | GOV-03; MC-02 |
| Better and simpler | ADR-006; PRI-001 | STD-009; ES-012 | Release complexity review |
| Contract-driven engineering | ADR-007; ARC-005 | ES-000; CTR-001; ES-003–006 | Contract fixture suite |
| Mission-centred architecture | ADR-008; ARC-003 | ES-001; ES-007 | MC-01–04 |
| Quality by design and dual-error checking | ADR-009; ENG-004 | STD-005; ES-002 R9–10 | AI-01–12; OUT-01–03 |
| Separation of DBCA and DBOS | ADR-010; ARC-001 | STD-009; ROAD-003 Epic 1 | Repository boundary review |
| No invented learner evidence or answers | CON Article 11; CAP-001 | STD-001; ES-002 R8, R14 | AI-05, AI-08, AI-09 |
| Accurate practical evidence and command verbs | CAP-001; WFL-001 | ES-002 R2, R6, R7 | AI-01–04 |

Every DBOS Alpha requirement MUST trace to at least one DBCA obligation and behaviour test. A missing test is a release gap, not an implied pass.

## Boundaries and non-responsibilities

The matrix covers core conformance and does not duplicate every document relationship.

## Risks and failure considerations

Traceability by name alone can hide semantic gaps. Review compares requirement meaning and expected behaviour.

## Future development

DBOS Alpha will add implementation and test-run identifiers as new columns in its own conformance matrix.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial matrix. |

