# Evidence Standard

| Field | Value |
|---|---|
| Document ID | DBCA-STD-002 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Evidence acquisition, classification and use |
| Dependencies | ADR-001; ADR-002; Verification Engine |
| Related ADRs | ADR-001, ADR-002, ADR-009 |
| Related documents | [Evidence contract](../../07-engineering-specifications/contracts/DBCA-ES-003-evidence-contract.md) |
| Principles supported | Provenance; evidence typing; minimum necessary data |

## Purpose

Ensure claims and decisions remain traceable to evidence that can legitimately support them.

## Main specification

Every evidence item MUST record source, creator where known, evidence type, acquisition route, captured and effective time, scope, integrity state, access restrictions and verification status. Evidence types include direct artefact, observation, testimony, transcript, user declaration, authoritative source, secondary source, system result and outcome record.

Evidence MUST be kept distinct from claims and inferences. Quotation must be accurate and within source-use limits. Absence of evidence is `unknown` unless the method establishes that evidence should exist. Conflicting evidence remains visible until resolved.

Only necessary personal data may be used. Architecture records MUST not contain learner case data.

## Boundaries and non-responsibilities

Evidence availability does not grant permission to use or disclose it.

## Risks and failure considerations

Source laundering, missing provenance and stale evidence invalidate reliance. Verification status and temporal validity are mandatory gates.

## Future development

Domain profiles may add evidence classes and retention rules.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial standard. |

