# INC-006 — Scheduled Application Logging Failure

## Incident Overview

| Incident Attribute | Details |
|---|---|
| Incident ID | INC-006 |
| Incident category | Multi-fault filesystem and service availability |
| Affected system | Ubuntu-Server01 |
| Reporting role | Administrator |
| Expected directory owner | `labadmin` |
| Affected directory | `/mnt/ticket006` |
| Affected log file | `/mnt/ticket006/application.log` |
| Affected service | Cron scheduler |
| Recorded completion date | September 2, 2026 |
| Incident classification | Independent Homelab Troubleshooting |
| Completion method | Independently completed |
| Identified fault 1 | Incorrect directory ownership |
| Identified fault 2 | Filesystem inode exhaustion |
| Identified fault 3 | Inactive cron service |
| Resolution | Ownership correction, inode recovery, and scheduler restoration |
| Final status | Resolved — scheduled logging restored |

## Reported Issue

An administrator reported that a scheduled application process on Ubuntu-Server01 was no longer generating expected log output in the following directory:

```text
/mnt/ticket006
```

The investigation also identified an inability to create additional files within the affected directory.

The objective was to independently identify the contributing technical faults, restore the intended directory access, recover the filesystem resources required for file creation, restore scheduled execution, and verify newly generated application log output.

The investigation also included verification of the scheduler's startup configuration.

This incident represents an independently completed practical troubleshooting ticket within a controlled Linux homelab environment.

The reported incident was simulated, while the investigation, diagnosis, corrective actions, and documented verification were performed independently on the lab system.

It is distinct from the guided practice exercises and does not represent an actual customer or production incident.

## Lab Environment

The following configuration provides the broader Homelab 1 environment and incident-specific technical context.

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 Pro |
| Guest operating system | Ubuntu Server 24.04 LTS |
| Virtualization platform | Oracle VirtualBox |
| Virtual machine | Ubuntu-Server01 |
| Guest hostname | `ubuntu-server01` |
| Service manager | systemd |
| Task scheduler | cron |
| Service unit | `cron.service` |
| Expected directory owner | `labadmin` |
| Affected directory | `/mnt/ticket006` |
| File creation test | `/mnt/ticket006/test.txt` |
| Application output | `/mnt/ticket006/application.log` |
| Disposable file pattern | `/mnt/ticket006/log-*` |
| Reported filesystem capacity | Approximately 16 MiB |
| Initial filesystem capacity utilization | Approximately 1% |
| Initial inode utilization | 100% |
| Initial free inode count | 0 |

The filesystem measurements represent approximate values reported in the written incident record.

The exact filesystem type, underlying block device, mount configuration, and total inode count are not established.

The expected directory owner should not be interpreted as confirmation of the scheduled application's exact execution account.

The application log represents a scheduled logging workload within the controlled homelab rather than a production application logging implementation.

## Technologies & Tools

| Technology or Tool | Application |
|---|---|
| Ubuntu Server | Affected Linux system |
| Linux discretionary access control | Directory access evaluation |
| Linux filesystem inodes | Filesystem object allocation |
| systemd | Service management |
| cron | Scheduled command execution |
| `ls -ld` | Directory metadata inspection |
| `chown` | Directory ownership correction |
| `touch` | File creation testing |
| `df -h` | Filesystem capacity inspection |
| `df -i` | Filesystem inode inspection |
| `rm` | Authorized disposable-file removal |
| `crontab` | Scheduled task inspection |
| `systemctl` | Service state and enablement verification |
| `pgrep` | Process inspection |
| `journalctl` | Service journal analysis |
| `ls -l` | File metadata and size inspection |
| `cat` | Application log content inspection |
| `sudo` | Authorized elevated administrative operations |

## Observed Symptoms

The written incident record describes the following conditions:

- Expected scheduled application output was absent.
- The affected directory had incorrect ownership for its intended access requirements.
- A file creation test returned `No space left on device`.
- Filesystem capacity inspection showed substantial available storage.
- Filesystem inode utilization was 100%.
- No free inodes remained available.
- Scheduled output remained unavailable following filesystem resource recovery.
- The cron service was inactive.
- No matching cron process was found.
- Available service journal entries showed previous scheduler activity followed by service termination.

These findings established that the incident involved multiple technical faults.

Correcting one abnormal condition was insufficient to establish recovery of the complete logging workflow.

## Application Logging Architecture

A scheduled logging workflow depends on several technical components operating together.

Relevant dependencies include:

- An operational task scheduler.
- An installed and eligible scheduled command.
- An appropriate execution account.
- Sufficient access to the output destination.
- Available filesystem resources required by the operation.
- Successful execution of the scheduled workload.
- Successful generation and writing of expected output.

### Conceptual Logging Architecture

```mermaid
flowchart TD
    A["systemd"]
    B["Operational Cron Service"]
    C["Installed and Eligible Scheduled Task"]
    D["Execution Account and Workload"]
    E["Logging Mechanism"]
    F["Required Destination Access"]
    G["Required Filesystem Resources"]
    H{"Required Logging Conditions Satisfied?"}
    I["Expected Application Log Output"]
    J["Verify Newly Generated Entries"]
    K["Investigate Unsatisfied Dependencies"]

    A --> B
    B --> D
    C --> D
    D --> E
    E --> H
    F --> H
    G --> H
    H -->|Yes| I
    I --> J
    H -->|No| K
```

The diagram represents conceptual dependencies rather than the exact order of system calls, process creation, or file-opening operations.

If a scheduled command uses shell output redirection, the shell may need to open or create the output destination before executing the associated command.

If the application manages its own logging, the destination may instead be opened during application execution.

The precise scheduled command and logging implementation are not reproduced in the retained incident record.

Inode availability is particularly relevant when an operation requires creation of a new filesystem object.

Appending to an existing file does not normally require allocating a new inode for that file, although other filesystem resources may still be required.

## Troubleshooting Methodology

The investigation followed a structured multi-component troubleshooting methodology:

1. Identify the affected logging workflow and destination.
2. Inspect the affected directory's ownership and access configuration.
3. Correct the identified ownership fault.
4. Retest the affected filesystem operation.
5. Capture the reported file creation error.
6. Inspect available filesystem capacity.
7. Inspect inode availability.
8. Identify the exhausted filesystem resource.
9. Remove the identified disposable files.
10. Verify recovery of available inodes.
11. Continue investigating the remaining scheduled output failure.
12. Inspect installed scheduling configuration.
13. Inspect cron service and process state.
14. Review available service journal entries.
15. Restore the scheduler.
16. Verify the resulting service and process state.
17. Inspect newly generated application log output.
18. Verify the scheduler's enablement configuration.

Directory access, filesystem resource availability, and scheduler operation were evaluated as separate technical dependencies.

The investigation continued when the original scheduled logging symptom remained unresolved after earlier corrective actions.

The documented methodology emphasizes retesting after remediation.

However, the retained incident record does not reproduce a separately successful repetition of the original `touch` command following inode recovery.

## Investigation & Evidence

### Step 1 — Inspect Directory Ownership and Access

The affected directory was inspected using:

```bash
ls -ld /mnt/ticket006
```

The reported finding established that the directory was owned by `root`, which was inconsistent with the intended access requirements for `labadmin`.

The complete original directory metadata is not reproduced.

#### Command Breakdown

| Component | Purpose |
|---|---|
| `ls` | List filesystem information |
| `-l` | Display long-format metadata |
| `-d` | Display information about the directory itself |
| `/mnt/ticket006` | Identify the affected directory |

Without the `-d` option, listing a directory normally displays its contents rather than the directory's own metadata.

Inspecting the directory itself was necessary to evaluate its ownership and access configuration.

#### Directory Access Interpretation

Directory ownership influences which traditional permission class applies to a process.

However, ownership alone does not establish whether a process can access or modify a directory.

Relevant access considerations include:

- Directory owner and group.
- Owner, group, and other permission bits.
- Active process credentials.
- Supplementary group membership.
- Directory traversal permissions.
- Extended access control lists, when present.
- Filesystem and mount restrictions.
- Additional applicable security mechanisms.

Traditional directory permissions have different meanings from ordinary file permissions.

| Directory Permission | General Function |
|---|---|
| Read (`r`) | List directory entry names |
| Write (`w`) | Modify directory entries, subject to other access requirements |
| Execute (`x`) | Traverse the directory and perform pathname lookup |

Creating a new file normally requires write and execute permissions on its parent directory, together with sufficient traversal access through preceding path components.

Directory read permission is not ordinarily required solely to create a file with a known filename.

The incident record identifies incorrect directory ownership as the first technical fault.

The original numeric permission mode, group ownership, and ACL configuration are not reproduced.

No specific initial `Permission denied` terminal message is reconstructed.

### Root Cause #1 — Incorrect Directory Ownership

The affected directory was owned by `root` rather than its intended owner, `labadmin`.

The written incident record identifies this ownership configuration as preventing the intended directory access.

The investigation therefore addressed the identified ownership fault before continuing with filesystem resource diagnostics.

The underlying event that produced the incorrect ownership configuration was not established.

### Resolution #1 — Restore Intended Directory Ownership

The directory ownership was corrected using:

```bash
sudo chown labadmin /mnt/ticket006
```

#### Command Breakdown

| Component | Purpose |
|---|---|
| `sudo` | Request execution with authorized elevated privileges |
| `chown` | Change filesystem object ownership |
| `labadmin` | Specify the intended owner |
| `/mnt/ticket006` | Identify the affected directory |

The command specifies a new owner without requesting a group ownership change.

The directory's existing group ownership is therefore left unchanged by the documented operation.

No recursive option was used.

The command targeted the specified directory rather than recursively changing the ownership of its contents.

No separate `chmod` operation was documented.

Changing ownership does not independently guarantee that the resulting access configuration satisfies every application requirement.

Ownership changes may also affect special permission bits or security metadata, depending on the object type, filesystem, and applicable security mechanisms.

The exact resulting permission mode is not reproduced.

#### Corrective Action Rationale

The identified fault concerned ownership of the affected directory.

A targeted ownership correction addressed that condition without introducing unnecessary recursive changes or broad permission grants.

The incident record confirms that the intended ownership was restored and verified.

The exact post-change verification command and complete terminal output are not reproduced.

#### Operational Considerations

A privileged ownership change should be applied only to the intended authorized filesystem object.

GNU `chown` normally dereferences a symbolic link supplied as an operand unless an applicable option changes that behavior.

Unexpected symbolic links or path changes can therefore affect the actual object modified.

Path inspection can assist with identifying these conditions but does not eliminate race-condition risks.

Elevated execution through `sudo` also does not guarantee unrestricted access when filesystem restrictions or additional security controls apply.

These considerations provide supplementary operational guidance rather than additional procedures claimed as completed during INC-006.

### Step 2 — Retest File Creation

The following command was used to test file creation:

```bash
touch /mnt/ticket006/test.txt
```

The reported error was:

```text
No space left on device
```

The `touch` command normally updates file timestamps.

If the specified file does not exist, it normally attempts to create an empty file unless an option such as `-c` prevents creation.

Updating an existing file does not ordinarily require allocating a new inode for that file.

The incident record describes this operation as a file creation test.

The exact prior existence state of `test.txt` is not independently established by retained terminal evidence.

#### Error Interpretation

The message `No space left on device` commonly corresponds to the Linux `ENOSPC` error.

Depending on the filesystem and operation, possible explanations include:

- Exhausted available data blocks.
- Exhausted filesystem inodes.
- Filesystem metadata allocation limitations.
- Other filesystem-specific allocation failures.

Quota-related failures may instead produce errors such as `Disk quota exceeded`.

The error alone does not establish which filesystem resource is exhausted.

Additional filesystem inspection was therefore required.

### Step 3 — Inspect Filesystem Capacity

Filesystem capacity was inspected using:

```bash
df -h /mnt/ticket006
```

The reported results were approximately:

| Capacity Attribute | Reported Value |
|---|---:|
| Filesystem size | 16 MiB |
| Used capacity | 24 KiB |
| Available capacity | 15 MiB |
| Capacity utilization | 1% |

These values represent approximate human-readable measurements from the written incident record.

They are not a complete verbatim terminal capture.

#### Command Interpretation

| Component | Purpose |
|---|---|
| `df` | Report filesystem space usage |
| `-h` | Display human-readable capacity values |
| `/mnt/ticket006` | Identify the filesystem associated with the path |

The command reports usage for the filesystem containing the specified path.

It does not report only the storage consumed by the directory itself.

Filesystem capacity should also be distinguished from the total capacity of the underlying physical or virtual disk.

GNU `df -h` normally uses powers of 1024 for its human-readable units.

Displayed values may be rounded.

Available capacity may exclude blocks reserved for privileged or filesystem-specific purposes.

Consequently, displayed available capacity does not necessarily equal displayed total capacity minus displayed used capacity.

The reported utilization percentage should not be recalculated as an exact value using only the rounded measurements.

#### Capacity Finding

The filesystem reported substantial available data-block capacity.

The approximately 1% utilization finding did not support ordinary data-block exhaustion as the immediate explanation for the failed file creation operation.

The investigation therefore continued toward inode availability.

### Step 4 — Inspect Filesystem Inode Availability

Filesystem inode utilization was inspected using:

```bash
df -i /mnt/ticket006
```

The reported results included:

| Inode Attribute | Reported Value |
|---|---:|
| Free inodes (`IFree`) | 0 |
| Inode utilization (`IUse%`) | 100% |

The exact total inode count and used inode count are not reproduced.

#### Command Interpretation

| Component | Purpose |
|---|---|
| `df` | Report filesystem resource usage |
| `-i` | Display inode information instead of block capacity |
| `/mnt/ticket006` | Identify the filesystem associated with the path |

The command reports inode information for the associated filesystem rather than exclusively for the specified directory.

Inode reporting and allocation behavior depend on the filesystem implementation.

#### Inode Interpretation

An inode is a filesystem data structure associated with a filesystem object.

Depending on the filesystem implementation, inode-related information may include:

- File type.
- Ownership identifiers.
- Permission information.
- File size.
- Timestamps.
- Link count.
- References to data storage or related filesystem metadata.

A filename is generally associated with an inode through a directory entry rather than being stored as the ordinary filename within the inode itself.

Multiple hard links can reference the same inode.

A newly created regular file normally requires an inode even if the file contains no application data.

Consequently, excessive accumulation of small or empty files can exhaust available inodes while consuming relatively little data-block capacity.

Not every filesystem uses a fixed inode allocation model.

Some filesystems allocate inode-related structures dynamically, while others have inode availability substantially determined during filesystem creation.

The exact filesystem implementation used in this incident is not established.

### Filesystem Capacity vs. Inode Availability

| Resource | Data-Block Capacity | Inode Availability |
|---|---|---|
| Primary inspection | `df -h` | `df -i` |
| General purpose | Storage allocation | Filesystem object representation |
| Initial reported utilization | Approximately 1% | 100% |
| Initial available resource | Approximately 15 MiB | 0 free inodes |
| Relevant finding | Substantial capacity remained | Inode resource exhausted |

Available data-block capacity does not guarantee the ability to create additional filesystem objects.

An existing file may remain writable during inode exhaustion if the operation does not require a new inode and other necessary resources remain available.

For example, appending to an existing log file does not normally require allocating a new inode for that file.

However, the append operation may still require additional data blocks or other filesystem metadata resources.

Creating a new log file, generating temporary output, or performing certain log rotation operations may require additional filesystem objects.

The scheduled application's exact inode allocation requirements are not established.

### Root Cause #2 — Filesystem Inode Exhaustion

The filesystem reported 100% inode utilization and zero free inodes.

The following correlated findings established inode exhaustion as the immediate file creation fault:

- The file creation test returned `No space left on device`.
- Substantial ordinary filesystem capacity remained available.
- Inode utilization was 100%.
- No free inodes remained.

The written incident record identifies excessive disposable files as the resource consumption addressed during remediation.

The exact number of files, their creation history, and the underlying process responsible for generating them are not established.

The investigation established inode exhaustion as the cause of the file creation failure.

It did not establish that inode exhaustion independently prevented appending to an already existing application log.

### Resolution #2 — Recover Available Inodes

The identified disposable files were removed using:

```bash
sudo rm -f /mnt/ticket006/log-*
```

#### Command Breakdown

| Component | Purpose |
|---|---|
| `sudo` | Request execution with authorized elevated privileges |
| `rm` | Remove specified filesystem entries |
| `-f` | Ignore nonexistent operands and suppress confirmation prompts |
| `/mnt/ticket006/log-*` | Specify the disposable file naming pattern |

The `-f` option does not suppress every possible removal error.

The command did not include a recursive removal option.

It therefore did not request recursive deletion of the affected directory or its subdirectories.

The filename `application.log` does not match the documented `log-*` pattern.

#### Wildcard Expansion

The wildcard is normally expanded by the invoking shell before `sudo` executes `rm`.

Elevated privileges granted to `rm` do not retroactively grant additional privileges to the shell performing wildcard expansion.

Expansion depends on:

- The invoking shell.
- Its wildcard configuration.
- Access to the affected directory.
- The entries matching the specified pattern.

Shell behavior when no paths match can also vary.

The `log-*` pattern can match entries other than ordinary regular files, including symbolic links and directory names.

Without a recursive option, `rm` does not ordinarily remove directories matched by the pattern.

Nevertheless, the complete matching scope must be evaluated before executing a privileged removal operation.

#### File Removal and Inode Recovery

Removing a file's directory entry generally reduces the associated inode's hard-link count.

The inode and associated resources become eligible for reclamation when:

- No remaining hard links reference the inode.
- No open references continue to require the object.
- The filesystem completes the applicable resource reclamation.

Removing a filename does not necessarily release the associated inode immediately.

It also does not establish immediate physical destruction or secure erasure of the underlying data.

The reported post-removal inode utilization confirmed that filesystem resources were recovered during this incident.

#### Operational Safety Considerations

The documented removal command was used for identified disposable files within the controlled homelab.

It should not be treated as a general-purpose production log cleanup command.

Before performing a comparable operation in an operational environment, an administrator should:

- Establish explicit authorization for the removal.
- Confirm the intended directory and associated filesystem.
- Preview the complete matching scope.
- Inspect the relevant file types and ownership.
- Preserve required application logs and security evidence.
- Evaluate retention and compliance requirements.
- Determine whether affected files remain in use.
- Consider the impact on dependent services.
- Establish applicable recovery options.
- Verify the expected resource recovery.

A preview restricted to regular files may not represent every entry matched by a shell wildcard.

The exact removal scope should therefore be established independently.

These safeguards are supplementary recommendations.

The incident record does not establish that each safeguard was individually executed before the lab cleanup.

No production log deletion or unauthorized file removal is claimed.

### Step 5 — Verify Inode Recovery

The inode utilization was inspected again using:

```bash
df -i /mnt/ticket006
```

The reported post-resolution inode utilization was approximately:

```text
IUse%: 5%
```

This represents the relevant summarized finding rather than complete terminal output.

#### Before & After Inode Comparison

| Verification Area | Before Cleanup | After Cleanup |
|---|---|---|
| Inode utilization | 100% | Approximately 5% |
| Free inode availability | None | Restored |
| Disposable excessive files | Present | Matching disposable files removed |
| Original file creation test | Failed | Separate successful retest not retained |

The reduction in inode utilization established recovery of the previously exhausted filesystem resource.

The exact number of reclaimed inodes cannot be determined from the retained percentage values alone.

Restored inode availability does not independently establish that every file creation operation will succeed.

Other access, filesystem, and application restrictions may still apply.

A separately documented successful repetition of the original `touch` command is not available in the retained incident record.

The verified outcome of this corrective action was recovery of available inode resources.

### Step 6 — Continue Investigating Missing Scheduled Output

Restoring inode availability addressed the identified filesystem resource exhaustion.

However, the expected scheduled application output remained absent.

The investigation therefore continued beyond directory ownership and filesystem remediation.

This prevented premature incident closure after the first two technical faults were corrected.

### Step 7 — Inspect Scheduled Task Configuration

The installed user crontab was inspected using:

```bash
crontab -l
```

This command displays the installed crontab associated with the invoking user when one exists.

If no crontab is installed, the command may return a diagnostic message and a nonzero exit status.

The command does not enumerate every system-wide scheduling mechanism or every user's scheduled tasks.

The exact installed scheduling expression, scheduled command, execution account, and crontab output are not reproduced.

The incident record establishes that scheduling configuration was inspected.

It does not establish a specific scheduling expression error or incorrect crontab entry.

No crontab modification was documented during INC-006.

### Step 8 — Inspect Cron Service State

The scheduler's current service state was inspected using:

```bash
systemctl is-active cron
```

The reported result was:

```text
inactive
```

This established that systemd did not report the cron service as active.

Detailed service information was also inspected using:

```bash
systemctl status cron
```

The complete original service status output is not reproduced.

These commands supported the finding that the expected scheduler service was unavailable.

An inactive service is not necessarily a failed or crashed service.

Additional process and journal evidence was used to interpret the condition.

### Step 9 — Inspect Cron Process State

The scheduler's process state was inspected using:

```bash
pgrep -a cron
```

The reported result contained no matching cron process output.

By default, `pgrep` matches process names against the supplied regular-expression pattern.

The original pattern is not restricted to an exact process-name match.

The `-a` option displays process identifiers and full command lines for matching processes.

It does not change the matching behavior to full command-line matching.

The absence of matching output supported the inactive service-state finding.

The result was interpreted alongside the systemd service state rather than treated as comprehensive proof that no other scheduling mechanism existed.

### Step 10 — Review Cron Service Journal Entries

Available journal entries for the current boot were inspected using:

```bash
journalctl -u cron -b
```

The reported journal findings showed previous cron activity followed by service termination.

The complete journal entries, timestamps, and initiating event are not reproduced.

#### Command Breakdown

| Component | Purpose |
|---|---|
| `journalctl` | Query available systemd journal entries |
| `-u cron` | Filter entries associated with the cron service |
| `-b` | Restrict results to the current boot |

Journal availability depends on logging configuration, access permissions, and retention.

Available entries may not represent a complete history of every relevant event.

The reported journal history supported the service and process findings.

However, it did not establish:

- Who initiated the service stop.
- Why the service stopped.
- Whether the stop was intentional.
- Whether the service was previously disabled.
- Whether inode exhaustion contributed to service termination.
- Whether another event preceded the termination.

The three identified faults should not be assumed to share a common initiating event without supporting evidence.

### Root Cause #3 — Inactive Cron Service

The cron service was inactive, and no matching cron process was found.

The expected scheduler was therefore unavailable to launch eligible scheduled commands through its normal scheduling mechanism.

This explained the remaining scheduled execution failure after the filesystem resource fault was addressed.

The underlying reason the scheduler stopped was not established.

### Resolution #3 — Restore the Cron Scheduler

The scheduler was started using:

```bash
sudo systemctl start cron
```

The command requested immediate activation of the cron service through systemd.

Starting the service addressed the identified scheduler availability fault.

It did not independently modify the service's enablement configuration.

No `systemctl enable cron` command was documented during this incident.

Successful service activation and application recovery required subsequent verification.

### Step 11 — Verify Restored Service and Process State

The service was inspected again using:

```bash
systemctl is-active cron
```

The reported result was:

```text
active
```

The process state was also inspected again using:

```bash
pgrep -a cron
```

A running cron process was reported following service restoration.

The exact process identifier and complete command-line output are not reproduced.

These results supported successful scheduler restoration.

However, an active service and running scheduler process do not independently establish successful execution of an individual application workload.

The original affected logging functionality therefore required separate verification.

## Investigation Summary & Root Causes

| Diagnostic Area | Reported Finding | Interpretation |
|---|---|---|
| Directory ownership | Owned by `root` | Intended access configuration affected |
| File creation | Failed | Additional filesystem investigation required |
| Reported error | `No space left on device` | Filesystem resource allocation failure |
| Data-block utilization | Approximately 1% | Substantial capacity remained |
| Free inodes | 0 | No available inode resources |
| Inode utilization | 100% | Filesystem inode exhaustion |
| Scheduled output after cleanup | Still absent | Additional fault remained |
| Cron service | Inactive | Expected scheduler unavailable |
| Cron process | No matching output | Supports scheduler unavailability |
| Cron journal | Previous activity followed by service stop | Supports service-state finding |

### Confirmed Immediate Technical Faults

The investigation identified three separate technical faults:

1. Incorrect directory ownership affected the intended access configuration.
2. Filesystem inode exhaustion prevented creation of additional files.
3. An inactive cron service prevented normal scheduled execution through the expected scheduler.

The incident established these immediate technical faults through correlated diagnostic findings.

### Underlying Causes

The investigation did not determine:

- Why the directory ownership became incorrect.
- Which process originally generated the excessive disposable files.
- Why the cron service stopped.
- Whether the three faults originated from a common initiating event.

The immediate technical faults are therefore documented separately from their undetermined underlying causes.

## Multi-Fault Troubleshooting Architecture

The following diagram illustrates the separate technical faults, corresponding corrective actions, and combined workflow verification.

```mermaid
flowchart TD
    A["Scheduled Application Logging Failure"]

    subgraph ACCESS["Directory Access"]
        B["Incorrect Directory Ownership"]
        C["Restore Intended Owner"]
        D["Ownership Correction Verified"]

        B --> C
        C --> D
    end

    subgraph STORAGE["Filesystem Resources"]
        E["File Creation Failure"]
        F["Substantial Data Capacity Available"]
        G["100% Inode Utilization"]
        H["Remove Authorized Disposable Files"]
        I["Inode Availability Restored"]

        E --> F
        F --> G
        G --> H
        H --> I
    end

    subgraph SCHEDULER["Scheduled Execution"]
        J["Cron Inactive"]
        K["No Matching Cron Process"]
        L["Start Cron Service"]
        M["Service and Process Restored"]

        J --> K
        K --> L
        L --> M
    end

    A --> B
    A --> E
    A --> J

    D --> N["Evaluate All Relevant Recovery Conditions Together"]
    I --> N
    M --> N

    N --> O{"New Expected Scheduled Output Verified?"}
    O -->|No| P["Investigate Remaining Workload Dependencies"]
    O -->|Yes| Q["Verify Required Service Enablement"]
    Q --> R{"Required Enablement Present?"}
    R -->|No| S["Investigate Startup Configuration"]
    R -->|Yes| T["Document Verified Recovery and Evidence Limits"]

    I -.-> U["Recommended Separate File Creation Retest"]
```

The diagram represents conceptual relationships rather than a captured execution trace.

The recovery conditions are evaluated together before incident closure.

The dashed branch identifies a recommended separate file creation retest whose successful result is not retained in the original incident record.

The diagram does not establish that each identified fault independently prevented appending to an existing application log.

Inode exhaustion was established as the cause of the file creation failure, while scheduler unavailability explained the remaining scheduled execution failure.

## Corrective Action Summary

| Identified Fault | Documented Corrective Action | Intended Result |
|---|---|---|
| Incorrect directory ownership | `sudo chown labadmin /mnt/ticket006` | Restore intended directory ownership |
| Inode exhaustion | `sudo rm -f /mnt/ticket006/log-*` | Recover inode resources |
| Inactive cron service | `sudo systemctl start cron` | Restore scheduler availability |

The corrective actions targeted the identified technical conditions.

The documented resolution did not include:

- Recursive ownership modification.
- Broad permission changes.
- Filesystem reformatting.
- Virtual disk or logical volume expansion.
- Cron package reinstallation.
- Crontab modification.
- Cron enablement modification.
- Restarting unrelated services.

The investigation focused on correcting the affected components rather than rebuilding the environment.

## Final Functional Verification

### Step 1 — Inspect Application Log Metadata

The affected directory's contents were inspected using:

```bash
ls -l /mnt/ticket006
```

The incident record describes the following findings:

- `application.log` was present.
- The application log was increasing in size.

The complete directory listing, exact file sizes, ownership information, and observation timestamps are not reproduced.

Increasing file size supported the finding that additional data was being written.

File growth alone does not identify the process responsible for the modification.

The finding was interpreted together with the restored scheduler state and reported application log contents.

### Step 2 — Inspect Newly Generated Application Output

The application log was inspected using:

```bash
cat /mnt/ticket006/application.log
```

The incident record confirms that new application log entries appeared following restoration of the affected workflow.

The `cat` command displayed the file contents.

It did not generate the scheduled application output or continuously monitor the file.

The exact log entries, timestamps, scheduling expression, and observation duration are not reproduced.

The written incident record describes newly generated scheduled application output rather than only a manually appended verification marker.

This supports functional recovery of the tested scheduled logging workflow.

Independent process-level attribution of every log entry is not retained.

Successful log generation also does not establish comprehensive application health or successful completion of every application operation.

### Step 3 — Verify Cron Startup Configuration

The service's enablement state was inspected using:

```bash
systemctl is-enabled cron
```

The reported result was:

```text
enabled
```

This established the service's reported unit-file enablement state at the time of verification.

Service activity and service enablement are separate conditions.

| Service Attribute | Final Reported State |
|---|---|
| Current service activity | Active |
| Scheduler process | Present |
| Unit-file enablement | Enabled |

The enabled state indicates that the service has applicable configured activation relationships.

It does not guarantee that the service will successfully start during every future boot.

Startup may still be affected by configuration errors, dependency failures, conditions, or other operational restrictions.

The initial enablement state was not reproduced.

The incident does not establish that cron was initially disabled.

No enablement modification was documented.

The final enabled state was verified rather than presented as an additional corrective action.

No post-reboot service verification was documented.

### Before & After Comparison

| Verification Area | Before Resolution | After Resolution |
|---|---|---|
| Directory ownership | `root` | Corrected to `labadmin` |
| Intended directory access | Affected | Reported restored |
| Data-block utilization | Approximately 1% | Separate final value not retained |
| Inode utilization | 100% | Approximately 5% |
| Free inodes | 0 | Restored |
| Original file creation test | Failed | Separate successful retest not retained |
| Cron service | Inactive | Active |
| Cron process | No matching output | Running process reported |
| Cron enablement | Not established | Enabled |
| Application log output | Missing | New entries reported |
| Application log growth | Not functioning as expected | Increasing size reported |
| Scheduled logging workflow | Unavailable | Reported restored |

### Verification Boundaries

The final verification supports recovery of the tested scheduled logging workflow.

It does not independently establish:

- Successful repetition of the original file creation test.
- Successful execution of every installed scheduled task.
- The application's exact execution account.
- Comprehensive filesystem health.
- Comprehensive application health.
- Successful post-reboot scheduler operation.
- Long-term logging reliability.
- Recovery of previously missed scheduled output.
- Implemented log retention or rotation controls.
- Permanent prevention of future inode exhaustion.

The resolved status is limited to the documented workflow and verified technical recovery.

## Data-Block Exhaustion vs. Inode Exhaustion

A central troubleshooting principle demonstrated by this incident is the distinction between filesystem data capacity and inode availability.

| Condition | Data-Block Exhaustion | Inode Exhaustion |
|---|---|---|
| Exhausted resource | Available data blocks | Available inode resources |
| Common inspection | `df -h` | `df -i` |
| Possible cause | Large files or accumulated data | Excessive filesystem objects |
| Existing file growth | May fail | May remain possible |
| New file creation | May fail | Normally fails if no inode can be allocated |
| Common error | `No space left on device` | `No space left on device` |
| Recovery approach | Reclaim appropriate capacity | Reclaim appropriate inode resources |

The precise behavior depends on the filesystem and operation.

Other filesystem-specific allocation limitations may also produce similar symptoms.

The documented incident demonstrated that a filesystem can report substantial available data-block capacity while lacking the inode resources required to create additional files.

Removal of the identified disposable files reduced inode utilization from 100% to approximately 5%.

Filesystem resizing should not be treated as a universal solution to inode exhaustion.

Appropriate long-term remediation depends on the filesystem implementation, workload behavior, storage design, and underlying cause of excessive resource consumption.

## Service Recovery vs. Application Recovery

Scheduler availability and application functionality require separate verification.

| Verification Method | What It Establishes |
|---|---|
| `systemctl is-active cron` | Current service active state |
| `pgrep -a cron` | Presence of a matching process |
| `crontab -l` | Installed crontab for the invoking user |
| `journalctl -u cron -b` | Available scheduler-related journal evidence |
| `systemctl is-enabled cron` | Unit-file enablement state |
| `ls -l /mnt/ticket006` | Available file metadata and size information |
| `cat /mnt/ticket006/application.log` | Application log contents |
| Newly generated scheduled output | Functional evidence of the tested logging workflow |

An active scheduler does not guarantee successful execution of an individual workload.

An available filesystem does not guarantee sufficient destination access.

Correct destination ownership does not guarantee sufficient filesystem resources.

Complete workflow recovery requires evaluation of the relevant dependencies and verification of the original affected functionality.

## Relationship to Previous Independent Tickets

INC-006 extends several troubleshooting concepts demonstrated in earlier independently completed incidents.

| Incident | Primary Technical Focus |
|---|---|
| INC-002 | Group-based file authorization |
| INC-003 | Scheduler availability and enablement |
| INC-004 | Isolation of multiple technical faults |
| INC-005 | Scheduler availability and log destination access |
| INC-006 | Directory ownership, inode exhaustion, and scheduler availability |

### INC-003 vs. INC-006

INC-003 focused on an inactive and disabled cron service.

The scheduler was started and enabled, and a recurring timestamp test was used to verify scheduled execution.

INC-006 involved an inactive scheduler together with separate directory ownership and filesystem resource faults.

The final cron enablement state was verified, but no enablement modification was documented.

### INC-005 vs. INC-006

| Attribute | INC-005 | INC-006 |
|---|---|---|
| Destination | `cron-test.log` | `application.log` |
| Access fault | Incorrect file ownership and permissions | Incorrect directory ownership |
| Inode exhaustion | Not established | Confirmed |
| Initial cron state | Inactive | Inactive |
| Enablement correction | Performed | Not documented |
| Final enablement | Enabled | Enabled |
| Destination verification | Manual append | New application output |
| Automatic scheduled output | Not established in retained evidence | Reported successful |

INC-005 established that scheduler availability alone does not guarantee that the intended destination can accept output.

INC-006 extended this principle by introducing filesystem inode exhaustion as another troubleshooting consideration.

These incidents represent separate independently completed practical tickets.

The corrective actions and verification findings from one incident are not attributed to another.

## Troubleshooting Decision Tree

The following workflow provides supplementary operational troubleshooting methodology derived from the completed incident.

```mermaid
flowchart TD
    A["Scheduled Application Logging Failure"]
    B["Inspect Directory and Intended Access"]
    C{"Access Configuration Appropriate?"}
    D["Identify and Apply Authorized Access Correction"]
    E["Test Required Filesystem Operation"]
    F{"File Creation Successful?"}
    G["Capture Exact Error"]
    H{"No Space Left on Device?"}
    I["Inspect Filesystem Capacity and Inodes"]
    J{"Inode Exhaustion Established?"}
    K["Identify Authorized Disposable Files"]
    L{"Safe Cleanup Scope Established?"}
    M["Remove Approved Disposable Files"]
    N["Verify Recovered Inode Resources"]
    O["Investigate Other Filesystem or Access Restrictions"]
    P["Inspect Scheduled Task and Cron Service"]
    Q{"Scheduler Operational?"}
    R["Review Service State, Process and Journal"]
    S{"Authorized Scheduler Correction Established?"}
    T["Restore Scheduler"]
    U["Verify Service and Process State"]
    V["Observe Expected Scheduled Execution"]
    W{"New Expected Application Output Verified?"}
    X["Investigate Schedule, Command, Account, Path and Resources"]
    Y{"Remaining Fault Identified and Correction Authorized?"}
    Z["Apply Targeted Workload Correction"]
    AA["Verify Required Service Enablement"]
    AB{"Required Enablement Present?"}
    AC["Investigate Authorized Startup Correction"]
    AD["Document Verified Recovery and Remaining Limitations"]
    AE["Collect Additional Evidence or Escalate"]

    A --> B
    B --> C
    C -->|No| D
    D --> E
    C -->|Yes| E
    E --> F
    F -->|No| G
    G --> H
    H -->|Yes| I
    H -->|No| O
    I --> J
    J -->|Yes| K
    J -->|No| O
    K --> L
    L -->|No| AE
    L -->|Yes| M
    M --> N
    N --> E
    O --> AE
    F -->|Yes| P
    P --> Q
    Q -->|No| R
    R --> S
    S -->|No| AE
    S -->|Yes| T
    T --> U
    U --> Q
    Q -->|Yes| V
    V --> W
    W -->|No| X
    X --> Y
    Y -->|No| AE
    Y -->|Yes| Z
    Z --> V
    W -->|Yes| AA
    AA --> AB
    AB -->|No| AC
    AC --> AE
    AB -->|Yes| AD
```

The decision tree distinguishes directory access faults, filesystem resource exhaustion, scheduler availability, workload-specific faults, and final functional verification.

It represents a recommended operational workflow rather than an exact reconstruction of every executed step.

In particular, the workflow includes repetition of the original file creation test after inode recovery.

A separately successful repetition of that command is not retained in the INC-006 incident record.

The documented practical recovery was supported by corrected directory ownership, recovered inode availability, restored scheduler operation, newly generated application output, and verified service enablement.

## Supplementary Diagnostic Commands

The following commands provide additional operational reference.

Unless explicitly identified as previously executed, they are supplementary examples rather than additional practical procedures completed during INC-006.

### Inspect Detailed Directory Metadata

```bash
stat /mnt/ticket006
```

Displays available filesystem metadata associated with the specified directory.

A concise representation can be requested using:

```bash
stat -c '%A %a %U:%G %n' /mnt/ticket006
```

Displays symbolic permissions, numeric permissions, owner, group, and the specified pathname.

These commands can assist with documenting pre-change and post-change ownership and permission information.

### Inspect Directory Path Components

```bash
namei -l /mnt/ticket006
```

Displays information about components of the specified path.

This can assist with identifying:

- Ownership inconsistencies.
- Directory traversal restrictions.
- Unexpected symbolic links.
- Access-related path configuration.

Path inspection does not eliminate race conditions or guarantee that the target cannot change before a subsequent privileged operation.

### Inspect Directory Access Control Lists

When the applicable utility is installed:

```bash
getfacl /mnt/ticket006
```

Displays available POSIX ACL information associated with the directory.

Relevant findings may include:

- Named user entries.
- Named group entries.
- Owning-group permissions.
- ACL mask restrictions.
- Default ACL configuration.

The ACL mask can restrict the effective permissions of applicable named-user and group-class entries.

Default ACLs can influence the access configuration inherited by newly created filesystem objects.

The resulting permissions also depend on the requested creation mode and applicable filesystem behavior.

No ACL fault or ACL modification was documented during INC-006.

### Identify the Associated Filesystem

```bash
findmnt --target /mnt/ticket006
```

Identifies the mounted filesystem associated with the specified path.

This can assist with establishing:

- Mount target.
- Filesystem source.
- Filesystem type.
- Applicable mount options.

A directory located under `/mnt` is not necessarily a separate mount point.

The associated filesystem should be established rather than inferred from the directory name.

### Inspect Filesystem Type and Capacity

```bash
df -hT /mnt/ticket006
```

Displays human-readable filesystem capacity information together with the reported filesystem type.

This can assist with selecting filesystem-appropriate diagnostic and recovery procedures.

### Compare Filesystem Capacity and Inode Usage

```bash
df -h /mnt/ticket006
df -i /mnt/ticket006
```

Both commands were executed during the documented incident.

They are repeated here as a general operational reference.

The results should be interpreted together when ordinary capacity utilization does not explain a file creation failure.

### Inspect Directory-Level Inode Consumption

On systems using a compatible GNU `du` implementation:

```bash
sudo du --inodes -x --max-depth=1 /mnt/ticket006
```

Reports inode-related usage for the specified directory hierarchy while restricting traversal to the same filesystem.

This can assist with identifying directories containing large numbers of filesystem objects.

The result is not necessarily equivalent to filesystem-wide inode allocation reported by `df -i`.

Differences may arise from:

- Hard links.
- Traversal boundaries.
- Inaccessible paths.
- Open unlinked files.
- Filesystem-specific allocation behavior.

Large directory traversals may consume system resources and should be performed with appropriate operational awareness.

### Count Matching Regular Files

```bash
find /mnt/ticket006 -maxdepth 1 -type f -name 'log-*' -printf '.' | wc -c
```

Counts matching regular-file directory entries directly within the specified directory.

The quoted pattern is interpreted by `find` rather than expanded by the invoking shell.

The `-maxdepth 1` restriction prevents traversal into deeper directory levels.

The command requires a compatible `find` implementation supporting the specified options.

The result counts matching directory entries rather than necessarily counting unique allocated inodes.

Multiple hard links may reference the same inode.

Traversal or permission errors can also produce incomplete results.

A successful `wc` operation does not independently establish that the preceding `find` operation completed without errors.

No exact disposable-file count was recorded during INC-006.

### Preview Potential Cleanup Candidates

```bash
find /mnt/ticket006 -mindepth 1 -maxdepth 1 -name 'log-*' -print
```

Displays matching entries directly within the specified directory without deleting them.

Unlike a preview restricted to `-type f`, this example includes matching entries of different filesystem object types.

For additional inspection using compatible GNU `find`:

```bash
find /mnt/ticket006 -mindepth 1 -maxdepth 1 -name 'log-*' -ls
```

Displays additional metadata for the matching entries.

These commands assist with reviewing potential cleanup candidates.

They do not authorize removal.

Their results may still differ from shell wildcard expansion because of shell configuration, permissions, and changes occurring between inspection and execution.

The complete intended removal scope must be verified before a privileged deletion operation.

### Inspect Open Unlinked Files

When the applicable utility is installed:

```bash
sudo lsof +L1
```

Displays open files with a link count below one.

These objects may continue consuming filesystem resources until their remaining open references are released.

The command is system-wide.

Its results should be correlated with the affected filesystem rather than interpreted as belonging exclusively to `/mnt/ticket006`.

The output may also disclose information about unrelated processes and files.

No open unlinked file condition was established during INC-006.

### Inspect Current Execution Context

```bash
whoami
id
```

These commands assist with establishing the current effective username and associated identity information.

The active credentials of an existing process may differ from currently configured account or group membership.

The current administrative shell's identity does not establish the scheduled application's execution credentials.

### Inspect the Intended User's Crontab

For authorized inspection:

```bash
sudo crontab -u labadmin -l
```

Displays the installed crontab associated with `labadmin` when one exists.

The original incident record documents `crontab -l` but does not reproduce the exact invoking user or application execution account.

This supplementary command is therefore not evidence that the affected application was definitively scheduled under `labadmin`.

### Inspect System-Wide Scheduling Configuration

```bash
cat /etc/crontab
ls -l /etc/cron.d/
```

These commands can assist with determining whether an affected workload is configured through system-wide scheduling rather than an ordinary user crontab.

System-wide cron entries include an execution-user field that is not present in ordinary user crontab entries.

No system-wide scheduling configuration modification was documented during INC-006.

### Inspect Detailed Cron Service Properties

```bash
systemctl show cron -p ActiveState -p SubState -p MainPID -p UnitFileState
```

Displays selected properties associated with service activity, process identification, and unit-file state.

A reported main process identifier does not independently establish successful scheduled workload execution.

### Perform a Specific Cron Process Search

```bash
pgrep -a -x cron
```

Searches for processes whose process names exactly match `cron`.

A matching process supports scheduler process verification but does not independently establish successful application execution.

### Inspect Recent Cron Journal Entries

```bash
sudo journalctl -u cron -b -n 30 --no-pager
```

Displays up to 30 of the most recent available journal entries associated with cron during the current boot.

For continued observation:

```bash
sudo journalctl -u cron -f
```

Follows newly received journal entries associated with the service.

A logged command launch does not independently establish successful command completion or successful application output.

### Inspect Application Log Metadata

```bash
stat /mnt/ticket006/application.log
```

Displays available file metadata, including size and timestamps.

Comparing the relevant file state before and after an expected scheduling interval can assist with verifying newly generated output.

Metadata changes alone do not establish which process modified the file.

### Inspect Recent Application Log Entries

```bash
tail -n 5 /mnt/ticket006/application.log
```

Displays up to the final five lines of the application log.

This may be more appropriate than displaying the entire file when only recent entries are required.

### Monitor Newly Generated Application Output

```bash
tail -f /mnt/ticket006/application.log
```

GNU `tail -f` normally displays the final ten lines initially and then follows newly appended content.

Its default follow behavior tracks the open file descriptor.

For workloads where the log file may be replaced or rotated:

```bash
tail -F /mnt/ticket006/application.log
```

GNU `tail -F` is equivalent to following the filename with retry behavior.

It can reopen the named file when necessary.

Following a file does not independently identify the process responsible for writing its contents.

New output should be correlated with the expected scheduling interval, workload configuration, and available execution evidence.

No live `tail` monitoring operation or log rotation procedure was documented during INC-006.

## Operational Prevention & Recovery Considerations

The documented incident established immediate recovery of the tested scheduled logging workflow.

Long-term prevention requires additional investigation of the conditions that produced the identified faults.

### Directory Ownership Management

Appropriate operational practices include:

- Establishing the intended application execution account.
- Documenting required destination ownership and permissions.
- Avoiding unnecessary root-owned application output.
- Reviewing ownership after deployment or maintenance.
- Applying appropriate access restrictions.
- Avoiding broad recursive ownership changes.

No automated ownership enforcement mechanism was implemented during this incident.

### Filesystem Resource Monitoring

Monitoring only data-block capacity may fail to identify inode exhaustion.

A broader monitoring strategy should evaluate:

- Data-block utilization.
- Inode utilization.
- Available inode count.
- File creation rates.
- Directory growth.
- Filesystem allocation errors.
- Application logging behavior.

Monitoring thresholds should be selected according to the actual filesystem, workload, and operational requirements.

No automated capacity or inode monitoring system was implemented during INC-006.

### File Retention and Cleanup

Excessive accumulation of small files may indicate insufficient retention management or unexpected workload behavior.

Relevant preventive measures may include:

- Identifying the process responsible for file creation.
- Establishing appropriate retention requirements.
- Configuring authorized cleanup procedures.
- Evaluating log rotation where appropriate.
- Monitoring file creation rates.
- Preserving required operational and security evidence.
- Verifying cleanup scope before execution.

Log rotation, retention enforcement, and disposable-file cleanup serve different operational purposes.

They should not be treated as interchangeable with arbitrary file deletion.

No automated cleanup policy or log rotation configuration was implemented during this incident.

### Scheduled Workload Monitoring

Scheduler availability should be evaluated separately from workload success.

A broader monitoring strategy could include:

- Scheduler service-state monitoring.
- Scheduled command execution evidence.
- Application output freshness.
- Expected file growth or output generation.
- Failure detection.
- Appropriate notification.
- Recovery procedures for missed executions.

Ordinary cron generally does not replay every scheduled execution missed while the service was inactive.

Missed workloads may require separate investigation and authorized recovery.

No automated notification, retry mechanism, or missed-workload recovery was implemented during INC-006.

## Confidentiality, Integrity & Availability

### Confidentiality

Application logs, filesystem metadata, scheduling configuration, and process information can disclose sensitive operational details.

Potentially sensitive information includes:

- User account identifiers.
- Internal filesystem paths.
- Application configuration details.
- Scheduled command arguments.
- Application log contents.
- Authentication information.
- Access-control configuration.
- Process command lines.
- Service journal entries.
- Mount sources and infrastructure details.

Crontab entries and process command lines may contain credentials, tokens, or other sensitive arguments.

System-wide inspection commands may also disclose information unrelated to the affected incident.

Complete application logs should only be displayed when authorized and appropriate for the operational requirement.

Limited log inspection may be preferable when only recent entries are needed.

The affected directory, username, and application log path documented in this ticket represent the controlled homelab environment.

Exact application log entries are not reproduced.

No passwords, private keys, authentication tokens, or sensitive production log contents are included in this Markdown.

Supporting documents and any additional evidence require a separate confidentiality review before external publication.

### Integrity

The incident involved modifications to directory ownership, filesystem contents, and scheduler availability.

Each operation could affect workload integrity if performed without appropriate authorization or scope verification.

The investigation identified specific technical faults before applying the corresponding corrective actions.

Relevant operational practices include:

- Verify the intended filesystem object before privileged changes.
- Confirm the authorized ownership configuration.
- Preserve intended group ownership.
- Consider applicable ACLs and special permission bits.
- Account for symbolic links and path changes.
- Avoid unnecessary recursive ownership modifications.
- Preserve relevant pre-change metadata.
- Establish which files are authorized for removal.
- Preview the complete wildcard matching scope.
- Preserve required logs and incident evidence.
- Evaluate retention and compliance requirements.
- Avoid deleting unrelated application data.
- Verify the expected scheduled workload.
- Document the actual corrective actions.
- Correlate application output with the expected workload.

The documented ownership correction targeted the specified directory.

The removal operation targeted the identified disposable file naming pattern.

The scheduler restoration addressed the inactive cron service without an additional enablement modification.

The supplementary safeguards described in this section are not presented as additional implemented security controls.

### Availability

The incident affected availability across multiple technical components.

| Affected Component | Availability Impact |
|---|---|
| Directory ownership | Intended directory access affected |
| Inode exhaustion | Creation of additional files prevented |
| Inactive cron service | Normal scheduled execution unavailable |
| Application logging | Expected scheduled output unavailable |

The documented corrective actions restored the intended directory ownership, recovered inode resources, and restored scheduler availability.

The reported appearance of newly generated application output supported recovery of the tested logging workflow.

Operational changes may also affect unrelated functionality.

For example:

- Removing files still required by an application may disrupt its operation.
- Starting cron may allow other eligible scheduled workloads to execute.
- Unnecessary scheduler restarts may interrupt normal scheduling.
- Missed workloads may require separate recovery.
- Restoring incorrect ownership may recreate the original access failure.

Long-term availability requires consideration of recurring inode exhaustion, file accumulation, ownership consistency, scheduler reliability, output monitoring, and authorized retention procedures.

The incident demonstrates the importance of verifying the original affected workflow rather than treating the first corrected fault as sufficient evidence of recovery.

### Supplementary Change & Rollback Considerations

The three corrective actions have different recovery and rollback implications.

#### Directory Ownership

An ownership change may be reversible if the original authorized ownership configuration is known.

However, restoring ownership alone may not restore every affected security attribute.

Relevant permission bits, ACLs, and other security metadata should be considered.

Restoring an incorrect owner could also recreate the original access failure.

#### File Removal

File removal is not automatically reversible.

Recovery may require an available backup, snapshot, retained copy, or another applicable recovery mechanism.

Successful recovery is not guaranteed, even when recovery utilities are available.

The presence of a recovery mechanism was not established for the removed disposable files.

Required production logs and operational evidence should not be deleted solely to reclaim filesystem resources without appropriate authorization and retention review.

#### Scheduler Restoration

Stopping the restored scheduler could interrupt unrelated scheduled workloads and recreate the original availability failure.

The impact of any rollback should therefore be evaluated before changing service state.

No ownership rollback, deleted-file recovery, scheduler rollback, or backup restoration was performed or verified during INC-006.

## Key Findings

- Multiple technical faults can affect a single application workflow.
- Correcting one fault does not establish complete incident recovery.
- Directory ownership and effective directory access are related but distinct.
- Creating files normally requires appropriate directory permissions and available filesystem resources.
- `No space left on device` does not necessarily indicate exhausted data-block capacity.
- `df -h` and `df -i` inspect different filesystem resources.
- A filesystem can have substantial available capacity while reporting zero free inodes.
- Excessive small-file accumulation can exhaust inode availability.
- Existing file modification does not normally require a new inode for that file.
- Removing a directory entry does not always immediately reclaim its inode.
- Restored inode availability does not establish successful execution of every filesystem operation.
- File cleanup should be limited to authorized disposable resources.
- Scheduler availability and scheduled workload functionality require separate verification.
- Starting a service does not independently change its enablement configuration.
- Enabled status does not establish successful post-reboot operation.
- Newly generated scheduled output provides stronger functional evidence than service-state inspection alone.
- Immediate technical faults should be distinguished from undetermined underlying causes.
- Long-term prevention requires investigation beyond immediate service restoration.

## Technical Skills Demonstrated

### Linux User & Filesystem Administration

- Directory ownership inspection
- Directory access troubleshooting
- Targeted ownership correction
- File creation testing
- Filesystem permission awareness
- Authorized filesystem modification

### Storage & Filesystem Troubleshooting

- Filesystem capacity inspection
- Inode utilization inspection
- Filesystem allocation error interpretation
- Differentiation of data-block and inode exhaustion
- Identification of file creation failures
- Targeted disposable-file cleanup
- Post-remediation inode verification

### Linux Service Administration

- Cron service-state inspection
- Detailed systemd service inspection
- Scheduler process inspection
- Targeted service activation
- Service and process verification
- Unit-file enablement verification

### Scheduled Task & Log Analysis

- User crontab inspection
- Scheduled workload troubleshooting
- Current-boot service journal analysis
- Correlation of scheduler and process state
- Application log metadata inspection
- Application log growth verification
- Newly generated output inspection
- Functional scheduled logging verification

### Troubleshooting & Incident Handling

- Independent incident investigation
- Independent technical decision-making
- Structured diagnostic sequencing
- Multi-component fault isolation
- Diagnostic evidence correlation
- Identification of separate contributing faults
- Root cause analysis
- Targeted corrective action selection
- Post-remediation verification
- Continued investigation of unresolved symptoms
- Documentation of recovery boundaries
- Recognition of evidence limitations
- Structured incident documentation

### Security & Operational Awareness

- Authorization-aware administrative changes
- Targeted directory ownership correction
- Controlled disposable-file removal
- Filesystem resource availability restoration
- Scheduler availability restoration
- Configuration integrity awareness
- Recognition of log retention requirements

## Professional Relevance

This independently completed ticket demonstrates troubleshooting techniques relevant to Linux administration, infrastructure operations, technical support, application support, and Network Operations Center responsibilities.

Application logging failures may originate from multiple infrastructure dependencies rather than from the application itself.

An administrator may encounter a storage-related error even when ordinary capacity monitoring reports substantial available space.

Similarly, correcting a filesystem resource problem may not restore application output when the associated scheduler remains unavailable.

INC-006 demonstrates the ability to investigate a multi-component workflow, interpret filesystem errors, distinguish data-block capacity from inode availability, identify separate access and service faults, apply targeted corrective actions, and verify newly generated application output.

The investigation also demonstrates the importance of continuing troubleshooting after an initial successful correction when the original affected functionality remains unavailable.

These techniques are applicable to responsibilities commonly associated with:

- Linux Support Technician
- Linux Support Engineer
- Technical Support Engineer
- Application Support Analyst
- Network Operations Center (NOC) Technician
- Linux Web Hosting Support
- IT Infrastructure Support
- Junior Linux System Administrator

## Documentation & Evidence

This incident report is based on the written Homelab 1 troubleshooting portfolio record.

### Primary Incident Reference

| Reference Attribute | Details |
|---|---|
| Source document | `(DailyReview)Lab-1 Troubleshooting-Scenarios-Portfolio-REVISED.docx` |
| Incident reference | Ticket #006 |
| Incident subject | Scheduled Application Logging Failure |
| Recorded completion date | September 2, 2026 |
| Completion method | Independent practical troubleshooting |
| Evidence type | Written troubleshooting record |

This incident belongs to the independently completed Homelab 1 troubleshooting ticket collection.

It is separate from the guided practice exercises documented elsewhere in the repository.

### Reported Practical Evidence

The original incident documentation describes:

- Inspection of the affected directory's ownership.
- Identification of incorrect root ownership.
- Execution of the targeted ownership correction.
- Verification of corrected directory ownership.
- Reproduction of the file creation failure.
- Observation of the `No space left on device` error.
- Filesystem capacity inspection.
- Approximately 1% data-block utilization.
- Filesystem inode inspection.
- Initial inode utilization of 100%.
- Initial free inode count of zero.
- Removal of identified disposable excessive files.
- Reduction of inode utilization to approximately 5%.
- Continued investigation of missing scheduled output.
- User crontab inspection.
- Identification of the inactive cron service.
- Detailed service inspection.
- Absence of matching cron process output.
- Review of previous scheduler activity and service termination.
- Execution of the cron service start command.
- Verification of active service state.
- Verification of a running cron process.
- Presence and increasing size of `application.log`.
- Inspection of newly generated application log entries.
- Verification of enabled cron startup configuration.

### Evidence Attribution

The incident documentation distinguishes between:

- Independently completed practical troubleshooting activities.
- Recorded diagnostic commands.
- Reported diagnostic findings.
- Documented corrective actions.
- Reported functional verification.
- Approximate filesystem resource measurements.
- Conceptual Mermaid diagrams.
- Supplementary diagnostic commands.
- Supplementary operational recommendations.

The capacity and inode measurements represent approximate values derived from the written incident record.

They are not presented as complete verbatim terminal captures.

The diagrams represent conceptual workflow dependencies and recommended troubleshooting methodology rather than captured execution traces.

A separately successful repetition of the original file creation test is not retained.

The exact original directory permission mode, group ownership, filesystem type, underlying block device, total inode count, removed file count, scheduled command, application execution account, application log entries, and process identifiers are not reproduced.

Complete raw terminal transcripts and dedicated screenshots are not reproduced in this Markdown.

The original incident record remains the supporting reference for documented commands, dates, findings, and reported verification results.

## Incident Scope & Limitations

This ticket was completed independently within a controlled Linux homelab environment.

The practical scope included:

- Directory ownership inspection and correction.
- File creation failure reproduction.
- Filesystem capacity and inode inspection.
- Inode exhaustion identification.
- Authorized disposable-file removal.
- Post-remediation inode verification.
- User crontab inspection.
- Cron service and process inspection.
- Current-boot service journal analysis.
- Cron service restoration.
- Post-resolution service and process verification.
- Application log metadata inspection.
- Application log growth verification.
- Inspection of newly generated scheduled output.
- Cron service enablement verification.

The following activities are not claimed as completed or independently verified within this incident:

- Recursive ownership or broad permission modification.
- POSIX ACL remediation.
- Filesystem attribute modification.
- Filesystem reformatting or resizing.
- Virtual disk or logical volume expansion.
- Filesystem-specific inode configuration.
- Comprehensive filesystem health testing.
- Exact disposable-file count verification.
- A separately documented successful repetition of the original file creation test.
- Deleted-file recovery or backup restoration.
- Cron package reinstallation.
- Cron service enablement modification.
- Crontab modification.
- Comprehensive verification of every scheduled workload.
- Post-reboot startup verification.
- Automated capacity or inode monitoring.
- Automated file cleanup.
- Log rotation implementation.
- Automated failure notification.
- Recovery of missed scheduled executions.
- Long-term application logging reliability testing.
- Comprehensive application health verification.
- Production application recovery.
- Corrective action rollback testing.
- Identification of the initiating events responsible for the technical faults.

The exact fault-injection procedure is not established in the incident record.

Independent completion does not change the documented technical verification boundaries.

## Final Incident Status

| Resolution Attribute | Final Result |
|---|---|
| Completion classification | Independent practical troubleshooting |
| Identified fault 1 | Incorrect directory ownership |
| Ownership correction | Completed and verified |
| Expected directory owner | `labadmin` |
| Identified fault 2 | Filesystem inode exhaustion |
| Initial inode utilization | 100% |
| Initial free inodes | 0 |
| Final inode utilization | Approximately 5% |
| Inode availability | Restored |
| Separate successful file creation retest | Not retained |
| Identified fault 3 | Inactive cron service |
| Cron service state | Active |
| Cron process | Reported present |
| Cron enablement | Enabled |
| Application log | Present |
| Application log growth | Reported increasing |
| Newly generated application entries | Reported present |
| Scheduled logging workflow | Reported restored |
| Post-reboot startup | Not verified |
| Long-term inode exhaustion prevention | Not established |
| Underlying causes | Undetermined |
| Final incident status | Resolved |

The independently conducted investigation identified three separate technical faults associated with the scheduled application logging incident.

The affected directory's ownership was corrected, filesystem inode availability was recovered, and the inactive cron service was restored.

The written incident record confirms newly generated application log entries, increasing log size, an active scheduler, a running cron process, and enabled service startup configuration.

These findings support functional recovery of the tested scheduled logging workflow.

A separately successful repetition of the original file creation test is not retained.

The ticket demonstrates structured multi-fault troubleshooting, independent technical decision-making, filesystem resource analysis, targeted remediation, service restoration, and functional application verification.

**Completion classification: Independently completed homelab troubleshooting ticket.**

**Final status: Resolved — tested scheduled application logging functionality restored.**

The resolution is limited to the documented technical faults and reported functional recovery rather than comprehensive filesystem validation, permanent prevention of inode exhaustion, or long-term application reliability.

---

## Related Documentation

- [Users, Groups & Permissions](../../02-system-administration/users-groups-and-permissions.md)
- [Storage & Filesystem Management](../../02-system-administration/storage-and-filesystem-management.md)
- [Package & File Management](../../02-system-administration/package-and-file-management.md)
- [Process & Service Management](../../02-system-administration/process-and-service-management.md)
- [Logging & Log Analysis](../../02-system-administration/logging-and-log-analysis.md)
- [Scheduled Task Administration](../../02-system-administration/scheduled-task-administration.md)
- [INC-002 — Shared File Permission Failure](INC-002-shared-file-permission-failure.md)
- [INC-003 — Scheduled Task Failure](INC-003-scheduled-task-failure.md)
- [INC-004 — Multi-Fault SSH & Shared File Incident](INC-004-ssh-and-shared-file-failure.md)
- [INC-005 — Scheduled Log Update Failure](INC-005-scheduled-log-update-failure.md)
