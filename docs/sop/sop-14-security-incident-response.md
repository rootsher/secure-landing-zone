# SOP-14 - Security Incident Response

| | |
|---|---|
| **Decisions** | DEC-047 |
| **Related SOPs** | [SOP-11 Emergency Access](sop-11-emergency-access-recovery.md), [SOP-15 Operational Incident Management](sop-15-operational-incident-management.md) |

## Purpose
Respond to a security-relevant detection from Sentinel/Defender consistently, within the explicit limits of what this framework actually provides (no staffed 24×7 SOC).

## Trigger
A Sentinel incident or Defender alert is raised.

## Responsibilities
- **Security Operator** - triages and leads response.
- **Identity/Platform Operators** - execute containment actions in their domain.

## Prerequisites
Sentinel is deployed and ingesting the sources defined in [`../architecture/security-management.md`](../architecture/security-management.md).

## Workflow

```mermaid
flowchart TD
  Detect[Detection: Sentinel incident / Defender alert] --> Triage[Triage: severity + scope]
  Triage --> Contain[Containment - as applicable]
  Contain --> Eradicate[Eradication/recovery - as applicable]
  Eradicate --> Escalate[Escalate if beyond defined response capability]
  Escalate --> Evidence[Preserve evidence]
  Evidence --> Review[Post-incident review]
```

## Security Controls
Per-customer data isolation in Sentinel means containment and investigation for one customer never requires (or risks) touching another customer's data (DEC-047). This process does **not** promise a staffed, continuously-monitored SOC - response timing depends on actual operator availability, which must be set as a customer expectation, not assumed.

## Validation
Confirm the incident scope assessment actually checked the isolation boundary (no cross-customer data exposure) before closing.

## Recovery
Any containment action that changes infrastructure (isolating a resource, revoking an identity) goes through - or is immediately reconciled with - [SOP-05 Change Management](sop-05-change-management.md) so it doesn't become unmanaged drift.

## Evidence
Detection record, triage notes, containment/eradication actions taken, escalation record if applicable, preserved logs/evidence, post-incident review.

## References
[`../decisions.md`](../decisions.md) DEC-047; [`../architecture/security-management.md`](../architecture/security-management.md).
