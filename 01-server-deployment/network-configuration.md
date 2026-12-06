
# Linux Network Configuration & Connectivity Verification

## Overview

A hands-on Linux network configuration and troubleshooting exercise focused on establishing persistent IPv4 connectivity within an Ubuntu Server virtual machine operating in Oracle VirtualBox.

Following an offline Ubuntu Server installation, the virtual machine required network configuration before normal external connectivity could be established.

The troubleshooting process incorporated network interface inspection, manual interface activation, DHCP configuration through Netplan, routing verification, DNS diagnostics, and application connectivity testing.

The resulting network configuration survived a system reboot, establishing persistence and providing a functional networking baseline for subsequent Linux system administration and remote SSH administration.

## Configuration Objectives

- Identify and inspect Linux network interfaces.
- Investigate missing IPv4 address assignment.
- Distinguish administrative interface state from operational link state.
- Identify missing persistent network configuration.
- Distinguish temporary runtime changes from persistent settings.
- Configure DHCP-based IPv4 addressing through Netplan.
- Inspect IPv4 addressing and routing information.
- Verify gateway and external IPv4 reachability.
- Investigate DNS resolver configuration and hostname resolution.
- Verify application connectivity.
- Confirm network configuration persistence following reboot.
- Establish a structured network troubleshooting methodology.

## 1. Lab Environment

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 |
| Virtualization platform | Oracle VirtualBox 7.2.14 |
| Virtual machine name | Ubuntu-Server01 |
| Linux hostname | `ubuntu-server01` |
| Guest operating system | Ubuntu Server 24.04 LTS |
| Network adapter mode | NAT |
| Primary network interface | `enp0s3` |
| Address assignment | DHCP |
| Network configuration utility | Netplan |
| DNS resolver service | systemd-resolved |
| Exercise classification | Foundational guided implementation and troubleshooting |
| Source incident reference | Primary Lab Document, Section 55.2 |
| Lab period | August–September 2026 |

### Technologies & Tools

| Technology or Tool | Application |
|---|---|
| Oracle VirtualBox NAT | Guest external network connectivity |
| Linux networking utilities | Interface, addressing, and routing inspection |
| DHCP | Dynamic IPv4 configuration |
| Netplan | Persistent network configuration |
| YAML | Network configuration syntax |
| ICMP | Gateway and external reachability testing |
| systemd-resolved | DNS resolver inspection and hostname resolution |
| HTTPS | Application connectivity verification |

## 2. Network Architecture

Ubuntu-Server01 uses a VirtualBox NAT network adapter to communicate with external network resources through the Windows host.

```mermaid
flowchart TD
    A["Ubuntu-Server01"]
    B["enp0s3 - 10.0.2.15/24"]
    C["VirtualBox NAT Gateway - 10.0.2.2"]
    D["Windows Host / Physical Network"]
    E["External Network / Internet"]

    A --> B --> C --> D --> E
```

The diagram represents the documented logical network path rather than a complete representation of the internal NAT implementation.

VirtualBox NAT allows the guest to communicate with external resources without requiring a directly bridged connection to the physical network.

The guest receives its IPv4 configuration dynamically through DHCP.

### IPv4 Addressing

| Parameter | Configuration |
|---|---|
| Network interface | `enp0s3` |
| Address assignment | DHCP |
| Observed IPv4 address | `10.0.2.15` |
| Prefix length | `/24` |
| Subnet mask | `255.255.255.0` |
| Network address | `10.0.2.0/24` |
| Broadcast address | `10.0.2.255` |
| Default gateway | `10.0.2.2` |
| Persistent configuration | Netplan |

The subnet mask, network address, and broadcast address are derived from the documented IPv4 address and prefix.

The observed IPv4 address was obtained through DHCP rather than a manually configured static address.

The address represents the documented lab configuration and is not guaranteed to remain unchanged under every future DHCP configuration.

The exact upstream DNS server addresses are not retained in the relevant written source sections.

## 3. Initial Network Configuration Issue

### Installation Context

Ubuntu Server was successfully installed using an offline installation approach following repeated difficulties involving the Ubuntu installer and package mirror.

The VirtualBox virtual network cable was temporarily disconnected to complete the offline installation.

Following installation, the virtual network cable was reconnected.

However, reconnecting the virtual network cable did not independently establish functional network configuration within Ubuntu Server.

### Initial Symptoms

The documented findings included:

- Network interface `enp0s3` was recognized.
- The interface was initially down.
- No IPv4 address was assigned to the interface.
- The `/etc/netplan/` directory was empty.
- Expected persistent DHCP configuration was missing.
- Normal external IPv4 connectivity had not been established.

These findings supported investigation of the local network interface and persistent configuration before attempting to diagnose external network destinations.

## 4. Troubleshooting Investigation

### Step 1 — Identify the Network Interface

The following command was used to inspect the available network interfaces:

```bash
ip link
```

The primary network interface was identified as:

```text
enp0s3
```

The interface existed within Ubuntu Server but was initially down.

This established that the guest operating system recognized the virtual network interface.

Interface recognition alone did not establish that the interface had functional network connectivity.

### Administrative vs. Operational Interface State

Linux network interface diagnostics distinguish administrative state from operational link conditions.

| Interface Indicator | Interpretation |
|---|---|
| `UP` flag | Interface is administratively enabled |
| `LOWER_UP` flag | Lower-layer link availability is reported by the driver |
| `NO-CARRIER` flag | Carrier is not currently detected |
| Operational state | Current operational status reported for the interface |

An administratively enabled interface may still lack carrier, an IPv4 address, a valid route, or external connectivity.

The original documentation identifies the interface as initially down.

The complete original interface flags and carrier-state output are not retained.

### Step 2 — Inspect IPv4 Address Assignment

The following command was used to inspect interface addressing:

```bash
ip addr
```

The investigation established that `enp0s3` did not initially have an assigned IPv4 address.

The absence of an IPv4 address prevented normal IPv4 communication through the affected interface.

The combined interface and address inspection helped distinguish between an unrecognized network adapter and a recognized interface without the required configuration.

| Command | Diagnostic Purpose |
|---|---|
| `ip link` | Inspect network interfaces and link state |
| `ip addr` | Inspect interface address configuration |

### Step 3 — Inspect Persistent Network Configuration

The `/etc/netplan/` directory was identified as empty.

Netplan defines network configuration that is translated into settings for an applicable network management backend.

Persistent administrator-managed Netplan configuration files are commonly stored in:

```text
/etc/netplan/
```

Netplan can also read configuration from other locations:

```text
/lib/netplan/
/run/netplan/
```

An empty `/etc/netplan/` directory does not independently establish that no effective network configuration exists anywhere on a system.

In this lab, the empty directory was evaluated alongside the initially down interface and missing IPv4 address.

The combined findings supported the documented conclusion that the expected persistent network configuration had not been established.

### Investigation Summary

| Finding | Troubleshooting Significance |
|---|---|
| Interface recognized | Guest operating system detected the network adapter |
| Interface initially down | Interface activation required investigation |
| Missing IPv4 address | Required IPv4 configuration was unavailable |
| Empty `/etc/netplan/` directory | Expected persistent administrator-managed configuration was missing |
| Offline installation context | Provided relevant deployment history |

The investigation identified local configuration issues before proceeding to external connectivity testing.

## 5. Corrective Action

### Manual Interface Activation

The original documentation establishes that the interface was manually brought up during the network recovery procedure.

The following command represents standard syntax for performing that operation:

```bash
sudo ip link set dev enp0s3 up
```

This command is provided as representative syntax for the documented operation rather than a verbatim reconstruction of the original command transcript.

Manually enabling an interface changes its runtime administrative state.

It does not independently configure DHCP, assign an IPv4 address, establish a default route, or guarantee persistent configuration after reboot.

### Persistent DHCP Configuration

A Netplan configuration was created for `enp0s3` using DHCP.

The following YAML reconstructs the documented configuration:

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
```

This example represents the documented configuration intent rather than a verbatim export of the original YAML file.

The exact original filename, complete configuration contents, and explicit renderer setting are not retained.

### Configuration Components

| YAML Component | Purpose |
|---|---|
| `network` | Defines the network configuration |
| `version: 2` | Specifies the Netplan configuration format |
| `ethernets` | Defines Ethernet interface configuration |
| `enp0s3` | Identifies the target interface |
| `dhcp4: true` | Enables DHCP-based IPv4 configuration |

The configuration allows the applicable network management backend to obtain IPv4 configuration dynamically through DHCP.

The exact options supplied by the DHCP server depend on the network environment.

### Generate and Apply Configuration

The original source establishes that the Netplan configuration was generated and applied.

The corresponding standard commands are:

```bash
sudo netplan generate
sudo netplan apply
```

| Command | Purpose |
|---|---|
| `sudo netplan generate` | Generate backend configuration from Netplan YAML |
| `sudo netplan apply` | Apply the network configuration |

The commands represent standard syntax for the documented operations.

Generating backend configuration does not independently establish successful network connectivity.

Applying configuration must be followed by verification of interface state, addressing, routing, and required network functionality.

### Documented Result

Following the Netplan configuration, the interface successfully received:

```text
IPv4 address: 10.0.2.15
Prefix: /24
```

The server subsequently had a functional IPv4 configuration suitable for staged connectivity verification.

### Temporary vs. Persistent Configuration

| Configuration Method | Behavior |
|---|---|
| `ip link set` | Changes runtime interface state |
| `ip addr add` | Adds an address to runtime interface configuration |
| `ip route add` | Adds a runtime routing entry |
| Persistent Netplan YAML | Defines configuration for subsequent application and system startup |

The `ip addr add` and `ip route add` commands are included for conceptual comparison.

Their execution is not claimed during this foundational network configuration exercise.

A successful temporary correction does not independently establish persistent recovery.

## 6. Network Connectivity Verification

Network functionality was verified in stages to distinguish local interface problems, routing failures, external reachability problems, and DNS-related issues.

### Step 1 — Verify IPv4 Addressing

```bash
ip addr
```

Documented result:

```text
enp0s3
10.0.2.15/24
```

The interface received the expected IPv4 address and prefix.

This established that IPv4 addressing was available on the interface.

Address assignment alone did not establish successful routing or external connectivity.

### Step 2 — Verify Routing

```bash
ip route
```

The documented routing table included:

```text
default via 10.0.2.2
```

This established the presence of a default route through the VirtualBox NAT gateway.

The default route provides a forwarding path for destinations that do not match a more specific route.

The presence of a routing entry does not independently establish that the next hop is reachable or that external traffic will succeed.

### Step 3 — Verify Gateway Reachability

```bash
ping -c 4 10.0.2.2
```

Successful responses confirmed ICMP communication with the VirtualBox NAT gateway.

This verified reachability to the tested next hop.

It did not independently establish external network or application connectivity.

### Step 4 — Verify External IPv4 Reachability

```bash
ping -c 4 8.8.8.8
```

Successful responses established external IPv4 ICMP reachability to the tested destination.

Because the destination was specified using an IPv4 address, this test did not depend on hostname resolution.

The test helped distinguish external IP connectivity from DNS functionality.

Successful ICMP communication with one destination does not establish that every external destination, protocol, or application is reachable.

### Step 5 — Verify Hostname Connectivity

The original documentation reports that a hostname was subsequently tested successfully.

This provided additional evidence of hostname resolution and external communication.

The exact hostname connectivity command and complete output are not retained.

DNS resolution was also investigated directly using `resolvectl`, as documented in the following section.

### Connectivity Verification Summary

| Verification Layer | Command or Operation | Documented Result |
|---|---|---|
| Interface | `ip link` | Interface recognized |
| IPv4 addressing | `ip addr` | `10.0.2.15/24` |
| Routing | `ip route` | Default route through `10.0.2.2` |
| Gateway reachability | `ping -c 4 10.0.2.2` | Successful |
| External IPv4 reachability | `ping -c 4 8.8.8.8` | Successful |
| Hostname connectivity | Hostname-based test | Reported successful |

Each verification stage establishes a different aspect of network functionality.

## 7. DNS Configuration & Resolution

DNS functionality was investigated separately from basic IPv4 connectivity.

### Inspect DNS Resolver Configuration

```bash
resolvectl status
```

The command was used to inspect the DNS resolver configuration associated with the network interface.

Depending on the system configuration, `resolvectl status` can display:

- Global resolver configuration.
- Per-interface DNS configuration.
- Configured DNS servers.
- Current DNS server selection.
- DNS routing and search domains.
- Applicable resolver capabilities.

These represent information the command can provide rather than a reconstruction of every field observed during the original exercise.

### Test Hostname Resolution

```bash
resolvectl query google.com
```

The command successfully resolved the tested hostname.

This established that the system resolver could obtain an address for the queried name.

The exact returned addresses, response timing, and upstream resolver details are not retained.

Successful resolution does not independently establish that the resulting destination is reachable or that its application services are available.

### DNS Troubleshooting Logic

```mermaid
flowchart TD
    A["Reported Network or Hostname Failure"]
    B["Verify Interface and IPv4 Configuration"]
    C["Verify Routing and Gateway Reachability"]
    D["Test Known External IPv4 Destination"]
    E{"External IPv4 Test Successful?"}
    F["Investigate Routing, Filtering, NAT or Destination Behavior"]
    G["Inspect Resolver Configuration"]
    H["Test Hostname Resolution"]
    I{"Resolution Successful?"}
    J["Investigate DNS Configuration and Resolver Availability"]
    K["Investigate Application Connectivity"]

    A --> B --> C --> D --> E
    E -->|No| F
    E -->|Yes| G --> H --> I
    I -->|No| J
    I -->|Yes| K
```

This diagram represents a supplementary diagnostic workflow based on the troubleshooting methodology practiced during the lab.

It does not represent a separate independently completed DNS incident.

### Diagnostic Distinctions

| Observation | Investigation Focus |
|---|---|
| Interface unavailable | Adapter configuration, administrative state, carrier |
| IPv4 address missing | DHCP, interface state, persistent configuration |
| Default route missing | Routing configuration |
| Gateway unreachable | Local connectivity, routing, filtering, gateway behavior |
| External IPv4 test fails | Routing, NAT, filtering, upstream connectivity, destination behavior |
| External IPv4 works but hostname resolution fails | DNS resolver configuration and availability |
| Hostname resolves but application fails | Application service, transport connectivity, filtering, TLS or application configuration |

An unsuccessful ICMP test does not conclusively establish that a destination is unavailable.

ICMP traffic may be filtered or handled differently from application traffic.

## 8. Application Connectivity Verification

The original lab records report successful HTTPS connectivity following network configuration.

This provided additional evidence of application-level communication beyond the ICMP and DNS tests.

However, the following details are not retained:

- Exact HTTPS command.
- Tested destination.
- HTTP response status.
- TLS negotiation and certificate verification details.
- Complete command output.

The result is therefore documented as reported successful HTTPS connectivity rather than a reconstructed command transcript.

### Supplementary HTTPS Diagnostic Example

The following command provides an example of a basic HTTPS diagnostic test:

```bash
curl -I --max-time 10 https://example.com
```

This is a supplementary command and is not presented as the exact command executed during the original lab.

The command requests response headers using the HTTP HEAD method and limits the overall operation to ten seconds.

Depending on the result, the test may provide information about DNS resolution, transport connectivity, TLS negotiation, and HTTP response behavior.

An HTTP error response may still establish that an HTTP server was reached, even when the requested application operation was unsuccessful.

A successful response does not independently establish complete application health.

## 9. Network Configuration Persistence

The original source establishes that the Netplan configuration survived a system reboot.

This distinguished the implemented configuration from a temporary runtime interface change.

### Persistence Verification Workflow

```mermaid
flowchart TD
    A["Identify Missing Network Configuration"]
    B["Activate Interface"]
    C["Create Persistent Netplan Configuration"]
    D["Generate and Apply Configuration"]
    E["Verify IPv4 Configuration and Connectivity"]
    F["Reboot System"]
    G{"Expected Configuration Restored?"}
    H["Persistent Configuration Verified"]
    I["Investigate Startup Configuration and Backend State"]

    A --> B --> C --> D --> E --> F --> G
    G -->|Yes| H
    G -->|No| I
```

The successful path represents the documented configuration recovery and persistence outcome.

The unsuccessful branch represents supplementary troubleshooting guidance.

### Recommended Post-Reboot Checks

```bash
ip link show enp0s3
ip -4 addr show enp0s3
ip route
ping -c 4 10.0.2.2
ping -c 4 8.8.8.8
resolvectl status
resolvectl query google.com
```

These commands represent a recommended comprehensive post-reboot verification sequence.

Several were executed during the original network configuration exercise.

The source does not establish that every command in this sequence was individually repeated following reboot.

### Persistence Outcome

| Verification Area | Result |
|---|---|
| Netplan DHCP configuration | Established |
| IPv4 configuration | Functional |
| System reboot | Completed |
| Network configuration persistence | Verified |
| Complete repetition of every connectivity test after reboot | Not independently established |

The original source supports persistent network configuration recovery without requiring additional unsupported verification claims.

## 10. Structured Network Troubleshooting Methodology

The foundational exercise established a repeatable approach to Linux network troubleshooting.

```mermaid
flowchart TD
    A["Inspect Network Interface"]
    B["Verify IPv4 Address"]
    C["Inspect Routing Table"]
    D["Test Gateway Reachability"]
    E["Test External IPv4 Reachability"]
    F["Inspect DNS and Resolve Hostname"]
    G["Verify Required Application Connectivity"]
    H["Verify Persistence When Required"]

    A --> B --> C --> D --> E --> F --> G --> H
```

The sequence provides a practical starting point for investigating network failures.

The investigation should be adapted to the reported symptom, available evidence, and network environment rather than applied as an inflexible checklist.

### Verification Boundaries

| Successful Check | What It Establishes | What It Does Not Establish |
|---|---|---|
| Interface recognition | Operating system recognizes the adapter | Functional network communication |
| IPv4 address assignment | Interface has IPv4 configuration | Correct routing or external reachability |
| Default route present | Routing entry exists | Reachable gateway |
| Gateway ICMP response | Reachability to the tested gateway | External network availability |
| External IPv4 ICMP response | ICMP reachability to the tested destination | DNS or application functionality |
| DNS query | Resolution of the tested hostname | Destination or application availability |
| HTTPS response | Evidence of HTTPS communication | Complete application health |
| Configuration survives reboot | Persistence of the verified configuration | Successful operation of every network service |

This approach supports fault isolation by testing relevant network components separately and correlating the results.

Additional diagnostic workflows are documented in [Troubleshooting Methodology](../documentation/troubleshooting-methodology.md).

## 11. Supplementary Network Diagnostic Commands

The following commands provide additional diagnostic options for similar Linux network incidents.

They are not presented as commands confirmed to have been executed during this specific foundational exercise.

### Interface and Address Inspection

```bash
ip -br link
ip -br addr
ip -4 addr show dev enp0s3
```

| Command | Purpose |
|---|---|
| `ip -br link` | Display a concise interface-state summary |
| `ip -br addr` | Display a concise interface-address summary |
| `ip -4 addr show dev enp0s3` | Inspect IPv4 addressing on the selected interface |

### Routing and Neighbor Inspection

```bash
ip route get 8.8.8.8
ip neigh
```

| Command | Purpose |
|---|---|
| `ip route get 8.8.8.8` | Inspect the route selected for the specified destination |
| `ip neigh` | Inspect the kernel neighbor table |

A route lookup identifies the selected routing path but does not transmit an application connectivity test.

Neighbor table entries can assist with local-link investigation but must be interpreted alongside interface state and actual traffic behavior.

### Netplan Configuration Inspection

```bash
ls -l /etc/netplan/
sudo netplan get
```

| Command | Purpose |
|---|---|
| `ls -l /etc/netplan/` | Inspect administrator-managed configuration files |
| `sudo netplan get` | Display the merged Netplan configuration |

The merged configuration can include settings from multiple Netplan configuration directories.

Configuration inspection should precede corrective changes.

### Safer Configuration Application

Where supported and appropriate, the following command provides an interactive mechanism for testing configuration changes:

```bash
sudo netplan try
```

Netplan attempts to roll back unconfirmed changes after a timeout.

This mechanism does not eliminate the need for configuration backups, console access, recovery planning, or post-change verification.

It is provided as supplementary operational guidance rather than a procedure confirmed during the original lab.

## 12. Relationship to Subsequent Troubleshooting Exercises

The foundational network configuration exercise established the networking concepts required for later guided practice and independent troubleshooting.

### Foundational Network Configuration

The original Primary Lab Document identifies this exercise as foundational incident 55.2.

The exercise involved:

- Missing expected persistent network configuration.
- Initial interface and IPv4 configuration problems.
- DHCP configuration through Netplan.
- Staged connectivity verification.
- Configuration persistence following reboot.

### Guided Network Troubleshooting Practice

The separate guided practice documentation includes a network connectivity troubleshooting scenario containing five individual exercises:

| Exercise | Troubleshooting Focus |
|---|---|
| Network Interface Down | Interface activation and state inspection |
| Missing IPv4 Address | Address assignment investigation |
| Missing Default Route | Routing configuration |
| DNS Resolution Failure | Resolver investigation |
| NOC-Style Network Incident | Integrated network troubleshooting |

These exercises belong to the six guided practice scenarios containing 21 individual troubleshooting exercises.

They are documented separately in [Guided Troubleshooting Practice](../04-troubleshooting/guided-practice/README.md).

### Independent Troubleshooting Ticket — INC-001

The independent ticket involved a different network failure condition.

| Verification Area | Foundational Exercise | Independent INC-001 |
|---|---|---|
| Interface condition | Initially down | Operational |
| IPv4 configuration | Initially missing | Present |
| Default route | Established during network configuration | Missing during incident |
| Corrective approach | Persistent DHCP configuration through Netplan | Runtime default route restoration |
| Persistence | Verified following reboot | Not independently established |

The independent ticket demonstrated that an operational interface and valid IPv4 address do not independently establish external connectivity.

The ticket is documented in [INC-001 — External Connectivity Failure](../04-troubleshooting/completed-incidents/INC-001-external-connectivity-failure.md).

The foundational exercise, guided practice scenario, and independent ticket are separate activities and should not be counted as the same troubleshooting incident.

## 13. Relationship to Remote Administration

The established network configuration provided the foundation for subsequent SSH remote administration.

VirtualBox NAT port forwarding was later used to allow the Windows host to connect to the Ubuntu Server SSH service.

```mermaid
flowchart LR
    A["Windows SSH Client"]
    B["127.0.0.1:2222"]
    C["VirtualBox NAT Port Forwarding"]
    D["Ubuntu Server TCP Port 22"]
    E["SSH Authentication and Session"]

    A --> B --> C --> D --> E
```

The SSH configuration belongs to a subsequent remote administration exercise.

The diagram illustrates the later documented access path rather than an additional SSH configuration activity performed during the initial network recovery.

Detailed configuration, connectivity testing, and SSH troubleshooting are documented in [SSH Configuration and Troubleshooting](../03-remote-administration/ssh-configuration-and-troubleshooting.md).

## 14. Supplementary Security & Operational Considerations

The following considerations represent recommended practices rather than additional security controls verified during the foundational network exercise.

### Confidentiality

- Protect credentials, private keys, and authentication material.
- Review network configuration exports before public disclosure.
- Avoid exposing unnecessary host identifiers and sensitive network information.
- Review resolver and routing information for environment-specific details.

The documented guest IPv4 address and NAT gateway belong to private address space.

The SSH forwarding endpoint uses a loopback address.

These addresses describe the lab environment rather than a publicly assigned Internet endpoint.

### Integrity

- Validate YAML syntax and configuration structure before applying changes.
- Preserve relevant configuration backups.
- Use trusted network and software configuration sources.
- Avoid unnecessary configuration changes before identifying the affected component.
- Distinguish documented commands from representative examples.

A syntactically valid network configuration does not independently establish correct addressing, routing, or application connectivity.

### Availability

- Consider the impact of network changes on existing remote sessions.
- Maintain console access or an appropriate recovery mechanism.
- Verify network functionality after applying configuration.
- Verify persistence when required.
- Evaluate the impact of changes on dependent services.

Applying network configuration remotely can interrupt administrative connectivity.

### Network Exposure

VirtualBox NAT generally limits unsolicited inbound connectivity unless port forwarding or other access mechanisms are configured.

NAT is not a substitute for host-based firewall configuration, secure service configuration, authentication, or access-control policies.

Network connectivity verification does not independently establish that the environment has been comprehensively secured.

## 15. Technical Skills Demonstrated

| Technical Area | Demonstrated Skills |
|---|---|
| Linux networking | Interface identification and configuration inspection |
| IPv4 addressing | Address, prefix, and subnet interpretation |
| DHCP | Dynamic IPv4 configuration |
| Netplan | Persistent network configuration and application |
| Routing | Default route inspection and gateway identification |
| Connectivity testing | Gateway and external IPv4 ICMP verification |
| DNS | Resolver configuration inspection and hostname resolution |
| Application connectivity | Reported HTTPS connectivity verification |
| Troubleshooting | Structured fault isolation and functional verification |
| Configuration persistence | Post-reboot network configuration verification |
| Technical documentation | Network architecture, corrective actions, and verification boundaries |

These competencies are relevant to Linux support, technical support, NOC, IT infrastructure support, and junior system administration roles.

## 16. Documentation & Evidence

### Primary Source

`Lab-1 Primary Lab Document.docx`

Relevant sections:

- Section 4 — Ubuntu installation and networking issue.
- Section 5 — Network configuration.
- Section 6 — Network verification and troubleshooting.
- Section 7 — DNS verification.
- Section 55.2 — Missing persistent network configuration.
- Section 56 — Final lab environment.

### Related Supporting Sources

- `Lab-1 Linux Command Reference.docx`
- `Lab-1 Linux Concepts, Command Understanding & Extensions.docx`
- `Lab-1 Guided Practice Scenarios.docx`
- `(DailyReview)Lab-1 Troubleshooting-Scenarios-Portfolio-REVISED.docx`
- `(DailyReview)Lab-1 Linux Troubleshooting Quick reference & Decision Guide.docx`

The supporting sources provide related command knowledge, troubleshooting exercises, and diagnostic methodology.

### Evidence Classification

| Content Type | Evidence Basis |
|---|---|
| Initial network symptoms | Original written lab records |
| Interface name | Documented observation |
| IPv4 address and prefix | Documented configuration result |
| Subnet mask and broadcast address | Derived from documented prefix |
| Default gateway | Documented routing result |
| Manual interface activation | Documented operation |
| Interface activation command | Representative syntax |
| Netplan YAML | Representative configuration reconstruction |
| Netplan generation and application | Documented operations |
| Standard Netplan commands | Representative syntax |
| Gateway and external ICMP tests | Documented commands and observations |
| DNS verification | Documented commands and observations |
| HTTPS connectivity | Reported successful result |
| Configuration persistence | Documented post-reboot observation |
| Mermaid diagrams | Reconstructed technical representations |
| Supplementary commands | Additional technical guidance |
| Security considerations | Recommended practices |

Dedicated screenshots and complete raw terminal-output captures are not available for this foundational network configuration exercise.

Verification statements reflect the original written lab observations rather than independently reproduced command output.

### Scope & Limitations

- This exercise represents foundational guided implementation and troubleshooting within a controlled local homelab.
- It is separate from the six guided practice scenarios and six independently completed troubleshooting tickets.
- The exact original Netplan filename and complete YAML contents are not retained.
- The complete initial interface flags and carrier-state output are not retained.
- Exact upstream DNS server addresses are not retained.
- The exact HTTPS command, destination, response status, and TLS details are not retained.
- Configuration persistence was verified, but complete repetition of every network test following reboot is not established.
- Supplementary diagnostic commands are not presented as additional completed practical activities.
- Static IPv4 deployment, IPv6 rollout, VLAN configuration, advanced routing, packet capture analysis, and comprehensive firewall hardening are not claimed as part of this foundational exercise.

## 17. Final Status

Persistent IPv4 connectivity was successfully established within Ubuntu-Server01 using DHCP configuration through Netplan.

The documented operational configuration included:

| Component | Final Result |
|---|---|
| Network adapter | VirtualBox NAT |
| Network interface | `enp0s3` |
| Address assignment | DHCP |
| Observed IPv4 address | `10.0.2.15/24` |
| Default gateway | `10.0.2.2` |
| Gateway reachability | Successful |
| External IPv4 reachability | Successful to tested destination |
| DNS resolution | Successful |
| Hostname connectivity | Reported successful |
| HTTPS connectivity | Reported successful |
| Network configuration persistence | Verified following reboot |

The resulting network configuration provided a functional foundation for subsequent Linux administration, remote SSH administration, service management, and structured troubleshooting exercises.

---

## Related Documentation

- [Server Deployment Overview](README.md)
- [Ubuntu Server Virtual Machine Deployment](virtual-machine-deployment.md)
- [Virtualization Troubleshooting](virtualization-troubleshooting.md)
- [System Baseline](system-baseline.md)
- [SSH Configuration and Troubleshooting](../03-remote-administration/ssh-configuration-and-troubleshooting.md)
- [Guided Troubleshooting Practice](../04-troubleshooting/guided-practice/README.md)
- [INC-001 — External Connectivity Failure](../04-troubleshooting/completed-incidents/INC-001-external-connectivity-failure.md)
- [Troubleshooting Methodology](../documentation/troubleshooting-methodology.md)
- [Linux Command Reference](../documentation/command-reference.md)
- [Troubleshooting Overview](../04-troubleshooting/README.md)
- [Main Repository README](../README.md)
