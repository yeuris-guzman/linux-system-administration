# Server Deployment & Configuration

## Overview

This section documents the deployment, configuration, troubleshooting, and baseline verification of an Ubuntu Server virtual machine running in Oracle VirtualBox.

The deployment establishes the foundational Linux environment used throughout the Ubuntu Server & Remote Administration homelab.

The work includes virtual machine provisioning, operating system installation, host virtualization troubleshooting, persistent network configuration, connectivity verification, and system resource inspection.

The resulting environment supports subsequent system administration, remote administration, guided troubleshooting practice, and six independently completed troubleshooting tickets.

## Objectives

- Deploy and configure an Ubuntu Server virtual machine.
- Configure virtual CPU, memory, storage, and networking resources.
- Investigate installation and virtual machine boot failures.
- Troubleshoot host virtualization compatibility issues.
- Restore network interface and IPv4 configuration.
- Establish external network connectivity and name resolution.
- Verify persistent network configuration following reboot.
- Inspect system resources, filesystems, and LVM allocation.
- Establish a functional Linux administration environment.
- Document technical findings, corrective actions, and verification results.

---

## 1. Lab Environment

### Host System

| Component | Configuration |
|---|---|
| Operating system | Windows 10 Pro |
| Virtualization platform | Oracle VirtualBox 7.2.14 |
| Host administration interface | Windows PowerShell |
| Guest administration | VirtualBox console and subsequent SSH access |

### Virtual Machine Configuration

| Component | Configuration |
|---|---|
| Virtual machine name | Ubuntu-Server01 |
| Guest hostname | `ubuntu-server01` |
| Operating system | Ubuntu Server 24.04 LTS |
| Initial virtual CPU allocation | 1 vCPU |
| Final virtual CPU allocation | 2 vCPUs |
| Allocated memory | 3 GB |
| Virtual disk capacity | 30 GB |
| Storage management | LVM |
| Network mode | NAT |
| IPv4 configuration | DHCP |
| Network interface | `enp0s3` |

The initial and final virtual CPU allocations reflect the virtualization troubleshooting performed during deployment.

The configured memory allocation is distinct from the memory available to guest applications.

The virtual disk capacity represents the configured virtual storage capacity rather than the actual storage consumed on the Windows host.

---

## 2. Infrastructure Architecture

```mermaid
flowchart TD
    A["Windows 10 Pro Host"]
    B["Oracle VirtualBox 7.2.14"]
    C["Ubuntu-Server01"]
    D["2 vCPUs"]
    E["3 GB Allocated Memory"]
    F["30 GB Virtual Disk"]
    G["LVM and Root Filesystem"]
    H["Virtual Network Adapter"]
    I["VirtualBox NAT"]
    J["Host Network Connectivity"]
    K["External Network"]

    A --> B
    B --> C
    C --> D
    C --> E
    C --> F
    F --> G
    C --> H
    H --> I
    I --> J
    J --> K
```

The architecture illustrates the relationship between the physical host, virtualization platform, guest operating system, allocated resources, storage configuration, and network connectivity.

It represents the controlled homelab environment rather than a production infrastructure deployment.

---

## 3. Technical Documentation

This section contains four technical documents covering the deployment lifecycle.

| Document | Primary Focus |
|---|---|
| [Virtual Machine Deployment](virtual-machine-deployment.md) | VM provisioning and Ubuntu Server installation |
| [Virtualization Troubleshooting](virtualization-troubleshooting.md) | Boot failures and host virtualization investigation |
| [Network Configuration](network-configuration.md) | Interface configuration, DHCP, routing, DNS, and connectivity |
| [System Baseline](system-baseline.md) | CPU, memory, storage, filesystem, and system-state inspection |

### 3.1 Virtual Machine Deployment

Documents the initial provisioning and installation of Ubuntu Server within Oracle VirtualBox.

Technical activities include:

- Virtual machine creation.
- Virtual CPU and memory allocation.
- Virtual disk configuration.
- Ubuntu Server installation.
- Installation troubleshooting.
- Offline installation workaround.
- Initial guest configuration.
- Post-installation resource verification.

The offline installation workaround enabled installation to proceed without establishing the definitive underlying cause of the original installation difficulty.

[View Virtual Machine Deployment](virtual-machine-deployment.md)

### 3.2 Virtualization Troubleshooting

Documents the investigation of virtual machine boot problems encountered when increasing the CPU allocation from one to two vCPUs.

Technical activities include:

- Comparing single-vCPU and multi-vCPU behavior.
- Reviewing VirtualBox diagnostic logs.
- Investigating the Microsoft hypervisor environment.
- Evaluating virtualization-based security and WSL2 dependencies.
- Correcting a separate VirtualBox Extension Pack version mismatch.
- Adjusting the Windows host virtualization configuration.
- Rebooting the host.
- Restoring successful multi-vCPU operation.
- Verifying the available guest processing resources.

The documented recovery established successful operation with two vCPUs.

The host virtualization changes also affected WSL2 functionality, demonstrating an operational tradeoff between virtualization requirements.

The investigation does not establish a universal incompatibility between VirtualBox and Microsoft virtualization technologies.

The exact post-recovery virtualization backend was not independently established.

[View Virtualization Troubleshooting](virtualization-troubleshooting.md)

### 3.3 Network Configuration

Documents restoration of network connectivity following the initial Ubuntu Server installation.

Technical activities include:

- Network interface identification and inspection.
- Interface state investigation.
- Virtual network adapter and cable connection inspection.
- IPv4 address verification.
- DHCP configuration.
- Persistent network configuration using Netplan.
- Routing table inspection.
- Gateway and external IPv4 connectivity testing.
- Resolver configuration and name-resolution verification.
- HTTPS connectivity verification.
- Network configuration persistence testing.

The documented recovery established functional network connectivity and verified persistence following reboot.

[View Network Configuration](network-configuration.md)

### 3.4 System Baseline

Documents inspection of the deployed server's resources and operating state.

Technical activities include:

- Hostname and system identification.
- CPU architecture and processing resource inspection.
- Memory and swap inspection.
- Block device identification.
- Mounted filesystem capacity inspection.
- LVM physical volume, volume group, and logical volume inspection.
- System load and process inspection.

The baseline establishes an initial understanding of the server's allocated resources and observed operating state.

It does not represent a formal performance benchmark, stress test, or continuous monitoring deployment.

[View System Baseline](system-baseline.md)

---

## 4. Network Architecture & Configuration

### Observed Network Configuration

| Component | Configuration |
|---|---|
| Virtual network mode | NAT |
| Guest interface | `enp0s3` |
| IPv4 assignment | DHCP |
| Observed guest IPv4 address | `10.0.2.15/24` |
| Observed subnet | `10.0.2.0/24` |
| Virtual NAT gateway | `10.0.2.2` |
| Persistent configuration | Netplan |
| Resolver inspection | `resolvectl` |

The IPv4 address represents the observed DHCP assignment within the lab environment.

It is not presented as a permanently reserved or statically configured address.

### Network Connectivity Path

```mermaid
flowchart TD
    A["Ubuntu Server"]
    B["enp0s3 - DHCP 10.0.2.15/24"]
    C["VirtualBox NAT - Gateway 10.0.2.2"]
    D["Windows Host Network Connectivity"]
    E["External Network"]

    A --> B
    B --> C
    C --> D
    D --> E
```

VirtualBox NAT provides the guest's external connectivity path through the host networking environment.

NAT should not be treated as a substitute for appropriate host and guest security controls.

### Network Configuration Recovery

Following the offline installation, the server lacked the expected network connectivity and persistent Netplan configuration.

The investigation addressed the virtual network connection, interface state, IPv4 configuration, and persistent DHCP settings.

Representative Netplan configuration operations include:

```bash
sudo netplan generate
sudo netplan apply
```

These commands illustrate the configuration generation and application stages.

The detailed network configuration document distinguishes reconstructed command examples from retained execution history.

### Connectivity Verification

| Verification Layer | Documented Result |
|---|---|
| Interface identification | Verified |
| IPv4 address assignment | Established |
| Default routing | Established |
| Gateway reachability | Verified |
| External IPv4 reachability | Verified |
| Resolver configuration | Inspected |
| Name resolution | Verified |
| HTTPS connectivity | Recorded as successful |
| Network configuration persistence | Verified following reboot |

Administrative interface activation alone does not establish working network connectivity.

Similarly, successful ICMP testing does not establish the availability of every application or transport protocol.

The exact HTTPS command, destination, response status, and TLS details were not retained in the deployment documentation.

A complete command-by-command repetition of every connectivity test following reboot was not documented.

---

## 5. Storage Architecture

The Ubuntu Server installation used an LVM-based storage configuration.

### Observed Storage Allocation

| Component | Identifier | Approximate Allocation |
|---|---|---|
| Virtual disk | `/dev/sda` | 30 GB |
| LVM physical volume partition | `/dev/sda3` | 28 GB |
| Volume group | `ubuntu-vg` | 28 GB |
| Logical volume | `ubuntu-lv` | 14 GB |
| Unallocated volume group capacity | `ubuntu-vg` | 14 GB |
| Mounted root filesystem | `/` | Inspected |

The values preserve the approximate capacity notation used in the original lab documentation.

They are not presented as exact byte measurements.

### LVM Storage Relationship

```mermaid
flowchart TD
    A["Virtual Disk /dev/sda"]
    B["Partition /dev/sda3"]
    C["LVM Physical Volume"]
    D["Volume Group ubuntu-vg"]
    E["Logical Volume ubuntu-lv"]
    F["Root Filesystem /"]
    G["Unallocated Volume Group Extents"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    D --> G
```

The architecture illustrates the relationship between the virtual disk, LVM physical volume, volume group, logical volume, and mounted root filesystem.

### Storage Inspection

The foundational storage investigation included:

```bash
lsblk
df -h
sudo pvs
sudo vgs
sudo lvs
```

These commands inspect different layers of the storage configuration.

| Storage Layer | Purpose |
|---|---|
| Block devices | Identify disks and partitions |
| Mounted filesystems | Inspect filesystem capacity |
| Physical volumes | Inspect storage assigned to LVM |
| Volume groups | Inspect aggregated LVM capacity |
| Logical volumes | Inspect allocated logical storage |

Unallocated volume group capacity is not equivalent to available space within the mounted root filesystem.

The foundational storage exercise focused on inspection and interpretation of the existing LVM configuration.

Manual logical volume extension and filesystem resizing were not documented as completed activities.

---

## 6. Deployment Challenges & Troubleshooting

The deployment involved several technical challenges requiring investigation, corrective action, and verification.

### Documented Challenges

| Challenge | Documented Outcome |
|---|---|
| Initial installation difficulty | Installation completed using an offline workaround |
| Multi-vCPU boot failure | Successful operation restored with two vCPUs |
| Host virtualization investigation | Windows virtualization configuration adjusted |
| Extension Pack version mismatch | Mismatched version replaced with a matching version |
| Missing network connectivity | Virtual network and guest configuration restored |
| Missing expected IPv4 configuration | DHCP-based configuration established |
| Missing persistent network configuration | Netplan configuration established |
| Network configuration persistence | Verified following reboot |

The Extension Pack mismatch and multi-vCPU boot failure are treated as separate technical findings.

The documentation does not establish that the Extension Pack mismatch caused the multi-vCPU failure.

### Virtualization Recovery

The multi-vCPU investigation involved the Windows host virtualization environment, including Microsoft hypervisor-related components and virtualization-based security dependencies.

Following host configuration changes and a host reboot, the Ubuntu Server virtual machine successfully operated with two vCPUs.

The available processing resources were verified using:

```bash
nproc
```

Documented result:

```text
2
```

This result confirms two processing units available to the command within the guest environment.

It does not establish the number of physical CPU cores assigned exclusively to the virtual machine.

### Host Virtualization Tradeoffs

The host virtualization changes affected WSL2 functionality.

This demonstrates that resolving a virtualization problem can introduce compatibility or availability consequences for other host applications.

Changes involving Microsoft virtualization components or virtualization-based security may also affect host security features.

Such changes should be evaluated according to the affected environment, application dependencies, security requirements, and available recovery options.

The lab-specific recovery should not be interpreted as a universal recommendation to disable Microsoft virtualization technologies.

### Troubleshooting Methodology

```mermaid
flowchart TD
    A["Identify Deployment Failure"]
    B["Inspect Guest and VM Configuration"]
    C["Collect Relevant Diagnostic Evidence"]
    D["Identify Affected Technical Layer"]
    E["Apply Justified Corrective Action"]
    F["Retest Original Functionality"]
    G{"Expected Functionality Restored?"}
    H["Verify Relevant System State"]
    I["Document Findings and Limitations"]
    J["Investigate Remaining Causes or Escalate"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G -->|"Yes"| H
    H --> I
    G -->|"No"| J
    J --> C
```

The workflow represents the troubleshooting principles reinforced throughout the deployment.

It emphasizes evidence collection, fault isolation, targeted remediation, functional verification, and documentation.

---

## 7. Technologies & Tools

### Platforms & Technologies

| Technology | Application |
|---|---|
| Windows 10 Pro | Host operating system |
| Oracle VirtualBox 7.2.14 | Virtual machine provisioning and management |
| Ubuntu Server 24.04 LTS | Linux guest operating system |
| Windows PowerShell | Host-side administration |
| Netplan | Persistent network configuration |
| DHCP | Dynamic IPv4 configuration |
| VirtualBox NAT | Guest external network connectivity |
| LVM | Logical storage allocation |
| systemd | Linux system and service management |
| systemd-resolved | Resolver configuration and name-resolution investigation |
| OpenSSH | Subsequent remote administration |

### Linux Diagnostic Commands

| Command | Primary Purpose |
|---|---|
| `hostname` | Display system hostname |
| `hostnamectl` | Inspect hostname and system information |
| `lscpu` | Inspect CPU architecture and topology |
| `nproc` | Display available processing unit count |
| `free -h` | Inspect memory and swap |
| `lsblk` | Inspect block devices |
| `df -h` | Inspect mounted filesystem capacity |
| `sudo pvs` | Inspect LVM physical volumes |
| `sudo vgs` | Inspect LVM volume groups |
| `sudo lvs` | Inspect LVM logical volumes |
| `ip link` | Inspect network interfaces |
| `ip addr` | Inspect interface addressing |
| `ip route` | Inspect routing information |
| `ping` | Test ICMP reachability |
| `resolvectl status` | Inspect resolver configuration |
| `resolvectl query` | Investigate name resolution |
| `top` | Inspect system and process activity |
| `uptime` | Inspect uptime and load averages |
| `ps` | Inspect process information |

### Network Configuration Commands

| Command | Primary Purpose |
|---|---|
| `sudo ip link set` | Modify runtime interface state |
| `sudo netplan generate` | Generate backend network configuration |
| `sudo netplan apply` | Apply configured network settings |

The commands summarize relevant diagnostic and configuration utilities associated with the deployment documentation.

Exact arguments, execution context, reconstructed examples, and documented results are covered in the individual technical documents.

---

## 8. Deployment Verification

The deployment established a functional Linux server environment for subsequent administration and troubleshooting exercises.

| Verification Area | Documented Result |
|---|---|
| Ubuntu Server installation | Completed |
| Virtual machine boot | Successful |
| Final virtual CPU allocation | 2 vCPUs available |
| Extension Pack compatibility | Version mismatch corrected |
| Memory allocation | Inspected |
| Virtual disk and filesystem | Inspected |
| LVM configuration | Inspected |
| Network interface | Available for verified connectivity |
| IPv4 configuration | Established |
| Default routing | Established |
| Gateway reachability | Verified |
| External IPv4 reachability | Verified |
| Name resolution | Verified |
| HTTPS connectivity | Recorded as successful |
| Network configuration persistence | Verified following reboot |
| Initial system resource baseline | Established |

These results describe the foundational deployment exercises.

They do not establish continuous availability, production readiness, complete root-cause certainty, or successful execution of every possible network and application operation.

---

## 9. Confidentiality, Integrity & Availability

The deployment documentation incorporates operational security considerations relevant to infrastructure administration.

### Confidentiality

- Protect administrative credentials and authentication material.
- Review configuration and diagnostic output before external publication.
- Avoid exposing unnecessary host or network information.
- Evaluate remote access exposure.
- Protect configuration copies containing sensitive information.

### Integrity

- Obtain installation software and extensions from trusted sources.
- Verify compatibility between VirtualBox and its Extension Pack.
- Confirm the intended virtual machine and configuration target.
- Preserve relevant configuration before significant changes.
- Validate persistent network configuration.
- Avoid unnecessary storage and permission modifications.
- Evaluate the security implications of host virtualization changes.
- Distinguish documented findings from inferred results.

### Availability

- Maintain an appropriate console or recovery path.
- Evaluate the impact of host virtualization changes.
- Account for WSL2 and other hypervisor-dependent applications.
- Avoid unnecessary service and system interruptions.
- Verify virtual machine operation following host changes.
- Verify network connectivity following configuration changes.
- Verify required persistence following reboot.

These considerations represent recommended administrative safeguards rather than claims that every safeguard was implemented during deployment.

---

## 10. Technical Skills Demonstrated

| Technical Domain | Practical Competency |
|---|---|
| Virtualization | Virtual machine provisioning and resource configuration |
| Linux deployment | Ubuntu Server installation and initial configuration |
| Infrastructure troubleshooting | Guest, hypervisor, and host fault investigation |
| Compatibility investigation | Virtualization components and Extension Pack compatibility |
| Networking | Interface, IPv4, DHCP, routing, and DNS diagnostics |
| Persistent configuration | Netplan configuration and reboot verification |
| Storage administration | Block device, filesystem, and LVM inspection |
| System administration | System resource and operating-state inspection |
| Dependency analysis | Host virtualization and application compatibility |
| Technical documentation | Structured findings and verification reporting |
| Operational security | Configuration safety and infrastructure availability |

### Professional Relevance

The deployment activities reinforce practical competencies relevant to:

- Network Operations Center operations.
- Linux technical support.
- Infrastructure support.
- Application support.
- Linux web hosting support.
- Remote system administration.
- Junior Linux system administration.

The section demonstrates the ability to establish a Linux administration environment, investigate deployment failures, restore network connectivity, inspect infrastructure resources, and verify the resulting system configuration.

---

## 11. Relationship to Subsequent Homelab Activities

The deployed Ubuntu Server environment provides the foundation for the remaining sections of this repository.

| Repository Section | Relationship to Deployment |
|---|---|
| [System Administration](../02-system-administration/) | Administration of users, groups, processes, services, files, storage, logs, and scheduled tasks |
| [Remote Administration](../03-remote-administration/) | SSH connectivity, remote access, and session verification |
| [Guided Troubleshooting Practice](../04-troubleshooting/guided-practice/) | Structured Linux troubleshooting exercises |
| [Completed Independent Incidents](../04-troubleshooting/completed-incidents/) | Six independently completed troubleshooting tickets |

The foundational deployment activities, guided troubleshooting exercises, and independent troubleshooting tickets remain distinct classifications.

The deployment challenges are not counted as additional independent troubleshooting tickets.

---

## 12. Documentation & Evidence

### Primary Documentation Source

| Attribute | Details |
|---|---|
| Source | Lab-1 Primary Lab Document |
| Environment | Controlled Ubuntu Server homelab |
| Documentation scope | Deployment, configuration, troubleshooting, and verification |
| Technical documents | 4 |
| Evidence type | Documented observations and retained command history |

The detailed technical documents consolidate the relevant deployment activities from the original lab documentation.

They distinguish:

- Documented commands and observations.
- Reconstructed command examples.
- Derived technical findings.
- Supplementary technical guidance.
- Unverified conditions.

Architecture diagrams are explanatory representations rather than original terminal captures.

The documentation does not claim the availability of a complete screenshot collection or raw terminal transcript.

### Scope & Limitations

This section does not claim:

- Production server deployment.
- Enterprise virtualization infrastructure administration.
- High-availability infrastructure configuration.
- Formal performance benchmarking.
- Continuous infrastructure monitoring.
- Manual LVM expansion or filesystem resizing.
- Comprehensive backup and disaster recovery testing.
- Complete identification of every underlying deployment failure mechanism.
- Independent confirmation of the exact post-recovery virtualization backend.
- Implementation of every recommended operational safeguard.

Ubuntu Server is identified as version 24.04 LTS because the exact point release is not consistently established in the retained documentation.

---

## 13. Section Status

| Component | Status |
|---|---|
| Virtual machine deployment | Completed |
| Ubuntu Server installation | Completed |
| Virtualization troubleshooting | Completed |
| Extension Pack version correction | Completed |
| Multi-vCPU operation | Verified |
| Network configuration | Completed |
| Network connectivity | Verified |
| Network configuration persistence | Verified |
| System resource inspection | Completed |
| Storage and LVM inspection | Completed |
| Technical documentation | Prepared |

The foundational Ubuntu Server environment was successfully established for subsequent Linux administration and troubleshooting activities.

**Classification: Foundational Infrastructure Deployment & Configuration.**

---

## Repository Navigation

### Server Deployment Documents

- [Virtual Machine Deployment](virtual-machine-deployment.md)
- [Virtualization Troubleshooting](virtualization-troubleshooting.md)
- [Network Configuration](network-configuration.md)
- [System Baseline](system-baseline.md)

### Additional Repository Sections

- [Main Repository](../README.md)
- [System Administration](../02-system-administration/)
- [Remote Administration](../03-remote-administration/)
- [Troubleshooting](../04-troubleshooting/)
- [Linux Command Reference](../documentation/command-reference.md)
- [Troubleshooting Methodology](../documentation/troubleshooting-methodology.md)
