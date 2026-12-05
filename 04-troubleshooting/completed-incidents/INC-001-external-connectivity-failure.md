# INC-001 — External Network Connectivity Failure

## Incident Overview

| Incident Attribute | Details |
|---|---|
| Incident ID | INC-001 |
| Incident category | Network connectivity |
| Affected system | Ubuntu-Server01 |
| Affected component | IPv4 routing |
| Environment | Virtualized Linux server |
| Recorded completion date | August 31, 2026 |
| Incident classification | Independent Homelab Troubleshooting |
| Completion method | Independently completed |
| Immediate technical cause | Missing IPv4 default route |
| Resolution | Runtime default route restoration |
| Final status | Resolved at runtime |

## Reported Issue

Ubuntu-Server01 remained operational and accessible locally but experienced a failure when attempting to communicate with an external IPv4 destination.

The objective was to independently investigate the connectivity failure, identify the affected network component, restore external connectivity, and verify the original affected functionality.

This incident represents an independently completed infrastructure support ticket within a controlled Linux homelab environment.

The reported incident was simulated, while the investigation, diagnosis, corrective action, and functional verification were performed independently on the lab system.

It is distinct from the guided practice exercises and is not presented as an actual customer or production incident.

## Lab Environment

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 Pro |
| Guest operating system | Ubuntu Server 24.04 LTS |
| Virtualization platform | Oracle VirtualBox |
| Virtual machine | Ubuntu-Server01 |
| Guest hostname | `ubuntu-server01` |
| Network mode | NAT |
| Network interface | `enp0s3` |
| IPv4 configuration | DHCP |
| Observed IPv4 address | `10.0.2.15/24` |
| Local network | `10.0.2.0/24` |
| Expected default gateway | `10.0.2.2` |
| External test destination | `8.8.8.8` |

The guest IPv4 address represents the DHCP-assigned address associated with the documented lab environment.

It should not be interpreted as a permanently assigned static address.

## Technologies & Tools

| Technology or Tool | Application |
|---|---|
| Ubuntu Server | Affected Linux system |
| Oracle VirtualBox | Virtualized network environment |
| VirtualBox NAT | External network connectivity |
| IPv4 | Network addressing and routing |
| `ip link` | Network interface inspection |
| `ip addr` | IP address verification |
| `ip route` | Routing table inspection and modification |
| `ping` | ICMP connectivity testing |
| `sudo` | Authorized administrative operations |

## Network Architecture

The Ubuntu Server virtual machine used VirtualBox NAT for connectivity beyond its directly connected virtual network.

The expected network configuration consisted of:

- Guest IPv4 address: `10.0.2.15/24`
- Directly connected network: `10.0.2.0/24`
- Expected default gateway: `10.0.2.2`
- Outgoing network interface: `enp0s3`
- External test destination: `8.8.8.8`

The directly connected route provided a routing path to destinations within the local subnet.

External destinations without a more-specific applicable route depended on the expected IPv4 default route.

The default route was required by the intended network design to direct general external traffic toward the VirtualBox NAT gateway.

## Observed Symptoms

The written incident record describes the following conditions:

- Ubuntu Server remained operational.
- Local administrative access remained available.
- The network interface retained its expected IPv4 address.
- The local gateway remained reachable.
- External IPv4 connectivity failed.
- The expected default route was missing.
- The external connectivity test reported `Network is unreachable`.

These findings indicated that the failure did not necessarily originate from a complete network interface outage.

The independent investigation focused on identifying the affected network component before implementing a corrective change.

## Troubleshooting Methodology

The investigation was conducted independently using a structured network troubleshooting methodology.

The diagnostic sequence consisted of:

1. Inspect the network interface state.
2. Verify IPv4 addressing.
3. Inspect the IPv4 routing table.
4. Test local gateway connectivity.
5. Test external IPv4 connectivity.
6. Correlate the diagnostic findings.
7. Restore the missing routing configuration.
8. Repeat the original connectivity test.

The investigation used a numerical external IPv4 destination to remove hostname resolution as a prerequisite for the connectivity test.

Because external IP connectivity failed and the expected default route was absent, the investigation focused on IPv4 routing rather than DNS remediation.

The diagnostic decisions, corrective action, and verification procedures were independently completed within the documented homelab environment.

## Investigation & Evidence

### Step 1 — Verify Network Interface State

The affected network interface was inspected using:

```bash
ip link show enp0s3
```

The reported interface state was:

```text
state UP
```

This represents the relevant state described in the written incident record rather than a complete terminal transcript.

Linux network interfaces expose several related but distinct state indicators.

| Indicator | Meaning |
|---|---|
| `UP` flag | Interface is administratively enabled |
| `LOWER_UP` flag | Driver reports lower-layer connectivity |
| `state UP` | Reported operational state |

These indicators should not be treated as interchangeable.

The documented operational state reduced the likelihood that the failure resulted from the interface being administratively disabled.

However, interface state alone does not establish successful IPv4 communication.

Additional addressing, routing, and connectivity verification was required.

### Step 2 — Verify IPv4 Addressing

The interface's IPv4 configuration was inspected using:

```bash
ip -4 addr show enp0s3
```

The reported IPv4 address was:

```text
inet 10.0.2.15/24
```

The observed address was consistent with the expected VirtualBox NAT network configuration.

#### IPv4 Address Interpretation

| Addressing Attribute | Value |
|---|---|
| IPv4 address | `10.0.2.15` |
| Prefix length | `/24` |
| Subnet mask | `255.255.255.0` |
| Network address | `10.0.2.0` |
| Broadcast address | `10.0.2.255` |
| Expected gateway | `10.0.2.2` |

The subnet mask, network address, and broadcast address are derived from the documented IPv4 address and prefix.

The guest and expected gateway belonged to the same IPv4 subnet.

The expected local address remained present, allowing the investigation to continue toward routing.

An expected IPv4 address does not independently establish that the complete network configuration is correct.

### Step 3 — Inspect the IPv4 Routing Table

The routing table was inspected using:

```bash
ip route
```

The command normally displays routes from the main IPv4 routing table.

It does not enumerate every routing table or policy-routing rule that may influence packet forwarding.

The relevant findings were:

- The directly connected local subnet route was present.
- The expected IPv4 default route was missing.

The following simplified example represents the relevant connected route:

```text
10.0.2.0/24 dev enp0s3
```

This is a conceptual reconstruction of the reported routing condition, not verbatim captured output.

The expected default route was absent.

#### Routing Interpretation

The directly connected route allowed the server to identify destinations within its local IPv4 subnet.

Because the expected gateway belonged to that subnet, communication with the gateway could remain functional without a default route.

The external test destination did not belong to the directly connected network.

Without an applicable more-specific route or default route, the system could not select a usable routing path to that destination.

Linux routing decisions are influenced by routing policy and the applicable routing tables.

Within a routing table, longest-prefix matching determines the most-specific matching destination prefix, subject to other applicable route-selection considerations.

The missing expected default route became the primary investigative finding.

### Step 4 — Test Local Gateway Connectivity

Connectivity to the expected VirtualBox NAT gateway was tested using:

```bash
ping -c 4 10.0.2.2
```

The reported result established successful ICMP communication with the gateway.

Exact packet-loss statistics are not reproduced here.

The successful test supported the following findings:

- The network interface was capable of IPv4 communication.
- The local addressing configuration supported communication with the gateway.
- The directly connected network remained functional for the tested destination.

Gateway reachability did not establish that external traffic was being forwarded successfully.

External connectivity required separate verification.

### Step 5 — Test External IPv4 Connectivity

Connectivity to an external IPv4 destination was tested using:

```bash
ping -c 4 8.8.8.8
```

The reported error was:

```text
Network is unreachable
```

The test used a numerical IPv4 destination rather than a hostname.

This removed DNS resolution as a prerequisite for the connectivity test.

The failure was consistent with the missing default route identified during routing table inspection.

The error message alone would not have been sufficient to establish the exact cause of the failure.

However, when correlated with the retained IPv4 address, connected route, reachable gateway, and missing default route, the evidence supported an IPv4 routing fault.

DNS functionality was not independently established by this investigation.

## Investigation Summary & Root Cause

| Diagnostic Area | Reported Finding | Interpretation |
|---|---|---|
| Interface state | Operational UP | Interface remained operational |
| IPv4 address | `10.0.2.15/24` | Expected local addressing present |
| Local subnet route | Present | Directly connected routing path available |
| Default route | Missing | Expected external routing path absent |
| Gateway connectivity | Successful | Tested local communication operational |
| External IPv4 connectivity | Failed | External test destination unreachable |
| DNS dependency | Not required | Numerical IPv4 destination used |

### Confirmed Immediate Technical Cause

Ubuntu-Server01 was missing its expected IPv4 default route.

The directly connected route for `10.0.2.0/24` remained present, allowing the server to communicate with its local gateway at `10.0.2.2`.

However, the server lacked an applicable route to the external test destination.

The missing default route prevented the server from selecting the expected gateway for external destinations without a more-specific applicable route.

The independent investigation identified the missing IPv4 default route as the immediate technical cause of the reported external connectivity failure.

### Underlying Cause

The underlying reason the default route became absent was not established.

The investigation did not establish whether its absence resulted from:

- DHCP route processing.
- Persistent network configuration.
- Network management service behavior.
- An administrative routing change.
- Another configuration-related event.

These are potential investigative considerations rather than confirmed causes.

The immediate routing fault and the underlying event that produced it must be documented separately.

## Resolution

The missing IPv4 default route was restored using:

```bash
sudo ip route add default via 10.0.2.2 dev enp0s3
```

This was the independently selected corrective action described in the incident record.

### Command Breakdown

| Command Component | Purpose |
|---|---|
| `sudo` | Execute with authorized elevated privileges |
| `ip route` | Manage IP routing information |
| `add` | Add a route |
| `default` | Specify the default destination prefix |
| `via 10.0.2.2` | Specify the next-hop gateway |
| `dev enp0s3` | Specify the outgoing network interface |

The default IPv4 route corresponds to:

```text
0.0.0.0/0
```

This prefix can match IPv4 destinations for which no more-specific applicable route is selected.

The `add` operation creates a route rather than automatically replacing an existing conflicting route.

Depending on the existing routing configuration, an attempt to add a conflicting route may fail.

Existing routes, metrics, and applicable routing policies should therefore be inspected before performing routing changes.

### Corrective Action Rationale

The independent investigation established that the expected interface, IPv4 address, connected route, and local gateway remained available.

The expected default route was the identified missing component.

Restoring that route directly addressed the observed routing fault.

The corrective action did not require:

- Replacing the interface configuration.
- Assigning a different IPv4 address.
- Modifying DNS settings.
- Restarting unrelated services.
- Adding a separate static route for every external destination.

The targeted routing correction restored the intended general external routing path without unnecessary configuration changes.

## Before & After Routing Architecture

The following diagram illustrates the relationship between local route selection, gateway reachability, and external connectivity before and after restoration.

```mermaid
flowchart TD
    subgraph BEFORE["Before Resolution"]
        A["Ubuntu Server"]
        B["IPv4 Route Lookup"]
        C["Connected Route: 10.0.2.0/24"]
        D["Gateway: 10.0.2.2"]
        E["No Applicable External Route"]
        F["8.8.8.8 Unreachable"]

        A --> B
        B -->|Local destination| C
        C --> D
        B -->|External destination| E
        E --> F
    end

    subgraph AFTER["After Resolution"]
        G["Ubuntu Server"]
        H["IPv4 Route Lookup"]
        I["Connected Route: 10.0.2.0/24"]
        J["Default Route via 10.0.2.2"]
        K["Gateway: 10.0.2.2"]
        L["VirtualBox NAT"]
        M["8.8.8.8 Reachable"]

        G --> H
        H -->|Local destination| I
        I --> K
        H -->|External destination| J
        J --> K
        K --> L
        L --> M
    end
```

The diagram represents conceptual routing relationships derived from the independently completed incident.

It is not a packet capture or independently recorded forwarding trace.

Route selection occurs on the Ubuntu Server before traffic is forwarded toward the next-hop gateway.

## Post-Resolution Verification

### Step 1 — Verify the Restored Routing Table

The routing table was inspected again using:

```bash
ip route
```

The reported result established that the expected default route had been restored.

The following example represents the relevant route resulting from the corrective command:

```text
default via 10.0.2.2 dev enp0s3
```

This is a simplified representation rather than a complete verbatim routing table capture.

### Step 2 — Verify Local Gateway Connectivity

The local gateway connectivity check was associated with the incident verification process:

```bash
ping -c 4 10.0.2.2
```

Local gateway connectivity was established during the investigation.

A separately retained post-resolution ICMP transcript is not available in the current incident summary.

The precise post-resolution gateway verification sequence should therefore not be inferred solely from the successful external connectivity test.

### Step 3 — Verify External IPv4 Connectivity

The original external connectivity test was repeated using:

```bash
ping -c 4 8.8.8.8
```

The reported result established successful external IPv4 connectivity following restoration of the default route.

The original failed external connectivity test was therefore reported as successful after the corrective action.

Exact post-resolution packet-loss statistics are not reproduced.

### Before & After Comparison

| Verification Area | Before Resolution | After Resolution |
|---|---|---|
| Interface state | Operational UP | Not separately established |
| IPv4 address | `10.0.2.15/24` | Not separately established |
| Local subnet route | Present | No separate result reproduced |
| Default route | Missing | Restored |
| Gateway connectivity | Successful | Separate retest not established here |
| External IPv4 connectivity | Failed | Successful |
| DNS functionality | Not established | Not established |
| Persistent routing | Not established | Not established |

### Verification Boundaries

Successful ICMP communication with the external test destination established external IPv4 connectivity to that destination at the time of verification.

It did not independently establish:

- Connectivity to every external destination.
- Successful DNS resolution.
- HTTP or HTTPS application functionality.
- Connectivity through every network protocol.
- Comprehensive firewall functionality.
- Persistent routing configuration after reboot.

These functions require separate verification when relevant to the affected workload.

## Runtime vs. Persistent Routing Configuration

The corrective command modified the active Linux routing configuration.

A route added directly through `ip route` represents a runtime configuration change.

It does not independently modify the persistent network configuration.

The manually added route may be removed or replaced following events such as:

- System reboot.
- Network interface reconfiguration.
- DHCP lease processing.
- Network management service restart.
- Application of persistent network configuration.

The incident established immediate restoration of external IPv4 connectivity.

It did not establish that the manually restored route would remain present after reboot.

### Persistent Configuration Considerations

The baseline lab environment used DHCP through Netplan.

A broader investigation should determine how the expected default route is normally installed and maintained.

Relevant considerations include:

- DHCP-provided routing information.
- Netplan configuration.
- Network renderer configuration.
- DHCP route acceptance settings.
- Competing default routes.
- Routing metrics.
- Policy-routing configuration.
- Recent authorized network configuration changes.

The appropriate persistent correction depends on the intended network design and the underlying reason the route became absent.

A persistent static default route should not be introduced without first evaluating the existing DHCP and routing configuration.

No additional persistent routing correction or post-reboot verification is claimed for this incident.

The baseline persistent network implementation is documented separately in the network configuration file.

## Troubleshooting Decision Tree

The following workflow provides supplementary troubleshooting methodology derived from the independently completed incident.

```mermaid
flowchart TD
    A["External Connectivity Failure"]
    B["Inspect Interface State"]
    C{"Interface Configuration Appropriate?"}
    D["Investigate Interface and Link State"]
    E["Verify IPv4 Addressing"]
    F{"Expected Address Present?"}
    G["Investigate Address Configuration"]
    H["Inspect Routes and Routing Policy"]
    I["Test Local Gateway Connectivity"]
    J{"Gateway ICMP Test Successful?"}
    K["Investigate Neighbor State, Filtering and Local Path"]
    L{"Applicable External Route Present?"}
    M["Confirm Expected Route and Apply Authorized Correction"]
    N["Test External IPv4 Connectivity"]
    O{"External Connectivity Verified?"}
    P["Investigate Remaining Network Path"]
    Q["Verify Original Affected Function"]
    R["Assess Persistence and Document Outcome"]

    A --> B
    B --> C
    C -->|No| D
    D --> B
    C -->|Yes| E
    E --> F
    F -->|No| G
    G --> E
    F -->|Yes| H
    H --> I
    I --> J
    J -->|No| K
    K --> L
    J -->|Yes| L
    L -->|No| M
    M --> N
    L -->|Yes| N
    N --> O
    O -->|No| P
    P --> H
    O -->|Yes| Q
    Q --> R
```

An unsuccessful ICMP test does not independently establish that the tested gateway or external system is unavailable.

ICMP traffic may be filtered, rate-limited, or otherwise affected by network policy.

Alternative diagnostics should be selected according to the intended network behavior and affected application.

The independently completed incident followed the missing-route identification and restoration path.

Other branches represent supplementary diagnostic possibilities rather than additional failures reproduced during the ticket.

## Supplementary Diagnostic Commands

The following commands extend the troubleshooting techniques demonstrated during the incident.

They are provided as operational reference and are not presented as additional executed procedures during INC-001.

### Concise Interface Inspection

```bash
ip -br link
```

Displays a concise overview of network interfaces and their reported states.

This can assist with identifying interfaces requiring further inspection.

### Concise IPv4 Address Inspection

```bash
ip -br -4 addr
```

Displays a concise overview of interfaces and their assigned IPv4 addresses.

### Default Route Inspection

```bash
ip -4 route show default
```

Displays default IPv4 routes in the selected routing table, normally the main table.

An empty result does not independently establish that no usable external route exists.

More-specific routes, additional routing tables, and routing policy may influence the result.

### Destination-Specific Route Lookup

```bash
ip -4 route get 8.8.8.8
```

Requests a kernel route lookup for the specified IPv4 destination.

The result can identify information such as:

- Selected next-hop gateway.
- Outgoing network interface.
- Selected source address.

The command does not itself transmit a connectivity test packet to the destination.

A successful route lookup does not independently establish end-to-end connectivity.

### Additional Routing Table Inspection

```bash
ip -4 route show table all
```

Displays IPv4 routes across available routing tables.

This can assist with investigating systems that use multiple routing tables.

### Policy-Routing Inspection

```bash
ip -4 rule show
```

Displays IPv4 routing policy rules.

These rules can influence which routing tables are consulted for a particular traffic flow.

### IPv4 Neighbor Table Inspection

```bash
ip -4 neigh show dev enp0s3
```

Displays IPv4 neighbor information associated with the specified interface.

This can assist with investigating local address resolution and communication with the expected gateway.

The `-4` option restricts the inspection to IPv4 neighbors.

Without an address-family restriction, neighbor inspection may also include IPv6 neighbor information.

A neighbor entry alone does not establish successful external routing.

### Persistent Network Configuration Inspection

```bash
sudo netplan get
```

Displays the merged Netplan configuration.

This can assist with determining the intended persistent network configuration.

The displayed configuration should be compared with the active interface and routing state.

Netplan configuration may contain sensitive information in some environments and should be reviewed before external distribution.

### Network Service Journal Inspection

For systems using systemd-networkd:

```bash
journalctl -u systemd-networkd -b --no-pager
```

Displays available journal entries associated with systemd-networkd during the current boot.

The command is relevant when systemd-networkd is the applicable network renderer.

Other network management implementations may require different log sources.

Journal availability depends on logging configuration, access permissions, and retention.

### DNS Verification

When systemd-resolved is available:

```bash
resolvectl status
resolvectl query example.com
```

These commands can assist with evaluating resolver configuration and name resolution.

DNS testing addresses a separate component of network functionality.

Successful name resolution does not independently establish successful application connectivity.

### Application-Level Connectivity Verification

```bash
curl -I --max-time 10 https://example.com
```

Requests HTTP response headers over HTTPS using a configured maximum operation time.

When an HTTP response is received through the intended connection path, it can provide evidence of application-layer communication with the tested endpoint.

The operation may depend on:

- DNS resolution.
- IP routing.
- TCP connectivity.
- TLS negotiation and certificate validation.
- Proxy configuration, when applicable.
- Remote HTTP service behavior.

Receiving an HTTP response does not necessarily establish that the application is healthy or that a successful HTTP status code was returned.

The response status and headers must be interpreted separately.

A failed HEAD request also does not independently establish that every form of HTTP communication is unavailable.

## Confidentiality, Integrity & Availability

### Confidentiality

Network diagnostic information can disclose details about an organization's infrastructure.

Potentially sensitive information includes:

- Internal network addresses.
- Network interface identifiers.
- Routing relationships.
- Gateway addresses.
- Network topology.
- Network management configuration.
- Authentication information stored in configuration files.

Diagnostic output and configuration files should be reviewed before publication or external distribution.

For example, Netplan configuration may contain wireless authentication settings in environments where Wi-Fi is configured.

The private IPv4 addresses and system identifiers documented in this ticket represent the controlled VirtualBox homelab environment.

The external address `8.8.8.8` belongs to a publicly available DNS service and was used as a numerical ICMP test destination.

No passwords, private keys, authentication tokens, or personal public IP addresses are included in this Markdown.

### Integrity

Routing configuration determines how network traffic is directed toward its destinations.

Incorrect or unauthorized routing changes can redirect traffic, interrupt communication, or introduce unintended network paths.

The independent investigation inspected the interface, addressing, routing, and connectivity state before applying the targeted correction.

Relevant operational practices include:

- Verify the intended gateway against the authorized network design.
- Confirm the affected interface.
- Inspect existing routes, metrics, and applicable routing policies.
- Preserve relevant pre-change configuration and diagnostic information.
- Apply only the required authorized correction.
- Verify the resulting routing behavior.
- Avoid unnecessary persistent configuration changes.
- Document the actual corrective action.

A reachable gateway should not automatically be assumed to be an authorized or trusted gateway.

Its intended role should be established through the approved network configuration.

These recommendations provide supplementary security guidance rather than evidence of additional implemented controls.

### Availability

The missing default route affected external network availability while tested local gateway connectivity remained operational.

Restoring the route recovered external IPv4 connectivity to the tested destination.

Routing changes can also interrupt existing administrative sessions or affect unrelated network services.

Appropriate operational precautions include:

- Maintain an authorized alternative management path.
- Evaluate the impact of proposed routing changes.
- Preserve relevant pre-change network information.
- Establish an appropriate rollback procedure.
- Avoid unnecessary network service restarts.
- Verify the original affected functionality.
- Investigate persistent configuration requirements.

#### Supplementary Change & Rollback Considerations

Before performing a routing change, the administrator should identify the existing route configuration and determine how the previous state can be restored if the change produces an unintended result.

The appropriate rollback procedure depends on the specific route modification, network management implementation, and intended network design.

Rollback should not be performed blindly when doing so would recreate a known connectivity failure.

No separate rollback test or persistent routing remediation is claimed for this incident.

The documented recovery was limited to the verified runtime network functionality.

## Key Findings

- Local network connectivity does not establish external network connectivity.
- An operational interface does not establish that the routing configuration is complete.
- An expected IPv4 address does not guarantee the presence of a usable external route.
- A directly connected route can preserve gateway communication when the expected default route is missing.
- Testing a numerical IPv4 destination removes hostname resolution as a prerequisite.
- Routing table inspection should be correlated with functional connectivity testing.
- Routing policy and additional routing tables may influence destination selection.
- An unsuccessful ICMP test does not universally establish that a destination is unavailable.
- Restoring a runtime route does not establish persistent configuration.
- Successful verification should be limited to the functionality actually tested.
- The confirmed technical fault and the underlying reason it developed should be documented separately.

## Technical Skills Demonstrated

### Linux Network Administration

- Network interface inspection
- IPv4 address verification
- IPv4 subnet interpretation
- Routing table inspection
- Default gateway identification
- Runtime route configuration
- Default route restoration

### Network Troubleshooting

- Layered connectivity diagnostics
- Local gateway connectivity testing
- External IPv4 connectivity testing
- ICMP-based verification
- Routing failure isolation
- Network-layer fault identification
- DNS dependency isolation

### Troubleshooting & Incident Handling

- Independent incident investigation
- Independent technical decision-making
- Structured troubleshooting methodology
- Structured diagnostic sequencing
- Diagnostic evidence collection
- Correlation of investigation results
- Network fault isolation
- Root cause analysis
- Independent corrective action selection
- Targeted corrective action
- Post-resolution functional verification
- Documentation of recovery boundaries
- Recognition of evidence limitations
- Accurate root cause documentation
- Structured incident documentation

### Security & Operational Awareness

- Authorized administrative changes
- Routing configuration integrity
- Minimal corrective action
- Network availability verification
- Runtime and persistent configuration differentiation

## Professional Relevance

This independently completed ticket demonstrates troubleshooting techniques relevant to Linux administration, infrastructure support, technical support, and Network Operations Center operations.

A missing or incorrect route can prevent a server from communicating with external services while leaving local network functionality available.

The investigation emphasizes distinguishing interface, addressing, routing, DNS, and application-layer failures before implementing corrective changes.

It also demonstrates the importance of functional verification rather than relying exclusively on configuration inspection.

INC-001 demonstrates the ability to independently investigate a reported network connectivity failure, correlate interface and addressing information with routing and connectivity results, identify the missing routing component, select a targeted corrective action, and verify restoration of the original affected functionality.

The ticket represents the independent application of Linux networking and troubleshooting skills developed through the foundational homelab exercises.

These techniques are applicable to responsibilities commonly associated with:

- Network Operations Center (NOC) Technician
- Linux Support Technician
- Linux Support Engineer
- Technical Support Engineer
- Application Support Analyst
- Linux Web Hosting Support
- IT Infrastructure Support
- Junior Linux System Administrator

## Documentation & Evidence

This incident report is based on the written Homelab 1 troubleshooting portfolio record.

### Primary Incident Reference

| Reference Attribute | Details |
|---|---|
| Source document | `(DailyReview)Lab-1 Troubleshooting-Scenarios-Portfolio-REVISED.docx` |
| Incident reference | Ticket #001 |
| Incident subject | External Network Connectivity Failure |
| Recorded completion date | August 31, 2026 |
| Completion method | Independent practical troubleshooting |
| Evidence type | Written troubleshooting record |

This incident belongs to the independently completed Homelab 1 troubleshooting ticket collection.

It is separate from the guided practice exercises documented elsewhere in the repository.

### Reported Practical Evidence

The incident documentation describes:

- Inspection of the affected network interface.
- Verification of the interface's operational state.
- Verification of the assigned IPv4 address.
- Inspection of the IPv4 routing table.
- Identification of the retained directly connected route.
- Identification of the missing IPv4 default route.
- Successful local gateway connectivity testing.
- Reproduction of the external IPv4 connectivity failure.
- Observation of the `Network is unreachable` error.
- Correlation of the addressing, routing, and connectivity findings.
- Execution of the targeted default route restoration command.
- Verification of the restored routing configuration.
- Successful repetition of the original external IPv4 connectivity test.

### Evidence Attribution

The incident documentation distinguishes between:

- Independently completed practical troubleshooting activities.
- Recorded diagnostic findings.
- The documented corrective action.
- Reported functional verification.
- Derived IPv4 addressing information.
- Simplified routing output reconstructions.
- Conceptual Mermaid diagrams.
- Supplementary diagnostic commands.
- Supplementary operational recommendations.

The reconstructed routing examples are not presented as verbatim terminal output.

The diagrams represent conceptual routing relationships and troubleshooting methodology rather than packet captures.

Complete raw terminal transcripts and dedicated screenshots are not reproduced in this Markdown.

The original incident record remains the supporting reference for exact command variants, dates, and reported results.

## Incident Scope & Limitations

This ticket was completed independently within a controlled Linux homelab environment.

It represents a simulated infrastructure support ticket rather than a production customer incident.

The independently completed practical scope included:

- Network interface verification.
- IPv4 address verification.
- Routing table inspection.
- Local gateway connectivity testing.
- External IPv4 connectivity testing.
- Missing default route identification.
- Runtime default route restoration.
- Post-resolution routing verification.
- Post-resolution external connectivity verification.

The following activities are not claimed as completed within this incident:

- Persistent Netplan configuration correction.
- DHCP configuration remediation.
- Post-reboot routing verification.
- DNS remediation.
- HTTP or HTTPS application verification.
- Firewall configuration changes.
- Packet capture analysis.
- Production network infrastructure modification.
- Routing rollback testing.
- Identification of the underlying event that caused the default route to become absent.

The exact fault-injection procedure is not established in this Markdown.

The investigation, diagnosis, corrective action, and documented verification activities were completed independently within a controlled homelab environment.

The incident is distinct from the guided practice scenarios and does not represent a customer or production incident.

Independent completion does not change the documented technical verification boundaries.

## Final Incident Status

| Resolution Attribute | Final Result |
|---|---|
| Completion classification | Independent practical troubleshooting |
| Immediate technical cause | Missing IPv4 default route |
| Corrective action | Runtime default route restoration |
| Restored default route | Verified in written record |
| Local gateway connectivity | Established during investigation |
| External IPv4 connectivity | Verified following correction |
| Persistent route configuration | Not verified |
| Underlying cause | Undetermined |
| Final incident status | Resolved at runtime |

The independently conducted investigation identified the missing IPv4 default route as the immediate technical cause of the reported external connectivity failure.

The missing route was restored through a targeted runtime routing configuration change.

Post-resolution testing established successful external IPv4 connectivity to the original test destination.

The corrective action addressed the immediate routing fault without unnecessary changes to the existing interface, IPv4 addressing, or DNS configuration.

The independently completed ticket demonstrates structured network troubleshooting, technical decision-making, routing fault isolation, targeted remediation, and functional verification.

**Completion classification: Independently completed homelab troubleshooting ticket.**

**Final status: Resolved at runtime.**

Persistent routing verification and investigation of the underlying reason the route became absent remain outside the completed incident scope.

---

## Related Documentation

- [Virtual Machine Deployment](../../01-server-deployment/virtual-machine-deployment.md)
- [Network Configuration](../../01-server-deployment/network-configuration.md)
- [System Baseline](../../01-server-deployment/system-baseline.md)
- [SSH Configuration & Troubleshooting](../../03-remote-administration/ssh-configuration-and-troubleshooting.md)
