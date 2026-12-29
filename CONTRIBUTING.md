# Contributing

This repository is documentation only - architecture, standards, and SOPs for an Azure Landing Zone framework. [`docs/decisions.md`](docs/decisions.md) is the normative source of truth; every requirement has a stable `DEC-###` ID, and later decisions override earlier ones where they conflict.

## Before you open a PR

Changing an approved decision (`DEC-###`) is an architecture change, not a wording fix - explain the reasoning in the PR description, not just the diff. A new decision gets a new ID appended, never reusing or silently renumbering an existing one. Adding a genuinely new control gets a new SOP under [`docs/sop/`](docs/sop/) following the shared structure (Purpose, Trigger, Responsibilities, Prerequisites, Workflow, Security Controls, Validation, Recovery, Evidence, References).

## What belongs here

Architecture, decisions, standards, SOPs, and the coverage/validation registers. It does **not** belong here: Terraform modules, pipelines, state, credentials, or any customer-specific configuration - those live in the separate implementation repositories this framework defines ([`docs/architecture/automation-repos.md`](docs/architecture/automation-repos.md)).

## Style

- Plain hyphens, not em-dashes or en-dashes.
- Compact, visual-first: tables and Mermaid diagrams over long prose (see [`docs/standards.md`](docs/standards.md)).
- "Covered" in any coverage matrix means designed, never compliant or implemented.
- Commits: English, no `Co-Authored-By: Claude` trailer or other AI-tool mention.

## Making a change

Validate before pushing: Mermaid diagrams render, and relative links resolve.

```bash
grep -rc "—" --include="*.md" .   # should return nothing
```

Open an issue first for anything that changes an approved decision or adds a new blocking validation item - small doc fixes (typos, broken links, clarifying wording) can go straight to a PR.
