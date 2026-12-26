# SOP-06 - Resource Decommissioning

| | |
|---|---|
| **Decisions** | DEC-023 |
| **Related SOPs** | [SOP-07 Identity Lifecycle](sop-07-identity-lifecycle.md), [SOP-20 Cost Management](sop-20-cost-management.md) |

## Purpose
Retire a subscription or resource set safely - data retained as required, access removed, cost actually stopped.

## Trigger
A workload, environment, or entire customer engagement ends.

## Responsibilities
- **Platform Operator** - executes the sequence.
- **Identity Operator** - removes associated access.
- **Account owner** - confirms retention requirement and final cost closure.

## Prerequisites
Retention requirement for any data is confirmed with the customer before deletion.

## Workflow

```mermaid
flowchart TD
  Trigger[Decommission triggered] --> MG[Move subscription to restrictive/Decommissioned MG]
  MG --> Deps[Assess dependencies - peering, DNS, shared resources]
  Deps --> Archive[Archive data per retention requirement]
  Archive --> Access[Remove access: RBAC, B2B, automation identities]
  Access --> IPAM[Release IPAM allocation]
  IPAM --> Cost[Verify cost actually stopped - not just moved]
  Cost --> CancelDelete[Cancel or delete subscription]
```

## Security Controls
Moving a subscription to the `Decommissioned` Management Group is a governance step only - it does **not** stop cost accrual by itself (DEC-023); cost cancellation is a separate, explicitly verified step. Access removal happens before, not after, final deletion.

## Validation
Confirm no other subscription/spoke still depends on the decommissioned resource (peering, shared DNS zone, shared firewall rule) before deletion.

## Recovery
If dependencies are found mid-process, halt and resolve them via [SOP-05 Change Management](sop-05-change-management.md) before continuing decommissioning.

## Evidence
Dependency assessment, data archive confirmation, access-removal record, IPAM release confirmation, final cost-stopped confirmation, cancellation/deletion record.

## References
[`../decisions.md`](../decisions.md) DEC-023; [`../architecture/resource-organization.md`](../architecture/resource-organization.md).
