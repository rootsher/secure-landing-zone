# Security, management and governance

Decisions: DEC-044-059, DEC-081. Full text in [`../decisions.md`](../decisions.md).

## Telemetry and recovery

```mermaid
flowchart LR
  A[Azure resources and activity] --> M[Management LA - operational]
  A --> S[Security LA - Sentinel]
  E[Entra audit/sign-in/PIM] --> S
  F[Firewall VPN VNet flow telemetry] --> S
  D[Defender for Cloud / CSPM / CWPP] --> S
  M --> O[Azure Monitor alerts / Action Groups]
  S --> I[Security incident workflow]
  O --> J[Operational incident workflow]
```

This diagram denotes **selected signals**, not universal duplicate ingestion (DEC-051). Exactly two Log Analytics workspaces exist - Management (operational) and Security (Sentinel/security) - never a default per-workload workspace.

### Retention and routing

| Source | Destination | Minimum retention |
|---|---|---|
| Azure Activity Log | Security | 365 days |
| Entra sign-in / audit / PIM logs | Security | 365 days |
| Defender alerts | Security | 365 days |
| Firewall / VPN / **VNet flow logs** (not NSG flow logs - see [`../references.md`](../references.md)) | Security | 365 days |
| Resource diagnostic logs | Management (unless security-relevant) | 30 days |
| Azure Monitor metrics | Management | 30 days |

Security/audit data floor is 365 days, operational floor is 30 days - both deletion and read access to the log data itself are independently access-controlled (DEC-052). Exact retention by table/tier, and per-source availability, is **Validation Required** (cross-cutting checks in [`../validation.md`](../validation.md)) - these are floors, not confirmed per-table defaults.

## Security posture (DEC-044-047)

| Control | Scope | Note |
|---|---|---|
| Defender for Cloud + MCSB | All subscriptions | Central posture/remediation - see [`../coverage.md`](../coverage.md) for the current MCSB v2 domain mapping |
| Defender CSPM (paid) | All subscriptions | Mandatory - attack-path analysis |
| Defender CWPP | Deployed service types only | No speculative catalog for unused services |
| Microsoft Sentinel | Security subscription | Central ingestion, per-customer isolation, [SOP-14](../sop/sop-14-security-incident-response.md) - **not** a staffed 24×7 SOC |

## Secrets and encryption (DEC-048, 049)

- Secretless identity (DEC-020) is first choice. Azure Key Vault is deployed only where actually needed, one vault per platform component/workload/environment as appropriate.
- Key Vault baseline: RBAC authorization, Private Endpoint, public access disabled, soft-delete + purge-protection, diagnostic logging, rotation.
- No secret is ever committed to Git. Terraform state is protected independently (see [`automation-repos.md`](automation-repos.md)).
- Encryption at rest and in transit everywhere; minimum TLS 1.2; insecure protocols disabled. Platform-managed keys by default - CMK only where a specific requirement calls for it, never universally mandated.

## Alerting and incident workflows (DEC-053, 047)

```mermaid
flowchart TD
  Alert[Azure Monitor alert] --> AG[Action Group]
  AG --> Owner[Assigned owner notified]
  Owner --> Triage{Security or operational?}
  Triage -->|Security| SecFlow[SOP-14: detect, triage, contain, eradicate/recover, escalate, evidence, post-incident review]
  Triage -->|Operational| OpFlow[SOP-15: alert, triage, impact, escalation, recovery, follow-up]
```

Alerts are tested, have a defined escalation path, and an assigned owner. No ITSM integration, SLA, or on-call contract is assumed - those are customer-specific inputs.

## Backup and recovery (DEC-054)

Native Azure Backup is first choice for data requiring restore. Terraform (with a protected state backend, see [`automation-repos.md`](automation-repos.md)) is the recovery mechanism for infrastructure. Backup protection and periodic **restore tests** are mandatory wherever backup is in use. Actual RPO/RTO targets are a business input defined with each customer - this framework sets no default. No universal backup vault for services that don't need one.

## Platform health and cost (DEC-055, 059)

- Azure Service Health, Resource Health, Monitor, Advisor, Workbooks → central visibility, alerting, and periodic review.
- Cost Management budgets **per subscription**, alerting at 80%/100% of actual spend and 100% of forecast, monthly review, Advisor integration, attributable by subscription/tag, integrated with subscription vending.
- **Not** a hard spending cap - no automatic resource shutdown on breach ([SOP-20](../sop/sop-20-cost-management.md)).

## Governance and policy (DEC-056-058, 081)

```mermaid
flowchart LR
  Builtin[Built-in / ALZ policy catalog - first choice] --> Assign[Initiative selected by actual requirement]
  Custom[Custom policy - gap-fill only] --> Assign
  Assign --> Inherit[Inherited from Management Group hierarchy]
  Inherit --> Enforce{Enforcement mode}
  Enforce -->|Greenfield| Deny[Deny/enforce before workload lands]
  Enforce -->|Brownfield| Stage[Assess -> remediate -> continuous monitor]
```

- Policy is authored and applied **as code via Terraform** (DEC-056).
- Enforcement (Deny/Modify/DeployIfNotExists), not just Audit, wherever technically possible - "Audit" alone is never presented as enforcement (DEC-057).
- `CanNotDelete` locks on critical platform/data resources, via Terraform, with a controlled removal process. No default `ReadOnly` lock. Locks protect the **control plane only** - they do not stop a data-plane delete (e.g. a blob deletion inside an otherwise-locked storage account) (DEC-058).
- Clean mutation ownership (DEC-081): Terraform = desired-state authority; Azure Policy = enforcement; Defender CSPM = posture visibility. Deny/Audit never mutate; Modify/DINE have one explicit owner per property/resource - no blanket `ignore_changes`. Remediation of non-compliant resources is controlled, never automatic.

## Exceptions (DEC-050)

Any deviation from this baseline is a time-bound, ticketed exception: justification, risk assessment, compensating controls, explicit scope, owner, approval, expiry/reapproval - implemented as an Azure Policy exemption where that mechanism exists. Full process: [SOP-13 Security Exception Management](../sop/sop-13-security-exception-management.md).

## What is not claimed here

Defender and Sentinel are posture/detection tooling, not an automatic compliance certification and not a staffed SOC (DEC-047). No universal backup vault, CMK, or Key Vault exists for a component nobody uses. Protections against deleting logs/backups/state exist at **both** control plane (locks, RBAC) and data plane (soft-delete, versioning, immutability where supported) - document both, since neither alone is sufficient.
