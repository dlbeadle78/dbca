# Contributing to DBCA

| Field | Value |
|---|---|
| Document ID | DBCA-GOV-STD-001 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | All repository contributions |
| Dependencies | Constitution; documentation standard |
| Related ADRs | ADR-005, ADR-006, ADR-009 |
| Related documents | [Document template](10-templates/document-template.md); [Engineering principles](00-governance/principles/DBCA-PRI-001-engineering-principles.md) |
| Principles supported | Traceability; quality by design; better and simpler |

## Purpose

This standard controls changes to DBCA so that the repository remains coherent, reviewable and implementation-independent.

## Main specification

## Contribution rules

1. Start with the controlling source and follow the authority order in the root README.
2. Use UK English and “criteria” for singular-reference constructions and plural sets.
3. Use the controlled document template for substantive documents.
4. Give each document a stable ID and semantic version.
5. Link dependencies, ADRs and related documents with relative Markdown links.
6. Record material architecture decisions as ADRs before depending on them.
7. Keep implementation code, application prompts, credentials, personal data and employer-system exports out of DBCA.
8. Define testable obligations with **MUST**, recommendations with **SHOULD**, and permissions with **MAY**.
9. Update relevant indexes, the document register and `CHANGELOG.md` in the same change.
10. Run repository validation before commit.

## Change classification

| Class | Example | Approval |
|---|---|---|
| Editorial | Spelling, broken link, clearer wording with unchanged meaning | Maintainer; reversible and logged |
| Operational | Template, workflow or standard improvement within approved precedent | Maintainer; Evolution Log entry |
| Architectural | New contract, boundary, engine responsibility or dependency | Accepted ADR and Dave's approval where material |
| Constitutional | Identity, authority, evidence boundary or governing principle | Dave's explicit approval |

## Review and commit standard

Commits must be small enough to review, use an imperative summary, and contain one coherent change. A release must pass structural, link, metadata, terminology, duplication and conformance checks.

## Boundaries and non-responsibilities

This file does not grant approval, define DBOS delivery practice or replace professional quality review.

## Risks and failure considerations

Uncontrolled edits can create hidden conflicts. Reviewers must check downstream impact rather than considering a document in isolation.

## Future development

Automated linting may implement these checks in DBOS or a repository tool without changing this standard.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial standard. |
