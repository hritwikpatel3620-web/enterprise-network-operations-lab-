# IT service desk workflow

## Roles

- **Claude:** simulated end user and ticket generator, informed by the lab topology.
- **Jira:** incident intake, queue, status, priority, work notes and closure.
- **Hritwik Patel:** analyst; investigates real lab behavior, identifies the issue, remediates where authorized, validates recovery and documents the work.

AI-generated symptom descriptions replace real client calls. They do not replace hands-on action, evidence or analyst decisions.

```mermaid
flowchart TD
  T["Ticket received"] --> I["Identify affected user, host, service and scope"]
  I --> P["Set priority by impact and urgency"]
  P --> B["Establish known-good baseline and collect evidence"]
  B --> H["Form and test hypotheses"]
  H --> Q{"Sufficient evidence?"}
  Q -->|No| H
  Q -->|Yes| O{"Within analyst authority?"}
  O -->|No| E["Escalate with evidence and recommended next action"]
  O -->|Yes| R["Apply controlled remediation and document change"]
  E --> V["Validate after resolution"]
  R --> V
  V --> S{"Original symptom gone; no regression?"}
  S -->|No| H
  S -->|Yes| D["Document root cause, user confirmation and close"]
```

## Ticket lifecycle

| Stage | Analyst action |
| --- | --- |
| Open / New | Read symptoms; record affected service/device and context; avoid accepting an assumed diagnosis |
| Triage | Determine one user vs multiple users, impact, urgency, recent changes and reproducibility |
| In progress | Capture address configuration, test network path, query DNS, inspect routes/firewall/logs as relevant |
| Pending / Escalated | Provide evidence, scope, suspected cause, exact tests performed and next recommended action |
| Resolved | Restore approved configuration, test original service, check related connectivity and note the change |
| Closed | Record root cause or remaining uncertainty, validation, evidence references and any prevention actions |

## Example lab prioritization rubric

This is an illustrative rubric, not a claim about an employer SLA or Jira's historical configuration.

| Priority | Impact and urgency |
| --- | --- |
| P1 | Broad critical service outage affecting lab sites or core identity/connectivity |
| P2 | Multiple users or a key service degraded, with little or no workaround |
| P3 | Individual incident impairs normal work |
| P4 | Low-impact incident, information request or planned improvement |

## Diagnostic discipline

1. Reproduce the symptom and compare against a known-good host or network where possible.
2. Work through the dependency chain: link → IP configuration → gateway/routing → DNS → target service.
3. Interpret each result as evidence for or against a hypothesis. A failed ICMP test is not proof that the destination is down.
4. Inspect logs and configuration before changing infrastructure.
5. Make the smallest authorized change, record rollback and verify the original user-facing service.
6. Recheck key adjacent services to catch regressions. Escalate if root cause remains uncertain.

## Evidence policy

Link genuine Jira records, sanitized command output and screenshots where available. Public documentation uses case labels rather than inventing ticket IDs. Avoid including actual client names, email addresses, account identifiers, secrets or proprietary configuration.
