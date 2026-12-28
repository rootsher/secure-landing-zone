# Coverage review

**This is an initial design-mapping review, not an independent control audit.** Per [DOC-006](standards.md), every row below uses exactly one of: **Covered** (designed here), **Partial**, **Out of Scope**, **Validation Required**. "Covered" never means compliant, certified, or implemented - see [`validation.md`](validation.md) for what remains unproven.

## Azure Landing Zone (ALZ) design areas

All eight current ALZ design areas (confirmed against the Cloud Adoption Framework design-areas page, checked 2026-12-29 - see [`references.md`](references.md)) are addressed:

| Design area | Status | Decisions | Document |
|---|---|---|---|
| Azure billing and Microsoft Entra tenant | Covered | DEC-002, 071, 075 | [`architecture/operating-model.md`](architecture/operating-model.md) |
| Identity and access management | Covered | DEC-010-021, 074-077 | [`architecture/identity-access.md`](architecture/identity-access.md) |
| Resource organization | Covered | DEC-022-029 | [`architecture/resource-organization.md`](architecture/resource-organization.md) |
| Network topology and connectivity | Covered (two items Validation Required) | DEC-030-043, 072, 073, 080 | [`architecture/networking.md`](architecture/networking.md) |
| Security | Covered | DEC-044-050 | [`architecture/security-management.md`](architecture/security-management.md) |
| Management | Covered | DEC-051-055 | [`architecture/security-management.md`](architecture/security-management.md) |
| Governance | Covered | DEC-056-059, 081 | [`architecture/security-management.md`](architecture/security-management.md) |
| Platform automation and DevOps | Covered | DEC-060-070, 078, 079 | [`architecture/automation-repos.md`](architecture/automation-repos.md) |

### ALZ principles - adaptation, not literal adoption

| ALZ principle | How this framework adapts it |
|---|---|
| Subscription democratization | Adapted to **centralized provisioning**: workload teams request, our company provisions via subscription vending - not self-service subscription creation. |
| Policy-driven governance | Covered - Azure Policy as code (DEC-056/057/081), inherited from Management Group hierarchy. |
| Single Azure control/management plane | Covered - two Log Analytics workspaces, one Management Group hierarchy per customer tenant. |
| Application-centric landing zones | Adapted: we use **Workload Landing Zone (WLZ)**, archetype-neutral, not tied to application topology (DOC-003). |
| Azure-native design, aligned to the Azure roadmap | Covered - DEC-039 (Azure-native first, AVM first). |

This framework deliberately deviates from the literal reference architecture in the two adaptations above (centralized provisioning, WLZ terminology) - both are explained, not left as unstated gaps.

## Microsoft Cloud Security Benchmark (MCSB)

**Correction applied 2026-12-29:** MCSB has moved to **v2 (currently preview)**, superseding v1. The v1 domain set (including "GS" - Governance and Strategy) that an earlier working note assumed is **not the current v2 domain list**. This repository maps against the confirmed current v2 domains. Re-check this table at implementation time in case v2 leaves preview with further changes - see [`references.md`](references.md).

| MCSB v2 domain | Status | Decisions | Notes |
|---|---|---|---|
| NS - Network Security | Covered | DEC-030-043, 072, 073 | Two items Validation Required |
| IM - Identity Management | Covered | DEC-010-021, 074-077 | |
| PA - Privileged Access | Covered | DEC-016-019, 076 | |
| DP - Data Protection | Partial | DEC-048, 049 | Key Vault/encryption designed; data classification and DLP are workload-level, out of scope |
| AM - Asset Management | Covered | DEC-022-029, 029 (tagging) | |
| LT - Logging and Threat Detection | Covered | DEC-051-053 | Depends on VNet flow logs, not NSG flow logs - see [`validation.md`](validation.md) |
| IR - Incident Response | Partial | DEC-047, SOP-14 | Sentinel + SOP designed; staffed 24×7 SOC explicitly out of scope |
| PV - Posture and Vulnerability Management | Covered | DEC-044, 045 | Defender for Cloud + CSPM |
| ES - Endpoint Security | Out of Scope | - | Endpoint/MDM/Intune explicitly excluded (DEC-014) |
| BR - Backup and Recovery | Partial | DEC-054 | Native backup where supported; no universal vault |
| DS - DevOps Security | Partial | DEC-060, 066, 078, 079 | Platform automation covered; application-level secure SDLC out of scope |
| AI - Artificial Intelligence Security *(new in v2)* | Out of Scope | - | No AI workload design in this framework |

These are **starting hypotheses at domain level**, not a verified per-control audit. Refine to individual MCSB controls at implementation time, and keep this table in sync if/when MCSB v2 exits preview.

## Zero Trust

Microsoft's current Zero Trust framing (checked 2026-12-29) is "assume breach, never trust, always verify" - functionally the same three concepts this framework was designed against (verify explicitly / least privilege / assume breach), with slightly updated top-level wording. Mapping:

| Zero Trust concept | Status | Decisions |
|---|---|---|
| Verify explicitly | Covered | FIDO2 (DEC-015), Conditional Access (DEC-015, 074), device identity (DEC-074), location checks (DEC-015) - all **explicitly documented as asserted at specific points, not continuously re-verified per request** |
| Least privilege | Covered | PIM (DEC-016-019, 076), RBAC (DEC-079), scoped automation identities (DEC-020, 066) |
| Assume breach | Covered | Network segmentation (DEC-030, 031, 037), monitoring (DEC-047, 051-053), customer isolation (DEC-047, 065, 066) |

## Well-Architected Framework (WAF)

Current pillars confirmed (checked 2026-12-29): Reliability, Security, Cost Optimization, Operational Excellence, Performance Efficiency.

| Pillar | Status | How addressed |
|---|---|---|
| Security | Covered - primary focus of this framework | All of Section identity/network/security decisions |
| Reliability | Partial | Recovery (DEC-054), change control (DEC-007), network/workload isolation (DEC-025, 030) - workload-level reliability design is out of scope |
| Cost Optimization | Covered | Budgets/alerts (DEC-059), Advisor (DEC-055) |
| Operational Excellence | Covered | SOPs ([`sop/`](sop/)), IaC (DEC-060), drift detection (DEC-068) |
| Performance Efficiency | Partial | Platform foundation only (e.g. firewall/gateway SKU selected by need) - workload-level performance design is explicitly out of scope |

## Azure Verified Modules (AVM)

AVM is the first-choice module source (DEC-039, DEC-060) for every Terraform-managed resource type this framework touches. Module availability and version compatibility for IPAM/AVNM specifically is **Validation Required** (TBD-009); general AVM module availability for standard resources (VNet, Firewall, Key Vault, Storage, Policy assignment) was not individually re-verified module-by-module in this pass - confirm at implementation time against the AVM index (see [`references.md`](references.md)).

## Explicit omissions

This framework does **not** claim coverage of: endpoint compliance/MDM, application data governance/classification, a full Security Operations Center, secure SDLC for application code, or business/commercial strategy. These are named here, not silently absent.

---

**Standing reminder:** architectural coverage is never equivalent to compliance, certification, or implementation evidence. Every "Covered" row above is a design claim; [`validation.md`](validation.md) is where that claim gets tested.
