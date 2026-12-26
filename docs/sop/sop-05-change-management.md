# SOP-05 - Change Management

| | |
|---|---|
| **Decisions** | DEC-007, 068 |
| **Related SOPs** | [SOP-04 Infrastructure Request](sop-04-infrastructure-request.md), [SOP-18 Drift Management](sop-18-infrastructure-drift-management.md) |

## Purpose
Ensure every infrastructure change is risk-assessed, authorized, reversible, and audited before and after execution.

## Trigger
Any planned change to platform or workload infrastructure.

## Responsibilities
- **Change requester** (Platform Operator or Vending automation) - proposes the change.
- **Independent reviewer** - assesses risk and blast radius.
- **Approver** - authorizes per DEC-076 PIM rules where a privileged role is required.

## Prerequisites
Change is expressed as a Terraform plan (or equivalent declarative diff) against the owning deployment unit's state (DEC-065).

## Workflow

```mermaid
flowchart TD
  Propose[Propose change - Terraform plan] --> Risk[Assess risk / blast radius / availability impact]
  Risk --> Stage{Risk level}
  Stage -->|Low| Exec[Execute]
  Stage -->|High| Review[Independent review + approval]
  Review --> Exec
  Exec --> Test[Post-change validation]
  Test -->|pass| Close[Close with evidence]
  Test -->|fail| Rollback[Rollback / recovery]
  Rollback --> Close
```

## Security Controls
Every change has a defined rollback/recovery path **before** execution, not improvised after a failure. Blast radius is assessed against the "One Resource, One State" boundary (DEC-065) - a change should not require touching an unrelated state unexpectedly.

## Validation
Post-change validation confirms the actual resulting state matches the plan, not just that `apply` exited successfully.

## Recovery
Rollback uses the previous Terraform state version or a corrective plan - never a manual console change that isn't reconciled back into Terraform (DEC-060). Emergency manual changes made outside this process are reconciled via [SOP-18](sop-18-infrastructure-drift-management.md).

## Evidence
Plan output, risk assessment, approval record, execution log, post-change validation result, rollback record if used.

## References
[`../decisions.md`](../decisions.md) DEC-007/068.
