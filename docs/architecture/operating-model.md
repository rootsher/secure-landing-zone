# Operating model

Decisions: DEC-001-009, DEC-002, DEC-071, DEC-075. Full text in [`../decisions.md`](../decisions.md).

## Tenant and trust model

```mermaid
flowchart LR
  G[Google Workspace - our daily identity] --- O[Our company]
  O --> T[Our Entra tenant - named operator identities]
  T -->|B2B Guest| A[Customer A Entra tenant]
  T -->|B2B Guest| B[Customer B Entra tenant]
  A --> PA[Customer A Azure estate]
  B --> PB[Customer B Azure estate]
  WA[Customer A workload teams] -->|requests| O
  WA -->|authorized consumption| PA
```

- Our **daily** corporate identity is Google Workspace - never used for Azure administration.
- Operator admin accounts are **named, dedicated identities in our own Entra tenant**, never aliases of a Workspace account.
- Each customer is reached as an **Entra B2B Guest**, authorized independently per customer (DEC-010).
- Azure Lighthouse, where used, is additive delegation convenience only - it never substitutes for the Entra/Management-Group/custom-role access model above (DEC-010).
- The customer's own business IdP is untouched by this model (DEC-011) - we never become the customer's primary IdP.

## Ownership vs. delegated responsibility

| Plane | Customer owns | Our company owns (delegated) | Workload team |
|---|---|---|---|
| Billing | Agreement, payment, invoices | Cost/budget monitoring, least-delegated provisioning rights | - |
| Identity (customer tenant) | The tenant itself, its own IdP | Operator B2B access, role/group design | Named user accounts only |
| Resources | Subscriptions, data, resources | Architecture, provisioning, security, governance | Requests, consumption |
| Applications | - | - | Design, delivery, approved GitOps |

**Covered ≠ compliant**: this matrix describes designed responsibility boundaries, not a signed legal agreement - the actual contract is a business artifact outside this repository.

## Human vs. workload identity

| | Human | Non-human |
|---|---|---|
| Lives in | Our Entra tenant (operators) or customer tenant (workload users) | Managed Identity / OIDC federation, scoped per deployment unit (DEC-020) |
| Authenticates with | FIDO2 YubiKey, Conditional Access, PIM (DEC-015, 016) | Secretless federation; certificate/secret only as a documented exception |
| Reviewed | Every 90 days (DEC-021, [SOP-09](../sop/sop-09-access-review.md)) | Lifecycle tied to its owning deployment unit (DEC-066) |

## Role/scope matrix (logical role classes)

Per DEC-018, these are **logical** groupings - map to actual Azure/Entra built-in roles at implementation time, not literal role names here.

| Logical role class | Typical scope | PIM class (DEC-076) |
|---|---|---|
| Identity Operator | Entra roles, cross-tenant settings, device registration | Critical |
| Governance Operator | Management Group policy, RBAC administration | Critical |
| Platform Operator | Connectivity/Management/Security/Identity subscription resources | Standard (unless escalation capability present) |
| Security Operator | Defender, Sentinel, policy exemptions | Risk-based |
| Workload Consumer | Workload subscription, approved services only | Standard |
| Sandbox User | Sandbox subscription only | Standard |
| Reader / Auditor | Read-only, any scope | Standard |

## Customer isolation

- Separate automation identities, separate state containers, separate Log Analytics data per customer (DEC-065, 066, 047).
- No shared multi-customer credential or state, ever (DEC-061).
- Emergency/break-glass accounts exist **per customer**, not shared across customers (DEC-012).

## Privilege classes and access lifecycle

```mermaid
flowchart LR
  J[Joiner - operator onboarded] --> E[Eligible roles assigned via groups]
  E --> A[PIM activation - standard 4h / critical 1h]
  A --> R[Access reviewed every 90 days]
  R -->|still needed| E
  R -->|not needed| L[Leaver - immediate offboarding]
  L --> X[All eligibility revoked]
```

Full mechanics: [`identity-access.md`](identity-access.md). SOP: [SOP-07 Identity Lifecycle](../sop/sop-07-identity-lifecycle.md), [SOP-01 Customer Onboarding](../sop/sop-01-customer-onboarding.md).

## Emergency custody and approval paths

Two break-glass accounts per customer - one in customer custody, one in ours, both customer-owned (DEC-012). Three total access paths exist and no more (DEC-077): temporary Bootstrap, standard (VPN + device + FIDO2 + CA + PIM), and Emergency (independent of all of the above). Detail: [`identity-access.md`](identity-access.md), [SOP-11](../sop/sop-11-emergency-access-recovery.md).

## Sandbox exception

A sandbox subscription is optional (DEC-009): isolated from trusted networks and production data, restricted resource types/SKUs/regions, cost alerting (not a hard cap), no privilege-escalation or policy-bypass path, defined cleanup, and the same baseline security/audit as any other subscription. It is the **only** case where a workload team may make infrastructure changes directly (DEC-008).

## What this model explicitly does not cover

Endpoint management/MDM, full ITSM, application SDLC, and a staffed SOC are out of scope (see root [`README.md`](../../README.md#non-goals)). Device *registration* is covered (DEC-074); device *compliance/posture* is not - do not conflate the two when describing this model to a customer.
