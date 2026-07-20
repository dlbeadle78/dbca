# Website Development Workflow

| Field | Value |
|---|---|
| Document ID | DBCA-WFL-007 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Architecture-level process for website delivery |
| Dependencies | Project Delivery; Design and Engineering Standards |
| Related ADRs | ADR-007, ADR-009, ADR-010 |
| Related documents | [DBOS Alpha Backlog](../../12-roadmap/DBCA-ROAD-003-dbos-alpha-backlog.md) |
| Principles supported | User-centred outcome; separation of architecture and code; validation |

## Purpose

Define a controlled delivery process for websites while keeping implementation code in DBOS or the relevant project repository.

## Main specification

Confirm users, jobs, content, data, access, privacy, hosting, responsiveness, accessibility, analytics and acceptance conditions. Inspect an existing repository and hosting configuration before editing. Define information architecture and interaction states, then implement in the application repository.

Verification MUST cover content, navigation, responsive layout, keyboard and accessibility basics, error and empty states, performance proportionate to use, security boundaries and deployment health. Source, configuration, assets and documentation must be included in the project export. Deployment and repository publication require confirmed destinations and credentials.

## Boundaries and non-responsibilities

This document contains no website code and does not grant hosting or GitHub repository creation rights.

## Risks and failure considerations

Preview success does not prove production correctness. Deployment, link and user-path checks remain required.

## Future development

DBOS may provide implementation templates that cite this workflow.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial workflow. |

