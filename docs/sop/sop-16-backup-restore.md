# SOP-16 - Backup & Restore

| | |
|---|---|
| **Decisions** | DEC-054 |
| **Related SOPs** | [SOP-15 Operational Incident Management](sop-15-operational-incident-management.md), [SOP-17 Terraform State Recovery](sop-17-terraform-state-recovery.md) |

## Purpose
Ensure data that actually needs restore capability has it, verified by test - not assumed because a backup job runs.

## Trigger
A new data store requiring restore capability is identified; or a scheduled/periodic restore test is due; or a real data-loss event occurs.

## Responsibilities
- **Platform Operator** - configures native backup and runs restore tests.
- **Customer** - defines the business RPO/RTO requirement.

## Prerequisites
RPO/RTO requirement is defined with the customer (DEC-054) - this framework sets no default.

## Workflow

```mermaid
flowchart TD
  Identify[Identify data requiring restore] --> Configure[Configure native backup + protection settings]
  Configure --> Test[Periodic restore test]
  Test --> Meets{Meets RPO/RTO?}
  Meets -->|Yes| Document[Document evidence]
  Meets -->|No| Adjust[Adjust backup config / escalate]
  Adjust --> Test
```

## Security Controls
Backup data itself is protected (soft-delete/immutability where the service supports it) so a backup cannot be deleted by the same path that deleted the primary data.

## Validation
A restore test must actually complete a restore and verify data integrity - a backup job reporting "success" is not itself validation.

## Recovery
On a real data-loss event, restore from the most recent validated backup; if RPO/RTO cannot be met, this is escalated to the customer immediately, not discovered after the fact.

## Evidence
RPO/RTO agreement, backup configuration record, restore-test results with timestamps, real-incident restore record if applicable.

## References
[`../decisions.md`](../decisions.md) DEC-054; [`../architecture/security-management.md`](../architecture/security-management.md).
