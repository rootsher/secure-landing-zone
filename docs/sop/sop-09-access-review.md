# SOP-09 - Access Review

| | |
|---|---|
| **Decisions** | DEC-021 |
| **Related SOPs** | [SOP-07 Identity Lifecycle](sop-07-identity-lifecycle.md), [SOP-10 Device Lifecycle](sop-10-operator-device-lifecycle.md), [SOP-13 Security Exception Management](sop-13-security-exception-management.md) |

## Purpose
Catch access that should have been revoked but wasn't, and exceptions that have outlived their justification.

## Trigger
Every 90 days, per identity/customer assignment (recurring, not ad hoc).

## Responsibilities
- **Identity Operator** - runs the review.
- **Independent reviewer** - confirms findings, distinct from the person whose access is reviewed.

## Prerequisites
Current roster of identities, group memberships, PIM eligibility, device registrations, and active exceptions.

## Workflow

```mermaid
flowchart TD
  Start[90-day cycle starts] --> Pull[Pull current identities, eligibility, devices, exceptions]
  Pull --> Compare[Compare against active assignments/need]
  Compare --> Flag{Still needed?}
  Flag -->|Yes| Keep[Retain, document]
  Flag -->|No| Remove[Remove access / revoke eligibility / expire exception]
  Remove --> Record[Document result]
  Keep --> Record
```

## Security Controls
Every identity, privilege, and exception is reviewed - not a sample. Results are documented regardless of outcome, including "no change needed" (DEC-021).

## Validation
Reviewer is independent of the identity being reviewed. Removed access is confirmed actually revoked (cross-check with [SOP-07](sop-07-identity-lifecycle.md)), not just flagged.

## Recovery
Any access found that should have been removed earlier is treated as a gap in SOP-07/SOP-10 execution - log it, don't just fix it silently.

## Evidence
Review roster, findings per identity, removal confirmations, dated sign-off.

## References
[`../decisions.md`](../decisions.md) DEC-021; [`../architecture/identity-access.md`](../architecture/identity-access.md).
