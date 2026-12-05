# Linux Network Configuration & Connectivity Verification

## Overview

A hands-on Linux network configuration and troubleshooting exercise
focused on establishing persistent network connectivity within an
Ubuntu Server virtual machine operating in Oracle VirtualBox.

Following an offline Ubuntu Server installation, the virtual machine
required persistent network configuration before normal external
IPv4 connectivity could be established.

The troubleshooting process incorporated network interface inspection,
manual interface activation, DHCP configuration through Netplan,
routing verification, DNS diagnostics, and application-layer
connectivity testing.

The resulting network configuration was verified following a system
reboot to establish configuration persistence.

## Configuration Objectives

- Identify and inspect the primary Linux network interface.
- Investigate missing IPv4 address assignment.
- Identify missing persistent network configuration.
- Distinguish administrative interface state from operational state.
- Distinguish temporary interface activation from persistent settings.
- Configure DHCP-based IPv4 addressing using Netplan.
- Verify interface state and address assignment.
- Inspect the IPv4 routing table.
- Verify connectivity to the VirtualBox NAT gateway.
- Test external connectivity independently of DNS.
- Inspect DNS resolver configuration.
- Verify hostname resolution and HTTPS connectivity.
- Confirm network configuration persistence following reboot.
- Establish a functional networking baseline for remote administration.

## Lab Environment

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
| Exercise classification | Guided implementation and troubleshooting |

## Technologies & Tools

| Technology or Tool | Application |
|---|---|
| Oracle VirtualBox NAT | Guest external network connectivity |
| Linux networking utilities | Interface and routing inspection |
| DHCP | Dynamic IPv4 configuration |
| Netplan | Persistent network configuration |
| YAML | Network configuration syntax |
| ICMP | Gateway and external reachability testing |
| systemd-resolved | DNS resolution and resolver inspection |
| HTTPS | Application-layer connectivity verification |

## Network Architecture

Ubuntu-Server01 uses a VirtualBox NAT network adapter to communicate
with external network resources through the Windows host.

```mermaid
flowchart TD
    A["Ubuntu-Server01"]
    B["enp0s3"]
    C["IPv4: 10.0.2.15/24"]
    D["VirtualBox NAT Gateway: 10.0.2.2"]
    E["Windows Host"]
    F["External Network"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
```

The diagram represents the documented logical network path rather
than a complete representation of the internal NAT implementation.

VirtualBox NAT provides external connectivity without requiring the
guest operating system to connect directly to the physical network
through a bridged adapter.

The guest receives its IPv4 configuration dynamically through DHCP.

## Network Addressing

| Parameter | Documented Configuration |
|---|---|
| Network interface | `enp0s3` |
| Address assignment | DHCP |
| IPv4 address | `10.0.2.15` |
| Network prefix | `/24` |
| Subnet mask | `255.255.255.0` |
| IPv4 network | `10.0.2.0/24` |
| Broadcast address | `10.0.2.255` |
| Default gateway | `10.0.2.2` |
| Network adapter mode | VirtualBox NAT |
| Persistent configuration | Netplan |

The subnet mask, network address, and broadcast address are derived
from the documented IPv4 address and prefix.

The assigned IPv4 address represents the documented DHCP lease rather
than a manually configured static address.

The exact upstream DNS server addresses are not reproduced because
they are not specified in the relevant written source sections.

## Initial Network Configuration Issue

### Installation Context

Ubuntu Server was successfully installed using an offline installation
approach after repeated difficulties involving the Ubuntu installer
and package mirror.

The VirtualBox virtual network cable was temporarily disconnected
to complete the installation offline.

Following successful installation, the virtual network cable was
reconnected.

However, reconnecting the virtual network cable did not independently
establish functional network configuration within Ubuntu Server.

### Reported Issue

The installed operating system did not initially have the persistent
network configuration required for normal IPv4 connectivity.

The primary network interface was recognized but lacked the expected
operational configuration.

### Initial Symptoms

The documented findings included:

- Network interface `enp0s3` was recognized.
- The interface was initially down.
- No IPv4 address was assigned to the interface.
- The `/etc/netplan/` directory was empty.
- Expected persistent DHCP configuration was missing.
- Normal external IPv4 connectivity had not been established.

These findings supported investigation of the local network interface
and its configuration before testing external network destinations.

## Troubleshooting Investigation

### Step 1 — Identify the Network Interface

The following command was used to inspect the available network
interfaces:

```bash
ip link
```

The command provides visibility into network interface identification,
administrative state, operational state, and applicable link flags.

The primary network interface was identified as:

```text
enp0s3
```

The interface existed within Ubuntu Server but was initially down.

This established that the guest operating system recognized the
virtual network interface.

Interface recognition alone did not establish that the interface
had functional network connectivity.

### Administrative vs. Operational Interface State

Linux network interface diagnostics distinguish between administrative
state and operational link conditions.

| Interface Indicator | Interpretation |
|---|---|
| `UP` flag | Interface is administratively enabled |
| `LOWER_UP` flag | Lower-layer link is reported as operational |
| Operational state | Current operational status of the interface |
| `NO-CARRIER` flag | No usable carrier is currently detected |

An administratively enabled interface may still lack carrier or
functional network connectivity.

The original written documentation identifies the interface as
initially down.

The complete original interface flags and carrier-state output
are not reproduced.

### Step 2 — Inspect IPv4 Address Assignment

The following command was used to inspect network interface
addressing:

```bash
ip addr
```

The investigation established that `enp0s3` did not initially
have an assigned IPv4 address.

The absence of an IPv4 address prevented normal IPv4 communication
through the affected interface.

The combined interface and address inspection helped distinguish
between an unrecognized network adapter and a recognized interface
without the required configuration.

| Command | Diagnostic Purpose |
|---|---|
| `ip link` | Inspect network interfaces and link state |
| `ip addr` | Inspect interface address configuration |

### Step 3 — Inspect Persistent Network Configuration

The `/etc/netplan/` directory was identified as empty.

Netplan defines network configuration that is translated into
settings for the applicable network management backend.

The `/etc/netplan/` directory is the standard location for
persistent administrator-managed Netplan configuration files.

Netplan can also read configuration from other locations,
including `/lib/netplan/` and `/run/netplan/`.

An empty `/etc/netplan/` directory does not independently establish
that no effective network configuration exists anywhere on a system.

In this lab, the empty directory was evaluated alongside the
missing IPv4 address and initially down interface.

The combined findings supported the documented conclusion that
the expected persistent DHCP configuration had not been established.

The following command provides a standard method of inspecting
the Netplan configuration directory:

```bash
ls -la /etc/netplan/
```

This command is included as a supplementary diagnostic example.

The empty directory is documented in the original lab records,
but the exact directory inspection command is not reproduced.

### Step 4 — Manually Activate the Network Interface

The interface was manually brought up during the recovery procedure.

The following command represents the standard Linux procedure
corresponding to the documented action:

```bash
sudo ip link set dev enp0s3 up
```

The exact original command syntax is not retained in the relevant
source section.

Manual interface activation changes the administrative state of
the interface during the current runtime.

This action does not independently establish:

- Operational link or carrier availability.
- Successful DHCP address assignment.
- A functional default route.
- External IPv4 connectivity.
- DNS resolution.
- Application-layer connectivity.
- Configuration persistence following reboot.

Persistent network configuration was therefore required.

### Step 5 — Correlate Diagnostic Findings

| Finding | Troubleshooting Significance |
|---|---|
| `enp0s3` recognized | Virtual interface detected |
| Interface initially down | Interface-state investigation required |
| No IPv4 address | Expected address configuration missing |
| Empty `/etc/netplan/` | Expected persistent settings absent |
| Manual interface activation | Temporary runtime change |
| DHCP configuration required | Persistent address assignment needed |

The combined findings supported remediation of the missing
persistent network configuration.

## Root Cause Assessment

The documented network configuration issue was associated with
the absence of the expected persistent Netplan settings following
the offline Ubuntu Server installation.

The interface was recognized but initially down and lacked an
assigned IPv4 address.

Manual activation addressed the immediate administrative
interface-state issue.

Creating and applying persistent DHCP configuration addressed
the missing network configuration.

The subsequent successful network verification and reboot testing
supported the documented root cause assessment.

The offline installation provides the context in which the missing
configuration was discovered.

The exact installer behavior responsible for leaving the expected
Netplan configuration absent was not independently established.

## Persistent Network Configuration — Netplan

### Configuration Directory

A persistent Netplan configuration was created within:

```text
/etc/netplan/
```

The configuration enabled DHCP-based IPv4 address assignment
for `enp0s3`.

### DHCP Configuration

The following YAML reconstructs the documented network configuration:

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
```

| Configuration Parameter | Purpose |
|---|---|
| `network` | Defines the Netplan network configuration |
| `version: 2` | Specifies the Netplan configuration format |
| `ethernets` | Defines Ethernet interface settings |
| `enp0s3` | Identifies the target network interface |
| `dhcp4: true` | Enables DHCP-based IPv4 configuration |

The YAML represents the documented settings rather than a
verbatim export of the original configuration file.

The original filename, complete file contents, and explicitly
configured renderer are not established by the relevant written
source sections.

No additional static addressing, DNS server, or default gateway
configuration is presented as part of the original YAML.

### DHCP-Based Network Configuration

DHCP allows the guest operating system to obtain network
configuration dynamically.

The documented configuration resulted in:

- IPv4 address assignment.
- A `/24` network prefix.
- A default route through the VirtualBox NAT gateway.
- Functional external IPv4 connectivity.

DNS configuration was inspected separately during verification.

The documented IPv4 address is not treated as a permanently
reserved or manually configured static address.

### Configuration Validation & Generation

The original lab documentation records that the Netplan
configuration was validated, generated, and applied.

The corresponding standard Netplan generation command is:

```bash
sudo netplan generate
```

The command processes Netplan configuration and generates
configuration for the applicable network management backend.

It can identify syntax and configuration errors.

Successful generation does not independently apply the new
network settings or establish successful connectivity.

### Configuration Application

The corresponding standard configuration application command is:

```bash
sudo netplan apply
```

Applying the configuration allows the network management backend
to implement the defined network settings.

The generation and application commands represent the standard
procedures corresponding to the documented activities.

They are not presented as verbatim command-history captures.

Following configuration, `enp0s3` successfully received its
documented IPv4 address.

## Post-Configuration Verification

Network connectivity was verified in stages to isolate potential
failures at different points in the communication path.

### Step 1 — Verify Interface State

```bash
ip link
```

The consolidated lab documentation records that the interface
was operational following remediation.

| Parameter | Documented Result |
|---|---|
| Network interface | `enp0s3` |
| Interface functionality | Restored |

The complete administrative flags, operational state, and carrier
information are not reproduced as raw command output.

Interface functionality was evaluated alongside successful address
assignment and subsequent connectivity testing.

### Step 2 — Verify IPv4 Address Assignment

```bash
ip addr
```

The documented IPv4 configuration was:

```text
10.0.2.15/24
```

Successful address assignment established that the interface
received its expected IPv4 configuration.

An assigned IPv4 address does not independently establish
that routing, DNS, or external application connectivity is
functional.

### Step 3 — Verify the Routing Table

```bash
ip route
```

The documented default gateway information can be represented as:

```text
default via 10.0.2.2
```

This represents the relevant documented default route information
rather than a complete routing-table export.

The default route established a configured path for traffic
destined outside the local IPv4 subnet when no more specific
route applies.

The presence of a default route does not independently establish
successful packet forwarding.

Gateway and external connectivity were therefore tested separately.

### Step 4 — Test Gateway Connectivity

```bash
ping -c 4 10.0.2.2
```

The VirtualBox NAT gateway was tested using ICMP echo requests.

Successful responses established reachability between
Ubuntu-Server01 and the tested NAT gateway.

This provided evidence that the server could communicate with
the gateway through its configured network interface.

The exact latency values and packet-loss statistics are not
reproduced because they are not retained in the relevant
written source sections.

### Step 5 — Test External IPv4 Connectivity

```bash
ping -c 4 8.8.8.8
```

An external IPv4 destination was tested directly without
requiring hostname resolution.

Successful responses established external IPv4 reachability
to the tested destination.

This helped distinguish basic IP connectivity from potential
DNS-related failures.

The test provided evidence that the configured network path
could support external ICMP communication.

Successful communication with one external destination does
not establish universal Internet or application availability.

### Step 6 — Inspect DNS Resolver Configuration

```bash
resolvectl status
```

The command was used to inspect the DNS resolver configuration
associated with the network environment.

Relevant information available through this command can include:

- Global DNS configuration.
- Per-interface DNS configuration.
- Configured DNS servers.
- Current DNS server selection.
- DNS routing and search domains.

The exact resolver output is not reproduced.

The command provided visibility into resolver configuration
before evaluating hostname resolution.

### Step 7 — Verify DNS Resolution

```bash
resolvectl query google.com
```

The command was used to test hostname resolution through
systemd-resolved.

Successful DNS resolution was documented during the network
verification procedure.

The source also records successful hostname-based external
connectivity testing.

The exact hostname connectivity command and returned IP addresses
are not reproduced where they are not specified in the written
source.

DNS resolution and network reachability were evaluated as
separate verification stages.

Successful hostname resolution establishes that a name can be
resolved through the configured resolver path.

It does not independently establish that the resolved destination
accepts connections or provides the expected application service.

### Step 8 — Verify HTTPS Connectivity

The consolidated lab documentation records successful HTTPS
access following network configuration recovery.

This provided application-layer verification beyond interface
state, IP addressing, routing, ICMP reachability, and DNS
resolution.

The exact HTTPS command, destination, response status, and TLS
details are not retained in the relevant written source sections.

No specific HTTP status code or TLS negotiation result is
presented as captured evidence.

The following command provides a supplementary example of
HTTPS connectivity testing:

```bash
curl -I --max-time 10 https://example.com
```

The `-I` option instructs curl to issue an HTTP HEAD request
and display response headers.

The `--max-time 10` option limits the maximum operation time
to ten seconds.

The command requires curl to be installed and the tested
destination to support the applicable request.

An HTTP response can establish communication with the responding
service without necessarily establishing that the requested
application operation was successful.

This is a representative diagnostic command rather than the
original command confirmed as executed during the lab.

Successful HTTPS access does not establish comprehensive
application availability or security validation.

## Configuration Persistence Verification

### Reboot Testing

The original lab documentation records that the network
configuration was tested following a system reboot.

The persistent Netplan configuration remained functional.

This established that network operation did not depend solely
on temporary runtime interface activation.

### Documented Post-Reboot Outcome

| Verification Area | Documented Result |
|---|---|
| Persistent network configuration | Retained |
| Network functionality | Restored after reboot |
| Configuration persistence | Successfully verified |

The written source confirms successful configuration persistence.

A complete command-by-command post-reboot transcript is not
retained in the relevant source sections.

The individual gateway, external IPv4, DNS, and HTTPS tests
are therefore not presented as separately repeated post-reboot
results unless explicitly documented.

### Temporary vs. Persistent Configuration

| Configuration Method | Behavior |
|---|---|
| Manual interface activation | Changes runtime administrative state |
| Netplan YAML configuration | Defines persistent network settings |
| Netplan generation | Generates backend configuration |
| Netplan application | Applies configured network settings |
| Reboot verification | Tests configuration persistence |

The successful reboot test demonstrated the distinction between
restoring immediate functionality and establishing persistent
network configuration.

## Network Troubleshooting Methodology

The lab incorporated a structured network verification approach
rather than relying on a single connectivity test.

```mermaid
flowchart TD
    A["Identify Network Interface"]
    B["Inspect Interface State"]
    C["Verify IPv4 Address"]
    D["Inspect Routing Table"]
    E["Test Default Gateway"]
    F["Test External IPv4 Connectivity"]
    G["Inspect DNS Configuration"]
    H["Verify Hostname Resolution"]
    I["Verify Application Connectivity"]
    J["Verify Configuration Persistence"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
```

The diagram represents the consolidated verification methodology
developed during the lab rather than an exact timestamped
command sequence.

### Diagnostic Interpretation

| Observed Symptom | Investigation Focus |
|---|---|
| Interface not recognized | Virtual adapter and driver configuration |
| Interface down | Administrative state and link conditions |
| No carrier | Virtual cable and lower-layer connectivity |
| No IPv4 address | DHCP and persistent configuration |
| Missing default route | Routing and DHCP configuration |
| Gateway unreachable | Local network path, filtering, and gateway |
| Gateway works but external IP fails | NAT, routing, host connectivity, filtering |
| External IP works but DNS fails | Resolver settings, DNS reachability, filtering |
| DNS works but HTTPS fails | TCP, TLS, proxy, or application conditions |
| Connectivity lost after reboot | Configuration persistence |

These relationships provide investigation starting points
rather than definitive root cause conclusions.

External connectivity failures may also result from destination
unavailability or upstream network conditions.

DNS failures may involve unreachable DNS servers, filtering,
incorrect resolver settings, or unavailable DNS services.

An unsuccessful ICMP test can result from traffic filtering
rather than complete network unavailability.

Additional evidence is required to establish the cause of
each individual failure.

## Supplementary Diagnostic Commands

The following commands provide additional diagnostic options
for similar Linux networking investigations.

Unless explicitly identified elsewhere, these commands are
supplementary examples rather than additional procedures
confirmed as executed during the original network configuration
exercise.

### Interface and Address Inspection

```bash
ip -br link
ip -br addr
ip -4 addr show dev enp0s3
```

| Command | Purpose |
|---|---|
| `ip -br link` | Display concise interface-state information |
| `ip -br addr` | Display concise interface addressing |
| `ip -4 addr show dev enp0s3` | Inspect IPv4 addresses on the interface |

These commands provide focused views of interface state
and address assignment.

### Routing Diagnostics

```bash
ip -4 route
ip route get 8.8.8.8
```

| Command | Purpose |
|---|---|
| `ip -4 route` | Inspect the IPv4 routing table |
| `ip route get 8.8.8.8` | Inspect route selection for a destination |

Route selection inspection can identify the selected interface,
next hop, and source address where applicable.

The command does not transmit an ICMP echo request or
independently establish destination reachability.

### Neighbor Table Inspection

```bash
ip neigh show dev enp0s3
```

The command provides visibility into neighbor information
associated with the interface.

For IPv4, neighbor information can help investigate ARP-based
address resolution and local next-hop communication.

An empty neighbor table or incomplete neighbor entry requires
interpretation alongside recent traffic, interface state, and
routing configuration.

An empty neighbor table does not independently establish a
network failure.

### Effective Netplan Configuration

```bash
sudo netplan get
```

The command displays the effective merged Netplan configuration.

It can help identify unexpected settings or overlapping
configuration definitions.

The effective configuration may differ from the contents of
an individual YAML file when multiple configuration sources
are present.

### Controlled Configuration Changes

```bash
sudo netplan try
```

The command temporarily applies the proposed configuration
and attempts automatic rollback if the configuration is
not confirmed.

This can reduce the risk of losing network access during
configuration changes.

Automatic rollback should not be treated as a guaranteed
substitute for console access or an independent recovery plan.

The command is included as supplementary operational guidance
rather than an executed procedure from the original exercise.

### System Name-Resolution Diagnostics

```bash
getent ahostsv4 google.com
```

The command queries IPv4 address information through the
system name-service configuration.

It can be used alongside the documented `resolvectl` commands
to compare different name-resolution paths.

The result may depend on the system's Name Service Switch
configuration and applicable local resolution mechanisms.

The command is not presented as an additional procedure
confirmed during the original network recovery.

## Remote Administration Integration

The completed network configuration provided the foundation
for subsequent SSH remote administration.

The final Homelab 1 environment incorporated VirtualBox NAT
port forwarding and an OpenSSH service within Ubuntu Server.

| Component | Final Documented Configuration |
|---|---|
| Guest network interface | `enp0s3` |
| Guest IPv4 address | `10.0.2.15` |
| Guest SSH port | TCP/22 |
| Host forwarding address | `127.0.0.1` |
| Host forwarding port | TCP/2222 |
| Remote administration client | Windows PowerShell |

The forwarding configuration allowed the Windows host to
initiate SSH connections through the local forwarded port.

The guest SSH service continued to use TCP port 22.

The host forwarding port and guest service port represent
different endpoints within the NAT forwarding configuration.

These settings represent the subsequent remote administration
environment.

SSH configuration, TCP listener inspection, connection
troubleshooting, and remote-session verification are separate
administration activities.

They are not presented as part of the initial Netplan
configuration procedure.

## Documented Verification Results

| Verification Area | Documented Outcome |
|---|---|
| Network interface identification | Successful |
| Initial interface-state issue | Identified |
| Missing IPv4 address | Identified |
| Empty Netplan directory | Identified |
| Manual interface activation | Completed |
| Persistent DHCP configuration | Created |
| Netplan configuration validation | Completed |
| Netplan configuration application | Completed |
| Final interface functionality | Restored |
| IPv4 address assignment | `10.0.2.15/24` |
| Default gateway | `10.0.2.2` |
| Gateway connectivity | Successful |
| External IPv4 connectivity | Successful |
| DNS resolver inspection | Completed |
| DNS resolution | Successful |
| Hostname-based connectivity | Successful |
| HTTPS access | Successful |
| Configuration persistence | Verified following reboot |
| Subsequent SSH administration | Functional |

The documented results establish functional network configuration
and connectivity within the tested lab environment.

Exact packet-loss statistics, latency measurements, DHCP lease
details, DNS response records, and HTTPS response details are
not reproduced where they are not retained in the written
documentation.

## Evidence-Based Troubleshooting

The network configuration exercise emphasizes correlating
configuration information, operational state, and functional
verification.

Important technical distinctions include:

- Interface recognition does not establish operational link state.
- Administrative activation does not establish carrier availability.
- An assigned IPv4 address does not establish external reachability.
- A configured default route does not establish successful forwarding.
- Gateway reachability does not establish external network availability.
- Successful ICMP testing does not establish application availability.
- External IPv4 connectivity does not establish DNS functionality.
- Successful DNS resolution does not establish application connectivity.
- Successful HTTPS access does not establish comprehensive security.
- Temporary runtime changes do not establish configuration persistence.

The documented troubleshooting process combined configuration
inspection, targeted remediation, functional testing, and reboot
verification.

## Supplementary Security Considerations

### Confidentiality

Network configuration files and diagnostic output may contain
environment-specific information.

Potentially sensitive information can include:

- Internal network addressing.
- Hostnames and infrastructure identifiers.
- DNS server addresses.
- Network search domains.
- Authentication-related configuration.
- Environment-specific network topology.

The IPv4 addresses reproduced in this document belong to the
private address space used by the controlled VirtualBox NAT
environment.

Credentials, private keys, public-facing host identifiers,
and unrelated physical network configuration are not included.

Network configuration and diagnostic evidence should be reviewed
before public disclosure.

### Integrity

Persistent network configuration affects how the operating
system communicates with other systems and network resources.

Unauthorized configuration changes could modify:

- IP address assignment.
- Default gateway selection.
- DNS resolver settings.
- Network interface behavior.
- Network traffic forwarding paths.

Netplan configuration files should be appropriately owned
and protected against unauthorized access and modification.

For typical administrator-managed Netplan YAML files, root
ownership and permission mode `600` are recommended.

Mode `600` grants read and write permissions to the file
owner while denying permissions to the group and other users.

The following command provides supplementary ownership and
permission inspection:

```bash
sudo ls -l /etc/netplan/
```

The original Homelab 1 documentation does not establish that
Netplan file ownership or permissions were explicitly changed
or verified during this exercise.

Root ownership and restrictive file permissions are therefore
presented as supplementary security recommendations rather
than verified implemented controls.

### Availability

Missing or incorrect persistent network configuration can
prevent a server from communicating with required services.

Potential operational impacts include:

- Loss of remote administration.
- Package repository access failures.
- DNS resolution failures.
- Application connectivity failures.
- Loss of network access following reboot.

The documented remediation established persistent network
configuration and verified functionality following restart.

Network configuration changes on remotely administered systems
should incorporate appropriate recovery planning.

Relevant considerations include:

- Preserving existing configuration files.
- Maintaining console or alternative administrative access.
- Validating configuration before application.
- Assessing the impact of routing and DNS changes.
- Retesting required network services.
- Verifying configuration persistence.

These considerations represent supplementary operational
guidance rather than additional procedures confirmed as
performed during the original exercise.

### Network Exposure

VirtualBox NAT generally limits unsolicited inbound connections
unless port forwarding or other access mechanisms are configured.

NAT does not replace host-based firewalls, secure service
configuration, authentication, or access-control policies.

The subsequent SSH forwarding configuration used the host
loopback address.

Binding the forwarding rule to `127.0.0.1` limits direct
connections to that forwarded endpoint to the local host.

The complete firewall configuration and all possible inbound
network paths were not independently verified as part of
this network configuration exercise.

## Key Troubleshooting Findings

- Missing persistent configuration can prevent normal network
  operation even when a virtual network adapter is recognized.
- Interface state, address assignment, routing, and application
  connectivity require separate verification.
- Runtime interface activation is not a substitute for
  persistent network configuration.
- DHCP-assigned addresses should not be treated as static
  configuration.
- Testing external IP addresses independently of DNS helps
  narrow the scope of connectivity investigations.
- Application-layer testing provides additional verification
  beyond ICMP reachability.
- Reboot testing helps establish whether network configuration
  persists.
- Functional network configuration provides the foundation
  for subsequent remote administration.

## Technical Skills Demonstrated

### Linux Network Administration

- Network interface identification
- Interface-state inspection
- IPv4 address inspection
- DHCP-based network configuration
- Persistent Netplan configuration
- YAML-based network settings
- Default gateway verification
- IPv4 routing-table inspection

### Network Troubleshooting

- Missing network configuration investigation
- Temporary interface activation
- Configuration-dependent fault isolation
- Gateway connectivity testing
- External IPv4 connectivity testing
- DNS resolver inspection
- Hostname resolution verification
- HTTPS connectivity verification
- Configuration persistence verification

### Virtualized Infrastructure

- VirtualBox NAT networking
- Virtual network adapter inspection
- Guest network configuration
- Host and guest network dependency awareness
- Remote administration connectivity preparation

### Security & Operational Awareness

- Network configuration confidentiality considerations
- Configuration integrity awareness
- Network availability assessment
- Remote access dependency awareness
- Evidence-based troubleshooting documentation

## Professional Relevance

This exercise demonstrates practical Linux networking and
troubleshooting skills relevant to:

- Network Operations Center (NOC) Technician
- Linux Support Technician
- Linux Support Engineer
- Technical Support Engineer
- IT Infrastructure Support
- Junior Linux System Administrator

The exercise emphasizes structured network fault isolation,
persistent configuration management, connectivity verification,
and operational readiness.

These skills are applicable to investigating server connectivity
issues, identifying affected network components, and verifying
recovery following configuration changes.

## Documentation & Evidence

This document is based on the original written Homelab 1
implementation and troubleshooting records.

Relevant sections of the primary lab document include:

- Section 2 — Lab environment.
- Sections 4–7 — Installation, network configuration, and verification.
- Section 22 — SSH connectivity and NAT port forwarding.
- Section 55.1 — Ubuntu installer and package mirror failure.
- Section 55.2 — Missing persistent network configuration.
- Section 56 — Final lab environment.

The documented findings represent recorded configuration
activities, troubleshooting procedures, and verification
results.

The Mermaid diagrams and Netplan YAML are reconstructed
technical representations rather than captured screenshots
or verbatim configuration exports.

Standard command examples are distinguished from commands
explicitly documented as executed.

Dedicated screenshots, packet captures, and complete raw
terminal-output records are not included in the relevant
written lab documentation.

Verification statements therefore reflect the original
documented observations rather than newly reproduced
diagnostic output.

## Lab Scope & Limitations

This exercise was completed within a controlled local
virtualization environment.

The activities represent guided practical implementation
and troubleshooting rather than professional production
experience or an independently completed incident.

The documented network configuration consists of a single
Ubuntu Server virtual machine using VirtualBox NAT and
DHCP-based IPv4 addressing.

Static internal network configuration, dual-stack networking,
VLAN implementation, and multi-server routing are outside
the scope of this particular exercise.

The original lab records contain inconsistent Ubuntu point
releases of 24.04.4 and 24.04.5.

Ubuntu Server 24.04 LTS is therefore used throughout this
documentation.

The exact original Netplan filename, complete YAML contents,
and explicitly configured network renderer are not established.

The underlying installer behavior responsible for the missing
persistent configuration was not independently established.

The exact HTTPS command, destination, response status, and
TLS negotiation details are not retained in the relevant
source sections.

Configuration persistence was verified following reboot,
but a complete transcript of repeated post-reboot tests
is not available in the written documentation.

Successful connectivity verification establishes the observed
functionality of the tested network configuration rather than
comprehensive network performance, security, or availability
validation.

Supplementary diagnostic commands and security considerations
are not presented as additional completed lab activities.

## Final Status

The initial network configuration issue was successfully
resolved.

Ubuntu-Server01 established functional and persistent network
connectivity using Netplan and VirtualBox NAT.

The final documented configuration incorporated:

- Functional network interface `enp0s3`.
- DHCP-based IPv4 configuration.
- IPv4 address `10.0.2.15/24`.
- Default gateway `10.0.2.2`.
- Functional gateway connectivity.
- Functional external IPv4 connectivity.
- Successful DNS resolution.
- Successful HTTPS access.
- Persistent network configuration verified following reboot.

The completed configuration provided the networking foundation
for subsequent Linux system administration, package management,
SSH remote administration, service management, and structured
troubleshooting exercises.

---

## Related Documentation

- [Ubuntu Server Virtual Machine Deployment](virtual-machine-deployment.md)
- [Virtualization Troubleshooting & Host Compatibility](virtualization-troubleshooting.md)
