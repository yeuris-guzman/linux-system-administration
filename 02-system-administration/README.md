# System Administration

## Overview

This section documents the foundational Linux system administration activities completed within the Ubuntu Server & Remote Administration homelab.

The practical activities build upon the Ubuntu Server environment established during the server deployment phase.

The project demonstrates hands-on experience in:

- Linux process identification and management.
- Foreground and background shell job control.
- Systemd service administration.
- User and group administration.
- Filesystem ownership and permissions.
- Shared-directory access and group inheritance.
- Storage and Logical Volume Manager (LVM) inspection.
- Package and file management.
- System journal and application log investigation.
- Live log monitoring.
- Cron and scheduled task administration.
- Structured troubleshooting and functional verification.

These activities establish the administrative foundation supporting subsequent remote administration, guided troubleshooting practice, and independently completed troubleshooting tickets.

---

## Administration Highlights

| Accomplishment | Status |
|---|---|
| Process identification and resource inspection | Completed |
| Foreground and background job management | Completed |
| Controlled process termination | Completed |
| Systemd service administration | Completed |
| SSH service interruption and recovery | Verified |
| User and group administration | Completed |
| Shared-directory permission troubleshooting | Resolved |
| Shared-directory group inheritance | Verified |
| Storage and LVM inspection | Completed |
| Package installation and removal | Completed |
| File and directory administration | Completed |
| System journal investigation | Completed |
| Application log monitoring | Completed |
| Automated cron task execution | Verified |
| Scheduled task cleanup | Verified |

The completed activities demonstrate practical Linux administration and troubleshooting within a controlled homelab environment.

---

## Technical Documentation

| Document | Technical Focus |
|---|---|
| [Process & Service Management](process-and-service-management.md) | Processes, signals, shell jobs, systemd, and service verification |
| [Users, Groups & Permissions](users-groups-and-permissions.md) | Account administration, ownership, permissions, and group inheritance |
| [Storage & Filesystem Management](storage-and-filesystem-management.md) | Block devices, mounted filesystems, LVM, and storage interpretation |
| [Package & File Management](package-and-file-management.md) | APT, package verification, file operations, and configuration copies |
| [Logging & Log Analysis](logging-and-log-analysis.md) | System journals, application logs, filtering, and live monitoring |
| [Scheduled Task Administration](scheduled-task-administration.md) | Cron configuration, automatic execution, output verification, and cleanup |

The individual documents contain detailed technical procedures, commands, diagnostic observations, troubleshooting workflows, verification results, and applicable evidence limitations.

---

## Project Objectives

- Identify running processes and interpret their operating state.
- Inspect CPU and memory utilization.
- Perform controlled process termination.
- Manage foreground and background shell jobs.
- Inspect and administer systemd services.
- Distinguish runtime service state from startup configuration.
- Create and administer Linux users and groups.
- Investigate ownership and permission-related failures.
- Configure and verify shared-directory group inheritance.
- Inspect block devices, filesystems, and LVM allocation.
- Install, verify, and remove software packages.
- Manage files, directories, and configuration copies.
- Investigate system and application logs.
- Configure and verify scheduled task execution.
- Apply targeted corrective actions.
- Verify restored functionality.
- Document technical findings and troubleshooting outcomes.

---

## 1. Lab Environment

### Host Environment

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 |
| Virtualization platform | Oracle VirtualBox 7.2.14 |
| Host administration interface | Windows PowerShell |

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

The IPv4 address represents the observed DHCP assignment within the VirtualBox NAT environment rather than a manually configured static address.

See [Server Deployment & Configuration](../01-server-deployment/README.md) for the underlying infrastructure documentation.

### Administrative Accounts and Groups

| Account or Group | Purpose |
|---|---|
| `labadmin` | Primary administrative account |
| `junior1` | Additional account used in permission exercises |
| `linuxsupport` | Foundational shared-directory group |
| `support` | Separate group used in later troubleshooting exercises |

The `linuxsupport` and `support` groups belong to distinct practical exercises and are not interchangeable.

### Foundational Practice Resources

| Resource | Purpose |
|---|---|
| `/srv/linuxsupport` | Shared-directory permission and group inheritance exercises |
| `~/support-lab/` | File and directory management workspace |
| `~/support-lab/logs/application.log` | Controlled application log investigation |
| `~/support-lab/cron-test.log` | Scheduled task output verification |

The home-directory paths above refer to the administrative account's practice workspace.

These resources represent controlled homelab activities rather than production application infrastructure.

---

## 2. System Administration Architecture

```mermaid
flowchart TD
    A["Windows 10 Host"]
    B["Oracle VirtualBox"]
    C["Ubuntu Server 24.04 LTS"]

    A --> B
    B --> C

    C --> D["Processes and Services"]
    C --> E["Users and Permissions"]
    C --> F["Storage and Filesystems"]
    C --> G["Packages and Files"]
    C --> H["System and Application Logs"]
    C --> I["Scheduled Tasks"]

    D --> J["Structured Troubleshooting"]
    E --> J
    F --> J
    G --> J
    H --> J
    I --> J

    J --> K["Functional Verification"]
    K --> L["Technical Documentation"]
```

The architecture illustrates the relationship between the Linux administrative domains and the troubleshooting methodology developed throughout the homelab.

These domains are interconnected.

For example:

- Service availability may depend on process state and valid configuration.
- Application functionality may depend on filesystem permissions.
- Scheduled tasks may depend on scheduler availability and destination access.
- Application logging may depend on available filesystem capacity.
- Troubleshooting may require correlation between process state, service configuration, permissions, and historical log evidence.

---

## 3. Technologies & Tools

| Technology or Tool | Application |
|---|---|
| Ubuntu Server | Linux system administration |
| Oracle VirtualBox | Virtualized infrastructure |
| Bash | Command execution and shell job management |
| systemd | Service and unit administration |
| journald | System journal collection and inspection |
| OpenSSH | Remote administration and service management |
| APT | Package management |
| dpkg | Installed-package database inspection |
| LVM | Logical storage management |
| cron | Scheduled command execution |
| Linux CLI | Configuration, diagnostics, and verification |
| grep | Text filtering and log investigation |
| tail | Recent output inspection and live monitoring |
| tree | Directory hierarchy inspection |

---

## 4. Process & Service Management

### Process Identification

The foundational process management activities focused on identifying running processes, inspecting resource utilization, and understanding process operating states.

Practical activities included:

- Process enumeration.
- Process ownership inspection.
- Process identifier identification.
- Command-line inspection.
- Name-based process filtering.
- CPU and memory utilization inspection.
- Identification of resource-consuming processes.
- Interpretation of process states.

Representative commands:

```bash
ps aux
top
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head
```

The commands provide diagnostic snapshots rather than comprehensive historical performance measurements.

### Shell Job Control

Controlled sleep processes were used to demonstrate foreground and background job management.

| Operation | Purpose |
|---|---|
| `jobs` | Display jobs managed by the current shell |
| `jobs -l` | Display jobs and associated process identifiers |
| `Ctrl+Z` | Normally suspend the foreground job |
| `bg %1` | Resume the specified job in the background |
| `fg %1` | Bring the specified job into the foreground |
| `Ctrl+C` | Normally interrupt the foreground process group |

A shell job identifier is distinct from an operating-system process identifier (PID).

The specified job identifier must correspond to the actual job being managed.

### Controlled Process Termination

The foundational lab demonstrated SIGTERM and SIGKILL using separate controlled processes.

| Signal | Number | Purpose |
|---|---:|---|
| SIGTERM | 15 | Request process termination |
| SIGKILL | 9 | Force process termination |

Representative command templates:

```bash
kill <PID>
kill -9 <PID>
```

SIGTERM allows a process an opportunity to handle the termination request and perform appropriate cleanup.

SIGKILL does not allow normal application-level signal handling or cleanup.

The target process must be identified before executing a termination command.

### Documented Termination Results

| Verification | SIGTERM | SIGKILL |
|---|---|---|
| Separate controlled process | Yes | Yes |
| Termination command executed | Yes | Yes |
| Recorded shell notification | Terminated | Killed |
| Subsequent process-search result retained | Yes | No |

The SIGKILL exercise was a separate demonstration rather than an escalation following an unsuccessful SIGTERM attempt.

A separate post-SIGKILL process-search result was not retained.

### Systemd Service Administration

The SSH service was used to demonstrate Linux service administration.

Practical activities included:

- Service-state inspection.
- Associated process identification.
- Controlled service interruption.
- Inactive service-state verification.
- Service journal investigation.
- Service restoration.
- Service restart.
- Startup configuration inspection.
- Post-recovery verification.

Representative diagnostic commands:

```bash
systemctl status ssh
systemctl is-active ssh
systemctl is-enabled ssh
pgrep -a sshd
```

The documented service-management operations included stopping, starting, and restarting the SSH service.

### Runtime State and Startup Configuration

| State or Operation | Meaning |
|---|---|
| Active | The unit is currently active |
| Inactive | The unit is not currently active |
| Enabled | The unit is configured for applicable automatic activation |
| Disabled | The unit is not enabled through its normal installation links |
| Start | Activate the specified unit |
| Stop | Deactivate the specified unit |
| Restart | Stop and start the specified unit |

An enabled unit is not necessarily currently active.

An active unit is not necessarily enabled for automatic startup.

An active service also does not independently establish successful application communication or remote authentication.

Socket activation and other dependencies may affect how services become active.

### Documented Service Verification

| Verification | Result |
|---|---|
| Initial SSH service inspection | Completed |
| Initial recorded service PID | 832 |
| Controlled service interruption | Completed |
| Inactive service state | Verified |
| Associated process absence | Verified |
| SSH service restoration | Successful at service level |
| Service enablement | Verified |
| Separate restart exercise | PID changed from 1479 to 1494 |
| Service journal inspection | Completed |
| Current and previous boot inspection | Completed |

The initial PID of 832 and the later restart PIDs of 1479 and 1494 represent separate observations.

Successful service recovery was verified at the service and process level.

Remote SSH authentication is addressed separately in the remote administration documentation.

See [Process & Service Management](process-and-service-management.md) for the complete practical procedures and verification results.

---

## 5. Users, Groups & Permissions

### User and Group Administration

The foundational lab established practical experience with Linux identity and access administration.

| Account or Group | Recorded Identifier |
|---|---|
| `labadmin` | UID/GID 1000 |
| `linuxsupport` | GID 1001 |
| `junior1` | UID/GID 1002 |

Practical activities included:

- Inspecting the administrative account.
- Creating the `linuxsupport` group.
- Creating the `junior1` user.
- Assigning supplementary group membership.
- Verifying account and group information.
- Investigating shared-directory access.

Representative diagnostic commands:

```bash
id
id junior1
getent group linuxsupport
ls -ld /srv/linuxsupport
```

### Linux Permission Model

Linux traditional filesystem permissions distinguish between:

- File or directory owner.
- Assigned group.
- Other users.

| Permission | Numerical Value | File Application | Directory Application |
|---|---:|---|---|
| Read | 4 | Read file contents | List directory entries |
| Write | 2 | Modify file contents | Modify directory entries |
| Execute | 1 | Execute the file where applicable | Traverse the directory |

Directory access depends on the applicable combination of permissions, ownership, path traversal requirements, and other access controls.

### Shared-Directory Permission Troubleshooting

The foundational permission investigation involved the directory:

`/srv/linuxsupport`

The `junior1` account was unable to create a file within the shared directory despite being assigned to the intended support group.

The investigation identified two contributing conditions:

1. Incorrect directory group ownership.
2. Missing group write permission.

### Documented Troubleshooting Sequence

| Stage | Ownership | Mode | Result |
|---|---|---|---|
| Initial configuration | root:root | 0755 | File creation denied |
| Group ownership corrected | root:linuxsupport | 0755 | File creation still denied |
| Group write added | root:linuxsupport | 0775 | File creation successful |
| setgid configured | root:linuxsupport | 2775 | Group inheritance verified |

The numerical modes are derived from the documented permission configuration and changes.

The intermediate retest demonstrated that correcting group ownership alone was insufficient.

The directory still lacked the group write permission required for the intended operation.

### Corrective Actions

The documented corrective actions involved:

- Preserving root as the directory owner.
- Assigning the intended `linuxsupport` group.
- Adding the required group write permission.
- Retesting file creation using the affected account.

Representative reconstruction of the documented changes:

```bash
sudo chgrp linuxsupport /srv/linuxsupport
sudo chmod g+w /srv/linuxsupport
```

The exact original command syntax was not retained for every permission change.

The commands above represent the documented corrective intent.

Successful creation of `test.txt` verified resolution of the original permission failure.

### Shared-Directory Group Inheritance

Following the permission incident, setgid was configured on the shared directory.

Representative command:

```bash
sudo chmod g+s /srv/linuxsupport
```

On a directory, setgid causes newly created files to inherit the directory's group ownership.

Newly created subdirectories normally inherit the setgid bit as well.

### Documented Group Inheritance Verification

| Verification File | Recorded Ownership |
|---|---|
| `test.txt` | junior1:junior1 |
| `ticket2.txt` | junior1:linuxsupport |

The second file demonstrated successful group inheritance after setgid configuration.

Setgid does not independently guarantee that every newly created file is group-writable.

File permissions remain affected by the requested creation mode, umask, and applicable access control settings.

The documented directory configuration also retained read and traversal permissions for other users.

It is therefore not represented as an exclusively group-accessible directory.

### Troubleshooting Lessons

- Group membership alone does not establish resource access.
- Correct group ownership alone does not establish sufficient permissions.
- Directory write and traversal permissions must support the intended operation.
- Permission changes should be targeted to the identified problem.
- The original failed operation should be retested using the affected account.
- Group inheritance and group write permissions are separate considerations.

See [Users, Groups & Permissions](users-groups-and-permissions.md) for the complete investigation and administrative procedures.

---

## 6. Storage & Filesystem Management

The storage component established practical experience inspecting Linux storage resources and interpreting Logical Volume Manager allocation.

### Documented Storage Configuration

| Component | Configuration |
|---|---|
| Virtual disk capacity | 30 GB |
| LVM partition | `/dev/sda3` |
| Approximate LVM partition capacity | 28 GB |
| Volume group | `ubuntu-vg` |
| Approximate volume group capacity | 28 GB |
| Logical volume | `ubuntu-lv` |
| Approximate logical volume capacity | 14 GB |
| Approximate unallocated VG capacity | 14 GB |

The capacities represent approximate documented observations rather than current live storage measurements.

### LVM Architecture

```mermaid
flowchart TD
    A["30 GB Virtual Disk"]
    B["LVM Partition - /dev/sda3"]
    C["Physical Volume"]
    D["Volume Group - ubuntu-vg"]
    E["Logical Volume - ubuntu-lv"]
    F["Mounted Filesystem"]
    G["Unallocated VG Capacity"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    D --> G
```

LVM introduces a logical storage management layer between the underlying block devices and the filesystems that use allocated logical volumes.

| LVM Component | Purpose |
|---|---|
| Physical Volume (PV) | Storage initialized for LVM use |
| Volume Group (VG) | Storage pool formed from physical volumes |
| Logical Volume (LV) | Allocated logical block device within a volume group |

Unallocated volume group capacity is not the same as available space within an existing mounted filesystem.

### Storage Inspection Commands

```bash
lsblk
df -h
sudo pvs
sudo vgs
sudo lvs
```

| Command | Purpose |
|---|---|
| `lsblk` | Inspect block devices and storage relationships |
| `df -h` | Inspect mounted filesystem capacity and utilization |
| `pvs` | Inspect LVM physical volumes |
| `vgs` | Inspect volume group capacity and allocation |
| `lvs` | Inspect logical volume allocation |

The foundational activities included:

- Block-device inspection.
- Partition identification.
- Mounted filesystem inspection.
- Filesystem capacity interpretation.
- Physical volume inspection.
- Volume group inspection.
- Logical volume inspection.
- Identification of unallocated LVM capacity.

Storage expansion, filesystem repair, physical disk health testing, and formal storage performance benchmarking are not represented as completed foundational activities.

See [Storage & Filesystem Management](storage-and-filesystem-management.md) for detailed storage observations and technical explanations.

---

## 7. Package & File Management

### Package Administration

The foundational package management activities used APT and dpkg to demonstrate Linux software administration.

The `tree` utility was used as the practical package management example.

### Documented Package Lifecycle

| Activity | Result |
|---|---|
| Initial package and executable inspection | Utility unavailable |
| Package search | Package located |
| Package metadata inspection | Completed |
| Package installation | Completed |
| Installed-package database verification | Installed status confirmed |
| Executable version verification | Successful |
| Functional directory hierarchy test | Successful |
| Package removal | Completed |
| Automatic dependency cleanup preview | Dry run completed |

Representative commands:

```bash
apt search tree
apt show tree
sudo apt install tree
dpkg -l tree
tree --version
tree /srv/linuxsupport
sudo apt remove tree
sudo apt autoremove --dry-run
```

The installed-package database and functional execution tests provided complementary verification.

Package installation status alone does not establish that the intended utility executes successfully.

### Package Removal Distinctions

| Operation | Purpose | Classification |
|---|---|---|
| `apt remove` | Remove installed software | Executed |
| `apt purge` | Remove software and applicable package-managed configuration | Studied |
| `apt autoremove` | Remove dependencies considered no longer required | Studied |
| `apt autoremove --dry-run` | Preview proposed dependency removal | Executed |

The dependency cleanup dry run did not establish that the proposed packages were actually removed.

### File and Directory Administration

The practical file management activities included:

- Directory creation.
- File creation.
- File copying.
- File movement.
- Configuration file copies.
- Directory hierarchy inspection.
- Targeted file removal.
- Empty directory removal.
- Workspace organization.
- Ownership and permission inspection.

Representative utilities:

| Command | Purpose |
|---|---|
| `pwd` | Display the current working directory |
| `ls` | List directory contents |
| `mkdir` | Create directories |
| `touch` | Create an empty file or update timestamps |
| `cp` | Copy files or directories |
| `mv` | Move or rename files and directories |
| `rm` | Remove files or applicable directory structures |
| `rmdir` | Remove empty directories |
| `tree` | Display a directory hierarchy |
| `cat` | Display file contents |

Configuration copies were used as practical file management exercises.

They are not represented as a comprehensive backup, recovery, or disaster recovery implementation.

See [Package & File Management](package-and-file-management.md) for the complete package lifecycle and filesystem administration activities.

---

## 8. Logging & Log Analysis

The logging component established practical experience investigating system journals, service events, and controlled application logs.

### System Journal Investigation

The foundational activities included:

- SSH service journal inspection.
- Controlled service shutdown investigation.
- Service recovery journal inspection.
- Severity-based filtering.
- Current-boot journal inspection.
- Previous-boot journal inspection.
- Correlation of service state with recorded events.

Representative commands:

```bash
journalctl -u ssh
journalctl -b
journalctl -b -1
journalctl -p err
```

| Command | Purpose |
|---|---|
| `journalctl -u ssh` | Inspect SSH unit journal entries |
| `journalctl -b` | Inspect current-boot journal entries |
| `journalctl -b -1` | Inspect the previous boot when retained |
| `journalctl -p err` | Inspect error-priority and more severe entries |

Journal availability depends on logging configuration, retention, and applicable access permissions.

A recorded service startup event does not independently establish complete application functionality.

### Controlled Application Log Investigation

A practice application log was maintained at:

`/home/labadmin/support-lab/logs/application.log`

The log was used to demonstrate:

- File-based log inspection.
- Identification of relevant log entries.
- Text filtering.
- Recent-entry inspection.
- Live log monitoring.
- Correlation of generated events with observed output.

Representative commands:

```bash
cat ~/support-lab/logs/application.log
grep "ERROR" ~/support-lab/logs/application.log
tail ~/support-lab/logs/application.log
tail -f ~/support-lab/logs/application.log
```

The application log contained controlled homelab-generated events.

It was not collected from a production application.

### Live Log Monitoring

The practical monitoring exercise demonstrated how newly appended log entries could be observed using a continuously running file-monitoring command.

The monitoring process was subsequently stopped using `Ctrl+C`.

This exercise demonstrates manual live log observation rather than implementation of a centralized monitoring or Security Information and Event Management (SIEM) platform.

### Logging Troubleshooting Principles

- A running service may still experience application errors.
- Log entries should be correlated with the affected operation.
- The absence of a matching log entry does not independently establish that an event never occurred.
- Relevant log sources, time ranges, severity levels, and access permissions must be considered.
- Logging failures may involve service state, configuration, permissions, or storage availability.

See [Logging & Log Analysis](logging-and-log-analysis.md) for the complete logging activities and documented verification results.

---

## 9. Scheduled Task Administration

The scheduled-task component established practical experience configuring, verifying, and removing automated Linux tasks using cron.

### Scheduler Administration

The practical activities included:

- Cron service-state inspection.
- Cron service enablement inspection.
- User crontab inspection.
- Scheduled task configuration.
- Automatic command execution.
- Generated output verification.
- Scheduler journal inspection.
- Test schedule removal.
- Post-cleanup verification.

Representative diagnostic commands:

```bash
systemctl status cron
systemctl is-enabled cron
crontab -l
```

An active cron service does not independently establish that an individual scheduled task executes successfully.

The schedule, execution environment, command, destination permissions, and resulting output must also be considered.

### Documented Scheduled Task

The following every-minute scheduled task was configured in the user crontab:

```cron
* * * * * date >> /home/labadmin/support-lab/cron-test.log
```

The five asterisks specify execution every minute.

The `date` command generates the current date and time.

The `>>` shell redirection operator appends the generated output to the specified file rather than replacing its existing contents.

### Crontab Scheduling Fields

| Field | Purpose |
|---|---|
| Minute | Minute of the hour |
| Hour | Hour of the day |
| Day of month | Calendar day |
| Month | Calendar month |
| Day of week | Day of the week |

A user-specific crontab contains five scheduling fields followed by the command.

System-style crontab entries also include the applicable execution username.

### Scheduled Task Verification

The installed schedule was inspected using:

```bash
crontab -l
```

Generated output was inspected using:

```bash
cat ~/support-lab/cron-test.log
```

Scheduler activity was inspected using:

```bash
journalctl -u cron --since "10 minutes ago"
```

Multiple automatically generated timestamps were observed in the output file.

This provided functional evidence that the scheduled command executed.

### Scheduled Task Cleanup

Following successful execution verification, the test schedule was removed using the crontab editor.

```bash
crontab -e
```

The updated schedule was inspected:

```bash
crontab -l
```

The retained output file was subsequently inspected:

```bash
tail -n 2 ~/support-lab/cron-test.log
```

No additional timestamp was observed during the documented post-cleanup observation period.

The original output file was retained.

### Documented Verification Results

| Verification | Result |
|---|---|
| Cron service inspection | Completed |
| Service enablement inspection | Completed |
| Test schedule installation | Completed |
| Installed schedule inspection | Completed |
| Automatic execution | Multiple timestamps generated |
| Output verification | Successful |
| Scheduler journal inspection | Completed |
| Test schedule removal | Confirmed |
| Updated crontab inspection | Completed |
| Post-cleanup observation | No new timestamp observed |

The exercise established practical scheduled task administration and basic command automation.

It is not represented as implementation of a comprehensive enterprise automation or orchestration platform.

See [Scheduled Task Administration](scheduled-task-administration.md) for the complete configuration, verification, and cleanup procedures.

---

## 10. Troubleshooting Methodology

The administrative activities reinforce a structured troubleshooting approach.

1. Identify the reported issue.
2. Determine the affected user, process, service, or resource.
3. Establish the expected behavior.
4. Reproduce the reported symptom where applicable.
5. Inspect relevant system configuration and operating state.
6. Collect diagnostic evidence.
7. Identify the demonstrated contributing conditions.
8. Apply a targeted corrective action.
9. Retest the original failed operation.
10. Perform applicable persistence or cleanup checks.
11. Document the findings and verification results.

### Administrative Troubleshooting Areas

| Reported Symptom | Investigation Focus |
|---|---|
| Process consuming excessive resources | Process identity and CPU or memory utilization |
| Service unavailable | Runtime state, configuration, processes, and logs |
| Service not automatically starting | Unit enablement and activation dependencies |
| Permission denied | User identity, group membership, ownership, and permissions |
| Unexpected file group ownership | Directory ownership and setgid configuration |
| Filesystem capacity issue | Mounted filesystem usage and storage allocation |
| Package unavailable | Package state, repository information, and executable availability |
| Application log failure | Service state, destination permissions, storage, and log configuration |
| Scheduled task failure | Scheduler state, installed schedule, execution environment, and output |

The specific investigation sequence depends on the affected component and available evidence.

See [Troubleshooting Methodology](../documentation/troubleshooting-methodology.md) for the complete diagnostic framework.

---

## 11. Relationship to Completed Troubleshooting Tickets

The foundational administration activities support the later guided and independent troubleshooting phases.

### Troubleshooting Classification

| Activity Category | Completed |
|---|---:|
| Foundational troubleshooting incidents | 6 |
| Guided practice scenarios | 6 |
| Individual exercises within guided scenarios | 21 |
| Independent troubleshooting tickets | 6 |

The 21 guided exercises are contained within the six guided practice scenarios.

They are not additional independent troubleshooting tickets.

All six independent troubleshooting tickets were completed independently within the controlled homelab environment.

### Independent Troubleshooting Tickets

| Ticket | Relevant Administrative Skills |
|---|---|
| [INC-001 — External Connectivity Failure](../04-troubleshooting/completed-incidents/INC-001-external-connectivity-failure.md) | Network configuration and layered connectivity diagnostics |
| [INC-002 — Shared File Permission Failure](../04-troubleshooting/completed-incidents/INC-002-shared-file-permission-failure.md) | User identity, group membership, and filesystem permissions |
| [INC-003 — Scheduled Task Failure](../04-troubleshooting/completed-incidents/INC-003-scheduled-task-failure.md) | Cron service administration and scheduled execution verification |
| [INC-004 — SSH and Shared File Failure](../04-troubleshooting/completed-incidents/INC-004-ssh-and-shared-file-failure.md) | SSH service diagnostics and filesystem access troubleshooting |
| [INC-005 — Scheduled Log Update Failure](../04-troubleshooting/completed-incidents/INC-005-scheduled-log-update-failure.md) | Scheduler administration, log output, and permissions |
| [INC-006 — Application Logging Failure](../04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md) | Service diagnostics, filesystem capacity, and application logging |

The individual tickets document the specific faults investigated, diagnostic procedures, corrective actions, and verification results.

The foundational administration exercises are separate from these independently completed investigations.

See [Troubleshooting Overview](../04-troubleshooting/README.md) for the complete troubleshooting portfolio.

---

## 12. Representative Diagnostic Commands

### Process and Service Administration

| Command | Purpose |
|---|---|
| `ps aux` | Inspect running processes |
| `pgrep -a` | Locate processes by name |
| `top` | Inspect process and resource activity |
| `jobs -l` | Inspect current shell jobs |
| `kill` | Send a signal to a process |
| `systemctl status` | Inspect unit state and related information |
| `systemctl is-active` | Inspect runtime unit state |
| `systemctl is-enabled` | Inspect unit enablement |
| `journalctl -u` | Inspect unit-specific journal entries |

### Identity and Permissions

| Command | Purpose |
|---|---|
| `id` | Inspect user and group identities |
| `getent group` | Retrieve group information |
| `ls -l` | Inspect ownership and permissions |
| `ls -ld` | Inspect directory ownership and permissions |
| `chgrp` | Change assigned group ownership |
| `chown` | Change file or directory ownership |
| `chmod` | Modify permission bits |

### Storage and Filesystem Administration

| Command | Purpose |
|---|---|
| `lsblk` | Inspect block devices |
| `df -h` | Inspect mounted filesystem utilization |
| `free -h` | Inspect memory and swap utilization |
| `pvs` | Inspect LVM physical volumes |
| `vgs` | Inspect LVM volume groups |
| `lvs` | Inspect LVM logical volumes |

### Package and File Administration

| Command | Purpose |
|---|---|
| `apt search` | Search available packages |
| `apt show` | Inspect package metadata |
| `apt install` | Install software packages |
| `apt remove` | Remove software packages |
| `dpkg -l` | Inspect installed-package information |
| `cp` | Copy files and directories |
| `mv` | Move or rename files |
| `mkdir` | Create directories |
| `rm` | Remove files or applicable directories |
| `tree` | Display directory hierarchy |

### Logging and Scheduled Tasks

| Command | Purpose |
|---|---|
| `journalctl` | Inspect system journal entries |
| `grep` | Filter matching text |
| `tail` | Inspect recent file contents |
| `tail -f` | Observe appended file contents |
| `crontab -l` | Inspect installed user schedules |
| `crontab -e` | Edit the user crontab |
| `date` | Generate date and time output |

These tables summarize representative administrative commands relevant to the completed activities.

Commands requiring additional arguments must be completed using the applicable user, process, service, destination, or filesystem path.

The supporting technical documents distinguish documented execution from representative syntax and supplementary diagnostic guidance.

See [Linux Command Reference](../documentation/command-reference.md) for additional command documentation.

---

## 13. Security & Operational Considerations

The foundational administration activities reinforce the importance of targeted configuration changes and functional verification.

### Process and Service Administration

- Confirm the target process before sending termination signals.
- Prefer graceful termination when appropriate.
- Evaluate service dependencies before stopping or restarting services.
- Distinguish runtime service state from startup configuration.
- Verify the affected functionality following service recovery.

### Identity and Access Administration

- Verify the affected user's identity and group membership.
- Preserve appropriate administrative ownership.
- Apply the minimum permission change required for the intended operation.
- Avoid unnecessary unrestricted or recursive permission changes.
- Verify access using the affected account.
- Distinguish group inheritance from file-level write permissions.

### Storage and File Administration

- Distinguish filesystem capacity from unallocated LVM capacity.
- Inspect the affected filesystem before modifying storage configuration.
- Confirm source and destination paths before copying or removing files.
- Review proposed package dependency removal before applying changes.
- Preserve relevant configuration and diagnostic information.

### Logging and Scheduled Tasks

- Protect sensitive information contained in logs.
- Correlate log entries with the affected operation.
- Verify the execution context of scheduled tasks.
- Confirm that the intended output is generated.
- Remove temporary test schedules after verification.

These considerations represent practical lessons and applicable operational principles.

They are not represented as a comprehensive production security hardening or compliance implementation.

---

## 14. Technical Skills Demonstrated

### Linux Administration

- Linux command-line administration.
- Process and resource inspection.
- Shell job control.
- Controlled process termination.
- Systemd service management.
- Local user and group administration.
- Filesystem ownership and permissions.
- Shared-directory group inheritance.
- Package installation and removal.
- File and directory administration.

### Storage Administration

- Block-device inspection.
- Mounted filesystem inspection.
- Storage capacity interpretation.
- LVM physical volume inspection.
- Volume group and logical volume inspection.
- Identification of allocated and unallocated storage capacity.

### Logging and Automation

- System journal investigation.
- Service-specific log filtering.
- Boot-specific journal inspection.
- File-based application log analysis.
- Live log monitoring.
- Cron configuration.
- Automated command execution.
- Scheduled task output verification.
- Temporary schedule cleanup.

### Structured Troubleshooting

- Symptom reproduction.
- Process and service fault isolation.
- User access troubleshooting.
- Storage and filesystem investigation.
- Diagnostic evidence correlation.
- Root cause identification.
- Targeted corrective actions.
- Functional verification.
- Technical documentation.

---

## 15. Professional Relevance

The completed activities demonstrate foundational competencies relevant to:

- Linux Support Engineer.
- Technical Support Engineer.
- Network Operations Center (NOC) Technician or Analyst.
- IT Infrastructure Support.
- Application Support Analyst.
- Junior Linux System Administrator.

Relevant operational responsibilities include:

- Investigating Linux service availability.
- Supporting user access and permission requests.
- Inspecting system resource utilization.
- Diagnosing application and service failures.
- Reviewing system and application logs.
- Investigating scheduled task failures.
- Verifying software installation.
- Documenting troubleshooting findings and corrective actions.

The foundational exercises emphasize understanding why an operation failed rather than relying solely on memorized commands.

The six independently completed troubleshooting tickets demonstrate subsequent application of these administrative and diagnostic skills.

---

## 16. Documentation & Evidence

The technical documentation is based on the original written Homelab 1 records.

### Primary Source

- Lab-1 Primary Lab Document.

### Supporting Sources

- Lab-1 Linux Command Reference.
- Lab-1 Linux Concepts, Command Understanding & Extensions.
- Lab-1 Linux Troubleshooting Quick Reference & Decision Guide.
- Lab-1 Guided Practice Scenarios.
- Lab-1 Troubleshooting Scenarios Portfolio.

The supporting technical Markdown documents consolidate relevant practical activities, recorded observations, technical explanations, and verification results.

### Evidence Classification

| Content | Evidence Basis |
|---|---|
| Process inspection | Documented command execution and observations |
| Process termination | Recorded signal exercises and shell notifications |
| SSH service administration | Documented service states and process information |
| User and group administration | Recorded account and group information |
| Permission troubleshooting | Documented ownership and permission changes |
| Group inheritance | Recorded verification file ownership |
| Storage configuration | Documented block-device and LVM observations |
| Package management | Documented package lifecycle and functional verification |
| Application logging | Controlled practice log observations |
| Scheduled task execution | Recorded automatically generated timestamps |
| Scheduled task cleanup | Documented configuration and output checks |
| Architecture diagrams | Reconstructed technical representations |
| Supplementary commands | Additional diagnostic guidance |

Homelab 1 does not contain a dedicated screenshot or packet capture portfolio.

The documentation relies primarily on original written technical records, recorded command results, configuration information, troubleshooting observations, and verification outcomes.

Reconstructed configurations and representative commands are identified where applicable.

---

## 17. Project Status

| Component | Status |
|---|---|
| Process administration | Completed |
| Shell job management | Completed |
| Controlled process termination | Completed |
| Systemd service administration | Completed |
| SSH service recovery | Verified at service level |
| User and group administration | Completed |
| Shared-directory permission incident | Resolved |
| Shared-directory group inheritance | Verified |
| Storage and LVM inspection | Completed |
| Package installation and removal | Completed |
| File and directory management | Completed |
| System journal investigation | Completed |
| Application log investigation | Completed |
| Live log monitoring | Completed |
| Scheduled task configuration | Completed |
| Automatic scheduled execution | Verified |
| Scheduled task cleanup | Verified |
| Supporting technical documentation | Completed |
| Independent troubleshooting tickets | 6 of 6 completed |

The completed system administration activities established the practical foundation for remote administration and structured Linux troubleshooting.

---

## Scope & Limitations

This project represents practical Linux system administration within a controlled virtualized homelab.

It does not represent professional production infrastructure administration.

The documented process termination exercises used separate controlled processes.

A separate post-SIGKILL process-search result was not retained.

SSH service recovery does not independently establish successful remote authentication.

The shared-directory setgid configuration establishes group inheritance rather than comprehensive collaborative access control.

The documented storage activities establish inspection and interpretation of storage allocation rather than completed storage expansion or filesystem repair.

The package dependency cleanup exercise used a dry run.

The application logs were generated within the controlled homelab rather than collected from a production application.

Scheduled task cleanup was verified within the documented observation period.

The system resource observations do not represent comprehensive performance benchmarking or long-term availability testing.

Dedicated screenshots, packet captures, and complete raw terminal histories are not retained for this foundational lab.

The technical documentation distinguishes foundational exercises, guided practice, and independently completed troubleshooting tickets.

Technical findings are presented within the scope of the original written records and documented verification results.

---

## Related Documentation

- [Server Deployment & Configuration](../01-server-deployment/README.md)
- [Process & Service Management](process-and-service-management.md)
- [Users, Groups & Permissions](users-groups-and-permissions.md)
- [Storage & Filesystem Management](storage-and-filesystem-management.md)
- [Package & File Management](package-and-file-management.md)
- [Logging & Log Analysis](logging-and-log-analysis.md)
- [Scheduled Task Administration](scheduled-task-administration.md)
- [Remote Administration](../03-remote-administration/README.md)
- [Guided Practice Scenarios](../04-troubleshooting/guided-practice/README.md)
- [Troubleshooting Overview](../04-troubleshooting/README.md)
- [Linux Command Reference](../documentation/command-reference.md)
- [Troubleshooting Methodology](../documentation/troubleshooting-methodology.md)
- [Main Repository README](../README.md)
