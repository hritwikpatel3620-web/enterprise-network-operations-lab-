# Enterprise Network Operations & AI-Assisted Service Desk Lab

**Author:** Hritwik Patel  
**Environment:** VMware-based enterprise network simulation  
**Focus:** Tier 1 / Tier 2 IT support, network operations, incident management and troubleshooting

## Project overview

I built a distributed, virtualized enterprise lab spanning two physical laptops and ten virtual machines. I used pfSense to provide connectivity and firewall enforcement between the lab networks, bridged WAN connectivity, and VMware host-only networks for internal communication. A Windows Server domain controller provided Active Directory Domain Services (AD DS) and DNS; Windows domain members used the domain controller for DNS resolution.

To simulate a real service desk without live clients, I integrated Claude with Jira. Claude was given context about the lab environment and generated realistic user-reported incidents. I investigated those incidents using the live VMs, recorded troubleshooting activity in Jira, and applied and validated corrective actions.

The project demonstrates practical incident handling, not merely theoretical protocol knowledge.

## Lab architecture

```mermaid
flowchart TB
  U["Claude AI: simulated end users"] --> J["Jira: incident queue"]
  J --> A["IT support analyst"]
  subgraph H1["Physical laptop 1 — VMware, 5 VMs"]
    L1["Host-only internal network"]
    DC["Windows Server: AD DS + DNS"]
    W1["Windows domain members / lab services"]
    L1 --- DC
    L1 --- W1
  end
  subgraph H2["Physical laptop 2 — VMware, 5 VMs"]
    L2["Host-only internal network"]
    W2["Windows domain members / lab services"]
    L2 --- W2
  end
  L1 --- F["pfSense: inter-network routing and firewall policy"]
  F --- L2
  F --- B["Bridged WAN connectivity"]
  B --- I["Physical upstream network / Internet"]
  W2 -. "AD and DNS over routed path" .-> DC
  A -. "Diagnose and remediate" .-> L1
  A -. "Diagnose and remediate" .-> L2
```

*Logical topology; device placement, address ranges and number of pfSense instances are intentionally not asserted without the original configuration. Ten total VMs, five per physical host.*

## Technology stack

| Layer | Technology / capability |
| --- | --- |
| Compute | Two physical laptops; VMware Workstation; ten virtual machines |
| Virtual networking | Host-only internal networks and bridged WAN adapters |
| Network security | pfSense routing, stateful firewall policy and network segmentation |
| Identity and name resolution | Windows Server; AD DS; domain controller; DNS; domain-joined Windows members |
| Network troubleshooting | DHCP, DNS, IPv4 subnetting, gateways, VLANs, switching, routing, firewalls, VPN and connectivity diagnostics |
| Service management | Jira incident queue, triage, prioritization, work notes, resolution and closure |
| AI-assisted simulation | Claude-generated incident descriptions based on the lab architecture |
| Documentation | Technical case studies, topology, troubleshooting playbook and evidence index |

## Incident lifecycle

```mermaid
flowchart LR
  C["Claude generates user symptom"] --> J["Jira ticket created"]
  J --> T["Triage: impact and scope"]
  T --> D["Diagnose: gather evidence"]
  D --> R{"Root cause supported?"}
  R -->|No| D
  R -->|Yes| M["Remediate / escalate"]
  M --> V{"Service restored?"}
  V -->|No| D
  V -->|Yes| K["Document validation and close Jira ticket"]
```

## Troubleshooting portfolio

The 20-case technical portfolio covers ten networking domains. The case studies summarize the hands-on troubleshooting scope and the diagnostic logic; original Jira ticket IDs, command output and screenshots have not yet been attached to this public repository.

| Domain | Scenarios |
| --- | --- |
| DHCP | APIPA address; DHCP scope exhaustion |
| DNS | Internal resources work but websites fail; selective domain resolution failure |
| Wi-Fi / Ethernet | Wireless association failure; intermittent Ethernet disconnects |
| VLANs | Incorrect network membership; inter-VLAN access failure |
| Switching / routing devices | Port forwarding failure; port-security restrictions |
| Firewall policy | New application path blocked; previously working connection fails |
| Subnetting | Address capacity exhaustion; overlapping subnets |
| VPN | Tunnel connected but resources unreachable; certificate-related failure |
| Routing | Local subnet works but remote destinations fail; remote site unreachable |
| General connectivity | Network slowness; correlated multi-user incidents |

Read the [20 scenario case studies](docs/troubleshooting-cases.md) for symptom, triage, technical investigation, remediation and validation.

## Repository documentation

- [Architecture and infrastructure](docs/architecture.md)
- [Service desk workflow and escalation](docs/incident-workflow.md)
- [Troubleshooting case studies](docs/troubleshooting-cases.md)
- [Claude–Jira ticket simulation workflow](automation/claude-jira-workflow.md)
- [Incident documentation template](templates/incident-record.md)
- [Screenshots and evidence index](evidence/README.md)

## What this demonstrates

- Troubleshooting from the physical and data-link layers through IP connectivity, routing, DNS and application access.
- Distinguishing endpoint, network, server and application faults using controlled tests and evidence.
- Understanding business impact, prioritizing incidents, documenting root cause and verifying restored service.
- Using AI as a simulated reporter, not as a substitute for hands-on troubleshooting.
- Applying security-aware changes, validating least-privilege firewall access and maintaining reproducible documentation.

## Evidence and scope

This is a self-reported completed **home lab simulation**, not a claim of commercial client incidents or a production service-level agreement. Scenario identifiers in the portfolio are documentation labels, not real Jira issue keys. Technical case studies are reconstructed from the author's interview-preparation material; no unsupported incident timestamps, metrics, outputs or screenshots are represented as original records. Original artifacts can be added after sanitization.

**Author:** Hritwik Patel | [GitHub profile](https://github.com/hritwikpatel3620-web)
