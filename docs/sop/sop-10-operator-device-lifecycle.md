# SOP-10 - Operator Device Lifecycle

| | |
|---|---|
| **Decisions** | DEC-014, 074 |
| **Related SOPs** | [SOP-07 Identity Lifecycle](sop-07-identity-lifecycle.md), [SOP-09 Access Review](sop-09-access-review.md) |
| **Blocking-adjacent validation** | TBD-003 |

## Purpose
Control device registration/approval for operator access, without claiming an MDM/Intune compliance posture this framework does not provide.

## Trigger
A new operator device needs registration, a device is replaced, or a device is lost/compromised.

## Responsibilities
- **Identity Operator** - registers/approves/revokes device identity centrally in our Entra tenant.
- **Operator** - reports loss/compromise immediately.

## Prerequisites
Device identity registration is centrally controlled in our tenant (DEC-074) - never self-registered without approval.

## Workflow

```mermaid
flowchart LR
  New[New device] --> Register[Register device ID centrally]
  Register --> Approve[Approve - CA device filter + cross-tenant access]
  Approve --> Active[Active for operator use]
  Active -->|Lost/compromised| Revoke[Immediate revoke]
  Active -->|90-day review| Reconfirm[Reconfirm or revoke]
```

## Security Controls
Device identity is approved centrally, never customer-side self-service (DEC-074). This process asserts device **identity**, not device compliance/posture - never describe it to a customer as an MDM/Intune-equivalent control (DEC-014).

## Validation
Confirm the device claim actually propagates and is enforced for every required client type (browser, CLI, PowerShell, VPN client) before relying on it for a given operator (TBD-003) - do not assume cross-tenant MFA success implies device-ID enforcement.

## Recovery
On loss/compromise report, revoke the device ID immediately and force re-authentication of any active session tied to it; treat as a security incident if there's any sign of actual misuse ([SOP-14](sop-14-security-incident-response.md)).

## Evidence
Registration/approval record, revocation timestamp on loss, 90-day review confirmation.

## References
[`../decisions.md`](../decisions.md) DEC-014/074; [`../validation.md`](../validation.md) TBD-003; [`../architecture/identity-access.md`](../architecture/identity-access.md).
