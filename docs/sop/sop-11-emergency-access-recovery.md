# SOP-11 - Emergency Access & Recovery

| | |
|---|---|
| **Decisions** | DEC-012, 077 |
| **Blocking validation** | TBD-006 - must pass before this SOP's recovery claims are relied on |

## Purpose
Use break-glass access safely when standard access (VPN/device/CA/PIM) is unavailable or compromised, and restore standard controls afterward with full audit.

## Trigger
Standard access path is unavailable (VPN, CA, device, or PIM failure) **or** a genuine emergency requiring immediate elevated access.

## Responsibilities
- **Account custodian** (customer or company, per the specific break-glass account) - initiates use.
- **Identity Operator** - monitors the mandatory sign-in alert and leads recovery afterward.

## Prerequisites
Break-glass accounts exist, are phishing-resistant, and have been tested within the last testing cycle (DEC-012).

## Workflow

```mermaid
flowchart TD
  Fail[Standard path unavailable / emergency declared] --> Use[Use break-glass account - independent of VPN/CA/PIM]
  Use --> Alert[Sign-in alert fires automatically]
  Alert --> Elevate[Global Admin elevation - control plane only]
  Elevate --> Act[Perform minimum necessary recovery action]
  Act --> Revoke[Revoke elevation]
  Revoke --> Restore[Restore VPN/CA/backend/device controls]
  Restore --> Audit[Full audit record + post-use review]
```

## Security Controls
Exactly two accounts per customer, independent of VPN/standard CA/PIM, phishing-resistant, sign-in-alerted on every use (DEC-012). No additional emergency infrastructure is introduced (DEC-077). Global Administrator elevation recovers the **Azure control plane**, not automatic resource/data-plane access - these are separate claims (TBD-006); do not assume one implies the other during recovery.

## Validation
Each break-glass account is tested periodically (90-day interval suggested) without waiting for a real emergency. Test explicitly covers: loss of VPN, loss of firewall, loss of CA, loss of device/FIDO2 key, and loss of backend reachability - one at a time (TBD-006).

## Recovery
After use: revoke any elevation granted, confirm standard controls (VPN, CA, backend private access) are fully restored, and conduct a post-use review even if the use was legitimate and successful.

## Evidence
Sign-in alert record, elevation grant/revocation timestamps, action log during elevated access, post-use review, periodic test results.

## References
[`../decisions.md`](../decisions.md) DEC-012/077; [`../validation.md`](../validation.md) TBD-006; [`../architecture/identity-access.md`](../architecture/identity-access.md).
