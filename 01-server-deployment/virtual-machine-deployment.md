
# Ubuntu Server Virtual Machine Deployment

## Overview

A hands-on Ubuntu Server deployment using Oracle VirtualBox as the foundation for a Linux system administration and troubleshooting homelab.

The deployment includes virtual machine configuration, operating system installation, LVM storage inspection, persistent network configuration, system resource verification, and host-side virtualization troubleshooting.

Installation difficulties were addressed through an offline installation approach. A separate multi-vCPU boot failure was investigated and resolved through changes to the Windows virtualization environment.

The resulting server provides the foundation for subsequent Linux administration, remote administration, service management, log analysis, and structured troubleshooting exercises.

## Deployment Objectives

- Deploy Ubuntu Server in Oracle VirtualBox.
- Establish a command-line Linux administration environment.
- Configure virtual hardware and storage resources.
- Investigate operating system installation failures.
- Troubleshoot host-side virtualization problems.
- Establish persistent IPv4 network connectivity.
- Verify routing, DNS resolution, and application connectivity.
- Inspect system resources and establish an operational baseline.
- Apply structured troubleshooting and post-resolution verification.

## 1. Lab Environment

### Host and Virtualization Platform

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 |
| Virtualization platform | Oracle VirtualBox 7.2.14 |
| Remote administration client | Windows PowerShell |
| Environment type | Local virtualized homelab |
| Exercise classification | Foundational guided implementation and troubleshooting |
| Lab period | August–September 2026 |

### Virtual Machine Configuration

| Component | Configuration |
|---|---|
| Virtual machine name | Ubuntu-Server01 |
| Linux hostname | `ubuntu-server01` |
| Guest operating system | Ubuntu Server 24.04 LTS |
| Initial functional CPU allocation | 1 vCPU |
| Final CPU allocation | 2 vCPUs |
| Memory allocation | 3 GB RAM |
| Virtual disk capacity | 30 GB |
| Storage management | LVM |
| Network adapter mode | NAT |
| Network interface | `enp0s3` |
| IPv4 configuration | DHCP |
| Observed IPv4 address | `10.0.2.15/24` |
| Default gateway | `10.0.2.2` |

The virtual machine initially operated successfully with one virtual CPU. Two-vCPU operation was restored after investigating and addressing a host-side virtualization issue.

Ubuntu Server 24.04 LTS is used throughout this documentation because the original lab records contain inconsistent point-release references.

### Technologies & Tools

| Technology | Application |
|---|---|
| Oracle VirtualBox | Virtual machine deployment and management |
| Ubuntu Server | Linux server administration |
| Windows PowerShell | Remote SSH administration |
| LVM | Logical storage allocation and inspection |
| VirtualBox NAT | Guest network connectivity |
| DHCP | Dynamic IPv4 configuration |
| Netplan | Persistent network configuration |
| systemd-resolved | DNS resolver inspection |
| ICMP | Network reachability testing |
| Linux CLI utilities | Configuration, diagnostics, and verification |

## 2. Virtual Machine Architecture

```mermaid
flowchart TD
    A["Windows 10 Host"]
    B["Oracle VirtualBox 7.2.14"]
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

The architecture represents the final documented virtual machine configuration following deployment and virtualization troubleshooting.

## 3. Ubuntu Server Installation

### Operating System Selection

Ubuntu Server was selected to simulate a server environment administered primarily through the Linux command line.

The environment supports practical exercises involving:

- System and network administration.
- User, group, and permission management.
- Storage and filesystem inspection.
- Process and service administration.
- SSH remote administration.
- System and application log analysis.
- Scheduled task administration.

### Virtual Machine Preparation

A dedicated virtual machine named `Ubuntu-Server01` was created in Oracle VirtualBox.

The virtual machine was configured with a 30 GB virtual disk and a NAT network adapter.

NAT allows the guest to access external network resources through the host without requiring a directly bridged connection to the physical network.

Ubuntu Server was installed using LVM for its storage configuration.

## 4. Installation Troubleshooting

### Initial Symptoms

During the original installation attempts, the Ubuntu installer repeatedly became stuck while loading components and reading package information.

Additional difficulties occurred while attempting to access the Ubuntu package mirror.

Networking appeared partially functional, but the installation process remained unreliable.

### Investigation

Repeated attempts using the same installation approach did not produce a functional operating system deployment.

The troubleshooting approach was changed to reduce dependency on external package repository access during installation.

### Corrective Action

The documented recovery procedure consisted of:

1. Identifying the repeated installation failures.
2. Investigating package mirror and network-related symptoms.
3. Temporarily disconnecting the VirtualBox virtual network cable.
4. Completing the Ubuntu Server installation offline.
5. Reconnecting the virtual network cable.
6. Configuring networking within the installed operating system.
7. Verifying network connectivity and configuration persistence.

### Documented Result

The offline installation approach allowed the base operating system installation to complete successfully.

Persistent network connectivity was subsequently established from within Ubuntu Server.

The successful workaround demonstrated that external package mirror access was not required to complete the selected base installation.

The exact underlying cause of the original installation failure was not conclusively established. Package mirror difficulties are therefore documented as observed symptoms rather than a confirmed root cause.

### Troubleshooting Principle

When a deployment repeatedly fails, investigate its dependencies and determine whether an alternative installation path can isolate or bypass the failing component.

A successful workaround restores functionality but does not necessarily establish the precise cause of the original failure.

## 5. Virtualization Compatibility & Recovery

### Multi-vCPU Boot Failure

Ubuntu Server operated successfully with one virtual CPU but experienced boot failures or unreliable startup when configured with two virtual CPUs.

| CPU Configuration | Observed Behavior |
|---|---|
| 1 vCPU | Successful startup |
| 2 vCPUs | Boot failure or unreliable startup |

The functional single-vCPU configuration provided a baseline for investigating the configuration-dependent failure.

### Host Virtualization Investigation

The investigation included:

- VirtualBox environment and log inspection.
- Comparison of single-vCPU and multi-vCPU behavior.
- Windows hypervisor configuration inspection.
- Investigation of virtualization-based security (VBS).
- Investigation of VirtualBox Native Execution Manager (NEM).
- Identification of WSL2 virtualization dependencies.

The original lab investigation attributed the failure to interference involving the Microsoft hypervisor/VBS environment and VirtualBox's virtualization execution path on the tested host.

The presence of a Microsoft hypervisor or NEM execution path does not independently establish a virtualization failure.

### Corrective Action

The relevant Windows hypervisor configuration was changed, and the Windows host was rebooted.

The virtual machine was subsequently restored to its intended two-vCPU configuration.

The exact Windows commands and complete before-and-after host configuration are not retained in the original documentation.

### Verification

Ubuntu Server successfully completed startup.

Guest CPU availability was verified using:

```bash
nproc
```

Documented result:

```text
2
```

The result established that two processing units were available to the calling process, consistent with the restored virtual CPU allocation.

Successful startup and guest-side CPU verification established functional recovery of the intended configuration.

The exact post-remediation VirtualBox execution backend was not independently verified through retained diagnostic logs.

### Host Functionality Tradeoff

Changing the Windows hypervisor configuration affected WSL2 functionality.

VirtualBox was prioritized for the current Linux homelab environment.

This demonstrated that host virtualization changes can affect multiple applications and operating system capabilities that depend on shared virtualization infrastructure.

The observed recovery applies to the tested host configuration. It does not establish universal incompatibility between VirtualBox, Hyper-V, or VBS.

### Extension Pack Compatibility

A separate version mismatch was identified between Oracle VirtualBox and its installed Extension Pack.

The mismatched Extension Pack was removed and replaced with a version matching the installed VirtualBox release.

The Extension Pack mismatch was not independently established as the cause of the multi-vCPU boot failure.

### Virtualization Troubleshooting Workflow

```mermaid
flowchart TD
    A["Multi-vCPU Boot Failure"]
    B["Establish Working Single-vCPU Baseline"]
    C["Inspect VirtualBox Logs and Host Configuration"]
    D["Investigate Hypervisor and VBS Dependencies"]
    E["Modify Relevant Host Configuration"]
    F["Reboot Windows Host"]
    G["Restore Two-vCPU Configuration"]
    H["Verify Successful Ubuntu Startup"]
    I["Verify CPU Availability with nproc"]
    J["Document WSL2 Functionality Impact"]

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J
```

Detailed investigation, technical explanations, and host compatibility considerations are available in [Virtualization Troubleshooting](virtualization-troubleshooting.md).

## 6. Storage Configuration

### Logical Volume Manager

Ubuntu Server was installed using Logical Volume Manager (LVM).

LVM separates storage allocation into physical volumes, volume groups, and logical volumes.

The resulting configuration demonstrated that total virtual disk capacity does not necessarily equal the capacity allocated to the root filesystem.

### Documented Storage Layout

| Storage Component | Approximate Capacity |
|---|---|
| Virtual disk | 30 GB |
| LVM partition (`/dev/sda3`) | 28 GB |
| Volume group (`ubuntu-vg`) | 28 GB |
| Logical volume (`ubuntu-lv`) | 14 GB |
| Unallocated volume group capacity | 14 GB |
| Root filesystem mount point | `/` |

The capacity values are approximate measurements retained in the original lab documentation rather than exact values reconstructed from raw command output.

### LVM Storage Architecture

```mermaid
flowchart TD
    A["Virtual Disk - 30 GB"]
    B["/dev/sda3 - Approx. 28 GB"]
    C["LVM Physical Volume"]
    D["ubuntu-vg - Approx. 28 GB"]
    E["ubuntu-lv - Approx. 14 GB"]
    F["Unallocated VG Capacity - Approx. 14 GB"]
    G["Root Filesystem /"]

    A --> B --> C --> D
    D --> E --> G
    D --> F
```

The diagram represents the documented LVM allocation rather than a complete disk partition inventory.

Unallocated volume group capacity is distinct from available space within an existing filesystem.

Additional capacity could be assigned to a logical volume and its filesystem using an appropriate expansion procedure. No storage expansion is claimed as part of this deployment exercise.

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
| `lsblk` | Inspect block devices, partitions, and mount points |
| `df -h` | Inspect mounted filesystem capacity and utilization |
| `sudo pvs` | Inspect LVM physical volumes |
| `sudo vgs` | Inspect volume groups and unallocated capacity |
| `sudo lvs` | Inspect logical volumes and allocated capacity |

These commands established visibility into the virtual disk, partition structure, LVM allocation, and mounted filesystem utilization.

Additional storage concepts and administration procedures are documented in [Storage and Filesystem Management](../02-system-administration/storage-and-filesystem-management.md).

## 7. Network Architecture

The virtual machine uses VirtualBox NAT networking.

```mermaid
flowchart TD
    A["Ubuntu-Server01"]
    B["enp0s3 - 10.0.2.15/24"]
    C["VirtualBox NAT Gateway - 10.0.2.2"]
    D["Windows Host / Physical Network"]
    E["External Network / Internet"]

    A --> B --> C --> D --> E
```

### Documented IPv4 Configuration

| Component | Configuration |
|---|---|
| Network interface | `enp0s3` |
| Address assignment | DHCP |
| Observed IPv4 address | `10.0.2.15` |
| Prefix length | `/24` |
| Local subnet | `10.0.2.0/24` |
| Default gateway | `10.0.2.2` |
| Network configuration | Netplan |

The observed IPv4 address was obtained through DHCP rather than a manually configured static address.

The environment later supported remote SSH administration through VirtualBox NAT port forwarding.

## 8. Initial Network Configuration & Recovery

### Initial Symptoms

Following the offline installation, the server did not have functional network connectivity.

The documented findings included:

- Network interface `enp0s3` initially down.
- Missing IPv4 address assignment.
- Empty `/etc/netplan/` directory.
- Missing expected persistent network configuration.

### Interface Inspection

The following commands were used:

```bash
ip link
ip addr
```

| Command | Purpose |
|---|---|
| `ip link` | Inspect network interfaces and link state |
| `ip addr` | Inspect interface address configuration |

The interface was manually activated during the recovery procedure.

Administrative activation alone does not establish carrier availability, successful address assignment, routing, or external connectivity.

These components require separate verification.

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

The YAML is a representative reconstruction rather than a verbatim export of the original configuration file.

The source establishes that the Netplan configuration was generated and applied.

The corresponding standard commands are:

```bash
sudo netplan generate
sudo netplan apply
```

| Command | Purpose |
|---|---|
| `sudo netplan generate` | Generate backend network configuration |
| `sudo netplan apply` | Apply the network configuration |

The interface subsequently received the documented IPv4 address and prefix.

### Persistence Verification

The network configuration survived a system reboot.

This established that the DHCP configuration was persistent rather than dependent solely on temporary runtime interface settings.

The original source does not establish that every individual network connectivity test was repeated after reboot.

## 9. Network Connectivity Verification

Connectivity was verified in stages to isolate potential failures at different points in the network path.

### Step 1 — Verify IPv4 Addressing

```bash
ip addr
```

Documented result:

- Interface: `enp0s3`
- IPv4 address: `10.0.2.15/24`

### Step 2 — Verify Routing

```bash
ip route
```

The documented routing table included:

```text
default via 10.0.2.2
```

This established the presence of a default route through the VirtualBox NAT gateway.

### Step 3 — Verify Gateway Reachability

```bash
ping -c 4 10.0.2.2
```

Successful responses confirmed ICMP communication with the VirtualBox NAT gateway.

### Step 4 — Verify External IPv4 Reachability

```bash
ping -c 4 8.8.8.8
```

Successful responses established external IPv4 ICMP reachability to the tested destination without relying on hostname resolution.

This test does not independently establish that every external service or destination is reachable.

### Step 5 — Verify DNS Configuration and Resolution

```bash
resolvectl status
resolvectl query google.com
```

The DNS resolver configuration was inspected, and hostname resolution was successfully verified.

A separate hostname connectivity test was also reported as successful in the original documentation.

The exact command and complete output for that additional hostname test are not retained.

### Step 6 — Verify Application Connectivity

The original lab documentation reports successful HTTPS access following network configuration.

The exact command, destination, HTTP response status, and TLS verification details are not retained.

HTTPS connectivity is therefore recorded as a reported successful result rather than a reconstructed command transcript.

### Network Verification Workflow

```mermaid
flowchart TD
    A["Inspect Interface"]
    B["Verify IPv4 Address"]
    C["Verify Default Route"]
    D["Test Gateway Reachability"]
    E["Test External IPv4 Reachability"]
    F["Inspect DNS and Resolve Hostname"]
    G["Verify Application Connectivity"]
    H["Verify Configuration Persistence"]

    A --> B --> C --> D --> E --> F --> G --> H
```

Each stage establishes a different aspect of network functionality.

Successful gateway reachability does not independently establish external connectivity. Successful ICMP reachability does not establish application availability, and successful DNS resolution does not establish HTTPS functionality.

Detailed network configuration and diagnostic procedures are available in [Network Configuration](network-configuration.md).

## 10. Post-Installation System Baseline

A functional system baseline was established following deployment and network configuration.

### System Identification

```bash
hostnamectl
```

Used to inspect the hostname, operating system, kernel, architecture, and virtualization environment.

The documented hostname was:

```text
ubuntu-server01
```

### CPU Verification

```bash
lscpu
nproc
```

Used to inspect CPU architecture and processing units available within the guest operating system.

The final documented virtual CPU allocation was two vCPUs.

### Memory Inspection

```bash
free -h
```

Used to inspect memory and swap utilization.

Particular attention was given to available memory rather than interpreting only the free-memory column.

### Storage Inspection

```bash
lsblk
df -h
sudo pvs
sudo vgs
sudo lvs
```

Used to inspect block devices, mounted filesystems, and LVM allocation.

### Performance Inspection

```bash
top
uptime
```

The original lab established a performance baseline through inspection of:

- CPU idle percentage.
- System load averages.
- Available memory.
- Swap utilization.
- Running and sleeping process states.
- Processes consuming CPU or memory.

The baseline provides a reference for subsequent performance and resource troubleshooting.

No formal performance benchmark, stress test, or continuous monitoring deployment is claimed.

Detailed resource interpretation is available in [System Baseline](system-baseline.md).

## 11. Foundational Troubleshooting Outcomes

The deployment incorporated three foundational troubleshooting incidents documented in the Primary Lab Document.

| Incident | Observed Problem | Documented Outcome |
|---|---|---|
| 55.1 | Ubuntu installer and package mirror difficulties | Offline installation completed |
| 55.2 | Missing persistent network configuration | DHCP configured through Netplan and verified after reboot |
| 55.3 | VirtualBox multi-vCPU boot failure | Two-vCPU operation restored and verified |

These incidents belong to the foundational guided implementation work.

They are separate from the six guided practice scenarios and the six independently completed troubleshooting tickets documented elsewhere in the repository.

### Verification Summary

| Verification Area | Documented Result |
|---|---|
| Ubuntu Server installation | Completed successfully |
| Virtual machine startup | Successful |
| Final CPU allocation | 2 vCPUs |
| Guest CPU availability | `nproc` returned `2` |
| Memory allocation | 3 GB RAM |
| Virtual disk | 30 GB |
| LVM configuration | Inspected |
| IPv4 address assignment | `10.0.2.15/24` |
| Default route | Present through `10.0.2.2` |
| Gateway ICMP reachability | Successful |
| External IPv4 ICMP reachability | Successful to tested destination |
| DNS resolution | Successful |
| HTTPS connectivity | Reported successful |
| Network configuration persistence | Verified after reboot |
| Extension Pack compatibility | Version mismatch corrected |
| WSL2 functionality | Affected by host configuration changes |

## 12. Supplementary Security & Operational Considerations

The following considerations represent recommended practices rather than additional security controls verified during this deployment.

### Confidentiality

- Protect credentials, private keys, and authentication material.
- Review virtualization logs and configuration exports before publication.
- Avoid exposing unnecessary host identifiers and sensitive network information.

The documented guest IPv4 address and NAT gateway belong to private address space.

### Integrity

- Obtain installation media and software packages from trusted sources.
- Verify software authenticity and integrity where appropriate.
- Review package and security update status after offline installation.
- Validate configuration changes before applying them.
- Distinguish reconstructed configuration examples from original captured evidence.

An offline installation does not establish that all available security updates have been applied.

### Availability

- Identify dependencies before modifying host virtualization settings.
- Consider the impact on WSL2 and other virtualization-dependent workloads.
- Maintain appropriate recovery and rollback procedures.
- Verify functionality following configuration changes and reboots.

Changes involving the Microsoft hypervisor or VBS can affect host security capabilities and dependent workloads.

The final state of every affected Windows security capability was not independently verified.

### Network Exposure

VirtualBox NAT generally limits unsolicited inbound connectivity unless additional access mechanisms are configured.

NAT is not a substitute for host-based firewall configuration, secure service configuration, authentication, or access-control policies.

## 13. Technical Skills Demonstrated

| Technical Area | Demonstrated Skills |
|---|---|
| Server deployment | Ubuntu Server installation, virtual hardware configuration, offline deployment |
| Virtualization | VirtualBox administration, boot troubleshooting, component compatibility investigation |
| Storage | Block device inspection, LVM architecture, filesystem capacity verification |
| Networking | Interface inspection, DHCP, Netplan, IPv4 routing, connectivity verification |
| DNS | Resolver configuration inspection and hostname resolution |
| System administration | System identification, CPU and memory inspection, performance baseline |
| Troubleshooting | Dependency isolation, targeted remediation, functional verification |
| Documentation | Configuration records, technical diagrams, troubleshooting outcomes |

These competencies are relevant to entry-level Linux support, technical support, NOC, IT infrastructure support, and junior system administration roles.

## 14. Documentation & Evidence

This document is based on the original written Homelab 1 implementation and troubleshooting records.

### Primary Source

`Lab-1 Primary Lab Document.docx`

Relevant sections:

- Sections 1–2: Lab overview and environment.
- Section 3: Ubuntu Server deployment.
- Section 4: Installation and networking issue.
- Sections 5–7: Network configuration, connectivity, and DNS verification.
- Section 8: System baseline.
- Section 9: Major virtualization troubleshooting incident.
- Sections 55.1–55.3: Foundational troubleshooting incidents.
- Section 56: Final lab environment.

### Evidence Classification

| Content Type | Evidence Basis |
|---|---|
| Configuration values | Original written lab records |
| Documented commands | Commands retained in the original source |
| Verification results | Original written observations |
| Mermaid diagrams | Reconstructed technical representations |
| Netplan YAML | Representative configuration reconstruction |
| Standard Netplan commands | Representative syntax for documented operations |
| Security considerations | Supplementary technical guidance |

Dedicated screenshots and complete raw terminal-output captures are not available for this deployment exercise.

Verification statements reflect the original written lab results rather than independently reproduced command output.

### Scope & Limitations

- The deployment represents foundational guided technical implementation in a controlled local homelab.
- The exact root cause of the original installation failure was not conclusively established.
- The exact post-remediation VirtualBox execution backend was not independently verified.
- The Extension Pack mismatch is documented separately from the multi-vCPU boot failure.
- The complete Windows hypervisor configuration and exact corrective commands are not retained.
- The exact HTTPS test details are not retained.
- Storage expansion, comprehensive security hardening, formal performance benchmarking, and production-grade availability testing are not claimed.

## 15. Final Status

Ubuntu-Server01 was successfully deployed as a functional Linux server administration environment with two virtual CPUs, 3 GB RAM, a 30 GB virtual disk, LVM-based storage, and persistent DHCP networking.

The deployment established the operational foundation for subsequent Linux system administration, remote SSH administration, process and service management, log analysis, scheduled task administration, and troubleshooting exercises.

---

## Related Documentation

- [Server Deployment Overview](README.md)
- [Virtualization Troubleshooting](virtualization-troubleshooting.md)
- [Network Configuration](network-configuration.md)
- [System Baseline](system-baseline.md)
- [Storage and Filesystem Management](../02-system-administration/storage-and-filesystem-management.md)
- [System Administration](../02-system-administration/README.md)
- [SSH Configuration and Troubleshooting](../03-remote-administration/ssh-configuration-and-troubleshooting.md)
- [Troubleshooting Overview](../04-troubleshooting/README.md)
- [Main Repository README](../README.md)
