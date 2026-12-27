# SOP-15 - Operational Incident Management

| | |
|---|---|
| **Decisions** | DEC-053, 055 |
| **Related SOPs** | [SOP-14 Security Incident Response](sop-14-security-incident-response.md), [SOP-16 Backup & Restore](sop-16-backup-restore.md) |

## Purpose
Respond to operational alerts (availability, performance, platform health) distinctly from security incidents.

## Trigger
An Azure Monitor alert fires, or Service Health/Resource Health reports a platform issue.

## Responsibilities
- **Platform Operator** - triages and resolves.
- **Owner assigned per Action Group** - is notified and accountable for follow-up.

## Prerequisites
Alerting and Action Groups are configured and tested (DEC-053).

## Workflow

```mermaid
flowchart LR
  Alert[Alert fires] --> Triage[Triage: scope + impact]
  Triage --> Escalate{Needs escalation?}
  Escalate -->|Yes| Esc[Escalate to assigned owner]
  Escalate -->|No| Resolve[Resolve directly]
  Esc --> Resolve
  Resolve --> Validate[Validate recovery]
  Validate --> Followup[Follow-up / root cause note]
```

## Security Controls
If triage reveals a security dimension (e.g. an availability issue caused by unauthorized change), it is redirected into [SOP-14](sop-14-security-incident-response.md) rather than handled purely as operational.

## Validation
Confirm the underlying condition is actually resolved (e.g. via Resource Health or a repeated check), not just that the alert stopped firing.

## Recovery
Where recovery requires restoring data, hand off to [SOP-16 Backup & Restore](sop-16-backup-restore.md); where it requires infrastructure rollback, hand off to [SOP-05 Change Management](sop-05-change-management.md).

## Evidence
Alert record, triage notes, resolution/escalation record, validation confirmation, follow-up/root-cause note.

## References
[`../decisions.md`](../decisions.md) DEC-053/055.
