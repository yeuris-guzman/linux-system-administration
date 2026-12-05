# Ubuntu Server Virtual Machine Deployment

## Overview

A hands-on Ubuntu Server deployment using Oracle VirtualBox as the
foundation for a Linux system administration and troubleshooting environment.

The deployment incorporates virtual machine configuration, operating system
installation, LVM storage, persistent network configuration, and system
resource verification.

Installation difficulties were addressed through an offline installation
approach, followed by network configuration within the installed operating
system.

A separate host-side virtualization issue affecting multi-vCPU operation
was also investigated and resolved.

The resulting environment supports Linux system administration, remote
administration, service management, log analysis, and structured
troubleshooting exercises.

## Deployment Objectives

- Deploy Ubuntu Server in Oracle VirtualBox.
- Establish a command-line Linux administration environment.
- Configure virtual hardware and storage resources.
- Inspect disk partitions, logical volumes, and filesystem capacity.
- Troubleshoot operating system installation failures.
- Investigate host-side virtualization compatibility issues.
- Establish persistent IPv4 network connectivity.
- Verify routing, DNS resolution, and application connectivity.
- Inspect system resources and establish a functional baseline.
- Prepare the environment for subsequent administration exercises.

## Lab Environment

### Host and Virtualization Platform

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 |
| Virtualization platform | Oracle VirtualBox 7.2.14 |
| Remote administration client | Windows PowerShell |
| Environment type | Local virtualized homelab |
| Exercise classification | Guided implementation and troubleshooting |
| Lab period | August–September 2026 |

### Virtual Machine Configuration

| Component | Configuration |
|---|---|
| Virtual machine name | Ubuntu-Server01 |
| Linux hostname | `ubuntu-server01` |
| Guest operating system | Ubuntu Server 24.04 LTS |
| Initial operational CPU allocation | 1 vCPU |
| Final CPU allocation | 2 vCPUs |
| Memory allocation | 3 GB RAM |
| Virtual disk capacity | 30 GB |
| Storage management | LVM |
| Network adapter mode | NAT |
| Network interface | `enp0s3` |
| IPv4 configuration | DHCP |
| Assigned IPv4 address | `10.0.2.15/24` |
| Default gateway | `10.0.2.2` |

The virtual machine initially operated with one virtual CPU due to a
host-side virtualization issue.

Two-vCPU operation was subsequently restored following investigation
and remediation of the Windows virtualization environment.

## Technologies & Tools

| Technology or Tool | Application |
|---|---|
| Oracle VirtualBox | Virtual machine deployment and administration |
| Ubuntu Server | Linux operating system and administration |
| Windows PowerShell | Remote administration client |
| LVM | Logical storage allocation and inspection |
| VirtualBox NAT | Guest network connectivity |
| DHCP | Dynamic IPv4 address assignment |
| Netplan | Persistent network configuration |
| systemd-resolved | DNS resolver inspection |
| ICMP | Network reachability diagnostics |
| Linux CLI utilities | System configuration and resource verification |

## Virtual Machine Architecture

```mermaid
flowchart TD
    A["Windows 10 Host"]
    B["Oracle VirtualBox"]
    C["Ubuntu-Server01"]
    D["Ubuntu Server 24.04 LTS"]
    E["Virtual Hardware"]
    F["2 vCPUs"]
    G["3 GB RAM"]
    H["30 GB Virtual Disk"]
    I["NAT Network Adapter"]
    J["LVM Storage"]
    K["enp0s3"]

    A --> B
    B --> C
    C --> D
    C --> E
    E --> F
    E --> G
    E --> H
    E --> I
    H --> J
    I --> K
```

The architecture represents the final documented virtual machine
configuration following deployment and virtualization troubleshooting.

## Ubuntu Server Installation

### Operating System Selection

Ubuntu Server was selected because the lab focuses on command-line
server administration and troubleshooting.

The server environment provides a foundation for practicing:

- Linux command-line administration.
- Network configuration and diagnostics.
- System resource inspection.
- User and group administration.
- Filesystem and permission management.
- Process and service administration.
- Remote administration through SSH.
- System and application log analysis.
- Scheduled task administration.

### Virtual Machine Preparation

A dedicated virtual machine named `Ubuntu-Server01` was created
in Oracle VirtualBox.

The virtual machine was configured with a 30 GB virtual disk and
a NAT network adapter.

NAT provides guest access to external network resources through
the host without requiring a directly bridged connection to the
physical network.

Ubuntu Server was subsequently installed within the virtual machine.

## Installation Troubleshooting

### Initial Symptoms

During the initial installation attempts, the Ubuntu installer
repeatedly became stuck while loading components and reading
package information.

Difficulties were also encountered while attempting to access
the Ubuntu package mirror.

Although networking appeared partially functional, the installation
process remained unreliable.

### Investigation

The repeated installation failures indicated that continuing with
the same installation approach was not producing a functional
operating system deployment.

The troubleshooting approach was changed to reduce reliance on
external package repository access during installation.

### Corrective Action

The corrective procedure incorporated:

1. Identification of repeated installation failures.
2. Evaluation of package mirror and network-related symptoms.
3. Temporary disconnection of the VirtualBox virtual network cable.
4. Completion of the Ubuntu Server installation offline.
5. Reconnection of the virtual network cable.
6. Network configuration within the installed operating system.
7. Connectivity and configuration persistence verification.

### Documented Result

The offline installation approach allowed the base operating system
installation to complete successfully.

Persistent network connectivity was subsequently established from
within Ubuntu Server.

The successful workaround demonstrated that external package mirror
access was not required to complete the selected base installation.

The exact underlying cause of the original installation failure was
not conclusively established.

Package mirror difficulties are therefore documented as observed
symptoms rather than a verified root cause.

## Virtualization Compatibility & Recovery

### Multi-vCPU Boot Failure

Ubuntu Server operated successfully with one virtual CPU but
experienced boot failures when configured with two virtual CPUs.

| CPU Configuration | Observed Behavior |
|---|---|
| 1 vCPU | Successful startup |
| 2 vCPUs | Boot failures or unreliable startup |

The functional single-vCPU configuration provided a baseline
for investigating the configuration-dependent failure.

### Host Virtualization Investigation

The investigation incorporated:

- VirtualBox log inspection.
- Comparison of single-vCPU and multi-vCPU behavior.
- Windows hypervisor configuration inspection.
- Investigation of virtualization-based security (VBS).
- Investigation of VirtualBox Native Execution Manager (NEM).
- Identification of WSL2 virtualization dependencies.

The documented investigation attributed the failure to interference
involving the Microsoft hypervisor/VBS environment and VirtualBox's
virtualization execution path on the tested host.

The presence of a Microsoft hypervisor or NEM execution path does
not independently establish a virtualization failure.

### Corrective Action & Verification

The relevant Microsoft virtualization configuration was disabled,
and the Windows host was rebooted.

The virtual machine was subsequently restored to its intended
two-vCPU configuration.

Ubuntu Server successfully completed startup.

Guest CPU availability was verified using:

```bash
nproc
```

Documented result:

```text
2
```

The result established that two processing units were available
to the calling process, consistent with the restored virtual CPU
configuration.

Successful startup and guest-side CPU verification established
functional recovery of the intended configuration.

The exact post-remediation VirtualBox execution backend was not
independently verified through retained diagnostic logs.

The findings apply to the tested host environment and do not
establish universal incompatibility between VirtualBox, Hyper-V,
or VBS.

### Host Functionality Tradeoff

Changing the Windows hypervisor configuration affected WSL2
functionality.

VirtualBox was prioritized for the current Linux homelab environment.

This demonstrated that host virtualization configuration changes
can affect applications and platform capabilities that depend
on the same virtualization infrastructure.

### Extension Pack Compatibility

A separate version mismatch was identified between Oracle VirtualBox
and its installed Extension Pack.

The mismatched Extension Pack was removed and replaced with a version
matching the installed VirtualBox release.

The Extension Pack mismatch was not independently established as
the cause of the multi-vCPU boot failure.

Detailed virtualization investigation and remediation procedures
are documented separately in the virtualization troubleshooting
document.

## Storage Configuration

### Logical Volume Manager

Ubuntu Server was installed using Logical Volume Manager (LVM).

The resulting configuration demonstrated that total virtual disk
capacity does not necessarily equal the capacity allocated to
the root filesystem.

LVM separates storage allocation into physical volumes, volume
groups, and logical volumes.

### Documented Storage Layout

| Storage Component | Approximate Capacity |
|---|---|
| Virtual disk | 30 GB |
| LVM partition (`/dev/sda3`) | 28 GB |
| Volume group (`ubuntu-vg`) | 28 GB |
| Logical volume (`ubuntu-lv`) | 14 GB |
| Unallocated volume group capacity | 14 GB |

These capacities represent approximate values recorded in the
original lab documentation.

They are not exact measurements reconstructed from raw command output.

### LVM Storage Architecture

```mermaid
flowchart TD
    A["Virtual Disk - 30 GB"]
    B["/dev/sda3 - Approx. 28 GB"]
    C["LVM Physical Volume"]
    D["ubuntu-vg - Approx. 28 GB"]
    E["ubuntu-lv - Approx. 14 GB"]
    F["Free VG Capacity - Approx. 14 GB"]
    G["Root Filesystem /"]

    A --> B
    B --> C
    C --> D
    D --> E
    D --> F
    E --> G
```

The diagram represents the documented LVM allocation rather than
a complete disk partition inventory.

Unallocated volume group capacity is distinct from available space
within an existing filesystem.

Additional capacity could be allocated by appropriately expanding
the logical volume and its filesystem.

Storage expansion is not claimed as part of this deployment exercise.

### Storage Verification

The following commands were used to inspect the storage configuration:

```bash
lsblk
df -h
sudo pvs
sudo vgs
sudo lvs
```

| Command | Purpose |
|---|---|
| `lsblk` | Inspect block devices and mount points |
| `df -h` | Inspect mounted filesystem capacity and utilization |
| `sudo pvs` | Inspect LVM physical volumes |
| `sudo vgs` | Inspect volume groups and available capacity |
| `sudo lvs` | Inspect logical volumes and allocated capacity |

The combined inspection established visibility into:

- Virtual disk recognition.
- Partition structure.
- LVM physical volumes.
- Volume group capacity.
- Logical volume allocation.
- Mounted filesystem utilization.

The resulting storage baseline supports subsequent capacity-related
administration and troubleshooting exercises.

## Network Architecture

The virtual machine uses VirtualBox NAT networking.

```mermaid
flowchart TD
    A["Ubuntu-Server01"]
    B["enp0s3 - 10.0.2.15/24"]
    C["VirtualBox NAT - 10.0.2.2"]
    D["Windows Host"]
    E["External Network"]

    A --> B
    B --> C
    C --> D
    D --> E
```

The guest operating system receives its IPv4 configuration through
DHCP.

Persistent network configuration was established using Netplan
following the offline installation.

The assigned IPv4 address represents the documented DHCP lease
rather than a manually configured static address.

## Initial Network Configuration & Recovery

### Initial Symptoms

Following the offline installation, the server did not have
functional network connectivity.

The documented findings included:

- Network interface `enp0s3` initially down.
- Missing IPv4 address assignment.
- Empty `/etc/netplan/` directory.
- Missing expected persistent network configuration.

### Interface Inspection

The network interface was inspected using:

```bash
ip link
ip addr
```

| Command | Purpose |
|---|---|
| `ip link` | Inspect network interface state |
| `ip addr` | Inspect interface address configuration |

The interface was manually activated during the recovery procedure.

Administrative activation alone did not establish successful
network connectivity.

Address assignment, routing, and external connectivity required
separate configuration and verification.

### Persistent Network Configuration

A Netplan configuration was created for `enp0s3` using DHCP.

The following YAML reconstructs the documented configuration:

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
```

The YAML represents the documented configuration rather than
a verbatim export of the original file.

The configuration procedure involved generating and applying
the Netplan configuration.

The corresponding standard commands are:

```bash
sudo netplan generate
sudo netplan apply
```

| Command | Purpose |
|---|---|
| `sudo netplan generate` | Generate backend network configuration |
| `sudo netplan apply` | Apply the network configuration |

Following configuration, the interface received the documented
IPv4 address and network prefix.

### Persistence Verification

The network configuration was subsequently verified following
a system reboot.

The successful post-reboot verification established that the
configuration was persistent rather than dependent on temporary
runtime interface settings.

## Post-Installation System Verification

### System Identification

```bash
hostnamectl
```

The command was used to inspect system identification information,
including:

- Hostname.
- Operating system.
- Kernel.
- System architecture.
- Virtualization environment.

The documented Linux hostname was `ubuntu-server01`.

System identification helped confirm that administrative operations
were being performed on the intended server.

### CPU Verification

```bash
lscpu
nproc
```

| Command | Purpose |
|---|---|
| `lscpu` | Inspect CPU architecture and topology |
| `nproc` | Report processing units available to the process |

The guest CPU configuration was inspected following deployment.

The `nproc` result of `2` confirmed CPU availability consistent
with the restored two-vCPU configuration.

### Memory Verification

```bash
free -h
```

The command was used to inspect memory and swap utilization
in human-readable units.

Available memory was considered separately from completely
unused memory.

The available memory value estimates how much memory can be
used by additional applications without swapping.

Storage resources were inspected using the commands documented
in the Storage Configuration section.

## Network Connectivity Verification

### Interface and Address Verification

The interface inspection established the documented network
configuration:

- Network interface: `enp0s3`
- IPv4 address: `10.0.2.15/24`

Interface recognition and address assignment were inspected
before testing external connectivity.

### Routing Verification

```bash
ip route
```

The documented default gateway was `10.0.2.2`.

The default route established a configured forwarding path for
destinations outside the local subnet.

Actual network reachability was verified separately.

### Gateway Connectivity

```bash
ping -c 4 10.0.2.2
```

Successful responses established connectivity to the VirtualBox
NAT gateway.

### External IPv4 Connectivity

```bash
ping -c 4 8.8.8.8
```

Successful responses established external IPv4 connectivity
to the tested destination without relying on hostname resolution.

This helped distinguish basic IP connectivity from DNS-related
problems.

Successful ICMP testing does not independently establish that
every external destination or application is reachable.

### DNS Verification

```bash
resolvectl status
resolvectl query google.com
```

| Command | Purpose |
|---|---|
| `resolvectl status` | Inspect DNS resolver configuration |
| `resolvectl query google.com` | Test hostname resolution |

The source also records successful hostname-based connectivity
testing following external IPv4 connectivity verification.

DNS resolution was evaluated separately from basic IP reachability.

### HTTPS Verification

The consolidated lab documentation records successful HTTPS
access following network recovery.

The exact HTTPS command and destination are not reproduced in
the relevant source sections.

The documented result provides application-layer verification
beyond ICMP reachability and DNS resolution.

### Network Verification Methodology

The deployment incorporated the following verification approach:

1. Inspect the network interface.
2. Verify interface state and address assignment.
3. Inspect the routing table.
4. Test gateway connectivity.
5. Test external IPv4 connectivity.
6. Verify DNS configuration and hostname resolution.
7. Verify application-layer connectivity.
8. Confirm configuration persistence following reboot.

This represents the consolidated network verification approach
rather than an exact command-by-command transcript.

## System Performance Baseline

The following commands were used to inspect system activity:

```bash
top
uptime
```

| Command | Purpose |
|---|---|
| `top` | Inspect processes and system resource utilization |
| `uptime` | Inspect uptime and system load averages |

The baseline inspection incorporated:

- CPU idle percentage.
- Available memory.
- Swap utilization.
- System load averages.
- Running and sleeping process states.
- Processes consuming CPU or memory resources.

Linux load averages include runnable tasks and tasks in
uninterruptible sleep.

Load average is therefore distinct from CPU utilization.

Swap utilization was inspected as part of the baseline rather
than treated as independent proof of active memory pressure.

The resulting baseline provides a reference for subsequent
system performance investigations.

## Deployment Verification Summary

| Verification Area | Documented Outcome |
|---|---|
| Ubuntu Server installation | Successful |
| Virtual machine startup | Successful |
| Multi-vCPU boot failure | Resolved |
| Guest CPU availability | `nproc` returned `2` |
| Memory allocation | 3 GB RAM |
| Extension Pack mismatch | Corrected |
| Virtual disk recognition | Verified |
| LVM configuration | Inspected |
| Root filesystem availability | Verified |
| Initial network configuration issue | Resolved |
| Network interface recognition | Verified |
| DHCP address assignment | Successful |
| Default gateway configuration | Verified |
| Gateway connectivity | Successful |
| External IPv4 connectivity | Successful to tested destination |
| DNS resolution | Successful |
| HTTPS access | Successful |
| Network configuration persistence | Verified following reboot |
| System resource baseline | Established |

These outcomes represent the documented deployment configuration
and observed verification results.

## Evidence-Based Troubleshooting

The deployment emphasizes correlating configuration information,
operational state, and functional verification.

Important technical distinctions include:

- Configured virtual hardware does not independently establish
  successful guest operation.
- A successful installation workaround does not independently
  establish the original root cause.
- Total virtual disk capacity is distinct from allocated
  filesystem capacity.
- Unallocated LVM capacity is distinct from available space
  within a mounted filesystem.
- An administratively enabled network interface does not
  independently establish successful network connectivity.
- An assigned IPv4 address and configured default route do not
  independently establish external reachability.
- Successful ICMP reachability does not independently establish
  application availability.
- Successful DNS resolution does not independently establish
  successful HTTPS communication.
- Immediate network functionality does not establish configuration
  persistence following reboot.
- Restored VirtualBox functionality does not establish that all
  host security capabilities and dependent workloads remain
  unaffected.

These distinctions support accurate fault isolation, root cause
assessment, and evidence-based verification.

## Supplementary Security Considerations

### Confidentiality

Virtualization logs, operating system configuration, and network
diagnostics can contain environment-specific information.

The documentation includes only the configuration details necessary
to explain the lab activities.

Credentials, private keys, and unnecessary host identifiers are
not included.

The documented IPv4 addresses belong to private address space
within the local virtualized environment.

### Integrity

An offline operating system installation does not establish that
all available security updates have been applied.

Package availability and update status should be evaluated after
network connectivity has been established.

Installation media and software packages should be obtained from
trusted sources, with authenticity and integrity verified where
appropriate.

Host virtualization configuration changes can also affect
operating system security capabilities.

Changes involving the Microsoft hypervisor or VBS should be
evaluated against applicable security requirements.

The final state of every affected host security capability was
not independently verified.

### Availability

The multi-vCPU boot failure and observed WSL2 functionality impact
demonstrate that host virtualization configuration changes can
affect multiple dependent workloads.

Similar changes outside a controlled lab should incorporate:

- Dependency identification.
- Operational impact assessment.
- Change authorization.
- Recovery and rollback planning.
- Post-change functional verification.

Persistent network configuration and reboot verification also
support reliable server availability.

### Network Exposure

VirtualBox NAT generally limits unsolicited inbound connectivity
unless additional access mechanisms are configured.

NAT is not treated as a substitute for:

- Host-based firewall configuration.
- Secure service configuration.
- Appropriate authentication.
- Access-control policies.

These security considerations represent supplementary technical
guidance rather than additional controls verified during the
deployment exercise.

## Technical Skills Demonstrated

### Server Deployment

- Ubuntu Server installation
- Oracle VirtualBox administration
- Virtual machine resource configuration
- Operating system installation troubleshooting
- Deployment dependency isolation
- Virtualization component compatibility management

### Virtualization Troubleshooting

- Multi-vCPU boot troubleshooting
- VirtualBox log inspection
- Host virtualization dependency identification
- Hypervisor compatibility assessment
- Guest-side CPU verification
- Operational impact assessment

### Storage Administration

- Linux block device inspection
- Partition and filesystem inspection
- LVM storage architecture analysis
- Physical volume inspection
- Volume group capacity analysis
- Logical volume allocation verification
- Filesystem capacity inspection

### Network Administration

- Linux network interface inspection
- VirtualBox NAT configuration
- DHCP address verification
- Persistent Netplan configuration
- IPv4 routing verification
- Gateway connectivity testing
- External IPv4 connectivity testing
- DNS resolver inspection
- Application-layer connectivity verification
- Network configuration persistence verification

### System Administration & Troubleshooting

- Linux system identification
- CPU and memory resource inspection
- Process and system activity inspection
- System performance baseline establishment
- Structured troubleshooting
- Configuration remediation
- Post-resolution verification
- Technical documentation

## Professional Relevance

This deployment demonstrates practical skills relevant to:

- Linux Support Technician
- Linux Support Engineer
- Technical Support Engineer
- Network Operations Center (NOC) Technician
- IT Infrastructure Support
- Junior Linux System Administrator

The exercise emphasizes server deployment, infrastructure
configuration, troubleshooting, system verification, and
operational readiness.

## Documentation & Evidence

This document is based on the original written Homelab 1
implementation and troubleshooting records.

Relevant sections of the primary lab document include:

- Sections 1–9.
- Sections 55.1–55.3.
- Section 56.

Configuration tables, commands, and verification results reflect
the documented lab activities.

The Mermaid diagrams and Netplan YAML are reconstructed technical
representations rather than captured screenshots or verbatim
configuration exports.

Dedicated screenshots and raw terminal-output captures are not
available for this deployment exercise.

Verification statements therefore reflect the original written
lab results rather than independently reproduced command output.

Supplementary technical and security considerations are
distinguished from activities performed during the guided lab.

## Lab Scope & Limitations

This deployment was completed within a controlled local
virtualization environment.

The exercise represents guided technical implementation and
troubleshooting rather than professional production experience
or an independently completed incident investigation.

The original lab records contain inconsistent Ubuntu point
releases. Ubuntu Server 24.04 LTS is used throughout this
documentation.

The exact underlying cause of the initial installation failure
was not conclusively established.

The successful multi-vCPU recovery supports the documented
host-side root cause assessment, but the exact internal failure
mechanism and post-remediation execution backend were not
independently verified.

The Extension Pack mismatch is documented separately from
the multi-vCPU boot failure.

Storage expansion, comprehensive security hardening, and
production-grade availability testing are not claimed as
part of this deployment exercise.

Successful verification establishes the observed functionality
of the documented configuration rather than comprehensive
validation of system security, performance, or reliability.

## Final Status

Ubuntu-Server01 was successfully deployed and established as
a functional Linux server administration environment.

The final configuration incorporates:

- Ubuntu Server 24.04 LTS.
- Two virtual CPUs.
- 3 GB RAM.
- A 30 GB virtual disk.
- LVM-based storage.
- VirtualBox NAT networking.
- Persistent DHCP configuration.
- Verified network and application connectivity.
- An established system resource baseline.

The completed deployment provides the foundation for subsequent
Linux system administration, storage management, remote
administration, service management, log analysis, scheduled
task administration, and structured troubleshooting exercises.

---

## Related Documentation

- [Virtualization Troubleshooting & Host Compatibility](virtualization-troubleshooting.md)
