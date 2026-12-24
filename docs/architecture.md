# Lab architecture

## Physical and virtual infrastructure

The environment spans two physical laptops with VMware Workstation and ten VMs (five per host). The author reported 32 GB RAM; the exact host-by-host allocation is not included in the source material. pfSense connects and filters traffic between the two lab networks. Each internal network uses a VMware host-only network, while pfSense WAN connectivity uses a bridged adapter to the physical upstream network.

```mermaid
flowchart TB
  subgraph A["Laptop A · 5 VMs"]
    VA["VMware host-only virtual network A"]
    AD["Windows Server domain controller: AD DS + DNS"]
    EA["Windows domain members"]
    VA --- AD
    VA --- EA
  end
  subgraph B["Laptop B · 5 VMs"]
    VB["VMware host-only virtual network B"]
    EB["Windows domain members and lab services"]
    VB --- EB
  end
  VA --- P["pfSense logical firewall / routing boundary"]
  VB --- P
  P --- W["WAN · VMware bridged adapter"]
  W --- R["Upstream physical network"]
  EB -. "Internal DNS and AD traffic" .-> AD
```

This is a **logical architecture**, not a claim of a particular number of pfSense appliances or network interface assignments. Exact machine names, IP ranges, masks, gateways, firewall interfaces, hypervisor settings and site-to-site transport can be added using sanitized configuration exports. Domain membership applies to Windows members; pfSense is a network appliance and not treated as a domain-joined Windows endpoint.

## Network components and responsibilities

| Component | Function |
| --- | --- |
| Bridged adapter | WAN-facing connectivity to the physical upstream network |
| Host-only network | Internal virtual switching / private guest connectivity within each VMware host |
| pfSense | Default-gateway routing or inter-network firewall boundary; policy enforcement |
| Windows domain controller | Authentication and directory services after AD DS promotion |
| DNS service on DC | Internal name resolution and AD service discovery |
| Windows members | Domain-joined test systems using DC DNS, generating realistic endpoint and application symptoms |
| Claude and Jira | Simulated incident intake and IT service management workflow |

## Domain and DNS setup

1. Install Windows Server and configure stable network addressing appropriate for the internal network.
2. Install AD DS and DNS roles, then promote the server to a domain controller.
3. Configure Windows members to use the DC's DNS service rather than a public resolver directly.
4. Confirm that each Windows member can resolve the AD domain and locate a DC over its actual network path.
5. Join Windows member machines to the domain and verify domain authentication.
6. Confirm routing and firewall permissions needed by Windows domain services and the approved internal applications.

## Baseline validation checklist

Record actual results before and after incidents rather than assuming that reachability implies service health.

| Validation | Suggested evidence |
| --- | --- |
| VM connectivity and adapter mode | VMware network adapter settings and topology |
| Address, mask, gateway, DNS | `ipconfig /all` |
| Local and routed paths | `ping`, `tracert`, `route print` |
| DNS and AD discovery | `nslookup`, `Resolve-DnsName`, `nltest /dsgetdc:<domain>` |
| Relevant service access | `Test-NetConnection <host> -Port <port>` plus actual application test |
| Firewall decision | pfSense rule review, state table and firewall logs |
| DNS service health | DNS Manager, query tests, service/event logs |
| Domain controller health | `dcdiag` and relevant event logs |

A host-only virtual network does not automatically span separate physical hosts. Remote LAN connectivity must be provided by a suitable routed or tunneled path through pfSense. Bridged guest connectivity does not by itself establish an inter-site route. The original configuration is not supplied, so the specific next hops or tunnel mechanism are intentionally left unspecified.

## Lab-only controls

Use snapshots or configuration backups where practical; restrict disruptive changes to the lab. Keep internal DHCP services off bridged physical LANs, preserve firewall management access, test one change at a time and rollback failed changes. Do not publish live addresses, credentials or raw exports without sanitization.

## Hardware-specific scenarios

A standard VMware guest network adapter appears as virtual Ethernet; Wi-Fi radio association requires compatible host/physical or passed-through hardware. Managed switch features such as Cisco port security, spanning tree, access/trunk VLANs and physical CRC counters require an appropriate managed switch or network simulator. The case portfolio documents the troubleshooting methods without claiming a switch vendor, hardware topology or simulator instance that has not been provided.
