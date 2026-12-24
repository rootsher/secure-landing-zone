# Networking

Decisions: DEC-030-043, DEC-072, DEC-073, DEC-080. Full text in [`../decisions.md`](../decisions.md). **Blocking validation:** TBD-001, TBD-002, TBD-009 in [`../validation.md`](../validation.md) - the VPN/firewall egress pattern below is approved direction, not a proven-supported pattern.

## Topology (logical view - not proof of routability)

```mermaid
flowchart TD
  O[Operators] --> V
  W[Workload consumers] --> V
  subgraph H[Connectivity subscription - classic hub VNet]
    V[P2S VPN Gateway]
    F[Azure Firewall]
    D[DNS Private Resolver]
    Z[Private DNS Zones]
    I[AVNM IPAM - logical central service]
    V -->|authorized paths - validate TBD-001| F
    D --- Z
  end
  F --> P[Production spoke]
  F --> N[Nonproduction spoke]
  F -->|approved egress| E[Internet]
  F -.->|operator static egress - blocking PoC TBD-001| C[Azure Portal / ARM / Entra]
  S[Sandbox - isolated]
```

Classic hub-spoke only - no Virtual WAN, no additional VPN appliance (DEC-030, 072). This is a **logical** diagram: it shows intended flows, not a certified routing table. Do not infer sandbox peering from this drawing - the sandbox is isolated by design (DEC-009) and has no implied connectivity to anything above.

## Default-deny matrix

| Flow | Default | Required enforcement |
|---|---|---|
| Internet → workload | Deny | Approved ingress only; no automatic public endpoint |
| Workload → internet | Deny | Central Azure Firewall; explicit approved rules |
| Spoke → spoke | Deny | Central firewall, UDRs, NSGs |
| Prod → nonprod (both directions) | Deny | Explicit exception only |
| Subnet → subnet | Deny | Subnet NSG, explicit allowed flows |
| VPN → workload | Deny | Group/pool segmentation, firewall and NSG; service IAM independently |
| Sandbox → trusted domains | Deny | Isolation; no implicit transit |
| Workload → local private endpoint | Explicit allow only | Local routing/NSG/PE and service controls as supported |

No path bypasses its required enforcement point (DEC-038). There is **no forced-inspection claim** for any path that does not actually traverse the firewall - verify Private Endpoint network policies and effective routes per subnet before asserting a path is inspected. The firewall does not replace identity controls - network-layer allow is necessary, not sufficient.

## Traffic enforcement by layer (DEC-037, 038, 040)

| Layer | Mechanism | Scope |
|---|---|---|
| Egress / inter-spoke | Azure Firewall + Firewall Policy | Workload-to-internet, spoke-to-spoke |
| VPN-to-workload | Firewall **and** NSG | Both layers required, not either/or |
| Intra-VNet | NSG | Subnet-to-subnet |
| Local Private Endpoint | Local routing/NSG/PE controls | Per-service |
| Public ingress | Approved points only | Workload-specific, not a mandatory catalog |

Defense in depth: firewall, subnet NSGs, UDRs, and Azure Policy are four **independent** layers, not one control point standing in for the others (DEC-037). Platform-required routes and exceptions (e.g. the GatewaySubnet's own requirements) must be validated, not assumed to just work (TBD-001).

## VPN access (DEC-034, 041, 072, 073)

- Azure VPN Gateway, Point-to-Site, OpenVPN protocol, **Microsoft Entra ID authentication**, Azure VPN Client. See [`../references.md`](../references.md) for the current (non-retiring) Microsoft article to use.
- Shared per-customer VPN infrastructure, segmented into access classes (operator vs. workload consumer) via **Entra groups and dedicated IP pools**.
- Static admin egress IP is customer-provided; a Conditional Access named location is configured against it.
- Emergency access is independent of this VPN entirely (DEC-012, 077).

```mermaid
flowchart LR
  Op[Operator - Entra group A] --> PoolA[IP pool A]
  Wc[Workload consumer - Entra group B] --> PoolB[IP pool B]
  PoolA --> GW[P2S VPN Gateway]
  PoolB --> GW
  GW --> FW[Azure Firewall - default deny]
  FW -->|group A rules| PlatformAccess[Platform/admin targets]
  FW -->|group B rules| WorkloadAccess[Approved workload services]
```

**Not yet proven:** B2B-guest group-pool assignment behavior, SKU limits, multi-group precedence (TBD-002); the static-egress-for-internet-bound-admin-traffic pattern end to end (TBD-001). Do not present either as working until the linked PoC passes.

## DNS (DEC-033, 042)

Azure Private DNS Zones live in Connectivity, integrated with Private Endpoints, resolvable from authorized VNets and VPN clients. Azure DNS Private Resolver in the hub provides centralized resolution for authorized spokes/VPN - **no self-hosted DNS server**. The public-facing DNS provider is managed independently of this internal resolution design. All DNS configuration is IaC, not console changes.

```mermaid
flowchart LR
  Spoke[Authorized spoke/VPN client] --> Resolver[DNS Private Resolver - hub]
  Resolver --> PrivZ[Private DNS Zones]
  Resolver --> Pub[Public DNS - independent]
  PrivZ --- PE[Private Endpoints]
```

## IPAM (DEC-032, 043, 080)

Central allocation, RFC 1918 space, parametrized per customer, no overlap within any connected domain, hierarchical pools, a reserved growth margin, single source of truth integrated with subscription vending. **Ownership split:**

| Layer | Owns |
|---|---|
| Platform Landing Zone (PLZ) | IPAM strategy, pool configuration |
| Subscription vending | VNet address space allocation (including expansion) from PLZ pools |
| Workload Landing Zone (WLZ) | Subnet allocation within its own allocated VNet space |

Azure Virtual Network Manager (AVNM) IPAM is the mechanism (DEC-043) - confirmed GA as of 2026-12-29, regional availability and exact `azurerm` Terraform support still **Validation Required** (TBD-009; see [`../references.md`](../references.md)). No second, parallel IPAM mechanism is introduced if a gap is found - a gap is escalated for approval, not silently worked around.

## Private by default (DEC-036)

Public network access is disabled wherever the service supports it; native private connectivity (Private Endpoint first) is preferred; any remaining public exception is explicitly documented, not implicit. This is the default posture for every service this framework touches - Key Vault, Storage, databases, etc.

## What this document does not claim

These are logical diagrams, not a routability proof. No claim is made that a path is firewall-inspected unless it actually traverses the firewall - check effective routes and Private Endpoint network policy per subnet. Internet-ingress implementation (WAF, App Gateway, Front Door, etc.) is workload-specific and is **not** a mandatory catalog this framework prescribes.
