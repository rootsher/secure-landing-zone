# SOP-18 - Infrastructure Drift Management

| | |
|---|---|
| **Decisions** | DEC-068 |
| **Related SOPs** | [SOP-05 Change Management](sop-05-change-management.md), [SOP-11 Emergency Access](sop-11-emergency-access-recovery.md) |

## Purpose
Detect, assess, and resolve drift between Terraform desired state and actual Azure resources - without ever auto-applying blindly.

## Trigger
Scheduled drift detection (at least every 24 hours), or a suspected manual/emergency change.

## Responsibilities
- **Automated detection** - runs `plan` against each deployment unit's state on schedule.
- **Platform Operator** - assesses every detected diff.

## Prerequisites
Drift detection runs against every deployment unit's state independently (DEC-065) - not a single combined check.

## Workflow

```mermaid
flowchart TD
  Schedule[Scheduled check - every 24h minimum] --> Plan[Run plan per deployment unit]
  Plan --> Diff{Diff found?}
  Diff -->|No| Done[No action]
  Diff -->|Yes| Notify[Notify + assess]
  Notify --> Source{Expected or unexpected?}
  Source -->|Expected emergency change| Reconcile[Reconcile into Terraform via change management]
  Source -->|Unexpected| Investigate[Investigate as potential incident]
  Reconcile --> Verify[Verify drift cleared]
  Investigate --> Verify
```

## Security Controls
Terraform `apply` is never run unconditionally against detected drift (DEC-068) - a human assesses every diff first. Azure Policy's own remediation mechanism may run automatically **only** for policy-governed remediation specifically approved as such - this is not a general license for auto-apply.

## Validation
After reconciliation, confirm the next drift check shows no diff - drift isn't considered closed until it's actually verified cleared.

## Recovery
Unexpected drift with no known legitimate cause is treated as a potential security incident, not just an operational cleanup - escalate to [SOP-14](sop-14-security-incident-response.md) if the source can't be identified.

## Evidence
Scheduled check logs, diff record, assessment notes, reconciliation change record, post-reconciliation verification.

## References
[`../decisions.md`](../decisions.md) DEC-068; [`../architecture/automation-repos.md`](../architecture/automation-repos.md).
