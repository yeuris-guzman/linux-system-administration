# Independently Completed Linux Troubleshooting Tickets

## Overview

This directory contains six independently completed Linux troubleshooting tickets from Homelab 1 — Ubuntu Server & Remote Administration.

Each ticket demonstrates practical application of Linux administration, systematic fault isolation, diagnostic investigation, targeted remediation, functional verification, and technical documentation.

The investigations were completed independently within a controlled virtualized homelab environment.

These tickets are separate from the six foundational troubleshooting incidents and 21 guided troubleshooting exercises documented elsewhere in this project.

---

## Portfolio Highlights

| Attribute | Details |
|---|---|
| Independent tickets completed | 6 of 6 |
| Multi-fault investigations | 3 |
| Operating system | Ubuntu Server 24.04 LTS |
| Virtualization platform | Oracle VirtualBox |
| Completion period | August 31 – September 2, 2026 |
| Environment | Controlled Linux homelab |
| Documentation | Individual technical troubleshooting tickets |

---

## Completed Troubleshooting Tickets

| Ticket | Technical Focus |
|---|---|
| [INC-001 — External Network Connectivity Failure](INC-001-external-connectivity-failure.md) | IPv4 connectivity and routing |
| [INC-002 — Shared File Permission Failure](INC-002-shared-file-permission-failure.md) | Linux permissions and access control |
| [INC-003 — Scheduled Task Failure](INC-003-scheduled-task-failure.md) | Cron and service administration |
| [INC-004 — SSH & Shared File Failure](INC-004-ssh-and-shared-file-failure.md) | SSH availability and file permissions |
| [INC-005 — Scheduled Log Update Failure](INC-005-scheduled-log-update-failure.md) | Scheduler and destination access |
| [INC-006 — Scheduled Application Logging Failure](INC-006-application-logging-failure.md) | Storage, inodes, permissions, and scheduling |

---

## 1. Independent Ticket Summaries

### INC-001 — External Network Connectivity Failure

**Completion date:** August 31, 2026.

**Reported issue:** Ubuntu Server could no longer reach external IPv4 destinations.

**Root cause:** Missing default IPv4 route.

**Corrective action:** Restored the default route through the VirtualBox NAT gateway.

**Verification:**

- Inspected the routing table.
- Retested gateway connectivity.
- Verified successful external IPv4 connectivity.

**Outcome:** Runtime connectivity restored.

**Technical skills demonstrated:**

- IPv4 configuration inspection.
- Routing table analysis.
- Default gateway troubleshooting.
- Network fault isolation.
- Connectivity verification.

**Verification limitation:** Persistent route recovery and post-reboot verification were not established.

[View Complete INC-001 Ticket](INC-001-external-connectivity-failure.md)

---

### INC-002 — Shared File Permission Failure

**Completion date:** August 31, 2026.

**Reported issue:** The `junior1` account could not modify a shared team file.

**Root cause:** Missing group write permission.

**Corrective action:** Restored the required group write permission without unnecessarily modifying unrelated permission classes.

**Verification:** Successfully repeated the original file modification operation as `junior1`.

**Outcome:** Shared-file modification restored.

**Technical skills demonstrated:**

- User identity verification.
- Group membership investigation.
- File ownership inspection.
- Linux permission analysis.
- Targeted permission remediation.
- User-specific functional verification.

**Verification limitation:** The permission correction applies to the applicable group permission class rather than exclusively to `junior1`.

[View Complete INC-002 Ticket](INC-002-shared-file-permission-failure.md)

---

### INC-003 — Scheduled Task Failure

**Completion date:** September 1, 2026.

**Reported issue:** A scheduled task was no longer generating its expected output.

**Identified fault conditions:**

- Inactive cron service.
- Disabled cron startup configuration.

**Corrective actions:**

- Started the cron service.
- Enabled cron for automatic startup.

**Verification:**

- Verified active cron service.
- Verified running cron process.
- Verified startup enablement.
- Observed scheduled timestamps as reported in the original documentation.

**Outcome:** Scheduler restored, with automatic scheduled output reported.

**Technical skills demonstrated:**

- Systemd service administration.
- Cron troubleshooting.
- Process inspection.
- Journal investigation.
- Runtime and startup configuration analysis.
- Scheduled output verification.

**Verification limitation:** The exact active crontab entry and post-reboot execution results were not retained.

[View Complete INC-003 Ticket](INC-003-scheduled-task-failure.md)

---

### INC-004 — SSH & Shared File Failure

**Completion date:** September 1, 2026.

**Reported issue:** Remote SSH access and shared-file modification were unavailable.

**Identified fault conditions:**

- Inactive SSH service and socket.
- Unavailable expected SSH listener.
- Insufficient shared-file group permissions.

The affected shared file lacked the group write permission required for modification.

**Corrective actions:**

- Restored SSH socket and service operation.
- Restored group read and write permissions on the affected shared file.

**Verification:**

- Verified SSH service and socket activity.
- Verified TCP listener availability.
- Validated SSH configuration.
- Successfully established remote SSH access as `labadmin`.
- Successfully modified the shared file as `junior1`.

**Outcome:** SSH access and shared-file modification restored within the tested scope.

**Technical skills demonstrated:**

- Independent multi-fault troubleshooting.
- SSH service and socket administration.
- TCP listener diagnostics.
- Remote connectivity verification.
- Linux access-control troubleshooting.
- Targeted permission remediation.
- Separate functional verification.

**Verification limitations:**

- Successful remote authentication as `junior1` was not separately established.
- The final shared-file permission mode is derived from the documented initial mode and corrective commands.
- A corrective SSH enablement change and post-reboot SSH verification were not documented.

[View Complete INC-004 Ticket](INC-004-ssh-and-shared-file-failure.md)

---

### INC-005 — Scheduled Log Update Failure

**Completion date:** September 2, 2026.

**Reported issue:** A scheduled task was no longer appending expected output to its destination log file.

**Identified fault conditions:**

- Inactive cron service.
- Disabled cron startup configuration.
- Incorrect destination file ownership affecting write access.

**Corrective actions:**

- Started and enabled cron.
- Corrected destination file ownership.
- Established the intended file permission mode.

The documented file corrections were:

```bash
sudo chown labadmin:labadmin /home/labadmin/support-lab/cron-test.log
sudo chmod 644 /home/labadmin/support-lab/cron-test.log
```

**Verification:**

- Verified active cron service.
- Verified cron startup enablement.
- Successfully appended verification content manually.
- Inspected the resulting log contents.

**Outcome:** Both identified fault areas corrected and manual output verified.

**Technical skills demonstrated:**

- Independent multi-component troubleshooting.
- Scheduler administration.
- Service enablement configuration.
- File ownership and permission analysis.
- Log destination troubleshooting.
- Functional output verification.
- Continued investigation following partial remediation.

**Verification limitation:** Automatic execution of the original scheduled task following remediation was not independently established.

Successful manual log writing must not be represented as successful automatic scheduled execution.

[View Complete INC-005 Ticket](INC-005-scheduled-log-update-failure.md)

---

### INC-006 — Scheduled Application Logging Failure

**Completion date:** September 2, 2026.

**Reported issue:** A scheduled application process stopped generating expected log output, and new-file creation returned the following error:

```text
No space left on device
```

**Identified fault conditions:**

1. Incorrect directory ownership.
2. Filesystem inode exhaustion.
3. Inactive cron service.

The affected directory was:

`/mnt/ticket006`

The filesystem retained available data-block capacity but had exhausted its available inodes.

This distinction established inode exhaustion as the cause of the documented new-file creation failure rather than ordinary data-block exhaustion.

**Corrective actions:**

- Corrected directory ownership.
- Removed disposable excessive files to recover available inodes.
- Restored cron service operation.

**Verification:**

- Directory access reported restored.
- Inode availability recovered.
- Cron service and process activity verified.
- Cron startup enablement verified.
- New scheduled application log output reported.

**Outcome:** Multi-fault recovery completed, with scheduled application output reported restored.

**Technical skills demonstrated:**

- Independent multi-fault investigation.
- Filesystem ownership troubleshooting.
- Storage capacity inspection.
- Inode utilization analysis.
- Controlled filesystem cleanup.
- Cron service diagnostics.
- Application log verification.
- Continued investigation following partial remediation.

**Verification limitations:**

- The exact scheduled command and executing account were not retained.
- The underlying filesystem implementation was not established.
- A separate successful repetition of the original file-creation test was not retained.
- Cron enablement was verified rather than corrected.
- Post-reboot scheduled execution was not established.

Inode exhaustion explains the inability to allocate an inode for a new file. It does not necessarily prevent appending to an existing file when sufficient data-block capacity and applicable write permissions remain available.

The independent storage environment used in this ticket is separate from the guided storage environment at `/mnt/storage-lab`.

[View Complete INC-006 Ticket](INC-006-application-logging-failure.md)

---

## 2. Technical Competency Matrix

| Technical Competency | Applicable Tickets |
|---|---|
| IPv4 networking and routing | INC-001 |
| Network connectivity diagnostics | INC-001, INC-004 |
| User and group identity inspection | INC-002, INC-004 |
| File ownership and permissions | INC-002, INC-004, INC-005, INC-006 |
| Systemd service administration | INC-003, INC-004, INC-005, INC-006 |
| SSH service and socket administration | INC-004 |
| Cron and scheduled task administration | INC-003, INC-005, INC-006 |
| Filesystem capacity and inode analysis | INC-006 |
| Application logging and output verification | INC-005, INC-006 |
| Multi-fault troubleshooting | INC-004, INC-005, INC-006 |
| Structured troubleshooting and documentation | All six tickets |

---

## 3. Troubleshooting Methodology

Each independent ticket follows a structured diagnostic approach.

```mermaid
flowchart TD
    A["Identify Reported Issue"]
    B["Reproduce Symptom"]
    C["Collect Diagnostic Evidence"]
    D["Identify Fault Conditions"]
    E["Apply Targeted Correction"]
    F["Retest Affected Operation"]
    G{"Functionality Restored?"}
    H["Investigate Remaining Faults"]
    I["Verify Resulting State"]
    J["Document Findings and Limitations"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G -->|No| H
    H --> C
    G -->|Yes| I
    I --> J
```

The investigations emphasize:

- Inspecting system state before making changes.
- Distinguishing symptoms from underlying causes.
- Collecting relevant diagnostic evidence.
- Isolating affected infrastructure components.
- Applying targeted corrective actions.
- Continuing investigation when additional faults remain.
- Retesting the original affected operation.
- Distinguishing runtime recovery from persistent recovery.
- Documenting technical findings and evidence limitations.

The diagram represents the general troubleshooting methodology rather than a separately retained execution record for every ticket.

See [Troubleshooting Methodology](../../documentation/troubleshooting-methodology.md) for additional diagnostic guidance.

---

## 4. Technologies & Diagnostic Tools

### Infrastructure and Services

| Technology | Application |
|---|---|
| Ubuntu Server | Linux infrastructure administration |
| Oracle VirtualBox | Virtualized lab environment |
| VirtualBox NAT | Guest network connectivity |
| OpenSSH | Remote administration |
| systemd | Service and socket administration |
| cron | Scheduled task execution |
| journald | System and service log investigation |

### Network and Service Diagnostics

| Command | Purpose |
|---|---|
| `ip addr` | Inspect interface addressing |
| `ip link` | Inspect interface state |
| `ip route` | Inspect routing information |
| `ping` | Test applicable IP connectivity |
| `systemctl` | Inspect and manage systemd units |
| `pgrep` | Identify matching processes |
| `ss` | Inspect sockets and TCP listeners |
| `sshd -t` | Validate SSH daemon configuration |

### Identity, Permissions and Storage

| Command | Purpose |
|---|---|
| `id` | Inspect user and group identities |
| `getent group` | Retrieve group information |
| `ls -l` | Inspect file ownership and permissions |
| `ls -ld` | Inspect directory ownership and permissions |
| `chmod` | Modify permission bits |
| `chown` | Modify ownership |
| `df -h` | Inspect filesystem data-block capacity |
| `df -i` | Inspect inode utilization |
| `touch` | Test file creation |

### Scheduled Tasks and Logging

| Command | Purpose |
|---|---|
| `crontab -l` | Inspect user crontab entries |
| `journalctl` | Investigate system and service journals |
| `cat` | Inspect file contents |
| `tail` | Inspect recent file contents |
| `grep` | Filter matching text |

These commands summarize diagnostic capabilities relevant to the documented investigations.

See [Linux Command Reference](../../documentation/command-reference.md) for detailed command explanations and supplementary diagnostic guidance.

---

## 5. Ticket Completion & Verification

| Ticket | Completion | Verification Outcome |
|---|---|---|
| INC-001 | Independent | Runtime connectivity restored |
| INC-002 | Independent | Shared-file modification verified |
| INC-003 | Independent | Scheduled execution reported restored |
| INC-004 | Independent | SSH and file access restored within tested scope |
| INC-005 | Independent | Scheduler recovery and manual output verified |
| INC-006 | Independent | Multi-fault recovery and scheduled output reported |

**Independent troubleshooting completion: 6 of 6 tickets.**

Independent completion describes how the investigations were performed.

It does not imply that every possible functional, account-specific, or persistence verification was completed.

### Important Verification Distinctions

| Component State | Functional Verification |
|---|---|
| Default route present | Successful external connectivity |
| Correct group membership | Successful intended file operation |
| SSH service active | Successful remote authentication |
| Cron service active | Expected automatic scheduled output |
| Log destination writable | Successful intended log generation |
| Free filesystem blocks | Available storage capacity |
| Free inodes | Ability to allocate new filesystem objects, subject to other requirements |

These distinctions reinforce the importance of verifying the original affected operation rather than relying exclusively on component-state inspection.

---

## 6. Documentation Standards

The individual troubleshooting tickets document:

- Incident overview.
- Reported issue.
- Lab environment.
- Technologies and tools.
- Diagnostic investigation.
- Identified fault conditions.
- Corrective actions.
- Functional verification.
- Technical lessons.
- Evidence and verification limitations.

The individual ticket documents provide the detailed technical procedures and recorded findings summarized in this README.

---

## 7. Professional Relevance

The independent troubleshooting portfolio demonstrates practical competencies relevant to:

| Professional Role | Relevant Competencies |
|---|---|
| NOC Technician or Analyst | Network diagnostics and service availability |
| Technical Support Engineer | Fault isolation and functional verification |
| Linux Support Engineer | Services, permissions, processes, and storage |
| Application Support Analyst | Scheduling, application dependencies, and logs |
| Linux Web Hosting Support | SSH, filesystem permissions, and service diagnostics |
| IT Infrastructure Support | System administration and targeted remediation |
| Junior Linux System Administrator | Linux configuration and troubleshooting |

The investigations reinforce practical application of networking, Linux administration, access control, service availability, storage diagnostics, and structured troubleshooting.

Particular emphasis is placed on identifying multiple contributing faults, making justified configuration changes, and verifying the resulting functionality.

---

## Scope & Evidence

All six troubleshooting tickets were independently completed within a controlled Linux homelab.

They do not represent professional production infrastructure incidents.

The documentation is based on original written technical records, documented commands, diagnostic observations, corrective actions, and verification results.

Homelab 1 does not contain a dedicated screenshot or packet capture portfolio.

Where exact command output, persistence testing, account-specific verification, or additional functional testing was not retained, those limitations are documented in the corresponding ticket.

The six independent tickets are separate from the foundational troubleshooting incidents and guided practice exercises.

---

## Related Documentation

- [Troubleshooting Portfolio Overview](../README.md)
- [Guided Troubleshooting Practice](../guided-practice/README.md)
- [Server Deployment & Configuration](../../01-server-deployment/README.md)
- [System Administration](../../02-system-administration/README.md)
- [Remote Administration](../../03-remote-administration/README.md)
- [Linux Command Reference](../../documentation/command-reference.md)
- [Troubleshooting Methodology](../../documentation/troubleshooting-methodology.md)
- [Main Repository README](../../README.md)
