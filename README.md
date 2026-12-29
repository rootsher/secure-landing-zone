# Secure Landing Zone framework

**A security-first Azure Landing Zone framework for centralized cloud governance and infrastructure automation.**

Documentation-only reference for how **[company]** designs, provisions, operates and secures Azure: Platform and Workload Landing Zones, Zero Trust identity and access, governance as code, and a Terraform-first automation model - mapped to CAF, MCSB and the Well-Architected Framework. No Terraform code, no deployments, no credentials live here.

## Framework Foundations

| Foundation | Role in the Framework | Source |
|---|---|---|
| Cloud Adoption Framework (CAF) | Cloud adoption and operating model | [learn.microsoft.com/caf](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/) |
| Azure Landing Zones (ALZ) | Reference platform architecture | [design-areas](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-areas) |
| Microsoft Cloud Security Benchmark (MCSB v2) | Security control baseline | [MCSB overview](https://learn.microsoft.com/en-us/security/benchmark/azure/overview) |
| Zero Trust | Security architecture principles | [Zero Trust](https://learn.microsoft.com/en-us/security/zero-trust/) |
| Azure Well-Architected Framework (WAF) | Architecture quality principles | [WAF](https://learn.microsoft.com/en-us/azure/well-architected/) |
| Azure Verified Modules (AVM) | Standardized infrastructure building blocks | [AVM](https://azure.github.io/Azure-Verified-Modules/) |
| Azure Subscription Vending | Controlled workload provisioning | [subscription-vending](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-area/subscription-vending) |

CAF and ALZ are architectural guidance; MCSB is a security benchmark; Zero Trust and WAF are design principles; AVM and Subscription Vending are implementation patterns. Mapped and designed against - not a certification or endorsement claim. Full mapping: [`docs/coverage.md`](docs/coverage.md), dated source check: [`docs/references.md`](docs/references.md).

```mermaid
flowchart TD
    subgraph Architecture["Architecture & Security Foundations"]
        CAF["Cloud Adoption Framework"]
        ALZ["Azure Landing Zones"]
        MCSB["Cloud Security Benchmark"]
        ZT["Zero Trust"]
        WAF["Well-Architected Framework"]
    end
    subgraph Implementation["Implementation Foundations"]
        AVM["Azure Verified Modules"]
        SV["Subscription Vending"]
        TF["Terraform"]
        AZ["Azure Native Services"]
    end
    Architecture --> F["Secure Landing Zone"]
    Implementation --> F
    OM["Centralized Cloud Operating Model"] --> F
    F --> PLZ["Platform Landing Zone"]
    F --> WLZ["Workload Landing Zones"]
    F --> GOV["Security & Governance"]
    F --> OPS["Cloud Operations"]
```

### Core Design Principles

| Architecture | Security | Operations |
|---|---|---|
| Azure Native First | Security First | Centralized Cloud Operations |
| Platform & Workload Landing Zones | Zero Trust | Infrastructure as Code |
| Hub-and-Spoke | Default Deny | Policy as Code |
| Subscription Isolation | Private by Default | Controlled Changes |
| Strict Minimal Baseline | Least Privilege | Secretless Automation |
| Independent Deployment Units | Defense in Depth | One Declarative Owner |

Full register: [`docs/decisions.md`](docs/decisions.md).

### Core Technology Stack

| Domain | Technologies |
|---|---|
| Cloud Platform | Microsoft Azure |
| Identity & Access | Microsoft Entra ID, B2B, Conditional Access, PIM, FIDO2, Azure RBAC |
| Networking | Azure VPN Gateway P2S, Azure Firewall, Azure DNS Private Resolver, Azure Private DNS, AVNM IPAM |
| Security | Defender for Cloud, Defender CSPM, Microsoft Sentinel, Azure Key Vault |
| Governance | Management Groups, Azure Policy, Azure Cost Management |
| Management | Azure Monitor, Log Analytics, Azure-native Backup |
| Infrastructure Automation | Terraform, Azure Verified Modules, Azure Blob Storage |
| Kubernetes GitOps | Argo CD, where applicable |

## High-Level Reference Architecture

```mermaid
flowchart TB
    subgraph Customer["Customer Microsoft Entra Tenant"]
        subgraph PLZ["Platform Landing Zone"]
            Conn["Connectivity subscription"]
            Mgmt["Management subscription"]
            Sec["Security subscription"]
            IdSub["Identity subscription"]
        end
        subgraph WLZ["Workload Landing Zones"]
            W1["Workload A - prod"]
            W2["Workload A - dev"]
            W3["Workload B - prod"]
        end
    end
    Gov["Management Groups + Azure Policy"] -.->|policy inheritance| PLZ
    Gov -.->|policy inheritance| WLZ
    Op["Operators"] -->|VPN + PIM| Conn
    WT["Workload consumer teams"] -->|VPN| Conn
    Conn --> W1
    Conn --> W2
    Conn --> W3
    Sec -.->|telemetry| WLZ
```

Customer owns the tenant and every subscription inside it. Platform (shared) and workload (isolated) responsibilities never mix. Full detail: [`docs/architecture/resource-organization.md`](docs/architecture/resource-organization.md), [`docs/architecture/networking.md`](docs/architecture/networking.md).

## Scope & Non-Goals

**In scope:** Azure Landing Zone architecture, centralized cloud operating model, identity and access security, platform security and governance, resource organization, network architecture, management and observability, infrastructure automation standards, Subscription Vending, Terraform/GitOps responsibility boundaries, Standard Operating Procedures.

**Out of scope:** customer-specific infrastructure implementation, Terraform modules and deployment code in this repository, application architectures, CI/CD pipeline implementation, SDLC, endpoint management/MDM, full SOC, detailed Kubernetes application manifests, other cloud providers, Virtual WAN, an additional bootstrap subscription, speculative feature catalogs, any specific Git host or runner.

## Cloud Operating Model

```mermaid
flowchart LR
  Customer["Customer - owns tenant, subscriptions, billing"] -->|delegates operation| Us["Our company - designs, secures, governs, operates"]
  WT["Workload teams"] -->|infrastructure request| Us
  Us -->|provisions + governs| Infra["Customer Azure infrastructure"]
  WT -->|consumes approved services| Infra
  WT -.->|sandbox only| Sandbox["Sandbox - controlled exception"]
```

Workload teams get safe autonomy to consume and deploy, not default infrastructure rights. Changes go through controlled requests. → [`docs/architecture/operating-model.md`](docs/architecture/operating-model.md), [`docs/sop/sop-04-infrastructure-request.md`](docs/sop/sop-04-infrastructure-request.md)

## Multi-Customer Tenant Architecture

```mermaid
flowchart LR
  Us["Our Entra tenant - named operator identities"] -->|B2B| A["Customer A tenant"]
  Us -->|B2B| B["Customer B tenant"]
  A --> AzA["Customer A Azure - isolated"]
  B --> AzB["Customer B Azure - isolated"]
```

No shared tenant, no shared identity boundary, no shared Azure infrastructure between customers - every customer is authorized independently. → [`docs/architecture/operating-model.md`](docs/architecture/operating-model.md)

## Resource Organization

```text
Tenant Root
└── Organization Root
    ├── Platform        (Connectivity, Management, Security, Identity)
    ├── Landing Zones    (Corp / Online, Local optional)
    ├── Sandboxes        (optional, isolated)
    └── Decommissioned
```

One logical Platform Landing Zone (PLZ) per customer; many Workload Landing Zones (WLZ), one subscription per workload per environment:

```mermaid
flowchart LR
  WLZ["Workload Landing Zone: SaaS"] --> Prod["sub-saas-prod"]
  WLZ --> Dev["sub-saas-dev"]
  Prod -.->|isolated, no implicit trust| Dev
```

Management Groups are governance boundaries, not an org chart. → [`docs/architecture/resource-organization.md`](docs/architecture/resource-organization.md)

## Identity & Access Management

```mermaid
flowchart LR
  Op["Operator"] --> Dev["FIDO2 + Device ID"]
  Dev --> CA["Conditional Access - location + device"]
  CA --> VPN["VPN - B2B segmented"]
  VPN --> PIM["PIM activation - standard 4h / critical 1h, Four Eyes"]
  PIM --> Res["Authorized Azure resource"]
  BG["Break-glass accounts"] -.->|independent path| Res
```

This is the approved logical flow, not a proven technical guarantee - the CA/VPN/PIM dependency chain carries open validation items (see [`docs/validation.md`](docs/validation.md) TBD-002, TBD-003). → [`docs/architecture/identity-access.md`](docs/architecture/identity-access.md)

## Network Architecture

```mermaid
flowchart TD
  Op[Operators] --> VPN
  Wt[Workload teams] --> VPN
  subgraph Plat[Platform - Connectivity hub]
    VPN[P2S VPN Gateway]
    FW[Azure Firewall]
    DNS[DNS Private Resolver + Private Zones]
    IPAM[AVNM IPAM pools]
  end
  VPN --> FW
  FW --> Prod[Workload spoke - prod]
  FW --> Nonprod[Workload spoke - nonprod]
  FW -->|approved only| Internet
  Sandbox[Sandbox - isolated]
```

Classic hub-and-spoke, default deny, private by default, no Virtual WAN. P2S public egress through the firewall and B2B group-pool assignment are flagged **Validation Required** ([`docs/validation.md`](docs/validation.md) TBD-001, TBD-002). → [`docs/architecture/networking.md`](docs/architecture/networking.md)

## Security Architecture

| Security Area | Controls |
|---|---|
| Identity Security | FIDO2, Conditional Access, Device Trust |
| Privileged Access | PIM, RBAC, JIT, Four Eyes |
| Governance | Azure Policy, Management Groups |
| Network Security | Firewall, VPN, NSG, Private Connectivity |
| Resource Security | Defender for Cloud, Defender CSPM, relevant workload protection |
| Data Protection | Encryption, Key Vault, Backup |
| Detection & Response | Sentinel, Logging, Alerts, Incident Response |

Defense in depth - layers are independent, not a single sequential barrier. → [`docs/architecture/security-management.md`](docs/architecture/security-management.md)

## Management, Monitoring & Operations

```mermaid
flowchart LR
  Src[Azure + Entra + Defender signals] --> Sec[Security workspace -> Sentinel]
  Src --> Ops[Management workspace -> Monitor]
  Sec --> SecInc[Security incidents]
  Ops --> OpsInc[Operational incidents]
```

Two workspaces only, security and operational telemetry kept apart, no per-workload duplication. Logging is automatic via Terraform/policy, never a manual step - minimum retention 365 days for security/audit data, 30 days operational. Activity Log, Entra sign-in/audit/PIM, Defender alerts and VNet flow logs all route to the Security workspace. → [`docs/architecture/security-management.md`](docs/architecture/security-management.md)

## Governance

```mermaid
flowchart TD
  Root["Organization Root - common policy"] --> Plat["Platform MGs"]
  Root --> LZ["Landing Zone MGs"]
  Plat --> Sub1["Platform subscriptions"]
  LZ --> Sub2["Workload subscriptions"]
```

Policy as Code (Terraform) · 4 mandatory tags (`workload`, `environment`, `owner`, `managed-by`) · `CanNotDelete` locks on critical resources · per-subscription budgets with 80/100% alerts.

Policies come from Azure's built-in definitions and the ALZ policy catalog first; custom policy only fills a genuine, confirmed gap. Enforcement (Deny/Modify/DeployIfNotExists) is used wherever possible, not just Audit - greenfield subscriptions enforce before any workload lands, brownfield subscriptions go through assess → remediate → continuous monitoring. → [`docs/architecture/security-management.md`](docs/architecture/security-management.md), rollout procedure: [`docs/sop/sop-19-policy-lifecycle-management.md`](docs/sop/sop-19-policy-lifecycle-management.md)

## Infrastructure Automation

### Repository Architecture

| Repository | Responsibility |
|---|---|
| `secure-landing-zone` (this repo) | Central documentation, architecture, standards, SOPs |
| `bootstrap` | Initial platform foundation and Terraform backend |
| `platform-landing-zone` | Shared platform services and governance |
| `subscription-vending` | Governed workload subscription provisioning |
| `wlz-<workload>` | Workload infrastructure across its environments |
| `gitops-<workload>` | Kubernetes desired state across its environments |

```mermaid
flowchart LR
  Bootstrap --> PLZr[platform-landing-zone] --> Vendr[subscription-vending] --> WLZr["wlz-&lt;workload&gt;"] --> GitOpsr["gitops-&lt;workload&gt;"]
```

This repository is documentation-only and never forked per customer; implementation repos are independent and may be owned by us or the customer. → [`docs/architecture/automation-repos.md`](docs/architecture/automation-repos.md)

### Terraform & Automation Identities

```mermaid
flowchart LR
  Repo["Implementation repo"] --> Id["Dedicated automation identity - secretless"]
  Id -->|private, RBAC-scoped| Backend["Terraform backend - Storage Account in Management subscription"]
  Backend --> State["One state container per deployment unit"]
  Id --> Target["Target Azure resources"]
```

One Resource, One State · AVM first · controlled drift management, never an unconditional apply. → [`docs/architecture/automation-repos.md`](docs/architecture/automation-repos.md)

### Subscription Vending

```mermaid
flowchart LR
    R["Workload Request"] --> A["Assessment"]
    A --> V["Subscription Vending"]
    V --> S["Governed Subscription"]
    S --> W["WLZ Deployment"]
```

Vending delivers: subscription creation/onboarding, Management Group placement, IPAM and network foundation, RBAC and automation identity, security/governance baseline, logging and Defender configuration, budget, dedicated WLZ state container. → [`docs/architecture/automation-repos.md`](docs/architecture/automation-repos.md), [`docs/sop/sop-03-subscription-vending.md`](docs/sop/sop-03-subscription-vending.md)

### Declarative Ownership & GitOps

| Mechanism | Responsibility |
|---|---|
| Terraform | Azure infrastructure desired state |
| Azure Policy | Governance enforcement |
| Defender CSPM | Security posture assessment |
| Argo CD | Kubernetes desired state |

Terraform manages Azure infrastructure and the initial Argo CD install; Argo CD then owns the assigned Kubernetes state. One dedicated Argo CD instance per cluster; GitOps applies only where a workload runs on Kubernetes. → [`docs/architecture/automation-repos.md`](docs/architecture/automation-repos.md)

### Landing Zone Deployment Lifecycle

```mermaid
flowchart LR
    A["Initial Access"] --> B["Bootstrap"]
    B --> P["Platform Landing Zone"]
    P --> V["Subscription Vending"]
    V --> W["Workload Landing Zone"]
    W --> O["Operations"]
    W --> G["GitOps - if applicable"]
    G --> O
```

Bootstrap Once, Maintain as Code. → [`docs/sop/sop-02-landing-zone-bootstrap.md`](docs/sop/sop-02-landing-zone-bootstrap.md)

## Operational Procedures

| Area | Procedures |
|---|---|
| Provisioning | Customer Onboarding, Bootstrap, Subscription Vending |
| Infrastructure | Infrastructure Request, Change Management, Decommissioning |
| Identity & Access | Identity Lifecycle, PIM, Access Review, Device Lifecycle |
| Security | Emergency Access, Security Exceptions, Security Incident Response |
| Networking | Network Access Management |
| Operations | Operational Incidents, Backup & Restore, State Recovery |
| Governance & Automation | Drift Management, Policy Lifecycle, Cost Management |

Full catalog, all 20 SOPs: [`docs/sop/`](docs/sop/)

## Framework Coverage

All 8 ALZ design areas are addressed (Azure billing & tenant, identity & access, resource organization, network topology, security, management, governance, platform automation & DevOps) - see the Documentation Index below for where each one lives. Full MCSB, Zero Trust, WAF and AVM coverage matrices, including what's Partial or Out of Scope: [`docs/coverage.md`](docs/coverage.md). "Covered" means architecturally addressed - never independently audited or compliant.

## Architecture Decisions & Technical Validation

81 decisions, source of truth: [`docs/decisions.md`](docs/decisions.md). Approved direction is not proven implementation - open, flagged items include P2S public egress through the firewall, VPN segmentation for B2B users, cross-tenant device trust, private Terraform backend access, and AVNM IPAM integration. Full register with acceptance tests: [`docs/validation.md`](docs/validation.md).

## Documentation Index

| Area | Documentation |
|---|---|
| Decisions & Standards | [`docs/decisions.md`](docs/decisions.md), [`docs/standards.md`](docs/standards.md) |
| Operating Model, Tenant & Billing | [`docs/architecture/operating-model.md`](docs/architecture/operating-model.md) |
| Identity & Access Management | [`docs/architecture/identity-access.md`](docs/architecture/identity-access.md) |
| Resource Organization | [`docs/architecture/resource-organization.md`](docs/architecture/resource-organization.md) |
| Network Architecture | [`docs/architecture/networking.md`](docs/architecture/networking.md) |
| Security & Management | [`docs/architecture/security-management.md`](docs/architecture/security-management.md) |
| Automation, Repos & Vending | [`docs/architecture/automation-repos.md`](docs/architecture/automation-repos.md) |
| Standard Operating Procedures | [`docs/sop/`](docs/sop/) |
| Framework Coverage | [`docs/coverage.md`](docs/coverage.md) |
| Technical Validation | [`docs/validation.md`](docs/validation.md) |
| Official References | [`docs/references.md`](docs/references.md) |

## Official References

Every source link in this README is pulled from the dated, verified list in [`docs/references.md`](docs/references.md) - check there before citing a version, feature status, or URL as current fact.

## License

MIT, see [`LICENSE`](LICENSE).

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Author

Konrad Kowalski ([@rootsher](https://github.com/rootsher)).
