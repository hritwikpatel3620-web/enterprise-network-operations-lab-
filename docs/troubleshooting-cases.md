# Networking troubleshooting case studies

These 20 cases summarize the author’s reported completed hands-on home-lab troubleshooting work, based on the networking interview-preparation scenarios. They are reconstructed technical case descriptions rather than original Jira exports. The case IDs below are documentation labels; no historical issue keys, exact root-cause observations, measured results or timestamps are invented. The diagnostic evidence and validation sections describe what supports the investigation, not fabricated output.

For hardware-specific Wi-Fi or managed switching, see the [architecture limitations](architecture.md#hardware-specific-scenarios). Use real artifacts when available.

## NET-01 — DHCP — APIPA address

**Reported symptom:** One Windows client reports no connectivity and has a 169.254.x.x address.

**Triage and investigation:** Inspect link and adapter state; compare another client in the same segment; record ipconfig /all, DHCP enabled, address, mask, gateway, DNS; release/renew where safe; inspect DHCP service, scope and relay configuration if multiple clients affected; packet capture DORA if necessary.

**Root-cause reasoning:** An APIPA address indicates the client did not obtain a valid IPv4 lease. It does not prove which individual DORA stage failed. Compare endpoints and capture/inspect the exchange to locate the failure.

**Remediation and validation:** Restore the affected link, DHCP reachability or DHCP service/relay as supported by evidence; renew lease; verify expected address, gateway, DNS and original service.

**Evidence to retain:** Before/after ipconfig; DHCP lease or packet capture excerpt; Jira notes.

---

## NET-02 — DHCP — new clients cannot obtain leases

**Reported symptom:** New clients receive APIPA addresses while existing clients retain connectivity.

**Triage and investigation:** Check affected segment, current leases, DHCP scope statistics, available addresses, exclusions, reservations and lease durations. Verify DHCP requests actually reach the server and check policy/relay if scope has capacity.

**Root-cause reasoning:** Existing clients with leases may continue working during a DHCP outage. Scope exhaustion becomes the confirmed diagnosis only when availability and request handling support it.

**Remediation and validation:** Correct incorrect exclusions or planned pool capacity; adjust lease duration only when justified; validate new test client receives an appropriate lease and existing clients remain healthy.

**Evidence to retain:** Scope statistics and lease records; new-client lease validation.

---

## NET-03 — DNS — internal access works but websites fail

**Reported symptom:** A user can reach an internal file service but cannot open websites.

**Triage and investigation:** Check ipconfig /all, gateway reachability and external IP connectivity; query public names via the configured DC DNS using nslookup or Resolve-DnsName; inspect server recursion/forwarders and relevant firewall rules. Test actual HTTPS connectivity.

**Root-cause reasoning:** An external IP reachable while name lookup fails supports a DNS issue; lack of ICMP response alone does not prove loss of internet access. Internal name resolution can work while external forwarding fails.

**Remediation and validation:** Correct DNS configuration or forwarder reachability; keep domain members using internal AD DNS; clear stale client cache when appropriate; verify internal AD names and external websites.

**Evidence to retain:** Client resolver settings, query results and browser/application retest.

---

## NET-04 — DNS — some domains work, others fail

**Reported symptom:** One user can load some sites but a particular domain does not resolve.

**Triage and investigation:** Compare affected and known-good clients; query the configured DNS server for affected names and record response status/records; examine cache, zone and forwarding behavior; compare application behavior after successful resolution.

**Root-cause reasoning:** NXDOMAIN, timeout and valid resolution followed by HTTPS failure indicate different investigation paths. A successful DNS query does not establish that the application is accessible.

**Remediation and validation:** Correct stale cache, zone/record or forwarding issue if confirmed; avoid overriding intentional DNS policy; verify the specific domain and known-good sites.

**Evidence to retain:** DNS query outputs and application validation.

---

## NET-05 — Wi-Fi — client cannot connect

**Reported symptom:** A laptop cannot connect to its approved wireless network.

**Triage and investigation:** Determine whether other networks appear; check radio state, adapter/driver, SSID visibility and signal; compare another endpoint; check authentication and association logs where available. Confirm address and gateway after association.

**Root-cause reasoning:** Failures before association/authentication are different from post-association DHCP or internet failure. Physical Wi-Fi investigation requires a real wireless interface or suitable hardware; a virtual NIC alone is not a radio.

**Remediation and validation:** Restore adapter/profile/authentication settings supported by evidence; reconnect to approved SSID; confirm valid lease and application access.

**Evidence to retain:** Wireless connection status, adapter settings and post-connect IP configuration.

---

## NET-06 — Ethernet — intermittent drops

**Reported symptom:** A wired connection repeatedly disconnects or has packet loss.

**Triage and investigation:** Check link indicators, cable/port, adapter events and link speed; monitor continuous tests; compare known-good cable/port; inspect switch errors and link events where managed hardware is available.

**Root-cause reasoning:** Time-correlated link events and increasing interface error counters can support a physical or interface fault. Packet loss alone is not sufficient to establish the cause.

**Remediation and validation:** Replace or reseat faulty cable or restore correct interface settings; run sustained connectivity tests and confirm the user application is stable.

**Evidence to retain:** Link events, counters where available and sustained post-fix tests.

---

## NET-07 — VLAN — newly connected device has no usable IP

**Reported symptom:** A device moved to a new port or logical segment cannot obtain an IP or reach expected resources.

**Triage and investigation:** Inspect endpoint network config; identify assigned VMware host-only segment or physical switch access VLAN; verify VLAN membership, trunk path (where present), gateway and DHCP scope/relay; compare known-good member.

**Root-cause reasoning:** A wrong segment can explain a missing or incorrect DHCP lease. Scope and transport problems remain alternatives until checked.

**Remediation and validation:** Restore intended network/VLAN attachment and verify appropriate address, gateway, DNS and approved service access.

**Evidence to retain:** Segment or VLAN configuration; before/after address and reachability tests.

---

## NET-08 — VLAN — access to only some internal resources

**Reported symptom:** A client can reach its own network but selected resources in another segment fail.

**Triage and investigation:** Verify source/destination network boundaries and masks; test gateway and routes; inspect inter-VLAN firewall policy, target service port and logs; compare other clients with same authorized role.

**Root-cause reasoning:** Successful local connectivity with remote service failure narrows the investigation to routing, policy or destination service, but does not uniquely identify any one of these.

**Remediation and validation:** Restore the required route or narrow authorized policy, or escalate destination service issue; validate allowed access and continued isolation of prohibited traffic.

**Evidence to retain:** Routes, policy/log excerpts and test of allowed/denied service paths.

---

## NET-09 — Switch / router — newly configured port does not forward

**Reported symptom:** A newly configured port reports link but traffic does not pass as expected.

**Triage and investigation:** On supported managed devices, inspect administrative/operational state, port configuration, access/trunk assignment, VLAN existence and spanning-tree forwarding state. Check known-good port and endpoint configuration. In VMware validate vNIC and assigned virtual network.

**Root-cause reasoning:** Link-up does not guarantee forwarding. A blocked STP port, wrong logical segment or admin/configuration mismatch requires different remediation.

**Remediation and validation:** Restore approved port/segment configuration; avoid disabling loop prevention simply to achieve forwarding; verify link, correct IP and target service.

**Evidence to retain:** Port configuration and status; endpoint result. Managed-device tooling depends on actual hardware/simulator.

---

## NET-10 — Switch security — expected device silently blocked

**Reported symptom:** A connected endpoint cannot communicate despite an active link and a correct intended VLAN.

**Triage and investigation:** Inspect managed switch port-security status, secure MAC entries, violation counters and logs; compare expected MAC and authorized attachment; verify DHCP and other clients separately.

**Root-cause reasoning:** Port-security violations can be a cause only if supported by counters/state/logs. VLAN or endpoint problems can look similar.

**Remediation and validation:** Clear stale entries or adjust authorized MAC policy according to approved design; restore interface only after resolving the violation; verify legitimate connectivity and continued security enforcement.

**Evidence to retain:** Port-security status, approved change and validation. Feature requires a suitable managed device or simulator.

---

## NET-11 — Firewall — new application cannot reach server

**Reported symptom:** New application deployment fails to connect to its backend service.

**Triage and investigation:** Identify source, destination, protocol and port; confirm route and target service listening state; run Test-NetConnection for TCP; inspect pfSense rule order, interface, state and matching logs.

**Root-cause reasoning:** A firewall denial is confirmed by a matching observed traffic decision or controlled test; a closed server port is a competing explanation.

**Remediation and validation:** Apply a narrowly scoped approved allow rule if needed, not a blanket permit; validate target application and ensure unrelated access remains restricted.

**Evidence to retain:** Connection test, firewall log/rule and successful service test.

---

## NET-12 — Firewall — previously working connection fails

**Reported symptom:** A previously working application connection stops after a routine change.

**Triage and investigation:** Record scope and recent changes; compare current policy, rule order, aliases, interfaces and relevant states/logs against baseline; check destination service and route.

**Root-cause reasoning:** Temporal association with a change is a hypothesis; compare configuration and log evidence to establish whether a rule or another dependency caused the failure.

**Remediation and validation:** Rollback or correct the verified misconfiguration; avoid unnecessary broad policy changes; retest original flow and approved adjacent services.

**Evidence to retain:** Before/after policy evidence, relevant logs and validation.

---

## NET-13 — Subnetting — office network address capacity

**Reported symptom:** A segment runs out of available host addresses faster than expected.

**Triage and investigation:** Calculate usable IPv4 address capacity from prefix and role; account for reserved/network/broadcast addresses, exclusions and fixed allocations; compare DHCP scope availability and observed growth.

**Root-cause reasoning:** An address pool can be constrained by subnet capacity or scope configuration, not merely the nominal subnet size.

**Remediation and validation:** Document capacity and propose controlled scope expansion or new non-overlapping subnet/segment where design requires it; update routes, gateways, policies and DHCP options only under agreed change; validate connectivity.

**Evidence to retain:** Addressing calculation, scope stats, proposed or approved design and retest.

---

## NET-14 — Subnetting — overlapping site prefixes

**Reported symptom:** Two lab networks use overlapping IP ranges and remote destinations are ambiguous or unreachable.

**Triage and investigation:** Compare each site's prefixes and routing table; determine longest-prefix and local connected route behavior; trace target selection and review inter-site transport/policy.

**Root-cause reasoning:** Overlapping connected prefixes can make remote destinations appear local. Simply adding a broad route may not resolve it.

**Remediation and validation:** Use a planned unique addressing scheme; renumber one isolated segment and update DHCP/DNS/routes/firewall dependencies, or evaluate a controlled translation design where renumbering is unavailable; validate both directions.

**Evidence to retain:** Address plan, route table, before/after path and service tests.

---

## NET-15 — VPN — connected but internal resources inaccessible

**Reported symptom:** A remote user establishes VPN connectivity but cannot reach an internal resource.

**Triage and investigation:** Record VPN-assigned address, routing table and DNS while connected; test authorized target by IP and then name; inspect split-tunnel routes, overlap, firewall policy and remote return path.

**Root-cause reasoning:** A tunnel status of connected does not guarantee routes, DNS or access policy. IP versus hostname tests help differentiate these dependencies.

**Remediation and validation:** Correct missing routes, resolver settings or narrow firewall policy if evidenced; verify target by name and IP and confirm intended split-tunnel behavior.

**Evidence to retain:** VPN status, route and DNS evidence, approved service test.

---

## NET-16 — VPN — certificate-related connection error

**Reported symptom:** A VPN client cannot establish the tunnel and shows a certificate error.

**Triage and investigation:** Capture exact error and client time; inspect certificate validity, chain, trust, expected identity and VPN/client logs; distinguish authentication from transport failures.

**Root-cause reasoning:** A certificate error needs a specific trust/validity diagnosis; bypassing validation is not a suitable fix.

**Remediation and validation:** Install the verified trusted chain or renew/replace the appropriate certificate through the legitimate configuration process; correct time if necessary; confirm negotiation and intended access.

**Evidence to retain:** Sanitized error/event log, certificate metadata without private key, successful connection.

---

## NET-17 — Routing — local subnet reachable but not beyond

**Reported symptom:** A client communicates with local peers but cannot contact remote networks.

**Triage and investigation:** Inspect IP configuration and mask, configured default gateway and route print; test gateway or ARP/neighbor state; inspect upstream routes and reverse path; use service-port tests when ICMP is blocked.

**Root-cause reasoning:** Local LAN reachability does not verify correct gateway or routing. An incorrect mask can also make a remote address appear local.

**Remediation and validation:** Restore approved gateway, mask or route; verify remote target, DNS and application access; avoid disabling firewall as a diagnostic shortcut.

**Evidence to retain:** Before/after IP and route details, path tests and service validation.

---

## NET-18 — Routing — one remote site unreachable

**Reported symptom:** Other network routes work but a specific remote site is unavailable.

**Triage and investigation:** Compare known-good destinations; inspect traceroute with caution, route table, next hop, tunnel/transport status and return routes; check policy and remote host state.

**Root-cause reasoning:** A missing route can coexist with a functioning tunnel. Nonresponsive traceroute hops may simply rate-limit or filter ICMP; use routing and log evidence to confirm fault location.

**Remediation and validation:** Restore the verified specific route or transport configuration, or escalate physical/remote dependency; validate connectivity in both directions and original service.

**Evidence to retain:** Route/tunnel status, relevant logs, before/after end-to-end test.

---

## NET-19 — Connectivity — vague network slowness

**Reported symptom:** A user reports that 'the network is slow' without identifying a service.

**Triage and investigation:** Clarify affected application, timing, location and whether multiple users are affected; compare latency/loss and application performance; use repeated path tests and interface statistics if available; inspect server/application dependency as needed.

**Root-cause reasoning:** Latency variation can indicate congestion, wireless or host load, but is not proof of any one cause. A slow ICMP reply at an intermediate hop with healthy later hops is not necessarily a forwarding bottleneck.

**Remediation and validation:** Remediate confirmed interface/link/utilization problem or escalate application/server bottleneck; verify original task performance against baseline, not only ping.

**Evidence to retain:** Scope notes, comparative test results and user-facing performance retest.

---

## NET-20 — Connectivity — correlated multi-user incidents

**Reported symptom:** Multiple reports appear unrelated: VPN interruptions, printing failures and website timeouts.

**Triage and investigation:** Correlate time, network segment, shared uplink and services; inspect interface events/counters and firewall/network alerts; compare unaffected network segment; seek corroboration across the tickets.

**Root-cause reasoning:** Shared infrastructure and aligned timing support a common-cause hypothesis, but require supporting telemetry or controlled validation. Do not treat simultaneous symptoms as proof.

**Remediation and validation:** Correct a confirmed common infrastructure fault once; cross-reference related Jira tickets; validate each affected service and monitor for recurrence.

**Evidence to retain:** Sanitized related-ticket timeline, network telemetry and per-service validation.

