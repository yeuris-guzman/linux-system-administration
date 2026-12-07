# Server Deployment & Configuration

## Overview

This section documents the deployment, configuration, troubleshooting, and baseline verification of an Ubuntu Server virtual machine running in Oracle VirtualBox.

The deployment establishes the foundational Linux environment used throughout the Ubuntu Server & Remote Administration homelab.

The work includes:

- Virtual machine provisioning.
- Ubuntu Server installation.
- Host virtualization troubleshooting.
- Persistent network configuration.
- Network connectivity verification.
- System resource inspection.
- Storage and LVM inspection.
- Technical documentation and functional verification.

The resulting environment supports subsequent system administration, remote administration, six guided practice scenarios comprising 21 individual troubleshooting exercises, and six independently completed troubleshooting tickets.

## Objectives

- Deploy and configure an Ubuntu Server virtual machine.
- Configure virtual CPU, memory, storage, and networking resources.
- Investigate installation and virtual machine boot failures.
- Troubleshoot host virtualization compatibility issues.
- Restore network interface and IPv4 configuration.
- Establish external network connectivity and name resolution.
- Verify persistent network configuration following reboot.
- Inspect system resources, filesystems, and LVM allocation.
- Establish an initial system performance baseline.
- Establish a functional Linux administration environment.
- Document technical findings, corrective actions, and verification results.

---

## 1. Lab Environment

### Host System

| Component | Configuration |
|---|---|
| Operating system | Windows 10 |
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

Ubuntu Server is identified as version 24.04 LTS because the exact point release is not consistently established in the original lab documentation.

---

## 2. Infrastructure Architecture

```mermaid
flowchart TD
    A["Windows 10 Host"]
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

The architecture illustrates the relationship between:

- Physical host infrastructure.
- Host operating system.
- Virtualization platform.
- Guest operating system.
- Allocated processing and memory resources.
- Virtual storage and filesystem configuration.
- Virtual networking and external connectivity.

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

The original installation experienced difficulties while loading components and accessing package-mirror information.

An offline installation approach allowed the operating system installation to complete without depending on package-mirror access during setup.

The successful workaround did not independently establish the definitive underlying cause of the original installation difficulty.

[View Virtual Machine Deployment](virtual-machine-deployment.md)

### 3.2 Virtualization Troubleshooting

Documents the investigation of virtual machine boot problems encountered when increasing the CPU allocation from one to two vCPUs.

Technical activities include:

- Comparing single-vCPU and multi-vCPU behavior.
- Reviewing VirtualBox diagnostic logs.
- Investigating the Microsoft hypervisor environment.
- Evaluating virtualization-based security and WSL2 dependencies.
- Adjusting the Windows host virtualization configuration.
- Rebooting the host.
- Restoring successful multi-vCPU operation.
- Verifying the available guest processing resources.
- Correcting a separate VirtualBox Extension Pack version mismatch.

The documented recovery established successful operation with two vCPUs.

The host virtualization changes also affected WSL2 functionality, demonstrating an operational tradeoff between virtualization requirements.

The exact host settings modified and the final virtualization backend were not independently established in the retained documentation.

The investigation does not establish a universal incompatibility between VirtualBox and Microsoft virtualization technologies.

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
- Gateway reachability testing.
- External IPv4 connectivity testing.
- Resolver configuration inspection.
- Hostname resolution verification.
- HTTPS connectivity verification.
- Network configuration persistence testing.

The documented recovery established functional network connectivity and verified persistent network configuration following reboot.

The available evidence and verification boundaries are summarized in Section 4.

[View Network Configuration](network-configuration.md)

### 3.4 System Baseline

Documents inspection of the deployed server's resources and operating state.

Technical activities include:

- Hostname and system identification.
- CPU architecture and processing resource inspection.
- Memory and swap inspection.
- Block device identification.
- Mounted filesystem capacity inspection.
- LVM physical volume inspection.
- LVM volume group inspection.
- LVM logical volume inspection.
- System performance and process inspection.

The original performance baseline included:

- CPU idle percentage.
- Available memory.
- Swap utilization.
- System load averages.
- Running and sleeping process states.
- Processes consuming CPU or memory.

The baseline establishes an initial understanding of the server's allocated resources and observed operating state.

It provides a reference for subsequent troubleshooting but does not represent a formal performance benchmark, stress test, or continuous monitoring deployment.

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

The IPv4 address represents the observed DHCP assignment within the controlled lab environment.

The retained documentation does not establish whether a permanent DHCP reservation existed.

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

The investigation addressed:

- Virtual network adapter connectivity.
- Virtual cable connection state.
- Guest interface state.
- Missing IPv4 configuration.
- Persistent DHCP configuration.
- Routing and external connectivity.
- Name resolution.

Representative DHCP-based Netplan configuration:

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
```

This configuration illustrates the documented DHCP-based configuration approach.

It does not establish the exact original configuration filename or renderer.

Representative Netplan configuration operations include:

```bash
sudo netplan generate
sudo netplan apply
```

These commands illustrate the configuration generation and application stages.

Applying network configuration can interrupt existing network connectivity.

An appropriate console or recovery path should be available before making significant network configuration changes.

The detailed network configuration document distinguishes reconstructed command examples from documented commands and reported results.

### Layered Network Verification

```mermaid
flowchart TD
    A["Inspect network interface"]
    B["Verify IPv4 configuration"]
    C["Inspect routing table"]
    D["Test gateway reachability"]
    E["Test external IPv4 reachability"]
    F["Inspect DNS configuration"]
    G["Verify hostname resolution"]
    H["Verify application-layer connectivity"]
    I["Verify required configuration persistence"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
```

The sequence represents a structured verification approach rather than an assertion that every command was executed in this exact order during every investigation.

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
| HTTPS connectivity | Reported as successful |
| Network configuration persistence | Verified following reboot |

Administrative interface activation alone does not establish working network connectivity.

Successful ICMP testing does not establish the availability of every application or transport protocol.

A failed ICMP test also does not independently establish that every form of connectivity to the destination is unavailable.

### HTTPS Verification

The original Primary Lab Document reports successful connectivity, DNS resolution, and HTTPS access verification.

The supporting Linux Command Reference includes the following HTTPS diagnostic example:

```bash
curl -I https://changelogs.ubuntu.com/meta-release-lts
```

This command requests HTTP response headers from the specified HTTPS endpoint.

It illustrates application-layer connectivity verification beyond basic ICMP testing.

The retained documentation does not independently establish:

- Whether this exact command was used for the reported successful deployment test.
- The exact HTTP response status.
- Detailed TLS negotiation results.
- A complete command-by-command repetition of every connectivity test following reboot.

### Runtime vs. Persistent Configuration

| Configuration Type | Purpose |
|---|---|
| Runtime interface configuration | Changes the current interface state |
| Persistent Netplan configuration | Defines network configuration for subsequent application and startup |
| Functional connectivity verification | Establishes the result of the tested network operation |
| Post-reboot verification | Establishes observed persistence following reboot |

A temporary network correction does not independently establish persistent configuration.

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
    A["Virtual Disk /dev/sda - 30 GB"]
    B["Partition /dev/sda3 - Approx. 28 GB"]
    C["LVM Physical Volume"]
    D["Volume Group ubuntu-vg - Approx. 28 GB"]
    E["Logical Volume ubuntu-lv - Approx. 14 GB"]
    F["Root Filesystem /"]
    G["Unallocated VG Extents - Approx. 14 GB"]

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
| Block devices | Identify disks, partitions, and device relationships |
| Mounted filesystems | Inspect filesystem capacity and utilization |
| Physical volumes | Inspect storage assigned to LVM |
| Volume groups | Inspect aggregated LVM capacity and free extents |
| Logical volumes | Inspect allocated logical storage |

### Storage Capacity Interpretation

The following measurements represent different storage layers:

- Configured virtual disk capacity.
- Physical volume capacity.
- Volume group capacity.
- Logical volume allocation.
- Unallocated volume group capacity.
- Mounted filesystem capacity.
- Available filesystem space.

Unallocated volume group capacity is not equivalent to available space within the mounted root filesystem.

The approximately 14 GB of unallocated volume group capacity represents storage not yet assigned to logical volumes within the documented configuration.

It does not represent an additional 14 GB of immediately available root filesystem space.

### Practical Scope

The Ubuntu installer established the LVM-based storage configuration.

The foundational storage exercise focused on inspection and interpretation of that configuration.

The original deployment activities do not establish completed manual:

- Physical volume creation.
- Volume group creation.
- Logical volume creation.
- Logical volume extension.
- Filesystem resizing.

Subsequent guided and independent storage troubleshooting activities are documented separately.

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

### Installation Recovery

The original installation repeatedly encountered difficulties while loading components and reading package information.

Package-mirror access also experienced problems during the installation process.

The deployment approach was changed to an offline installation.

This allowed Ubuntu Server installation to complete, after which networking was configured from the installed operating system.

The workaround demonstrated dependency isolation and an alternative deployment approach.

It did not independently establish the definitive cause of the original installer behavior.

### Virtualization Recovery

The multi-vCPU investigation involved the Windows host virtualization environment, including Microsoft hypervisor-related components and virtualization-based security dependencies.

The investigation progressed beyond the guest operating system to the underlying virtualization infrastructure.

```mermaid
flowchart TD
    A["Ubuntu Server boot failure"]
    B["Compare one-vCPU and two-vCPU behavior"]
    C["Inspect virtual machine configuration"]
    D["Review VirtualBox diagnostic logs"]
    E["Investigate Windows virtualization dependencies"]
    F["Modify relevant host virtualization configuration"]
    G["Reboot Windows host"]
    H["Restore two-vCPU configuration"]
    I["Verify successful guest operation"]
    J["Verify guest processing resources"]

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

### Host Virtualization Dependencies

The host virtualization changes affected WSL2 functionality.

The lab prioritized VirtualBox operation for the current Ubuntu Server homelab environment.

The investigation demonstrated that changes to host virtualization configuration can affect multiple dependent applications.

The exact host settings modified and the final virtualization backend were not independently established in the retained documentation.

Microsoft hypervisor-related diagnostic messages alone do not establish that a virtualization failure exists.

The observed recovery supports the relevance of host virtualization dependencies in this particular environment rather than a universal incompatibility between VirtualBox and Microsoft virtualization technologies.

### Extension Pack Compatibility

A separate VirtualBox Extension Pack version mismatch was discovered during the deployment investigation.

The mismatched Extension Pack was removed and replaced with a version matching the installed VirtualBox version.

The Extension Pack mismatch and multi-vCPU boot failure remain separate technical findings.

The documentation does not establish that the Extension Pack mismatch caused the multi-vCPU failure.

### Troubleshooting Lessons

The deployment reinforced several infrastructure troubleshooting principles:

- Investigate relevant dependencies before repeatedly attempting the same failing operation.
- Distinguish successful workarounds from confirmed root causes.
- Compare working and failing configurations.
- Investigate guest, hypervisor, and host-level conditions.
- Verify compatibility between platform components.
- Consider the impact of changes on dependent applications.
- Distinguish runtime recovery from persistent configuration.
- Retest the original affected operation.
- Verify actual system state following corrective action.

---

## 7. Technologies & Tools

### Platforms and Technologies

| Technology | Purpose |
|---|---|
| Windows 10 | Host operating system |
| Oracle VirtualBox | Virtual machine deployment and management |
| VirtualBox Extension Pack | Platform extension compatibility |
| Ubuntu Server 24.04 LTS | Guest operating system |
| Windows PowerShell | Host administration and subsequent SSH client access |
| VirtualBox NAT | Guest network connectivity |
| DHCP | Dynamic IPv4 configuration |
| Netplan | Persistent network configuration |
| LVM | Logical storage management |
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
| `curl -I` | Request HTTP response headers |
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

Exact arguments, execution context, reconstructed examples, and documented results are covered in the individual technical documents and supporting command reference.

The inclusion of a command does not independently establish that it was executed during every deployment investigation.

### Supporting Documentation

- [Linux Command Reference](../documentation/command-reference.md)
- [Troubleshooting Methodology](../documentation/troubleshooting-methodology.md)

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
| Resolver configuration | Inspected |
| Name resolution | Verified |
| HTTPS connectivity | Reported as successful |
| Network configuration persistence | Verified following reboot |
| Initial system resource baseline | Established |

### Verification Approach

The deployment verification distinguished between:

- Configured virtual machine resources.
- Resources recognized by the guest operating system.
- Current network configuration.
- Functional network connectivity.
- Persistent network configuration.
- Observed system performance and storage allocation.

These verification levels establish different aspects of the resulting infrastructure state.

### Verification Boundaries

The documented results do not establish:

- Continuous infrastructure availability.
- Production readiness.
- Complete root-cause certainty for every deployment challenge.
- Exclusive assignment of physical CPU cores.
- Independent confirmation of the final virtualization backend.
- Successful execution of every possible network or application operation.
- Repetition of every connectivity test following reboot.
- Formal performance or capacity benchmarking.

The detailed technical documents provide the investigation context and applicable evidence limitations.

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

### Security-Aware Infrastructure Administration

Infrastructure configuration changes can affect security, application compatibility, and service availability.

Changes involving host virtualization or virtualization-based security should be evaluated according to the requirements of the environment.

A successful virtualization recovery does not independently establish that the resulting host configuration provides the same security protections as the previous configuration.

These considerations represent documented security principles and recommended administrative safeguards.

They do not establish that every safeguard was implemented during deployment or that comprehensive infrastructure hardening was completed.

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
| Storage and LVM inspection | Block device, filesystem, and logical storage inspection |
| System administration | System resource and operating-state inspection |
| Performance investigation | CPU, memory, swap, load, and process inspection |
| Dependency analysis | Host virtualization and application compatibility |
| Functional verification | Verification of guest operation and network connectivity |
| Technical documentation | Structured findings, corrective actions, and verification results |

### Supporting Security Knowledge

The deployment documentation also reinforces:

- Configuration change safety.
- Infrastructure availability considerations.
- Host virtualization security tradeoffs.
- Sensitive-data protection.
- Evidence accuracy.
- Authorized and targeted remediation.

These represent supporting security knowledge rather than claims of comprehensive security-control implementation.

### Professional Relevance

The deployment activities reinforce practical competencies relevant to:

- Network Operations Center technician roles.
- Linux technical support.
- Infrastructure support.
- Application support.
- Linux web hosting support.
- Remote system administration.
- Junior Linux system administration.

The section demonstrates the ability to establish a Linux administration environment, investigate deployment failures, restore network connectivity, inspect infrastructure resources, and verify the resulting system configuration.

These competencies were developed within a controlled homelab environment rather than a production infrastructure environment.

---

## 11. Relationship to Subsequent Homelab Activities

The deployed Ubuntu Server environment provides the foundation for the remaining sections of this repository.

| Repository Section | Relationship to Deployment |
|---|---|
| [System Administration](../02-system-administration/) | Administration of users, groups, processes, services, files, storage, logs, and scheduled tasks |
| [Remote Administration](../03-remote-administration/) | SSH connectivity, remote access, and session verification |
| [Guided Troubleshooting Practice](../04-troubleshooting/guided-practice/) | Six guided practice scenarios comprising 21 individual troubleshooting exercises |
| [Independently Completed Troubleshooting Tickets](../04-troubleshooting/completed-incidents/) | Six independently completed troubleshooting tickets |

### Practical Activity Classifications

The original Homelab 1 documentation distinguishes three categories of troubleshooting activities.

| Classification | Scope |
|---|---|
| Foundational troubleshooting incidents | Six incidents embedded within the original primary lab activities |
| Guided practice scenarios | Six scenarios comprising 21 individual troubleshooting exercises |
| Independent troubleshooting tickets | Six separately documented, independently completed troubleshooting tickets |

The six foundational troubleshooting incidents span the broader Homelab 1 activities and are not limited to server deployment.

The deployment challenges documented in this section form part of the foundational infrastructure work.

They are not counted as additional independently completed troubleshooting tickets.

### Infrastructure Foundation

The resulting Ubuntu Server environment supports subsequent investigation of:

- Linux processes and services.
- SSH and remote connectivity.
- User and group configuration.
- Filesystem ownership and permissions.
- Package and file management.
- Storage capacity and inode availability.
- Log and journal analysis.
- Cron and scheduled task execution.
- Multi-fault troubleshooting.

---

## 12. Documentation & Evidence

### Primary Documentation Source

| Attribute | Details |
|---|---|
| Source | Lab-1 Primary Lab Document |
| Environment | Controlled Ubuntu Server homelab |
| Documentation scope | Deployment, configuration, troubleshooting, and verification |
| Technical documents | 4 |
| Evidence type | Documented commands, reported observations, and verification results |

### Supporting Documentation Sources

The deployment documentation is additionally supported by:

- Lab-1 Linux Command Reference.
- Lab-1 Linux Concepts, Command Understanding & Extensions.
- Lab-1 Guided Practice Scenarios.
- (DailyReview)Lab-1 Troubleshooting-Scenarios-Portfolio-REVISED.
- (DailyReview)Lab-1 Linux Troubleshooting Quick reference & Decision Guide.

The Primary Lab Document establishes the foundational deployment activities.

The supporting documents provide relevant command explanations, conceptual knowledge, troubleshooting procedures, and relationships to subsequent practical exercises.

### Evidence Classification

The detailed technical documents distinguish:

- Documented command execution.
- Reported command output.
- Reported observations.
- Reconstructed command examples.
- Derived technical findings.
- Supplementary technical guidance.
- Expected results.
- Unverified conditions.

Architecture and troubleshooting diagrams are explanatory representations rather than original terminal captures.

The documentation does not claim the availability of a complete screenshot collection, original shell-history export, or raw terminal transcript.

### Source Consistency

Ubuntu Server is identified as version 24.04 LTS because the original documentation contains inconsistent point-release references.

The host operating system is identified as Windows 10, consistent with the original primary lab environment documentation.

Approximate storage capacity values preserve the original documented notation rather than introducing unsupported exact measurements.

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
- Comprehensive host or guest infrastructure hardening.
- Implementation of every recommended operational safeguard.

The documented deployment activities establish foundational infrastructure administration and troubleshooting experience within a controlled homelab environment.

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
| Initial performance baseline | Established |
| Storage and LVM inspection | Completed |
| Technical documentation | Prepared |

The foundational Ubuntu Server environment was successfully established for subsequent Linux administration, remote administration, guided troubleshooting practice, and independently completed troubleshooting tickets.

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
