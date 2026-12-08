# Linux Troubleshooting Portfolio

## Overview

This section documents structured Linux troubleshooting activities completed within the Ubuntu Server & Remote Administration homelab.

The portfolio emphasizes evidence-driven investigation, root cause identification, targeted corrective actions, functional verification, and technical documentation.

The troubleshooting activities demonstrate practical experience in:

- Linux network connectivity and routing.
- User and group administration.
- Filesystem ownership and permissions.
- Linux service and process management.
- SSH service and socket troubleshooting.
- Cron and scheduled task administration.
- Filesystem capacity and inode diagnostics.
- Application logging.
- Multi-fault troubleshooting.
- Structured incident documentation.

All activities were performed within a controlled virtualized homelab environment rather than production infrastructure.

---

## Troubleshooting Portfolio Highlights

| Activity Classification | Quantity |
|---|---:|
| Foundational troubleshooting incidents | 6 |
| Guided troubleshooting scenarios | 6 |
| Individual guided troubleshooting exercises | 21 |
| Independently completed troubleshooting tickets | 6 |

The 21 guided exercises are contained within the six guided troubleshooting scenarios.

The six independent troubleshooting tickets are separate from the foundational incidents and guided exercises.

All six independent tickets were completed independently and are individually documented.

---

## Independent Troubleshooting Tickets

| Ticket | Technical Focus |
|---|---|
| [INC-001 — External Network Connectivity Failure](completed-incidents/INC-001-external-connectivity-failure.md) | IPv4 routing and external connectivity |
| [INC-002 — Shared File Permission Failure](completed-incidents/INC-002-shared-file-permission-failure.md) | Linux identity, groups, and permissions |
| [INC-003 — Scheduled Task Failure](completed-incidents/INC-003-scheduled-task-failure.md) | Cron service and scheduled execution |
| [INC-004 — SSH & Shared File Failure](completed-incidents/INC-004-ssh-and-shared-file-failure.md) | SSH availability and file authorization |
| [INC-005 — Scheduled Log Update Failure](completed-incidents/INC-005-scheduled-log-update-failure.md) | Scheduler availability and destination ownership |
| [INC-006 — Scheduled Application Logging Failure](completed-incidents/INC-006-application-logging-failure.md) | Directory ownership, inode exhaustion, and scheduling |

Each ticket contains the documented symptoms, diagnostic investigation, identified fault conditions, corrective actions, verification results, technical lessons, and applicable evidence limitations.

---

## Project Objectives

- Reproduce reported technical failures.
- Identify the affected infrastructure component.
- Collect relevant diagnostic evidence.
- Distinguish symptoms from underlying causes.
- Investigate multiple contributing fault conditions.
- Apply targeted and justified corrective actions.
- Avoid unnecessary configuration changes.
- Retest the original affected operation.
- Verify restored service and application functionality.
- Evaluate persistence requirements where applicable.
- Document technical findings and verification limitations.
- Develop practical troubleshooting competencies relevant to IT support, NOC, and Linux infrastructure roles.

---

## 1. Troubleshooting Environment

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
| Allocated memory | 3 GB |
| Virtual disk capacity | 30 GB |
| Storage configuration | LVM |
| Network mode | NAT |
| Network interface | `enp0s3` |
| Observed IPv4 address | `10.0.2.15/24` |
| IPv4 address assignment | DHCP |
| Observed default gateway | `10.0.2.2` |
| Guest SSH port | TCP 22 |
| Host SSH forwarding endpoint | `127.0.0.1:2222` |

The guest IPv4 address represents the observed DHCP assignment rather than a manually configured static address.

A permanent DHCP reservation was not established by the retained documentation.

The host-side TCP port 2222 forwards connections to the guest SSH endpoint on TCP port 22.

### Administrative Accounts & Groups

| Account or Group | Purpose |
|---|---|
| `labadmin` | Primary administrative account |
| `junior1` | Testing account used in permission-related exercises |
| `linuxsupport` | Group used in foundational shared-directory administration |
| `support` | Separate group used in guided and independent permission exercises |

The `linuxsupport` and `support` groups represent distinct practical exercise contexts.

### Supporting Infrastructure

- [Server Deployment & Configuration](../01-server-deployment/README.md)
- [System Administration](../02-system-administration/README.md)
- [Remote Administration](../03-remote-administration/README.md)

---

## 2. Troubleshooting Portfolio Structure

```mermaid
flowchart TD
    A["Linux Troubleshooting Portfolio"]
    B["Foundational Troubleshooting"]
    C["Guided Troubleshooting Practice"]
    D["Independent Troubleshooting"]
    E["6 Foundational Incidents"]
    F["6 Guided Scenarios"]
    G["21 Guided Exercises"]
    H["6 Independent Tickets"]

    A --> B
    A --> C
    A --> D
    B --> E
    C --> F
    F --> G
    D --> H
```

### Foundational Troubleshooting

The foundational troubleshooting incidents were embedded within the original server deployment and system administration activities.

These activities established practical experience investigating infrastructure configuration, network connectivity, Linux services, and filesystem permissions.

The six foundational incidents are documented within the primary lab records and supporting technical documentation.

### Guided Troubleshooting Practice

The guided practice component consists of six technical scenarios containing 21 individual exercises.

These exercises reinforce structured troubleshooting procedures, diagnostic reasoning, targeted remediation, and expected verification outcomes.

The guided exercises are not represented as independently completed troubleshooting tickets.

### Independent Troubleshooting

The six independent tickets demonstrate the application of previously developed technical knowledge to independently investigated fault conditions.

Each independent ticket documents:

- Reported issue.
- Diagnostic investigation.
- Relevant observations.
- Identified fault conditions.
- Corrective actions.
- Functional verification.
- Technical lessons.
- Evidence limitations.

Independent completion describes how the troubleshooting activity was performed.

It does not imply production experience or completion of every possible verification test.

---

## 3. Independent Troubleshooting Ticket Summaries

### INC-001 — External Network Connectivity Failure

**Classification:** Independently completed troubleshooting ticket.

**Date:** August 31, 2026.

#### Reported Issue

The Ubuntu Server environment experienced an external IPv4 connectivity failure.

The investigation evaluated interface configuration, local network connectivity, routing information, and external reachability.

#### Diagnostic Investigation

Relevant diagnostic activities included:

- Inspecting the network interface and IPv4 configuration.
- Inspecting the routing table.
- Testing connectivity to the local gateway.
- Testing external IPv4 connectivity.
- Comparing local and external network behavior.

Representative diagnostic commands:

```bash
ip addr
ip link
ip route
ping
```

#### Identified Fault Condition

The required default route was missing.

The investigation distinguished local network connectivity from the routing configuration required to reach external IPv4 destinations.

#### Corrective Action

The missing runtime default route was restored through the documented VirtualBox NAT gateway.

The correction targeted the identified routing problem rather than unnecessarily modifying unrelated network settings.

#### Verification

The documented verification included:

- Routing table inspection.
- Gateway connectivity retest.
- Successful external IPv4 connectivity.

#### Verification Boundary

The documented correction established runtime routing recovery.

A persistent routing correction and post-reboot verification were not independently established.

Successful external IPv4 connectivity also does not independently establish DNS resolution or application-layer functionality.

#### Technical Skills Demonstrated

- IPv4 configuration inspection.
- Routing table interpretation.
- Default gateway investigation.
- Local and external connectivity testing.
- Network fault isolation.
- Runtime routing restoration.
- Functional verification.

[View Complete INC-001 Troubleshooting Ticket](completed-incidents/INC-001-external-connectivity-failure.md)

---

### INC-002 — Shared File Permission Failure

**Classification:** Independently completed troubleshooting ticket.

**Date:** August 31, 2026.

#### Reported Issue

The `junior1` account was unable to perform the intended modification of a shared file.

The investigation evaluated user identity, group membership, file ownership, and permission configuration.

#### Diagnostic Investigation

Relevant diagnostic activities included:

- Inspecting the affected account.
- Verifying group membership.
- Inspecting file ownership.
- Interpreting the file permission classes.
- Identifying the missing access permission.

Representative diagnostic commands:

```bash
id
getent group support
ls -l
```

#### Identified Fault Condition

The intended group lacked the write permission required for the affected file modification.

Correct group membership and ownership did not independently establish sufficient access.

#### Corrective Action

The required group write permission was added using a targeted symbolic permission modification.

The correction addressed the missing permission without unnecessarily changing unrelated permission classes.

#### Verification

The original file modification operation was successfully repeated using `junior1`.

This established functional recovery of the tested shared-file operation.

#### Verification Boundary

The permission correction applies to the applicable group permission class rather than exclusively to `junior1`.

The documented recovery does not establish that every possible operation or account authorization was tested.

#### Technical Skills Demonstrated

- Linux identity administration.
- Group membership investigation.
- Filesystem ownership interpretation.
- Linux permission analysis.
- Targeted permission correction.
- User-specific functional verification.

[View Complete INC-002 Troubleshooting Ticket](completed-incidents/INC-002-shared-file-permission-failure.md)

---

### INC-003 — Scheduled Task Failure

**Classification:** Independently completed troubleshooting ticket.

**Date:** September 1, 2026.

#### Reported Issue

An expected scheduled task was not generating its intended output.

The investigation evaluated cron service availability, process state, startup configuration, and scheduled task output.

#### Diagnostic Investigation

Relevant diagnostic activities included:

- Inspecting cron runtime state.
- Inspecting the associated process.
- Inspecting cron startup configuration.
- Reviewing scheduler journal entries.
- Investigating scheduled task configuration and output.

Representative diagnostic commands:

```bash
systemctl is-active cron
systemctl status cron
systemctl is-enabled cron
pgrep -a cron
crontab -l
journalctl -u cron
```

#### Identified Fault Conditions

- Cron service was inactive.
- Cron startup enablement was disabled.

The inactive scheduler prevented normal scheduled task execution.

The disabled startup configuration represented a separate persistence-related condition.

#### Corrective Actions

```bash
sudo systemctl start cron
sudo systemctl enable cron
```

The corrective actions addressed both current scheduler operation and automatic activation configuration.

#### Verification

The documented verification included:

- Active cron service.
- Running cron process.
- Enabled startup configuration.
- Reported automatically generated timestamps.

#### Verification Boundary

The exact active crontab entry was not retained.

The documented scheduled timestamps support the reported functional recovery.

Successful post-reboot scheduled execution was not independently established.

#### Technical Skills Demonstrated

- Cron service administration.
- Process-state investigation.
- Runtime and startup configuration interpretation.
- Scheduled task diagnostics.
- Journal investigation.
- Functional output verification.

[View Complete INC-003 Troubleshooting Ticket](completed-incidents/INC-003-scheduled-task-failure.md)

---

### INC-004 — SSH & Shared File Failure

**Classification:** Independently completed troubleshooting ticket.

**Date:** September 1, 2026.

#### Reported Issue

The investigation involved two separate reported problems:

- Failed remote SSH access.
- Failed modification of a shared file.

Each problem required independent investigation and verification.

#### Fault Condition 1 — SSH Availability

The documented investigation identified:

- Inactive SSH service.
- Inactive SSH socket.
- No identified expected SSH listener.
- No identified running SSH daemon.

Relevant diagnostic commands included service, socket, listener, process, and configuration inspection.

#### SSH Corrective Actions

```bash
sudo systemctl start ssh.socket
sudo systemctl start ssh
```

The applicable SSH socket and service operation were restored.

#### SSH Verification

The documented verification included:

- Active SSH service.
- Active SSH socket.
- Restored TCP listener.
- SSH process inspection.
- SSH configuration validation.
- Startup configuration inspection.

The Windows-side functional connection test was:

```powershell
ssh -p 2222 labadmin@127.0.0.1
```

Successful remote authentication was established using `labadmin`.

#### Fault Condition 2 — Shared File Permissions

| Component | Documented Value |
|---|---|
| Affected file | `/tmp/shared-team.txt` |
| File owner | `root` |
| Assigned group | `support` |
| Initial permission mode | `0600` |
| Affected account | `junior1` |

The file lacked the required group read and write permissions.

#### Permission Corrective Actions

```bash
sudo chmod g+r /tmp/shared-team.txt
sudo chmod g+w /tmp/shared-team.txt
```

The documented commands restored the applicable group read and write permissions.

The resulting mode of `0660` is derived from the initial mode and corrective commands.

A separate final permission metadata output was not retained.

#### Shared File Verification

Successful file modification was documented using `junior1`.

The resulting file contents were also inspected.

#### Multi-Fault Recovery

```mermaid
flowchart TD
    A["Reported SSH and File Access Failures"]
    B["Investigate SSH Availability"]
    C["Investigate File Permissions"]
    D["Restore SSH Service and Socket"]
    E["Restore Required Group Permissions"]
    F["Verify SSH Login as labadmin"]
    G["Verify File Modification as junior1"]
    H["Document Separate Verification Results"]

    A --> B
    A --> C
    B --> D
    C --> E
    D --> F
    E --> G
    F --> H
    G --> H
```

#### Verification Boundary

SSH recovery was verified through successful authentication as `labadmin`.

Shared-file recovery was verified through successful modification as `junior1`.

A separate successful SSH login as `junior1` was not established.

A corrective SSH enablement change and post-reboot SSH verification were not documented.

#### Technical Skills Demonstrated

- Independent multi-fault investigation.
- SSH service and socket administration.
- TCP listener diagnostics.
- Remote connectivity verification.
- SSH configuration validation.
- Linux access control.
- Targeted permission remediation.
- Account-specific functional verification.

[View Complete INC-004 Troubleshooting Ticket](completed-incidents/INC-004-ssh-and-shared-file-failure.md)

---

### INC-005 — Scheduled Log Update Failure

**Classification:** Independently completed troubleshooting ticket.

**Date:** September 2, 2026.

#### Reported Issue

An expected scheduled log update was not occurring.

The investigation evaluated both scheduler availability and the ability to write to the intended destination.

#### Fault Condition 1 — Cron Availability

The documented investigation identified:

- Inactive cron service.
- Disabled cron startup configuration.

#### Scheduler Corrective Actions

```bash
sudo systemctl start cron
sudo systemctl enable cron
```

These actions restored current scheduler operation and corrected its enablement configuration.

#### Fault Condition 2 — Destination File Ownership

Further investigation identified incorrect ownership of the intended log destination.

The ownership condition prevented the expected manual writing operation under the documented access configuration.

#### File Ownership Corrective Action

The destination file ownership was corrected using a targeted ownership modification.

The correction addressed the identified access problem rather than unnecessarily granting unrestricted write access.

#### Verification

The documented verification included:

- Active cron service.
- Enabled cron startup configuration.
- Successful manual append to the destination file.
- New verification content present in the file.

#### Verification Boundary

The retained verification establishes scheduler recovery and successful manual writing to the destination.

It does not independently establish successful automatic scheduled execution following remediation.

The exact executing credentials of the original scheduled workload were not established.

Successful post-reboot execution was not documented.

#### Technical Skills Demonstrated

- Multi-component workflow investigation.
- Cron service administration.
- Startup configuration correction.
- Continued investigation following partial remediation.
- File ownership analysis.
- Linux permission interpretation.
- Manual destination-output verification.
- Accurate assessment of functional verification limitations.

[View Complete INC-005 Troubleshooting Ticket](completed-incidents/INC-005-scheduled-log-update-failure.md)

---

### INC-006 — Scheduled Application Logging Failure

**Classification:** Independently completed troubleshooting ticket.

**Date:** September 2, 2026.

#### Reported Issue

A scheduled application process stopped generating expected log data within:

`/mnt/ticket006`

Attempts to create additional files returned:

```text
No space left on device
```

The investigation identified three contributing technical conditions.

#### Fault Condition 1 — Directory Ownership

The directory ownership was inspected using:

```bash
ls -ld /mnt/ticket006
```

The original documentation identified root ownership as preventing the expected administrative account access.

#### Directory Ownership Corrective Action

```bash
sudo chown labadmin /mnt/ticket006
```

The original documentation reports that directory ownership was corrected and verified.

The command changes the directory owner without explicitly changing its assigned group.

The exact resulting directory mode and group ownership were not retained.

#### Fault Condition 2 — Inode Exhaustion

After correcting directory ownership, file creation continued to fail.

```bash
touch /mnt/ticket006/test.txt
```

Reported result:

```text
No space left on device
```

Filesystem block capacity and inode availability were investigated separately.

```bash
df -h /mnt/ticket006
df -i /mnt/ticket006
```

#### Documented Filesystem Measurements

| Measurement | Reported Result |
|---|---|
| Filesystem capacity | Approximately 16M |
| Used capacity | Approximately 24K |
| Available capacity | Approximately 15M |
| Block utilization | Approximately 1% |
| Free inodes | 0 |
| Inode utilization | 100% |

The filesystem retained available data-block capacity but had exhausted its available inodes.

The inability to create additional files was therefore associated with inode exhaustion rather than ordinary data-block exhaustion.

#### Inode Recovery

The original ticket documented removal of disposable excessive files:

```bash
sudo rm -f /mnt/ticket006/log-*
df -i /mnt/ticket006
```

Reported inode utilization decreased to approximately 5%.

This restored free inode availability.

The removal command represents the documented action within the controlled ticket environment.

It must not be reused against an unrelated filesystem without verifying the intended mount, target files, authorization, and data-retention requirements.

#### Fault Condition 3 — Cron Service Inactive

Following the storage-related correction, scheduled application output still required investigation.

Relevant diagnostic commands included:

```bash
crontab -l
systemctl is-active cron
systemctl status cron
pgrep -a cron
journalctl -u cron -b
```

The documented investigation identified:

- Inactive cron service.
- No running cron process.
- Prior service activity followed by a service stop.

#### Scheduler Corrective Action

```bash
sudo systemctl start cron
```

The scheduler service and process state were subsequently inspected.

```bash
systemctl is-active cron
pgrep -a cron
```

#### Final Verification

```bash
ls -l /mnt/ticket006
cat /mnt/ticket006/application.log
systemctl is-enabled cron
```

The original documentation reports:

- Restored directory access.
- Recovered inode availability.
- Active cron service.
- Running cron process.
- Scheduled application output.
- Increasing application log size.
- New application log entries.
- Verified cron enablement.

#### Multi-Fault Troubleshooting Progression

```mermaid
flowchart TD
    A["Scheduled Application Logging Failure"]
    B["Inspect Directory Ownership"]
    C["Correct Directory Owner"]
    D["File Creation Still Fails"]
    E["Inspect Filesystem Blocks and Inodes"]
    F["Available Blocks but No Free Inodes"]
    G["Remove Disposable Excessive Files"]
    H["Restore Inode Availability"]
    I["Investigate Remaining Scheduled Output Failure"]
    J["Identify Inactive Cron Service"]
    K["Start Cron"]
    L["Verify Service and Application Log Output"]
    M["Document Recovery and Limitations"]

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
    K --> L
    L --> M
```

#### Verification Boundary

The original documentation reports restored directory access and recovered inode availability.

A separate successful repetition of the original `touch` command was not retained.

The exact filesystem type and underlying storage implementation were not established.

The exact scheduled command and executing crontab account were not retained.

Cron enablement was verified rather than corrected.

Post-reboot scheduled execution was not documented.

Inode exhaustion explains the inability to allocate an inode for a new file.

It does not necessarily prevent appending to an existing regular file when sufficient block capacity and applicable write permissions remain available.

The storage and scheduler conditions therefore remain distinct contributing faults.

#### Technical Skills Demonstrated

- Independent multi-fault troubleshooting.
- Directory ownership investigation.
- Filesystem capacity inspection.
- Inode utilization analysis.
- Storage error interpretation.
- Controlled filesystem cleanup.
- Cron service and process diagnostics.
- Journal investigation.
- Application log verification.
- Continued investigation following partial recovery.

[View Complete INC-006 Troubleshooting Ticket](completed-incidents/INC-006-application-logging-failure.md)

---

## 4. Independent Ticket Analysis

### Identified Fault Conditions

| Ticket | Identified Fault Conditions |
|---|---|
| INC-001 | Missing default route |
| INC-002 | Missing group write permission |
| INC-003 | Inactive cron and disabled enablement |
| INC-004 | Inactive SSH service/socket and insufficient group permissions |
| INC-005 | Inactive/disabled cron and incorrect destination ownership |
| INC-006 | Incorrect directory ownership, inode exhaustion, and inactive cron |

The identified fault conditions are based on the documented investigations.

Where the underlying actor, triggering event, or historical reason was not established, no unsupported explanation is introduced.

### Targeted Corrective Actions

| Ticket | Principal Corrective Action |
|---|---|
| INC-001 | Restore missing runtime default route |
| INC-002 | Add required group write permission |
| INC-003 | Start and enable cron |
| INC-004 | Restore SSH components and required group permissions |
| INC-005 | Start and enable cron; correct destination ownership |
| INC-006 | Correct directory ownership, recover free inodes, and start cron |

The corrective actions demonstrate targeted changes directed at identified technical conditions rather than broad or unrelated configuration modifications.

### Functional Verification

| Ticket | Principal Verification |
|---|---|
| INC-001 | Routing table, gateway retest, and external IPv4 connectivity |
| INC-002 | Successful shared-file modification as `junior1` |
| INC-003 | Active/enabled cron, process availability, and reported scheduled timestamps |
| INC-004 | SSH login as `labadmin` and file modification as `junior1` |
| INC-005 | Active/enabled cron and successful manual destination append |
| INC-006 | Recovered inodes, active cron, and reported scheduled application output |

### Verification Limitations

| Ticket | Principal Limitation |
|---|---|
| INC-001 | Persistent route correction not established |
| INC-002 | Group permission change applies to the authorized group |
| INC-003 | Exact active crontab entry not retained |
| INC-004 | SSH and file verification used different accounts |
| INC-005 | Automatic scheduled execution not established |
| INC-006 | Separate successful file-creation retest and exact scheduled command not retained |

The completion of a troubleshooting ticket does not independently establish that every possible functional or persistence test was performed.

---

## 5. Scheduled Task Verification Comparison

INC-003, INC-005, and INC-006 demonstrate related but distinct scheduled task investigations.

| Verification | INC-003 | INC-005 | INC-006 |
|---|---|---|---|
| Cron initially inactive | Yes | Yes | Yes |
| Cron initially disabled | Yes | Yes | Not established |
| Cron started | Yes | Yes | Yes |
| Corrective enablement change | Yes | Yes | Not documented |
| Enablement verified | Yes | Yes | Yes |
| Automatic scheduled output | Reported | Not established | Reported |
| Post-reboot execution | Not established | Not established | Not established |

### Key Technical Distinctions

- An active scheduler does not independently establish successful scheduled execution.
- An enabled service is not necessarily currently active.
- Manual output verification does not independently establish automatic execution.
- Scheduler recovery does not independently establish destination write access.
- Current service recovery does not establish successful post-reboot operation.
- Multiple contributing fault conditions may exist within the same workflow.

These distinctions are particularly relevant when investigating automated application processes and scheduled infrastructure maintenance.

---

## 6. Guided Troubleshooting Practice

The guided troubleshooting component contains six scenarios comprising 21 individual exercises.

| Scenario | Technical Area | Exercises |
|---|---|---:|
| 1 | SSH troubleshooting | 3 |
| 2 | Network connectivity | 5 |
| 3 | Services, processes, and systemd | 4 |
| 4 | Users, groups, and permissions | 3 |
| 5 | Storage and filesystems | 3 |
| 6 | Logs and incident investigation | 3 |
| **Total** | | **21** |

### Scenario 1 — SSH Troubleshooting

- SSH service and socket availability.
- Incorrect SSH destination port.
- Authentication failure investigation.

### Scenario 2 — Network Connectivity

- Network interface down.
- Missing IPv4 address.
- Missing default route.
- DNS resolution failure.
- NOC-style network incident investigation.

### Scenario 3 — Services, Processes & systemd

- Stopped service.
- Service disabled at boot.
- Invalid service configuration.
- Process consuming excessive CPU.

### Scenario 4 — Users, Groups & Permissions

- Incorrect file ownership.
- Incorrect file permissions.
- Missing required group membership.

### Scenario 5 — Storage & Filesystems

- Filesystem data-block exhaustion.
- Inode exhaustion.
- Missing filesystem mount.

### Scenario 6 — Logs & Incident Investigation

- Failed SSH authentication investigation.
- Historical service failure investigation.
- System-wide log investigation.

The guided exercises contain structured diagnostic procedures, technical explanations, corrective actions, and expected verification outcomes.

Expected verification outcomes are not represented as separately retained terminal-output evidence.

See [Guided Troubleshooting Practice](guided-practice/README.md) for all 21 detailed exercises.

---

## 7. Guided Storage vs. Independent Storage Troubleshooting

The guided storage exercises use a disposable filesystem environment.

| Component | Guided Storage Environment |
|---|---|
| Backing image | `/tmp/storage-lab.img` |
| Image capacity | 100 MiB |
| Filesystem type | ext4 |
| Storage implementation | File-backed loop device |
| Mount point | `/mnt/storage-lab` |

The disposable environment supports controlled investigation of filesystem capacity, inode availability, and mount-state failures.

The independent INC-006 ticket used a separate environment.

| Attribute | Guided Storage | Independent INC-006 |
|---|---|---|
| Mount point | `/mnt/storage-lab` | `/mnt/ticket006` |
| Backing image | `/tmp/storage-lab.img` | Not established |
| Filesystem type | ext4 | Not established |
| Storage implementation | File-backed loop device | Not established |
| Activity classification | Guided | Independent |

The guided storage configuration must not be attributed to INC-006 without supporting evidence.

### Storage Diagnostic Principles

| Diagnostic Area | Purpose |
|---|---|
| Data-block capacity | Determine available filesystem storage |
| Inode availability | Determine whether additional filesystem objects can be allocated |
| Mount state | Confirm the intended filesystem is mounted |
| Ownership and permissions | Determine whether the affected account has required access |
| Storage implementation | Identify the applicable underlying device or backing resource |

Controlled filesystem exhaustion, formatting, and cleanup procedures require verification of the intended disposable environment before execution.

---

## 8. Structured Troubleshooting Methodology

The troubleshooting portfolio applies an evidence-driven diagnostic framework.

```mermaid
flowchart TD
    A["Identify Reported Issue"]
    B["Establish Expected Behavior"]
    C["Reproduce Symptom"]
    D["Collect Diagnostic Evidence"]
    E["Identify Affected Technical Layer"]
    F["Determine Fault Conditions"]
    G["Apply Targeted Correction"]
    H["Retest Original Operation"]
    I{"Functionality Restored?"}
    J["Investigate Remaining Conditions"]
    K["Verify Resulting State"]
    L["Document Findings and Limitations"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I -->|No| J
    J --> D
    I -->|Yes| K
    K --> L
```

### Troubleshooting Workflow

1. Identify the reported symptom.
2. Determine the expected behavior.
3. Reproduce the failure where applicable.
4. Inspect relevant configuration and operating state.
5. Collect diagnostic evidence.
6. Identify the affected component and contributing conditions.
7. Apply a targeted corrective action.
8. Retest the original failed operation.
9. Continue investigating if additional failures remain.
10. Perform applicable persistence or cleanup checks.
11. Document the findings and verification results.

### Multi-Fault Investigation

INC-004, INC-005, and INC-006 demonstrate the importance of investigating multiple contributing conditions.

Restoring one component does not necessarily restore the entire affected workflow.

Each remaining symptom must be evaluated independently.

### Runtime vs. Persistence

Runtime recovery establishes that the affected component is operating at the time of verification.

Persistent recovery requires applicable configuration and verification that the intended state survives relevant restart or reboot conditions.

The tickets distinguish these verification levels where applicable.

See [Linux Troubleshooting Methodology](../documentation/troubleshooting-methodology.md) for the detailed troubleshooting framework.

---

## 9. Representative Diagnostic Tools

The following commands summarize diagnostic capabilities relevant to the foundational, guided, and independent troubleshooting activities.

Some commands represent supplementary diagnostic guidance rather than exact commands retained from every ticket.

### Network Diagnostics

| Command | Purpose |
|---|---|
| `ip addr` | Inspect interface addressing |
| `ip link` | Inspect interface state |
| `ip route` | Inspect routing information |
| `ip route get` | Inspect route selection for a destination |
| `ping` | Test applicable IP reachability |
| `resolvectl status` | Inspect resolver configuration |
| `resolvectl query` | Test hostname resolution |

### Service & Process Diagnostics

| Command | Purpose |
|---|---|
| `systemctl status` | Inspect unit state and related information |
| `systemctl is-active` | Inspect current unit activity |
| `systemctl is-enabled` | Inspect startup configuration |
| `ps aux` | Inspect running processes |
| `pgrep -a` | Locate matching processes |
| `top` | Inspect process and resource activity |

### SSH Diagnostics

| Command | Purpose |
|---|---|
| `systemctl status ssh` | Inspect SSH service state |
| `systemctl status ssh.socket` | Inspect SSH socket state |
| `ss -ltnp` | Inspect TCP listeners and processes |
| `pgrep -a sshd` | Inspect SSH daemon processes |
| `sudo sshd -t` | Validate SSH daemon configuration |
| `ssh -v` | Enable verbose SSH client diagnostics |
| `Test-NetConnection` | Test Windows-side TCP connectivity |

### Identity & Permission Diagnostics

| Command | Purpose |
|---|---|
| `id` | Inspect user and group identities |
| `getent group` | Retrieve group information |
| `ls -l` | Inspect file ownership and permissions |
| `ls -ld` | Inspect directory ownership and permissions |
| `chown` | Modify ownership |
| `chgrp` | Modify assigned group ownership |
| `chmod` | Modify permission bits |

### Storage Diagnostics

| Command | Purpose |
|---|---|
| `df -h` | Inspect filesystem block capacity |
| `df -i` | Inspect inode utilization |
| `du` | Estimate storage consumption |
| `lsblk -f` | Inspect block devices and filesystems |
| `findmnt` | Inspect filesystem mount information |
| `losetup -a` | Inspect loop-device associations |

### Scheduled Task & Logging Diagnostics

| Command | Purpose |
|---|---|
| `crontab -l` | Inspect user crontab entries |
| `crontab -e` | Edit the user crontab |
| `journalctl -u cron` | Inspect cron journal entries |
| `journalctl -u ssh` | Inspect SSH journal entries |
| `journalctl -b` | Inspect current-boot journal entries |
| `journalctl -b -1` | Inspect retained previous-boot entries |
| `grep` | Filter matching text |
| `tail` | Inspect recent file contents |
| `tail -f` | Observe newly appended file contents |
| `cat` | Inspect file contents |

See [Linux Command Reference](../documentation/command-reference.md) for detailed command explanations and additional diagnostic guidance.

---

## 10. Functional Verification & Documentation Standards

### Component State vs. Functional Recovery

| Component State | Additional Functional Verification |
|---|---|
| Network interface operational | Required destination reachable |
| Default route present | External IPv4 connectivity |
| SSH service active | Successful remote authentication |
| Correct group membership | Successful intended file operation |
| Free filesystem blocks | Successful applicable storage operation |
| Free inodes | Successful new-file creation |
| Cron service active | Expected scheduled output |
| Log destination writable | Expected application or scheduled log generation |

Component-state inspection provides relevant diagnostic evidence.

Functional verification establishes whether the intended operation succeeds within the tested scope.

### Evidence Classification

The documentation distinguishes between:

- Documented command execution.
- Reported diagnostic observations.
- Reported functional verification results.
- Derived configuration states.
- Reconstructed architecture diagrams.
- Expected guided exercise outcomes.
- Supplementary diagnostic recommendations.
- Evidence limitations.

The individual independent tickets retain the applicable distinctions.

### Troubleshooting Ticket Documentation Standard

Each independent ticket is organized around:

1. Reported issue.
2. Affected technical components.
3. Diagnostic investigation.
4. Relevant observations.
5. Identified fault conditions.
6. Corrective actions.
7. Functional verification.
8. Technical lessons.
9. Evidence and verification limitations.

This structure supports repeatable troubleshooting and clear communication of technical findings.

---

## 11. Security & Operational Considerations

The troubleshooting activities reinforce security-aware infrastructure administration through confidentiality, integrity, and availability considerations.

### Confidentiality

- Protect administrative credentials.
- Avoid unnecessary exposure of sensitive diagnostic information.
- Review logs and configuration information before public disclosure.
- Restrict access to intended users and groups.
- Use encrypted protocols for remote administration.

### Integrity

- Inspect configuration before making changes.
- Preserve appropriate ownership and permissions.
- Apply targeted corrective actions.
- Avoid unnecessary unrestricted permission changes.
- Validate applicable service configuration.
- Preserve relevant diagnostic information.

### Availability

- Evaluate service and infrastructure dependencies.
- Maintain an alternative administrative access path where practical.
- Restore affected services using appropriate corrective actions.
- Verify the original affected operation.
- Evaluate persistence requirements.
- Monitor applicable storage and scheduler dependencies.

### Operational Safety

Controlled fault-injection procedures are intended for authorized, isolated homelab environments.

Before executing potentially disruptive commands:

- Verify the intended system and affected resources.
- Preserve appropriate configuration backups.
- Confirm administrative authorization.
- Verify storage targets and mount points.
- Understand the recovery procedure.
- Avoid modifying unrelated services or data.

These principles are not represented as a comprehensive production security hardening or compliance implementation.

---

## 12. Technical Skills Demonstrated

### Linux Networking

- Network interface inspection.
- IPv4 configuration analysis.
- Routing table interpretation.
- Default gateway troubleshooting.
- Local and external connectivity verification.

### Linux Administration

- User and group administration.
- Filesystem ownership investigation.
- Permission interpretation and correction.
- Service and process diagnostics.
- Systemd runtime and startup configuration inspection.

### Remote Administration

- SSH connectivity troubleshooting.
- Service and socket administration.
- TCP listener inspection.
- SSH configuration validation.
- Remote authentication verification.

### Storage Administration

- Filesystem capacity inspection.
- Inode utilization analysis.
- Mount-state investigation.
- Controlled filesystem cleanup.
- Storage error interpretation.

### Scheduled Tasks & Logging

- Cron service administration.
- Scheduled task investigation.
- Scheduler enablement correction.
- System journal investigation.
- Destination access verification.
- Application log inspection.
- Functional output verification.

### Structured Troubleshooting

- Symptom reproduction.
- Logical fault isolation.
- Diagnostic evidence collection.
- Root cause identification.
- Independent multi-fault investigation.
- Targeted remediation.
- Functional verification.
- Technical documentation.
- Evidence limitation assessment.

---

## 13. Professional Relevance

The troubleshooting portfolio demonstrates foundational practical competencies relevant to:

| Professional Role | Relevant Competencies |
|---|---|
| NOC Technician or Analyst | Connectivity diagnostics and service availability |
| Technical Support Engineer | Fault isolation and functional verification |
| Linux Support Engineer | Linux services, permissions, processes, and storage |
| Application Support Analyst | Application dependencies, scheduling, and logs |
| Linux Web Hosting Support | SSH, permissions, services, and filesystem diagnostics |
| IT Infrastructure Support | System administration and targeted remediation |
| Junior Linux System Administrator | Linux configuration and troubleshooting |

The independent tickets demonstrate practical application of technical knowledge rather than reliance solely on theoretical explanations or memorized commands.

The activities were completed within a controlled homelab rather than through production infrastructure employment.

### Certification Knowledge Application

| Knowledge Area | Practical Application |
|---|---|
| CompTIA A+ | Structured troubleshooting and system administration |
| CompTIA Network+ | IPv4 addressing, routing, connectivity, and TCP diagnostics |
| CompTIA Security+ | Access control, least privilege, integrity, and availability |
| Linux administration | Services, permissions, storage, scheduling, and logs |

The activities reinforce certification-related knowledge through practical Linux administration.

They are not represented as official vendor-issued practical assessments.

---

## 14. Documentation & Evidence

### Primary Documentation Sources

| Source | Documentation Scope |
|---|---|
| Lab-1 Primary Lab Document | Foundational deployment, administration, and troubleshooting |
| Lab-1 Guided Practice Scenarios | Six guided scenarios and 21 exercises |
| (DailyReview)Lab-1 Troubleshooting-Scenarios-Portfolio-REVISED | Six independently completed troubleshooting tickets |

### Supporting Documentation Sources

- Lab-1 Linux Command Reference.
- Lab-1 Linux Concepts, Command Understanding & Extensions.
- (DailyReview)Lab-1 Linux Troubleshooting Quick reference & Decision Guide.

The supporting documents provide technical explanations, command references, diagnostic workflows, and troubleshooting decision guidance.

### Portfolio Evidence

The troubleshooting documentation contains:

- Documented commands.
- Reported observations.
- Identified fault conditions.
- Corrective actions.
- Reported verification results.
- Conceptual architecture diagrams.
- Troubleshooting decision trees.
- Supplementary diagnostic guidance.
- Evidence limitations.

The principal evidence consists of original written technical records, documented command results, troubleshooting observations, and verification outcomes.

Homelab 1 does not contain a dedicated screenshot or packet capture portfolio.

Complete raw terminal transcripts and shell-history exports are not retained for every practical activity.

---

## 15. Project Status

### Practical Activity Completion

| Component | Status |
|---|---|
| Foundational troubleshooting incidents | 6 documented |
| Guided troubleshooting scenarios | 6 documented |
| Individual guided exercises | 21 documented |
| Independent troubleshooting tickets | 6 of 6 independently completed |
| Independent ticket documentation | Completed |
| Troubleshooting methodology | Documented |
| Linux command reference | Documented |

### Independent Ticket Completion

| Ticket | Completion Status | Verified or Reported Outcome |
|---|---|---|
| INC-001 | Independently completed | External IPv4 connectivity restored |
| INC-002 | Independently completed | Shared-file modification verified |
| INC-003 | Independently completed | Cron recovery and scheduled timestamps reported |
| INC-004 | Independently completed | SSH login and shared-file modification verified |
| INC-005 | Independently completed | Cron recovery and manual append verified |
| INC-006 | Independently completed | Multi-fault recovery and scheduled application output reported |

Practical completion describes completion of the documented troubleshooting activity.

It does not establish that every possible functional verification, account-specific test, or persistence check was performed.

---

## Scope & Limitations

This portfolio represents foundational, guided, and independently completed Linux troubleshooting activities within a controlled virtualized homelab.

It does not represent production infrastructure administration, professional production incident response, or enterprise NOC employment experience.

The six guided scenarios contain 21 individual guided exercises.

These exercises are separate from the six independently completed troubleshooting tickets.

Expected guided exercise outcomes are not presented as independently retained execution evidence.

Runtime recovery does not independently establish persistent configuration recovery.

Service activity does not independently establish complete application functionality.

Manual output verification does not independently establish successful automatic scheduled execution.

Where historical causes, exact command output, account-specific verification, or post-reboot results were not retained, those limitations remain documented.

The guided storage environment is distinct from the independent INC-006 storage environment.

The troubleshooting documentation does not claim comprehensive implementation of enterprise monitoring, security hardening, or compliance controls.

Dedicated screenshots, packet captures, and complete raw terminal transcripts are not retained for every practical activity.

Technical findings are presented within the scope of the original written records and documented verification results.

---

## Related Documentation

### Independent Troubleshooting Tickets

- [INC-001 — External Network Connectivity Failure](completed-incidents/INC-001-external-connectivity-failure.md)
- [INC-002 — Shared File Permission Failure](completed-incidents/INC-002-shared-file-permission-failure.md)
- [INC-003 — Scheduled Task Failure](completed-incidents/INC-003-scheduled-task-failure.md)
- [INC-004 — SSH & Shared File Failure](completed-incidents/INC-004-ssh-and-shared-file-failure.md)
- [INC-005 — Scheduled Log Update Failure](completed-incidents/INC-005-scheduled-log-update-failure.md)
- [INC-006 — Scheduled Application Logging Failure](completed-incidents/INC-006-application-logging-failure.md)

### Guided Troubleshooting

- [Guided Troubleshooting Practice](guided-practice/README.md)

### Infrastructure Documentation

- [Server Deployment & Configuration](../01-server-deployment/README.md)
- [System Administration](../02-system-administration/README.md)
- [Remote Administration](../03-remote-administration/README.md)

### Supporting Documentation

- [Linux Command Reference](../documentation/command-reference.md)
- [Linux Troubleshooting Methodology](../documentation/troubleshooting-methodology.md)
- [Main Repository README](../README.md)
