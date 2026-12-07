# System Administration

## Overview

This section documents the foundational Linux system administration activities completed within the Ubuntu Server & Remote Administration homelab.

The practical activities build upon the Ubuntu Server environment established during the server deployment phase.

The section focuses on:

- Linux process identification and management.
- Shell job control.
- Systemd service administration.
- User and group administration.
- Filesystem ownership and permissions.
- Shared-directory access and group inheritance.
- Storage and LVM inspection.
- Package management.
- File and directory management.
- Log and journal investigation.
- Live application log monitoring.
- Cron and scheduled task administration.
- Structured troubleshooting and functional verification.

These activities establish the administrative foundation supporting subsequent remote administration, guided troubleshooting practice, and independently completed troubleshooting tickets.

## Objectives

- Identify and investigate Linux processes.
- Interpret process states and resource utilization.
- Perform controlled process termination.
- Manage foreground and background shell jobs.
- Inspect and manage systemd services.
- Distinguish runtime service state from startup configuration.
- Administer local users and groups.
- Investigate filesystem ownership and permission failures.
- Configure and verify shared-directory group inheritance.
- Inspect block devices, mounted filesystems, and LVM allocation.
- Perform package installation, verification, and removal.
- Manage files, directories, and configuration copies.
- Investigate system and application logs.
- Configure and verify scheduled task execution.
- Apply structured troubleshooting and verification methodologies.
- Document technical findings and evidence limitations.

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
| IPv4 assignment | DHCP |
| Observed default gateway | `10.0.2.2` |

### Administrative Accounts and Groups

| Account or Group | Purpose |
|---|---|
| `labadmin` | Primary administrative account |
| `junior1` | Testing account used in permission exercises |
| `linuxsupport` | Foundational shared-directory group |
| `support` | Separate group used in guided and independent troubleshooting exercises |

The linuxsupport and support groups belong to distinct practical exercises and should not be treated as interchangeable.

### Foundational Practice Resources

| Resource | Purpose |
|---|---|
| `/srv/linuxsupport` | Shared-directory ownership, permissions, and group inheritance |
| `/home/labadmin/support-lab/` | File and directory management workspace |
| `/home/labadmin/support-lab/logs/application.log` | Controlled application log investigation |
| `/home/labadmin/support-lab/cron-test.log` | Scheduled task output verification |

These resources represent controlled homelab practice environments rather than production application infrastructure.

---

## 2. System Administration Architecture

```mermaid
flowchart TD
    A["Windows 10 Host"]
    B["Oracle VirtualBox"]
    C["Ubuntu Server 24.04 LTS"]

    A --> B
    B --> C

    C --> D["Process and Service Management"]
    C --> E["Users, Groups and Permissions"]
    C --> F["Storage and Filesystem Management"]
    C --> G["Package and File Management"]
    C --> H["Logging and Log Analysis"]
    C --> I["Scheduled Task Administration"]

    D --> J["Structured Troubleshooting"]
    E --> J
    F --> J
    G --> J
    H --> J
    I --> J

    J --> K["Functional Verification"]
    K --> L["Technical Documentation"]
```

The architecture illustrates the relationship between the foundational system administration activities and the troubleshooting methodology developed throughout the homelab.

The administrative domains are interconnected.

For example:

- Service availability may depend on process state and valid configuration.
- Application functionality may depend on filesystem access.
- Scheduled tasks may depend on scheduler availability and destination permissions.
- Application logging may depend on available storage resources.
- Troubleshooting may require correlation between process state, service state, permissions, and historical log evidence.

These relationships support structured investigation of both individual faults and multiple contributing technical conditions.

---

## 3. Technical Documentation

This section contains six detailed technical documents.

| Document | Primary Focus |
|---|---|
| [Process & Service Management](process-and-service-management.md) | Processes, signals, shell jobs, systemd, and service verification |
| [Users, Groups & Permissions](users-groups-and-permissions.md) | Account administration, ownership, permissions, and group inheritance |
| [Storage & Filesystem Management](storage-and-filesystem-management.md) | Block devices, mounted filesystems, LVM, and storage interpretation |
| [Package & File Management](package-and-file-management.md) | APT, package verification, file operations, and configuration copies |
| [Logging & Log Analysis](logging-and-log-analysis.md) | System journals, file-based logs, filtering, and live log monitoring |
| [Scheduled Task Administration](scheduled-task-administration.md) | Cron configuration, automatic execution, output verification, and task cleanup |

The individual technical documents provide detailed commands, technical explanations, investigation workflows, documented results, and applicable verification boundaries.

This README summarizes the administrative competencies and relationships between the technical domains.

---

## 4. Process & Service Management

### 4.1 Process Identification

The foundational process management activities focused on identifying running processes and interpreting their operating state.

Relevant diagnostic commands include:

```bash
ps aux
pgrep -a <process>
top
```

The investigation reinforced:

- Process identifiers.
- Process ownership.
- Command-line identification.
- Process states.
- CPU utilization.
- Memory utilization.
- Identification of resource-consuming processes.

Processes were also inspected using CPU and memory sorting.

```bash
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head
```

These commands provide diagnostic snapshots rather than complete historical performance measurements.

### 4.2 Shell Job Control

The foundational lab used controlled sleep processes to demonstrate shell job management.

The practical activities included:

- Foreground execution.
- Job suspension.
- Background execution.
- Foreground restoration.
- Job interruption.
- Job-state verification.

| Operation | Purpose |
|---|---|
| `jobs` | Display jobs managed by the current shell |
| `jobs -l` | Display job information including process identifiers |
| `Ctrl+Z` | Normally suspend the foreground job |
| `bg %1` | Resume the specified job in the background |
| `fg %1` | Bring the specified job into the foreground |
| `Ctrl+C` | Normally interrupt the foreground process group |

The job identifier must correspond to the actual job being managed.

A shell job identifier is distinct from an operating-system process identifier.

### 4.3 Controlled Process Termination

The foundational lab demonstrated SIGTERM and SIGKILL using separate controlled processes.

| Signal | Number | Purpose |
|---|---|---|
| SIGTERM | 15 | Request process termination |
| SIGKILL | 9 | Force process termination |

Representative command templates:

```bash
kill <PID>
kill -9 <PID>
```

The process identifier must be confirmed before executing a termination command.

SIGTERM allows the process an opportunity to handle the termination request and perform appropriate cleanup.

SIGKILL does not allow normal application-level signal handling or cleanup.

Forced termination should be reserved for justified and authorized circumstances.

### Documented Termination Results

| Verification | SIGTERM Exercise | SIGKILL Exercise |
|---|---|---|
| Separate controlled process | Yes | Yes |
| Termination command executed | Yes | Yes |
| Reported shell response | `Terminated` | `Killed` |
| Subsequent process-search result retained | Yes | No |

The SIGKILL exercise was a separate demonstration.

It was not an escalation against the same process following an unsuccessful SIGTERM attempt.

A separate post-SIGKILL process-search result was not retained in the original documentation.

Successful signal delivery alone does not independently establish that the intended process has terminated.

### 4.4 Systemd Service Management

The foundational lab used the SSH service to demonstrate service administration.

Relevant commands include:

```bash
systemctl status ssh
systemctl is-active ssh
systemctl is-enabled ssh
pgrep -a sshd
```

The practical activities included:

- Service-state inspection.
- Process identification.
- Controlled service interruption.
- Service journal investigation.
- Service restoration.
- Service restart.
- Post-recovery verification.
- Startup configuration inspection.

The original documentation includes an initial SSH service process identifier of 832.

A subsequent restart exercise documented a process identifier change from 1479 to 1494.

These observations belong to different points in the practical activities.

They should not be combined into a single undocumented process transition.

### 4.5 Service Runtime State & Startup Configuration

| State | Interpretation |
|---|---|
| Loaded | The unit definition has been loaded |
| Active | The unit is active according to systemd |
| Inactive | The unit is not currently active |
| Failed | The unit entered a failed state |
| Enabled | Applicable unit-file enablement configuration exists |
| Disabled | Applicable unit-file enablement configuration is absent |

Runtime state and startup configuration represent distinct administrative conditions.

An enabled service is not guaranteed to start successfully.

A disabled service may still be started manually or activated through dependencies, sockets, timers, or other mechanisms.

An active unit does not necessarily maintain a continuously running process.

### 4.6 Service Verification

```mermaid
flowchart TD
    A["Inspect systemd unit state"]
    B["Inspect applicable process state"]
    C["Inspect applicable listener availability"]
    D["Review relevant service logs"]
    E["Retest affected functionality"]
    F["Verify persistence when required"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
```

The workflow represents distinct verification levels.

Not every service requires a network listener or a continuously running process.

Service activity does not independently establish successful application operation or remote authentication.

The controlled foundational SSH service outage and subsequent SSH connectivity investigation are documented as separate practical activities.

### Technical Documentation

[View Process & Service Management](process-and-service-management.md)

---

## 5. Users, Groups & Permissions

### 5.1 Local Account Administration

The foundational activities established practical experience with local Linux user and group administration.

Relevant commands include:

```bash
id
id junior1
getent group linuxsupport
```

The activities included:

- User identification.
- User and group creation.
- User identifier inspection.
- Group identifier inspection.
- Supplementary group membership.
- Execution-context verification.
- Shared-directory access testing.

### 5.2 Filesystem Ownership & Permissions

Linux filesystem access depends on the applicable execution identity, ownership, permissions, and additional access-control conditions.

Relevant inspection commands include:

```bash
ls -l
ls -ld /srv/linuxsupport
```

Traditional Linux permissions distinguish:

| Permission | Regular File | Directory |
|---|---|---|
| Read | Read file contents | List directory entries |
| Write | Modify file contents | Modify directory entries when other requirements are satisfied |
| Execute | Execute an applicable file | Traverse or search the directory |

Under ordinary traditional permission evaluation, the applicable owner, group, or other permission class is selected according to the execution identity and resource ownership.

The three permission classes are not simply combined.

Additional ACLs, privileges, filesystem attributes, mount options, and mandatory access-control policies may affect access decisions.

### 5.3 Foundational Shared-Directory Troubleshooting

The foundational permission exercise investigated write access for junior1 to:

```text
/srv/linuxsupport
```

The intended shared-access group was:

```text
linuxsupport
```

The investigation identified two contributing access conditions:

1. Incorrect directory group ownership.
2. Missing group write permission.

Correcting the directory group ownership alone did not restore the intended write operation.

The subsequent group-write correction restored the tested file-creation operation.

### Documented Permission Progression

| Stage | Directory Ownership | Numeric Mode | Observed Result |
|---|---|---|---|
| Initial configuration | `root:root` | `0755` | File creation failed |
| Group ownership correction | `root:linuxsupport` | `0755` | File creation still failed |
| Group write correction | `root:linuxsupport` | `0775` | File creation succeeded |
| Directory setgid configuration | `root:linuxsupport` | `2775` | Expected group inheritance observed |

The numeric modes summarize the documented permission states and changes.

Some numeric representations are derived from the documented permission progression rather than independently retained numeric command output for every stage.

### Permission Investigation Workflow

```mermaid
flowchart TD
    A["Permission denied"]
    B["Inspect execution identity and groups"]
    C["Inspect directory ownership"]
    D["Correct directory group ownership"]
    E["Retest file creation"]
    F["Write operation still fails"]
    G["Inspect applicable group permissions"]
    H["Add required group write permission"]
    I["Retest original operation"]
    J["File creation succeeds"]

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

The workflow illustrates the documented foundational two-stage permission investigation.

It demonstrates why correcting the first identified fault does not necessarily restore complete functionality.

### 5.4 Directory Setgid & Group Inheritance

The foundational lab subsequently investigated group inheritance for newly created files.

The directory setgid permission normally causes newly created filesystem objects to inherit the directory's group.

Representative command:

```bash
sudo chmod g+s /srv/linuxsupport
```

The resulting directory configuration was inspected using:

```bash
ls -ld /srv/linuxsupport
```

### Documented Group Inheritance Results

| Practice File | Documented Ownership |
|---|---|
| `test.txt` | `junior1:junior1` |
| `ticket2.txt` | `junior1:linuxsupport` |

The second file demonstrated the intended group inheritance following the directory setgid configuration.

Directory setgid does not independently grant group write permission.

New file permissions may also depend on the creating process, requested creation mode, umask, and applicable default ACLs.

### 5.5 Foundational vs. Independent Permission Exercises

| Attribute | Foundational Exercise | Independent Troubleshooting Exercises |
|---|---|---|
| Testing account | `junior1` | `junior1` |
| Relevant group | `linuxsupport` | `support` |
| Resource | `/srv/linuxsupport` | `/tmp/shared-team.txt` |
| Primary operation | Directory access and file creation | Existing file modification |
| Additional competency | Directory setgid and group inheritance | Targeted shared-file permission remediation |

These are separate practical environments.

The foundational shared-directory investigation must not be merged with the independent shared-file troubleshooting tickets.

### Technical Documentation

[View Users, Groups & Permissions](users-groups-and-permissions.md)

---

## 6. Storage & Filesystem Management

### 6.1 Foundational Storage Configuration

The Ubuntu Server installation established an LVM-based storage configuration.

The foundational storage activities focused on inspecting and interpreting the resulting storage architecture.

| Component | Identifier | Approximate Allocation |
|---|---|---|
| Virtual disk | `/dev/sda` | 30 GB |
| LVM physical volume partition | `/dev/sda3` | 28 GB |
| Volume group | `ubuntu-vg` | 28 GB |
| Logical volume | `ubuntu-lv` | 14 GB |
| Unallocated volume group capacity | `ubuntu-vg` | 14 GB |
| Mounted root filesystem | `/` | Inspected |

The capacity values preserve the approximate notation used in the original documentation.

They are not presented as exact byte measurements.

### 6.2 Storage Architecture

```mermaid
flowchart TD
    A["Virtual Disk /dev/sda - 30 GB"]
    B["Partition /dev/sda3 - Approx. 28 GB"]
    C["LVM Physical Volume"]
    D["Volume Group ubuntu-vg - Approx. 28 GB"]
    E["Logical Volume ubuntu-lv - Approx. 14 GB"]
    F["Mounted Root Filesystem /"]
    G["Unallocated VG Extents - Approx. 14 GB"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    D --> G
```

The diagram illustrates the relationship between the virtual disk, partition, physical volume, volume group, logical volume, and mounted filesystem.

### 6.3 Storage Inspection Commands

```bash
lsblk
df -h
sudo pvs
sudo vgs
sudo lvs
```

| Command | Primary Purpose |
|---|---|
| `lsblk` | Inspect block devices and their relationships |
| `df -h` | Inspect mounted filesystem capacity and utilization |
| `sudo pvs` | Inspect LVM physical volumes |
| `sudo vgs` | Inspect LVM volume groups and available extents |
| `sudo lvs` | Inspect LVM logical volumes |

These commands provide visibility into different storage layers.

### 6.4 Storage Capacity Interpretation

The following measurements must remain distinct:

- Virtual disk capacity.
- Physical volume capacity.
- Volume group capacity.
- Logical volume allocation.
- Unallocated volume group capacity.
- Mounted filesystem capacity.
- Available filesystem space.

The approximately 14 GB of unallocated volume group capacity does not represent an additional 14 GB of immediately available root filesystem space.

The foundational activities demonstrated storage inspection and interpretation rather than manual logical volume expansion.

### 6.5 Filesystem Capacity & Inode Troubleshooting

Subsequent guided and independent troubleshooting exercises expanded the foundational storage knowledge.

Relevant diagnostic commands include:

```bash
df -h <path>
df -i <path>
```

| Command | Investigation Focus |
|---|---|
| `df -h` | Filesystem block capacity and utilization |
| `df -i` | Filesystem inode availability and utilization |

Block exhaustion and inode exhaustion can occur independently or simultaneously.

On an inode-based filesystem, new file creation generally requires an available inode.

Appending to an existing regular file does not ordinarily require allocating another inode for that file.

Applications may nevertheless require additional inodes when creating temporary files, rotating logs, or replacing existing files.

A filesystem can therefore report available block capacity while new file creation fails because no free inodes remain.

### Practical Activity Distinctions

| Activity | Classification |
|---|---|
| Block device and LVM inspection | Foundational administration |
| Filesystem capacity exhaustion | Guided troubleshooting exercise |
| Inode exhaustion investigation | Guided and independent troubleshooting |
| Missing filesystem mount investigation | Guided troubleshooting exercise |
| INC-006 storage remediation | Independently completed troubleshooting ticket |

The foundational storage activities do not establish completed manual physical volume creation, volume group creation, logical volume creation, logical volume extension, or filesystem resizing.

### Technical Documentation

[View Storage & Filesystem Management](storage-and-filesystem-management.md)

---

## 7. Package & File Management

### 7.1 Linux Package Management

The foundational package-management exercise used the tree package to demonstrate the package lifecycle.

The practical activities included:

- Checking package installation state.
- Searching available packages.
- Inspecting package metadata.
- Installing a package.
- Verifying package installation.
- Verifying executable availability.
- Testing application functionality.
- Removing the package.
- Rechecking executable availability.
- Previewing automatic dependency cleanup.

### Documented Package Operations

```bash
dpkg -l tree
apt search '^tree$'
apt show tree
sudo apt install tree
dpkg -l tree
tree --version
tree /srv/linuxsupport
```

The exercise reinforced the distinction between package database state, executable availability, and functional operation.

### Package Verification Levels

| Verification Level | Documented Example |
|---|---|
| Package database inspection | `dpkg -l tree` |
| Executable availability | `tree --version` |
| Functional application operation | `tree /srv/linuxsupport` |

A package database entry does not independently establish that an application performs its intended function.

### 7.2 Package Removal & Dependency-Cleanup Preview

The foundational lab removed the tree package.

```bash
sudo apt remove tree
```

The original documentation reports that executable availability was checked following removal and that the executable was no longer available.

The exact post-removal verification command was not retained.

The exercise also included:

```bash
sudo apt autoremove --dry-run
```

This operation previews proposed package removals without performing actual dependency removal.

The retained documentation does not establish an exact dependency count or subsequent execution of the actual removal operation.

### Package Management Concepts

| Operation | Purpose |
|---|---|
| `apt install` | Install an approved package |
| `apt remove` | Remove a package while potentially retaining configuration |
| `apt purge` | Remove a package and applicable package-managed configuration |
| `apt autoremove` | Remove eligible automatically installed packages no longer required |
| `apt autoremove --dry-run` | Preview proposed automatic package removals |

Package purging and actual automatic dependency removal were studied concepts rather than independently established completed operations in the foundational exercise.

### 7.3 File & Directory Management

The foundational file-management activities used the practice workspace:

```text
/home/labadmin/support-lab/
```

The practical activities included:

- Directory creation.
- File creation.
- Working-directory navigation.
- File copying.
- File renaming.
- File movement.
- Directory copying.
- File removal.
- Empty-directory removal.
- Configuration-copy organization.

Relevant commands include:

```bash
pwd
cd
mkdir
touch
cp
mv
rm
rmdir
ls
```

### Representative Practice Workspace

```text
support-lab/
├── server.conf
├── notes.txt
├── configs/
│   └── server.conf.backup
└── logs/
    └── application.log
```

The structure illustrates the organization developed during the foundational file-management activities.

It is not presented as a complete final filesystem inventory.

Additional files, including cron-test.log, were created during subsequent practical activities.

### 7.4 Configuration Copies & Change Safety

The foundational exercises demonstrated copying and organizing configuration files.

Relevant concepts include:

- Preserving an original configuration before modification.
- Maintaining identifiable configuration copies.
- Verifying the intended source and destination.
- Applying targeted changes.
- Testing the resulting configuration.
- Restoring an appropriate copy when required.

A configuration copy does not independently establish backup integrity or successful restoration.

The original foundational file-management activities do not establish a complete backup-and-restore exercise or disaster-recovery implementation.

### Technical Documentation

[View Package & File Management](package-and-file-management.md)

---

## 8. Logging & Log Analysis

### 8.1 Linux Log Investigation

The foundational logging activities established practical experience with system journals and file-based application logs.

Relevant investigation techniques include:

- Identifying relevant log sources.
- Locating files.
- Inspecting log contents.
- Filtering matching entries.
- Inspecting recent messages.
- Monitoring newly appended entries.
- Correlating log timestamps with observed symptoms.

### File-Based Investigation Commands

| Command | Primary Purpose |
|---|---|
| `find` | Locate relevant filesystem objects |
| `grep` | Search matching text |
| `less` | Inspect file contents interactively |
| `cat` | Display file contents |
| `tail` | Inspect recent lines |
| `tail -f` | Monitor appended file content |

The practical activities reinforced the use of individual commands and command pipelines during investigation.

### 8.2 Systemd Journal Investigation

The foundational lab used journalctl to inspect service activity, historical messages, and relevant error conditions.

Representative commands include:

```bash
journalctl -u ssh
journalctl -u ssh -n 10
journalctl -p err -n 20
journalctl -b
journalctl -b -1
```

| Command | Investigation Focus |
|---|---|
| `journalctl -u ssh` | SSH unit journal entries |
| `journalctl -u ssh -n 10` | Recent SSH unit entries |
| `journalctl -p err -n 20` | Recent error-priority or more severe entries |
| `journalctl -b` | Current boot journal |
| `journalctl -b -1` | Previous retained boot journal |

Previous-boot investigation depends on available journal retention.

### 8.3 Historical vs. Current Failure Evidence

The presence of a historical error does not independently establish the cause of a current incident.

Relevant correlation factors include:

- Event timestamp.
- Affected service.
- Process identity.
- Event severity.
- Reported symptoms.
- Current component state.
- Supporting diagnostic evidence.

The foundational investigation included PAM, vmwgfx, and RETBleed-related messages.

These messages were not automatically classified as the cause of the investigated SSH condition.

The controlled SSH service shutdown also demonstrated the distinction between an orderly service termination and an observed service crash.

### 8.4 Live Application Log Monitoring

The foundational lab used two simultaneous SSH sessions to demonstrate live log monitoring.

The controlled application log was located at:

```text
/home/labadmin/support-lab/logs/application.log
```

From the practice workspace, the monitoring session executed:

```bash
tail -f logs/application.log
```

The second session appended a simulated application error:

```bash
echo "ERROR Web service health check failed" >> logs/application.log
```

The monitoring session displayed the newly appended message.

Monitoring was subsequently stopped using:

```text
Ctrl+C
```

### Live Logging Architecture

```mermaid
flowchart LR
    A["SSH Session 2"]
    B["Append simulated application error"]
    C["logs/application.log"]
    D["SSH Session 1"]
    E["Observe appended log entry"]

    A --> B
    B --> C
    C --> D
    D --> E
```

The appended message was intentionally generated for the controlled exercise.

It does not establish that an actual web-service health-check failure occurred.

The exercise demonstrated live log observation and event correlation rather than deployment of a continuous monitoring platform.

### 8.5 Logging Verification

| Verification Area | Documented Activity |
|---|---|
| Service journal investigation | Completed |
| Historical journal inspection | Completed |
| Error-priority filtering | Completed |
| File-based log inspection | Completed |
| Text filtering | Completed |
| Live log monitoring | Completed |
| Controlled application message generation | Completed |
| Observation of newly appended content | Completed |

### Technical Documentation

[View Logging & Log Analysis](logging-and-log-analysis.md)

---

## 9. Scheduled Task Administration

### 9.1 Cron Service Investigation

The foundational scheduled task activities used cron to demonstrate automated command execution.

Initial investigation included:

```bash
systemctl status cron
systemctl is-enabled cron
```

The original documentation reports that cron was active and enabled during the foundational exercise.

Service activity and enablement represent different administrative conditions.

Neither independently establishes successful execution of a particular scheduled workload.

### 9.2 User Crontab Administration

The foundational activities included inspecting and editing the user crontab.

```bash
crontab -l
crontab -e
```

A user crontab is associated with its corresponding user account.

System-wide scheduled task definitions may use different configuration locations and include an additional execution username.

### Cron Schedule Structure

```text
minute hour day-of-month month day-of-week command
```

| Field | General Range |
|---|---|
| Minute | 0-59 |
| Hour | 0-23 |
| Day of month | 1-31 |
| Month | 1-12 |
| Day of week | 0-7 |

In the documented cron implementation, both 0 and 7 represent Sunday.

### 9.3 Foundational Scheduled Task

The original foundational exercise configured the following scheduled task:

```cron
* * * * * date >> /home/labadmin/support-lab/cron-test.log
```

The task was configured to append a timestamp every minute.

The absolute output path identifies the intended destination independently of the current interactive working directory.

### Scheduled Task Execution Architecture

```mermaid
flowchart TD
    A["Active cron service"]
    B["User crontab"]
    C["Every-minute schedule"]
    D["Execute date command"]
    E["Append timestamp to cron-test.log"]
    F["Inspect generated output"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
```

Successful execution depends on the scheduler, task configuration, execution environment, required command, destination access, and available filesystem resources.

### 9.4 Scheduled Task Verification

The configured crontab was inspected after the test entry was added.

```bash
crontab -l
```

The resulting output was inspected using:

```bash
cat ~/support-lab/cron-test.log
```

The original documentation reports that multiple timestamps appeared without manually executing the date command.

This supports successful automatic execution of the foundational scheduled test workload.

Relevant scheduler activity was also investigated using:

```bash
journalctl -u cron --since "10 minutes ago"
```

Scheduler journal entries provide supporting execution evidence.

A scheduler invocation record alone does not independently establish successful completion of the invoked command.

### 9.5 Scheduled Task Cleanup

Following the foundational test, the scheduled entry was removed using:

```bash
crontab -e
```

The crontab was inspected again:

```bash
crontab -l
```

The existing output file remained available.

The recent output was inspected using:

```bash
tail -n 2 ~/support-lab/cron-test.log
```

The original documentation reports that no new timestamp appeared after waiting and checking again.

This establishes cessation of observed test output during the documented observation period.

It does not represent indefinite monitoring.

### 9.6 Scheduled Task Troubleshooting

Scheduled task failures may involve:

- Inactive scheduler service.
- Incorrect startup configuration.
- Incorrect crontab account.
- Invalid schedule syntax.
- Incorrect command or executable path.
- Different execution environment.
- Incorrect destination ownership.
- Insufficient filesystem permissions.
- Filesystem block exhaustion.
- Filesystem inode exhaustion.
- Application-specific failures.

```mermaid
flowchart TD
    A["Expected scheduled output missing"]
    B["Inspect scheduler state"]
    C["Inspect task configuration"]
    D["Inspect execution identity and command"]
    E["Inspect destination access"]
    F["Inspect filesystem resources"]
    G["Review relevant logs"]
    H["Apply justified correction"]
    I["Observe expected scheduled execution"]
    J{"Expected output generated?"}
    K["Verify applicable startup configuration"]
    L["Document observed outcome"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J -->|Yes| K
    J -->|No| G
    K --> L
```

The workflow is a supplementary troubleshooting model.

It does not establish that every step was executed during the foundational cron exercise.

### 9.7 Foundational vs. Independent Scheduled Task Verification

| Activity | Documented Verification |
|---|---|
| Foundational cron exercise | Automatically generated timestamps observed |
| INC-003 | Cron restored and enabled; automatic test timestamps reported |
| INC-005 | Cron restored and enabled; manual append verified |
| INC-006 | Cron restored; scheduled application output reported; enablement verified |

INC-005 does not independently establish automatic scheduled execution following remediation.

INC-006 does not establish that cron enablement required correction.

These verification distinctions are maintained in the individual troubleshooting tickets.

### Technical Documentation

[View Scheduled Task Administration](scheduled-task-administration.md)

---

## 10. Technologies & Tools

### Operating Systems and Administrative Technologies

| Technology | Purpose |
|---|---|
| Ubuntu Server 24.04 LTS | Linux administration environment |
| Oracle VirtualBox | Virtualized infrastructure |
| Windows PowerShell | Host-side administration and SSH client access |
| Bash | Linux shell operations |
| systemd | Service and unit administration |
| OpenSSH | Remote administration |
| LVM | Logical storage management |
| APT | Package management |
| dpkg | Package database inspection |
| systemd journal | System and service log investigation |
| cron | Scheduled task execution |

### Process & Service Management Commands

| Command | Primary Purpose |
|---|---|
| `ps` | Inspect process information |
| `pgrep` | Identify matching processes |
| `top` | Inspect system and process activity |
| `uptime` | Inspect uptime and load averages |
| `free` | Inspect memory and swap |
| `jobs` | Inspect shell-managed jobs |
| `bg` | Resume an appropriate job in the background |
| `fg` | Bring a job into the foreground |
| `kill` | Send a signal to a process |
| `systemctl` | Inspect and manage systemd units |
| `journalctl` | Inspect system journal entries |
| `ss` | Inspect socket information |

### User, Group & Permission Commands

| Command | Primary Purpose |
|---|---|
| `whoami` | Display the current effective username |
| `id` | Inspect user and group identity |
| `getent` | Query configured system account databases |
| `adduser` | Create and configure a local user |
| `groupadd` | Create a local group |
| `usermod` | Modify user account configuration |
| `su` | Change execution identity or start another user session |
| `ls -l` | Inspect file metadata and permissions |
| `ls -ld` | Inspect directory metadata and permissions |
| `chown` | Modify filesystem ownership |
| `chmod` | Modify filesystem permission bits |

### Storage Inspection Commands

| Command | Primary Purpose |
|---|---|
| `lsblk` | Inspect block devices |
| `df -h` | Inspect filesystem block capacity |
| `df -i` | Inspect filesystem inode availability |
| `pvs` | Inspect LVM physical volumes |
| `vgs` | Inspect LVM volume groups |
| `lvs` | Inspect LVM logical volumes |

Inode inspection is associated with subsequent guided and independent troubleshooting activities.

### Package & File Management Commands

| Command | Primary Purpose |
|---|---|
| `dpkg -l` | Inspect package database state |
| `apt search` | Search available packages |
| `apt show` | Inspect package metadata |
| `apt install` | Install approved packages |
| `apt remove` | Remove packages |
| `apt autoremove --dry-run` | Preview proposed dependency removals |
| `tree` | Display a directory hierarchy |
| `pwd` | Display the current working directory |
| `cd` | Change the working directory |
| `mkdir` | Create directories |
| `touch` | Update file timestamps or create files when applicable |
| `cp` | Copy files or directories |
| `mv` | Move or rename filesystem objects |
| `rm` | Remove filesystem objects |
| `rmdir` | Remove empty directories |

### Logging & Scheduled Task Commands

| Command | Primary Purpose |
|---|---|
| `find` | Locate filesystem objects |
| `grep` | Search matching text |
| `less` | Inspect text interactively |
| `cat` | Display file contents |
| `tail` | Inspect recent file content |
| `tail -f` | Monitor appended file content |
| `echo` | Produce text output |
| `date` | Display date and time information |
| `crontab -l` | Inspect the current user's crontab |
| `crontab -e` | Edit the current user's crontab |

These commands summarize the tools associated with the administrative activities and supporting troubleshooting documentation.

The individual technical documents distinguish documented command execution, reconstructed examples, and supplementary diagnostic recommendations.

### Supporting References

- [Linux Command Reference](../documentation/command-reference.md)
- [Troubleshooting Methodology](../documentation/troubleshooting-methodology.md)

---

## 11. Administration Verification

The foundational activities incorporated verification of administrative changes and affected functionality.

### Documented Verification Results

| Administrative Area | Documented Result |
|---|---|
| Process identification | Verified |
| Shell job control | Demonstrated |
| SIGTERM-based termination | Demonstrated and subsequently checked |
| SIGKILL-based termination | Demonstrated; separate post-termination process search not retained |
| SSH service interruption | Demonstrated |
| SSH service restoration | Verified through service and process inspection |
| Service restart | Verified through service and process information |
| Runtime state and enablement | Inspected |
| Local account administration | Completed |
| Group membership | Verified |
| Directory group ownership | Corrected |
| Intermediate permission retest | Documented failure |
| Group write permission | Corrected |
| Shared-directory file creation | Verified |
| Directory setgid | Configured |
| Group inheritance | Verified |
| Block device inspection | Completed |
| Filesystem capacity inspection | Completed |
| LVM allocation inspection | Completed |
| Package installation | Verified |
| Package functionality | Verified |
| Package removal | Completed |
| Executable availability following removal | Rechecked |
| Dependency-cleanup preview | Proposed removals reviewed without removing packages |
| File and directory management | Completed |
| Configuration-copy organization | Demonstrated |
| System journal investigation | Completed |
| Live application log monitoring | Demonstrated |
| Controlled application log entry | Observed |
| Foundational automatic cron execution | Verified through generated timestamps |
| Scheduled test entry removal | Completed |
| Post-removal output observation | No new timestamp observed during the documented period |

### Verification Methodology

```mermaid
flowchart TD
    A["Identify intended administrative outcome"]
    B["Inspect existing configuration and state"]
    C["Apply targeted administrative change"]
    D["Inspect resulting component state"]
    E["Retest affected operation"]
    F{"Expected result established?"}
    G["Investigate remaining condition"]
    H["Verify persistence when required"]
    I["Document findings and limitations"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F -->|No| G
    G --> B
    F -->|Yes| H
    H --> I
```

The methodology distinguishes:

- Command execution.
- Configuration state.
- Runtime component state.
- Functional operation.
- Persistence.
- Supporting evidence.

Successful command execution alone does not establish complete functional recovery.

### Verification Boundaries

The foundational activities do not independently establish:

- Successful remote authentication based solely on service activity.
- Successful service startup after reboot based solely on enablement.
- Successful scheduled execution based solely on scheduler activity.
- Successful restoration based solely on configuration-copy creation.
- Manual LVM expansion based solely on storage inspection.
- Actual dependency removal based solely on a dry-run operation.
- An actual application failure based on a simulated log entry.
- Continuous monitoring based on temporary live log observation.

---

## 12. Relationship to Independent Troubleshooting Tickets

The foundational system administration activities provide the technical knowledge applied throughout the six independently completed troubleshooting tickets.

The tickets represent separate controlled troubleshooting exercises rather than additional foundational activities.

### Independent Troubleshooting Ticket Mapping

| Ticket | Primary Technical Areas |
|---|---|
| INC-001 | Network configuration, routing, connectivity, and DNS |
| INC-002 | Execution identity, group membership, ownership, and permissions |
| INC-003 | Cron service state, startup configuration, and scheduled execution |
| INC-004 | SSH service and socket state, remote connectivity, and shared-file permissions |
| INC-005 | Cron service recovery, destination ownership, and write permissions |
| INC-006 | Directory ownership, inode exhaustion, cron recovery, and application logging |

### INC-001 — Network Connectivity Failure

The ticket applied foundational network configuration and troubleshooting knowledge.

The investigation reinforced:

- IPv4 configuration inspection.
- Default routing.
- Gateway reachability.
- External connectivity.
- DNS verification.

The documented investigation included a gateway retest following the relevant routing correction.

The ticket established restored connectivity through the documented functional tests.

### INC-002 — File Permission Failure

The ticket investigated a shared-file modification failure involving junior1 and:

```text
/tmp/shared-team.txt
```

The file was associated with the support group.

The investigation identified insufficient group write permission.

The targeted group-write correction restored the tested file modification operation as junior1.

This exercise is distinct from the foundational linuxsupport shared-directory exercise.

### INC-003 — Scheduled Task Failure

The ticket investigated inactive and disabled cron service conditions.

The documented remediation restored the service and established applicable startup enablement.

Automatically generated test timestamps were reported.

The retained crontab example contains a leading comment marker.

The exact installed active entry should not be inferred solely from that retained example.

### INC-004 — SSH and Shared File Failure

The ticket investigated two contributing technical conditions:

- Inactive SSH service and socket conditions.
- Insufficient shared-file group permissions.

The documented recovery established:

- Restored SSH service and socket activity.
- Applicable SSH listener availability.
- Successful remote SSH authentication as labadmin.
- Successful shared-file modification as junior1.

The SSH login and file modification tests used different accounts.

Successful SSH authentication as labadmin does not independently establish successful SSH authentication as junior1.

### INC-005 — Scheduled Task and Destination Permission Failure

The ticket investigated:

- Inactive cron service.
- Disabled cron startup configuration.
- Incorrect destination-file ownership.
- Insufficient write access for the intended operation.

Cron was restored and enabled.

The destination-file ownership and permissions were corrected.

A successful manual append was documented.

Automatic scheduled execution following remediation was not independently established.

### INC-006 — Scheduled Application Logging Failure

The ticket investigated three contributing technical conditions:

- Incorrect directory ownership.
- Filesystem inode exhaustion.
- Inactive cron service.

The affected resource was:

```text
/mnt/ticket006
```

The original ticket reports approximately 1% block utilization while inode utilization was 100% and no free inodes remained.

The documented remediation included correcting directory ownership, removing confirmed disposable lab files, recovering inode availability, and restoring cron service activity.

The original ticket reports:

- Restored directory access.
- Recovered inode availability.
- Restored cron service activity.
- Generated scheduled application output.
- New application log entries.
- Observed application log growth.
- Verified cron enablement.

A separate successful repetition of the original file-creation command was not retained.

The exact scheduled command, schedule, executing crontab account, and filesystem type were not established in the retained documentation.

The ticket does not establish that inode exhaustion independently prevented appending to an existing regular file or that cron enablement required correction.

### Independent Ticket Verification Summary

| Ticket | Principal Verification Boundary |
|---|---|
| INC-001 | Restored network connectivity through documented tests |
| INC-002 | Successful shared-file modification as junior1 |
| INC-003 | Cron recovery and reported automatic test timestamps |
| INC-004 | SSH login as labadmin and shared-file modification as junior1 |
| INC-005 | Cron recovery and successful manual append |
| INC-006 | Reported directory access restoration, inode recovery, cron recovery, application log growth, new entries, and verified enablement |

### Practical Activity Classifications

| Classification | Scope |
|---|---|
| Foundational troubleshooting incidents | Six incidents embedded within the original primary lab activities |
| Guided practice scenarios | Six scenarios comprising 21 individual troubleshooting exercises |
| Independent troubleshooting tickets | Six separately documented, independently completed troubleshooting tickets |

The six foundational incidents span the broader Homelab 1 environment.

They are not limited exclusively to system administration.

The guided scenarios and independently completed troubleshooting tickets remain distinct practical classifications.

### Related Documentation

- [Troubleshooting Portfolio](../04-troubleshooting/)
- [Guided Practice Scenarios](../04-troubleshooting/guided-practice/)
- [Independently Completed Troubleshooting Tickets](../04-troubleshooting/completed-incidents/)
- [Troubleshooting Methodology](../documentation/troubleshooting-methodology.md)

---

## 13. Confidentiality, Integrity & Availability

The system administration documentation incorporates security considerations relevant to controlled infrastructure administration.

### Confidentiality

Recommended administrative safeguards include:

- Protect administrative credentials.
- Protect private authentication material.
- Restrict access to sensitive configuration files.
- Avoid unnecessary disclosure of account and system information.
- Review log content before external publication.
- Preserve appropriate access restrictions on configuration copies.
- Avoid unnecessary permission expansion.

### Integrity

Recommended administrative safeguards include:

- Verify the intended execution identity.
- Confirm the target process, service, file, or directory.
- Preserve relevant configuration before significant changes.
- Apply targeted ownership and permission corrections.
- Avoid unnecessary privileged execution.
- Inspect package information before installation.
- Review proposed package removals.
- Verify configuration changes.
- Preserve relevant troubleshooting evidence.
- Document observed results accurately.

### Availability

Recommended administrative safeguards include:

- Consider the impact of process termination.
- Consider service dependencies before stopping or restarting services.
- Preserve appropriate remote access recovery options.
- Monitor relevant filesystem capacity and inode availability.
- Avoid indiscriminate file removal.
- Consider application dependencies and log-retention requirements.
- Verify scheduler availability.
- Retest affected functionality following remediation.
- Verify required configuration persistence.

### Security-Aware Administration

The foundational and independent activities reinforce the principle of applying the smallest justified and authorized administrative correction.

Examples include:

- Adding required group write permission rather than unrestricted access.
- Confirming the intended process before termination.
- Restoring an intended service without modifying unrelated services.
- Reviewing proposed package removals before actual cleanup.
- Removing confirmed disposable lab files during controlled storage remediation.
- Verifying the resulting system state and affected operation.

The security considerations in this section represent a combination of demonstrated administrative practices and recommended operational safeguards.

They do not establish that every safeguard was implemented or that comprehensive infrastructure hardening was completed.

---

## 14. Technical Skills Demonstrated

### Practical Administrative Competencies

| Technical Domain | Practical Competency |
|---|---|
| Linux administration | Command-line system administration |
| Process management | Process identification, state inspection, and controlled termination |
| Shell administration | Foreground and background job management |
| Service management | Systemd state inspection, controlled recovery, and restart verification |
| Account administration | Local user and group configuration |
| Access management | Execution identity, ownership, and permission investigation |
| Shared-directory administration | Group-based access and setgid inheritance |
| Storage and LVM inspection | Block device, filesystem, and logical storage inspection |
| Package management | Package installation, functional verification, and removal |
| File management | File creation, copying, movement, removal, and organization |
| Configuration management fundamentals | Configuration-copy creation and organization |
| Log analysis | System journal and file-based log investigation |
| Live log observation | Controlled application log monitoring |
| Scheduled task administration | Cron configuration, automatic execution, and cleanup verification |
| Structured troubleshooting | Fault isolation, targeted remediation, and functional retesting |
| Technical documentation | Documented commands, findings, results, and evidence limitations |

### Supporting Security Knowledge

The activities also reinforce:

- Least-privilege principles.
- Execution-context verification.
- Configuration change safety.
- Confidentiality, integrity, and availability considerations.
- Sensitive-data protection.
- Service availability considerations.
- Evidence preservation.
- Targeted and authorized remediation.

These competencies represent supporting security knowledge and security-aware administrative practices.

They do not establish implementation of a comprehensive production security-control framework.

### Professional Relevance

The practical activities reinforce foundational competencies relevant to:

- Network Operations Center technician roles.
- Technical support roles.
- Linux support roles.
- Application support roles.
- Linux web hosting support roles.
- IT infrastructure support roles.
- Junior Linux system administration roles.

The section demonstrates practical familiarity with Linux administrative tools, service investigation, permissions, storage inspection, package management, log analysis, and scheduled task troubleshooting.

These competencies were developed within a controlled homelab environment rather than through production infrastructure administration.

---

## 15. Documentation, Evidence & Section Status

### Primary Documentation Source

| Attribute | Details |
|---|---|
| Source | Lab-1 Primary Lab Document |
| Environment | Controlled Ubuntu Server homelab |
| Documentation scope | Foundational Linux system administration |
| Technical documents | 6 |
| Evidence type | Documented commands, reported observations, and verification results |

### Supporting Documentation Sources

The system administration documentation is additionally supported by:

- Lab-1 Linux Command Reference.
- Lab-1 Linux Concepts, Command Understanding & Extensions.
- Lab-1 Guided Practice Scenarios.
- (DailyReview)Lab-1 Troubleshooting-Scenarios-Portfolio-REVISED.
- (DailyReview)Lab-1 Linux Troubleshooting Quick reference & Decision Guide.

The Primary Lab Document establishes the foundational practical activities.

The supporting documents provide command explanations, conceptual knowledge, guided troubleshooting procedures, independent troubleshooting tickets, and diagnostic decision workflows.

### Evidence Classification

The technical documents distinguish:

- Documented command execution.
- Reported command output.
- Reported observations.
- Derived technical findings.
- Reconstructed command examples.
- Supplementary diagnostic recommendations.
- Expected results.
- Verification limitations.

Architecture diagrams and troubleshooting workflows are explanatory representations rather than original terminal captures.

The documentation does not claim the availability of a complete screenshot collection, original shell-history export, or raw terminal transcript.

### Scope & Limitations

The foundational system administration activities do not independently establish:

- Production Linux infrastructure administration.
- Enterprise identity management.
- Production incident ownership.
- Continuous infrastructure monitoring.
- Enterprise monitoring platform deployment.
- Comprehensive configuration-management automation.
- Manual LVM provisioning or expansion.
- Complete filesystem resizing procedures.
- Comprehensive backup and restoration testing.
- Formal disaster-recovery implementation.
- Comprehensive infrastructure hardening.
- Execution of every supplementary diagnostic command.
- Implementation of every recommended operational safeguard.

The guided and independent troubleshooting exercises provide additional practical experience beyond the foundational administrative activities.

Their execution and verification must be interpreted according to the corresponding documentation.

### Section Status

| Component | Status |
|---|---|
| Process identification | Completed |
| Process-state inspection | Completed |
| Shell job control | Completed |
| Controlled process termination | Completed |
| Systemd service administration | Completed |
| Service-state and enablement inspection | Completed |
| Local user and group administration | Completed |
| Shared-directory permission troubleshooting | Completed |
| Directory setgid and group inheritance | Verified |
| Storage and LVM inspection | Completed |
| Package installation and verification | Completed |
| Package removal | Completed |
| Dependency-cleanup preview | Completed |
| File and directory management | Completed |
| Configuration-copy organization | Completed |
| System journal investigation | Completed |
| Live application log monitoring | Completed |
| Foundational automatic scheduled task execution | Verified |
| Scheduled task cleanup | Completed |
| Technical documentation | Prepared |

The foundational Linux system administration activities establish the technical knowledge supporting subsequent remote administration, guided troubleshooting practice, and independently completed troubleshooting tickets.

**Classification: Foundational Linux System Administration & Troubleshooting.**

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
- [Troubleshooting Portfolio](../04-troubleshooting/)
- [Guided Practice Scenarios](../04-troubleshooting/guided-practice/)
- [Independently Completed Troubleshooting Tickets](../04-troubleshooting/completed-incidents/)
- [Linux Command Reference](../documentation/command-reference.md)
- [Troubleshooting Methodology](../documentation/troubleshooting-methodology.md)
