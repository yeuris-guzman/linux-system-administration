# Linux System Administration

## Overview

This section documents hands-on Linux system administration activities performed within the Ubuntu Server & Remote Administration homelab.

The exercises focus on managing processes, services, users, groups, permissions, storage, packages, files, logs, and scheduled tasks within an Ubuntu Server environment.

The objective is to develop practical Linux administration competencies while reinforcing structured troubleshooting, system-state interpretation, targeted configuration changes, and functional verification.

These foundational activities support subsequent remote administration, guided troubleshooting practice, and six independently completed troubleshooting tickets.

## Objectives

- Inspect Linux system resources and running processes.
- Manage foreground and background shell jobs.
- Perform controlled process termination.
- Inspect and manage systemd services.
- Distinguish runtime activity from unit enablement.
- Administer local users and groups.
- Configure file and directory ownership and permissions.
- Implement shared-directory group inheritance.
- Inspect block devices, filesystems, and LVM allocation.
- Manage software packages using APT.
- Perform filesystem navigation and file management.
- Investigate file-based logs and systemd journal entries.
- Configure and verify scheduled tasks using cron.
- Apply structured troubleshooting and verification principles.

---

## 1. Lab Environment

| Component | Configuration |
|---|---|
| Operating system | Ubuntu Server 24.04 LTS |
| Virtualization platform | Oracle VirtualBox 7.2.14 |
| Virtual machine | Ubuntu-Server01 |
| Guest hostname | `ubuntu-server01` |
| Virtual CPU allocation | 2 vCPUs |
| Allocated memory | 3 GB |
| Virtual disk capacity | 30 GB |
| Storage management | LVM |
| Administrative account | `labadmin` |
| Practice account | `junior1` |
| Foundational shared group | `linuxsupport` |
| Service manager | systemd |
| Task scheduler | cron |
| Package manager | APT |
| Remote administration | OpenSSH |

The system administration exercises were performed within the controlled Linux environment established during the server deployment phase.

The `linuxsupport` group used in the foundational exercises is distinct from the `support` group used in subsequent troubleshooting scenarios.

Additional infrastructure details are documented in the [Server Deployment & Configuration](../01-server-deployment/) section.

---

## 2. System Administration Architecture

```mermaid
flowchart TD
    A["Ubuntu Server 24.04 LTS"]
    B["Linux Administration Environment"]
    C["Processes and Services"]
    D["Users, Groups and Permissions"]
    E["Storage and Filesystems"]
    F["Packages and Files"]
    G["Logs and Journal"]
    H["Scheduled Tasks"]
    I["System Inspection and Functional Verification"]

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
```

The diagram illustrates the principal administration domains covered throughout this section.

These domains represent related areas of Linux administration rather than isolated system components.

A single operational issue may involve dependencies across multiple domains, requiring investigation of service state, execution identity, permissions, storage availability, and diagnostic evidence.

---

## 3. Technical Documentation

This section contains six detailed technical documents.

| Document | Primary Focus |
|---|---|
| [Process & Service Management](process-and-service-management.md) | Process inspection, job control, signals, and systemd |
| [Users, Groups & Permissions](users-groups-and-permissions.md) | Identity, ownership, permissions, and group inheritance |
| [Storage & Filesystem Management](storage-and-filesystem-management.md) | Block devices, filesystem capacity, and LVM inspection |
| [Package & File Management](package-and-file-management.md) | APT, package verification, and filesystem operations |
| [Logging & Log Analysis](logging-and-log-analysis.md) | File-based logs, journal investigation, and live log observation |
| [Scheduled Task Administration](scheduled-task-administration.md) | Cron configuration, execution, and output verification |

The following sections summarize the practical activities and principal technical findings associated with each document.

Detailed command explanations, execution context, diagnostic findings, and verification procedures are maintained in the corresponding technical files.

---

## 4. Process & Service Management

### Foundational Activities

The process and service management exercises included:

- Inspecting running processes using `ps` and `pgrep`.
- Observing system and process activity using `top`.
- Identifying processes with comparatively high CPU or memory utilization.
- Running controlled foreground and background processes.
- Suspending and resuming shell jobs.
- Bringing background jobs into the foreground.
- Practicing SIGTERM and SIGKILL in separate controlled exercises.
- Inspecting SSH service state.
- Stopping, starting, and restarting the SSH service.
- Inspecting associated process identifiers and journal entries.

The exercises reinforce the distinction between shell jobs, operating-system processes, and systemd-managed units.

### Process Management Commands

| Command | Administrative Purpose |
|---|---|
| `ps aux` | Inspect running processes |
| `pgrep` | Identify matching process IDs |
| `pgrep -a` | Display matching PIDs and full command lines |
| `top` | Observe system and process activity |
| `jobs` | Inspect jobs managed by the current shell |
| `jobs -l` | Display shell jobs and associated PIDs |
| `bg` | Resume a stopped job in the background |
| `fg` | Bring a job into the foreground |
| `kill` | Send a signal, defaulting to SIGTERM |
| `kill -9` | Send SIGKILL to the specified process |

By default, `pgrep` matches process names using a pattern. The `-a` option displays the full command line alongside matching process IDs.

Shell job identifiers are distinct from operating-system process identifiers.

### Controlled Process Termination

SIGTERM requests termination and permits ordinary signal handling where supported by the target process.

SIGKILL cannot be caught, blocked, or ignored by the target process and prevents ordinary signal-handling cleanup.

Successful signal delivery does not independently establish that the target process has exited.

Process identity, operational impact, and resulting process state should be evaluated before and after termination.

The foundational exercises used SIGTERM and SIGKILL in separate controlled demonstrations.

The SIGKILL exercise does not establish that SIGTERM failed against the same process.

### Service Management

| Command | Administrative Purpose |
|---|---|
| `systemctl status` | Inspect unit state and related information |
| `systemctl is-active` | Inspect current unit activity |
| `systemctl is-enabled` | Inspect unit-file enablement state |
| `systemctl start` | Request unit activation |
| `systemctl stop` | Request unit deactivation |
| `systemctl restart` | Request unit restart |
| `systemctl enable` | Configure applicable unit enablement |
| `journalctl -u` | Inspect unit-associated journal entries |

These commands summarize relevant operations across the foundational and troubleshooting exercises rather than a single execution sequence.

### Runtime State vs. Unit Enablement

```mermaid
flowchart TD
    A["systemd Unit"]
    B["Runtime State"]
    C["Unit-File State"]
    D["Active, Inactive, Failed or Transitional"]
    E["Enabled, Disabled, Static, Masked or Other"]
    F["Inspect Processes, Logs and Relevant Resources"]
    G["Evaluate Activation and Startup Configuration"]
    H["Verify Required Functionality"]

    A --> B
    A --> C
    B --> D
    C --> E
    D --> F
    E --> G
    F --> H
    G --> H
```

Current activity and unit enablement are separate administrative properties.

An active unit does not necessarily require a continuously running daemon.

An enabled unit is not guaranteed to start successfully during a future boot.

A disabled unit may still be activated through dependencies, socket activation, manual activation, or other mechanisms.

Service activity, process availability, listener availability, and application functionality represent distinct verification layers.

[View Process & Service Management](process-and-service-management.md)

---

## 5. Users, Groups & Permissions

### Foundational Activities

The identity and access administration exercises included:

- Inspecting account identity and group membership.
- Creating the `linuxsupport` group.
- Establishing the `junior1` practice account.
- Configuring supplementary group membership.
- Inspecting file and directory ownership.
- Investigating shared-directory access failures.
- Configuring group ownership.
- Applying targeted group write permission.
- Testing file creation under the affected-user context.
- Configuring directory setgid.
- Verifying group inheritance for newly created files.

### Shared-Directory Configuration

| Component | Configuration |
|---|---|
| Administrative account | `labadmin` |
| Practice account | `junior1` |
| Shared group | `linuxsupport` |
| Shared directory | `/srv/linuxsupport` |
| Initial directory owner | `root` |
| Initial directory group | `root` |
| Configured directory group | `linuxsupport` |
| Group write access | Configured |
| Directory setgid | Configured |

### Documented Permission Progression

| Stage | Ownership | Permission Mode | Observed Result |
|---|---|---|---|
| Initial configuration | `root:root` | `0755` | File creation failed |
| Group ownership correction | `root:linuxsupport` | `0755` | File creation still failed |
| Group write correction | `root:linuxsupport` | `0775` | File creation succeeded |
| Directory setgid configuration | `root:linuxsupport` | `2775` | Group inheritance observed |

The numeric permission progression represents the documented initial configuration and modes derived from the described permission changes.

It is not presented as a verbatim sequence of retained numeric command outputs.

### Shared-Directory Troubleshooting Sequence

```mermaid
flowchart TD
    A["Practice User Cannot Create File"]
    B["Inspect User Identity and Group Membership"]
    C["Inspect Directory Ownership and Permissions"]
    D["Configure Intended Directory Group"]
    E["Retest File Creation"]
    F["File Creation Still Fails"]
    G["Identify Missing Group Write Permission"]
    H["Add Required Group Write Permission"]
    I["Verify Successful File Creation"]
    J["Inspect New File Group Ownership"]
    K["Configure Directory setgid"]
    L["Create Another File"]
    M["Verify Shared Group Inheritance"]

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

The diagram summarizes the documented foundational shared-directory exercise.

The exercise demonstrates that correct group membership and directory group ownership do not independently establish sufficient write access.

The applicable permission bits must also permit the intended operation.

### File and Directory Permissions

| Permission | Regular File | Directory |
|---|---|---|
| Read (`r`) | Read file contents | List directory entry names |
| Write (`w`) | Modify file contents | Create, remove, or rename directory entries, subject to applicable permissions |
| Execute (`x`) | Permit execution | Traverse or search the directory |

Directory entry modification generally requires both write and execute access to the containing directory.

Access may also depend on parent-directory traversal, ACLs, sticky-bit restrictions, filesystem state, and other security controls.

For ordinary Unix permission checks, the applicable owner, group, or other permission class is selected according to the process identity and resource ownership.

These permission classes are not simply added together.

### Directory setgid

Directory setgid supports shared-group inheritance for newly created filesystem entries.

The foundational exercise demonstrated the difference between file creation before and after directory setgid was configured.

Before setgid, the newly created practice file used the user's primary group.

After setgid, a newly created file inherited the directory's `linuxsupport` group.

Directory setgid does not independently grant group write permission.

Resulting access also depends on file creation modes, umask, applicable ACLs, and other access-control mechanisms.

### Foundational vs. Independent Permission Exercises

| Attribute | Foundational Exercise | Independent Shared-File Tickets |
|---|---|---|
| Group | `linuxsupport` | `support` |
| Resource | `/srv/linuxsupport` | `/tmp/shared-team.txt` |
| Primary focus | Directory access and inheritance | Existing file access and modification |
| Classification | Foundational administration | Independent troubleshooting |

The foundational shared-directory exercise remains distinct from the later independent permission troubleshooting tickets.

[View Users, Groups & Permissions](users-groups-and-permissions.md)

---

## 6. Storage & Filesystem Management

### Foundational Activities

The storage exercises focused on inspection and interpretation of the existing Linux storage configuration.

Practical activities included:

- Identifying virtual disks and partitions.
- Inspecting mounted filesystems.
- Reviewing filesystem capacity and utilization.
- Inspecting LVM physical volumes.
- Inspecting volume group allocation.
- Inspecting logical volume allocation.
- Distinguishing unallocated volume group capacity from available filesystem space.

### Observed Storage Configuration

| Component | Identifier | Approximate Capacity |
|---|---|---|
| Virtual disk | `/dev/sda` | 30 GB |
| LVM partition | `/dev/sda3` | 28 GB |
| Volume group | `ubuntu-vg` | 28 GB |
| Logical volume | `ubuntu-lv` | 14 GB |
| Unallocated volume group capacity | `ubuntu-vg` | 14 GB |
| Mounted root filesystem | `/` | Inspected |

The values preserve the approximate capacity notation used in the original lab documentation.

They are not presented as exact byte measurements.

The configured virtual disk capacity is distinct from the actual storage consumed on the Windows host.

### Storage Inspection Commands

```bash
lsblk
df -h
sudo pvs
sudo vgs
sudo lvs
```

| Storage Layer | Inspection Purpose |
|---|---|
| Block devices | Identify disks and partitions |
| Mounted filesystems | Inspect filesystem capacity |
| Physical volumes | Inspect storage assigned to LVM |
| Volume groups | Inspect storage capacity pooled from physical volumes |
| Logical volumes | Inspect allocated logical storage |

Unallocated volume group extents represent capacity that may be available for additional logical volume allocation.

They are not equivalent to available space within an existing mounted filesystem.

### Relationship to Storage Troubleshooting

Subsequent guided and independent troubleshooting exercises extended these concepts to:

- Filesystem data-block exhaustion.
- Filesystem inode exhaustion.
- Missing mounted filesystems.
- File creation failures.
- Storage-related application output failures.

Related filesystem troubleshooting commands include:

```bash
df -h
df -i
```

The `df -h` command reports filesystem space usage in human-readable units.

The `df -i` command reports inode usage for filesystems that expose inode accounting.

These measurements help distinguish filesystem capacity problems from inode exhaustion.

The inode exhaustion and storage remediation exercises are documented separately within the troubleshooting section.

The foundational storage exercise did not include documented manual LVM provisioning, logical volume expansion, or filesystem resizing.

[View Storage & Filesystem Management](storage-and-filesystem-management.md)

---

## 7. Package & File Management

### Foundational Activities

The package and filesystem exercises included:

- Inspecting installed package status.
- Searching available package metadata.
- Reviewing package information.
- Installing the `tree` package.
- Verifying installed package state.
- Inspecting executable version information.
- Testing the utility's directory-listing functionality.
- Removing the package.
- Previewing automatically removable dependencies.
- Navigating the filesystem.
- Creating files and directories.
- Copying files and directory structures.
- Renaming and moving files.
- Removing controlled practice files and directories.

### Package Management Lifecycle

```mermaid
flowchart TD
    A["Inspect Existing Package State"]
    B["Search Available Package Metadata"]
    C["Review Package Information"]
    D["Install Required Package"]
    E["Verify Installed Package State"]
    F["Inspect Executable Version"]
    G["Test Intended Utility Functionality"]
    H["Remove Package"]
    I["Verify Executable Availability After Removal"]
    J["Preview Dependency Cleanup"]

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

The diagram summarizes the foundational package-management exercise involving the `tree` package.

### Package Management Commands

| Command | Administrative Purpose |
|---|---|
| `dpkg -l tree` | Inspect package status |
| `apt search '^tree$'` | Search available package metadata for the package name |
| `apt show tree` | Inspect package information |
| `sudo apt install tree` | Install the package |
| `tree --version` | Execute the utility and inspect its version |
| `tree /srv/linuxsupport` | Test directory-listing functionality |
| `sudo apt remove tree` | Remove the package |
| `sudo apt autoremove --dry-run` | Preview automatically removable dependencies |

The package-management exercise distinguished package installation status from executable availability and intended utility functionality.

The directory-listing operation provided additional functional verification beyond the executable version check.

APT searches and package information depend on the available local package metadata.

The dependency-cleanup dry run was used to preview proposed changes rather than remove packages.

Package purging and actual dependency removal are not presented as completed activities in this exercise.

### Foundational Practice Workspace

The filesystem exercises established a working directory at:

```text
/home/labadmin/support-lab/
```

Representative files and directories used during the foundational exercises include:

```text
support-lab/
├── server.conf
├── notes.txt
├── logs/
│   └── application.log
└── configs/
    └── server.conf.backup
```

This tree summarizes documented workspace elements.

It is not presented as an exact final filesystem inventory.

The temporary backup directory used during the file-management exercise was removed following the controlled practice operations.

### Filesystem Operations

| Command | Administrative Purpose |
|---|---|
| `pwd` | Display the current working directory |
| `cd` | Change the working directory |
| `mkdir` | Create directories |
| `touch` | Create an empty file or update timestamps |
| `ls` | Inspect directory entries |
| `cp` | Copy files or directory structures |
| `mv` | Move or rename filesystem entries |
| `rm` | Remove filesystem entries |
| `rmdir` | Remove empty directories |
| `find` | Locate filesystem entries |

File removal, overwrite, and recursive operations require appropriate target and scope verification.

A local configuration file copy was created during the foundational exercise.

A local file copy does not independently establish a verified, resilient backup or a successful restoration procedure.

[View Package & File Management](package-and-file-management.md)

---

## 8. Logging & Log Analysis

### Foundational Activities

The logging and diagnostic investigation exercises included:

- Creating and inspecting controlled application log files.
- Searching log content using `grep`.
- Inspecting recent file entries using `tail`.
- Reviewing larger text files using `less`.
- Locating files using `find`.
- Filtering journal entries by service and severity.
- Investigating current and previous boot entries.
- Reviewing SSH service events.
- Observing newly generated log content using `tail -f`.
- Using separate SSH sessions for log observation and simulated log generation.

### Log Sources

| Log Source | Application |
|---|---|
| File-based application logs | Controlled text-based log investigation |
| systemd journal | System and service event investigation |

### File-Based Log Investigation

Representative diagnostic commands include:

```bash
cat logs/application.log
less logs/application.log
grep -in "error" logs/application.log
tail -n 10 logs/application.log
tail -f logs/application.log
```

These commands illustrate relevant file inspection, text filtering, and live observation techniques.

They assume execution from the appropriate practice working directory.

They are not presented as a verbatim execution transcript.

The `tail -f` command follows file content and displays newly available output.

It does not independently establish a complete monitoring solution, guaranteed event collection, or reliable handling of every log rotation scenario.

### systemd Journal Investigation

Relevant journal operations include:

```bash
journalctl -u ssh
journalctl -u ssh -n 10
journalctl -p err -n 20
journalctl -b -p err
journalctl -b -1 -p err
```

The exercises reinforced service-specific, severity-based, and boot-specific investigation.

The `journalctl -u ssh` command displays journal entries associated with the SSH unit. It does not necessarily include every relevant authentication, application, or system event.

The `err` priority filter includes the following severity levels:

| Priority | Severity |
|---|---|
| 0 | Emergency |
| 1 | Alert |
| 2 | Critical |
| 3 | Error |

Previous-boot evidence depends on journal availability, access permissions, and retention.

Historical journal errors should be evaluated according to the affected service, event timing, reported symptoms, and corroborating evidence.

Their presence alone does not establish the cause of a current incident.

### Live Log Observation

```mermaid
flowchart TD
    A["SSH Session 2"]
    B["Append Simulated Log Entry"]
    C["Controlled application.log File"]
    D["Newly Appended Log Content"]
    E["SSH Session 1 - tail -f"]

    A --> B
    B -->|"Write"| C
    C --> D
    D -->|"Display"| E
```

One SSH session monitored the controlled application log while another appended a simulated error entry.

The exercise demonstrated observation of newly written log content across separate remote sessions.

The simulated error messages do not establish that an actual production application or web service experienced a failure.

The exercise did not establish deployment of centralized logging, a SIEM, automated alerting, or a production application monitoring service.

[View Logging & Log Analysis](logging-and-log-analysis.md)

---

## 9. Scheduled Task Administration

### Foundational Activities

The scheduled task administration exercises included:

- Inspecting cron service state.
- Inspecting cron startup enablement.
- Reviewing the current user's crontab.
- Configuring a recurring test task.
- Observing automatically generated timestamps.
- Reviewing scheduler journal entries.
- Removing the controlled test entry.
- Inspecting the crontab following removal.
- Observing scheduled output cessation during the verification period.

### Scheduler Configuration

| Component | Configuration |
|---|---|
| Scheduler | cron |
| Service manager | systemd |
| Scheduling interface | User crontab |
| Test command | `date` |
| Test output | Timestamp entries |
| Configured schedule | Once per minute |
| Output destination | `/home/labadmin/support-lab/cron-test.log` |

### Documented Scheduled Test

```cron
* * * * * date >> /home/labadmin/support-lab/cron-test.log
```

The entry schedules the `date` command once per minute and appends its output to the controlled test log.

Actual execution depends on scheduler availability, the configured entry, execution identity, command availability, and access to the output destination.

### Scheduling Verification Workflow

```mermaid
flowchart TD
    A["Inspect Cron Service State"]
    B["Inspect Unit Enablement"]
    C["Inspect Current User Crontab"]
    D["Configure Scheduled Test"]
    E["Observe Scheduled Interval"]
    F{"New Timestamp Entries Observed?"}
    G["Review Scheduler Journal"]
    H["Verify Test Workload Execution"]
    I["Remove Controlled Test Entry"]
    J["Verify Updated Crontab"]
    K["Observe Output Cessation"]
    L["Investigate Configuration, Identity, Logs and Destination"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F -->|"Yes"| G
    G --> H
    H --> I
    I --> J
    J --> K
    F -->|"No"| L
    L --> E
```

The workflow summarizes the foundational scheduled task exercise and illustrates the investigation required if expected output is absent.

The unsuccessful-output branch represents supplementary troubleshooting guidance rather than an additional failure documented during the foundational exercise.

### Scheduled Task Verification

| Verification Layer | Relevant Operation |
|---|---|
| Scheduler availability | `systemctl status cron` |
| Unit enablement | `systemctl is-enabled cron` |
| Scheduled configuration | `crontab -l` |
| Scheduler activity | `journalctl -u cron` |
| Functional output | Inspect `cron-test.log` |
| Task removal | Inspect the updated crontab |
| Post-removal behavior | Observe the output file during the verification period |

### Scheduled Task Dependencies

Successful scheduled execution may depend on:

- Scheduler availability.
- Correct task configuration.
- Execution identity.
- Command availability.
- Environment variables and command search paths.
- Working directory.
- Destination ownership and permissions.
- Filesystem capacity and inode availability.

An active cron service does not independently establish successful execution of a particular task.

Scheduler journal entries indicating command invocation do not independently establish successful command completion.

The foundational timestamp exercise included observation of newly generated output as functional verification.

### Scheduled Task Removal

The controlled test entry was removed after the scheduled execution exercise.

Removing a crontab entry prevents future matching invocations from that entry.

It does not automatically delete previously generated output or necessarily terminate an invocation that is already running.

The existing timestamp log remained available for inspection.

Output cessation was verified during the documented observation period rather than established as an indefinite guarantee.

[View Scheduled Task Administration](scheduled-task-administration.md)

---

## 10. Technologies & Tools

### Administration Technologies

| Technology | Application |
|---|---|
| Ubuntu Server | Linux administration environment |
| Oracle VirtualBox | Controlled virtualized infrastructure |
| Linux shell | Command-line administration |
| systemd | Service and unit management |
| systemd journal | System and service event investigation |
| LVM | Logical storage allocation |
| APT | Software package management |
| dpkg | Package status inspection |
| cron | Scheduled task administration |
| OpenSSH | Remote administration |

### Command Categories

| Administration Domain | Relevant Commands |
|---|---|
| System resources | `top`, `uptime`, `free`, `lscpu`, `nproc` |
| Process inspection | `ps`, `pgrep` |
| Shell job control | `jobs`, `bg`, `fg` |
| Process signaling | `kill` |
| Service management | `systemctl` |
| Account inspection | `id`, `getent` |
| Account administration | `adduser`, `groupadd`, `usermod`, `su` |
| Ownership and permissions | `ls`, `chown`, `chgrp`, `chmod` |
| Storage inspection | `lsblk`, `df`, `pvs`, `vgs`, `lvs` |
| Package administration | `apt`, `dpkg` |
| File management | `mkdir`, `touch`, `cp`, `mv`, `rm`, `rmdir` |
| Text inspection | `cat`, `less`, `head`, `tail` |
| Searching and filtering | `find`, `grep` |
| Journal investigation | `journalctl` |
| Scheduled tasks | `crontab` |

These categories summarize relevant utilities across the foundational exercises, troubleshooting activities, and supporting command documentation.

They do not establish that every listed command or possible command variation was executed during the foundational exercises.

Exact command arguments, execution context, documented results, and supplementary examples are covered in the individual technical documents and the [Linux Command Reference](../documentation/command-reference.md).

---

## 11. Administration Verification

The foundational exercises emphasized verification following administrative operations.

| Administration Activity | Documented Verification |
|---|---|
| Process inspection | Process information and identifiers inspected |
| Shell job control | Foreground, stopped, and background job states observed |
| Controlled process termination | Termination behavior observed |
| SSH service administration | Unit state, process information, and journal entries inspected |
| Account administration | Identity and group membership inspected |
| Shared-directory configuration | Successful affected-user file creation |
| Directory setgid | Shared-group inheritance observed |
| Storage inspection | Device, filesystem, and LVM information reviewed |
| Package installation | Installed status, executable version, and intended utility functionality verified |
| Package removal | Executable availability rechecked |
| Dependency cleanup | Proposed removals previewed |
| File management | Resulting filesystem entries inspected |
| Live log observation | Newly appended log content observed |
| Scheduled task configuration | Automatically generated timestamps observed |
| Scheduled task removal | Updated crontab and output cessation inspected |

These results describe the foundational administration exercises.

They do not establish that every possible verification method was performed after every administrative action.

### Verification Principles

- Confirm the intended system, process, service, account, or filesystem target.
- Inspect relevant state before making changes.
- Identify the affected technical layer.
- Apply the smallest justified administrative change.
- Inspect resulting system state.
- Retest the originally affected operation.
- Distinguish configuration changes from functional recovery.
- Document remaining verification limitations.

The broader troubleshooting methodology is documented in the [Linux Troubleshooting Methodology](../documentation/troubleshooting-methodology.md).

---

## 12. Relationship to Independent Troubleshooting Tickets

The foundational administration exercises provide technical context for six independently completed troubleshooting tickets.

The following five incidents are most directly associated with system administration competencies.

| Independent Ticket | Relevant Administration Competencies |
|---|---|
| [INC-002 — Shared File Permission Failure](../04-troubleshooting/completed-incidents/INC-002-shared-file-permission-failure.md) | Group membership, ownership, and permission analysis |
| [INC-003 — Scheduled Task Failure](../04-troubleshooting/completed-incidents/INC-003-scheduled-task-failure.md) | Service state, enablement, journal investigation, and scheduled execution |
| [INC-004 — SSH & Shared File Failure](../04-troubleshooting/completed-incidents/INC-004-ssh-and-shared-file-failure.md) | Service administration, process inspection, and file permissions |
| [INC-005 — Scheduled Log Update Failure](../04-troubleshooting/completed-incidents/INC-005-scheduled-log-update-failure.md) | Scheduler availability, file ownership, and write-access verification |
| [INC-006 — Application Logging Failure](../04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md) | Directory ownership, inode availability, scheduler recovery, and log verification |

[INC-001 — External Connectivity Failure](../04-troubleshooting/completed-incidents/INC-001-external-connectivity-failure.md) primarily relates to the network configuration and routing competencies documented in the server deployment section.

### Independent Incident Verification Boundaries

| Ticket | Principal Documented Result |
|---|---|
| INC-002 | Successful shared-file modification as `junior1` |
| INC-003 | Cron recovery and newly generated scheduled test timestamps |
| INC-004 | SSH access using `labadmin` and file modification using `junior1` |
| INC-005 | Cron recovery and successful manual log append |
| INC-006 | Restored inode availability, cron activity, and new application log output |

The independent incidents contain their own diagnostic findings, corrective actions, and verification boundaries.

Important distinctions include:

- INC-002 restored write access through the owning group's permission bits rather than granting an exclusive permission to `junior1`.
- INC-003 verified scheduled test output rather than establishing successful execution of every original scheduled workload.
- INC-004 verified SSH authentication using `labadmin`, not successful remote authentication using `junior1`.
- INC-005 verified cron state and manual log modification, but automatic scheduled execution was not independently established.
- INC-006 verified restored inode availability, cron activity, and new application log entries. Exact attribution of the new entries to a particular process remains limited by the retained evidence.

The foundational administration exercises, guided practice scenarios, and independent troubleshooting tickets remain separate classifications.

The foundational exercises are not counted as additional independent troubleshooting tickets.

---

## 13. Confidentiality, Integrity & Availability

The administration activities reinforce operational security considerations relevant to Linux infrastructure support.

### Confidentiality

- Protect administrative credentials and authentication material.
- Restrict access to sensitive files and configuration data.
- Evaluate user and group access requirements.
- Review process arguments and diagnostic output before publication.
- Protect sensitive log content and configuration copies.
- Avoid unnecessary disclosure of account and system information.
- Evaluate the exposure introduced by shared-group access.

### Integrity

- Verify the intended administrative target.
- Preserve required configuration before modification.
- Apply targeted ownership and permission changes.
- Preserve unrelated supplementary group memberships.
- Avoid unnecessarily broad permission grants.
- Evaluate the effect of permission changes on other authorized users.
- Obtain software from trusted and appropriately configured package repositories.
- Review package metadata and proposed package changes.
- Verify file removal, overwrite, and recursive operation scope.
- Preserve relevant diagnostic evidence before cleanup.
- Validate configuration changes where applicable.
- Distinguish documented observations from inferred results.

### Availability

- Evaluate service dependencies before interruption.
- Maintain appropriate recovery access.
- Verify process identity before signaling or termination.
- Prefer controlled termination requests where appropriate.
- Avoid unnecessary service restarts and reboots.
- Evaluate filesystem capacity and inode availability.
- Review scheduled workload dependencies.
- Account for the operational impact of file removal.
- Verify application and service functionality following changes.

These considerations represent recommended administrative safeguards.

They are not presented as controls independently implemented during every foundational exercise.

---

## 14. Technical Skills Demonstrated

| Technical Domain | Practical Competency |
|---|---|
| Linux command-line administration | System inspection and administrative operations |
| Process management | Process identification and controlled termination |
| Resource analysis | CPU, memory, and load interpretation |
| Shell administration | Foreground and background job control |
| Service management | systemd unit and process investigation |
| Identity administration | Local user and group management |
| Access control | Ownership and ordinary permission analysis |
| Shared resources | Group write access and directory inheritance |
| Storage administration | Block device, filesystem, and LVM inspection |
| Package administration | Installation, verification, and removal |
| Filesystem administration | File creation, navigation, copying, moving, and removal |
| Logging | File-based and journal investigation |
| Live log observation | Observation of newly generated log entries |
| Scheduled tasks | Cron configuration and execution verification |
| Troubleshooting | Dependency analysis and targeted fault isolation |
| Technical documentation | Structured findings and verification reporting |
| Operational security | Controlled changes and CIA considerations |

### Professional Relevance

The administration exercises reinforce competencies relevant to:

- Linux technical support.
- Network Operations Center operations.
- Application support.
- Infrastructure support.
- Linux web hosting support.
- Remote system administration.
- Junior Linux system administration.

The section demonstrates practical familiarity with Linux administrative operations, system dependencies, diagnostic evidence, and functional verification.

---

## 15. Documentation, Evidence & Section Status

### Primary Documentation Source

| Attribute | Details |
|---|---|
| Source | Lab-1 Primary Lab Document |
| Environment | Controlled Ubuntu Server homelab |
| Documentation scope | Foundational Linux system administration |
| Technical documents | 6 |
| Evidence type | Documented observations and retained command history |

### Supporting Documentation

The system administration documentation is supported by:

- Lab-1 Linux Command Reference.
- Lab-1 Linux Concepts, Command Understanding & Extensions.
- Lab-1 Linux Troubleshooting Quick Reference & Decision Guide.
- Lab-1 Guided Practice Scenarios.
- Lab-1 Troubleshooting-Scenarios-Portfolio-REVISED.

The technical documents distinguish:

- Documented commands and observations.
- Reconstructed or representative command examples.
- Derived technical findings.
- Supplementary administrative guidance.
- Guided troubleshooting practice.
- Independently completed troubleshooting tickets.
- Remaining verification limitations.

Architecture and workflow diagrams are explanatory representations rather than original terminal captures.

### Scope & Limitations

This section does not claim:

- Production Linux infrastructure administration.
- Enterprise identity management deployment.
- Comprehensive ACL or mandatory access-control configuration.
- Manual LVM provisioning, logical volume expansion, or filesystem resizing.
- Comprehensive backup-and-restore testing.
- Automated configuration management deployment.
- Centralized logging or SIEM deployment.
- Production application monitoring.
- Automated incident remediation.
- Comprehensive scheduled workload monitoring.
- Complete raw terminal output for every exercise.
- Implementation of every recommended operational safeguard.

The documentation describes practical administration activities completed within the controlled homelab environment.

### Section Status

| Administration Area | Status |
|---|---|
| Process inspection | Completed |
| Shell job control | Completed |
| Controlled process termination | Completed |
| Service administration | Completed |
| User and group administration | Completed |
| Ownership and permission management | Completed |
| Shared-directory group inheritance | Verified |
| Storage and LVM inspection | Completed |
| Package installation and removal | Completed |
| Dependency-cleanup preview | Completed |
| File and directory management | Completed |
| File-based log investigation | Completed |
| Journal investigation | Completed |
| Live log observation | Verified |
| Scheduled task configuration | Completed |
| Automatic scheduled test output | Verified |
| Controlled scheduled task removal | Completed |
| Technical documentation | Prepared |

The foundational Linux system administration exercises established practical competencies supporting subsequent remote administration and troubleshooting activities.

**Classification: Foundational Linux System Administration.**

---

## Repository Navigation

### System Administration Documents

- [Process & Service Management](process-and-service-management.md)
- [Users, Groups & Permissions](users-groups-and-permissions.md)
- [Storage & Filesystem Management](storage-and-filesystem-management.md)
- [Package & File Management](package-and-file-management.md)
- [Logging & Log Analysis](logging-and-log-analysis.md)
- [Scheduled Task Administration](scheduled-task-administration.md)

### Additional Repository Sections

- [Main Repository](../README.md)
- [Server Deployment](../01-server-deployment/)
- [Remote Administration](../03-remote-administration/)
- [Troubleshooting](../04-troubleshooting/)
- [Guided Troubleshooting Practice](../04-troubleshooting/guided-practice/)
- [Completed Independent Incidents](../04-troubleshooting/completed-incidents/)
- [Linux Command Reference](../documentation/command-reference.md)
- [Troubleshooting Methodology](../documentation/troubleshooting-methodology.md)
