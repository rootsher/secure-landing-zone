# Resource organization

Decisions: DEC-022-029. Full text in [`../decisions.md`](../decisions.md).

## Management Group hierarchy

```text
Tenant Root Group
└── Organization Root
    ├── Platform
    │   ├── Connectivity -> sub-connectivity
    │   ├── Management   -> sub-management (bootstrap + monitoring)
    │   ├── Security     -> sub-security
    │   └── Identity     -> sub-identity
    ├── Landing Zones
    │   ├── Corp        (as needed)
    │   ├── Online      (as needed)
    │   └── Local       (optional, Azure Local)
    ├── Sandboxes       (optional, isolated)
    └── Decommissioned  (mandatory)
```

- Management Groups represent **governance archetypes**, not an org chart and not a list of environments.
- "Corp" = corporate shared-routing-domain archetype - does **not** imply an on-premises connection. "Online" does **not** imply public internet exposure.
- Tenant Root stays minimal; common policy is assigned at Organization Root.
- `Local` applicability to a specific Azure Local deployment requires checking current Microsoft guidance at implementation time - it is optional, not assumed.
- Four platform subscriptions are mandatory even if individually empty at first (DEC-024). No fifth bootstrap subscription - bootstrap lives inside Management (DEC-062).

## Policy inheritance

```mermaid
flowchart TD
  Root[Tenant Root Group] --> Org[Organization Root - common policy assigned here]
  Org --> Plat[Platform]
  Org --> LZ[Landing Zones]
  Org --> SB[Sandboxes]
  Org --> Dec[Decommissioned]
  Plat --> Conn[Connectivity sub]
  Plat --> Mgmt[Management sub]
  Plat --> Sec[Security sub]
  Plat --> Id[Identity sub]
  LZ --> Corp[Corp subs]
  LZ --> Online[Online subs]
```

Policy assignments at Organization Root apply to every Management Group below. Archetype-specific policy (e.g. stricter network policy for `Online`) is assigned at that archetype's own Management Group, not duplicated upward. Full policy-as-code design: [`security-management.md`](security-management.md).

## Subscription placement and lifecycle

Workload subscriptions are placed in the archetype that matches their actual governance need - **not** one Management Group per workload, per team, or per environment. Example: `sub-saas-prod` and `sub-saas-dev` are two separate subscriptions belonging to one logical Workload Landing Zone (WLZ), both placed under the appropriate `Landing Zones` archetype.

```mermaid
flowchart LR
  Req[Workload request] --> Vend[Subscription vending]
  Vend --> Place[Placed in matching archetype MG]
  Place --> Live[Active subscription]
  Live -->|decommission trigger| Restrict[Moved to Decommissioned MG]
  Restrict --> Assess[Assess dependencies]
  Assess --> Archive[Archive data]
  Archive --> RevokeAccess[Remove access]
  RevokeAccess --> Cost[Stop/verify cost]
  Cost --> Cancel[Cancel or delete subscription]
```

Moving a subscription to `Decommissioned` alone does **not** stop cost accrual (DEC-023) - cost must be independently verified stopped. Retention period before data archive deletion is a per-customer requirements input, not fixed here. Full procedure: [SOP-06 Resource Decommissioning](../sop/sop-06-resource-decommissioning.md).

## Naming (DEC-028)

Pattern: `<type>-<workload/purpose>-<environment>-<region>-<instance>`, lowercase kebab-case where the resource type supports it, deterministic (no ad-hoc variation), no client-identifying prefix except where required for global uniqueness, no sensitive information in any name. Where a specific Azure resource type's own naming constraint conflicts with this pattern, the service constraint wins.

| Example | Reads as |
|---|---|
| `rg-saas-prod-weu-01` | Resource Group, workload `saas`, prod, West Europe, instance 01 |
| `kv-saas-prod-weu-01` | Key Vault, same scope |
| `vnet-saas-prod-weu-01` | Virtual Network, same scope |

## Tagging (DEC-029)

Exactly four mandatory tags, applied automatically via Terraform/policy to every taggable resource:

| Tag | Meaning |
|---|---|
| `workload` | Which WLZ this resource belongs to |
| `environment` | prod / dev / test / staging / etc. - whatever actually exists (DEC-026) |
| `owner` | Accountable party |
| `managed-by` | e.g. `terraform` |

No additional mandatory tag is introduced without a new decision - this framework does not carry a speculative tagging catalog.

## Resource Groups (DEC-027)

Organized by **lifecycle, responsibility, and access boundary** - there is no fixed Resource Group catalog to copy. A Resource Group groups resources that are created, changed, and deleted together, and that share an access boundary; it is not a visual folder for convenience.
