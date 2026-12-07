# Linux Troubleshooting Portfolio

## Overview

This section documents structured Linux troubleshooting activities completed within the Ubuntu Server & Remote Administration homelab.

The portfolio emphasizes evidence-driven investigation, root-cause identification, targeted remediation, functional verification, and technical documentation.

The troubleshooting portfolio consists of three distinct practical activity classifications:

| Classification | Scope |
|---|---|
| Foundational troubleshooting incidents | 6 incidents embedded within the primary lab activities |
| Guided troubleshooting practice | 6 scenarios comprising 21 individual troubleshooting exercises |
| Independently completed troubleshooting tickets | 6 independently completed, individually documented tickets |

The six independent troubleshooting tickets demonstrate the application of Linux administration, networking, service management, access control, storage diagnostics, scheduled task administration, and structured troubleshooting methodologies.

All activities were conducted within a controlled homelab environment rather than production infrastructure.

## Objectives

- Reproduce reported technical failures.
- Capture the exact observed symptoms.
- Collect relevant diagnostic evidence.
- Identify the affected technical layer.
- Distinguish symptoms from underlying causes.
- Investigate multiple contributing fault conditions.
- Implement targeted and justified corrective actions.
- Avoid unnecessary configuration changes.
- Retest the original affected operation.
- Verify service, process, and application functionality.
- Evaluate persistence requirements when applicable.
- Document technical findings and verification limitations.
- Develop practical troubleshooting competencies relevant to IT support, NOC, and Linux infrastructure roles.

---

## 1. Troubleshooting Environment

### Host Environment

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 |
| Virtualization platform | Oracle VirtualBox 7.2.14 |
| Host administrative interface | Windows PowerShell |
| Remote access client | OpenSSH client |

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
| IPv4 assignment | DHCP |
| Observed default gateway | `10.0.2.2` |
| Guest SSH port | TCP 22 |
| Host SSH forwarding endpoint | `127.0.0.1:2222` |

The guest IPv4 address represents the observed DHCP assignment within the controlled homelab environment.

The retained documentation does not establish whether a permanent DHCP reservation existed.

Ubuntu Server is identified as version 24.04 LTS because the exact point release is not consistently established in the original documentation.

### Administrative Accounts & Groups

| Account or Group | Purpose |
|---|---|
| `labadmin` | Primary administrative account |
| `junior1` | Testing account used for permission-related exercises |
| `linuxsupport` | Group used in foundational shared-directory exercises |
| `support` | Group used in guided and independent permission-related exercises |

The linuxsupport and support groups represent distinct practical exercise contexts.

Their associated directories, files, ownership, and permission configurations should not be treated as interchangeable.

### Relevant Infrastructure

The troubleshooting environment builds upon the infrastructure documented in:

- [Server Deployment & Configuration](../01-server-deployment/)
- [System Administration](../02-system-administration/)
- [Remote Administration](../03-remote-administration/)

---

## 2. Troubleshooting Portfolio Structure

### 2.1 Practical Activity Architecture

```mermaid
flowchart TD
    A["Ubuntu Server Troubleshooting Portfolio"]
    B["Foundational Troubleshooting"]
    C["Guided Troubleshooting Practice"]
    D["Independent Troubleshooting"]
    E["6 Foundational Incidents"]
    F["6 Guided Scenarios"]
    G["21 Individual Guided Exercises"]
    H["6 Independently Completed Tickets"]

    A --> B
    A --> C
    A --> D
    B --> E
    C --> F
    F --> G
    D --> H
```

The three classifications represent different forms of practical learning and troubleshooting experience.

They are not interchangeable.

### 2.2 Foundational Troubleshooting Incidents

The Primary Lab Document identifies six foundational troubleshooting incidents embedded within the original server deployment and administration activities.

| Incident | Primary Investigation Area |
|---|---|
| Ubuntu Installer / Package Mirror Failure | Installation and network-dependent package retrieval |
| Missing Persistent Network Configuration | Network interface configuration and Netplan |
| VirtualBox Multi-vCPU Boot Failure | Guest startup and host virtualization interaction |
| Controlled SSH Service Outage | Service interruption and restoration |
| SSH Connection Refused | Remote connectivity and SSH investigation |
| Permission Denied — Two-Stage Root Cause | Directory ownership and group permissions |

These incidents establish foundational troubleshooting experience.

They are documented within the corresponding deployment, system administration, and remote administration sections.

They are not additional independently completed troubleshooting tickets.

### 2.3 Guided Troubleshooting Practice

The guided practice collection contains six scenarios comprising 21 individual troubleshooting exercises.

The guided documentation includes:

- Controlled fault conditions.
- Diagnostic procedures.
- Relevant command examples.
- Expected observations.
- Targeted remediation procedures.
- Functional verification steps.

Guided procedures and expected results are distinguished from independently completed troubleshooting activities.

[View Guided Troubleshooting Practice](guided-practice/)

### 2.4 Independent Troubleshooting Tickets

The independent troubleshooting portfolio contains six individually completed and documented tickets.

Each ticket focuses on:

- A reported technical problem.
- Reproduction of the affected operation.
- Diagnostic investigation.
- Evidence collection.
- Root-cause identification.
- Targeted corrective action.
- Functional verification.
- Relevant persistence considerations.
- Technical findings and evidence limitations.

The six tickets were independently completed within the controlled Ubuntu Server homelab.

[View Independently Completed Troubleshooting Tickets](completed-incidents/)

---

## 3. Independent Troubleshooting Tickets

### 3.1 Independent Troubleshooting Ticket Index

| Ticket | Technical Focus | Completion Date |
|---|---|---|
| [INC-001 — External Network Connectivity Failure](completed-incidents/INC-001-external-connectivity-failure.md) | IPv4 routing and external connectivity | August 31, 2026 |
| [INC-002 — Shared File Permission Failure](completed-incidents/INC-002-shared-file-permission-failure.md) | Linux identity, groups, and permissions | August 31, 2026 |
| [INC-003 — Scheduled Task Failure](completed-incidents/INC-003-scheduled-task-failure.md) | Cron service and scheduled execution | September 1, 2026 |
| [INC-004 — SSH & Shared File Failure](completed-incidents/INC-004-ssh-and-shared-file-failure.md) | SSH availability and file authorization | September 1, 2026 |
| [INC-005 — Scheduled Log Update Failure](completed-incidents/INC-005-scheduled-log-update-failure.md) | Scheduler availability and destination access | September 2, 2026 |
| [INC-006 — Scheduled Application Logging Failure](completed-incidents/INC-006-application-logging-failure.md) | Directory ownership, inode exhaustion, and scheduling | September 2, 2026 |

The completion dates refer to the original troubleshooting activities rather than subsequent documentation revisions or repository publication.

### 3.2 Independent Ticket Classification

All six tickets were independently completed.

The classification describes the practical troubleshooting activities rather than the later organization, editing, or formatting of the portfolio documentation.

### 3.3 Independent Ticket Documentation

The individual ticket documents contain detailed technical investigations, including:

- Reported symptoms.
- Initial system conditions.
- Diagnostic command sequences.
- Reported command results.
- Root-cause analysis.
- Corrective actions.
- Verification procedures.
- Troubleshooting decision trees.
- Technical explanations.
- Operational and security considerations.
- Evidence limitations.

The summaries below provide an overview of the principal findings.

The individual ticket documents remain the primary repository references for each independent investigation.

---

## 4. Independent Troubleshooting Ticket Summaries

### 4.1 INC-001 — External Network Connectivity Failure

**Classification:** Independently completed troubleshooting ticket.

#### Reported Issue

Ubuntu-Server01 remained operational and locally accessible but could no longer reach external network destinations.

#### Diagnostic Investigation

The investigation proceeded through interface state, IPv4 addressing, routing, local gateway connectivity, and external IPv4 connectivity.

```bash
ip link show enp0s3
ip -4 addr show enp0s3
ip route
ping -c 4 10.0.2.2
ping -c 4 8.8.8.8
```

#### Documented Findings

| Investigation | Result |
|---|---|
| Network interface | Operational |
| IPv4 address | `10.0.2.15/24` |
| Local subnet route | Present |
| Default route | Missing |
| Gateway connectivity | Successful |
| Initial gateway packet loss | 0% |
| External IPv4 connectivity | Failed |

The external connectivity test returned:

```text
Network is unreachable
```

#### Root Cause

The Linux routing table was missing its default route.

The directly connected subnet remained reachable, but the server lacked an applicable route to the tested external destination.

#### Corrective Action

```bash
sudo ip route add default via 10.0.2.2 dev enp0s3
```

The correction restored the required runtime default route.

#### Verification

```bash
ip route
ping -c 4 10.0.2.2
ping -c 4 8.8.8.8
```

The original documentation reports:

- Default route restored.
- Local gateway remained reachable.
- External IPv4 connectivity restored.

#### Verification Boundaries

The successful external IPv4 test does not independently establish DNS functionality.

The runtime route correction does not establish persistent Netplan configuration or successful post-reboot connectivity.

#### Technical Skills Demonstrated

- Linux network interface inspection.
- IPv4 addressing verification.
- Routing-table interpretation.
- Default gateway investigation.
- Local versus external connectivity analysis.
- Targeted routing remediation.
- Functional connectivity verification.

[View Complete INC-001 Troubleshooting Ticket](completed-incidents/INC-001-external-connectivity-failure.md)

---

### 4.2 INC-002 — Shared File Permission Failure

**Classification:** Independently completed troubleshooting ticket.

#### Reported Issue

The junior1 account could access the Linux environment but could not modify the team's shared file.

Affected file:

```text
/tmp/shared-team.txt
```

#### Diagnostic Investigation

The failure was reproduced using the affected account.

```bash
su - junior1
echo "hello world" >> /tmp/shared-team.txt
id
ls -l /tmp/shared-team.txt
```

The attempted modification returned:

```text
Permission denied
```

#### Documented Findings

| Attribute | Initial Condition |
|---|---|
| Affected account | `junior1` |
| Relevant group membership | `support` |
| File owner | `root` |
| Owning group | `support` |
| File permission mode | `0640` |
| Applicable permission class | Group |
| Group write permission | Missing |

The original permission representation was:

```text
-rw-r-----
```

#### Root Cause

The affected account already belonged to the file's owning group.

However, the group permission class provided read access without write access.

The problem was insufficient group permissions rather than incorrect ownership or missing group membership.

#### Corrective Action

```bash
sudo chmod g+w /tmp/shared-team.txt
```

The correction added the required group write permission without granting additional access to unrelated users.

#### Permission Progression

| Permission Class | Before | After |
|---|---|---|
| Owner | `rw-` | `rw-` |
| Group | `r--` | `rw-` |
| Other | `---` | `---` |
| Numeric mode | `0640` | `0660` |

The file remained owned by root:support.

#### Verification

```bash
ls -l /tmp/shared-team.txt
echo "hello world" >> /tmp/shared-team.txt
cat /tmp/shared-team.txt
```

The original documentation reports that the modification succeeded as junior1 and the new content appeared in the file.

#### Verification Boundaries

The correction granted write access to the applicable support group.

It was not a permission grant exclusively assigned to junior1.

The successful functional test establishes that the affected account could perform the intended operation.

#### Technical Skills Demonstrated

- Affected-user reproduction.
- Linux identity and group inspection.
- File ownership interpretation.
- Permission-class analysis.
- Symbolic permission modification.
- Least-privilege remediation.
- Functional authorization verification.

[View Complete INC-002 Troubleshooting Ticket](completed-incidents/INC-002-shared-file-permission-failure.md)

---

### 4.3 INC-003 — Scheduled Task Failure

**Classification:** Independently completed troubleshooting ticket.

#### Reported Issue

Scheduled system tasks were no longer executing as expected, while other server functionality appeared unaffected.

#### Diagnostic Investigation

```bash
systemctl is-active cron
systemctl status cron
pgrep -a cron
systemctl is-enabled cron
sudo journalctl -u cron -b
```

#### Documented Findings

| Investigation | Initial Result |
|---|---|
| Cron runtime state | Inactive |
| Cron service status | Inactive |
| Cron process | No matching process |
| Cron enablement | Disabled |
| Service journal | Clean service deactivation observed |

#### Root Cause

The cron scheduler was inactive, and no cron process was running.

Its disabled enablement state also indicated that the normal configured startup mechanism was not enabled.

#### Corrective Action

```bash
sudo systemctl start cron
sudo systemctl enable cron
```

The first command restored current service activity.

The second corrected the unit's enablement configuration.

#### Scheduled Task Verification

The original ticket documented a test intended to append timestamps to:

```text
/home/labadmin/support-lab/cron-test.log
```

The retained source example contains:

```cron
# * * * * * date >> /home/labadmin/support-lab/cron-test.log
```

The leading comment marker would prevent this line from executing if entered literally into a crontab.

The following is the corresponding active schedule syntax:

```cron
* * * * * date >> /home/labadmin/support-lab/cron-test.log
```

This active example illustrates the intended schedule rather than an exact retained capture of the installed crontab.

The original documentation reports that new timestamps were generated during the scheduled test.

#### Verification Results

| Verification | Documented Result |
|---|---|
| Cron runtime activity | Restored |
| Cron process availability | Verified |
| Cron enablement | Corrected |
| Automatically generated test timestamps | Reported |

#### Verification Boundaries

The retained documentation does not establish:

- The exact installed active crontab entry.
- The precise executing crontab account.
- Recovery of every previously affected scheduled workload.
- Successful scheduled execution after reboot.
- Removal of the temporary test entry following this independent ticket.

The reported scheduled test supports functional cron execution, subject to the retained configuration limitation.

#### Technical Skills Demonstrated

- Linux service-state investigation.
- Process inspection.
- Unit enablement interpretation.
- Journal investigation.
- Cron service restoration.
- Scheduled task verification.
- Runtime versus persistence analysis.

[View Complete INC-003 Troubleshooting Ticket](completed-incidents/INC-003-scheduled-task-failure.md)

---

### 4.4 INC-004 — SSH & Shared File Failure

**Classification:** Independently completed troubleshooting ticket.

#### Reported Issue

Two previously functional operations were affected:

- Remote SSH connectivity.
- Shared-file modification.

The investigation treated these as separate technical problems rather than assuming a common root cause.

#### Fault Condition 1 — SSH Availability

The investigation identified inactive SSH service and socket conditions.

The original documentation reports:

- Network reachability investigation.
- Inactive SSH service.
- Inactive SSH socket.
- No applicable SSH daemon process.
- No expected TCP port 22 listener.
- Evidence of orderly service termination.

The retained documentation does not establish successful pre-remediation TCP port 22 connectivity.

The service history supports an orderly shutdown rather than an established service crash.

The exact actor or reason responsible for the shutdown was not established.

#### SSH Corrective Action

```bash
sudo systemctl start ssh.socket
sudo systemctl start ssh
```

#### SSH Verification

```bash
systemctl is-active ssh
systemctl is-active ssh.socket
sudo ss -tlnp | grep ':22'
sudo sshd -t
pgrep -a sshd
systemctl is-enabled ssh
systemctl is-enabled ssh.socket
```

Functional remote access was tested from Windows PowerShell:

```powershell
ssh -p 2222 labadmin@127.0.0.1
```

The original ticket reports successful remote login as labadmin.

#### Fault Condition 2 — Shared File Permissions

Affected file:

```text
/tmp/shared-team.txt
```

Affected account:

```text
junior1
```

The file was owned by root:support, but the applicable group permission class lacked the required read and write access.

#### Permission Corrective Action

```bash
sudo chmod g+r /tmp/shared-team.txt
sudo chmod g+w /tmp/shared-team.txt
```

The resulting permission progression can be derived as follows:

| Stage | Permission Mode |
|---|---|
| Initial condition | `0600` |
| Group read added | `0640` |
| Group write added | `0660` |

The intermediate and final numeric modes represent the technical interpretation of the documented permission changes.

They are not presented as separately retained terminal captures.

#### Shared File Verification

```bash
echo "hello world" >> /tmp/shared-team.txt
cat /tmp/shared-team.txt
```

The original ticket reports successful file modification as junior1.

#### Multi-Fault Recovery Architecture

```mermaid
flowchart TD
    A["Two Reported Failures"]
    B["SSH Connectivity Failure"]
    C["Shared File Modification Failure"]
    D["Inactive SSH Service and Socket"]
    E["Insufficient Group Permissions"]
    F["Restore SSH Components"]
    G["Restore Required Group Access"]
    H["Successful SSH Login as labadmin"]
    I["Successful File Modification as junior1"]
    J["Document Separate Verification Results"]

    A --> B
    A --> C
    B --> D
    C --> E
    D --> F
    E --> G
    F --> H
    G --> I
    H --> J
    I --> J
```

#### Verification Boundaries

| Verification | Result |
|---|---|
| SSH service and socket restoration | Verified |
| SSH listener availability | Verified |
| SSH configuration validation | Documented |
| SSH process inspection | Documented |
| Startup configuration inspection | Documented |
| Remote login as labadmin | Successful |
| File modification as junior1 | Successful |
| Remote login as junior1 | Not established |
| Corrective SSH enablement change | Not documented |
| Post-reboot SSH verification | Not established |

The two functional verification results used different accounts.

Successful SSH authentication as labadmin does not establish successful SSH authentication as junior1.

#### Technical Skills Demonstrated

- Multi-symptom investigation.
- SSH service and socket diagnostics.
- TCP listener inspection.
- SSH configuration validation.
- Functional remote access verification.
- Linux identity and permission analysis.
- Targeted access restoration.
- Independent verification of separate fault conditions.

[View Complete INC-004 Troubleshooting Ticket](completed-incidents/INC-004-ssh-and-shared-file-failure.md)

---

### 4.5 INC-005 — Scheduled Log Update Failure

**Classification:** Independently completed troubleshooting ticket.

#### Reported Issue

A scheduled logging workflow was no longer updating its destination log.

Affected file:

```text
/home/labadmin/support-lab/cron-test.log
```

The investigation identified two contributing conditions.

#### Fault Condition 1 — Cron Availability

The original investigation identified:

| Investigation | Initial Result |
|---|---|
| Cron runtime state | Inactive |
| Cron enablement | Disabled |

#### Scheduler Corrective Action

```bash
sudo systemctl start cron
sudo systemctl enable cron
```

The subsequent inspection confirmed that cron was active and enabled.

However, restoring the scheduler did not independently resolve the destination-access problem.

The investigation continued rather than treating service recovery as complete workflow recovery.

#### Fault Condition 2 — Destination File Ownership

```bash
ls -l /home/labadmin/support-lab/cron-test.log
```

The original documentation identified:

| Attribute | Initial Condition |
|---|---|
| File owner | `root` |
| Owning group | `root` |
| Permission mode | `0644` |
| Intended user | `labadmin` |
| Required write access | Unavailable |

The ownership configuration prevented the intended nonprivileged user from receiving owner-level write access.

#### File Ownership Corrective Action

```bash
sudo chown labadmin:labadmin /home/labadmin/support-lab/cron-test.log
sudo chmod 644 /home/labadmin/support-lab/cron-test.log
```

The ownership correction assigned the file to the intended user.

The chmod operation retained the documented permission mode.

It did not introduce additional permission bits relative to the initial mode.

#### Verification

```bash
ls -l /home/labadmin/support-lab/cron-test.log
echo "verification entry" >> /home/labadmin/support-lab/cron-test.log
cat /home/labadmin/support-lab/cron-test.log
systemctl is-active cron
systemctl is-enabled cron
```

The original documentation reports:

- Corrected destination ownership.
- Successful manual append.
- New verification content in the destination file.
- Active cron service.
- Enabled cron startup configuration.

#### Verification Boundaries

The retained verification establishes scheduler recovery and successful manual writing to the destination.

It does not independently establish automatic scheduled execution following remediation.

The exact executing credentials of the original scheduled workload are not established.

The documented permission mode also permits read access through the group and other permission classes.

Whether that read access is appropriate depends on the sensitivity and intended access policy of the log file.

#### Technical Skills Demonstrated

- Multi-component workflow investigation.
- Cron runtime and enablement diagnostics.
- Continued investigation after partial remediation.
- File ownership analysis.
- Linux permission interpretation.
- Targeted ownership correction.
- Manual destination-output verification.
- Accurate functional verification boundaries.

[View Complete INC-005 Troubleshooting Ticket](completed-incidents/INC-005-scheduled-log-update-failure.md)

---

### 4.6 INC-006 — Scheduled Application Logging Failure

**Classification:** Independently completed troubleshooting ticket.

#### Reported Issue

A scheduled application process stopped generating expected log data within:

```text
/mnt/ticket006
```

Attempts to create additional files returned:

```text
No space left on device
```

The investigation identified three contributing technical conditions.

#### Fault Condition 1 — Directory Ownership

```bash
ls -ld /mnt/ticket006
```

The original documentation identified root ownership as preventing the expected labadmin access.

#### Directory Ownership Corrective Action

```bash
sudo chown labadmin /mnt/ticket006
```

The original source reports that directory ownership was corrected and verified.

The command changes the directory owner without explicitly changing its owning group.

The exact resulting directory mode and group ownership are not retained.

#### Fault Condition 2 — Inode Exhaustion

After correcting directory ownership, the file-creation operation still failed.

```bash
touch /mnt/ticket006/test.txt
```

Reported result:

```text
No space left on device
```

Filesystem capacity and inode availability were investigated separately.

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

The filesystem retained available block capacity but had exhausted its available inodes.

The new-file creation failure was therefore associated with inode exhaustion rather than ordinary block-capacity exhaustion.

#### Inode Recovery

The original ticket documented removal of disposable excessive files:

```bash
sudo rm -f /mnt/ticket006/log-*
df -i /mnt/ticket006
```

The reported inode utilization decreased to approximately 5%.

This restored free inode availability.

The removal command represents the documented action within the controlled ticket environment.

It should not be reused against an unrelated filesystem without verifying the intended mount, target files, authorization, and data-retention requirements.

#### Fault Condition 3 — Cron Service Inactive

After the storage-related correction, scheduled application output still required investigation.

```bash
crontab -l
systemctl is-active cron
systemctl status cron
pgrep -a cron
journalctl -u cron -b
```

The original documentation identified:

- Inactive cron service.
- No running cron process.
- Prior service activity followed by a service stop.

#### Scheduler Corrective Action

```bash
sudo systemctl start cron
```

The service and process state were subsequently verified.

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

The original source reports:

- Directory access restored.
- Free inode availability restored.
- Cron service activity restored.
- Cron process present.
- Scheduled application output generated.
- Application log increasing in size.
- New application log entries present.
- Cron enablement verified.

#### Multi-Fault Troubleshooting Progression

```mermaid
flowchart TD
    A["Scheduled Application Logging Failure"]
    B["Inspect Directory Ownership"]
    C["Correct Directory Owner"]
    D["Retest File Creation"]
    E["No Space Left on Device"]
    F["Inspect Block Capacity and Inodes"]
    G["Block Capacity Available"]
    H["Inode Utilization 100 Percent"]
    I["Remove Disposable Excessive Files"]
    J["Inode Availability Restored"]
    K["Scheduled Output Still Requires Recovery"]
    L["Inspect Cron Service Process and Journal"]
    M["Cron Inactive"]
    N["Start Cron"]
    O["Verify Service and Process"]
    P["Inspect Application Log Growth and New Entries"]
    Q["Verify Cron Enablement"]
    R["Document Recovery and Evidence Limitations"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    F --> H
    G --> I
    H --> I
    I --> J
    J --> K
    K --> L
    L --> M
    M --> N
    N --> O
    O --> P
    P --> Q
    Q --> R
```

#### Verification Boundaries

The original source reports restored directory access and recovered inode availability.

However, a separate successful repetition of the original touch command was not retained.

The exact filesystem type and underlying storage implementation are not established.

The exact scheduled command and executing crontab account are also not retained.

Cron enablement was verified rather than corrected.

No post-reboot execution test was documented.

Inode exhaustion explains the inability to allocate an inode for a new file.

It does not necessarily prevent appending to an existing regular file when sufficient block capacity and applicable write permissions remain available.

The investigation therefore preserves the distinct storage and scheduler fault conditions.

#### Technical Skills Demonstrated

- Multi-fault troubleshooting.
- Directory ownership investigation.
- Filesystem capacity inspection.
- Inode utilization analysis.
- Interpretation of storage-related errors.
- Controlled filesystem cleanup.
- Cron service and process diagnostics.
- Service journal investigation.
- Scheduled application output verification.
- Continued investigation following partial recovery.

[View Complete INC-006 Troubleshooting Ticket](completed-incidents/INC-006-application-logging-failure.md)

---

## 5. Independent Troubleshooting Ticket Analysis

### 5.1 Technical Investigation Comparison

| Ticket | Primary Technical Area | Additional Dependencies |
|---|---|---|
| INC-001 | IPv4 routing | Interface state and local connectivity |
| INC-002 | File permissions | Identity and group membership |
| INC-003 | Scheduled execution | Service state, process state, and enablement |
| INC-004 | SSH availability | Independent shared-file authorization failure |
| INC-005 | Scheduled logging | Scheduler availability and destination ownership |
| INC-006 | Application logging | Directory access, inode availability, and scheduler activity |

The tickets progress from individual technical faults toward investigations involving multiple contributing conditions.

This progression describes the technical scope of the documented activities rather than a formal difficulty assessment.

### 5.2 Root-Cause Comparison

| Ticket | Identified Fault Conditions |
|---|---|
| INC-001 | Missing default route |
| INC-002 | Missing group write permission |
| INC-003 | Inactive cron scheduler and disabled enablement |
| INC-004 | Inactive SSH service/socket and insufficient group permissions |
| INC-005 | Inactive/disabled cron and incorrect destination ownership |
| INC-006 | Incorrect directory ownership, inode exhaustion, and inactive cron |

The identified conditions are based on the original troubleshooting documentation.

Where the underlying actor, triggering event, or historical reason was not established, the documentation does not invent an explanation.

### 5.3 Targeted Remediation Comparison

| Ticket | Principal Corrective Action |
|---|---|
| INC-001 | Restore the missing runtime default route |
| INC-002 | Add required group write permission |
| INC-003 | Start and enable cron |
| INC-004 | Restore SSH components and required group access |
| INC-005 | Start and enable cron; correct destination ownership |
| INC-006 | Correct directory ownership, recover free inodes, and start cron |

The corrective actions demonstrate changes directed at the identified technical conditions rather than broad or unrelated configuration modifications.

### 5.4 Functional Verification Comparison

| Ticket | Principal Verification |
|---|---|
| INC-001 | Routing table, gateway retest, and external IPv4 connectivity |
| INC-002 | Successful shared-file modification as junior1 |
| INC-003 | Active cron, process availability, enablement, and reported scheduled timestamps |
| INC-004 | Successful SSH login as labadmin and file modification as junior1 |
| INC-005 | Active/enabled cron and successful manual destination append |
| INC-006 | Reported directory access restoration, recovered inodes, active cron, reported scheduled output, log growth, new entries, and verified enablement |

Functional verification is specific to the affected operation.

The successful result of one diagnostic check does not establish recovery of unrelated components.

### 5.5 Scheduled Task Verification Comparison

| Verification | INC-003 | INC-005 | INC-006 |
|---|---|---|---|
| Cron initially inactive | Yes | Yes | Yes |
| Cron initially disabled | Yes | Yes | Not established |
| Cron started | Yes | Yes | Yes |
| Corrective enablement change | Yes | Yes | Not documented |
| Enablement verified | Yes | Yes | Yes |
| Destination ownership correction | No | Yes | Directory owner corrected |
| Inode recovery | No | No | Yes |
| Manual append verification | Not principal test | Yes | Not principal test |
| Automatic scheduled output | Reported | Not established | Reported |
| Post-reboot execution | Not established | Not established | Not established |

These tickets demonstrate different verification levels.

INC-003 includes reported automatic test timestamps.

INC-005 establishes successful manual destination writing and restored scheduler state.

INC-006 includes reported scheduled application output, application log growth, and new entries.

The three tickets must not be represented as having identical scheduled execution evidence.

### 5.6 Multi-Fault Investigation Principles

The later independent tickets demonstrate the importance of investigating complete technical workflows.

```mermaid
flowchart TD
    A["Reported Workflow Failure"]
    B["Identify First Fault Condition"]
    C["Apply Targeted Correction"]
    D["Retest Original Operation"]
    E{"Required Functionality Restored?"}
    F["Investigate Remaining Dependencies"]
    G["Identify Additional Fault"]
    H["Verify Complete Observed Recovery"]
    I["Document Results and Limitations"]

    A --> B
    B --> C
    C --> D
    D --> E
    E -->|No| F
    F --> G
    G --> C
    E -->|Yes| H
    H --> I
```

The workflow is a conceptual representation of structured multi-fault investigation.

It does not imply that every independent ticket retained identical diagnostic sequences or verification artifacts.

### 5.7 Runtime vs. Persistence

| Technical Condition | Runtime Verification | Persistence Consideration |
|---|---|---|
| IPv4 routing | Inspect active routing table | Verify persistent network configuration |
| Service availability | Inspect current service activity | Inspect applicable startup configuration |
| Socket availability | Inspect current socket state | Inspect applicable activation configuration |
| Scheduled execution | Observe generated output | Verify scheduler startup and retained task configuration |
| File access | Retest as affected account | Verify required ownership and permission configuration |
| Filesystem availability | Inspect current mount and resource state | Verify intended persistent mounting when required |

Runtime recovery and persistent configuration are separate administrative considerations.

A successful runtime correction does not independently establish successful post-reboot operation.

---

## 6. Guided Troubleshooting Practice

### 6.1 Guided Practice Inventory

The original guided practice documentation contains six main troubleshooting scenarios comprising 21 individual exercises.

| Guided Scenario | Individual Exercises |
|---|---:|
| SSH troubleshooting | 3 |
| Network connectivity troubleshooting | 5 |
| Services, processes, and systemd troubleshooting | 4 |
| Users, groups, and permissions troubleshooting | 3 |
| Storage and filesystem troubleshooting | 3 |
| Logs and incident investigation | 3 |
| **Total** | **21** |

The guided practice collection is separate from the six independently completed troubleshooting tickets.

### 6.2 Scenario 1 — SSH Troubleshooting

| Exercise | Technical Focus |
|---|---|
| SSH Service/Socket Inactive | SSH service and socket availability |
| Wrong SSH Port | Client destination port and forwarding configuration |
| Authentication Failure | SSH authentication investigation |

### 6.3 Scenario 2 — Network Connectivity Troubleshooting

| Exercise | Technical Focus |
|---|---|
| Network Interface Down | Interface state |
| Missing IPv4 Address | Interface addressing |
| Missing Default Route | Routing-table investigation |
| DNS Resolution Failure | Name-resolution configuration |
| NOC-Style Network Incident | Layered connectivity troubleshooting |

### 6.4 Scenario 3 — Services, Processes & systemd Troubleshooting

| Exercise | Technical Focus |
|---|---|
| Service Stopped | Service runtime recovery |
| Service Disabled at Boot | Unit enablement |
| Service Fails Due to Bad Configuration | Configuration validation and service recovery |
| Process Consuming Excessive CPU | Process identification and resource investigation |

### 6.5 Scenario 4 — Users, Groups & Permissions Troubleshooting

| Exercise | Technical Focus |
|---|---|
| Incorrect File Ownership | Ownership investigation |
| Incorrect File Permissions | Permission-class analysis |
| User Missing Required Group Membership | Group membership and execution context |

### 6.6 Scenario 5 — Storage & Filesystem Troubleshooting

| Exercise | Technical Focus |
|---|---|
| Filesystem / Disk Space Full | Block-capacity investigation |
| Inode Exhaustion | Inode availability investigation |
| Filesystem Not Mounted | Mount-state investigation |

### 6.7 Scenario 6 — Logs & Incident Investigation

| Exercise | Technical Focus |
|---|---|
| Failed SSH Authentication Investigation | Authentication-related journal analysis |
| Historical Service Failure Investigation | Historical service-event correlation |
| System-Wide Log Investigation | System journal and relevant event investigation |

### 6.8 Guided Practice Verification Scope

The guided documentation provides controlled troubleshooting procedures, relevant commands, corrective actions, and expected verification results.

The inclusion of a procedure does not independently establish that every command or expected result was retained as actual execution evidence.

The guided exercises reinforce the foundational knowledge applied in the independent troubleshooting tickets.

[View Complete Guided Troubleshooting Practice](guided-practice/)

---

## 7. Guided Storage Troubleshooting Environment

### 7.1 Controlled Filesystem Environment

The guided storage exercises use a disposable file-backed filesystem to demonstrate storage-related failure conditions.

| Component | Configuration |
|---|---|
| Backing file | `/tmp/storage-lab.img` |
| Backing file size | 100 MiB |
| Filesystem type | ext4 |
| Mount location | `/mnt/storage-lab` |
| Storage mechanism | File-backed loop device |
| Classification | Guided troubleshooting practice |

### 7.2 Guided Storage Setup

The original guided procedure includes:

```bash
sudo truncate -s 100M /tmp/storage-lab.img
sudo mkfs.ext4 -F /tmp/storage-lab.img
sudo mkdir -p /mnt/storage-lab
sudo mount -o loop /tmp/storage-lab.img /mnt/storage-lab
```

These commands represent the documented controlled guided setup.

Formatting and mounting operations must only be performed against the intended disposable practice environment.

The presence of these commands in the documentation does not establish a separate retained execution record for every setup operation.

### 7.3 Filesystem Architecture

```mermaid
flowchart TD
    A["Ubuntu Server"]
    B["Disposable Backing File"]
    C["Loop Device"]
    D["ext4 Filesystem"]
    E["Mountpoint /mnt/storage-lab"]
    F["Block Capacity Investigation"]
    G["Inode Investigation"]
    H["Mount-State Investigation"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    E --> G
    E --> H
```

The architecture represents the guided file-backed storage environment.

It does not describe the exact storage implementation used in INC-006.

### 7.4 Block Capacity vs. Inode Availability

| Resource | Diagnostic Command | Investigation Purpose |
|---|---|---|
| Filesystem block capacity | `df -h` | Inspect used and available filesystem capacity |
| Inode availability | `df -i` | Inspect used and available inodes |
| Block devices | `lsblk` | Inspect available block devices |
| Mounted filesystems | `findmnt` | Inspect filesystem mount information |
| Loop devices | `losetup` | Inspect loop-device associations |

A filesystem may have available block capacity while being unable to allocate additional inodes.

The exact allocation behavior depends on the filesystem implementation and the affected operation.

### 7.5 Mount-State Verification

A directory can exist without the intended filesystem being mounted at that location.

Writing to an unmounted directory may affect the underlying filesystem rather than the intended disposable practice filesystem.

A supplementary precise mountpoint verification command is:

```bash
findmnt --mountpoint /mnt/storage-lab
```

Additional relevant inspection commands include:

```bash
lsblk
sudo losetup -a
df -h /mnt/storage-lab
df -i /mnt/storage-lab
```

The precise findmnt command is included as recommended diagnostic guidance.

Its inclusion does not establish execution during every original guided storage exercise.

### 7.6 Storage Operation Safeguards

Recommended safeguards include:

- Verify the exact backing file before formatting.
- Confirm the intended disposable storage environment.
- Verify the intended filesystem is mounted.
- Inspect available block capacity and inode availability.
- Review filename patterns before deletion.
- Confirm that targeted files are disposable.
- Consider data-retention and recovery requirements.
- Avoid unintended changes to the underlying filesystem.
- Retest the original operation following remediation.

These safeguards represent recommended administrative practices unless specifically documented as executed.

### 7.7 Guided Storage vs. Independent INC-006

| Attribute | Guided Storage Exercises | Independent INC-006 |
|---|---|---|
| Mount location | `/mnt/storage-lab` | `/mnt/ticket006` |
| Backing file | `/tmp/storage-lab.img` | Not established |
| Filesystem type | ext4 | Not established |
| Storage implementation | File-backed loop device | Not established |
| Investigation scope | Capacity, inodes, and mount state | Ownership, inodes, and scheduled logging |
| Classification | Guided | Independent |

The guided storage configuration must not be attributed to INC-006 without supporting evidence.

Additional storage concepts are documented in [Storage & Filesystem Management](../02-system-administration/storage-and-filesystem-management.md).

---

## 8. Structured Troubleshooting Methodology

### 8.1 Original Troubleshooting Standard

The original independent troubleshooting documentation establishes the following seven-stage standard:

```text
REPRODUCE
    |
    v
CAPTURE EXACT SYMPTOM
    |
    v
COLLECT EVIDENCE
    |
    v
ISOLATE AFFECTED LAYER
    |
    v
IMPLEMENT MINIMUM REQUIRED CHANGE
    |
    v
RETEST ORIGINAL WORKFLOW
    |
    v
VERIFY FUNCTIONALITY + PERSISTENCE WHERE REQUIRED
```

The methodology emphasizes understanding the affected technical condition before applying corrective actions.

### 8.2 Expanded Portfolio Workflow

The following expanded workflow includes documentation as a separate final stage.

```mermaid
flowchart TD
    A["Reproduce Reported Symptom"]
    B["Capture Exact Failure"]
    C["Collect Diagnostic Evidence"]
    D["Isolate Affected Technical Layer"]
    E["Apply Minimum Justified Change"]
    F["Retest Original Operation"]
    G{"Required Functionality Restored?"}
    H["Investigate Remaining Conditions"]
    I["Verify Functionality and Required Persistence"]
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

This diagram represents an expanded documentation workflow rather than an exact reproduction of the original seven-stage standard.

A corrective change should only be applied when justified by the available evidence.

### 8.3 Evidence-Driven Investigation

The investigation should establish:

- The exact affected operation.
- The relevant execution context.
- The observed failure.
- The expected behavior.
- The affected technical component.
- Applicable dependencies.
- Evidence supporting the identified fault.
- The minimum justified corrective action.
- The appropriate functional verification.

The presence of an abnormal condition does not automatically establish that it caused the reported symptom.

### 8.4 Technical Layer Identification

| Technical Layer | Representative Investigation |
|---|---|
| Virtualization | Guest configuration, virtual hardware, and host interaction |
| Network interface | Interface state and addressing |
| Routing | Local routes, default route, and destination reachability |
| Name resolution | Resolver configuration and hostname queries |
| Transport | TCP connectivity and listener availability |
| Service | Runtime state and activation conditions |
| Process | Process availability and resource consumption |
| Authentication | User authentication and server identity |
| Authorization | Execution identity, ownership, and permissions |
| Storage | Mount state, block capacity, and inode availability |
| Scheduling | Scheduler activity, task configuration, and generated output |
| Application | Functional behavior and relevant log evidence |

The investigation should follow the dependencies relevant to the reported problem.

Not every troubleshooting workflow requires every technical layer to be investigated.

### 8.5 Targeted Corrective Action

The independent tickets demonstrate targeted changes such as:

- Restoring a missing route.
- Adding a required group permission.
- Restoring an inactive service.
- Correcting unit enablement.
- Correcting file or directory ownership.
- Recovering exhausted filesystem resources.

The objective is to correct the identified condition without introducing unnecessary configuration changes or excessive access.

### 8.6 Continued Investigation After Partial Recovery

Restoring one component does not necessarily restore the complete workflow.

Examples include:

- A running SSH service does not establish successful authentication.
- An active cron service does not establish successful scheduled execution.
- A writable destination does not establish that its scheduled producer is operational.
- Available filesystem block capacity does not establish available inodes.
- A successful local connectivity test does not establish external connectivity.

The original operation should be retested after relevant corrective actions.

Remaining failures should be investigated rather than ignored.

Additional troubleshooting workflows are documented in the [Linux Troubleshooting Methodology](../documentation/troubleshooting-methodology.md).

---

## 9. Diagnostic Tools & Workflows

### 9.1 Network Investigation

| Command | Primary Purpose |
|---|---|
| `ip link` | Inspect network interface state |
| `ip addr` | Inspect interface addressing |
| `ip -4 addr` | Inspect IPv4 addressing |
| `ip route` | Inspect the active IPv4 routing table |
| `ping` | Test ICMP reachability |
| `resolvectl status` | Inspect resolver configuration |
| `resolvectl query` | Investigate hostname resolution |
| `Test-NetConnection` | Test connectivity from Windows |

Representative layered investigation:

```text
Interface state
    |
    v
IP addressing
    |
    v
Routing table
    |
    v
Gateway connectivity
    |
    v
External IP connectivity
    |
    v
Name resolution
    |
    v
Application functionality
```

The exact sequence should reflect the affected network operation.

### 9.2 Service & Process Investigation

| Command | Primary Purpose |
|---|---|
| `systemctl status` | Inspect unit state and associated information |
| `systemctl is-active` | Inspect current unit activity |
| `systemctl is-enabled` | Inspect unit-file enablement |
| `pgrep -a` | Identify matching processes |
| `ps` | Inspect process information |
| `top` | Observe process and system resource activity |
| `journalctl` | Investigate journal entries |

Service state, process availability, and enablement represent distinct administrative conditions.

An active unit does not universally establish a continuously running daemon or a functional application endpoint.

### 9.3 SSH Investigation

| Command | Primary Purpose |
|---|---|
| `ssh -p` | Specify the SSH destination port |
| `ssh -v` | Display verbose SSH diagnostics |
| `ss -tlnp` | Inspect listening TCP sockets and available process information |
| `ss -tn` | Inspect non-listening TCP sockets numerically |
| `sshd -t` | Validate SSH daemon configuration and host-key sanity |
| `journalctl -u ssh` | Inspect SSH-related journal entries |

SSH investigation may require verification of:

- Client destination.
- Host forwarding endpoint.
- Guest service and socket state.
- TCP listener availability.
- SSH protocol negotiation.
- Server identity.
- Authentication.
- Remote session functionality.

Additional SSH workflows are documented in [SSH Configuration & Troubleshooting](../03-remote-administration/ssh-configuration-and-troubleshooting.md).

### 9.4 Identity & Permission Investigation

| Command | Primary Purpose |
|---|---|
| `id` | Inspect execution identity and group membership |
| `getent group` | Query group database information |
| `su -` | Establish a login shell as another account |
| `ls -l` | Inspect file metadata |
| `ls -ld` | Inspect directory metadata |
| `chmod` | Modify permission bits |
| `chown` | Modify ownership |
| `usermod -aG` | Append supplementary group membership |

Permission investigation should distinguish:

- Current execution identity.
- Active group membership.
- File ownership.
- Owning group.
- Applicable permission class.
- Required file or directory operation.
- Additional applicable access controls.

The original affected operation should be retested using the appropriate user context.

### 9.5 Storage Investigation

| Command | Primary Purpose |
|---|---|
| `df -h` | Inspect filesystem block capacity |
| `df -i` | Inspect inode utilization |
| `lsblk` | Inspect block devices |
| `findmnt` | Inspect mounted filesystems |
| `losetup` | Inspect loop-device associations |
| `ls -ld` | Inspect directory metadata |
| `touch` | Create an absent file or update timestamps |
| `rm` | Remove specified directory entries |

Storage-related errors must be interpreted using the relevant filesystem, mount state, operation, and resource measurements.

Destructive operations require appropriate authorization and target verification.

### 9.6 Scheduled Task Investigation

| Command | Primary Purpose |
|---|---|
| `systemctl status cron` | Inspect scheduler service state |
| `systemctl is-active cron` | Inspect scheduler activity |
| `systemctl is-enabled cron` | Inspect scheduler enablement |
| `pgrep -a cron` | Inspect matching cron processes |
| `crontab -l` | List the selected user's crontab |
| `crontab -e` | Edit the selected user's crontab |
| `journalctl -u cron` | Inspect scheduler-related journal entries |
| `cat` | Inspect retained output content |
| `tail` | Inspect recent output content |

Scheduled execution depends on more than scheduler availability.

Relevant dependencies may include:

- Correct schedule syntax.
- Correct executing account.
- Command availability.
- Environment variables.
- Working directory.
- Destination path.
- Destination ownership and permissions.
- Filesystem capacity.
- Inode availability when new filesystem objects are required.
- Successful workload execution.

A scheduler invocation or active service state does not independently establish successful completion of the scheduled workload.

### 9.7 Log Investigation

| Command | Primary Purpose |
|---|---|
| `journalctl` | Inspect system journal entries |
| `journalctl -u` | Inspect journal entries associated with a unit |
| `journalctl -b` | Inspect entries associated with a boot |
| `journalctl -p` | Filter entries by priority |
| `grep` | Search text content |
| `less` | Navigate text content |
| `tail -n` | Inspect recent file lines |
| `tail -f` | Observe newly appended content |
| `find` | Locate filesystem objects |

Log entries should be correlated with:

- Relevant timestamps.
- The affected service or application.
- The current system condition.
- The reported symptom.
- Other diagnostic evidence.

Historical errors do not independently establish the current root cause.

The command tables summarize tools relevant to foundational, guided, and independent troubleshooting activities.

They do not establish that every listed command was executed during every ticket.

Detailed command explanations are available in the [Linux Command Reference](../documentation/command-reference.md).

---

## 10. Functional Verification & Ticket Documentation

### 10.1 Functional Verification Principles

The troubleshooting portfolio emphasizes verification of the original affected operation.

Examples include:

| Technical Condition | Functional Verification |
|---|---|
| Missing default route | Retest gateway and external IPv4 connectivity |
| Shared-file permission failure | Repeat file modification as the affected account |
| SSH connectivity failure | Establish the intended remote SSH session |
| Scheduled task failure | Observe actual scheduled output |
| Destination-file access failure | Verify the intended write operation |
| Inode exhaustion | Verify recovered inode availability and retest required file creation |
| Application logging failure | Inspect newly generated application output |

These examples describe appropriate verification objectives.

The individual tickets identify which verification steps were actually documented.

### 10.2 Component State vs. Functional Recovery

| Component State | Additional Verification Required |
|---|---|
| Interface operational | Addressing, routing, and relevant connectivity |
| Default route present | Connectivity to the intended destination |
| SSH service active | Applicable listener and successful remote access |
| Cron service active | Actual scheduled workload execution |
| File ownership corrected | Required operation under the intended identity |
| Free inodes available | Required file creation or workload operation |
| Unit enabled | Successful activation when required |

Successful component inspection is useful diagnostic evidence.

It does not independently establish complete functional recovery.

### 10.3 Evidence Classification

The ticket documentation distinguishes:

- Documented command execution.
- Reported command output.
- Reported observations.
- Derived technical findings.
- Reconstructed command examples.
- Supplementary diagnostic recommendations.
- Expected verification results.
- Retained verification limitations.

A reconstructed command or conceptual diagram is not represented as an original terminal capture.

### 10.4 Independent Ticket Verification Boundaries

| Ticket | Documented Recovery | Important Limitation |
|---|---|---|
| INC-001 | External IPv4 connectivity | Persistent route correction not established |
| INC-002 | Shared-file modification | Group permission change applies to the authorized group |
| INC-003 | Scheduler recovery and reported timestamps | Exact active crontab entry not retained |
| INC-004 | SSH login and shared-file modification | SSH and file verification used different accounts |
| INC-005 | Scheduler recovery and manual append | Automatic scheduled execution not established |
| INC-006 | Reported access, inode, scheduler, and application-output recovery | Separate successful touch retest and exact scheduled command not retained |

These limitations do not erase the documented practical work.

They define the scope of the available evidence.

### 10.5 Persistence Verification

Persistence requirements depend on the affected component and intended operational configuration.

Examples include:

- Persistent network configuration.
- Unit enablement.
- Socket activation configuration.
- Retained scheduled task configuration.
- Persistent filesystem mounting.
- Required ownership and permission settings.

Enablement inspection does not independently establish successful activation after reboot.

The individual tickets distinguish documented persistence-related checks from actual post-reboot verification.

### 10.6 Technical Documentation Standard

The independent ticket documentation follows a consistent structure:

1. Reported issue.
2. Troubleshooting methodology.
3. Diagnostic evidence.
4. Root-cause findings.
5. Corrective actions.
6. Functional verification.
7. Technical interpretation.
8. Relevant persistence considerations.
9. Security and operational considerations.
10. Evidence limitations.

The documentation is designed to communicate practical troubleshooting reasoning rather than command memorization alone.

---

## 11. Confidentiality, Integrity & Availability

### 11.1 Confidentiality

Relevant troubleshooting principles include:

- Protect administrative credentials.
- Protect authentication material.
- Avoid unnecessary disclosure of system information.
- Restrict access to authorized users.
- Review log content before publication.
- Avoid granting unnecessary read permissions.
- Protect sensitive configuration and troubleshooting evidence.

The independent permission-related tickets demonstrate targeted access changes rather than indiscriminate permission expansion.

The confidentiality requirements of a particular file or log depend on its content and intended access policy.

### 11.2 Integrity

Relevant troubleshooting principles include:

- Collect evidence before modifying the system.
- Verify the intended configuration target.
- Identify the applicable permission class.
- Apply targeted corrective actions.
- Avoid unnecessary ownership changes.
- Preserve relevant configuration information.
- Validate configuration changes when applicable.
- Retest the original affected operation.
- Document technical findings accurately.

INC-002 demonstrates restoration of required group write access without changing the existing file ownership.

INC-005 demonstrates correcting ownership rather than granting broad write permissions.

### 11.3 Availability

Relevant troubleshooting principles include:

- Restore required network connectivity.
- Restore affected service functionality.
- Verify applicable listener availability.
- Recover exhausted filesystem resources.
- Restore required scheduler activity.
- Maintain appropriate administrative recovery access.
- Investigate persistence requirements.
- Avoid unnecessary service disruption.

The independent tickets demonstrate controlled restoration of affected technical functions.

They do not represent production availability management or enterprise service-level commitments.

### 11.4 Operational Safety

Recommended safeguards include:

- Confirm authorization before making changes.
- Preserve appropriate configuration backups.
- Verify the intended network or storage target.
- Maintain an appropriate recovery path.
- Consider the effect on active remote sessions.
- Avoid unnecessary restarts and reboots.
- Avoid excessive file permissions.
- Review destructive command targets.
- Verify functional recovery after changes.

These safeguards represent recommended operational practices unless their execution is specifically documented.

### 11.5 Security Scope

The troubleshooting activities reinforce:

- Least-privilege principles.
- Authentication and authorization distinctions.
- Evidence-driven investigation.
- Controlled configuration changes.
- Service availability considerations.
- Sensitive-data protection.
- Accurate technical documentation.

The portfolio does not independently establish completed implementation of:

- Enterprise security monitoring.
- SIEM deployment.
- Production security incident response.
- Comprehensive system hardening.
- Enterprise vulnerability management.
- Centralized identity management.
- Enterprise access-control administration.

Supporting security knowledge is distinguished from demonstrated practical troubleshooting competencies.

---

## 12. Technical Skills & Professional Relevance

### 12.1 Practical Troubleshooting Competencies

| Technical Domain | Demonstrated Competency |
|---|---|
| Linux networking | Interface and IPv4 configuration inspection |
| Routing | Default route investigation and runtime restoration |
| Connectivity | Local gateway and external IPv4 testing |
| Linux identity | User and group membership investigation |
| Access control | Ownership and permission-class interpretation |
| Permission remediation | Targeted symbolic permission modification |
| Service administration | Runtime state investigation and service restoration |
| Process investigation | Process availability inspection |
| Startup configuration | Unit enablement inspection and correction |
| Remote administration | SSH service, socket, and listener investigation |
| Configuration validation | SSH daemon configuration validation |
| Storage diagnostics | Filesystem capacity and inode investigation |
| Filesystem remediation | Controlled recovery of exhausted inode availability |
| Scheduled tasks | Cron service and scheduled-output investigation |
| Application logging | Log inspection and output verification |
| Multi-fault troubleshooting | Investigation of multiple contributing technical conditions |
| Functional verification | Retesting affected operations |
| Technical documentation | Structured troubleshooting ticket documentation |

The competencies reflect the applicable foundational, guided, and independent practical activities.

The individual technical documents identify the relevant execution and verification boundaries.

### 12.2 Structured Troubleshooting Skills

The independent tickets demonstrate:

- Logical fault isolation.
- Evidence collection before corrective action.
- Interpretation of diagnostic results.
- Identification of affected technical dependencies.
- Separation of unrelated fault conditions.
- Continued investigation after partial remediation.
- Targeted configuration changes.
- Functional verification.
- Accurate documentation of unresolved evidence limitations.

### 12.3 Supporting Security Knowledge

The troubleshooting activities reinforce:

- Least privilege.
- Appropriate access restoration.
- Authentication versus authorization.
- Controlled administrative changes.
- Configuration integrity.
- Service availability.
- Evidence preservation.
- Operational safety.

These concepts support security-aware technical administration.

They do not establish comprehensive implementation of every recommended security control.

### 12.4 Professional Relevance

| Professional Role | Relevant Practical Competencies |
|---|---|
| NOC Technician | Connectivity diagnostics, service availability, and structured troubleshooting |
| Technical Support Engineer | Symptom reproduction, fault isolation, and functional verification |
| Linux Support Engineer | Linux services, permissions, processes, storage, and remote administration |
| Application Support Analyst | Application dependencies, scheduled tasks, and log investigation |
| Linux Web Hosting Support | SSH connectivity, permissions, service diagnostics, and filesystem investigation |
| IT Infrastructure Support | System administration, network dependencies, and targeted remediation |
| Junior Linux System Administrator | Linux configuration, service management, access control, and troubleshooting |

The portfolio demonstrates foundational practical experience relevant to these roles.

The activities were performed within a controlled homelab rather than through production infrastructure employment.

### 12.5 Certification Knowledge Application

| Certification Knowledge Area | Relevant Application |
|---|---|
| CompTIA A+ | Structured troubleshooting, system administration, and fault isolation |
| CompTIA Network+ | IPv4 addressing, routing, connectivity, and TCP diagnostics |
| CompTIA Security+ | Access control, least privilege, configuration integrity, and availability |
| Linux administration | Services, permissions, storage, processes, scheduling, and logs |

The troubleshooting activities reinforce the application of certification-related knowledge through practical Linux administration.

They are not represented as separate official certification examinations or vendor-issued practical assessments.

---

## 13. Documentation, Evidence & Section Status

### 13.1 Primary Documentation Sources

| Source | Documentation Scope |
|---|---|
| Lab-1 Primary Lab Document | Foundational deployment, administration, and troubleshooting activities |
| Lab-1 Guided Practice Scenarios | Six guided scenarios comprising 21 troubleshooting exercises |
| (DailyReview)Lab-1 Troubleshooting-Scenarios-Portfolio-REVISED | Six independently completed troubleshooting tickets |

### 13.2 Supporting Documentation Sources

Additional supporting documentation includes:

- Lab-1 Linux Command Reference.
- Lab-1 Linux Concepts, Command Understanding & Extensions.
- (DailyReview)Lab-1 Linux Troubleshooting Quick reference & Decision Guide.

The supporting documents provide command explanations, technical concepts, diagnostic workflows, and troubleshooting decision guidance.

### 13.3 Portfolio Evidence

The troubleshooting documentation contains:

- Documented commands.
- Reported observations.
- Reported verification results.
- Technical findings.
- Corrective actions.
- Conceptual architecture diagrams.
- Troubleshooting decision trees.
- Supplementary diagnostic guidance.
- Evidence limitations.

The principal evidence type is documented commands, reported observations, and verification results.

The documentation does not claim the availability of a complete original screenshot collection, raw terminal transcript, or shell-history export for every practical activity.

### 13.4 Practical Activity Classification

| Classification | Quantity | Documentation Status |
|---|---:|---|
| Foundational troubleshooting incidents | 6 | Documented |
| Guided practice scenarios | 6 | Documented |
| Individual guided troubleshooting exercises | 21 | Documented |
| Independently completed troubleshooting tickets | 6 | Individually documented |

The six guided scenarios contain the 21 guided exercises.

These counts should not be added together as separate independent troubleshooting tickets.

### 13.5 Independent Troubleshooting Ticket Status

| Ticket | Practical Completion | Principal Verification |
|---|---|---|
| INC-001 | Independently completed | External IPv4 connectivity restored |
| INC-002 | Independently completed | Shared-file modification verified |
| INC-003 | Independently completed | Cron recovery and scheduled timestamps reported |
| INC-004 | Independently completed | SSH login and shared-file modification verified |
| INC-005 | Independently completed | Cron recovery and manual destination append verified |
| INC-006 | Independently completed | Multi-fault recovery and scheduled application output reported |

Practical completion describes completion of the documented troubleshooting activity.

It does not establish that every possible verification or persistence test was performed.

### 13.6 Section Scope & Limitations

The troubleshooting portfolio does not independently establish:

- Production infrastructure administration.
- Production incident response.
- Enterprise NOC employment experience.
- Enterprise monitoring platform deployment.
- Comprehensive Linux security hardening.
- Complete terminal captures for every exercise.
- Execution of every supplementary diagnostic command.
- Implementation of every recommended operational safeguard.
- Complete historical root-cause certainty.
- Successful post-reboot verification for every ticket.
- Automatic scheduled execution where only manual output was verified.

The documentation accurately distinguishes controlled homelab activities from production operational experience.

### 13.7 Section Status

| Component | Status |
|---|---|
| Foundational troubleshooting documentation | Prepared |
| Guided troubleshooting practice documentation | Prepared |
| Guided scenario inventory | 6 scenarios |
| Guided exercise inventory | 21 exercises |
| Independent troubleshooting tickets | 6 independently completed |
| Independent ticket documentation | Prepared |
| Troubleshooting methodology documentation | Prepared |
| Command reference documentation | Prepared |

The troubleshooting portfolio demonstrates the practical application of Linux administration, networking, remote access, access control, storage diagnostics, service management, scheduling, and evidence-driven technical investigation.

**Classification: Foundational, Guided, and Independently Completed Linux Troubleshooting Activities.**

---

## Repository Navigation

### Troubleshooting Documentation

- [Guided Troubleshooting Practice](guided-practice/)
- [Independently Completed Troubleshooting Tickets](completed-incidents/)

### Independent Troubleshooting Tickets

- [INC-001 — External Network Connectivity Failure](completed-incidents/INC-001-external-connectivity-failure.md)
- [INC-002 — Shared File Permission Failure](completed-incidents/INC-002-shared-file-permission-failure.md)
- [INC-003 — Scheduled Task Failure](completed-incidents/INC-003-scheduled-task-failure.md)
- [INC-004 — SSH & Shared File Failure](completed-incidents/INC-004-ssh-and-shared-file-failure.md)
- [INC-005 — Scheduled Log Update Failure](completed-incidents/INC-005-scheduled-log-update-failure.md)
- [INC-006 — Scheduled Application Logging Failure](completed-incidents/INC-006-application-logging-failure.md)

### Additional Repository Sections

- [Main Repository](../README.md)
- [Server Deployment](../01-server-deployment/)
- [System Administration](../02-system-administration/)
- [Remote Administration](../03-remote-administration/)

### Supporting Documentation

- [Linux Command Reference](../documentation/command-reference.md)
- [Linux Troubleshooting Methodology](../documentation/troubleshooting-methodology.md)
