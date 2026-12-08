# Server Deployment & Configuration

## Overview

This section documents the deployment, configuration, troubleshooting, and baseline verification of an Ubuntu Server virtual machine running in Oracle VirtualBox.

The deployment establishes the foundational Linux infrastructure used throughout the Ubuntu Server & Remote Administration homelab.

The project demonstrates practical experience in:

- Virtual machine provisioning and resource allocation.
- Ubuntu Server installation.
- Host virtualization troubleshooting.
- Persistent network configuration.
- Network connectivity and DNS verification.
- CPU, memory, and process inspection.
- Storage and Logical Volume Manager (LVM) inspection.
- Structured troubleshooting and technical documentation.

The resulting environment supports subsequent Linux system administration, remote administration, guided practice exercises, and independently completed troubleshooting tickets.

---

## Deployment Highlights

| Accomplishment | Status |
|---|---|
| Ubuntu Server installation | Completed |
| Virtual machine provisioning | Completed |
| Multi-vCPU boot failure investigation | Resolved |
| Two-vCPU operation | Verified |
| VirtualBox Extension Pack version alignment | Completed |
| Persistent IPv4 network configuration | Verified |
| External network connectivity | Verified |
| DNS resolution | Verified |
| HTTPS connectivity | Verified |
| Network configuration persistence | Verified |
| System resource baseline | Established |
| Storage and LVM inspection | Completed |

---

## Technical Documentation

| Document | Description |
|---|---|
| [Virtual Machine Deployment](virtual-machine-deployment.md) | Ubuntu Server installation, VM provisioning, and post-installation verification |
| [Virtualization Troubleshooting](virtualization-troubleshooting.md) | Multi-vCPU boot failure investigation, host virtualization dependencies, and recovery |
| [Network Configuration](network-configuration.md) | DHCP, Netplan, interface configuration, routing, DNS, and connectivity troubleshooting |
| [System Baseline](system-baseline.md) | CPU, memory, storage, filesystem, LVM, and process inspection |

Each document provides detailed technical procedures, documented observations, troubleshooting findings, verification results, and applicable evidence limitations.

---

## Project Objectives

- Deploy a functional Ubuntu Server virtual machine.
- Configure virtual CPU, memory, storage, and networking resources.
- Investigate installation and virtual machine startup failures.
- Identify relevant host virtualization dependencies.
- Restore network interface and IPv4 configuration.
- Establish persistent network connectivity.
- Verify gateway reachability, external connectivity, and DNS resolution.
- Inspect system resources, storage, and filesystem allocation.
- Establish an initial system operating baseline.
- Prepare the environment for subsequent Linux administration and troubleshooting activities.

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
| Guest operating system | Ubuntu Server 24.04 LTS |
| Initial CPU allocation | 1 vCPU |
| Final CPU allocation | 2 vCPUs |
| Allocated memory | 3 GB |
| Virtual disk capacity | 30 GB |
| Storage management | LVM |
| Network mode | NAT |
| IPv4 address assignment | DHCP |
| Network interface | `enp0s3` |

The initial and final CPU allocations reflect the virtualization troubleshooting performed during deployment.

The configured memory allocation is distinct from the memory available to guest applications.

The virtual disk capacity represents the configured virtual storage capacity rather than the actual storage consumed on the Windows host.

Ubuntu Server is identified as version 24.04 LTS because the exact point release is not consistently established in the retained documentation.

---

## 2. Infrastructure Architecture

```mermaid
flowchart TD
    A["Windows 10 Host"]
    B["Oracle VirtualBox 7.2.14"]
    C["Ubuntu-Server01"]
    D["2 vCPUs"]
    E["3 GB RAM"]
    F["30 GB Virtual Disk"]
    G["LVM and Filesystems"]
    H["enp0s3 Network Interface"]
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

The architecture illustrates the relationship between the Windows host, virtualization platform, guest operating system, virtual hardware resources, storage, and network connectivity.

The diagram represents the documented homelab configuration rather than a production infrastructure deployment.

---

## 3. Technologies & Tools

| Technology or Tool | Application |
|---|---|
| Ubuntu Server | Linux operating system deployment and administration |
| Oracle VirtualBox | Virtual machine provisioning and configuration |
| Windows PowerShell | Host-side administration and diagnostics |
| VirtualBox Diagnostic Logs | Virtual machine startup and virtualization investigation |
| VirtualBox Extension Pack | Additional virtualization platform capabilities |
| NAT | Guest external network connectivity |
| DHCP | Dynamic IPv4 configuration |
| Netplan | Persistent Linux network configuration |
| systemd-resolved | DNS resolver inspection |
| LVM | Logical storage allocation and inspection |
| Linux CLI | System configuration, diagnostics, and verification |
| ICMP | Gateway and external IP reachability testing |
| curl | Application-layer connectivity testing |
| OpenSSH | Subsequent secure remote administration |

---

## 4. Ubuntu Server Deployment

The initial deployment established a functional Ubuntu Server environment for subsequent Linux administration activities.

### Deployment Activities

- Created the Ubuntu Server virtual machine.
- Configured virtual CPU and memory resources.
- Configured a 30 GB virtual disk.
- Installed Ubuntu Server 24.04 LTS.
- Established LVM-based storage.
- Investigated installation difficulties.
- Completed installation using an offline installation approach.
- Configured persistent network connectivity.
- Verified the resulting operating system and available resources.

### Installation Troubleshooting

The original installation encountered difficulties while loading components and accessing package-mirror information.

An offline installation approach allowed the operating system installation to complete without depending on package-mirror access during setup.

The successful workaround established a functional operating system installation.

However, it did not independently establish the definitive underlying cause of the original installation difficulty.

See [Virtual Machine Deployment](virtual-machine-deployment.md) for the complete deployment documentation.

---

## 5. Virtualization Troubleshooting

During deployment, the Ubuntu Server virtual machine experienced boot failures when its CPU allocation was increased from one to two vCPUs.

### Reported Symptoms

- Successful startup with a single vCPU.
- Boot failure when configured with multiple vCPUs.
- Inability to operate the virtual machine under its intended CPU configuration.

### Troubleshooting Investigation

The investigation included:

- Comparing working and failing virtual CPU configurations.
- Establishing a functional single-vCPU fallback.
- Reviewing VirtualBox diagnostic logs.
- Investigating the Microsoft hypervisor environment.
- Evaluating virtualization-based security dependencies.
- Investigating Windows Subsystem for Linux 2 (WSL2) dependencies.
- Adjusting the Windows host virtualization configuration.
- Rebooting the Windows host.
- Retesting the intended two-vCPU configuration.

### Root Cause Assessment

The documented findings indicated a host virtualization compatibility issue affecting multi-vCPU operation within the specific VirtualBox environment.

The investigation considered the interaction between:

- Oracle VirtualBox.
- Microsoft hypervisor components.
- Windows virtualization configuration.
- Virtualization-based security.
- Virtual CPU allocation.

The presence of the Microsoft hypervisor does not independently establish incompatibility.

The exact internal failure mechanism and final VirtualBox execution backend were not independently established.

### Corrective Actions

The documented remediation involved adjustments to the Windows host virtualization configuration, followed by a host reboot and retesting of the virtual machine.

The complete set of Windows configuration changes and exact corrective commands was not retained.

A separate VirtualBox Extension Pack version mismatch was also identified and corrected.

The Extension Pack mismatch is treated as a separate compatibility issue rather than a confirmed cause of the multi-vCPU boot failure.

### Verification Results

| Verification | Result |
|---|---|
| Single-vCPU fallback | Functional |
| Windows host reboot | Completed |
| Two-vCPU virtual machine startup | Successful |
| Guest CPU availability | `nproc` returned `2` |
| VirtualBox Extension Pack | Version aligned |
| Ubuntu Server operation | Restored |

The documented command used to verify available processing units was:

```bash
nproc
```

Documented result:

```text
2
```

This established that two processing units were available to the calling process within the guest operating system.

It does not represent comprehensive CPU performance or stability testing.

### Operational Tradeoffs

The host virtualization configuration changes affected WSL2 functionality.

This demonstrated that changes to shared virtualization infrastructure can affect other workloads that depend on the same host components.

Changes involving Windows virtualization features may also affect virtualization-dependent security protections.

The final state of every affected Windows security capability was not independently verified.

The investigation reinforces the importance of:

- Understanding infrastructure dependencies.
- Evaluating the potential impact of configuration changes.
- Establishing a working fallback.
- Applying justified corrective actions.
- Retesting the affected workload.
- Considering recovery and rollback requirements.

See [Virtualization Troubleshooting](virtualization-troubleshooting.md) for the complete investigation.

---

## 6. Network Architecture & Configuration

### Observed Network Configuration

| Component | Configuration |
|---|---|
| Virtual network mode | NAT |
| Guest network interface | `enp0s3` |
| Address assignment | DHCP |
| Observed IPv4 address | `10.0.2.15/24` |
| Observed subnet | `10.0.2.0/24` |
| Default gateway | `10.0.2.2` |
| Persistent configuration | Netplan |
| Resolver inspection | `resolvectl` |

The IPv4 address represents the observed DHCP assignment within the controlled VirtualBox environment.

It is not represented as a manually configured static address.

The retained documentation does not establish whether a permanent DHCP reservation existed.

### Network Connectivity Path

```mermaid
flowchart TD
    A["Ubuntu-Server01"]
    B["enp0s3 - 10.0.2.15/24"]
    C["VirtualBox NAT - 10.0.2.2"]
    D["Windows Host Network"]
    E["External Network"]

    A --> B
    B --> C
    C --> D
    D --> E
```

VirtualBox NAT provides the guest's external network connectivity through the host networking environment.

NAT is not treated as a substitute for appropriate host and guest security controls.

---

## 7. Network Configuration Troubleshooting

Following the offline installation, the Ubuntu Server virtual machine lacked the expected network connectivity and persistent Netplan configuration.

### Troubleshooting Activities

The investigation addressed:

- Virtual network adapter configuration.
- Virtual cable connection state.
- Guest network interface state.
- Missing IPv4 configuration.
- DHCP address assignment.
- Persistent network configuration.
- Default route availability.
- Gateway reachability.
- External IPv4 connectivity.
- DNS resolution.
- Application-layer connectivity.

The troubleshooting process evaluated the network configuration in stages rather than assuming that every connectivity failure originated from the same component.

### Persistent Network Configuration

Netplan was used to establish persistent DHCP-based IPv4 configuration.

Representative reconstruction of the documented configuration:

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
```

| Configuration Element | Purpose |
|---|---|
| `version: 2` | Specifies the Netplan configuration format |
| `ethernets` | Defines Ethernet interface configuration |
| `enp0s3` | Identifies the configured guest interface |
| `dhcp4: true` | Enables dynamic IPv4 configuration |

The YAML example represents the documented configuration intent rather than a retained byte-for-byte copy of the original configuration file.

The documented Netplan generation and application operations are represented by:

```bash
sudo netplan generate
sudo netplan apply
```

The first command generates backend network configuration from the Netplan YAML.

The second applies the resulting network configuration.

### Connectivity Verification

| Verification Area | Documented Result |
|---|---|
| Network interface configuration | Restored |
| IPv4 address assignment | Successful |
| Default route | Present |
| Gateway reachability | Successful |
| External IPv4 connectivity | Successful |
| DNS resolution | Successful |
| HTTPS connectivity | Successful |
| Persistent configuration after reboot | Verified |

The documented recovery established functional network connectivity.

Network configuration persistence was verified following reboot.

The complete repetition of every original connectivity test after reboot was not independently established.

### Diagnostic Principles

- An operational interface does not independently establish valid IP addressing.
- A valid IPv4 address does not independently establish external connectivity.
- A configured default route does not establish that the gateway is reachable.
- Successful gateway communication does not establish external network availability.
- Successful external IP communication does not establish DNS functionality.
- Successful DNS resolution does not establish application service availability.
- Successful HTTPS communication verifies the tested application connection rather than every network service.

See [Network Configuration](network-configuration.md) for the complete configuration and troubleshooting documentation.

---

## 8. System Baseline & Resource Verification

Following deployment and network recovery, the server's system resources and operating state were inspected.

The baseline provides a reference for subsequent Linux administration and troubleshooting activities.

### CPU Verification

| Component | Documented Configuration |
|---|---|
| Configured virtual CPUs | 2 |
| Available processing units | `nproc` returned `2` |

CPU architecture and processing resources were inspected using Linux diagnostic utilities.

### Memory & Swap Inspection

The system baseline included inspection of:

- Configured memory allocation.
- Guest-visible memory.
- Used and available memory.
- Swap configuration and utilization.
- Processes consuming system resources.

The configured memory allocation was 3 GB.

The memory available to applications depends on guest operating system resource usage and other applicable allocations.

### Storage & Filesystem Inspection

The server was configured with a 30 GB virtual disk and LVM-based storage.

The documented storage configuration included an approximately 28 GB LVM partition identified as `/dev/sda3`.

Storage inspection covered:

- Virtual block devices.
- Disk partitions.
- Mounted filesystems.
- Filesystem capacity and utilization.
- LVM physical volumes.
- LVM volume groups.
- LVM logical volumes.

### Logical Volume Manager

```mermaid
flowchart TD
    A["30 GB Virtual Disk"]
    B["LVM Partition"]
    C["Physical Volume"]
    D["Volume Group"]
    E["Logical Volume"]
    F["Filesystem"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
```

LVM provides a logical storage management layer between physical storage and the filesystems that use allocated logical volumes.

The diagram illustrates the relevant storage relationships and is not a complete partition map.

### System Operating Baseline

The documented baseline included inspection of:

- CPU idle percentage.
- Available memory.
- Swap utilization.
- System load averages.
- Running and sleeping processes.
- Processes consuming CPU or memory.

The baseline represents the observed system state during the original lab activities.

It does not establish formal performance benchmarks, continuous monitoring, comprehensive stress testing, or production-grade availability.

See [System Baseline](system-baseline.md) for the detailed resource and storage documentation.

---

## 9. Representative Diagnostic Commands

### Network Diagnostics

| Command | Purpose |
|---|---|
| `ip addr` | Inspect network interface addressing |
| `ip link` | Inspect network interface state |
| `ip route` | Inspect IPv4 routing information |
| `ping -c 4 10.0.2.2` | Verify reachability to the documented NAT gateway |
| `ping` | Test IP reachability to an applicable destination |
| `resolvectl status` | Inspect DNS resolver configuration |
| `curl` | Verify application-layer connectivity |
| `sudo netplan generate` | Generate backend network configuration |
| `sudo netplan apply` | Apply persistent network configuration |

### System Resource Diagnostics

| Command | Purpose |
|---|---|
| `hostnamectl` | Inspect hostname and system identification |
| `nproc` | Display available processing units |
| `lscpu` | Inspect CPU architecture and configuration |
| `free -h` | Inspect memory and swap utilization |
| `top` | Inspect process activity and system resource usage |
| `lsblk` | Inspect block devices and storage relationships |
| `df -h` | Inspect mounted filesystem capacity and utilization |
| `sudo pvs` | Inspect LVM physical volumes |
| `sudo vgs` | Inspect LVM volume groups |
| `sudo lvs` | Inspect LVM logical volumes |

### Supplementary Windows Host Diagnostics

| Command | Purpose |
|---|---|
| `systeminfo` | Inspect Windows system and hypervisor information |
| `bcdedit /enum` | Inspect Windows boot configuration |
| `VBoxManage --version` | Inspect the installed VirtualBox version |
| `VBoxManage list extpacks` | Inspect installed Extension Packs |
| `VBoxManage showvminfo "Ubuntu-Server01"` | Inspect virtual machine configuration |

The Windows and VirtualBox commands above provide supplementary diagnostic options.

Their inclusion does not establish that every command was executed during the original virtualization incident.

The individual technical documents distinguish documented command execution from representative syntax and additional diagnostic guidance.

See [Linux Command Reference](../documentation/command-reference.md) for additional command documentation.

---

## 10. Foundational Troubleshooting Activities

The server deployment involved foundational troubleshooting activities that established the working Linux environment.

These activities included:

- Ubuntu Server installation difficulties.
- Missing persistent network configuration.
- VirtualBox multi-vCPU boot failure.
- Network interface and connectivity problems.
- Virtualization platform compatibility investigation.
- Post-remediation configuration verification.

The original Primary Lab Document identifies the missing persistent network configuration and multi-vCPU boot failure as foundational incidents 55.2 and 55.3, respectively.

These foundational investigations are separate from the later independently completed troubleshooting tickets.

### Homelab Troubleshooting Classification

| Activity Category | Completed |
|---|---:|
| Foundational troubleshooting incidents | 6 |
| Guided practice scenarios | 6 |
| Individual exercises within guided scenarios | 21 |
| Independent troubleshooting tickets | 6 |

The 21 individual guided exercises are contained within the six guided practice scenarios.

They are not 21 additional independent troubleshooting tickets.

All six independent troubleshooting tickets were completed independently within the controlled homelab environment.

The deployment-related foundational incidents are not included in the six independent ticket count.

See [Troubleshooting Overview](../04-troubleshooting/README.md) for the complete troubleshooting classification and ticket documentation.

---

## 11. Technical Skills Demonstrated

### Virtualization & Infrastructure

- Virtual machine provisioning.
- Virtual CPU and memory allocation.
- Virtual storage configuration.
- Guest operating system installation.
- VirtualBox configuration.
- Virtualization compatibility investigation.
- Host and guest infrastructure dependency analysis.

### Linux Networking

- Network interface inspection.
- DHCP-based IPv4 configuration.
- Persistent Netplan configuration.
- Routing table inspection.
- Default gateway verification.
- External connectivity testing.
- DNS resolver inspection.
- Application-layer connectivity verification.

### Linux System Administration

- System identification.
- CPU resource inspection.
- Memory and swap inspection.
- Process activity analysis.
- Block device inspection.
- Filesystem capacity verification.
- LVM storage inspection.
- System baseline documentation.

### Structured Troubleshooting

- Working and failing configuration comparison.
- Symptom reproduction.
- Layered fault isolation.
- Diagnostic evidence correlation.
- Root cause assessment.
- Corrective action implementation.
- Post-remediation verification.
- Configuration persistence verification.
- Operational dependency and impact assessment.

These competencies are relevant to NOC, technical support, Linux support, IT infrastructure support, and junior system administration roles.

---

## 12. Relationship to Subsequent Homelab Activities

The completed server deployment establishes the infrastructure foundation for the remaining Homelab 1 components.

| Project Component | Relationship |
|---|---|
| [System Administration](../02-system-administration/README.md) | User management, permissions, services, processes, storage, logging, and scheduled tasks |
| [Remote Administration](../03-remote-administration/README.md) | SSH configuration, authentication, and remote connectivity |
| [Guided Practice](../04-troubleshooting/guided-practice/README.md) | Structured Linux administration and troubleshooting exercises |
| [Completed Independent Tickets](../04-troubleshooting/completed-incidents/) | Six independently completed Linux troubleshooting investigations |
| [Troubleshooting Methodology](../documentation/troubleshooting-methodology.md) | Structured diagnostic and remediation procedures |

The Linux administration skills developed in this environment also provide a foundation for the separate Network Infrastructure & Troubleshooting homelab.

---

## 13. Documentation & Evidence

The deployment documentation is based on the original written Homelab 1 records.

The primary source is:

`Lab-1 Primary Lab Document.docx`

The supporting technical Markdown documents consolidate the relevant deployment procedures, configuration details, diagnostic observations, and verification results.

### Evidence Classification

| Content | Evidence Basis |
|---|---|
| Virtual machine configuration | Documented lab records |
| Installation difficulties | Documented observations |
| VirtualBox diagnostic findings | Written investigation summary |
| Host virtualization changes | Documented corrective actions |
| Two-vCPU recovery | Documented verification |
| `nproc` result | Documented command output |
| Network configuration | Documented configuration details |
| Netplan YAML example | Representative reconstruction |
| Connectivity verification | Documented commands and results |
| Configuration persistence | Documented post-reboot observation |
| Resource and storage inspection | Documented system observations |
| Architecture diagrams | Reconstructed technical representations |
| Supplementary diagnostic commands | Additional technical guidance |

Homelab 1 does not contain a dedicated screenshot or packet capture portfolio.

Complete raw VirtualBox diagnostic logs are not retained.

The documentation therefore relies primarily on written technical records rather than independently reproduced screenshots or raw diagnostic output.

Reconstructed configurations, diagrams, and supplementary commands are identified accordingly.

---

## 14. Security & Operational Considerations

The deployment and troubleshooting activities demonstrate the importance of evaluating infrastructure changes beyond the immediate affected workload.

Relevant considerations include:

- Reviewing diagnostic logs before public disclosure.
- Protecting credentials and unnecessary host identifiers.
- Understanding the security implications of host virtualization changes.
- Evaluating dependencies before modifying shared infrastructure.
- Maintaining appropriate host and guest security controls.
- Verifying software version compatibility.
- Obtaining virtualization software from trusted sources.
- Preserving a functional fallback where practical.
- Verifying the affected functionality after remediation.
- Considering configuration persistence and rollback requirements.

These considerations represent applicable operational principles.

They are not represented as additional security controls independently implemented and verified during the original deployment.

---

## 15. Final Deployment Status

| Component | Status |
|---|---|
| Ubuntu Server 24.04 LTS | Installed |
| Oracle VirtualBox 7.2.14 | Operational |
| Virtual machine CPU allocation | 2 vCPUs |
| Configured memory | 3 GB |
| Virtual disk capacity | 30 GB |
| LVM configuration | Inspected |
| Multi-vCPU boot failure | Resolved |
| VirtualBox Extension Pack | Version aligned |
| Persistent DHCP configuration | Verified |
| Default gateway connectivity | Verified |
| External IPv4 connectivity | Verified |
| DNS resolution | Verified |
| HTTPS connectivity | Verified |
| Network configuration persistence | Verified |
| Initial system baseline | Established |
| Subsequent Linux administration | Supported |

The completed deployment established a functional Ubuntu Server environment for subsequent system administration, remote administration, and structured troubleshooting activities.

---

## Scope & Limitations

This project represents practical infrastructure deployment and troubleshooting within a controlled local homelab.

The documentation does not represent professional production infrastructure administration.

The exact internal cause of the original installation difficulty was not conclusively established.

The exact internal mechanism responsible for the multi-vCPU boot failure was not independently established.

The complete Windows virtualization configuration changes and final security-feature state were not retained or independently verified.

The WSL2 functionality impact is preserved as an observed operational tradeoff.

The documented system baseline does not represent comprehensive performance, stress, or long-term availability testing.

Dedicated screenshots, packet captures, and complete raw virtualization logs are not available for this foundational lab.

Technical findings are presented within the scope of the original written observations and documented verification results.

---

## Related Documentation

- [Virtual Machine Deployment](virtual-machine-deployment.md)
- [Virtualization Troubleshooting](virtualization-troubleshooting.md)
- [Network Configuration](network-configuration.md)
- [System Baseline](system-baseline.md)
- [System Administration](../02-system-administration/README.md)
- [Remote Administration](../03-remote-administration/README.md)
- [Troubleshooting Overview](../04-troubleshooting/README.md)
- [Linux Command Reference](../documentation/command-reference.md)
- [Troubleshooting Methodology](../documentation/troubleshooting-methodology.md)
- [Main Repository README](../README.md)
