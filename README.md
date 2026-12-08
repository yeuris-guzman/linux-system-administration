# Linux System Administration & Troubleshooting

## Project Overview

A hands-on Linux infrastructure homelab focused on Ubuntu Server deployment, system administration, remote administration, structured troubleshooting, and independent technical problem-solving.

The project uses Ubuntu Server running in Oracle VirtualBox to develop practical Linux infrastructure and technical support skills within a controlled virtualized environment.

The primary focus is understanding system behavior, collecting diagnostic evidence, isolating technical faults, implementing targeted corrective actions, and verifying functionality.

This project demonstrates practical competencies relevant to Network Operations Center (NOC), Linux technical support, application support, infrastructure operations, and junior Linux system administration roles.

---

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
| Multi-fault troubleshooting | 3 independent investigations involving multiple fault conditions |
| Technical documentation | 26 Markdown documents, including 7 READMEs |
| Operational security | Confidentiality, integrity, and availability considerations |

---

## Quick Navigation

| Project Section | Description |
|---|---|
| [Independently Completed Troubleshooting Tickets](04-troubleshooting/completed-incidents/README.md) | Six independent technical investigations |
| [Server Deployment & Configuration](01-server-deployment/README.md) | Virtual machine deployment, networking, and system baseline |
| [System Administration](02-system-administration/README.md) | Linux services, permissions, storage, packages, scheduling, and logs |
| [Remote Administration](03-remote-administration/README.md) | SSH configuration, connectivity, and remote diagnostics |
| [Troubleshooting Portfolio](04-troubleshooting/README.md) | Foundational, guided, and independent troubleshooting |
| [Guided Troubleshooting Practice](04-troubleshooting/guided-practice/README.md) | Six guided scenarios containing 21 exercises |
| [Linux Command Reference](documentation/command-reference.md) | Linux administration and diagnostic commands |
| [Troubleshooting Methodology](documentation/troubleshooting-methodology.md) | Structured investigation and functional verification |

---

## 1. Independent Troubleshooting Portfolio

Six troubleshooting tickets were independently completed between August 31 and September 2, 2026.

Each ticket documents a controlled technical problem involving diagnostic investigation, evidence collection, fault isolation, targeted remediation, and functional verification.

These investigations demonstrate the independent application of Linux administration and troubleshooting knowledge.

They represent controlled homelab activities rather than production support cases.

### Independent Troubleshooting Ticket Index

| Ticket | Technical Investigation |
|---|---|
| [INC-001 — External Connectivity Failure](04-troubleshooting/completed-incidents/INC-001-external-connectivity-failure.md) | IPv4 routing and external connectivity |
| [INC-002 — Shared File Permission Failure](04-troubleshooting/completed-incidents/INC-002-shared-file-permission-failure.md) | Linux permissions and access control |
| [INC-003 — Scheduled Task Failure](04-troubleshooting/completed-incidents/INC-003-scheduled-task-failure.md) | Cron service and scheduled execution |
| [INC-004 — SSH & Shared File Failure](04-troubleshooting/completed-incidents/INC-004-ssh-and-shared-file-failure.md) | SSH availability and filesystem permissions |
| [INC-005 — Scheduled Log Update Failure](04-troubleshooting/completed-incidents/INC-005-scheduled-log-update-failure.md) | Scheduler availability and destination ownership |
| [INC-006 — Application Logging Failure](04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md) | Inode exhaustion, directory ownership, and scheduling |

[View Complete Independent Troubleshooting Portfolio](04-troubleshooting/completed-incidents/README.md)

---

### INC-001 — External Connectivity Failure

**Completion date:** August 31, 2026.

**Technical focus:** IPv4 routing and external network connectivity.

Investigated an external IPv4 connectivity failure involving a missing default route.

The Ubuntu Server retained its IPv4 address and directly connected subnet route. The VirtualBox NAT gateway remained reachable, while external connectivity testing returned:

```text
Network is unreachable
```

Restored the missing runtime default route:

```bash
sudo ip route add default via 10.0.2.2 dev enp0s3
```

**Verification:**

- Inspected the resulting routing table.
- Retested gateway connectivity.
- Verified external IPv4 ICMP connectivity to `8.8.8.8`.

**Outcome:** Runtime external IPv4 connectivity restored.

**Skills demonstrated:** Network configuration inspection, routing table interpretation, default gateway troubleshooting, and connectivity verification.

**Verification limitation:** Persistent route configuration, DNS functionality, and post-reboot connectivity were not independently established.

[View Complete INC-001 Ticket](04-troubleshooting/completed-incidents/INC-001-external-connectivity-failure.md)

---

### INC-002 — Shared File Permission Failure

**Completion date:** August 31, 2026.

**Technical focus:** Linux identity, ownership, and filesystem permissions.

Investigated a shared-file modification failure affecting the `junior1` account.

The affected account belonged to the intended `support` group, but the shared file lacked group write permission.

| Attribute | Before | After |
|---|---|---|
| Ownership | `root:support` | `root:support` |
| Permission mode | `0640` | `0660` |
| Group write access | Unavailable | Available |

Applied a targeted permission correction:

```bash
sudo chmod g+w /tmp/shared-team.txt
```

**Verification:** Successfully repeated the original file modification as `junior1` and verified the appended content.

**Outcome:** Shared-file modification restored.

**Skills demonstrated:** User identity verification, group membership analysis, filesystem permissions, and targeted access-control remediation.

The correction preserved the existing ownership and group membership while granting the required write access to eligible members of the owning group.

[View Complete INC-002 Ticket](04-troubleshooting/completed-incidents/INC-002-shared-file-permission-failure.md)

---

### INC-003 — Scheduled Task Failure

**Completion date:** September 1, 2026.

**Technical focus:** Cron, service availability, and scheduled execution.

Investigated a scheduled task that was no longer generating its expected output.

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

**Verification:**

- Verified active cron service.
- Verified process availability.
- Verified startup enablement.
- Observed scheduled timestamps as reported in the original documentation.

**Outcome:** Scheduler restored, with automatic scheduled output reported.

**Skills demonstrated:** Systemd service administration, process inspection, cron troubleshooting, journal investigation, and scheduled output verification.

**Verification limitation:** The exact installed active crontab entry and post-reboot execution were not established. The retained crontab example contains a leading comment marker.

[View Complete INC-003 Ticket](04-troubleshooting/completed-incidents/INC-003-scheduled-task-failure.md)

---

### INC-004 — SSH & Shared File Failure

**Completion date:** September 1, 2026.

**Technical focus:** SSH availability, Linux file authorization, and multi-fault troubleshooting.

Investigated two separately affected operations:

- Remote SSH connectivity.
- Shared-file modification.

The investigation identified inactive SSH service and socket conditions, together with insufficient group permissions on `/tmp/shared-team.txt`.

Restored SSH socket and service operation:

```bash
sudo systemctl start ssh.socket
sudo systemctl start ssh
```

Restored the required shared-file group permissions:

```bash
sudo chmod g+r /tmp/shared-team.txt
sudo chmod g+w /tmp/shared-team.txt
```

The permission changes correspond to a derived progression from `0600` to `0640` and then `0660`.

### Functional Verification

| Affected Operation | Verification Result |
|---|---|
| SSH service and socket | Restored |
| SSH listener | Verified |
| SSH configuration | Validated |
| Remote SSH login as `labadmin` | Successful |
| Shared-file modification as `junior1` | Successful |

**Outcome:** SSH access and shared-file modification restored within the tested scope.

**Skills demonstrated:** Independent multi-fault investigation, SSH service and socket administration, TCP listener diagnostics, remote access verification, and Linux permissions.

**Verification limitation:** SSH authentication as `junior1` was not separately established. A corrective SSH enablement change and post-reboot verification were not documented.

[View Complete INC-004 Ticket](04-troubleshooting/completed-incidents/INC-004-ssh-and-shared-file-failure.md)

---

### INC-005 — Scheduled Log Update Failure

**Completion date:** September 2, 2026.

**Technical focus:** Scheduler availability, destination ownership, and multi-component troubleshooting.

Investigated a scheduled logging workflow that was no longer updating its destination.

The investigation identified:

- Inactive cron service.
- Disabled cron startup configuration.
- Incorrect ownership of the destination log file.

Restoring cron did not independently resolve the destination-access problem, requiring further investigation.

Restored scheduler operation:

```bash
sudo systemctl start cron
sudo systemctl enable cron
```

Corrected destination ownership and established the intended permission mode:

```bash
sudo chown labadmin:labadmin \
  /home/labadmin/support-lab/cron-test.log

sudo chmod 644 \
  /home/labadmin/support-lab/cron-test.log
```

The ownership correction restored the intended owner's write access. The permission mode remained `0644`.

**Verification:**

- Verified active cron service.
- Verified startup enablement.
- Corrected destination ownership.
- Successfully appended verification content manually.
- Inspected the resulting log contents.

**Outcome:** Scheduler recovery and manual destination writing verified.

**Skills demonstrated:** Multi-component troubleshooting, cron administration, service enablement, ownership analysis, permission interpretation, and log output verification.

**Verification limitation:** Automatic scheduled execution following remediation was not independently established. Successful manual log writing does not establish successful automatic scheduled execution.

[View Complete INC-005 Ticket](04-troubleshooting/completed-incidents/INC-005-scheduled-log-update-failure.md)

---

### INC-006 — Application Logging Failure

**Completion date:** September 2, 2026.

**Technical focus:** Directory ownership, inode exhaustion, scheduled application logging, and multi-fault troubleshooting.

Investigated a scheduled application logging failure involving multiple contributing technical conditions within:

`/mnt/ticket006`

The investigation identified three separate fault conditions.

| Fault Condition | Corrective Action |
|---|---|
| Incorrect directory ownership | Corrected directory owner |
| Filesystem inode exhaustion | Removed disposable excessive files |
| Inactive cron service | Restored scheduler operation |

Attempts to create additional files returned:

```text
No space left on device
```

Filesystem diagnostics included:

```bash
df -h /mnt/ticket006
df -i /mnt/ticket006
```

### Documented Filesystem Measurements

| Measurement | Reported Result |
|---|---|
| Filesystem capacity | Approximately 16M |
| Available capacity | Approximately 15M |
| Data-block utilization | Approximately 1% |
| Initial free inodes | 0 |
| Initial inode utilization | 100% |
| Inode utilization after cleanup | Approximately 5% |

The filesystem retained available data-block capacity but had exhausted its available inodes.

This established inode exhaustion as the cause of the documented new-file creation failure rather than ordinary data-block exhaustion.

### Multi-Fault Troubleshooting Progression

```mermaid
flowchart TD
    A["Application Logging Failure"]
    B["Investigate Directory Ownership"]
    C["Correct Directory Ownership"]
    D["File Creation Still Fails"]
    E["Inspect Blocks and Inodes"]
    F["Identify Inode Exhaustion"]
    G["Recover Available Inodes"]
    H["Investigate Scheduled Execution"]
    I["Identify Inactive Cron"]
    J["Restore Cron Operation"]
    K["Verify Application Log Output"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> K
```

**Verification:**

- Directory access reported restored.
- Inode availability recovered.
- Cron service and process activity verified.
- Cron startup enablement verified.
- New scheduled application log output reported.

**Outcome:** Multi-fault recovery completed, with scheduled application output reported restored.

**Skills demonstrated:** Independent multi-fault investigation, filesystem ownership, storage diagnostics, inode analysis, controlled cleanup, cron troubleshooting, and application log verification.

**Verification limitations:**

- A separate successful repetition of the original file-creation test was not retained.
- The exact scheduled command and executing account were not retained.
- The underlying filesystem implementation was not established.
- Cron enablement was verified rather than corrected.
- Post-reboot execution was not established.

Inode exhaustion prevents allocation of additional inodes. It does not necessarily prevent appending to an existing file when sufficient data-block capacity and applicable write permissions remain available.

[View Complete INC-006 Ticket](04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md)

---

## 2. Independent Troubleshooting Outcomes

| Ticket | Principal Verification Outcome |
|---|---|
| INC-001 | External IPv4 connectivity restored |
| INC-002 | Shared-file modification verified |
| INC-003 | Scheduler restored; automatic output reported |
| INC-004 | SSH and file modification restored within tested scope |
| INC-005 | Scheduler recovery and manual log writing verified |
| INC-006 | Multi-fault recovery and scheduled output reported |

### Technical Competency Matrix

| Competency | Applicable Tickets |
|---|---|
| IPv4 networking and routing | INC-001 |
| Network connectivity diagnostics | INC-001, INC-004 |
| User and group identity inspection | INC-002, INC-004 |
| Ownership and permission troubleshooting | INC-002, INC-004, INC-005, INC-006 |
| Systemd service administration | INC-003, INC-004, INC-005, INC-006 |
| SSH service and socket administration | INC-004 |
| Cron and scheduled task administration | INC-003, INC-005, INC-006 |
| Filesystem capacity and inode analysis | INC-006 |
| Application logging | INC-005, INC-006 |
| Multi-fault troubleshooting | INC-004, INC-005, INC-006 |
| Structured technical documentation | All six tickets |

**Independent troubleshooting completion: 6 of 6 tickets.**

Independent completion describes how the investigations were performed. It does not imply that every possible functional, account-specific, or persistence verification was completed.

---

## 3. Lab Environment

### Host Environment

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 |
| Virtualization platform | Oracle VirtualBox 7.2.14 |
| Administrative interface | Windows PowerShell |
| Remote access client | OpenSSH |

### Guest Environment

| Component | Configuration |
|---|---|
| Virtual machine | Ubuntu-Server01 |
| Guest hostname | `ubuntu-server01` |
| Operating system | Ubuntu Server 24.04 LTS |
| Virtual CPU allocation | 2 vCPUs |
| Allocated memory | 3 GB RAM |
| Virtual disk capacity | 30 GB |
| Storage configuration | LVM |
| Network mode | VirtualBox NAT |
| Network interface | `enp0s3` |
| Observed IPv4 address | `10.0.2.15/24` |
| IPv4 address assignment | DHCP |
| Observed default gateway | `10.0.2.2` |
| Guest SSH port | TCP 22 |
| Host SSH forwarding endpoint | `127.0.0.1:2222` |

The guest IPv4 address represents the observed DHCP assignment rather than a manually configured static address.

### Infrastructure Architecture

```mermaid
flowchart TD
    A["Windows 10 Host"]
    B["Oracle VirtualBox"]
    C["VirtualBox NAT Network"]
    D["Ubuntu Server 24.04 LTS"]
    E["enp0s3 - DHCP IPv4"]
    F["OpenSSH Server"]
    G["Linux System Services"]
    H["Cron and Application Logs"]
    I["LVM and Filesystem Storage"]

    A --> B
    B --> C
    C --> D
    D --> E
    D --> F
    D --> G
    D --> H
    D --> I
```

The diagram represents the documented foundational lab architecture.

### Administrative Accounts & Groups

| Account or Group | Purpose |
|---|---|
| `labadmin` | Primary administrative account |
| `junior1` | Permission-testing account |
| `linuxsupport` | Foundational shared-directory administration |
| `support` | Guided and independent permission exercises |

The `linuxsupport` and `support` groups represent distinct practical exercise contexts.

---

## 4. Technologies & Tools

### Operating Systems and Virtualization

| Technology | Application |
|---|---|
| Ubuntu Server | Linux infrastructure administration |
| Windows 10 | Host operating system |
| Oracle VirtualBox | Virtual machine deployment |
| VirtualBox NAT | Guest network connectivity |
| NAT port forwarding | Host-to-guest SSH access |

### Networking and Remote Administration

| Technology | Application |
|---|---|
| IPv4 | Network addressing and connectivity |
| DHCP | Automatic IPv4 configuration |
| DNS | Hostname resolution |
| Netplan | Persistent Linux network configuration |
| ICMP | IP reachability testing |
| TCP | Transport-layer connectivity |
| OpenSSH | Secure remote administration |
| Windows PowerShell | Host-side administration and diagnostics |

### Linux System Administration

| Technology | Application |
|---|---|
| Linux CLI | Command-line administration |
| systemd | Service and socket administration |
| journald | System and service log investigation |
| APT | Package management |
| LVM | Logical storage management |
| ext4 | Guided filesystem troubleshooting |
| cron | Scheduled task execution |
| Bash | Shell commands and command redirection |

The guided ext4 storage environment is separate from the storage environment used in independent INC-006.

---

## 5. Server Deployment & Configuration

The foundational infrastructure activities established an operational Ubuntu Server virtual machine for subsequent administration and troubleshooting exercises.

### Virtual Machine Deployment

- Ubuntu Server installation.
- Virtual machine resource allocation.
- Virtual disk configuration.
- LVM storage configuration.
- VirtualBox NAT networking.
- Guest operating system verification.
- System baseline documentation.

### Virtualization Troubleshooting

The deployment activities included investigation of:

- Ubuntu installer and package retrieval failures.
- VirtualBox multi-vCPU startup failures.
- Host virtualization configuration dependencies.
- VirtualBox Extension Pack compatibility.

The virtual machine was ultimately operational with two virtual CPUs.

The exact underlying cause of every historical virtualization failure was not conclusively established.

### Linux Network Configuration

The networking activities included:

- Interface-state inspection.
- IPv4 addressing verification.
- DHCP configuration.
- Default gateway inspection.
- Routing table analysis.
- DNS resolution testing.
- Persistent Netplan configuration.
- Connectivity verification.

Representative diagnostic commands:

```bash
ip addr
ip link
ip route
resolvectl status
```

Netplan configuration was used to establish persistent network settings.

Runtime network changes and persistent network configuration were treated as separate verification requirements.

### System Baseline

The system baseline activities documented:

- Operating system and hostname.
- CPU and memory allocation.
- Virtual disk and filesystem configuration.
- Network interface and addressing.
- Routing information.
- System resource availability.

### Supporting Documentation

- [Server Deployment Overview](01-server-deployment/README.md)
- [Virtual Machine Deployment](01-server-deployment/virtual-machine-deployment.md)
- [Virtualization Troubleshooting](01-server-deployment/virtualization-troubleshooting.md)
- [Network Configuration](01-server-deployment/network-configuration.md)
- [System Baseline](01-server-deployment/system-baseline.md)

---

## 6. Linux System Administration

The foundational system administration activities established practical knowledge of Linux operating system behavior and administrative workflows.

### Process & Service Management

- Running process inspection.
- Process identification.
- System resource monitoring.
- Systemd service-state inspection.
- Controlled service interruption and restoration.
- Service restart and startup configuration.
- Service journal investigation.
- SSH service and socket diagnostics.

Representative commands:

```bash
ps aux
pgrep -a sshd
systemctl status ssh
systemctl is-active ssh
systemctl is-enabled ssh
journalctl -u ssh
```

Runtime service activity and startup enablement were evaluated as separate properties.

### Users, Groups & Permissions

- User account administration.
- Group administration.
- Supplementary group membership.
- File and directory ownership.
- Symbolic and numerical permissions.
- Shared-directory access.
- Permission-denied investigation.
- User-specific functional verification.

Representative commands:

```bash
id
getent group
ls -l
ls -ld
chmod
chown
chgrp
```

The activities reinforce targeted permission changes rather than unnecessary unrestricted access.

### Storage & Filesystem Management

- Block device inspection.
- Filesystem capacity analysis.
- Directory storage consumption.
- LVM storage interpretation.
- Filesystem mount inspection.
- Inode utilization analysis.
- Controlled storage troubleshooting.

Representative commands:

```bash
lsblk
df -h
df -i
du -sh
findmnt
```

Filesystem data-block capacity and inode availability represent separate resource measurements.

### Package & File Management

- APT package management.
- Package information inspection.
- Package installation and updates.
- File and directory operations.
- File copying and movement.
- File searching.
- Text filtering.
- Shell redirection.

Representative commands:

```bash
apt
dpkg
cp
mv
mkdir
find
grep
```

### Logging & Log Analysis

- System journal inspection.
- Service-specific journal investigation.
- Current and historical event analysis.
- Application log inspection.
- Text-based log filtering.
- Live log monitoring.
- Controlled application event generation.

Representative commands:

```bash
journalctl
journalctl -b
journalctl -u ssh
grep
tail
tail -f
```

Text matching and journal priority filtering represent different log investigation methods.

### Scheduled Task Administration

- Cron service administration.
- User crontab inspection.
- Scheduled command configuration.
- Scheduler process verification.
- Scheduled output investigation.
- Startup enablement inspection.
- Destination ownership and permission troubleshooting.

Representative commands:

```bash
crontab -l
crontab -e
systemctl status cron
systemctl is-enabled cron
journalctl -u cron
```

Scheduler availability, destination write access, and successful automatic execution must be verified separately.

### Supporting Documentation

- [System Administration Overview](02-system-administration/README.md)
- [Process & Service Management](02-system-administration/process-and-service-management.md)
- [Users, Groups & Permissions](02-system-administration/users-groups-and-permissions.md)
- [Storage & Filesystem Management](02-system-administration/storage-and-filesystem-management.md)
- [Package & File Management](02-system-administration/package-and-file-management.md)
- [Logging & Log Analysis](02-system-administration/logging-and-log-analysis.md)
- [Scheduled Task Administration](02-system-administration/scheduled-task-administration.md)

---

## 7. Remote Administration

Remote Linux administration was established from the Windows host using OpenSSH and VirtualBox NAT port forwarding.

### SSH Connectivity Architecture

```mermaid
flowchart LR
    A["Windows OpenSSH Client"]
    B["127.0.0.1:2222"]
    C["VirtualBox NAT Forwarding"]
    D["10.0.2.15:22"]
    E["Ubuntu OpenSSH Server"]

    A --> B
    B --> C
    C --> D
    D --> E
```

### NAT Port Forwarding

| Configuration | Value |
|---|---|
| Protocol | TCP |
| Host address | `127.0.0.1` |
| Host forwarding port | 2222 |
| Guest address | `10.0.2.15` |
| Guest SSH port | 22 |

The host-side forwarding port differs from the guest SSH listening port.

TCP 2222 was used on the Windows host. The Ubuntu SSH endpoint continued using TCP 22.

### Remote SSH Connection

```powershell
ssh -p 2222 labadmin@127.0.0.1
```

### SSH Connectivity Troubleshooting

The initial SSH connection attempt returned:

```text
Connection refused
```

Host-side TCP connectivity was investigated using:

```powershell
Test-NetConnection 127.0.0.1 -Port 2222
```

Guest-side SSH service and listener diagnostics included:

```bash
systemctl is-active ssh
sudo ss -tlnp | grep :22
```

The connection was subsequently retried using verbose SSH diagnostics:

```powershell
ssh -v -p 2222 labadmin@127.0.0.1
```

The original documentation reports successful TCP connectivity, an active SSH service, an available guest SSH listener, and successful remote authentication during the retry.

The exact underlying cause of the initial connection refusal was not conclusively established.

Verbose SSH provided diagnostic visibility rather than a demonstrated corrective action.

### Remote Administration Competencies

- Host-side TCP connectivity testing.
- Guest-side SSH service inspection.
- SSH socket activation diagnostics.
- TCP listener investigation.
- Verbose SSH diagnostics.
- Remote hostname verification.
- Authenticated account verification.
- SSH connection-variable inspection.
- Simultaneous remote SSH sessions.
- Remote application log monitoring.

### Simultaneous Remote Log Monitoring

Two SSH sessions were used to demonstrate remote application log observation.

One session monitored the application log:

```bash
tail -f logs/application.log
```

A second session generated a controlled application event:

```bash
echo "ERROR Web service health check failed" >> logs/application.log
```

The newly appended event was observed in the monitoring session.

The message represented a simulated application error rather than an independently established web service failure.

### Remote Administration Scope

The retained documentation establishes practical SSH connectivity, remote administration, service troubleshooting, and remote log monitoring experience.

SSH key-based authentication implementation, completed SCP, SFTP or rsync workflows, and comprehensive SSH hardening were not independently established within Homelab 1.

### Supporting Documentation

- [Remote Administration Overview](03-remote-administration/README.md)
- [SSH Configuration & Troubleshooting](03-remote-administration/ssh-configuration-and-troubleshooting.md)

---

## 8. Foundational & Guided Troubleshooting

The project contains three distinct troubleshooting classifications.

```mermaid
flowchart TD
    A["Linux Troubleshooting Portfolio"]
    B["Foundational Activities"]
    C["Guided Practice"]
    D["Independent Troubleshooting"]
    E["6 Foundational Incidents"]
    F["6 Guided Scenarios"]
    G["21 Individual Guided Exercises"]
    H["6 Independent Tickets"]

    A --> B
    A --> C
    A --> D
    B --> E
    C --> F
    F --> G
    D --> H
```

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

These incidents were embedded within the original deployment and administration activities.

They are not additional independently completed troubleshooting tickets.

The controlled SSH service interruption does not independently establish a complete SSH listener outage because the socket state was not separately established.

### Guided Troubleshooting Practice

| Guided Scenario | Individual Exercises |
|---|---:|
| SSH troubleshooting | 3 |
| Network connectivity troubleshooting | 5 |
| Services, processes, and systemd | 4 |
| Users, groups, and permissions | 3 |
| Storage and filesystem troubleshooting | 3 |
| Logs and incident investigation | 3 |
| **Total** | **21** |

### Guided Exercise Coverage

#### Scenario 1 — SSH Troubleshooting

- Inactive SSH service and socket.
- Incorrect SSH destination port.
- Authentication failure.

#### Scenario 2 — Network Connectivity

- Network interface down.
- Missing IPv4 address.
- Missing default route.
- DNS resolution failure.
- NOC-style network incident investigation.

#### Scenario 3 — Services, Processes & systemd

- Stopped service.
- Service disabled at boot.
- Invalid service configuration.
- Excessive CPU utilization.

#### Scenario 4 — Users, Groups & Permissions

- Incorrect file ownership.
- Incorrect file permissions.
- Missing required group membership.

#### Scenario 5 — Storage & Filesystems

- Filesystem data-block exhaustion.
- Inode exhaustion.
- Missing filesystem mount.

#### Scenario 6 — Logs & Incident Investigation

- Failed SSH authentication investigation.
- Historical service failure investigation.
- System-wide log investigation.

### Guided Storage Environment

| Component | Configuration |
|---|---|
| Backing image | `/tmp/storage-lab.img` |
| Image capacity | 100 MiB |
| Filesystem type | ext4 |
| Storage implementation | File-backed loop device |
| Mount point | `/mnt/storage-lab` |

The guided storage environment is separate from `/mnt/ticket006`, which was used during independent INC-006.

The exact filesystem type and underlying storage implementation of INC-006 were not established.

### Guided Practice Scope

The guided documentation describes controlled fault conditions, diagnostic procedures, corrective actions, and expected verification results.

It is not presented as a complete raw execution transcript establishing every documented result.

The six guided scenarios and their 21 exercises are not counted as additional independent troubleshooting tickets.

### Supporting Documentation

- [Troubleshooting Portfolio Overview](04-troubleshooting/README.md)
- [Guided Troubleshooting Practice](04-troubleshooting/guided-practice/README.md)
- [Independently Completed Troubleshooting Tickets](04-troubleshooting/completed-incidents/README.md)

---

## 9. Structured Troubleshooting Methodology

The project emphasizes evidence-driven troubleshooting rather than immediate restarts, broad configuration changes, or unsupported assumptions.

**Inspect → Understand → Act → Verify**

### Core Troubleshooting Standard

1. Identify the reported problem and affected operation.
2. Establish expected system behavior.
3. Reproduce the failure when safe and appropriate.
4. Collect relevant diagnostic evidence.
5. Isolate the affected technical layer.
6. Identify supported fault conditions.
7. Implement the minimum justified corrective action.
8. Retest the original affected operation.
9. Investigate remaining symptoms.
10. Verify functionality and persistence where required.
11. Document technical findings and limitations.

### General Troubleshooting Workflow

```mermaid
flowchart TD
    A["Identify Reported Problem"]
    B["Reproduce Failure"]
    C["Collect Diagnostic Evidence"]
    D["Isolate Affected Component"]
    E["Identify Supported Fault Conditions"]
    F["Apply Targeted Correction"]
    G["Retest Original Operation"]
    H{"Functionality Restored?"}
    I["Investigate Remaining Faults"]
    J["Verify Resulting State"]
    K["Evaluate Persistence Requirements"]
    L["Document Findings and Limitations"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H -->|No| I
    I --> C
    H -->|Yes| J
    J --> K
    K --> L
```

The workflow represents general troubleshooting guidance rather than a verbatim execution sequence for every ticket.

### Functional Verification Principles

| Technical Condition | Functional Verification |
|---|---|
| Network routing failure | Retest connectivity to the intended destination |
| File permission failure | Repeat the affected operation as the intended user |
| SSH availability failure | Establish the intended remote SSH session |
| Scheduled task failure | Observe actual scheduled output |
| Inode exhaustion | Verify available inodes and required file creation |
| Application logging failure | Inspect newly generated application output |

A successful administrative command does not independently establish successful functional recovery.

The individual troubleshooting tickets identify the verification steps actually documented.

### Multi-Fault Troubleshooting

INC-004, INC-005, and INC-006 demonstrate the importance of continuing an investigation when an initial corrective action does not resolve every reported symptom.

Restoring one infrastructure component does not necessarily restore the entire affected workflow.

### Runtime vs. Persistent Recovery

Runtime recovery establishes that the affected component is operational at the time of verification.

Persistent recovery requires appropriate configuration and applicable restart or reboot verification.

The documentation distinguishes these verification levels rather than assuming persistence from runtime success.

[View Complete Troubleshooting Methodology](documentation/troubleshooting-methodology.md)

---

## 10. Confidentiality, Integrity & Availability

The project reinforces security-aware operational practices relevant to Linux administration and infrastructure troubleshooting.

| Security Principle | Operational Considerations |
|---|---|
| Confidentiality | Protect credentials, restrict unauthorized access, and apply appropriate permissions |
| Integrity | Verify administrative targets, validate configurations, and apply targeted corrective actions |
| Availability | Maintain recovery access, investigate resource availability, and verify restored functionality |

### Practical Security-Aware Administration

Relevant examples from the documented activities include:

- Host-local SSH port forwarding.
- Encrypted remote administration.
- Targeted group permission restoration.
- File and directory ownership investigation.
- Avoidance of unnecessary permission expansion.
- SSH configuration validation.
- Service and scheduler availability investigation.
- Controlled filesystem resource recovery.
- Functional verification following corrective actions.

### Operational Safety Considerations

- Verify the intended system before modifying configuration.
- Protect administrative credentials and authentication material.
- Preserve appropriate configuration backups.
- Maintain alternative administrative access where practical.
- Verify storage targets before destructive operations.
- Review diagnostic output before public disclosure.
- Consider the effect of service changes on existing remote sessions.
- Document observed results and verification limitations accurately.

These safeguards represent supporting operational security principles and supplementary recommendations unless their implementation is specifically documented.

The project is not presented as a comprehensive Linux security-hardening, enterprise monitoring, or production security incident response deployment.

---

## 11. Core Technical Competencies

### Linux Infrastructure Administration

- Ubuntu Server deployment.
- Virtual machine configuration.
- Linux command-line administration.
- System resource inspection.
- Package and file management.
- LVM and filesystem administration.

### Networking & Connectivity

- IPv4 addressing.
- DHCP configuration.
- Netplan configuration.
- Routing table interpretation.
- Default gateway troubleshooting.
- DNS diagnostics.
- ICMP and TCP connectivity verification.
- VirtualBox NAT networking.

### Service & Remote Administration

- Systemd service administration.
- Service and socket activation.
- Process inspection.
- SSH remote administration.
- NAT port forwarding.
- TCP listener diagnostics.
- Remote session verification.

### Identity & Access Control

- User and group administration.
- Supplementary group membership.
- Filesystem ownership.
- Linux permission interpretation.
- Targeted access-control remediation.
- User-specific functional verification.

### Storage, Scheduling & Logging

- Filesystem data-block analysis.
- Inode utilization analysis.
- Filesystem mount inspection.
- Cron administration.
- Scheduled task investigation.
- System journal analysis.
- Application log inspection.
- Live log monitoring.

### Independent Technical Troubleshooting

- Symptom reproduction.
- Diagnostic evidence collection.
- Technical fault isolation.
- Root cause investigation.
- Multi-fault troubleshooting.
- Targeted remediation.
- Functional verification.
- Technical documentation.
- Evidence limitation assessment.

---

## 12. Professional Relevance

This project demonstrates foundational practical competencies relevant to the following IT infrastructure and technical support roles.

| Professional Role | Relevant Competencies |
|---|---|
| NOC Technician or Analyst | Network connectivity, service availability, and troubleshooting |
| Technical Support Engineer | Fault isolation, remediation, and functional verification |
| Linux Support Engineer | Linux services, permissions, storage, and remote administration |
| Application Support Analyst | Application dependencies, scheduled execution, and log analysis |
| Linux Web Hosting Support | SSH, filesystem permissions, services, and Linux diagnostics |
| IT Infrastructure Support | Virtualization, system configuration, and service recovery |
| Junior Linux System Administrator | Linux deployment, administration, and troubleshooting |

The six independently completed troubleshooting tickets demonstrate practical application of technical knowledge rather than reliance solely on theoretical explanations or memorized commands.

### Certification Knowledge Application

| Certification Knowledge | Practical Application |
|---|---|
| CompTIA A+ | System administration and structured troubleshooting |
| CompTIA Network+ | IPv4 addressing, routing, DNS, TCP, and connectivity |
| CompTIA Security+ | Access control, secure administration, integrity, and availability |
| CompTIA CySA+ | Diagnostic evidence analysis, log investigation, and structured technical assessment |

The homelab reinforces knowledge relevant to these certification areas.

It is not represented as an official vendor-issued practical assessment.

---

## 13. Documentation & Evidence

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

### Evidence Classification

The repository distinguishes between:

- Documented command execution.
- Reported diagnostic observations.
- Reported functional verification results.
- Independently completed troubleshooting tickets.
- Guided procedures and expected results.
- Derived technical findings.
- Reconstructed architecture diagrams.
- Supplementary diagnostic recommendations.
- Verification limitations.

The principal evidence consists of documented commands, reported observations, corrective actions, and verification results.

Homelab 1 does not contain a dedicated screenshot or packet capture portfolio.

Architecture diagrams and troubleshooting workflows are explanatory representations rather than original terminal captures.

The individual technical documents identify applicable evidence limitations.

### Supporting Technical References

| Document | Purpose |
|---|---|
| [Linux Command Reference](documentation/command-reference.md) | Linux administration and diagnostic command syntax |
| [Troubleshooting Methodology](documentation/troubleshooting-methodology.md) | Structured investigation, fault isolation, and functional verification |

---

## 14. Repository Structure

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
│       ├── README.md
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

### Documentation Inventory

| Repository Component | Markdown Documents |
|---|---:|
| Main repository README | 1 |
| Server deployment | 5 |
| System administration | 7 |
| Remote administration | 2 |
| Troubleshooting portfolio README | 1 |
| Guided practice README | 1 |
| Completed incidents README | 1 |
| Independent troubleshooting tickets | 6 |
| Supporting technical references | 2 |
| **Total** | **26** |

The repository contains seven READMEs, six independent troubleshooting ticket documents, and thirteen additional technical documents and references.

---

## 15. Project Status

| Project Component | Status |
|---|---|
| Ubuntu Server deployment and configuration | Completed |
| Foundational Linux system administration | Completed |
| SSH remote administration | Completed |
| Foundational troubleshooting incidents | 6 documented |
| Guided troubleshooting scenarios | 6 documented |
| Individual guided troubleshooting exercises | 21 documented |
| Independent troubleshooting tickets | 6 of 6 independently completed |
| Independent ticket documentation | Completed |
| Supporting technical references | Completed |
| Repository README documentation | 7 READMEs |
| Repository Markdown documentation | 26 documents |

**Project classification:** Foundational Linux Infrastructure Administration, Guided Troubleshooting Practice, and Independently Completed Troubleshooting Tickets.

The completed practical activities establish a foundation for subsequent network infrastructure, Active Directory, infrastructure monitoring, and security operations homelab projects.

---

## Scope & Limitations

This project represents practical Linux infrastructure administration and troubleshooting within a controlled virtualized homelab.

It does not represent professional production infrastructure administration, enterprise NOC employment, or production security incident response experience.

The six foundational troubleshooting incidents, six guided scenarios containing 21 exercises, and six independent troubleshooting tickets represent distinct activity classifications.

All six independent troubleshooting tickets were completed independently.

Expected guided exercise outcomes are not represented as independently retained execution evidence.

Runtime recovery does not independently establish persistent configuration recovery.

Service availability does not independently establish complete application functionality.

Manual log writing does not independently establish automatic scheduled execution.

Where exact historical causes, complete command output, account-specific verification, or post-reboot results were not retained, those limitations remain documented.

Dedicated screenshots, packet captures, and complete raw terminal transcripts are not retained for every practical activity.

SSH key-based authentication, completed SCP, SFTP and rsync workflows, comprehensive Linux security hardening, and enterprise monitoring are not represented as verified practical implementations within Homelab 1.

Technical findings are presented within the scope of the original written records and documented verification results.

---

## Repository Navigation

### Infrastructure Administration

- [Server Deployment & Configuration](01-server-deployment/README.md)
- [System Administration](02-system-administration/README.md)
- [Remote Administration](03-remote-administration/README.md)

### Troubleshooting Portfolio

- [Troubleshooting Overview](04-troubleshooting/README.md)
- [Guided Troubleshooting Practice](04-troubleshooting/guided-practice/README.md)
- [Independently Completed Troubleshooting Tickets](04-troubleshooting/completed-incidents/README.md)

### Independent Troubleshooting Tickets

- [INC-001 — External Connectivity Failure](04-troubleshooting/completed-incidents/INC-001-external-connectivity-failure.md)
- [INC-002 — Shared File Permission Failure](04-troubleshooting/completed-incidents/INC-002-shared-file-permission-failure.md)
- [INC-003 — Scheduled Task Failure](04-troubleshooting/completed-incidents/INC-003-scheduled-task-failure.md)
- [INC-004 — SSH & Shared File Failure](04-troubleshooting/completed-incidents/INC-004-ssh-and-shared-file-failure.md)
- [INC-005 — Scheduled Log Update Failure](04-troubleshooting/completed-incidents/INC-005-scheduled-log-update-failure.md)
- [INC-006 — Application Logging Failure](04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md)

### Technical References

- [Linux Command Reference](documentation/command-reference.md)
- [Troubleshooting Methodology](documentation/troubleshooting-methodology.md)
