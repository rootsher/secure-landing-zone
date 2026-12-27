# SOP-17 - Terraform State Recovery

| | |
|---|---|
| **Decisions** | DEC-064, 065 |
| **Related SOPs** | [SOP-02 Bootstrap](sop-02-landing-zone-bootstrap.md), [SOP-05 Change Management](sop-05-change-management.md) |
| **Blocking-adjacent validation** | TBD-007 |

## Purpose
Diagnose and recover from a stuck lock, corrupted state, or state loss - without making the situation worse by forcing past a lock that protects an active operation.

## Trigger
A Terraform run fails with a lock error, reports unexpected state drift from corruption, or a state file/version is lost.

## Responsibilities
- **Platform Operator** - diagnoses and leads recovery.
- **Independent approver** - authorizes any forced unlock or state-version restore.

## Prerequisites
Blob versioning and soft-delete are enabled on the state container (DEC-064) - recovery depends on this being true already, not enabled reactively.

## Workflow

```mermaid
flowchart TD
  Fail[Lock error / corruption / loss detected] --> Check[Check for an actually-active operation before anything else]
  Check -->|Active op running| Wait[Wait / coordinate - do not force unlock]
  Check -->|No active op| Diagnose[Diagnose: lock stuck, state corrupted, or state lost]
  Diagnose --> Protect[Protect current state copy before any recovery action]
  Protect --> Restore[Restore prior version from blob versioning, or re-acquire lock]
  Restore --> Reconcile[Reconcile actual resources against restored state]
  Reconcile --> Validate[Plan shows no unexpected diff]
  Validate --> Audit[Audit + close]
```

## Security Controls
**Never force-unlock without first confirming there is no actually active operation** - forcing past a legitimate lock can cause concurrent writes and real corruption. Any state-version restore is independently approved, since it can silently revert recent legitimate changes.

## Validation
After restore, a `plan` must show no unexpected diff against real infrastructure before any `apply` is run - confirm reconciliation worked, don't assume it.

## Recovery
If state is unrecoverable, rebuild it via `import` against real resources, reviewed as a high-risk change under [SOP-05](sop-05-change-management.md) - never by simply re-running `apply` from scratch, which could recreate or orphan resources.

## Evidence
Lock/corruption diagnosis, pre-recovery state snapshot, restore action record, post-restore plan diff (showing no unexpected changes), approval record.

## References
[`../decisions.md`](../decisions.md) DEC-064/065; [`../validation.md`](../validation.md) TBD-007; [`../architecture/automation-repos.md`](../architecture/automation-repos.md).
