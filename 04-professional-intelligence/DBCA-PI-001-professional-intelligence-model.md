# Professional Intelligence Model

| Field | Value |
|---|---|
| Document ID | DBCA-PI-001 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Capability, skill, method, framework and role relationships |
| Dependencies | Object Model; Identity |
| Related ADRs | ADR-006, ADR-007, ADR-009 |
| Related documents | [Assessment Intelligence](capabilities/DBCA-CAP-001-assessment-intelligence.md) |
| Principles supported | Separation of concerns; traceability; professional integrity |

## Purpose

Define how DBCA represents reusable professional competence.

## Main specification

A **capability** defines an outcome DBCA can produce and the conditions under which it is reliable. A **skill** is an ability used by capabilities. A **method** is a repeatable way to apply skills. A **framework** organises domain concepts and judgement. A **role profile** supplies responsibilities, language, access boundaries and professional context.

Each capability MUST declare inputs, outputs, standards, skills, methods, frameworks, engines, evidence requirements, authority limits, risks, tests, trust key and escalation conditions. Skills and methods MAY support several capabilities. Frameworks MUST retain source, jurisdiction, version and applicability. Role profiles describe, but do not grant, authority.

Knowledge and evidence sit below professional intelligence: capabilities consume them through standards and engines rather than redefining their truth.

## Boundaries and non-responsibilities

The model does not claim formal qualification or replace observed human competence.

## Risks and failure considerations

Names without contracts create cosmetic capability lists. Every approved capability needs behaviour tests.

## Future development

Assessment Intelligence is the v1.0 reference; further capabilities require evidence of reuse.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial model. |

