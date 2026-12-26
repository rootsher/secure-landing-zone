# SOP-08 - Privileged Access Management

| | |
|---|---|
| **Decisions** | DEC-016-019, 076 |
| **Related SOPs** | [SOP-07 Identity Lifecycle](sop-07-identity-lifecycle.md), [SOP-09 Access Review](sop-09-access-review.md) |
| **Blocking-adjacent validation** | TBD-005 |

## Purpose
Operate PIM-based just-in-time privilege activation consistently for both standard and critical roles.

## Trigger
An operator needs to perform a task requiring an eligible privileged role.

## Responsibilities
- **Requesting operator** - activates eligibility with justification.
- **Independent approver** - approves critical-role activation (never the requester).

## Prerequisites
Operator holds the relevant group-based PIM eligibility (DEC-017); role class is classified standard or critical per DEC-076.

## Workflow

```mermaid
flowchart TD
  Need[Task requires privileged role] --> Class{Role class?}
  Class -->|Standard| Self[Self-activate - max 4h - MFA + justification + ticket]
  Class -->|Critical| Request[Request activation - MFA + justification + ticket]
  Request --> Approve[Independent approver - max 1h once approved]
  Self --> Audit[Audited activation]
  Approve --> Audit
  Audit --> Task[Perform task]
  Task --> Expire[Role auto-expires at time limit]
```

## Security Controls
No permanently active human privilege exists outside break-glass accounts (DEC-016). An independent approver is arranged even for a single-operator customer assignment - never self-approved (DEC-076). Direct role assignment outside PIM groups is used only for documented emergency/technical exceptions (DEC-017).

## Validation
Confirm the approver on a critical activation is never the same person as the requester, including in single-operator assignments (TBD-005).

## Recovery
If a role fails to auto-expire as configured, that is itself an incident - handle via [SOP-15 Operational Incident Management](sop-15-operational-incident-management.md) and verify no privilege was used beyond the intended window.

## Evidence
Activation request/approval record, justification, ticket reference, MFA confirmation, expiry timestamp, audit log export.

## References
[`../decisions.md`](../decisions.md) DEC-016-019/076; [`../architecture/identity-access.md`](../architecture/identity-access.md); [`../validation.md`](../validation.md) TBD-005.
