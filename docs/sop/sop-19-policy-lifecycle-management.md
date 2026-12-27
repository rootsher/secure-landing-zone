# SOP-19 - Policy Lifecycle Management

| | |
|---|---|
| **Decisions** | DEC-056, 057, 081 |
| **Related SOPs** | [SOP-13 Security Exception Management](sop-13-security-exception-management.md), [SOP-18 Drift Management](sop-18-infrastructure-drift-management.md) |
| **Validation** | TBD-010 |

## Purpose
Introduce, test, and roll out Azure Policy safely - enforcement-first on greenfield, staged on brownfield, never applied blind.

## Trigger
A new control needs policy enforcement, or an existing policy needs to change scope/effect.

## Responsibilities
- **Governance Operator** - selects and owns the policy.
- **Platform Operator** - tests the effect before wide rollout.

## Prerequisites
Built-in/ALZ catalog definitions are checked first; a custom policy is written only to fill a genuine, confirmed gap (DEC-056).

## Workflow

```mermaid
flowchart TD
  Need[Control needs enforcement] --> Select[Select built-in / ALZ catalog first; custom only if gap confirmed]
  Select --> TestEffect[Test effect in isolation: Deny/Audit/Modify/DINE]
  TestEffect --> Green{Greenfield or brownfield target?}
  Green -->|Greenfield| Enforce[Enforce before workload lands]
  Green -->|Brownfield| Assess[Assess current compliance]
  Assess --> Remediate[Staged remediation]
  Remediate --> EnforceB[Enforce once remediated]
  Enforce --> Monitor[Continuous monitoring]
  EnforceB --> Monitor
```

## Security Controls
"Audit" alone is never presented as enforcement (DEC-057). Every Modify/DeployIfNotExists policy has one explicit, documented resource/property owner - never a blanket `ignore_changes` worked around it (DEC-081).

## Validation
Test that the Deny effect actually blocks non-compliant creation, not just that it reports non-compliance (TBD-010). Confirm staged brownfield remediation doesn't create an endless remediate/drift loop with [SOP-18](sop-18-infrastructure-drift-management.md).

## Recovery
If a policy rollout breaks a legitimate workflow, roll back the assignment via [SOP-05 Change Management](sop-05-change-management.md) - do not patch around it with a manual exemption outside [SOP-13](sop-13-security-exception-management.md).

## Evidence
Policy selection rationale, effect test result, compliance assessment (brownfield), remediation record, final enforcement confirmation.

## References
[`../decisions.md`](../decisions.md) DEC-056/057/081; [`../validation.md`](../validation.md) TBD-010; [`../architecture/security-management.md`](../architecture/security-management.md).
