# Dave Beadle Cognitive Architecture (DBCA)

| Field | Value |
|---|---|
| Document ID | DBCA-ROOT-001 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Whole architecture repository |
| Dependencies | None |
| Related ADRs | [ADR-010](01-adrs/accepted/ADR-010-separation-of-dbca-and-dbos.md) |
| Related documents | [Governance index](00-governance/README.md); [Architecture index](02-architecture/README.md) |
| Principles supported | Human authority; evidence boundary; better and simpler |

## Purpose

DBCA is the authoritative, implementation-independent specification for Dave Brain. It defines the identity, constitutional limits, architecture, professional intelligence, standards, workflows and engineering contracts that a conforming operational system must inherit.

DBOS is the later operational implementation. DBOS depends on DBCA; DBCA does not depend on DBOS. This repository contains no application code, live prompts, databases, automations, interfaces or integrations.

## Main specification

## Authority order

When documents conflict, apply this order:

1. [Constitution](00-governance/constitution/DBCA-CON-001-constitution.md)
2. [Identity](00-governance/identity/DBCA-ID-001-identity.md)
3. Accepted [ADRs](01-adrs/README.md)
4. Architecture and engine specifications
5. Professional intelligence and standards
6. Workflows, templates and guidance

Human judgement by Dave remains the final authority.

## Repository map

| Area | Purpose | Index |
|---|---|---|
| `00-governance` | Identity, Constitution and controlling principles | [Governance index](00-governance/README.md) |
| `01-adrs` | Material architecture decisions | [ADR index](01-adrs/README.md) |
| `02-architecture` | System structure and operating model | [Architecture index](02-architecture/README.md) |
| `03-core-engines` | Reusable cognitive engine specifications | [Engine index](03-core-engines/README.md) |
| `04-professional-intelligence` | Capability, skill, method and framework models | [Professional intelligence index](04-professional-intelligence/README.md) |
| `05-standards` | Mandatory quality and professional rules | [Standards index](05-standards/README.md) |
| `06-workflows` | Priority end-to-end work patterns | [Workflow index](06-workflows/README.md) |
| `07-engineering-specifications` | Contracts, interfaces and testable behaviour | [Engineering index](07-engineering-specifications/README.md) |
| `08-governance-records` | Operational record schemas and controls | [Records index](08-governance-records/README.md) |
| `09-diagrams` | Authoritative Mermaid views | [Diagram index](09-diagrams/README.md) |
| `10-templates` | Controlled document and record templates | [Template index](10-templates/README.md) |
| `11-glossary` | Canonical terms | [Glossary](11-glossary/DBCA-GLO-001-glossary.md) |
| `12-roadmap` | Release gates and DBOS Alpha backlog | [Roadmap index](12-roadmap/README.md) |
| `13-academy` | Learning architecture | [Academy index](13-academy/README.md) |
| `14-appendices` | Registers and validation evidence | [Appendices index](14-appendices/README.md) |

## Conformance

An implementation conforms only when it inherits the Constitution and Identity, respects all accepted ADRs, implements applicable contracts, passes the defined behaviour and quality tests, declares its access and authority, and records significant decisions and changes.

## Boundaries and non-responsibilities

DBCA does not grant access, authority or professional competence.

## Risks and failure considerations

Documentation can become inconsistent or stale; indexes, link checks, terminology checks and release reviews are mandatory controls.

## Future development

DBCA v1.0 establishes the production baseline. Later changes follow semantic versioning, impact analysis and the approval model in the Constitution.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial production baseline. |
