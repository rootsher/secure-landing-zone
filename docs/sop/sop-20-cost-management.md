# SOP-20 - Cost Management

| | |
|---|---|
| **Decisions** | DEC-059 |
| **Related SOPs** | [SOP-03 Subscription Vending](sop-03-subscription-vending.md), [SOP-06 Resource Decommissioning](sop-06-resource-decommissioning.md) |

## Purpose
Keep cost visible and attributable per subscription, without implying a hard spending cap this framework does not enforce.

## Trigger
Monthly review cadence, or a budget alert firing at 80%/100% actual or 100% forecast.

## Responsibilities
- **Account owner** - reviews monthly.
- **Platform Operator** - investigates alerts and Advisor recommendations.

## Prerequisites
Budget is created per subscription at vending time (DEC-059, [SOP-03](sop-03-subscription-vending.md)), attributable by subscription and the mandatory `workload`/`environment` tags.

## Workflow

```mermaid
flowchart LR
  Budget[Per-subscription budget set at vending] --> Monitor[Continuous monitoring]
  Monitor --> Alert{Threshold hit?}
  Alert -->|80%/100% actual or 100% forecast| Notify[Alert fires - owner notified]
  Notify --> Investigate[Investigate: expected growth or anomaly?]
  Investigate --> Action[Optimize / adjust budget / escalate to customer]
  Monitor --> Monthly[Monthly review + Advisor]
  Monthly --> Action
```

## Security Controls
Budgets are **not** hard spending caps - no automatic resource shutdown occurs on breach (DEC-059). This must be communicated to the customer explicitly so a budget alert is never mistaken for a safety stop.

## Validation
Confirm cost is attributable to the correct subscription and tags before escalating an anomaly - misattributed cost is a tagging gap, not necessarily a real anomaly.

## Recovery
If an anomaly is confirmed (e.g. runaway resource), escalate through [SOP-05 Change Management](sop-05-change-management.md) for remediation - cost management itself does not take remediating action.

## Evidence
Budget configuration, alert history, monthly review notes, Advisor recommendations actioned or explicitly declined.

## References
[`../decisions.md`](../decisions.md) DEC-059; [`../architecture/security-management.md`](../architecture/security-management.md).
