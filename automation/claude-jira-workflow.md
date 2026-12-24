# Claude-generated incidents and Jira workflow

The author used Claude as an AI-driven simulated ticket reporter. Claude was informed of the existing VMware, Windows domain and pfSense topology and integrated with Jira for the service ticket flow.

## Design

```mermaid
flowchart LR
  N["Sanitized lab context: VMs, sites, services, dependencies"] --> C["Claude incident generation"]
  C --> J["Jira ticket: reporter symptom, scope, impact"]
  J --> A["Analyst investigates lab"]
  A --> L["Command output, logs, change and validation"]
  L --> J
  L --> E["Sanitized GitHub case evidence"]
```

## Reusable prompt

The following is a reconstructed example of the ticket-generation instructions, not an export of the original Claude integration.

> Act as a simulated employee or service desk reporter in my enterprise home lab. Use only the sanitized topology and service inventory I give you. Generate one realistic network-related incident at a time. Describe the observable symptom in normal user language, identify the affected lab host or service if known, state business impact and give a reproducible description. Do not reveal the root cause, suggest the fix or invent diagnostic output. Do not issue commands or make changes to the VMs. Create the ticket in the connected Jira lab project using the allowed incident fields. Let the analyst investigate and respond.

## Suggested ticket payload structure

These are logical fields for the workflow, not a claim about exact historical Jira API payloads or project custom fields.

| Field | Content |
| --- | --- |
| Summary | Concise reporter symptom |
| Description | What is failing, when noticed, affected service and what still works |
| Issue type | Incident (or equivalent configured project type) |
| Affected asset | Sanitized VM or service label |
| Impact / urgency | Reporter observations for analyst triage |
| Status | New / Open |
| Work notes | Analyst's tests, findings, remediation and validation |

## Separation of responsibilities

- Claude generates realistic symptoms, not unverifiable findings.
- The actual lab fault must exist or be reproduced under controlled conditions.
- The analyst determines root cause based on evidence, not the AI's hidden answer.
- The analyst owns all configuration changes and closure.
- Store integration credentials outside Git and avoid exporting Jira tokens, personal identifiers or tenant URLs.

## Reproducibility

To repeat this setup, configure a Jira test project and an authorized Claude–Jira integration with least-privilege access. Supply the sanitized inventory and use the prompt above. Record the specific integration method and project field mappings when available. The historical integration configuration is not attached.
