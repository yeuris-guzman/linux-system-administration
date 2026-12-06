# Linux Troubleshooting & Incident Resolution

## Overview

This section documents structured Linux troubleshooting and incident resolution activities performed within the Ubuntu Server & Remote Administration homelab.

The exercises build upon the foundational competencies established during server deployment, Linux system administration, and remote administration.

The troubleshooting portfolio is organized into two distinct classifications:

- **Guided Troubleshooting Practice:** 21 structured scenarios designed to reinforce diagnostic techniques and technical understanding.
- **Independent Troubleshooting Tickets:** Six independently completed incident investigations involving fault isolation, corrective actions, functional verification, and technical documentation.

The independent troubleshooting tickets demonstrate practical problem-solving competencies relevant to Network Operations Center (NOC), Linux technical support, application support, and infrastructure operations.

## Objectives

- Apply structured Linux troubleshooting methodology.
- Reproduce reported failures when safe and appropriate.
- Diagnose network connectivity and routing failures.
- Investigate SSH connectivity and authentication problems.
- Analyze systemd service, socket, and process states.
- Investigate ownership, group membership, and permission failures.
- Diagnose filesystem capacity, inode exhaustion, and mount-related problems.
- Investigate scheduled task and application logging failures.
- Analyze system and service journal entries.
- Isolate multiple fault conditions within a single incident.
- Apply targeted corrective actions.
- Verify recovery through functional and affected-user testing.
- Document technical findings and verification limitations.

---

## 1. Troubleshooting Environment

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 Pro |
| Virtualization platform | Oracle VirtualBox 7.2.14 |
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
| Host SSH endpoint | `127.0.0.1:2222` |
| Guest SSH port | TCP 22 |
| Administrative account | `labadmin` |
| Practice account | `junior1` |
| Troubleshooting shared group | `support` |
| Service manager | systemd |
| Task scheduler | cron |
| Remote administration | OpenSSH |

The exercises were conducted within a controlled virtualized environment.

The observed guest IPv4 address represents a DHCP assignment rather than a permanently reserved or statically configured address.

The `support` group used during troubleshooting is distinct from the `linuxsupport` group used during foundational shared-directory administration.

Additional infrastructure details are documented in [Server Deployment & Configuration](../01-server-deployment/).

---

## 2. Troubleshooting Portfolio Structure

| Documentation | Classification | Scope |
|---|---|---|
| [Completed Independent Incidents](completed-incidents/) | Independent | 6 completed troubleshooting tickets |
| [Guided Troubleshooting Practice](guided-practice/) | Guided | 21 documented practice scenarios |
| [Linux Troubleshooting Methodology](../documentation/troubleshooting-methodology.md) | Supporting reference | Diagnostic workflows and decision guidance |
| [Linux Command Reference](../documentation/command-reference.md) | Supporting reference | Administration and diagnostic commands |

### Activity Classification

```mermaid
flowchart TD
    A["Ubuntu Server Homelab"]
    B["Foundational Administration"]
    C["Guided Troubleshooting Practice"]
    D["Independent Troubleshooting Tickets"]
    E["21 Guided Scenarios"]
    F["6 Independent Tickets"]
    G["Technical Documentation and Verification"]

    A --> B
    B --> C
    B --> D
    C --> E
    D --> F
    E --> G
    F --> G
```

Foundational administration establishes the technical knowledge required to investigate Linux infrastructure and service failures.

Guided scenarios reinforce diagnostic procedures through structured practice.

Independent troubleshooting tickets document separately completed incident investigations.

Foundational exercises and guided scenarios are not counted as additional independent troubleshooting tickets.

---

## 3. Independent Troubleshooting Tickets

Six troubleshooting tickets were completed independently between August 31 and September 2, 2026.

Each ticket documents a controlled technical incident, diagnostic findings, corrective actions, and verification results.

### Independent Incident Index

| Ticket | Incident | Primary Technical Domain | Completion Date |
|---|---|---|---|
| INC-001 | [External Connectivity Failure](completed-incidents/INC-001-external-connectivity-failure.md) | IPv4 routing | August 31, 2026 |
| INC-002 | [Shared File Permission Failure](completed-incidents/INC-002-shared-file-permission-failure.md) | Linux permissions | August 31, 2026 |
| INC-003 | [Scheduled Task Failure](completed-incidents/INC-003-scheduled-task-failure.md) | Cron and service management | September 1, 2026 |
| INC-004 | [SSH & Shared File Failure](completed-incidents/INC-004-ssh-and-shared-file-failure.md) | Remote access and permissions | September 1, 2026 |
| INC-005 | [Scheduled Log Update Failure](completed-incidents/INC-005-scheduled-log-update-failure.md) | Cron and file ownership | September 2, 2026 |
| INC-006 | [Application Logging Failure](completed-incidents/INC-006-application-logging-failure.md) | Storage, permissions, and cron | September 2, 2026 |

All six tickets represent independently completed homelab investigations rather than production support cases.

---

## 4. Independent Incident Summaries

### INC-001 — External Connectivity Failure

**Technical domain:** Network connectivity and IPv4 routing.

The Ubuntu Server virtual machine experienced external IPv4 connectivity failure despite retaining a configured network interface and local subnet connectivity.

#### Diagnostic Findings

| Investigation | Documented Finding |
|---|---|
| Network interface | `enp0s3` reported UP |
| IPv4 address | `10.0.2.15/24` present |
| Local subnet route | Present |
| Default IPv4 route | Missing |
| Gateway connectivity | Successful; 0% packet loss |
| External IPv4 test | `Network is unreachable` |

The missing default route prevented traffic to the tested external destination from being routed through the VirtualBox NAT gateway.

#### Corrective Action

```bash
sudo ip route add default via 10.0.2.2 dev enp0s3
```

#### Verification

- Inspected the restored default route.
- Retested connectivity to `10.0.2.2`.
- Successfully retested external IPv4 ICMP connectivity to `8.8.8.8`.

The corrective action restored runtime routing functionality.

Persistent route configuration, post-reboot behavior, and the underlying reason for the original route removal were not independently established.

Successful ICMP connectivity does not independently establish DNS resolution or application-layer functionality.

[View INC-001 — External Connectivity Failure](completed-incidents/INC-001-external-connectivity-failure.md)

---

### INC-002 — Shared File Permission Failure

**Technical domain:** User identity, group membership, and file permissions.

The `junior1` practice account could not modify a shared file despite belonging to the intended support group.

The original write attempt returned `Permission denied`.

#### Diagnostic Findings

| Attribute | Initial Configuration |
|---|---|
| Affected account | `junior1` |
| Shared file | `/tmp/shared-team.txt` |
| File owner | `root` |
| Owning group | `support` |
| Group membership | `junior1` belonged to `support` |
| Initial permission mode | `0640` |
| Identified fault | Missing group write permission |

The existing ownership was consistent with the intended shared-group access model.

#### Corrective Action

```bash
sudo chmod g+w /tmp/shared-team.txt
```

#### Verification

| Attribute | Verified Result |
|---|---|
| File ownership | `root:support` retained |
| Permission mode | `0660` |
| Affected-user write test | Successful |
| Appended file content | Verified |

The corrective action restored write permission through the owning group's permission class.

No ownership or group membership change was required.

The permission change applied to eligible members of the owning group rather than granting exclusive access to `junior1`.

[View INC-002 — Shared File Permission Failure](completed-incidents/INC-002-shared-file-permission-failure.md)

---

### INC-003 — Scheduled Task Failure

**Technical domain:** Cron scheduling and systemd service management.

A scheduled task failed to produce its expected output.

#### Diagnostic Findings

| Investigation | Documented Finding |
|---|---|
| Cron runtime state | Inactive |
| Cron unit enablement | Disabled |
| Cron process | No matching process observed |
| Journal investigation | Clean service deactivation |

The inactive cron service prevented normal cron-managed scheduled execution.

The disabled unit configuration affected automatic startup through its enablement mechanism but would not independently prevent execution if cron were already running.

The retained journal evidence did not establish who or what initiated the original service interruption.

#### Corrective Actions

```bash
sudo systemctl start cron
sudo systemctl enable cron
```

#### Verification

- Verified that cron was active.
- Verified that cron was enabled.
- Verified running cron process availability.
- Observed new timestamps produced by a controlled scheduled test.

The original report presents the test crontab entry as a commented example. The reported timestamp verification is retained without treating that example as a captured active crontab configuration.

The incident demonstrates the distinction between current service activity, unit enablement, and successful scheduled execution.

Recovery of every original scheduled workload and successful startup following a reboot were not independently established.

[View INC-003 — Scheduled Task Failure](completed-incidents/INC-003-scheduled-task-failure.md)

---

### INC-004 — SSH & Shared File Failure

**Technical domain:** Remote administration, service availability, and Linux permissions.

The `junior1` practice account reported problems involving remote SSH access and shared-file modification.

The investigation identified separate SSH availability and file permission faults.

#### Diagnostic Findings

| Fault Area | Documented Finding |
|---|---|
| SSH service | Inactive |
| SSH socket | Inactive |
| SSH daemon processes | No matching processes observed |
| Guest SSH listener | No TCP port 22 listener observed |
| SSH journal | Service termination and deactivation events |
| Shared file | `/tmp/shared-team.txt` |
| File owner | `root` |
| Owning group | `support` |
| Group membership | `junior1` belonged to `support` |
| Initial permission mode | `0600` |
| Permission fault | Missing group read and write permissions |

The SSH journal entries were consistent with orderly service termination and deactivation.

They did not independently establish the initiator of the original interruption.

#### Corrective Actions

The SSH socket and service were started:

```bash
sudo systemctl start ssh.socket
sudo systemctl start ssh
```

The required shared-file group permissions were restored:

```bash
sudo chmod g+r /tmp/shared-team.txt
sudo chmod g+w /tmp/shared-team.txt
```

The resulting permission progression can be derived from the documented commands:

| Stage | Permission Mode |
|---|---|
| Initial documented mode | `0600` |
| After adding group read permission | `0640` |
| After adding group write permission | `0660` |

The intermediate and final numeric modes are derived technical findings rather than separately captured permission output.

#### Verification

| Verification Area | Documented Result |
|---|---|
| SSH service and socket | Resulting activity inspected |
| SSH configuration | Validation performed |
| SSH listener | TCP port 22 inspected |
| SSH process | Daemon availability inspected |
| Remote access | Successful SSH login as `labadmin` |
| Shared-file modification | Successful as `junior1` |

Configuration validation was one verification step and did not independently establish successful remote connectivity.

The successful remote login and affected-user file modification provided separate functional verification.

Remote SSH authentication using `junior1` was not independently established.

SSH service and socket enablement were inspected, but a corrective enablement change is not documented.

[View INC-004 — SSH & Shared File Failure](completed-incidents/INC-004-ssh-and-shared-file-failure.md)

---

### INC-005 — Scheduled Log Update Failure

**Technical domain:** Scheduled tasks, file ownership, and application output.

A scheduled task associated with the `labadmin` practice environment failed to update its expected log file.

#### Diagnostic Findings

| Attribute | Initial Finding |
|---|---|
| Cron runtime state | Inactive |
| Cron unit enablement | Disabled |
| Output destination | `/home/labadmin/support-lab/cron-test.log` |
| File owner | `root` |
| Owning group | `root` |
| Permission mode | `0644` |
| Access fault | Expected non-root writer lacked ordinary write permission |

The incident involved separate scheduler availability and file ownership conditions.

#### Corrective Actions

The cron service was started and enabled:

```bash
sudo systemctl start cron
sudo systemctl enable cron
```

The log file ownership was corrected and the intended permission mode was retained:

```bash
sudo chown labadmin:labadmin /home/labadmin/support-lab/cron-test.log
sudo chmod 644 /home/labadmin/support-lab/cron-test.log
```

The ownership change was the principal file-access correction.

The `chmod 644` operation retained the intended permission mode rather than introducing additional write permission.

#### Verification

- Verified that cron was active and enabled.
- Inspected the resulting file ownership and permissions.
- Successfully performed a manual log append.
- Verified the appended entry.

The documented manual verification used:

```bash
echo "verification entry" >> /home/labadmin/support-lab/cron-test.log
cat /home/labadmin/support-lab/cron-test.log
```

The corrective actions addressed the documented scheduler and file-access faults.

However, successful automatic execution of the scheduled workload was not independently established by the retained evidence.

The exact scheduled execution account and post-reboot behavior also remain unverified.

[View INC-005 — Scheduled Log Update Failure](completed-incidents/INC-005-scheduled-log-update-failure.md)

---

### INC-006 — Application Logging Failure

**Technical domain:** Filesystem permissions, inode exhaustion, cron, and application logging.

A scheduled process stopped producing its expected application log output within a controlled troubleshooting directory.

The investigation identified multiple fault conditions requiring sequential troubleshooting across separate infrastructure layers.

#### Initial Diagnostic Findings

| Fault Area | Documented Finding |
|---|---|
| Affected directory | `/mnt/ticket006` |
| Initial directory owner | `root` |
| Expected practice account | `labadmin` |
| File creation failure | `No space left on device` |
| Filesystem data-block capacity | Available |
| Filesystem inode availability | Exhausted |
| Cron runtime state | Inactive |
| Application output | Expected log updates absent |

#### Filesystem Investigation

The filesystem was investigated using both data-block and inode accounting.

```bash
df -h /mnt/ticket006
df -i /mnt/ticket006
```

| Measurement | Documented Value |
|---|---|
| Filesystem size | Approximately 16M |
| Used capacity | Approximately 24K |
| Available capacity | Approximately 15M |
| Data-block utilization | Approximately 1% |
| Initial inode utilization | 100% |
| Initial free inodes | 0 |
| Post-cleanup inode utilization | Approximately 5% |

The measurements reflect the rounded values retained in the original incident report.

The filesystem had available data-block capacity but no available inodes.

Creating new files normally requires available inode resources. Appending to an existing file does not normally require allocating a new inode.

Inode exhaustion therefore explains the documented file-creation failure but does not independently establish the complete cause of every missing application log update.

#### Sequential Fault Isolation

**Stage 1 — Directory ownership**

The affected directory ownership was corrected:

```bash
sudo chown labadmin /mnt/ticket006
```

The resulting ownership was inspected.

A subsequent file-creation attempt still returned `No space left on device`.

The ownership correction did not resolve the remaining filesystem resource problem.

**Stage 2 — Inode exhaustion**

The filesystem investigation identified 100% inode utilization despite available data-block capacity.

The documented cleanup targeted controlled practice files:

```bash
sudo rm -f /mnt/ticket006/log-*
```

The `log-*` expression is a shell-expanded filename pattern.

This command represents a lab-specific corrective action rather than a general-purpose production cleanup recommendation.

The command is nonrecursive and targets matching paths expanded by the shell before `sudo` executes `rm`.

Inode utilization subsequently decreased to approximately 5%.

The expected scheduled application output remained absent, requiring further investigation.

**Stage 3 — Cron service availability**

The scheduler investigation identified:

- An inactive cron service.
- No matching running cron process.
- Journal evidence of prior cron activity followed by a service stop.

The cron service was started:

```bash
sudo systemctl start cron
```

#### Verification

| Verification Area | Documented Result |
|---|---|
| Directory ownership | Corrected and inspected |
| Inode utilization | Reduced from 100% to approximately 5% |
| Cron runtime state | Active |
| Cron process | Running process observed |
| Cron unit enablement | Enabled at final inspection |
| Application log | `application.log` present |
| Application output | New entries and increasing file size observed |

The investigation continued after each corrective action until the remaining documented faults had been addressed and new application output was observed.

#### Verification Limitations

- A separate successful post-cleanup file-creation test was not captured.
- The exact filesystem type was not established.
- The complete scheduled task configuration and execution account were not retained.
- The exact process responsible for every new log entry was not independently established.
- A separate corrective cron enablement operation was not documented.
- Post-reboot behavior was not independently verified.

The incident demonstrates multi-layer troubleshooting involving ownership, filesystem resource availability, scheduler state, and application output.

[View INC-006 — Application Logging Failure](completed-incidents/INC-006-application-logging-failure.md)

---

## 5. Independent Incident Analysis

### Principal Fault Conditions

| Ticket | Identified Fault Conditions |
|---|---|
| INC-001 | Missing default IPv4 route |
| INC-002 | Missing group write permission |
| INC-003 | Inactive cron service and disabled unit enablement |
| INC-004 | Inactive SSH service/socket and insufficient shared-file permissions |
| INC-005 | Inactive/disabled cron service and incorrect log file ownership |
| INC-006 | Incorrect directory ownership, inode exhaustion, and inactive cron service |

These findings identify documented operational fault conditions.

They do not necessarily establish the underlying event or actor responsible for introducing each condition.

### Potential Infrastructure and Application Dependencies

```mermaid
flowchart TD
    A["Reported Application or Service Failure"]
    B["Investigate Relevant Dependencies"]
    C["Network Connectivity"]
    D["Service and Process Availability"]
    E["Execution Identity and Permissions"]
    F["Filesystem Capacity and Inodes"]
    G["Scheduled Execution"]
    H["Application Configuration and Output"]
    I["Correlate Evidence and Isolate Faults"]
    J["Functional Verification"]

    A --> B
    B --> C
    B --> D
    B --> E
    B --> F
    B --> G
    B --> H
    C --> I
    D --> I
    E --> I
    F --> I
    G --> I
    H --> I
    I --> J
```

The diagram represents potential investigation areas rather than mandatory dependencies for every application or service.

Not every incident involves network connectivity, scheduled execution, or every other illustrated technical layer.

### Independent Incident Verification Boundaries

| Ticket | Documented Result | Remaining Limitation |
|---|---|---|
| INC-001 | Gateway and external IPv4 ICMP connectivity restored | Persistent routing configuration unverified |
| INC-002 | Shared-file modification restored for `junior1` | Permission change applies to the owning group |
| INC-003 | Cron recovery and new scheduled test timestamps | Original workloads and reboot behavior unverified |
| INC-004 | SSH login as `labadmin`; file modification as `junior1` | Remote login as `junior1` unverified |
| INC-005 | Cron active/enabled and successful manual log append | Automatic scheduled execution unverified |
| INC-006 | Restored inode availability, active cron, and new log output | Exact process attribution and separate successful file-creation test unverified |

All six tickets were independently completed.

Completion of an investigation does not imply that every possible verification procedure, persistence test, or underlying cause investigation was performed.

---

## 6. Guided Troubleshooting Practice

The guided practice documentation contains 21 scenarios organized into six technical categories.

| Category | Scenarios |
|---|---:|
| SSH troubleshooting | 3 |
| Network troubleshooting | 5 |
| Service and process troubleshooting | 4 |
| Ownership and permission troubleshooting | 3 |
| Storage and filesystem troubleshooting | 3 |
| Log investigation | 3 |
| **Total** | **21** |

### SSH Troubleshooting

| Scenario | Investigation Focus |
|---|---|
| SSH Service or Socket Unavailable | Service, socket, process, and listener state |
| Incorrect SSH Connection Port | Client destination and NAT forwarding |
| SSH Authentication Failure | Authentication behavior and diagnostic evidence |

### Network Troubleshooting

| Scenario | Investigation Focus |
|---|---|
| Network Interface Down | Interface administrative and operational state |
| Missing IPv4 Address | Address assignment and network configuration |
| Missing Default Route | Routing and gateway connectivity |
| DNS Resolution Failure | Resolver configuration and hostname resolution |
| NOC-Style Connectivity Incident | Structured network fault isolation |

### Service and Process Troubleshooting

| Scenario | Investigation Focus |
|---|---|
| Service Stopped — Cron | Runtime service activity |
| Service Disabled at Boot — Cron | Unit enablement and startup configuration |
| Service Fails Due to Bad Configuration — SSH | Configuration validation and service recovery |
| Excessive CPU Utilization | Process identification and controlled termination |

### Ownership and Permission Troubleshooting

| Scenario | Investigation Focus |
|---|---|
| Incorrect File Ownership | User identity and resource ownership |
| Incorrect Permission Mode | Applicable permission class and required access |
| User Missing Required Group Membership | Supplementary groups and affected-user verification |

### Storage and Filesystem Troubleshooting

| Scenario | Investigation Focus |
|---|---|
| Filesystem Data-Block Exhaustion | Available filesystem capacity |
| Filesystem Inode Exhaustion | Available inode resources |
| Filesystem Not Mounted | Mount state and filesystem availability |

### Log Investigation

| Scenario | Investigation Focus |
|---|---|
| Failed SSH Authentication Investigation | Authentication-related diagnostic evidence |
| Historical Service Failure Investigation | Service events and historical journal entries |
| System-Wide Log Investigation | Severity, timing, and relevant system events |

The scenario titles summarize the guided practice topics.

The guided documentation describes structured scenarios, diagnostic procedures, corrective actions, and expected verification results.

It is not presented as a complete raw execution transcript establishing that every documented command and expected result was independently captured.

[View Guided Troubleshooting Practice](guided-practice/)

---

## 7. Guided Storage Troubleshooting Environment

The guided storage scenarios use a controlled file-backed filesystem to investigate filesystem capacity, inode availability, and mount-related failures.

| Component | Configuration |
|---|---|
| Backing image | `/tmp/storage-lab.img` |
| Image size | 100 MiB |
| Filesystem | ext4 |
| Mount method | Loop device |
| Mount location | `/mnt/storage-lab` |
| Primary purpose | Controlled filesystem troubleshooting |

### Guided Storage Architecture

```mermaid
flowchart TD
    A["Ubuntu Server"]
    B["Underlying Filesystem"]
    C["File-Backed Image - 100 MiB"]
    D["Loop Block Device"]
    E["ext4 Filesystem"]
    F["Mount Point - /mnt/storage-lab"]
    G["Data-Block Exhaustion Scenario"]
    H["Inode Exhaustion Scenario"]
    I["Missing Mount Scenario"]

    A --> B
    B -->|"Stores backing image"| C
    C --> D
    D --> E
    E -->|"Mounted at"| F
    F --> G
    F --> H
    F --> I
```

The file-backed environment is intended to contain storage exhaustion exercises within a disposable practice filesystem.

However, the backing image still consumes underlying storage capacity.

Writing to an unmounted mount-point directory may consume space on the underlying filesystem instead of the intended practice filesystem.

The guided ext4 environment is distinct from the `/mnt/ticket006` environment documented in INC-006.

Its filesystem configuration does not establish the filesystem type used during the independent incident.

### Operational Safety

Before performing comparable storage exercises, administrators should verify:

- The intended backing image or block device.
- The exact mount point and mounted filesystem.
- Available underlying storage capacity.
- The scope of formatting, file creation, and removal operations.
- Applicable evidence-preservation requirements.

A supplementary exact mount-point verification command is:

```bash
findmnt --mountpoint /mnt/storage-lab
```

The resulting mount information should be checked against the expected source and filesystem type.

This command is supplementary operational safety guidance rather than a claim that this exact syntax was executed during the original guided exercise.

Detailed storage procedures are maintained in the [Guided Troubleshooting Practice](guided-practice/) documentation.

---

## 8. Structured Troubleshooting Methodology

The troubleshooting portfolio follows an evidence-driven approach centered on fault isolation, targeted corrective actions, and functional verification.

**Inspect → Understand → Act → Verify**

### General Troubleshooting Workflow

```mermaid
flowchart TD
    A["Identify Reported Symptom and Scope"]
    B["Reproduce Failure When Safe and Appropriate"]
    C["Inspect System State and Collect Evidence"]
    D["Identify Affected Technical Layer"]
    E{"Supported Fault Identified?"}
    F["Apply Smallest Justified Correction"]
    G["Retest Original Operation"]
    H{"Required Functionality Restored?"}
    I["Verify Resulting State and Required Persistence"]
    J["Document Findings and Limitations"]
    K{"Further Investigation Feasible?"}
    L["Escalate with Collected Evidence"]

    A --> B
    B --> C
    C --> D
    D --> E
    E -->|"Yes"| F
    E -->|"No"| K
    F --> G
    G --> H
    H -->|"Yes"| I
    I --> J
    H -->|"No"| K
    K -->|"Yes"| C
    K -->|"No"| L
```

The workflow represents general troubleshooting guidance rather than a verbatim execution sequence for every incident.

Persistence verification applies when required by the intended configuration or operational objective.

### Core Troubleshooting Principles

- Confirm the affected system, account, resource, and reported operation.
- Reproduce the failure when safe and practical.
- Collect relevant evidence before making changes.
- Investigate dependencies in a logical order.
- Distinguish symptoms from supported fault conditions.
- Avoid unnecessary restarts, reboots, and broad permission changes.
- Apply the smallest justified corrective action.
- Retest the originally affected operation.
- Continue investigating when additional faults remain.
- Verify persistence where required.
- Document unresolved conditions and escalate when necessary.

The detailed decision workflows are maintained in the [Linux Troubleshooting Methodology](../documentation/troubleshooting-methodology.md).

---

## 9. Diagnostic Tools & Workflows

### Network Connectivity Investigation

```mermaid
flowchart TD
    A["Reported Connectivity Failure"]
    B["Inspect Interface, IP Address and Routes"]
    C["Test Gateway Connectivity"]
    D["Test External IP Connectivity"]
    E["Investigate DNS Resolution"]
    F["Test Required Application Connectivity"]
    G{"Required Functionality Verified?"}
    H["Document Results"]
    I["Investigate Relevant Failure and Correct Supported Fault"]
    J["Retest Original Operation"]

    A --> B
    B -->|"Relevant State Valid"| C
    C -->|"Successful"| D
    D -->|"Successful"| E
    E -->|"Successful"| F
    F --> G
    G -->|"Yes"| H
    G -->|"No"| I
    B -->|"Fault Identified"| I
    C -->|"Failure"| I
    D -->|"Failure"| I
    E -->|"Failure"| I
    I --> J
    J -->|"Restored"| H
    J -->|"Still Failing"| B
```

This workflow illustrates a general investigation sequence.

The applicable steps depend on the reported symptom and required functionality. DNS and application testing may not be necessary for an incident limited to IPv4 routing.

ICMP failures must be interpreted in context because filtering or destination behavior may affect ping responses.

An identified fault should be corrected and retested before proceeding to unrelated diagnostic layers.

### Diagnostic Command Reference

| Investigation Area | Representative Commands |
|---|---|
| Network interface | `ip link`, `ip addr` |
| Routing | `ip route` |
| Gateway connectivity | `ping -c 4 10.0.2.2` |
| External IPv4 connectivity | `ping -c 4 8.8.8.8` |
| Resolver configuration | `resolvectl status` |
| Hostname resolution | `resolvectl query <hostname>` |
| HTTP response headers | `curl -I <URL>` |
| Host-side TCP testing | `Test-NetConnection 127.0.0.1 -Port 2222` |
| SSH client diagnostics | `ssh -v -p 2222 labadmin@127.0.0.1` |
| Unit state | `systemctl status <unit>` |
| Runtime activity | `systemctl is-active <unit>` |
| Unit enablement | `systemctl is-enabled <unit>` |
| Process availability | `pgrep -a <process>` |
| Listening TCP sockets | `ss -tlnp` |
| SSH configuration validation | `sudo sshd -t` |
| Resource utilization | `top`, `ps aux` |
| User and group identity | `id`, `whoami` |
| Account information | `getent passwd <user>` |
| Group information | `getent group <group>` |
| File permissions | `ls -l <file>` |
| Directory permissions | `ls -ld <directory>` |
| Ownership correction | `chown`, `chgrp` |
| Permission correction | `chmod` |
| Affected-user context | `su - <user>` |
| Block device inspection | `lsblk` |
| Filesystem capacity | `df -h <path>` |
| Inode availability | `df -i <path>` |
| Mount investigation | `findmnt`, `losetup` |
| Current user's scheduled tasks | `crontab -l` |
| Service journal | `journalctl -u <unit>` |
| Recent journal entries | `journalctl -n 20` |
| Error and higher-severity entries | `journalctl -p err` |
| Current boot journal | `journalctl -b` |
| Previous available boot | `journalctl -b -1` |
| Log inspection | `less <file>`, `cat <file>` |
| Text filtering | `grep <pattern> <file>` |
| Recent file content | `tail -n 10 <file>` |
| Live file observation | `tail -f <file>` |

Placeholder arguments must be replaced with the intended resource names or values before execution.

The commands summarize relevant operations across the foundational exercises, guided scenarios, independent tickets, and supporting references.

They do not establish that every listed command was executed during every troubleshooting scenario.

### Diagnostic Interpretation

| Investigation Area | Important Distinction |
|---|---|
| Network | ICMP connectivity does not establish DNS or application functionality |
| HTTP | Response headers do not establish complete application functionality |
| Services | Runtime activity and unit enablement are separate states |
| Processes | Process presence does not establish functional service availability |
| Sockets | A listening endpoint does not establish successful authentication |
| Identity | `whoami` identifies the effective user name; `id` provides user and group identity information |
| Permissions | Required access depends on the execution identity and applicable permission class |
| Filesystems | Available data-block capacity does not establish available inodes |
| Inodes | Inode accounting depends on filesystem support and implementation |
| Scheduling | `crontab -l` does not enumerate every system-wide scheduled task |
| Logs | Historical errors must be correlated with current symptoms and other evidence |

Process information displayed by `ss` may depend on execution privileges.

Historical journal availability depends on journal retention and accessible boot records.

Additional command syntax and diagnostic context are maintained in the [Linux Command Reference](../documentation/command-reference.md).

---

## 10. Functional Verification & Incident Documentation

### Verification Workflow

```mermaid
flowchart TD
    A["Corrective Action Applied"]
    B["Inspect Applicable Configuration and Runtime State"]
    C["Retest Original Operation"]
    D{"Expected Functionality Restored?"}
    E["Verify Required Output or Access"]
    F{"Persistence Verification Required?"}
    G["Verify Persistence When Safe and Appropriate"]
    H["Document Results and Remaining Limitations"]
    I["Continue Investigation or Escalate"]

    A --> B
    B --> C
    C --> D
    D -->|"Yes"| E
    D -->|"No"| I
    E --> F
    F -->|"Yes"| G
    F -->|"No"| H
    G -->|"Verified"| H
    G -->|"Failed"| I
    G -->|"Deferred"| H
```

The applicable verification procedures depend on the nature of the incident.

Not every corrective action requires a configuration change, service-state investigation, or reboot.

When required persistence testing cannot be performed safely, the remaining limitation should be documented.

### Functional Verification Examples

| Fault Category | Relevant Functional Verification |
|---|---|
| Network connectivity | Retest the originally affected destination |
| SSH connectivity | Establish a new authenticated remote session |
| File permissions | Retest the required operation as the affected user |
| Service availability | Verify the required service function |
| Scheduled task failure | Observe expected automatically generated output |
| Filesystem exhaustion | Verify resource availability and retest the affected operation |
| Application logging | Inspect newly generated application output |

These examples describe appropriate verification objectives rather than claims that every test was completed during every incident.

### Incident Documentation Structure

The independent troubleshooting tickets organize incident information around:

- Incident identification and classification.
- Affected environment and reported symptoms.
- Diagnostic investigation and collected evidence.
- Documented commands and observations.
- Identified fault conditions.
- Corrective actions.
- Functional verification.
- Technical findings.
- Remaining verification limitations.
- Relevant operational security considerations.

The documentation distinguishes observed results, derived technical findings, representative examples, and supplementary recommendations.

---

## 11. Confidentiality, Integrity & Availability

The troubleshooting activities reinforce operational security considerations relevant to Linux infrastructure support.

### Confidentiality

- Protect administrative credentials and authentication material.
- Verify expected SSH server identity.
- Restrict access to authorized accounts.
- Review sensitive logs and diagnostic information before publication.
- Avoid unnecessarily broad permission changes.
- Evaluate access granted to other authorized group members.
- Protect configuration files and authentication-related information.
- Avoid publishing passwords, private keys, or authentication tokens.

### Integrity

- Verify the intended administrative target before modification.
- Record initial fault conditions before applying corrections.
- Preserve relevant diagnostic evidence and logs before cleanup.
- Preserve required configuration before disruptive changes.
- Validate configuration syntax where applicable.
- Apply targeted ownership and permission corrections.
- Review destructive command targets and shell-expanded filename patterns.
- Verify the intended mounted filesystem before storage operations.
- Avoid modifying unrelated resources during incident resolution.
- Clearly label derived findings and representative command examples.

### Availability

- Maintain alternative administrative access where appropriate.
- Evaluate the impact of service and socket changes.
- Avoid unnecessary service restarts and system reboots.
- Verify process identity before termination.
- Evaluate filesystem capacity and inode availability.
- Confine storage exhaustion exercises to disposable practice environments.
- Investigate scheduler configuration, execution identity, and workload dependencies.
- Retest the originally affected operation.
- Verify configuration persistence where required and safe.
- Document unresolved operational dependencies.

These considerations represent recommended operational safeguards.

They are not presented as controls independently implemented during every troubleshooting scenario.

---

## 12. Technical Skills & Professional Relevance

### Technologies and Tools

| Technology | Application |
|---|---|
| Ubuntu Server | Linux infrastructure and troubleshooting |
| Oracle VirtualBox | Controlled virtualized environment |
| VirtualBox NAT | Guest connectivity and SSH port forwarding |
| Windows PowerShell | Host-side connectivity testing |
| OpenSSH | Remote administration and SSH diagnostics |
| Netplan | Persistent network configuration |
| systemd | Service and socket investigation |
| systemd journal | System and service event investigation |
| cron | Scheduled task administration |
| Linux ownership and permissions | Identity and access troubleshooting |
| LVM | Foundational storage inspection |
| ext4 and loop devices | Guided filesystem troubleshooting |
| Linux shell utilities | Diagnostic investigation and corrective actions |

### Technical Skills Demonstrated

| Technical Domain | Practical Competency |
|---|---|
| Network troubleshooting | Interface, IPv4 addressing, routing, and connectivity investigation |
| Remote administration | SSH connectivity, service, socket, and authentication diagnostics |
| Service management | Runtime activity and unit enablement analysis |
| Process investigation | Process identification and resource utilization analysis |
| Identity administration | User and supplementary group investigation |
| Access control | Ownership and permission fault isolation |
| Filesystem troubleshooting | Capacity, inode availability, and mount-state investigation |
| Scheduled task administration | Cron service and task-output investigation |
| Log analysis | Service events, historical entries, and application output |
| Multi-layer troubleshooting | Investigation of multiple interacting fault conditions |
| Corrective action | Targeted infrastructure and access configuration changes |
| Functional verification | Retesting affected operations and resulting system state |
| Incident documentation | Structured findings and verification boundaries |
| Operational security | Confidentiality, integrity, and availability considerations |

The skills summarized above reflect the combined foundational, guided, and independent troubleshooting portfolio.

### Professional Relevance

The troubleshooting portfolio reinforces competencies relevant to:

- Network Operations Center Technician.
- Network Operations Center Analyst.
- Linux Technical Support Engineer.
- Technical Support Engineer.
- Application Support Analyst.
- Infrastructure Support Technician.
- Linux Web Hosting Support.
- Junior Linux System Administrator.

The six independent tickets provide practical examples of technical investigation, fault isolation, targeted corrective actions, and functional verification within a controlled Linux environment.

---

## 13. Documentation, Evidence & Section Status

### Documentation Sources

| Source | Application |
|---|---|
| Lab-1 Troubleshooting-Scenarios-Portfolio-REVISED | Independent troubleshooting tickets |
| Lab-1 Guided Practice Scenarios | Guided troubleshooting exercises |
| Lab-1 Primary Lab Document | Foundational environment and administration context |
| Lab-1 Linux Troubleshooting Quick Reference & Decision Guide | Diagnostic methodology |
| Lab-1 Linux Command Reference | Command syntax and administrative reference |
| Lab-1 Linux Concepts, Command Understanding & Extensions | Supporting technical understanding |

### Evidence Classification

The troubleshooting documentation distinguishes:

- Documented commands and observations.
- Independently completed troubleshooting tickets.
- Guided troubleshooting procedures.
- Expected guided verification results.
- Derived technical findings.
- Reconstructed or representative command examples.
- Supplementary technical guidance.
- Remaining verification limitations.

Architecture and workflow diagrams are explanatory representations rather than original terminal captures.

The portfolio relies on documented lab observations and technical reports.

Representative commands and reconstructed diagrams are not presented as original screenshots or complete raw terminal transcripts.

### Scope & Limitations

This section does not claim:

- Production incident response experience.
- Enterprise NOC or help desk ticketing platform deployment.
- Production infrastructure outage remediation.
- Formal service-level agreement measurement.
- Automated incident detection or remediation.
- Centralized monitoring or SIEM deployment.
- Comprehensive forensic evidence acquisition.
- Complete root-cause identification for every incident.
- Verified configuration persistence following every corrective action.
- Successful automatic scheduled execution where only manual output was verified.
- Complete raw terminal output for every scenario.
- Implementation of every recommended operational safeguard.

### Section Status

| Activity | Status |
|---|---|
| Foundational troubleshooting competencies | Established |
| Guided troubleshooting scenarios | 21 documented |
| Independent troubleshooting tickets | 6 completed |
| Independent incident documentation | 6 prepared |
| Network connectivity troubleshooting | Completed |
| SSH troubleshooting | Completed |
| Ownership and permission troubleshooting | Completed |
| Service and scheduled task troubleshooting | Completed |
| Independent inode exhaustion investigation | Completed |
| Guided storage exhaustion procedures | Documented |
| Guided mount troubleshooting procedures | Documented |
| Log investigation | Completed |
| Troubleshooting methodology documentation | Prepared |
| Command reference documentation | Prepared |

The six independent troubleshooting tickets represent separately completed incident investigations.

Individual verification limitations remain documented within each ticket.

Guided scenarios and foundational exercises remain distinct from the independent incident count.

**Classification: Guided Linux Troubleshooting Practice and Independent Linux Troubleshooting Tickets.**

---

## Repository Navigation

### Independent Troubleshooting Tickets

- [INC-001 — External Connectivity Failure](completed-incidents/INC-001-external-connectivity-failure.md)
- [INC-002 — Shared File Permission Failure](completed-incidents/INC-002-shared-file-permission-failure.md)
- [INC-003 — Scheduled Task Failure](completed-incidents/INC-003-scheduled-task-failure.md)
- [INC-004 — SSH & Shared File Failure](completed-incidents/INC-004-ssh-and-shared-file-failure.md)
- [INC-005 — Scheduled Log Update Failure](completed-incidents/INC-005-scheduled-log-update-failure.md)
- [INC-006 — Application Logging Failure](completed-incidents/INC-006-application-logging-failure.md)

### Guided Troubleshooting

- [Guided Troubleshooting Practice](guided-practice/)

### Supporting Technical Documentation

- [Linux Command Reference](../documentation/command-reference.md)
- [Linux Troubleshooting Methodology](../documentation/troubleshooting-methodology.md)

### Additional Repository Sections

- [Main Repository](../README.md)
- [Server Deployment](../01-server-deployment/)
- [System Administration](../02-system-administration/)
- [Remote Administration](../03-remote-administration/)
