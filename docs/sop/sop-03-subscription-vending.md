# SOP-03 - Subscription Vending

| | |
|---|---|
| **Decisions** | DEC-022, 024-026, 059, 067, 071, 079, 080 |
| **Related SOPs** | [SOP-02 Bootstrap](sop-02-landing-zone-bootstrap.md), [SOP-04 Infrastructure Request](sop-04-infrastructure-request.md) |
| **Blocking validation** | TBD-008 - least-privilege Vending identity must pass negative tests |

## Purpose
Deliver a fully governed workload subscription - network, identity, policy, budget, state - ready for a Workload Landing Zone (WLZ) to build on.

## Trigger
An approved workload/environment request (from SOP-04) needs a new or onboarded subscription.

## Responsibilities
- **Governance Operator** - confirms Management Group placement.
- **Platform Operator** - runs the Vending automation.
- **Central Vending automation identity** - performs the actual provisioning (DEC-066).

## Prerequisites
- PLZ deployed (SOP-02) with IPAM pools, hub, and policy catalog in place.
- Request includes: workload ID, environment, target archetype, region, address-space need, budget, access requirements, approval reference.

## Workflow

```mermaid
flowchart LR
  Req[Validated request] --> Create[Create or onboard subscription]
  Create --> Place[Place in matching archetype MG]
  Place --> Net[Allocate VNet space from IPAM pool; spoke + peering + base routing]
  Net --> RBAC[Provision RBAC + WLZ automation identity]
  RBAC --> Sec[Apply Defender/logging/policy baseline]
  Sec --> Budget[Create budget + mandatory tags]
  Budget --> State[Create dedicated WLZ state container]
  State --> Handover[Validate foundation; produce handover evidence]
```

## Security Controls
- Vending identity cannot self-escalate, cannot grant itself broader scope, and cannot access another customer's resources (DEC-066, 079).
- No default `Contributor` grant at a scope containing vending-owned resources (DEC-079) - built-in roles sized to actual need.
- WLZ automation identity, once created, cannot modify vending-owned foundation or its own role assignment.

## Validation
- Negative test: confirm the WLZ identity **cannot** change central routes/firewall rules, modify governance, or escalate its own privilege (TBD-008) - a successful deployment alone is not sufficient evidence.
- Confirm policy assignment at the new subscription is actually enforcing (not merely assigned) before handover.

## Recovery
If vending fails partway, do not retry blindly - check for partially created resources (especially RBAC/identity) before re-running, to avoid duplicate or orphaned automation identities.

## Evidence
Request reference, subscription ID, Management Group placement, allocated address space, RBAC/identity record, budget/tag confirmation, state container reference, negative-test result, handover sign-off.

## References
[`../decisions.md`](../decisions.md) DEC-022/024-026/059/067/071/079/080; [`../architecture/automation-repos.md`](../architecture/automation-repos.md) §Subscription vending contract; [`../validation.md`](../validation.md) TBD-008, TBD-009.
