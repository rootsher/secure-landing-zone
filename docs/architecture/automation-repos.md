# Automation, repositories and state

Decisions: DEC-060-071, DEC-078, DEC-079. Full text in [`../decisions.md`](../decisions.md). Blocking validation: TBD-006, TBD-007, TBD-008 in [`../validation.md`](../validation.md).

## Repository map

| Repo | Cardinality | Owner / purpose |
|---|---|---|
| `secure-landing-zone` | 1, company-wide | Docs only; reference, never forked - this repository |
| `bootstrap` | 1 per customer | State foundation and initial automation identities |
| `platform-landing-zone` | 1 per customer | Governance and the four platform components |
| `subscription-vending` | 1 per customer | Governed workload subscription foundation |
| `wlz-<workload>` | 1 per workload per customer | Workload Azure infra, all actual environments |
| `gitops-<workload>` | 1 per Kubernetes workload per customer | Kubernetes desired state, all actual environments |

```mermaid
flowchart TD
  F[Framework docs] -.-> B[Bootstrap]
  F -.-> P[PLZ]
  F -.-> V[Vending]
  F -.-> W[WLZ]
  F -.-> G[GitOps]
  B --> P --> V --> W --> G
  W --> A[AKS cluster]
  G --> C[Dedicated Argo CD per cluster]
  C --> A
```

Repository names are logical, within customer-specific namespaces. Git hosting may be ours or the customer's - never a shared multi-customer credential or state (DEC-061). Operators administer the infra repos; workload teams consume infrastructure and participate in approved GitOps workflows only. The exact Git permission matrix (branch protection, CODEOWNERS, who can merge to which environment directory) is **not separately approved** here - propose least privilege, operator-controlled infra changes, and scoped team GitOps access at implementation time. A CODEOWNERS file is **not** a confidentiality boundary; protect branches/references and deployment-identity trust independently of it. If a team needs genuine confidentiality between environments, that conflict is logged against the approved one-repo-per-workload model, not silently solved by splitting the repo.

## Bootstrap sequence

```mermaid
flowchart TD
  A[Manual prerequisites: tenant billing emergency identities management subscription] --> B[Initial privileged Terraform - protected local state]
  B --> C[Create backend and bootstrap prerequisites]
  C --> D[Migrate state when backend reachable]
  D --> E[Automation identities and permissions]
  E --> F[PLZ and shared connectivity/security]
  F --> G[Verify private access, enforce final CA and backend restrictions]
  G --> H[Revoke temporary access and remove local state securely]
  H --> I[Vending]
  I --> J[WLZ]
  J --> K[GitOps if Kubernetes]
```

**Bootstrap Once, Maintain as Code.** This is the logical ordering - private-endpoint DNS readiness, network reachability, policy deployment, identity grants, and backend migration may each need staged substeps in practice. Rules that apply throughout:

- A temporary backend-access exception during bootstrap is approved, narrowly scoped, time-bound, monitored, and explicitly removed afterward.
- Final private-only access is **not** enforced until verified reachable from the actual authorized execution environment - never flip to private-only on faith.
- Public access is never the steady state, only a transient bootstrap condition.
- An existing Management subscription is **onboarded** into the final hierarchy - never recreated from scratch.
- The exact ordering must be checked for a circular lockout (TBD-006) before being relied on: e.g. VPN establishment must never require the egress IP that only the VPN itself provides.

Full procedure: [SOP-02 Landing Zone Bootstrap](../sop/sop-02-landing-zone-bootstrap.md).

## State backend

One dedicated Azure Storage account per customer, in Management, owned by `bootstrap` (DEC-064):

| Control | Setting |
|---|---|
| Auth | Entra ID, container-level RBAC |
| Shared key access | Disabled |
| Network | Private Endpoint only, public access disabled |
| Data protection | Blob versioning, blob + container soft-delete |
| Logging | Diagnostic logs enabled |
| Deletion protection | `CanNotDelete` lock on the account |
| Locking | Native Terraform state locking (blob lease) |

Any exception made during bootstrap itself is temporary and removed afterward - never a permanent carve-out.

### One Resource, One State (DEC-065)

| Container | State key example | Automation identity |
|---|---|---|
| `bootstrap` | `bootstrap.tfstate` | Bootstrap |
| `plz-governance` | `governance.tfstate` | PLZ governance |
| `plz-connectivity` | `connectivity.tfstate` | PLZ connectivity |
| `plz-management` | `management.tfstate` | PLZ management |
| `plz-security` | `security.tfstate` | PLZ security |
| `plz-identity` | `identity.tfstate` | PLZ identity |
| `subscription-vending` | `saas-prod.tfstate`, `saas-dev.tfstate` | Central Vending |
| `wlz-saas-prod` | `infrastructure.tfstate` | SaaS prod |
| `wlz-saas-dev` | `infrastructure.tfstate` | SaaS dev |

Container names above are illustrative - actual authorization is enforced at container scope, not inferred from the key's name. Vending owns the containers it generates; Bootstrap owns the storage account/foundation itself - the two are deliberately separated so that no identity that creates vended containers also administers the shared account. State contains sensitive data: restrict **read**, not only write; avoid secrets in state; use versioning/soft-delete; log access; periodically test restore ([SOP-17](../sop/sop-17-terraform-state-recovery.md)). Prefer data sources or explicit non-secret resource IDs over reading another unit's full remote state - avoid broad cross-unit remote-state access as a default pattern. The accepted blast radius of one shared storage account per customer (simplicity trade-off) is recorded here, not hidden.

### Automation identity per deployment unit (DEC-066)

One identity per: Bootstrap; each PLZ component (governance, connectivity, management, security, identity); one central Vending identity; one per WLZ per workload per environment. All secretless (OIDC or Managed Identity), scoped to their own container/resources, with no self-escalation path. Human PIM exceptions never apply to these - a permanent, narrowly scoped machine permission is a technical assignment, not a human privilege exception.

Runtime must reach required private endpoints, Entra/ARM endpoints, DNS, and any required provider endpoints via approved paths only (DEC-078) - public SaaS CI runners are **not assumed** to have this reachability; see TBD-007.

## Subscription vending contract

**Input:** workload ID, environment, appropriate Management Group/archetype, region, address-space need, budget, access requirements, approval/request reference.
**Output:** subscription ID (new or onboarded existing), governance placement, governed network foundation + IDs, allocated address space, required RBAC + automation identity, budget/tags, security/logging posture, dedicated state container reference, validation and handover evidence. **No secrets in any output.**

| Capability | Owner |
|---|---|
| Backend account / foundation | Bootstrap |
| Management Groups, policy definitions/assignments | PLZ governance |
| Hub, firewall, VPN, shared DNS, IPAM pools | PLZ connectivity |
| Central monitoring / security / identity infrastructure | Respective PLZ component |
| Subscription creation/onboarding and placement | Vending |
| Workload identity, RBAC foundation, state container | Vending |
| Spoke VNet, allocation, peering, base routing/segmentation | Vending |
| Workload-specific subnets | WLZ |
| Workload Azure resources | WLZ |
| Kubernetes desired state | GitOps / Argo CD |

```mermaid
flowchart LR
  Req[Workload request + approval reference] --> Vend[Subscription Vending]
  Vend --> Sub[Subscription created/onboarded]
  Vend --> MG[Placed in archetype MG]
  Vend --> Net[Spoke VNet + peering + base routing]
  Vend --> RBAC[RBAC + automation identity]
  Vend --> State[Dedicated state container]
  Vend --> Budget[Budget + tags]
  Sub --> Handover[Validated handover to WLZ]
```

WLZ **cannot**: change central routes/firewall rules, modify governance, assign its own roles, or alter vending-owned foundation resources. A default broad `Contributor` grant at a scope containing vending-owned resources would violate this contract - built-in roles first, custom roles only if genuinely necessary, and `NotActions` are never treated as a deny assignment (DEC-079). Validate with **negative tests** - confirm a denied operation is actually denied, not just that the happy path deploys (TBD-008).

Billing-agreement limitations may require onboarding a **pre-created** subscription rather than automated creation (DEC-071) - the contract above still applies to an onboarded subscription; only the creation step differs. Validate the governed foundation before declaring handover complete - a policy assignment existing is not the same as the resource actually being compliant.

## Drift management (DEC-068)

Automatic detection at least every 24 hours. Detected drift is **notified and assessed by a human** - Terraform `apply` is never run unconditionally to "fix" it. Remediation is either an approved, controlled change, or a deliberate reconciliation of an approved emergency change back into Terraform. Azure Policy's own remediation mechanism may run automatically for policy-governed remediation specifically - that is a distinct, approved exception, not a general automatic-apply pattern. Full procedure: [SOP-18 Infrastructure Drift Management](../sop/sop-18-infrastructure-drift-management.md).

## Kubernetes / GitOps boundary (DEC-069, 070)

**One Resource, One Declarative Owner.** Terraform owns: the AKS resource itself, its Azure-level IAM/networking configuration, and the *initial* Argo CD install. From that point, Argo CD owns the assigned Kubernetes desired state, add-ons, and applications - the two tools never reconcile the same object.

One GitOps repo per Kubernetes workload, separate directories per actual environment, a **dedicated Argo CD instance per cluster** with isolated identities/permissions - a deliberate company choice (upstream Argo CD also supports a centralized multi-cluster topology; we chose per-cluster for isolation, see [`../references.md`](../references.md)). No cross-environment shared control plane; production changes go through a controlled approval path. Detailed manifests/Helm/ApplicationSets/pipeline design is out of scope for this framework.

## Billing (DEC-071)

Customer owns billing, the commercial agreement, and payment/invoicing. Our company monitors cost/budgets and provisions subscriptions using the **least delegated billing right** the agreement allows. This framework is agreement-neutral.

## What this document does not claim

A happy-path Terraform apply succeeding is not proof that the Vending identity is actually least-privilege - only a negative test is (TBD-008). "Policy assigned" is not "resource compliant" - verify both independently.
