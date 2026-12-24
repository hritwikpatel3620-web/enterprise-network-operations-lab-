# Screenshots and evidence

This directory is the collection point for **authentic, sanitized lab screenshots**. Original screenshots have not been supplied for this update, so no screenshots or command outputs are fabricated or represented as completed evidence.

## Screenshot checklist

| Category | Capture | Suggested filename |
| --- | --- | --- |
| VMware | VM inventory for laptop A | `01-host-a-vm-inventory.png` |
| VMware | VM inventory for laptop B | `02-host-b-vm-inventory.png` |
| VMware | WAN bridged adapter and internal host-only adapter settings | `03-vm-network-adapters.png` |
| pfSense | Interface assignments and routes, with sensitive details redacted | `04-pfsense-interfaces.png` |
| pfSense | Relevant firewall rules and logs | `05-pfsense-rules.png` |
| Windows Server | AD DS/DNS roles and DC status | `06-ad-ds-dns.png` |
| Windows Server | DNS zones and domain member DNS settings | `07-dns-configuration.png` |
| Windows endpoint | Domain membership and healthy IP configuration | `08-domain-client.png` |
| Claude | Sanitized ticket-generation conversation or integration | `09-claude-ticket-generation.png` |
| Jira | Incident queue and original reporter symptom | `10-jira-incident-intake.png` |
| Troubleshooting | Actual before/after command or console output | `CASE-ID-before.png`, `CASE-ID-after.png` |
| Jira | Sanitized resolution and closure work notes | `CASE-ID-jira-resolution.png` |

## Evidence conventions

For each case, capture symptom, diagnostic evidence, configuration change (where appropriate), post-fix validation and actual Jira resolution. Link original screenshots to the relevant case documentation once uploaded. Do not generate imitation screenshots or mix illustrative diagrams with original evidence.

Redact passwords, tokens, keys, public IPs, personal identifiers, real organization names, account identifiers, Jira tenant URLs and other non-essential private details. Check that image metadata does not reveal private information. Do not publish full firewall backups or domain exports.

The [logical architecture diagram](../docs/architecture.md) and [service desk workflow](../docs/incident-workflow.md) are educational diagrams, not screenshots of historical systems.
