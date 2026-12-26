# SOP-01 - Customer Onboarding

| | |
|---|---|
| **Decisions** | DEC-002, 010-013, 024, 071, 075 |
| **Related SOPs** | [SOP-02 Bootstrap](sop-02-landing-zone-bootstrap.md), [SOP-07 Identity Lifecycle](sop-07-identity-lifecycle.md) |

## Purpose
Establish a new customer engagement with correct ownership, identity trust, and governance boundaries before any infrastructure work begins.

## Trigger
A new customer engagement is approved commercially.

## Responsibilities
- **Company leadership / account owner** - confirms the commercial agreement and billing delegation scope.
- **Identity Operator** - establishes B2B trust and assigns operators.
- **Platform Operator** - confirms Azure/Entra tenant prerequisites exist.

## Prerequisites
- Customer has (or creates) its own Entra tenant and at least one Azure subscription or billing relationship (DEC-002, 071).
- Customer's business IdP decision is independent of ours (DEC-011) - confirm customer IdP, not ours, governs their standard Azure access.
- Licensing availability confirmed (P1/P2/External ID) per DEC-075 - see [`../validation.md`](../validation.md) TBD-004.

## Workflow

```mermaid
flowchart TD
  A[Commercial agreement signed] --> B[Confirm customer tenant + billing delegation]
  B --> C[Establish B2B trust / cross-tenant access settings]
  C --> D[Create break-glass accounts - DEC-012]
  D --> E[Assign operators - at least one + one independent approver]
  E --> F[Inventory existing estate: greenfield or brownfield]
  F --> G[Record customer-specific inputs: RPO/RTO, CIDR, naming]
  G --> H[Validation gate]
  H --> I[Proceed to Bootstrap - SOP-02]
```

## Security Controls
- No standard operator access is granted before break-glass accounts exist and are verified (DEC-012).
- Independent approver confirmed even for a single-operator assignment (DEC-076).
- Least delegated billing right requested - never broader than the agreement requires (DEC-071).

## Validation
- B2B trust and cross-tenant MFA/device settings tested with a non-privileged test sign-in before any privileged role is assigned.
- Break-glass accounts tested per [SOP-11](sop-11-emergency-access-recovery.md) before relying on them.
- Brownfield inventory confirmed complete before Bootstrap proceeds against an existing estate.

## Recovery
If the engagement is paused or cancelled before Bootstrap, revoke all operator access and B2B trust; do not leave dormant privileged access in a customer tenant.

## Evidence
Signed agreement reference, B2B trust configuration record, operator assignment record, break-glass test result, licensing confirmation, inventory document.

## References
[`../decisions.md`](../decisions.md) DEC-002/010-013/024/071/075; [`../validation.md`](../validation.md) TBD-004.
