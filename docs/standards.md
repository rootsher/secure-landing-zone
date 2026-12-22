# Documentation standards

Normative rules this repository itself follows. These are standards *for the documentation*, not architecture decisions - see [`decisions.md`](decisions.md) for those.

| ID | Standard |
|---|---|
| DOC-001 | **Compact, visual-first.** Keywords and concise tables over prose; Mermaid diagrams for flows/topology; links to official sources instead of restating them. No step-by-step Microsoft tutorials reproduced here. |
| DOC-002 | **Framework mapping, not compliance claims.** Decisions are mapped to Azure Landing Zone (ALZ) design areas/principles, the Microsoft Cloud Security Benchmark (MCSB), Zero Trust, the Well-Architected Framework (WAF), and Azure Verified Modules (AVM) usage - as a design mapping only. Never state or imply certified compliance. |
| DOC-003 | **Terminology: Workload Landing Zone (WLZ).** We use "Workload Landing Zone", not "Application Landing Zone" (older Microsoft naming still seen in some sources - see [`references.md`](references.md) for current terminology check). One logical Platform Landing Zone (PLZ), many WLZs. A WLZ is a logical business/technical solution - it may span multiple subscriptions and environments, and is not equivalent to a microservice. |
| DOC-004 | **Strict minimal baseline.** Document only mandatory, repeatable controls. Agreed exceptions are recorded (SOP-13); this repository does not carry speculative "optional feature" catalogs. |
| DOC-005 | **Self-contained.** Every document carries enough context, decision links, rationale, boundaries, SOP references, and source links to be read without the original design conversation. |
| DOC-006 | **Coverage matrix discipline.** Coverage statements use exactly one of: **Covered** (designed here), **Partial**, **Out of Scope**, **Validation Required**. Each row links to a decision ID, the document describing it, and (where applicable) an official source. "Covered" never means compliant or implemented. |
| DOC-007 | **SOP structure.** All 20 SOPs share one structure - Purpose, Trigger, Responsibilities, Prerequisites, Workflow, Security Controls, Validation, Recovery, Evidence, References - and are tool-agnostic, minimal, actionable, security-first, auditable, and repeatable. |

## Conventions used throughout

- **MUST / SHOULD / MAY** - RFC-2119-style: MUST = approved mandatory requirement, SHOULD = recommendation, MAY = explicitly permitted option only where stated.
- **Stable IDs** - `DEC-###` (architecture decisions), `DOC-###` (documentation standards), `SOP-##` (procedures), `TBD-###` (technical validation items). IDs are never renumbered; superseded decisions are marked, not deleted.
- **One canonical location per requirement** - every requirement is written once and cross-linked, never duplicated.
- **Relative links** - all internal links are relative paths within this repository.
