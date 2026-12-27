# SOP-12 - Network Access Management

| | |
|---|---|
| **Decisions** | DEC-032-034, 041, 073 |
| **Blocking validation** | TBD-001, TBD-002, TBD-009 |

## Purpose
Control changes to VPN access classes, firewall/NSG rules, routing, DNS, and IPAM allocation consistently, with every change validated against the default-deny baseline.

## Trigger
A new access class, group, or IP pool is needed; or a firewall/NSG/routing/DNS/IPAM change is requested.

## Responsibilities
- **Platform Operator** - implements via Terraform.
- **Security Operator** - reviews flow/risk impact.

## Prerequisites
Request identifies the specific flow (source, destination, purpose) against the default-deny matrix in [`../architecture/networking.md`](../architecture/networking.md).

## Workflow

```mermaid
flowchart LR
  Req[Request: new group/pool or rule change] --> Risk[Assess against default-deny matrix]
  Risk --> Impl[Implement via Terraform]
  Impl --> DNS[Update DNS/IPAM if applicable]
  DNS --> Test[Test flow - allowed and denied cases]
  Test --> Audit[Audit + close]
```

## Security Controls
Every new allowed flow is explicit and centrally controlled - nothing is opened by editing a rule without a matching change-management record ([SOP-05](sop-05-change-management.md)). IPAM allocation always comes from the PLZ-owned pool (DEC-032, 080) - never an ad-hoc address block.

## Validation
Test both the allowed case **and** an adjacent denied case - e.g. confirm group B still cannot reach what only group A is authorized for (TBD-002). Any change touching the P2S/firewall egress path checks against the still-open TBD-001 blocker before being called production-ready.

## Recovery
A misconfigured rule that opens unintended access is treated as a security-relevant change and rolled back immediately via [SOP-05](sop-05-change-management.md), with an incident review if anything used the unintended path.

## Evidence
Request + risk assessment, Terraform change record, positive and negative test results, audit log.

## References
[`../decisions.md`](../decisions.md) DEC-032-034/041/073; [`../architecture/networking.md`](../architecture/networking.md); [`../validation.md`](../validation.md) TBD-001/002/009.
