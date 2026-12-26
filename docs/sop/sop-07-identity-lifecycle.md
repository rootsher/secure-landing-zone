# SOP-07 - Identity Lifecycle

| | |
|---|---|
| **Decisions** | DEC-013, 020, 021 |
| **Related SOPs** | [SOP-08 PIM](sop-08-privileged-access-management.md), [SOP-09 Access Review](sop-09-access-review.md), [SOP-10 Device Lifecycle](sop-10-operator-device-lifecycle.md) |

## Purpose
Control the full Joiner/Mover/Leaver (JML) cycle for both human operators and non-human automation identities.

## Trigger
An operator joins/changes assignment/leaves, or a new automation identity is needed for a deployment unit.

## Responsibilities
- **Identity Operator** - executes onboarding/offboarding.
- **Company leadership** - approves new operator assignments.

## Prerequisites
Role class and customer assignment are defined before any account is created (DEC-018).

## Workflow

```mermaid
flowchart LR
  subgraph Human
    J[Joiner: create named account, assign eligible groups, register device] --> M[Mover: reassign customer/role, re-register where needed]
    M --> L[Leaver: revoke all eligibility immediately]
  end
  subgraph NonHuman
    C[Create: one identity per deployment unit, secretless] --> U[Update: scope changes via change management]
    U --> D[Decommission: tied to deployment unit retirement]
  end
```

## Security Controls
Offboarding is **immediate**, not batched (DEC-013). Non-human identity credentials are never human credentials repurposed (DEC-020) - each deployment unit gets its own identity from creation, never a shared one.

## Validation
Confirm a leaver's access is fully revoked (groups, PIM eligibility, device registration, B2B guest status) within the same business day, not just "eventually."

## Recovery
If an offboarding step is missed, it is caught by [SOP-09 Access Review](sop-09-access-review.md) at the latest - but is not meant to rely on that 90-day cycle as the primary control.

## Evidence
Account creation/change/removal record, eligibility-group membership change log, device registration/removal record, leaver revocation timestamp.

## References
[`../decisions.md`](../decisions.md) DEC-013/020/021; [`../architecture/identity-access.md`](../architecture/identity-access.md).
