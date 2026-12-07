# Linux System Administration & Troubleshooting

## Project Overview

A hands-on Linux infrastructure homelab focused on Ubuntu Server deployment, system administration, remote administration, structured troubleshooting, and independent technical problem-solving.

The project uses Ubuntu Server running in Oracle VirtualBox to develop practical Linux infrastructure and technical support skills within a controlled virtualized environment.

The primary focus is understanding system behavior, collecting diagnostic evidence, isolating technical faults, implementing targeted corrective actions, and verifying functionality.

The project demonstrates practical competencies relevant to Network Operations Center (NOC), Linux technical support, application support, infrastructure operations, and junior Linux system administration roles.

## Project Highlights

| Project Component | Scope |
|---|---|
| Linux infrastructure | Ubuntu Server 24.04 LTS and Oracle VirtualBox |
| Network administration | IPv4, DHCP, Netplan, routing, and DNS diagnostics |
| System administration | Processes, services, permissions, storage, packages, logs, and scheduled tasks |
| Remote administration | OpenSSH and NAT port forwarding |
| Foundational troubleshooting | 6 documented troubleshooting incidents |
| Guided troubleshooting | 6 scenarios comprising 21 individual exercises |
| Independent troubleshooting | 6 independently completed troubleshooting tickets |
| Technical documentation | 25 Markdown documents, including troubleshooting tickets and technical references |
| Operational security | Confidentiality, integrity, and availability considerations |

---

## 1. Independent Troubleshooting Tickets

Six troubleshooting tickets were independently completed between August 31 and September 2, 2026.

Each ticket documents a controlled technical problem involving symptom reproduction, diagnostic investigation, evidence collection, fault isolation, targeted remediation, and functional verification.

These investigations represent independently completed homelab activities rather than production support cases.

### Independent Troubleshooting Ticket Index

| Ticket | Technical Investigation | Completed |
|---|---|---|
| INC-001 | [External Connectivity Failure](04-troubleshooting/completed-incidents/INC-001-external-connectivity-failure.md) | August 31, 2026 |
| INC-002 | [Shared File Permission Failure](04-troubleshooting/completed-incidents/INC-002-shared-file-permission-failure.md) | August 31, 2026 |
| INC-003 | [Scheduled Task Failure](04-troubleshooting/completed-incidents/INC-003-scheduled-task-failure.md) | September 1, 2026 |
| INC-004 | [SSH & Shared File Failure](04-troubleshooting/completed-incidents/INC-004-ssh-and-shared-file-failure.md) | September 1, 2026 |
| INC-005 | [Scheduled Log Update Failure](04-troubleshooting/completed-incidents/INC-005-scheduled-log-update-failure.md) | September 2, 2026 |
| INC-006 | [Application Logging Failure](04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md) | September 2, 2026 |

### INC-001 — External Connectivity Failure

**Classification:** Independently completed troubleshooting ticket.

**Technical focus:** IPv4 routing and external network connectivity.

Investigated an external IPv4 connectivity failure involving a missing default route.

The Ubuntu Server retained its IPv4 address and directly connected subnet route. The VirtualBox NAT gateway remained reachable with 0% packet loss, while external connectivity testing returned `Network is unreachable`.

Restored the missing runtime default route:

```bash
sudo ip route add default via 10.0.2.2 dev enp0s3
```

**Verification:** The routing table was inspected, gateway connectivity was retested, and external IPv4 ICMP connectivity to `8.8.8.8` was restored.

**Verification boundary:** DNS functionality, persistent route configuration, post-reboot connectivity, and the underlying reason for the missing route were not independently established.

[View Complete INC-001 Troubleshooting Ticket](04-troubleshooting/completed-incidents/INC-001-external-connectivity-failure.md)

### INC-002 — Shared File Permission Failure

**Classification:** Independently completed troubleshooting ticket.

**Technical focus:** Linux identity, ownership, and file permissions.

Investigated a shared-file modification failure affecting the `junior1` account.

The affected account belonged to the intended `support` group, but the shared file lacked group write permission.

| Attribute | Before | After |
|---|---|---|
| File | `/tmp/shared-team.txt` | `/tmp/shared-team.txt` |
| Ownership | `root:support` | `root:support` |
| Permission mode | `0640` | `0660` |
| Group write access | Unavailable | Available |

Applied the targeted permission correction:

```bash
sudo chmod g+w /tmp/shared-team.txt
```

**Verification:** Successfully repeated the original file modification as `junior1` and verified the appended content.

The correction preserved the existing ownership and group membership while granting the required write access to eligible members of the owning group.

[View Complete INC-002 Troubleshooting Ticket](04-troubleshooting/completed-incidents/INC-002-shared-file-permission-failure.md)

### INC-003 — Scheduled Task Failure

**Classification:** Independently completed troubleshooting ticket.

**Technical focus:** Cron, service availability, and scheduled execution.

Investigated scheduled tasks that were no longer executing.

The investigation identified:

- Inactive cron service.
- No matching cron process.
- Disabled unit enablement.
- Journal evidence of clean service deactivation.

Restored the scheduler and corrected its enablement configuration:

```bash
sudo systemctl start cron
sudo systemctl enable cron
```

**Verification:** Cron activity, process availability, and enablement were verified. The original documentation also reports automatically generated timestamps during a scheduled test.

**Verification boundary:** The retained crontab example contains a leading comment marker. The exact installed active entry and post-reboot execution were not established.

[View Complete INC-003 Troubleshooting Ticket](04-troubleshooting/completed-incidents/INC-003-scheduled-task-failure.md)

### INC-004 — SSH & Shared File Failure

**Classification:** Independently completed troubleshooting ticket.

**Technical focus:** SSH availability and Linux file authorization.

Investigated two separately affected operations:

- Remote SSH connectivity.
- Shared-file modification.

The investigation identified inactive SSH service and socket conditions, together with insufficient group permissions on `/tmp/shared-team.txt`.

Restored the SSH components:

```bash
sudo systemctl start ssh.socket
sudo systemctl start ssh
```

Restored the required shared-file permissions:

```bash
sudo chmod g+r /tmp/shared-team.txt
sudo chmod g+w /tmp/shared-team.txt
```

The permission changes correspond to a derived progression from `0600` to `0640` and then `0660`.

**Verification:**

| Affected Operation | Verification Result |
|---|---|
| SSH service and socket | Restored |
| SSH listener | Verified |
| SSH configuration | Validated |
| Remote SSH login as `labadmin` | Successful |
| Shared-file modification as `junior1` | Successful |

**Verification boundary:** SSH authentication as `junior1` was not established. Startup configuration was inspected, but a corrective SSH enablement change and post-reboot verification were not documented.

[View Complete INC-004 Troubleshooting Ticket](04-troubleshooting/completed-incidents/INC-004-ssh-and-shared-file-failure.md)

### INC-005 — Scheduled Log Update Failure

**Classification:** Independently completed troubleshooting ticket.

**Technical focus:** Scheduler availability and destination-file ownership.

Investigated a scheduled logging workflow that was no longer updating its destination.

The investigation identified two contributing conditions:

- Inactive and disabled cron service.
- Incorrect ownership of the destination log file.

Restoring cron did not independently resolve the destination-access problem, requiring further investigation.

Corrected the scheduler state and destination ownership:

```bash
sudo systemctl start cron
sudo systemctl enable cron
sudo chown labadmin:labadmin /home/labadmin/support-lab/cron-test.log
sudo chmod 644 /home/labadmin/support-lab/cron-test.log
```

The ownership correction restored the intended owner's write access. The permission mode remained `0644`.

**Verification:** Cron was active and enabled, destination ownership was corrected, and a manual append successfully generated new verification content.

**Verification boundary:** The documented manual append establishes destination write functionality. Automatic scheduled execution following remediation was not independently established.

[View Complete INC-005 Troubleshooting Ticket](04-troubleshooting/completed-incidents/INC-005-scheduled-log-update-failure.md)

### INC-006 — Application Logging Failure

**Classification:** Independently completed troubleshooting ticket.

**Technical focus:** Directory ownership, inode exhaustion, and scheduled application logging.

Investigated a scheduled application logging failure involving multiple contributing technical conditions within `/mnt/ticket006`.

The investigation identified:

| Fault Condition | Corrective Action |
|---|---|
| Incorrect directory ownership | Corrected directory owner |
| Inode exhaustion | Removed disposable excessive files |
| Inactive cron service | Restored scheduler activity |

Filesystem diagnostics established that the filesystem retained available block capacity but had exhausted its available inodes.

| Filesystem Measurement | Documented Result |
|---|---|
| Filesystem capacity | Approximately 16M |
| Available capacity | Approximately 15M |
| Block utilization | Approximately 1% |
| Initial free inodes | 0 |
| Initial inode utilization | 100% |
| Post-cleanup inode utilization | Approximately 5% |

The investigation continued after each correction rather than assuming that recovery of one component restored the entire workflow.

**Verification:** The original documentation reports restored directory access, recovered inode availability, restored cron activity, scheduled application output, application log growth, new log entries, and verified cron enablement.

**Verification boundary:** A separate successful repetition of the original file-creation command was not retained. The exact filesystem implementation, scheduled command, and executing crontab account were not established. Cron enablement was verified rather than corrected.

Inode exhaustion explains the documented new-file creation failure but does not necessarily prevent appending to an existing regular file.

[View Complete INC-006 Troubleshooting Ticket](04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md)

### Independent Troubleshooting Competencies

| Ticket | Principal Competency |
|---|---|
| INC-001 | Layered network diagnostics and routing remediation |
| INC-002 | Affected-user investigation and targeted permission correction |
| INC-003 | Service recovery and scheduled task investigation |
| INC-004 | Independent verification of separate technical faults |
| INC-005 | Continued investigation after partial workflow recovery |
| INC-006 | Multi-fault storage, permissions, and scheduler troubleshooting |

### Scheduled Task Verification Comparison

| Ticket | Scheduler Recovery | Functional Output Evidence |
|---|---|---|
| INC-003 | Active and enabled | Automatic test timestamps reported |
| INC-005 | Active and enabled | Successful manual append |
| INC-006 | Active; enablement verified | Scheduled application output and log growth reported |

These distinctions demonstrate the importance of verifying actual workload functionality rather than relying exclusively on service state.

[View Complete Troubleshooting Portfolio](04-troubleshooting/)

---

## 2. Lab Environment & Infrastructure

### Host Environment

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 |
| Virtualization platform | Oracle VirtualBox 7.2.14 |
| Administrative interface | Windows PowerShell |
| Remote access client | OpenSSH client |

### Ubuntu Server Environment

| Component | Configuration |
|---|---|
| Virtual machine | Ubuntu-Server01 |
| Guest hostname | `ubuntu-server01` |
| Operating system | Ubuntu Server 24.04 LTS |
| Virtual CPU allocation | 2 vCPUs |
| Allocated memory | 3 GB |
| Virtual disk capacity | 30 GB |
| Storage configuration | LVM |
| Network mode | NAT |
| Network interface | `enp0s3` |
| Observed IPv4 address | `10.0.2.15/24` |
| IPv4 assignment | DHCP |
| Observed default gateway | `10.0.2.2` |
| Host SSH forwarding endpoint | `127.0.0.1:2222` |
| Guest SSH endpoint | `10.0.2.15:22` |

The guest IPv4 address represents the observed DHCP assignment within the controlled homelab environment.

The retained documentation does not establish whether a permanent DHCP reservation existed.

Ubuntu Server is identified as version 24.04 LTS because the exact point release is not consistently established in the original documentation.

### Infrastructure Architecture

```mermaid
flowchart TD
    A["Windows 10 Host"]
    B["Oracle VirtualBox"]
    C["VirtualBox NAT Network"]
    D["Ubuntu Server 24.04 LTS"]
    E["Linux Administration"]
    F["OpenSSH Server"]
    G["System Services and Cron"]
    H["LVM and Filesystems"]
    I["Windows PowerShell"]
    J["Host Loopback TCP 2222"]

    A --> B
    B --> C
    C --> D
    D --> E
    D --> F
    D --> G
    D --> H
    A --> I
    I --> J
    J -->|"NAT Port Forwarding"| C
```

### Administrative Accounts & Groups

| Account or Group | Purpose |
|---|---|
| `labadmin` | Primary administrative account |
| `junior1` | Testing account used in permission-related exercises |
| `linuxsupport` | Foundational shared-directory practice group |
| `support` | Guided and independent permission-related practice group |

The linuxsupport and support groups represent distinct exercise contexts.

---

## 3. Technologies & Technical Skills

### Technologies & Tools

| Technology | Application |
|---|---|
| Ubuntu Server | Linux infrastructure and system administration |
| Oracle VirtualBox | Virtual machine deployment and troubleshooting |
| Windows PowerShell | Host-side administration and connectivity testing |
| OpenSSH | Remote Linux administration |
| Netplan | Persistent network configuration |
| systemd | Service, socket, and enablement administration |
| APT and dpkg | Package management and verification |
| LVM | Logical storage inspection |
| cron | Scheduled task administration |
| systemd journal | Service and system log investigation |
| Linux CLI | Configuration, diagnostics, and administrative operations |

### Practical Technical Competencies

| Technical Domain | Demonstrated Competencies |
|---|---|
| Linux deployment | Ubuntu Server installation and configuration |
| Virtualization | Virtual machine configuration and startup troubleshooting |
| Networking | IPv4, DHCP, routing, gateway, and DNS diagnostics |
| Remote administration | SSH connectivity and NAT port forwarding |
| Process management | Process inspection, job control, and signals |
| Service management | Runtime state, service restoration, and enablement |
| Access control | Users, groups, ownership, permissions, and setgid inheritance |
| Storage inspection | Filesystem capacity, block devices, and LVM inspection |
| Package management | Package installation, verification, removal, and dependency-cleanup preview |
| File management | File creation, copying, moving, and controlled removal |
| Log investigation | Journal inspection, filtering, and live log observation |
| Scheduled tasks | Cron configuration, scheduled output, and service troubleshooting |
| Independent troubleshooting | Evidence collection, fault isolation, targeted remediation, and verification |
| Technical documentation | Structured troubleshooting tickets and technical references |

### Storage Troubleshooting Competencies

| Competency | Documented Context |
|---|---|
| Filesystem and LVM inspection | Foundational administration |
| Block-capacity exhaustion | Guided troubleshooting |
| Mount-state investigation | Guided troubleshooting |
| Inode exhaustion | Guided and independent troubleshooting |
| Multi-fault storage and scheduler recovery | Independent INC-006 |

The project distinguishes completed practical activities from guided procedures, supporting technical knowledge, and supplementary recommendations.

### Professional Relevance

The documented competencies are relevant to:

- Network Operations Center (NOC) Technician.
- Technical Support Engineer.
- Linux Support Engineer.
- Application Support Analyst.
- Linux Web Hosting Support.
- IT Infrastructure Support.
- Junior Linux System Administrator.

These competencies were developed through controlled homelab activities rather than production infrastructure employment.

---

## 4. Server Deployment & Configuration

The foundational deployment activities established the Ubuntu Server infrastructure used throughout the project.

### Technical Documentation

| Document | Technical Focus |
|---|---|
| [Virtual Machine Deployment](01-server-deployment/virtual-machine-deployment.md) | Ubuntu Server installation and virtual machine configuration |
| [Virtualization Troubleshooting](01-server-deployment/virtualization-troubleshooting.md) | Multi-vCPU boot failure and host virtualization investigation |
| [Network Configuration](01-server-deployment/network-configuration.md) | DHCP, Netplan, IPv4 routing, and connectivity verification |
| [System Baseline](01-server-deployment/system-baseline.md) | CPU, memory, process, filesystem, and LVM inspection |

### Deployment & Configuration Activities

- Ubuntu Server installation using an offline installation workaround.
- VirtualBox virtual machine configuration.
- Multi-vCPU startup troubleshooting.
- Separate VirtualBox Extension Pack mismatch investigation.
- Investigation of host virtualization settings and their interaction with WSL2.
- Restoration of successful two-vCPU operation.
- Network interface and IPv4 configuration.
- Persistent DHCP-based Netplan configuration.
- Routing and gateway verification.
- External IPv4 connectivity and DNS investigation.
- System resource and storage baseline inspection.

Successful external HTTPS access was also reported.

The exact original HTTPS command and response details were not retained.

The offline installation workaround does not establish the definitive cause of the original installer or package mirror failure.

The virtualization investigation established successful guest recovery but did not independently establish the exact final virtualization backend or every modified host setting.

### Storage Baseline

| Component | Approximate Observed Configuration |
|---|---|
| Virtual disk | 30 GB |
| LVM physical volume partition | 28 GB |
| Volume group | `ubuntu-vg` |
| Logical volume | `ubuntu-lv` |
| Logical volume capacity | 14 GB |
| Unallocated volume group capacity | 14 GB |

The reported values represent approximate documented storage observations.

Unallocated volume group capacity is distinct from available capacity within the mounted filesystem.

The LVM configuration was created during installation and subsequently inspected. Manual LVM provisioning or logical volume expansion was not established.

### Baseline Verification

The system baseline included inspection of:

- CPU allocation and utilization.
- Available memory.
- Swap usage.
- System load averages.
- Process states.
- CPU- and memory-consuming processes.
- Block devices.
- Mounted filesystem capacity.
- LVM physical volumes, volume groups, and logical volumes.

These activities represent system baseline inspection rather than formal performance benchmarking.

[View Server Deployment & Configuration](01-server-deployment/)

---

## 5. Linux System Administration

The foundational administration activities developed practical Linux command-line, service management, access-control, storage, logging, and scheduling competencies.

### Technical Documentation

| Document | Technical Focus |
|---|---|
| [Process & Service Management](02-system-administration/process-and-service-management.md) | Process inspection, job control, signals, and systemd |
| [Users, Groups & Permissions](02-system-administration/users-groups-and-permissions.md) | Identity, ownership, permission classes, and setgid |
| [Storage & Filesystem Management](02-system-administration/storage-and-filesystem-management.md) | Filesystem capacity, block devices, and LVM inspection |
| [Package & File Management](02-system-administration/package-and-file-management.md) | APT, package verification, and file operations |
| [Logging & Log Analysis](02-system-administration/logging-and-log-analysis.md) | Journal investigation, filtering, and live log observation |
| [Scheduled Task Administration](02-system-administration/scheduled-task-administration.md) | Cron configuration, execution verification, and cleanup |

### Process & Service Management

Practical activities included:

- Process identification using `ps` and `pgrep`.
- Resource inspection using `top`.
- Foreground and background job management.
- Controlled process termination using SIGTERM and SIGKILL in separate exercises.
- Service-state and process inspection.
- Controlled SSH service interruption and restoration.
- Service restart verification.
- Unit enablement inspection.
- Service journal investigation.

Runtime service activity, process availability, listener availability, and unit enablement represent distinct administrative conditions.

### Users, Groups & Permissions

The foundational permission exercise used:

- Administrative account: `labadmin`.
- Testing account: `junior1`.
- Shared group: `linuxsupport`.
- Shared directory: `/srv/linuxsupport`.

The investigation demonstrated that correcting group ownership alone did not restore the required write access.

The group write permission was subsequently corrected, and setgid inheritance was demonstrated through newly created files.

This foundational exercise is distinct from the independent shared-file investigations involving the `support` group and `/tmp/shared-team.txt`.

### Storage & Filesystem Management

The foundational storage activities included:

- Block-device inspection.
- Mounted filesystem capacity inspection.
- LVM physical volume inspection.
- Volume group inspection.
- Logical volume inspection.
- Interpretation of unallocated volume group capacity.

Guided and independent troubleshooting activities subsequently introduced filesystem capacity, inode exhaustion, and mount-state investigation.

### Package & File Management

The package-management exercise used the `tree` utility to demonstrate:

- Package discovery.
- Package installation.
- Package database verification.
- Executable and functional verification.
- Package removal.
- Dependency-cleanup preview.

The dependency-cleanup operation used:

```bash
sudo apt autoremove --dry-run
```

This preview did not establish actual dependency removal.

File-management activities included directory creation, file creation, copying, moving, backup-copy creation, and controlled removal.

Creation of a backup copy does not independently establish successful backup restoration or a complete recovery workflow.

### Logging & Log Analysis

The logging activities included:

- System and service journal inspection.
- Historical error investigation.
- Text filtering and file navigation.
- Recent log inspection.
- Live application log observation.
- Controlled generation of a simulated application error.

The simulated application log message was:

```text
ERROR Web service health check failed
```

This message was intentionally generated for the exercise rather than observed during an actual web-service outage.

### Scheduled Task Administration

The foundational cron exercise included an active scheduled test:

```cron
* * * * * date >> /home/labadmin/support-lab/cron-test.log
```

The original documentation reports:

- Cron service activity and enablement inspection.
- Scheduled test configuration.
- Automatically generated timestamps.
- Removal of the scheduled test entry.
- Verification that the existing log remained.
- No additional timestamps during the subsequent observation period.

This foundational exercise is separate from the verification evidence retained in INC-003, INC-005, and INC-006.

[View Linux System Administration](02-system-administration/)

---

## 6. Remote Administration

The remote administration activities established and investigated SSH connectivity between the Windows host and Ubuntu Server.

### SSH Connectivity Architecture

```mermaid
flowchart TD
    A["Windows PowerShell"]
    B["OpenSSH Client"]
    C["127.0.0.1:2222"]
    D["VirtualBox NAT Port Forwarding"]
    E["10.0.2.15:22"]
    F["OpenSSH Server"]
    G["Remote Session as labadmin"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
```

### SSH Port Forwarding

| Configuration | Value |
|---|---|
| Protocol | TCP |
| Host forwarding address | `127.0.0.1` |
| Host forwarding port | `2222` |
| Guest IPv4 address | `10.0.2.15` |
| Guest SSH port | `22` |

The host forwarding port is distinct from the guest SSH service port.

The documented loopback forwarding configuration represents host-local access rather than an intentionally internet-facing SSH deployment.

### Remote Access Investigation

The foundational SSH investigation encountered an initial connection refusal.

The investigation included:

```powershell
Test-NetConnection 127.0.0.1 -Port 2222
```

```bash
systemctl is-active ssh
sudo ss -tlnp | grep :22
```

The connection was subsequently retried using verbose SSH diagnostics:

```powershell
ssh -v -p 2222 labadmin@127.0.0.1
```

The original documentation reports successful TCP connectivity, an active SSH service, an available guest SSH listener, and successful remote authentication during the retry.

The definitive cause of the initial connection refusal and a specific corrective action responsible for recovery were not established.

### Remote Administration Competencies

- Host-side TCP connectivity testing.
- Guest-side SSH service inspection.
- TCP listener investigation.
- Verbose SSH diagnostics.
- Remote hostname and execution identity verification.
- Local and remote session identification.
- SSH connection-variable inspection.
- TCP connection inspection.
- Simultaneous SSH sessions.
- Remote application log observation.

The remote logging exercise used one SSH session to observe a log file while another appended a simulated application error.

The newly appended message was observed in the monitoring session.

The documented activities establish practical SSH connectivity and remote administration experience.

SSH key-based authentication implementation, completed SCP or rsync workflows, and comprehensive SSH security hardening were not independently established.

[View Remote Administration](03-remote-administration/)

[View SSH Configuration & Troubleshooting](03-remote-administration/ssh-configuration-and-troubleshooting.md)

---

## 7. Guided Troubleshooting Practice

The project contains foundational troubleshooting activities, guided troubleshooting practice, and independently completed troubleshooting tickets.

These classifications represent distinct practical learning and investigation contexts.

### Foundational Troubleshooting Incidents

The original primary lab documentation identifies six foundational troubleshooting incidents.

| Foundational Incident | Technical Investigation |
|---|---|
| Ubuntu Installer / Package Mirror Failure | Installation and package retrieval |
| Missing Persistent Network Configuration | Network interface and Netplan |
| VirtualBox Multi-vCPU Boot Failure | Virtualization and guest startup |
| Controlled SSH Service Outage | Service interruption and restoration |
| SSH Connection Refused | Remote connectivity and SSH diagnostics |
| Permission Denied — Two-Stage Root Cause | Group ownership and write permissions |

These incidents are embedded within the original deployment and administration activities.

They are not additional independently completed troubleshooting tickets.

### Guided Practice Inventory

| Guided Scenario | Individual Exercises |
|---|---:|
| SSH troubleshooting | 3 |
| Network connectivity troubleshooting | 5 |
| Services, processes, and systemd troubleshooting | 4 |
| Users, groups, and permissions troubleshooting | 3 |
| Storage and filesystem troubleshooting | 3 |
| Logs and incident investigation | 3 |
| **Total** | **21** |

The guided collection contains six scenarios comprising 21 individual troubleshooting exercises.

### Guided Exercise Coverage

| Scenario | Exercises |
|---|---|
| SSH | Inactive service/socket, incorrect destination port, authentication failure |
| Networking | Interface down, missing IPv4 address, missing default route, DNS failure, NOC-style network investigation |
| Services and processes | Stopped service, disabled service, invalid service configuration, excessive CPU consumption |
| Permissions | Incorrect ownership, incorrect permissions, missing group membership |
| Storage | Block-capacity exhaustion, inode exhaustion, missing filesystem mount |
| Logs | Failed SSH authentication, historical service failure, system-wide log investigation |

### Guided Storage Environment

The guided storage exercises use a disposable file-backed filesystem.

| Component | Configuration |
|---|---|
| Backing file | `/tmp/storage-lab.img` |
| Backing file size | 100 MiB |
| Filesystem type | ext4 |
| Mount location | `/mnt/storage-lab` |
| Storage implementation | File-backed loop device |

This environment is distinct from `/mnt/ticket006`, which was used during independent ticket INC-006.

The exact filesystem type and storage implementation of INC-006 were not established.

Recommended storage-operation safeguards include verifying the intended mountpoint, confirming disposable file targets, reviewing deletion patterns, and preventing unintended modifications to the underlying filesystem.

### Guided Practice Scope

The guided documentation describes controlled fault conditions, diagnostic procedures, corrective actions, and expected verification results.

It is not presented as a complete raw execution transcript establishing every documented result.

The six guided scenarios and their 21 exercises are not counted as additional independent troubleshooting tickets.

[View Guided Troubleshooting Practice](04-troubleshooting/guided-practice/)

---

## 8. Structured Troubleshooting Methodology

The project emphasizes evidence-driven troubleshooting rather than immediate restarts, broad configuration changes, or unsupported assumptions.

**Inspect → Understand → Act → Verify**

### Core Troubleshooting Standard

1. Reproduce the reported problem.
2. Capture the exact observed symptom.
3. Collect relevant diagnostic evidence.
4. Isolate the affected technical layer.
5. Implement the minimum required corrective action.
6. Retest the original affected operation.
7. Verify functionality and persistence where required.

Technical findings and verification limitations are subsequently documented.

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

The workflow represents general troubleshooting guidance rather than a verbatim execution sequence for every ticket.

### Core Troubleshooting Principles

- Verify the affected system, account, resource, and operation.
- Collect evidence before modifying the environment.
- Investigate technical dependencies in a logical order.
- Distinguish observed symptoms from supported fault conditions.
- Apply the smallest justified corrective action.
- Retest using the appropriate execution identity.
- Distinguish component activity from complete functional recovery.
- Distinguish manual output from automatic scheduled execution.
- Continue investigating when additional faults remain.
- Verify persistence when required and safe.
- Document unresolved conditions and escalate when necessary.

### Functional Verification Examples

| Technical Condition | Functional Verification |
|---|---|
| Network routing failure | Retest connectivity to the intended destination |
| File permission failure | Repeat the affected operation as the intended user |
| SSH availability failure | Establish the intended remote SSH session |
| Scheduled task failure | Observe actual scheduled output |
| Inode exhaustion | Verify recovered inode availability and required file creation |
| Application logging failure | Inspect newly generated application output |

A successful administrative command does not independently establish successful functional recovery.

The individual troubleshooting tickets identify the verification steps actually documented.

[View Linux Troubleshooting Methodology](documentation/troubleshooting-methodology.md)

---

## 9. Confidentiality, Integrity & Availability

The project reinforces security-aware operational practices relevant to Linux administration and infrastructure troubleshooting.

| Security Principle | Operational Considerations |
|---|---|
| Confidentiality | Protect credentials and authentication material, restrict unauthorized access, apply appropriate permissions, and review diagnostic information before publication |
| Integrity | Verify administrative targets, preserve relevant evidence, validate configuration changes, and apply targeted corrective actions |
| Availability | Maintain appropriate recovery access, avoid unnecessary disruption, investigate resource availability, and verify required functionality |

### Practical Security-Aware Administration

Relevant examples from the documented activities include:

- Host-local SSH port forwarding.
- Targeted group permission restoration.
- File and directory ownership investigation.
- Avoidance of unnecessary permission expansion.
- SSH configuration validation.
- Service and scheduler availability investigation.
- Controlled filesystem resource recovery.
- Functional verification following corrective actions.

### Recommended Operational Safeguards

- Verify the intended SSH server identity.
- Protect administrative credentials and private authentication material.
- Preserve appropriate configuration backups.
- Verify storage targets before destructive operations.
- Review log and diagnostic content before external publication.
- Consider the effect of service changes on existing remote sessions.
- Document observed results and evidence limitations accurately.

These safeguards represent supporting operational security principles and supplementary recommendations unless their implementation is specifically documented.

The project is not presented as a comprehensive Linux security-hardening, enterprise monitoring, or production security incident response deployment.

---

## 10. Documentation, Evidence & Project Status

### Supporting Documentation

| Reference | Purpose |
|---|---|
| [Linux Command Reference](documentation/command-reference.md) | Linux administration and diagnostic command syntax |
| [Linux Troubleshooting Methodology](documentation/troubleshooting-methodology.md) | Structured investigation, fault isolation, and functional verification |

### Original Documentation Sources

The repository is based on six original Homelab 1 documents:

- Lab-1 Primary Lab Document.
- Lab-1 Linux Command Reference.
- Lab-1 Linux Concepts, Command Understanding & Extensions.
- Lab-1 Guided Practice Scenarios.
- Lab-1 Troubleshooting-Scenarios-Portfolio-REVISED.
- Lab-1 Linux Troubleshooting Quick Reference & Decision Guide.

The primary lab document establishes the foundational deployment and administration activities.

The supporting documents provide technical explanations, command references, guided troubleshooting procedures, independent troubleshooting tickets, and structured diagnostic guidance.

### Evidence & Scope

The principal evidence consists of documented commands, reported observations, and verification results.

The documentation distinguishes:

- Documented command execution.
- Reported observations and results.
- Independently completed troubleshooting tickets.
- Guided procedures and expected results.
- Derived technical findings.
- Reconstructed command examples.
- Supplementary diagnostic recommendations.
- Verification limitations.

Architecture diagrams and troubleshooting workflows are explanatory representations rather than original terminal captures.

The portfolio relies on documented practical observations and troubleshooting ticket documentation rather than a dedicated screenshot evidence collection.

Individual technical documents identify applicable limitations, including incomplete historical root-cause attribution, unverified persistence, and distinctions between manual and automatic workload execution.

The project represents controlled homelab experience rather than professional production infrastructure administration.

### Project Status

| Project Component | Status |
|---|---|
| Ubuntu Server deployment and configuration | Completed |
| Foundational Linux system administration | Completed |
| SSH remote administration | Completed |
| Foundational troubleshooting incidents | 6 documented |
| Guided troubleshooting scenarios | 6 documented |
| Individual guided troubleshooting exercises | 21 documented |
| Independent troubleshooting tickets | 6 independently completed |
| Independent troubleshooting ticket documentation | Prepared |
| Supporting technical references | Prepared |
| Repository Markdown documentation | 25 documents prepared |
| Final repository verification | Pending |

**Project classification:** Foundational Linux Infrastructure Administration, Guided Troubleshooting Practice, and Independently Completed Troubleshooting Tickets.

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

- [Troubleshooting Portfolio Overview](04-troubleshooting/)
- [Guided Troubleshooting Practice](04-troubleshooting/guided-practice/)
- [Independently Completed Troubleshooting Tickets](04-troubleshooting/completed-incidents/)
- [INC-001 — External Connectivity Failure](04-troubleshooting/completed-incidents/INC-001-external-connectivity-failure.md)
- [INC-002 — Shared File Permission Failure](04-troubleshooting/completed-incidents/INC-002-shared-file-permission-failure.md)
- [INC-003 — Scheduled Task Failure](04-troubleshooting/completed-incidents/INC-003-scheduled-task-failure.md)
- [INC-004 — SSH & Shared File Failure](04-troubleshooting/completed-incidents/INC-004-ssh-and-shared-file-failure.md)
- [INC-005 — Scheduled Log Update Failure](04-troubleshooting/completed-incidents/INC-005-scheduled-log-update-failure.md)
- [INC-006 — Application Logging Failure](04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md)

### Supporting Documentation

- [Linux Command Reference](documentation/command-reference.md)
- [Linux Troubleshooting Methodology](documentation/troubleshooting-methodology.md)
