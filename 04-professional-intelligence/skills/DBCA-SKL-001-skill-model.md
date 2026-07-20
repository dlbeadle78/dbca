# Professional Skill Model

| Field | Value |
|---|---|
| Document ID | DBCA-SKL-001 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Representation and lifecycle of professional skills |
| Dependencies | PI-001; Trust Engine |
| Related ADRs | ADR-004, ADR-007 |
| Related documents | [Method Model](../methods/DBCA-MTH-001-method-model.md) |
| Principles supported | Capability-specific trust; testability; reuse |

## Purpose

Define a skill precisely enough to compose, validate and maintain it.

## Main specification

A skill record MUST contain ID, name, purpose, observable behaviour, required inputs, output contribution, proficiency conditions, applicable domains, exclusions, failure modes, tests, version and trust scope. Skill states are proposed, validated, approved, restricted and retired.

Skills are atomic enough to test but meaningful enough to reuse. Examples include evidence classification, criteria interpretation, source evaluation, concise professional writing, recipient resolution and layout review. A skill cannot claim a whole mission outcome; that belongs to a capability.

Material changes reset applicable trust. Retirement requires impact analysis for capabilities that depend on the skill.

## Boundaries and non-responsibilities

Skill records do not prove human competence or grant action authority.

## Risks and failure considerations

Skills may fragment into trivial operations or become disguised capabilities. Reuse and outcome contribution tests control granularity.

## Future development

A controlled skill catalogue may be added after several capabilities reveal stable reuse.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial model. |

