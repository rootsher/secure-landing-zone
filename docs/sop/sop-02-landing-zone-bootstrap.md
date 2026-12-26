# SOP-02 - Landing Zone Bootstrap

| | |
|---|---|
| **Decisions** | DEC-062-066, 078 |
| **Related SOPs** | [SOP-01 Customer Onboarding](sop-01-customer-onboarding.md), [SOP-03 Subscription Vending](sop-03-subscription-vending.md), [SOP-17 State Recovery](sop-17-terraform-state-recovery.md) |
| **Blocking validation** | TBD-006 - circular-lockout check must pass before this SOP is relied on in production |

## Purpose
Stand up the state backend, automation identities, and Platform Landing Zone (PLZ) for a customer, following **Bootstrap Once, Maintain as Code**.

## Trigger
Customer onboarding (SOP-01) is complete and validated.

## Responsibilities
- **Platform Operator** - executes bootstrap steps.
- **Identity Operator** - provisions initial automation identities.
- **Independent approver** - confirms each privilege-granting step per DEC-076.

## Prerequisites
- Customer onboarded (SOP-01) with break-glass accounts tested.
- Existing Management subscription identified for onboarding (DEC-062) - never recreated.

## Workflow

```mermaid
flowchart TD
  A[Manual prerequisites: tenant, billing, emergency identities, Management subscription] --> B[Initial privileged Terraform run - protected local state]
  B --> C[Create backend storage account + bootstrap prerequisites]
  C --> D[Migrate state to backend]
  D --> E[Create automation identities and scoped permissions]
  E --> F[Deploy PLZ: governance, connectivity, management, security, identity]
  F --> G[Verify private access; enforce final CA and backend restrictions]
  G --> H[Revoke temporary access; securely remove local state]
  H --> I[Hand off to Subscription Vending - SOP-03]
```

## Security Controls
- Any temporary backend-access exception during bootstrap is approved, scoped, time-bound, monitored, and explicitly removed in step H (DEC-063, 064).
- Public access to the backend is never treated as steady state - verified reachable privately before being enforced as the only path (step G).
- Automation identities are secretless and scoped to their own deployment unit from creation (DEC-066).

## Validation
- Step G is a hard gate: do not proceed to step H until private reachability is **actually tested** from the real automation execution environment, not assumed.
- Confirm no circular dependency exists between VPN/CA enforcement and backend reachability (TBD-006) before declaring bootstrap production-ready.

## Recovery
If bootstrap fails after state migration (step D) but before PLZ completion (step F), do not re-run from step B - diagnose state via [SOP-17](sop-17-terraform-state-recovery.md) and resume from the failed step.

## Evidence
Backend configuration record, automation identity list with scopes, private-reachability test result, temporary-access revocation record, local-state secure-deletion confirmation.

## References
[`../decisions.md`](../decisions.md) DEC-062-066/078; [`../validation.md`](../validation.md) TBD-006, TBD-007; [`../architecture/automation-repos.md`](../architecture/automation-repos.md).
