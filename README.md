# Linux System Administration & Troubleshooting

## Project Overview

A hands-on Linux infrastructure homelab focused on Ubuntu Server deployment, system administration, remote administration, structured troubleshooting, and independent incident resolution.

The project uses Ubuntu Server running in Oracle VirtualBox to develop practical Linux infrastructure and technical support skills within a controlled virtualized environment.

The primary focus is understanding system behavior, collecting diagnostic evidence, isolating technical faults, applying targeted corrective actions, and verifying functionality.

The project demonstrates competencies relevant to Network Operations Center (NOC), Linux technical support, application support, infrastructure operations, and junior Linux system administration roles.

## Project Highlights

| Project Component | Scope |
|---|---|
| Linux infrastructure | Ubuntu Server 24.04 LTS and Oracle VirtualBox |
| Network administration | IPv4, DHCP, Netplan, routing, and DNS diagnostics |
| System administration | Processes, services, permissions, storage, packages, logs, and scheduled tasks |
| Remote administration | OpenSSH and NAT port forwarding |
| Guided troubleshooting | 21 scenarios across 6 technical categories |
| Independent troubleshooting | 6 independently completed tickets |
| Technical documentation | Incident reports, command reference, and troubleshooting methodology |
| Operational security | Confidentiality, integrity, and availability considerations |

---

## 1. Independent Troubleshooting Tickets

Six troubleshooting tickets were independently completed between August 31 and September 2, 2026.

Each ticket documents a controlled technical incident involving symptom investigation, diagnostic evidence, fault isolation, corrective actions, and functional verification.

These investigations represent independently completed homelab activities rather than production support cases.

### Independent Incident Index

| Ticket | Incident | Primary Technical Domain |
|---|---|---|
| INC-001 | [External Connectivity Failure](04-troubleshooting/completed-incidents/INC-001-external-connectivity-failure.md) | IPv4 routing |
| INC-002 | [Shared File Permission Failure](04-troubleshooting/completed-incidents/INC-002-shared-file-permission-failure.md) | Linux permissions |
| INC-003 | [Scheduled Task Failure](04-troubleshooting/completed-incidents/INC-003-scheduled-task-failure.md) | Cron and service management |
| INC-004 | [SSH & Shared File Failure](04-troubleshooting/completed-incidents/INC-004-ssh-and-shared-file-failure.md) | Remote access and permissions |
| INC-005 | [Scheduled Log Update Failure](04-troubleshooting/completed-incidents/INC-005-scheduled-log-update-failure.md) | Cron and file ownership |
| INC-006 | [Application Logging Failure](04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md) | Storage, permissions, and cron |

### INC-001 — External Connectivity Failure

**Completed:** August 31, 2026.

Investigated an external IPv4 connectivity failure involving a missing default route.

The Ubuntu Server retained its IPv4 address and local subnet route. The VirtualBox NAT gateway remained reachable with 0% packet loss, while external connectivity testing returned `Network is unreachable`.

Restored the missing default route through the virtual NAT gateway.

**Verified result:** Successful gateway connectivity and external IPv4 ICMP connectivity to `8.8.8.8`.

**Verification boundary:** Runtime routing was restored. Persistent route configuration, post-reboot behavior, and the underlying reason for the missing route were not independently established.

[View INC-001 — External Connectivity Failure](04-troubleshooting/completed-incidents/INC-001-external-connectivity-failure.md)

### INC-002 — Shared File Permission Failure

**Completed:** August 31, 2026.

Investigated a shared-file modification failure affecting the `junior1` practice account.

The original write attempt returned `Permission denied`. The account belonged to the intended `support` group, but the shared file lacked group write permission.

| Attribute | Before Correction | After Correction |
|---|---|---|
| File | `/tmp/shared-team.txt` | `/tmp/shared-team.txt` |
| Ownership | `root:support` | `root:support` |
| Permission mode | `0640` | `0660` |
| Group write permission | Unavailable | Available |

Restored the required group write permission without changing ownership or group membership.

**Verified result:** Successful shared-file modification as `junior1`, with appended content verified.

The permission correction applied to eligible members of the owning group rather than granting exclusive access to `junior1`.

[View INC-002 — Shared File Permission Failure](04-troubleshooting/completed-incidents/INC-002-shared-file-permission-failure.md)

### INC-003 — Scheduled Task Failure

**Completed:** September 1, 2026.

Investigated a scheduled task failure involving an inactive cron service and disabled unit enablement.

The investigation included service-state inspection, process identification, and journal analysis.

The inactive service prevented normal cron-managed execution. Disabled unit enablement affected automatic startup through its enablement mechanism but would not independently prevent an already running service from executing tasks.

Started and enabled cron.

**Verified result:** Active and enabled cron service, running cron process, and reported new timestamps from a controlled scheduled test.

**Verification boundary:** Recovery of every original scheduled workload and post-reboot operation were not independently established. The original report presents the test crontab entry as a commented example rather than a captured active configuration.

[View INC-003 — Scheduled Task Failure](04-troubleshooting/completed-incidents/INC-003-scheduled-task-failure.md)

### INC-004 — SSH & Shared File Failure

**Completed:** September 1, 2026.

Investigated two separate technical faults reported for the `junior1` practice account involving remote SSH access and local shared-file modification.

| Investigation Area | Identified Fault |
|---|---|
| SSH service | Inactive |
| SSH socket | Inactive |
| SSH daemon | No matching process observed |
| Guest SSH listener | No TCP port 22 listener observed |
| Shared file | `/tmp/shared-team.txt` |
| Initial file ownership | `root:support` |
| Initial permission mode | `0600` |
| Permission fault | Missing group read and write permissions |

Started the SSH service and socket, then restored the required shared-file group permissions.

**Verified results:**

- Successful remote SSH login as `labadmin`.
- Successful local shared-file modification as `junior1`.

**Verification boundary:** Remote SSH authentication as `junior1` was not independently established. SSH service and socket enablement were inspected, but a corrective enablement change was not documented.

This incident demonstrates separate investigation and verification of remote service availability and local access-control faults.

[View INC-004 — SSH & Shared File Failure](04-troubleshooting/completed-incidents/INC-004-ssh-and-shared-file-failure.md)

### INC-005 — Scheduled Log Update Failure

**Completed:** September 2, 2026.

Investigated a scheduled log update failure involving an inactive and disabled cron service and incorrect log file ownership.

The affected output file was:

`/home/labadmin/support-lab/cron-test.log`

Started and enabled cron, corrected file ownership from `root:root` to `labadmin:labadmin`, and retained the intended `0644` permission mode.

**Verified result:** Active and enabled cron service, corrected file ownership, and successful manual log append.

**Verification boundary:** Automatic execution of the scheduled workload, the exact scheduled execution account, and post-reboot behavior were not independently established.

[View INC-005 — Scheduled Log Update Failure](04-troubleshooting/completed-incidents/INC-005-scheduled-log-update-failure.md)

### INC-006 — Application Logging Failure

**Completed:** September 2, 2026.

Investigated a multi-fault application logging failure involving incorrect directory ownership, filesystem inode exhaustion, and an inactive cron service.

The investigation continued after each corrective action to identify remaining fault conditions.

#### Sequential Fault Isolation

| Stage | Diagnostic Finding | Corrective Action |
|---|---|---|
| 1 | Incorrect ownership of `/mnt/ticket006` | Corrected directory ownership |
| 2 | File creation failed with `No space left on device` | Investigated filesystem capacity and inode availability |
| 3 | Filesystem inode exhaustion | Removed controlled practice files to restore inode availability |
| 4 | Expected scheduled output remained absent | Investigated cron service, process, and journal state |
| 5 | Cron service inactive | Started cron and inspected application output |

#### Filesystem Investigation

| Diagnostic Measurement | Documented Result |
|---|---|
| Initial data-block utilization | Approximately 1% |
| Initial inode utilization | 100% |
| Initial free inodes | 0 |
| Post-cleanup inode utilization | Approximately 5% |

The filesystem retained available data-block capacity despite having no available inodes.

Inode exhaustion explained the documented file-creation failure. Appending to an existing file does not normally require allocating a new inode, so inode exhaustion alone does not establish the complete cause of the missing application log updates.

**Verified results:**

- Corrected directory ownership.
- Restored inode availability.
- Active cron service and running cron process.
- Cron enabled at final inspection.
- New application log entries and observed file growth.

**Verification boundary:** The exact filesystem type, complete scheduled task configuration, execution account, and exact process attribution for the new log entries were not independently established. A separate successful post-cleanup file-creation test and post-reboot verification were not captured.

This incident demonstrates sequential troubleshooting across filesystem permissions, resource availability, service management, and application output.

[View INC-006 — Application Logging Failure](04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md)

[View Troubleshooting & Incident Resolution](04-troubleshooting/)

---

## 2. Lab Environment & Infrastructure

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 Pro |
| Hypervisor | Oracle VirtualBox 7.2.14 |
| Guest operating system | Ubuntu Server 24.04 LTS |
| Virtual machine | Ubuntu-Server01 |
| Guest hostname | `ubuntu-server01` |
| Virtual CPU allocation | 2 vCPUs |
| Allocated memory | 3 GB |
| Virtual disk capacity | 30 GB |
| Storage management | LVM |
| Network mode | NAT |
| Guest network interface | `enp0s3` |
| Observed guest IPv4 address | `10.0.2.15/24` |
| Virtual NAT gateway | `10.0.2.2` |
| Network configuration | Netplan |
| Address assignment | DHCP |
| Host SSH endpoint | `127.0.0.1:2222` |
| Guest SSH port | TCP 22 |
| Administrative account | `labadmin` |
| Practice account | `junior1` |
| Foundational administration group | `linuxsupport` |
| Troubleshooting shared group | `support` |

The observed guest IPv4 address represents a DHCP assignment rather than a permanently reserved or statically configured address.

The `linuxsupport` and `support` groups serve separate foundational administration and troubleshooting exercises.

### Infrastructure Architecture

```mermaid
flowchart TD
    subgraph HOST["Windows 10 Pro Host"]
        A["Windows PowerShell and OpenSSH Client"]

        subgraph VBOX["Oracle VirtualBox 7.2.14"]
            B["VirtualBox NAT Network"]

            subgraph VM["Ubuntu-Server01 - Ubuntu Server 24.04 LTS"]
                C["Virtual Network Interface - enp0s3"]
                D["2 vCPUs and 3 GB RAM"]
                E["30 GB Virtual Disk and LVM"]
                F["Linux Administrative Services"]
                G["OpenSSH, systemd, cron, APT and Netplan"]

                F --- G
            end

            B <-->|"Guest network connectivity"| C
        end

        A -->|"Host loopback port forwarding"| B
    end

    B <-->|"Host-mediated connectivity"| H["External Network"]
```

The architecture illustrates the relationship between the Windows host, virtualization platform, guest resources, administrative services, and network connectivity.

The detailed SSH forwarding path is documented separately in the remote administration section.

---

## 3. Technologies & Technical Skills

| Technical Domain | Technologies and Practical Competencies |
|---|---|
| Linux infrastructure | Ubuntu Server deployment, VirtualBox configuration, system baseline inspection |
| Network administration | IPv4, DHCP, Netplan, routing, DNS, and connectivity verification |
| Remote administration | OpenSSH, NAT port forwarding, SSH diagnostics, and session verification |
| System administration | systemd service and socket management |
| Process management | Process identification, resource utilization, shell job control, SIGTERM and SIGKILL |
| Identity administration | Local users, groups, and supplementary group membership |
| Access control | Ownership, permission modes, shared-group access, and setgid behavior |
| Storage inspection | Block devices, filesystem capacity, LVM physical volumes, volume groups, and logical volumes |
| Filesystem troubleshooting | Data-block exhaustion, inode availability, and mount-state investigation |
| Package administration | APT, dpkg, package installation, verification, and removal |
| File administration | File creation, organization, copying, movement, and removal |
| Log analysis | systemd journal, severity filtering, historical events, and live log observation |
| Task scheduling | Cron administration, scheduled output verification, and scheduler troubleshooting |
| Incident troubleshooting | Diagnostic evidence collection, fault isolation, targeted corrective actions, and functional verification |
| Technical documentation | Structured incident reports, command references, and diagnostic workflows |

### Representative Diagnostic Utilities

| Investigation Area | Utilities |
|---|---|
| System resources | `hostnamectl`, `nproc`, `lscpu`, `free`, `uptime`, `top`, `ps` |
| Network connectivity | `ip`, `ping`, `resolvectl`, `curl`, `netplan` |
| SSH and sockets | `ssh`, `sshd`, `ss` |
| Services and processes | `systemctl`, `pgrep`, `kill`, `jobs`, `bg`, `fg` |
| Users and permissions | `id`, `getent`, `ls`, `chown`, `chgrp`, `chmod`, `su` |
| Storage and filesystems | `lsblk`, `df`, `pvs`, `vgs`, `lvs`, `findmnt`, `losetup` |
| Packages and files | `apt`, `dpkg`, `mkdir`, `touch`, `cp`, `mv`, `rm`, `find` |
| Logs and scheduling | `journalctl`, `grep`, `less`, `cat`, `tail`, `crontab` |
| Windows host diagnostics | PowerShell `Test-NetConnection` cmdlet |

These utilities summarize relevant operations across the foundational exercises, guided scenarios, independent tickets, and supporting references.

Exact execution context and documented results are maintained in the individual technical documents.

[View Linux Command Reference](documentation/command-reference.md)

---

## 4. Server Deployment & Configuration

The server deployment phase establishes the infrastructure required for subsequent Linux administration and troubleshooting.

| Technical Activity | Practical Coverage |
|---|---|
| [Virtual Machine Deployment](01-server-deployment/virtual-machine-deployment.md) | Ubuntu Server installation, virtual resource configuration, LVM-based storage, and offline installation workaround |
| [Virtualization Troubleshooting](01-server-deployment/virtualization-troubleshooting.md) | Multi-vCPU startup investigation, host virtualization dependencies, and Extension Pack mismatch |
| [Network Configuration](01-server-deployment/network-configuration.md) | Interface recovery, persistent DHCP configuration, routing, DNS, and connectivity verification |
| [System Baseline](01-server-deployment/system-baseline.md) | CPU, memory, system load, block devices, filesystem capacity, and LVM inspection |

### Virtualization Troubleshooting

Investigated a virtual machine startup failure associated with increasing the virtual CPU allocation.

The investigation included VirtualBox diagnostic information, Microsoft hypervisor-related host configuration, and a separate VirtualBox Extension Pack version mismatch.

Successful operation with two virtual CPUs was restored and verified using `nproc`.

The host virtualization configuration changes also affected WSL2 functionality, demonstrating the importance of considering dependencies outside the immediate virtual machine.

The investigation established a lab-specific recovery rather than a universal incompatibility between VirtualBox and Microsoft virtualization technologies. The precise virtualization backend after recovery was not independently established.

### Network Configuration

Investigated an unavailable network interface and missing IPv4 configuration following installation.

Configured persistent DHCP-based network settings using Netplan and verified interface state, IPv4 addressing, routing, gateway connectivity, external connectivity, DNS resolution, and network configuration persistence following reboot.

External HTTPS connectivity was also investigated. The complete original command and response details were not retained.

### Storage Configuration

| Storage Component | Approximate Documented Capacity |
|---|---|
| Virtual disk | 30 GB |
| LVM partition — `/dev/sda3` | 28 GB |
| Volume group — `ubuntu-vg` | 28 GB |
| Root logical volume — `ubuntu-lv` | 14 GB |
| Unallocated volume group capacity | 14 GB |

The capacity values reflect approximate measurements retained in the lab documentation.

Unallocated volume group capacity is distinct from available space within the mounted root filesystem.

The foundational storage exercise focused on configuration inspection and understanding rather than logical volume resizing.

[View Server Deployment & Configuration](01-server-deployment/)

---

## 5. Linux System Administration

The system administration phase develops practical competencies required to maintain and troubleshoot Linux infrastructure.

### Process & Service Management

- Inspected running processes and resource utilization.
- Practiced foreground and background shell job management.
- Practiced process suspension, resumption, and signal-based termination.
- Investigated systemd runtime activity and unit enablement.
- Performed controlled service start, stop, and restart operations.
- Examined service-related journal entries.

[View Process & Service Management](02-system-administration/process-and-service-management.md)

### Users, Groups & Permissions

- Created and inspected local users and groups.
- Investigated supplementary group membership.
- Configured shared-directory access for the `linuxsupport` group.
- Diagnosed missing group write permission.
- Applied targeted ownership and permission changes.
- Investigated setgid directory behavior.
- Verified shared-directory access through affected-user testing.

The foundational `/srv/linuxsupport` shared-directory exercise is distinct from the `/tmp/shared-team.txt` resource and `support` group used during independent troubleshooting.

[View Users, Groups & Permissions](02-system-administration/users-groups-and-permissions.md)

### Storage & Filesystem Management

- Inspected block devices, partitions, and mounted filesystems.
- Examined LVM physical volumes, volume groups, and logical volumes.
- Distinguished filesystem free space from unallocated volume group capacity.
- Developed foundational storage diagnostic skills.

[View Storage & Filesystem Management](02-system-administration/storage-and-filesystem-management.md)

### Package & File Management

- Investigated installed packages and package metadata.
- Installed, verified, and removed the `tree` utility.
- Previewed dependency cleanup using an autoremove dry run.
- Created and organized administrative practice files.
- Practiced file copying, renaming, movement, and removal.

[View Package & File Management](02-system-administration/package-and-file-management.md)

### Logging & Log Analysis

- Investigated system and service journal entries.
- Applied service-specific and severity-based filtering.
- Inspected current and previous available boot records.
- Practiced text filtering and log file inspection.
- Generated controlled application log entries.
- Observed newly appended content using `tail -f` across simultaneous SSH sessions.

The application log exercise simulated live log investigation rather than deploying a production monitoring or alerting platform.

[View Logging & Log Analysis](02-system-administration/logging-and-log-analysis.md)

### Scheduled Task Administration

- Inspected cron service activity and unit enablement.
- Configured a controlled user crontab entry.
- Scheduled timestamp output at one-minute intervals.
- Verified automatically generated timestamp entries.
- Investigated scheduler journal activity.
- Removed the test entry and observed the cessation of new scheduled output during the verification period.

[View Scheduled Task Administration](02-system-administration/scheduled-task-administration.md)

[View Linux System Administration](02-system-administration/)

---

## 6. Remote Administration

The remote administration phase establishes and investigates SSH connectivity between the Windows host and Ubuntu Server virtual machine.

### SSH Connection Architecture

```mermaid
flowchart LR
    A["Windows PowerShell"]
    B["127.0.0.1:2222"]
    C["VirtualBox NAT Port Forwarding"]
    D["10.0.2.15:22"]
    E["OpenSSH Server"]
    F["Authenticated labadmin Session"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
```

The host-side loopback forwarding configuration limits direct access through that endpoint to the host itself under the documented configuration.

It is not presented as a comprehensive network security boundary.

### SSH Connectivity Investigation

The normal SSH connection syntax is:

```powershell
ssh -p 2222 labadmin@127.0.0.1
```

The foundational SSH troubleshooting exercise documented host-side TCP testing and verbose SSH diagnostics:

```powershell
Test-NetConnection 127.0.0.1 -Port 2222
ssh -v -p 2222 labadmin@127.0.0.1
```

The host-side TCP test reported `TcpTestSucceeded : True`, and the verbose SSH connection successfully established a remote session.

The original cause of the preceding foundational SSH connection failure was not conclusively established.

### Remote Administration Activities

- Established SSH connectivity through VirtualBox NAT port forwarding.
- Investigated host-side TCP connectivity and SSH client behavior.
- Inspected SSH service, daemon process, and listening socket availability.
- Examined SSH-related journal entries.
- Verified remote hostname and user identity.
- Inspected SSH session environment information.
- Practiced controlled SSH service stop and start operations.
- Used simultaneous SSH sessions for live log observation.

Host-side TCP connectivity, guest listener availability, successful authentication, and functional remote access represent distinct verification layers.

SSH socket activation can affect service behavior. An inactive SSH service does not independently establish that the listening endpoint is unavailable.

[View SSH Configuration & Troubleshooting](03-remote-administration/ssh-configuration-and-troubleshooting.md)

[View Remote Administration](03-remote-administration/)

---

## 7. Guided Troubleshooting Practice

The guided troubleshooting documentation contains 21 structured scenarios across six technical categories.

| Category | Scenarios | Practice Coverage |
|---|---:|---|
| SSH | 3 | Service or socket unavailable, incorrect connection port, authentication failure |
| Networking | 5 | Interface down, missing IPv4 address, missing default route, DNS failure, NOC-style connectivity incident |
| Services and processes | 4 | Stopped cron service, disabled cron unit, invalid SSH configuration, excessive CPU utilization |
| Ownership and permissions | 3 | Incorrect ownership, incorrect permission mode, missing required group membership |
| Storage and filesystems | 3 | Data-block exhaustion, inode exhaustion, missing filesystem mount |
| Logs | 3 | Failed SSH authentication, historical service failure, system-wide log investigation |
| **Total** | **21** | |

### Controlled Storage Troubleshooting

The guided storage exercises use a disposable file-backed ext4 filesystem.

| Component | Configuration |
|---|---|
| Backing image | `/tmp/storage-lab.img` |
| Image size | 100 MiB |
| Filesystem | ext4 |
| Mount method | Loop device |
| Mount location | `/mnt/storage-lab` |

The environment is intended to contain controlled filesystem exhaustion exercises within the practice filesystem.

The underlying filesystem must still have sufficient capacity, and the intended mount must be verified before writing data.

This guided ext4 environment is distinct from the `/mnt/ticket006` environment used during independent incident INC-006.

The guided documentation describes structured scenarios, diagnostic procedures, corrective actions, and expected verification results. It is not presented as a complete raw execution transcript establishing every documented result.

The 21 guided scenarios are not counted as additional independent troubleshooting tickets.

[View Guided Troubleshooting Practice](04-troubleshooting/guided-practice/)

---

## 8. Structured Troubleshooting Methodology

The project emphasizes evidence-driven troubleshooting rather than immediate restarts, broad configuration changes, or unsupported assumptions.

**Inspect → Understand → Act → Verify**

### General Troubleshooting Workflow

```mermaid
flowchart TD
    A["Identify Reported Symptom and Scope"]
    B["Reproduce Failure When Safe and Appropriate"]
    C["Collect Relevant Diagnostic Evidence"]
    D["Isolate Affected Technical Layer"]
    E{"Supported Fault Identified?"}
    F["Apply Smallest Justified Correction"]
    G["Retest Original Operation"]
    H{"Required Functionality Restored?"}
    I["Verify Resulting System State"]
    J{"Persistence Verification Required?"}
    K["Perform Safe Persistence Testing"]
    L{"Persistence Result"}
    M["Document Results and Limitations"]
    N{"Further Investigation Feasible?"}
    O["Escalate with Collected Evidence"]
    P["Document Deferred Persistence Verification"]

    A --> B
    B --> C
    C --> D
    D --> E
    E -->|"Yes"| F
    E -->|"No"| N
    F --> G
    G --> H
    H -->|"Yes"| I
    H -->|"No"| N
    I --> J
    J -->|"No"| M
    J -->|"Yes"| K
    K --> L
    L -->|"Verified"| M
    L -->|"Failed"| N
    L -->|"Not Performed or Inconclusive"| P
    P --> M
    N -->|"Yes"| C
    N -->|"No"| O
    O --> M
```

The workflow represents general troubleshooting guidance rather than a verbatim execution sequence for every incident.

### Core Troubleshooting Principles

- Confirm the affected system, account, resource, and reported operation.
- Collect relevant evidence before applying changes.
- Investigate dependencies in a logical order.
- Distinguish observed symptoms from supported fault conditions.
- Apply the smallest justified corrective action.
- Retest the originally affected operation.
- Verify access using the appropriate execution identity.
- Distinguish service activity from functional application availability.
- Distinguish manual output from automatic scheduled execution.
- Continue investigating when additional faults remain.
- Verify persistence when required and safe.
- Document unresolved conditions and escalate when necessary.

A successful administrative command does not independently establish successful functional recovery.

[View Linux Troubleshooting Methodology](documentation/troubleshooting-methodology.md)

---

## 9. Confidentiality, Integrity & Availability

The project reinforces operational security principles relevant to Linux administration and infrastructure troubleshooting.

| Security Principle | Operational Considerations |
|---|---|
| Confidentiality | Protect credentials and authentication material, restrict unauthorized access, apply appropriate permissions, and review diagnostic information before publication |
| Integrity | Verify SSH server identity, confirm administrative targets, preserve relevant evidence and configuration, validate configuration syntax, and apply targeted changes |
| Availability | Maintain alternative administrative access where appropriate, avoid unnecessary disruption, investigate resource availability, and verify required service functionality |

Additional safeguards include verifying mounted filesystem targets before storage operations, reviewing destructive command scope, and distinguishing documented observations from derived findings.

These considerations represent operational security principles and supplementary recommendations. They are not presented as controls independently implemented during every lab activity.

---

## 10. Documentation, Evidence & Project Status

### Supporting Documentation

| Reference | Purpose |
|---|---|
| [Linux Command Reference](documentation/command-reference.md) | Linux administration and diagnostic command syntax |
| [Linux Troubleshooting Methodology](documentation/troubleshooting-methodology.md) | Structured diagnostic workflows, fault isolation, and functional verification |

### Original Documentation Sources

The repository is based on the following Homelab 1 documentation:

- Lab-1 Primary Lab Document.
- Lab-1 Linux Command Reference.
- Lab-1 Linux Concepts, Command Understanding & Extensions.
- Lab-1 Guided Practice Scenarios.
- Lab-1 Troubleshooting-Scenarios-Portfolio-REVISED.
- Lab-1 Linux Troubleshooting Quick Reference & Decision Guide.

### Evidence & Scope

The project distinguishes documented lab observations, independently completed troubleshooting tickets, guided procedures, expected verification results, derived technical findings, representative command examples, and supplementary recommendations.

The portfolio relies on documented lab observations and technical reports rather than a dedicated screenshot evidence collection.

Architecture and workflow diagrams are explanatory representations rather than original terminal captures.

The project represents controlled homelab experience, not professional production infrastructure administration or incident response experience.

Individual technical documents identify the applicable verification limitations, including unverified persistence, incomplete root-cause attribution, and distinctions between manual and automatic workload execution.

### Project Status

| Project Component | Status |
|---|---|
| Ubuntu Server deployment and configuration | Completed |
| Foundational Linux system administration | Completed |
| SSH remote administration | Completed |
| Guided troubleshooting scenarios | 21 documented |
| Independent troubleshooting tickets | 6 completed |
| Independent incident documentation | Prepared |
| Supporting technical references | Prepared |
| Repository Markdown documentation | Prepared |

**Project classification:** Foundational Linux Infrastructure Administration, Guided Troubleshooting Practice, and Independent Troubleshooting Tickets.

---

## 11. Repository Structure & Navigation

### Repository Structure

```text
linux-system-administration/
├── README.md
│
├── 01-server-deployment/
│   ├── README.md
│   ├── virtual-machine-deployment.md
│   ├── virtualization-troubleshooting.md
│   ├── network-configuration.md
│   └── system-baseline.md
│
├── 02-system-administration/
│   ├── README.md
│   ├── process-and-service-management.md
│   ├── users-groups-and-permissions.md
│   ├── storage-and-filesystem-management.md
│   ├── package-and-file-management.md
│   ├── logging-and-log-analysis.md
│   └── scheduled-task-administration.md
│
├── 03-remote-administration/
│   ├── README.md
│   └── ssh-configuration-and-troubleshooting.md
│
├── 04-troubleshooting/
│   ├── README.md
│   ├── guided-practice/
│   │   └── README.md
│   └── completed-incidents/
│       ├── INC-001-external-connectivity-failure.md
│       ├── INC-002-shared-file-permission-failure.md
│       ├── INC-003-scheduled-task-failure.md
│       ├── INC-004-ssh-and-shared-file-failure.md
│       ├── INC-005-scheduled-log-update-failure.md
│       └── INC-006-application-logging-failure.md
│
└── documentation/
    ├── command-reference.md
    └── troubleshooting-methodology.md
```

### Server Deployment

- [Server Deployment Overview](01-server-deployment/)
- [Virtual Machine Deployment](01-server-deployment/virtual-machine-deployment.md)
- [Virtualization Troubleshooting](01-server-deployment/virtualization-troubleshooting.md)
- [Network Configuration](01-server-deployment/network-configuration.md)
- [System Baseline](01-server-deployment/system-baseline.md)

### System Administration

- [System Administration Overview](02-system-administration/)
- [Process & Service Management](02-system-administration/process-and-service-management.md)
- [Users, Groups & Permissions](02-system-administration/users-groups-and-permissions.md)
- [Storage & Filesystem Management](02-system-administration/storage-and-filesystem-management.md)
- [Package & File Management](02-system-administration/package-and-file-management.md)
- [Logging & Log Analysis](02-system-administration/logging-and-log-analysis.md)
- [Scheduled Task Administration](02-system-administration/scheduled-task-administration.md)

### Remote Administration

- [Remote Administration Overview](03-remote-administration/)
- [SSH Configuration & Troubleshooting](03-remote-administration/ssh-configuration-and-troubleshooting.md)

### Troubleshooting

- [Troubleshooting & Incident Resolution Overview](04-troubleshooting/)
- [Guided Troubleshooting Practice](04-troubleshooting/guided-practice/)
- [INC-001 — External Connectivity Failure](04-troubleshooting/completed-incidents/INC-001-external-connectivity-failure.md)
- [INC-002 — Shared File Permission Failure](04-troubleshooting/completed-incidents/INC-002-shared-file-permission-failure.md)
- [INC-003 — Scheduled Task Failure](04-troubleshooting/completed-incidents/INC-003-scheduled-task-failure.md)
- [INC-004 — SSH & Shared File Failure](04-troubleshooting/completed-incidents/INC-004-ssh-and-shared-file-failure.md)
- [INC-005 — Scheduled Log Update Failure](04-troubleshooting/completed-incidents/INC-005-scheduled-log-update-failure.md)
- [INC-006 — Application Logging Failure](04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md)

### Supporting Documentation

- [Linux Command Reference](documentation/command-reference.md)
- [Linux Troubleshooting Methodology](documentation/troubleshooting-methodology.md)
