# Identity and access management

Decisions: DEC-010-021, DEC-074-077. Full text in [`../decisions.md`](../decisions.md). Technical validation: TBD-002, TBD-003, TBD-004, TBD-005 in [`../validation.md`](../validation.md).

## Identity trust diagram

```mermaid
flowchart TD
  subgraph Ours[Our Entra tenant]
    OP[Named operator accounts]
    BG1[Break-glass account 1 - ours]
  end
  subgraph Cust[Customer Entra tenant]
    BG2[Break-glass account 2 - customer custody, customer-owned]
    WU[Workload team named users]
  end
  OP -->|B2B Guest, PIM eligible| Cust
  OP -->|FIDO2 + Conditional Access + Device ID| VPN[Customer VPN - static egress IP]
  VPN --> AZ[Customer Azure estate]
  BG1 -.->|independent of VPN/CA/PIM| AZ
  BG2 -.->|independent of VPN/CA/PIM| AZ
  WU -->|named identity, MFA, CA| AZ
```

## Three access paths (DEC-077) - and no fourth

| Path | Used for | Independent of |
|---|---|---|
| Temporary Bootstrap | Initial customer setup only, see [`automation-repos.md`](automation-repos.md) | Standard CA/PIM (still audited, still time-bound) |
| Standard | Day-to-day operator work | - (requires VPN + device + FIDO2 + CA + PIM) |
| Emergency | Break-glass recovery only | VPN, standard CA, PIM |

No additional emergency infrastructure exists. Adding a fourth path is an architecture change requiring new approval.

## Device and location enforcement - what is actually asserted

Per DEC-015, device/location requirements combine: FIDO2 YubiKey, a centrally managed Device ID, Conditional Access, no legacy auth, cross-tenant MFA trust, approved enrollment, **and** both IP and geographic restriction.

**This is a point-in-time assertion, not continuous per-request enforcement.** Sequence:

```mermaid
sequenceDiagram
  participant Op as Operator
  participant Geo as Geographic check
  participant VPN as Customer VPN
  participant CA as Conditional Access
  participant Az as Azure / Entra
  Op->>Geo: Physical location checked BEFORE VPN connects
  Geo->>VPN: Allowed location only
  Op->>VPN: Establish tunnel (static egress IP)
  VPN->>CA: Post-VPN traffic now shows VPN egress location
  CA->>Az: Token issued/re-evaluated against egress IP + device ID
  Note over CA,Az: CA sees the VPN's egress location, not the operator's true location, from this point on.
```

Document this distinction explicitly wherever this model is described to a customer: Conditional Access evaluated after VPN connection is checking the **tunnel's** location/IP, not the operator's physical location a second time. Device-ID claim propagation across every required client (browser, CLI, PowerShell, VPN client) for B2B guests without Intune is **Validation Required** - TBD-003.

## PIM activation model (DEC-016-019, 076)

| Role class | Activation | Max duration | Approval |
|---|---|---|---|
| Standard | Self-service | 4 hours | MFA + justification + ticket |
| Critical | Eligible, requires approval | 1 hour | Independent "four eyes" approver + MFA + justification + ticket |

Classification is by **actual privilege**, not title: identity/privileged-access/governance/RBAC administration = critical; platform/workload = standard unless an escalation path exists; security roles = risk-based. Access is granted via Entra groups (PIM-eligible), never direct assignment, except documented emergency/technical exceptions (DEC-017). Even where only one operator is assigned to a customer, an **independent approver must still exist** - e.g. a second operator from a different assignment, or a company-level approver - a single-operator customer never becomes self-approving (DEC-076).

```mermaid
flowchart LR
  G[Entra group - PIM eligible] --> S{Role class?}
  S -->|Standard| A1[Self-activate, max 4h]
  S -->|Critical| A2[Request activation]
  A2 --> AP[Independent approver]
  AP -->|approved| A3[Active, max 1h]
  A1 --> AU[Audited: MFA + justification + ticket]
  A3 --> AU
```

No permanently active human privilege exists outside break-glass accounts.

## Non-human identity (DEC-020)

Secretless by default: Managed Identity inside Azure, OIDC federation for external automation. One identity per responsibility, per environment, per customer. Certificate/secret is a documented, justified exception only - never a default. Full mapping of which identity owns which deployment unit: [`automation-repos.md`](automation-repos.md).

## Joiner/Mover/Leaver and review (DEC-013, 021)

Every identity - human and non-human - goes through JML. All identities, privileges, and exceptions are reviewed every 90 days with documented results ([SOP-09](../sop/sop-09-access-review.md)). Offboarding is immediate (DEC-013, [SOP-07](../sop/sop-07-identity-lifecycle.md)). Device registrations follow the same 90-day review cadence (DEC-074, [SOP-10](../sop/sop-10-operator-device-lifecycle.md)).

## Emergency access (DEC-012)

At least two native `onmicrosoft.com` accounts per customer: permanently active Global Administrator, phishing-resistant auth, excluded from standard CA/VPN, sign-in-alerted, periodically tested. One in customer custody, one in ours - **both customer-owned**. An analogous pair exists in our own tenant. Recovery via elevated access, and removal of that elevation afterward, is documented per use in [SOP-11](../sop/sop-11-emergency-access-recovery.md). Global Administrator elevation recovers the **Azure control plane**, not automatic resource/data-plane access - do not conflate the two when documenting a recovery (TBD-006).

## Licensing (DEC-075, TBD-004)

Entra ID P2 for privileged operators, P1 for standard internal users, appropriate External ID licensing for B2B guests - per user, not blanket. Existing entitlements are used first. Verify actual license assignment, MAU-based guest billing where applicable, and approver/reviewer licensing at each customer onboarding - current prices and exact feature gating are **not normative** in this document (see [`../references.md`](../references.md)).

## What is explicitly not claimed

A successful B2B sign-in or a cross-tenant MFA claim does **not** by itself prove phishing resistance or an exact device-ID match - these are separate, individually validated claims (TBD-003). Device registration is identity, not compliance/posture (DEC-014, 074) - this framework makes no MDM/Intune claim.
