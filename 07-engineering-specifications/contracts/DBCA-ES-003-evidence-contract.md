# Evidence Contract

| Field | Value |
|---|---|
| Document ID | DBCA-ES-003 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Evidence, claims and verification objects |
| Dependencies | STD-002; Object Model |
| Related ADRs | ADR-001, ADR-002, ADR-009 |
| Related documents | [Verification Engine](../../03-core-engines/verification/DBCA-ENG-004-verification-engine.md) |
| Principles supported | Provenance; evidence typing; temporal validity |

## Purpose

Define the minimum semantics needed to use evidence safely.

## Main specification

An `EvidenceItem` MUST contain ID, source type, source reference, creator if known, acquired time, effective interval, content reference or permitted excerpt, integrity state, sensitivity, access condition and verification state. A `Claim` MUST contain proposition, evidence type (`fact`, `inference`, `assumption`, `unknown`), scope, confidence and supporting/challenging evidence links.

Requirements:

- `ES-003-R1`: user declarations are labelled and usable without being called independently verified.
- `ES-003-R2`: evidence and claim are separate objects.
- `ES-003-R3`: conflict is retained until a recorded resolution.
- `ES-003-R4`: source absence never becomes proof of absence without a defined method.
- `ES-003-R5`: verification records target, method, result, time, verifier and limitations.
- `ES-003-R6`: expired or superseded evidence cannot support a current fact without warning.

## Boundaries and non-responsibilities

The contract does not prescribe storage or permit unrestricted copying of source content.

## Risks and failure considerations

Broken provenance invalidates dependent claims and MUST propagate an impact event.

## Future development

Domain evidence profiles may add integrity and authenticity fields.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial contract. |

