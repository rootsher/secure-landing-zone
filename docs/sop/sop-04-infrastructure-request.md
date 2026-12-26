# SOP-04 - Infrastructure Request

| | |
|---|---|
| **Decisions** | DEC-004, 006, 008 |
| **Related SOPs** | [SOP-03 Subscription Vending](sop-03-subscription-vending.md), [SOP-05 Change Management](sop-05-change-management.md) |

## Purpose
Give workload teams a controlled path to request infrastructure, without granting them direct infrastructure-change rights.

## Trigger
A workload team needs new or changed infrastructure that it cannot provision itself (DEC-008).

## Responsibilities
- **Workload team** - submits the request with business justification.
- **Platform Operator** - assesses, designs, and implements.
- **Security Operator** - reviews security impact where relevant.

## Prerequisites
Workload subscription exists (via SOP-03) or the request is itself for a new subscription.

## Workflow

```mermaid
flowchart LR
  Req[Team request] --> Assess[Assess requirements + security impact]
  Assess --> Design[Design within approved baseline]
  Design --> Exec[Controlled execution via Terraform]
  Exec --> Validate[Validate against request]
  Validate --> Handover[Hand over to team]
```

## Security Controls
Workload teams never gain direct infrastructure-change rights through this process (DEC-008) - all execution is by the Platform Operator via Terraform. Any request implying a baseline exception routes through [SOP-13](sop-13-security-exception-management.md) instead of being silently accommodated.

## Validation
Delivered infrastructure matches the request's stated requirements and the mandatory baseline (tags, policy, logging) before handover.

## Recovery
If a requested change cannot be safely implemented within the baseline, the request is declined or redirected to [SOP-13](sop-13-security-exception-management.md) - never implemented with a silent weakening of a control.

## Evidence
Request record, assessment notes, implementation change record (linked to [SOP-05](sop-05-change-management.md)), validation result, handover confirmation.

## References
[`../decisions.md`](../decisions.md) DEC-004/006/008.
