# SOP-13 - Security Exception Management

| | |
|---|---|
| **Decisions** | DEC-050 |
| **Related SOPs** | [SOP-09 Access Review](sop-09-access-review.md), [SOP-19 Policy Lifecycle](sop-19-policy-lifecycle-management.md) |

## Purpose
Allow a genuine, justified deviation from the mandatory baseline - time-bound, scoped, and reviewed - instead of either a silent weakening of a control or an outright blocked request.

## Trigger
A requirement cannot be met within the strict minimal baseline, and a compensating approach is proposed.

## Responsibilities
- **Requester** - justifies the exception and proposes compensating controls.
- **Independent approver** - approves scope, owner, and expiry.

## Prerequisites
The exception request names the specific decision(s) it deviates from and a concrete expiry/reapproval date.

## Workflow

```mermaid
flowchart TD
  Req[Exception request: justification + risk + compensating controls] --> Review[Independent review]
  Review -->|approved| Implement[Implement - Azure Policy exemption where applicable]
  Review -->|denied| Reject[Rejected - baseline stands]
  Implement --> Track[Tracked with owner + expiry]
  Track --> Expiry{Expiry reached?}
  Expiry -->|Reapproved| Track
  Expiry -->|Not reapproved| Close[Exception closed - baseline restored]
```

## Security Controls
No exception is open-ended - every one has an explicit scope, owner, approval, and expiry/reapproval date (DEC-050). A baseline requirement is never silently weakened outside this process.

## Validation
Confirm the compensating control actually offsets the specific risk introduced - not just that one exists in the abstract.

## Recovery
An expired, unrenewed exception is treated as a policy violation if the underlying condition still exists - escalate via [SOP-19](sop-19-policy-lifecycle-management.md) for remediation.

## Evidence
Justification, risk assessment, compensating control description, scope, owner, approval record, expiry date, closure record.

## References
[`../decisions.md`](../decisions.md) DEC-050.
