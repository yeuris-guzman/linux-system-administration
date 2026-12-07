# INC-001 — External Network Connectivity Failure

## 1. Incident Overview

| Attribute | Details |
|---|---|
| Ticket ID | INC-001 |
| Incident | External Network Connectivity Failure |
| Project | Homelab 1 — Ubuntu Server & Remote Administration |
| Completion date | August 31, 2026 |
| Classification | Independently completed troubleshooting ticket |
| Environment | Controlled Linux homelab |
| Affected system | Ubuntu-Server01 |
| Technical category | Network connectivity and IPv4 routing |
| Root cause | Missing default route |
| Resolution | Restore the default IPv4 route |
| Status | Resolved — runtime connectivity restored |

This ticket demonstrates independent Linux network troubleshooting through systematic fault isolation, routing table analysis, targeted remediation, and functional connectivity verification.

The incident was completed within an isolated homelab environment rather than a production network.

---

## 2. Reported Issue

Ubuntu-Server01 was running and accessible locally, but users reported that it could no longer access resources outside its local network.

External connectivity had previously worked normally.

The troubleshooting objectives were to:

- Reproduce the reported connectivity failure.
- Identify the affected network layer.
- Determine the immediate technical cause.
- Restore external connectivity.
- Verify local and external network functionality.
- Consider whether additional persistent configuration investigation was necessary.

---

## 3. Lab Environment

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 |
| Hypervisor | Oracle VirtualBox |
| Guest operating system | Ubuntu Server 24.04 LTS |
| Virtual machine | Ubuntu-Server01 |
| Hostname | ubuntu-server01 |
| Network mode | VirtualBox NAT |
| Network interface | enp0s3 |
| IPv4 address | 10.0.2.15/24 |
| Connected IPv4 subnet | 10.0.2.0/24 |
| Expected default gateway | 10.0.2.2 |
| External test destination | 8.8.8.8 |

The environment details provide context for the incident. The incident-specific evidence establishes the interface, IPv4 address, connected subnet, gateway, and external test destination.

---

## 4. Technologies & Tools

| Technology or tool | Purpose |
|---|---|
| Ubuntu Server | Affected Linux operating system |
| Oracle VirtualBox | Virtualized lab infrastructure |
| VirtualBox NAT | Guest network connectivity |
| iproute2 | Interface, addressing, and routing inspection |
| ping | ICMP-based IPv4 connectivity testing |
| IPv4 | Network-layer addressing and communication |
| Default routing | Forwarding traffic toward nonlocal destinations |
| Linux CLI | Diagnostic investigation and remediation |

The primary commands used during this ticket were:

```bash
ip link
ip -4 addr
ip route
ping
```

---

## 5. Network Architecture

The lab uses a VirtualBox NAT network.

Ubuntu-Server01 communicates with its directly connected subnet and uses the VirtualBox NAT gateway for external IPv4 connectivity.

```mermaid
flowchart LR
    A["Ubuntu-Server01"] --> B["enp0s3"]
    B --> C["10.0.2.15/24"]
    C --> D["VirtualBox NAT gateway: 10.0.2.2"]
    D --> E["Host network and upstream connectivity"]
    E --> F["External destination: 8.8.8.8"]
```

### Expected IPv4 Configuration

| Network component | Expected configuration |
|---|---|
| Interface | enp0s3 |
| Guest IPv4 address | 10.0.2.15 |
| Prefix length | /24 |
| Subnet mask | 255.255.255.0 |
| Connected subnet | 10.0.2.0/24 |
| Default gateway | 10.0.2.2 |
| Default route | 0.0.0.0/0 via 10.0.2.2 |

The diagram represents the logical connectivity path rather than a packet capture or independently retained topology screenshot.

---

## 6. Troubleshooting Methodology

The investigation followed a layered network troubleshooting approach.

```mermaid
flowchart TD
    A["Reproduce reported connectivity failure"] --> B["Inspect network interface"]
    B --> C["Verify IPv4 addressing"]
    C --> D["Inspect routing table"]
    D --> E["Test local gateway"]
    E --> F["Test external IPv4 destination"]
    F --> G["Identify affected network layer"]
    G --> H["Implement targeted correction"]
    H --> I["Retest local and external connectivity"]
    I --> J["Document findings and remaining limitations"]
```

The diagnostic sequence was designed to narrow the possible causes through evidence.

| Diagnostic layer | Investigation objective |
|---|---|
| Interface | Determine whether the expected network interface is available. |
| IPv4 addressing | Determine whether the expected address and prefix are present. |
| Routing | Determine whether connected and default routes exist. |
| Local connectivity | Determine whether the expected gateway is reachable. |
| External connectivity | Determine whether traffic can reach an external IPv4 destination. |
| DNS | Investigate hostname resolution if external IP connectivity succeeds. |
| Application | Investigate the affected application if lower-layer tests succeed. |

DNS and application-layer testing represent additional troubleshooting stages when applicable.

They were not separately documented as completed during this ticket.

---

## 7. Investigation & Evidence

### Step 1 — Verify Network Interface State

The first diagnostic step was to inspect the expected network interface.

```bash
ip link show enp0s3
```

Documented result:

```text
state UP
```

#### Interpretation

The expected interface reported an operational state of UP.

Administrative enablement and operational link state are related but distinct conditions.

An administratively enabled interface does not necessarily have an operational link, and an interface reporting UP does not independently establish complete network functionality.

Subsequent addressing and connectivity tests provided additional evidence of network functionality.

---

### Step 2 — Verify IPv4 Addressing

The next step was to inspect the interface's IPv4 configuration.

```bash
ip -4 addr show enp0s3
```

Documented result:

```text
inet 10.0.2.15/24
```

#### IPv4 Address Interpretation

| Attribute | Value |
|---|---|
| IPv4 address | 10.0.2.15 |
| Prefix length | /24 |
| Subnet mask | 255.255.255.0 |
| Connected subnet | 10.0.2.0/24 |
| Expected gateway | 10.0.2.2 |

The expected IPv4 address and prefix were present.

The guest address and expected gateway belonged to the same IPv4 subnet.

This supported investigating routing rather than immediately changing the interface's IPv4 configuration.

A valid-looking IPv4 address alone does not establish successful network communication. The subsequent gateway test provided additional functional evidence.

---

### Step 3 — Inspect the IPv4 Routing Table

The routing table was inspected using:

```bash
ip route
```

The original incident record summarizes the result as:

```text
Local subnet route present; default route missing
```

#### Routing Interpretation

The server retained a route for its directly connected IPv4 subnet:

```text
10.0.2.0/24
```

However, the expected default route was absent.

A connected subnet route allows the operating system to select a path toward destinations within that subnet.

A default route provides a fallback path for destinations that do not match a more-specific applicable route.

The missing default route was therefore a significant finding.

#### Conceptual Routing State

| Destination | Routing behavior before repair |
|---|---|
| 10.0.2.0/24 | Directly connected network |
| 10.0.2.2 | Reachable through the connected subnet |
| 8.8.8.8 | No applicable route established in the documented routing state |
| Other nonlocal IPv4 destinations | Require an applicable route |

This table explains the documented routing condition. It is not presented as verbatim terminal output.

---

### Step 4 — Test Local Gateway Connectivity

The expected gateway was tested using:

```bash
ping -c 4 10.0.2.2
```

Documented result:

```text
0% packet loss
```

#### Interpretation

The server successfully communicated with the local gateway using ICMP.

This established functional connectivity between Ubuntu-Server01 and the expected gateway during the test.

The result supported the following conclusions:

- The interface could communicate over the local network.
- The IPv4 configuration supported communication with the gateway.
- Local connectivity remained available despite the missing default route.

A reachable gateway does not independently establish that the gateway can forward traffic successfully to every external destination.

---

### Step 5 — Test External IPv4 Connectivity

An external IPv4 address was tested directly:

```bash
ping -c 4 8.8.8.8
```

Documented result:

```text
Network is unreachable
```

#### Interpretation

The operating system reported that the destination was unreachable through the available routing configuration.

The error was consistent with the missing default route identified during routing table inspection.

Testing an external IPv4 address directly avoided introducing hostname resolution as a dependency of this diagnostic test.

The combined evidence supported isolating the immediate failure to IPv4 routing.

DNS was not established as the cause of the observed failure.

---

### Investigation Summary

| Diagnostic command | Documented result | Diagnostic significance |
|---|---|---|
| `ip link show enp0s3` | State UP | Expected interface available |
| `ip -4 addr show enp0s3` | 10.0.2.15/24 | Expected IPv4 configuration present |
| `ip route` | Connected route present; default route missing | Routing configuration fault identified |
| `ping -c 4 10.0.2.2` | 0% packet loss | Local gateway reachable |
| `ping -c 4 8.8.8.8` | Network is unreachable | External IPv4 connectivity unavailable |

The diagnostic findings were mutually consistent.

The server retained local network functionality but lacked an applicable route toward the tested external destination.

---

## 8. Root Cause

### Confirmed Immediate Technical Cause

Ubuntu-Server01 was missing its default IPv4 route.

The operating system retained a route to its directly connected `10.0.2.0/24` subnet, which explained why the local gateway remained reachable.

However, the routing configuration did not provide an applicable path toward the tested external IPv4 destination.

### Why Local Connectivity Still Worked

The gateway address, `10.0.2.2`, belonged to the directly connected subnet.

Communication with that address did not require the missing default route.

The external destination, `8.8.8.8`, was outside the connected subnet and required an applicable route.

### Underlying Cause

The original incident record does not establish why the default route became absent.

Possible investigation areas in a comparable incident include:

- Manual runtime route removal.
- DHCP configuration or lease-related problems.
- Persistent network configuration errors.
- Network service reconfiguration.
- Incorrect administrative changes.

These are supplementary diagnostic possibilities, not confirmed causes of this incident.

The missing route was the confirmed immediate technical cause. The event responsible for removing or failing to establish that route was not retained.

---

## 9. Resolution

The missing default route was restored using:

```bash
sudo ip route add default via 10.0.2.2 dev enp0s3
```

### Command Breakdown

| Command component | Purpose |
|---|---|
| `sudo` | Execute with the required administrative privileges. |
| `ip` | Access Linux network configuration functionality. |
| `route` | Operate on routing information. |
| `add` | Add a routing entry. |
| `default` | Specify the default destination prefix. |
| `via 10.0.2.2` | Specify the next-hop gateway. |
| `dev enp0s3` | Associate the route with the intended interface. |

For IPv4, the default destination prefix is:

```text
0.0.0.0/0
```

### Corrective Action Rationale

A separate route to every external IPv4 destination was not required.

The default route provides a path for destinations that do not match a more-specific applicable route.

The documented corrective action targeted the identified routing fault without requiring changes to:

- The existing IPv4 address.
- The subnet prefix.
- The connected subnet route.
- DNS configuration.
- Firewall configuration.
- SSH configuration.
- Unrelated services.

This approach reinforces the principle of making the minimum necessary change supported by the diagnostic evidence.

### Before Resolution

```mermaid
flowchart LR
    A["Ubuntu-Server01"] --> B["Connected subnet: 10.0.2.0/24"]
    B --> C["Gateway: 10.0.2.2"]
    A --> D["Route lookup for 8.8.8.8"]
    D --> E["No applicable route"]
```

Local connectivity remained available, but the external connectivity test failed.

### After Resolution

```mermaid
flowchart LR
    A["Ubuntu-Server01"] --> B["Connected subnet: 10.0.2.0/24"]
    B --> C["Gateway: 10.0.2.2"]
    A --> D["Default route: 0.0.0.0/0"]
    D --> C
    C --> E["External destination: 8.8.8.8"]
```

The restored default route provided an applicable path toward the external test destination.

These diagrams are conceptual representations of the documented routing behavior.

---

## 10. Post-Resolution Verification

The original incident record explicitly documents the following verification sequence:

```bash
ip route
ping -c 4 10.0.2.2
ping -c 4 8.8.8.8
```

All three verification steps were retained in the original incident documentation.

### Step 1 — Verify the Restored Routing Table

```bash
ip route
```

Documented result:

- The default route was restored.

The expected routing entry includes a default route through `10.0.2.2` using `enp0s3`.

The complete post-resolution routing table output was not retained.

### Step 2 — Verify Local Gateway Connectivity

```bash
ping -c 4 10.0.2.2
```

Documented result:

- The local gateway remained reachable.

This was an explicitly documented post-resolution retest.

The exact post-resolution packet-loss percentage was not retained.

The initial 0% packet-loss result belongs to the pre-resolution gateway test and is not attributed to the later retest.

### Step 3 — Verify External IPv4 Connectivity

```bash
ping -c 4 8.8.8.8
```

Documented result:

- External IPv4 connectivity succeeded.

This verified recovery of the original failed external IP connectivity test.

The exact post-resolution packet-loss percentage and latency statistics were not retained.

### Before & After Comparison

| Verification area | Before resolution | After resolution |
|---|---|---|
| Default route | Missing | Restored |
| Local gateway connectivity | Successful; 0% packet loss | Successfully retested |
| External IPv4 connectivity | Network is unreachable | Successful |
| DNS resolution | Not separately established | Not separately established |
| Application connectivity | Not separately established | Not separately established |
| Route persistence after reboot | Not established | Not established |

The original runtime connectivity failure was resolved.

---

## 11. Runtime vs. Persistent Routing Configuration

The corrective command:

```bash
sudo ip route add default via 10.0.2.2 dev enp0s3
```

modifies the operating system's runtime routing configuration.

It does not independently modify the persistent network configuration.

A manually added runtime route may be removed or replaced during:

- System reboot.
- Network service restart.
- Interface reconfiguration.
- DHCP-related network changes.
- Other network management operations.

### Persistent Configuration Considerations

In a comparable production incident, additional investigation would be necessary to determine why the expected default route was missing.

Relevant investigation areas could include:

- Netplan configuration.
- The applicable network renderer.
- DHCP-provided gateway information.
- Network service logs.
- Recent administrative changes.
- Routing policy.

The persistent configuration should be corrected through the appropriate authorized network management mechanism if an underlying configuration fault is identified.

A static default route should not be added to persistent configuration without first understanding how the environment manages addressing and routing.

### Evidence Boundary

The original ticket establishes successful runtime recovery.

It does not establish:

- A persistent Netplan modification.
- A DHCP configuration correction.
- A successful reboot persistence test.
- The underlying event responsible for the missing route.

Persistent configuration investigation remains a documented consideration rather than a completed corrective action in this ticket.

---

## 12. Troubleshooting Decision Tree

```mermaid
flowchart TD
    A["External IPv4 connectivity failure"] --> B["Inspect network interface"]
    B --> C{"Expected interface available?"}
    C -->|No| D["Investigate interface or link state"]
    C -->|Yes| E{"Expected IPv4 address present?"}
    E -->|No| F["Investigate IPv4 configuration"]
    E -->|Yes| G["Inspect routing table"]
    G --> H{"Applicable external route present?"}
    H -->|No| I["Investigate missing route"]
    I --> J{"Local gateway reachable?"}
    J -->|Yes| K["Restore authorized missing route"]
    J -->|No| L["Investigate local connectivity"]
    H -->|Yes| M["Investigate gateway, filtering and upstream path"]
    K --> N["Verify routing table"]
    N --> O["Retest local gateway"]
    O --> P["Retest external IPv4 destination"]
    P --> Q{"External connectivity restored?"}
    Q -->|No| M
    Q -->|Yes| R["Document runtime recovery"]
    R --> S["Consider persistence investigation"]
    D --> B
    F --> B
    L --> B
```

This decision tree extends the original incident reasoning into a reusable troubleshooting reference.

The additional diagnostic branches are supplementary and do not represent other faults confirmed during INC-001.

---

## 13. Fast Troubleshooting Reference

### Initial Diagnostic Sequence

```bash
ip link show enp0s3
ip -4 addr show enp0s3
ip route
ping -c 4 10.0.2.2
ping -c 4 8.8.8.8
```

### Targeted Correction

When the documented missing route has been confirmed:

```bash
sudo ip route add default via 10.0.2.2 dev enp0s3
```

### Functional Verification

```bash
ip route
ping -c 4 10.0.2.2
ping -c 4 8.8.8.8
```

The corrective command is specific to the documented lab environment.

Do not apply it to another system without verifying its intended gateway, interface, routing policy, and authorization requirements.

---

## 14. Supplementary Diagnostic Commands

The following commands provide additional diagnostic options for comparable Linux network incidents.

They are supplementary references and are not presented as additional commands confirmed as executed during INC-001.

### Concise Interface Inspection

```bash
ip -br link
```

Displays a concise summary of network interfaces and their states.

### Concise IPv4 Address Inspection

```bash
ip -br -4 addr
```

Displays a concise summary of interface IPv4 addresses.

### Default Route Inspection

```bash
ip -4 route show default
```

Displays IPv4 default routes in the main routing table by default.

Additional routing tables and policy rules may influence the route selected for a particular destination.

### Destination-Specific Route Lookup

```bash
ip -4 route get 8.8.8.8
```

Investigates the route that Linux would select for the specified destination.

This can help identify the selected gateway, interface, and source address.

It does not transmit a connectivity test packet or establish successful communication with the destination.

### Additional Routing Table Inspection

```bash
ip -4 route show table all
```

Displays IPv4 routing entries across available routing tables.

### Policy-Routing Inspection

```bash
ip -4 rule show
```

Displays IPv4 routing policy rules.

These rules may affect routing table selection.

### IPv4 Neighbor Table Inspection

```bash
ip -4 neigh show dev enp0s3
```

Displays IPv4 neighbor information associated with the selected interface.

Neighbor information can assist in investigating local gateway reachability and address resolution.

### Persistent Network Configuration Inspection

```bash
ls -l /etc/netplan/
```

```bash
sudo netplan get
```

These commands can help investigate Netplan configuration.

The applicable network renderer and other configuration sources must also be considered.

Review configuration output for sensitive information before publishing it.

### Network Service Journal Inspection

For an environment using systemd-networkd:

```bash
sudo journalctl -u systemd-networkd -b
```

For an environment using NetworkManager:

```bash
sudo journalctl -u NetworkManager -b
```

Inspect the service applicable to the actual environment.

These are alternative diagnostic examples rather than evidence that both network managers were used in this ticket.

### DNS Verification

```bash
resolvectl status
resolvectl query google.com
```

These commands can help investigate resolver configuration and hostname resolution when systemd-resolved is applicable.

DNS verification is separate from external IPv4 reachability testing.

### Application-Level Connectivity Verification

An illustrative HTTPS test is:

```bash
curl -I https://example.com
```

The `-I` option requests HTTP response headers using the HEAD method.

Depending on the environment, this test can provide evidence concerning:

- Hostname resolution.
- TCP connectivity.
- TLS negotiation.
- HTTP response behavior.

Proxy configuration, cached name resolution, and other environmental factors may affect which dependencies are directly exercised.

An HTTP response does not independently establish that every application or network destination is available.

No application-layer test is attributed to the original INC-001 verification.

---

## 15. Confidentiality, Integrity & Availability

### Confidentiality

The investigation focused on network interface information, IPv4 configuration, routing information, and connectivity tests.

No credential disclosure was required for the documented diagnostic procedure.

Before publishing additional evidence, review it for:

- Credentials.
- Private keys.
- Sensitive host information.
- Unrelated network configuration.
- Personal or organizational identifiers.

### Integrity

The documented corrective action was limited to the missing routing entry.

This approach reinforces:

- Evidence-based change decisions.
- Targeted remediation.
- Configuration integrity.
- Accurate documentation of diagnostic results.

### Availability

The missing default route prevented the documented external connectivity operation.

Restoring the route recovered external IPv4 reachability while retaining local gateway connectivity.

The incident demonstrates the relationship between correct network configuration and service availability.

### Supplementary Change & Rollback Considerations

Before changing routing configuration in a comparable environment:

- Confirm the intended gateway and interface.
- Inspect existing routing entries and policy rules.
- Preserve alternative administrative access.
- Record the original routing state.
- Understand the expected impact of the change.
- Prepare an appropriate recovery procedure.

These considerations are supplementary operational recommendations.

No rollback operation was documented as necessary or performed during INC-001.

---

## 16. Technical Skills, Professional Relevance & Certification Connections

### Technical Skills Demonstrated

| Technical area | Demonstrated skill |
|---|---|
| Linux networking | Inspecting interface state and IPv4 configuration |
| IPv4 addressing | Interpreting addresses, prefixes, and connected subnets |
| Routing | Identifying a missing default route |
| Gateway diagnostics | Verifying local gateway reachability |
| Connectivity testing | Testing local and external IPv4 destinations |
| Fault isolation | Distinguishing local connectivity from external routing failure |
| Linux administration | Applying a targeted runtime routing correction |
| Functional verification | Retesting the original failed operation |
| Incident documentation | Recording evidence, cause, correction, and limitations |
| Operational awareness | Distinguishing runtime recovery from persistent configuration |

### Professional Relevance

This ticket demonstrates practical troubleshooting skills relevant to:

- Network Operations Center technicians and analysts.
- Technical support engineers.
- Linux support engineers.
- Infrastructure support technicians.
- Application support analysts.
- Entry-level system administrators.

The investigation emphasizes systematic fault isolation rather than unnecessary configuration changes.

It demonstrates how a server can remain operational and locally reachable while an incorrect routing configuration prevents external communication.

### CompTIA A+

Applied a systematic troubleshooting process:

- Reproduce the reported problem.
- Inspect relevant components.
- Collect diagnostic evidence.
- Isolate the cause.
- Implement a targeted repair.
- Verify restored functionality.

### CompTIA Network+

This ticket has its strongest certification connection to Network+.

Relevant concepts include:

- IPv4 addressing.
- Subnet recognition.
- Connected networks.
- Default gateways.
- Routing tables.
- Default routes.
- Local versus remote destinations.
- ICMP connectivity testing.
- Layer 3 troubleshooting.

### CompTIA Security+

The ticket reinforces:

- Evidence collection before configuration changes.
- Controlled administrative remediation.
- Configuration integrity.
- Availability considerations.
- Limiting changes to the affected component.

The incident was a network availability problem, not a confirmed security incident.

### Linux Administration

Practical Linux administration skills include:

```bash
ip link
ip -4 addr
ip route
ping
```

These commands were used to investigate interface state, addressing, routing, and connectivity before restoring the missing route.

---

## 17. Interview-Quality Response

I independently investigated an external connectivity failure on an Ubuntu Server virtual machine.

I reproduced the connectivity problem and started by verifying the network interface and IPv4 configuration. The interface was up and had the expected address of 10.0.2.15/24.

When I inspected the routing table, I found that the connected subnet route was present but the default route was missing.

I tested the local gateway at 10.0.2.2 and received 0% packet loss. However, testing an external IP address returned "Network is unreachable."

That evidence isolated the immediate failure to routing rather than a complete loss of interface or local network connectivity.

I restored the default route through 10.0.2.2 and then verified the routing table, retested the local gateway, and confirmed that external IP connectivity succeeded.

In a production environment, I would also investigate the persistent network configuration and determine why the default route was missing to reduce the likelihood of recurrence after reboot or network reconfiguration.

---

## 18. Documentation & Evidence

### Primary Incident Reference

Original document title:

**Lab 1 — Troubleshooting Scenarios & Incident Reports**

Original source filename:

```text
(DailyReview)Lab-1 Troubleshooting-Scenarios-Portfolio-REVISED.docx
```

Original incident:

**Ticket #001 — External Network Connectivity Failure**

Completion date:

**August 31, 2026**

### Documented Practical Evidence

The original incident record retains:

- The reported issue.
- The troubleshooting methodology.
- Interface state.
- IPv4 addressing.
- The missing default route finding.
- The initial gateway test with 0% packet loss.
- The external connectivity error.
- The exact corrective command.
- The post-resolution routing table verification.
- The successful post-resolution gateway retest.
- Successful external IPv4 connectivity verification.
- Persistence considerations.
- A troubleshooting decision tree.
- A fast troubleshooting sequence.
- An interview-quality explanation.
- Certification connections.
- The principal troubleshooting lesson.

### Evidence Attribution

The incident-specific diagnostic commands and results are derived from the original independent troubleshooting ticket documentation.

The original document records summarized diagnostic results rather than complete terminal transcripts for every command.

Conceptual diagrams, expanded command explanations, supplementary diagnostic commands, and operational recommendations provide additional technical context.

They are not presented as separately retained original terminal output or additional actions performed during the incident.

---

## 19. Final Incident Assessment

### Incident Scope & Limitations

The original incident establishes successful independent investigation and runtime recovery of an IPv4 routing failure.

The retained evidence does not establish:

- The underlying event responsible for the missing route.
- The complete original routing table output.
- Exact post-resolution packet-loss percentages.
- Exact post-resolution latency measurements.
- A persistent network configuration modification.
- Successful route persistence after reboot.
- Separate DNS resolution verification.
- Separate HTTP or HTTPS verification.
- Firewall modification or investigation.
- Packet capture analysis.
- Production network administration.
- A confirmed cybersecurity incident.

These limitations preserve the distinction between demonstrated troubleshooting results and supplementary technical knowledge.

### Key Lesson

Local connectivity does not prove external routing.

A Linux server can retain a valid IPv4 address, a connected subnet route, and successful communication with its local gateway while lacking an applicable route toward external destinations.

The combination of routing table inspection and targeted connectivity tests provides stronger diagnostic evidence than relying on a single network test.

### Final Incident Status

**Status: Resolved — runtime external IPv4 connectivity restored.**

| Resolution objective | Result |
|---|---|
| Identify immediate technical cause | Completed |
| Restore missing default route | Completed |
| Verify restored routing table | Completed |
| Retest local gateway connectivity | Successful |
| Retest external IPv4 connectivity | Successful |
| Document troubleshooting findings | Completed |
| Investigate underlying route-removal event | Not established |
| Verify persistent recovery after reboot | Not established |

This independently completed troubleshooting ticket demonstrates successful Linux routing fault isolation, targeted remediation, and functional network connectivity verification.

---

## Related Documentation

- [Project Overview](../../README.md)
- [Virtual Machine Deployment](../../01-server-deployment/virtual-machine-deployment.md)
- [Network Configuration](../../01-server-deployment/network-configuration.md)
- [System Baseline](../../01-server-deployment/system-baseline.md)
- [SSH Configuration & Troubleshooting](../../03-remote-administration/ssh-configuration-and-troubleshooting.md)
- [Troubleshooting Portfolio](../README.md)
- [Guided Practice Scenarios](../guided-practice/README.md)
- [Linux Command Reference](../../documentation/command-reference.md)
- [Linux Troubleshooting Methodology](../../documentation/troubleshooting-methodology.md)
