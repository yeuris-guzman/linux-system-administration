# INC-005 — Scheduled Log Update Failure

## Incident Overview

| Incident Attribute | Details |
|---|---|
| Incident ID | INC-005 |
| Incident category | Multi-fault scheduled task troubleshooting |
| Affected system | Ubuntu-Server01 |
| Reporting user | `labadmin` |
| Affected service | Cron |
| Affected resource | `cron-test.log` |
| Recorded completion date | September 2, 2026 |
| Incident classification | Independent Homelab Troubleshooting |
| Completion method | Independently completed |
| Immediate scheduling fault | Inactive cron service |
| Startup configuration deficiency | Disabled cron service |
| Additional fault | Incorrect log file ownership |
| Final status | Identified faults corrected; scoped verification successful |

## Reported Issue

The administrator `labadmin` reported that a scheduled task on Ubuntu-Server01 should periodically append output to the following log file:

```text
/home/labadmin/support-lab/cron-test.log
```

However, the log was no longer receiving new entries.

The objective was to independently investigate the conditions preventing scheduled output, identify the contributing technical faults, implement appropriate corrective actions, and verify the affected functionality.

The independent investigation identified three relevant conditions across two infrastructure components:

- Cron was inactive, preventing new task launches through the inactive scheduler.
- Cron was disabled, indicating that its intended ordinary startup configuration was absent.
- The destination log file was owned by `root:root` with mode `0644`, preventing ordinary write access by the intended workload account.

This incident was independently investigated, diagnosed, remediated, and tested within a controlled Linux homelab environment.

It represents an independently completed practical troubleshooting ticket rather than a guided practice exercise or an actual customer or production incident.

## Lab Environment

### System Configuration

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 Pro |
| Guest operating system | Ubuntu Server 24.04 LTS |
| Virtualization platform | Oracle VirtualBox |
| Virtual machine | Ubuntu-Server01 |
| Guest hostname | `ubuntu-server01` |
| Service manager | systemd |
| Task scheduler | Cron |
| Intended workload account | `labadmin` |

The operating system and virtualization details reflect the broader Homelab 1 environment.

### Scheduled Logging Configuration

| Component | Configuration |
|---|---|
| Scheduler service | `cron.service` |
| Intended operation | Periodic file append |
| Destination directory | `/home/labadmin/support-lab/` |
| Destination file | `cron-test.log` |
| Initial file owner | `root` |
| Initial file group | `root` |
| Initial permission mode | `0644` |
| Intended file owner | `labadmin` |
| Intended file group | `labadmin` |

The incident record identifies the expected periodic logging behavior but does not reproduce the exact scheduled command, installed crontab entry, execution interval, or actual scheduled process credentials.

## Technologies & Tools

| Technology or Tool | Application |
|---|---|
| Ubuntu Server | Affected Linux system |
| Oracle VirtualBox | Virtualized infrastructure |
| Cron | Scheduled task execution |
| systemd | Service management |
| `systemctl` | Service activity and enablement inspection |
| `ls` | File ownership and permission inspection |
| `chown` | File ownership correction |
| `chmod` | File permission configuration |
| Shell output redirection | Manual file append verification |
| `cat` | File content inspection |

## Troubleshooting Methodology

The investigation was conducted independently using a structured, dependency-based troubleshooting methodology.

The intended scheduled logging workflow depended on two primary components:

1. An available scheduler capable of launching the intended task.
2. An accessible output destination that permitted the required file operation under the intended execution identity.

Restoring the scheduler alone would not necessarily restore the complete workflow if the scheduled command remained unable to write its output.

The independent investigation therefore addressed service availability, startup configuration, and filesystem authorization separately.

Each identified fault was evaluated, corrected, and tested within the documented verification scope.

### Scheduled Logging Architecture

```mermaid
flowchart TD
    A["Installed Scheduled Task"]
    B["Available Cron Scheduler"]
    C["Evaluate Scheduled Execution Time"]
    D["Launch Task Under Configured User Context"]
    E["Shell Establishes Output Redirection"]
    F{"Destination Successfully Opened?"}
    G["Execute Scheduled Command"]
    H{"Expected Output Successfully Written?"}
    I["New Task-Generated Log Entry"]
    J["Investigate Authorization or Filesystem Failure"]
    K["Investigate Command or Runtime Failure"]

    A --> C
    B --> C
    C --> D
    D --> E
    E --> F
    F -->|Yes| G
    F -->|No| J
    G --> H
    H -->|Yes| I
    H -->|No| K
```

This diagram represents a conceptual cron-based logging workflow using shell output redirection.

The exact scheduled command and execution interval are not reproduced in the incident record.

Successful destination access does not independently guarantee successful command execution or completion.

The scheduled command, execution environment, process credentials, filesystem conditions, and other workload dependencies must also support the intended operation.

### Multi-Fault Investigation Strategy

```mermaid
flowchart TD
    A["Scheduled Log Not Updating"]
    B["Inspect Cron Activity and Enablement"]
    C["Inspect Destination Ownership and Permissions"]
    D["Cron Inactive and Disabled"]
    E["Root-Owned File With Mode 0644"]
    F["Start and Enable Cron"]
    G["Correct Ownership and Establish Mode 0644"]
    H["Verify Active and Enabled States"]
    I["Verify Manual File Append"]
    J["Document Scoped Component Recovery"]
    K["Verify Automatic Scheduled Execution"]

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
    J -.-> K
```

The diagram illustrates the two contributing infrastructure components and their respective corrective actions.

The solid arrows summarize the documented troubleshooting and verification activities.

The dashed arrow identifies additional end-to-end verification that is not established in the retained incident record.

The diagram represents a conceptual dependency model rather than an exact chronological execution trace.

---

## Issue 1 — Cron Service Unavailable

### Investigation & Evidence

The current cron service state and startup configuration were inspected using:

```bash
systemctl is-active cron
systemctl is-enabled cron
```

### Recorded Findings

| Command | Recorded Result |
|---|---|
| `systemctl is-active cron` | `inactive` |
| `systemctl is-enabled cron` | `disabled` |

The cron service was not active at the time of inspection.

Its ordinary enablement configuration was also disabled.

These findings identified two separate service-management conditions.

### Service Activity vs. Enablement

| Condition | Meaning |
|---|---|
| Active | The unit is currently in an active state |
| Inactive | The unit is not currently active |
| Enabled | Applicable unit-file enablement relationships are established |
| Disabled | Ordinary unit-file enablement relationships are not established |
| Masked | Activation of the masked unit is prevented through normal systemd mechanisms |

Activity and enablement are separate systemd properties.

A service may be active without being enabled.

An enabled service may not currently be active.

A disabled service is not equivalent to a masked service. A disabled service may still be started manually or activated through applicable dependencies or other mechanisms.

Starting a service does not automatically enable it.

Enabling a service does not ordinarily start it unless an additional activation operation is requested, such as using the `--now` option.

An enabled service is not guaranteed to start successfully during a subsequent boot.

No masking or unmasking operation was documented during INC-005.

### Operational Impact

The inactive cron service prevented new scheduled task launches through that inactive scheduler.

The disabled state represented an additional startup configuration deficiency because the intended operational requirement was for cron to become available automatically through the applicable startup configuration.

A disabled state does not independently explain a missed execution when a scheduler is otherwise active.

The investigation did not establish:

- Why cron became inactive.
- Why cron was disabled.
- Whether either condition resulted from an intentional administrative action.
- Whether previously launched tasks remained running.
- Whether another scheduling mechanism was available.

Previously launched processes may have lifecycles that differ from the scheduler itself.

### Root Cause #1

The immediate scheduling fault was the inactive cron service.

The disabled enablement state was a separate configuration deficiency affecting the intended automatic startup behavior.

The underlying event responsible for either condition was not established.

## Resolution #1 — Restore Cron

The following corrective commands were documented:

```bash
sudo systemctl start cron
sudo systemctl enable cron
```

### Corrective Action Breakdown

| Command | Purpose |
|---|---|
| `sudo systemctl start cron` | Request immediate activation of the cron service |
| `sudo systemctl enable cron` | Establish applicable unit-file enablement relationships |

The `start` operation addressed current service availability.

The `enable` operation addressed the intended automatic activation configuration.

No separate intermediate state measurement between the two corrective commands is reproduced.

### Service Verification

The service was inspected again using:

```bash
systemctl is-active cron
systemctl is-enabled cron
```

### Recorded Results

| Command | Before | After |
|---|---|---|
| `systemctl is-active cron` | `inactive` | `active` |
| `systemctl is-enabled cron` | `disabled` | `enabled` |

The incident record identifies cron as active and enabled following the corrective actions.

These results established restoration of the tested service activity and enablement conditions.

However, an active scheduler does not independently establish that a particular scheduled task exists, was launched, or completed successfully.

Successful post-reboot activation was not established.

The investigation continued to the output destination.

---

## Issue 2 — Incorrect Log File Ownership

### Investigation & Evidence

The destination log file was inspected using:

```bash
ls -l /home/labadmin/support-lab/cron-test.log
```

The incident record identifies the following findings:

| Attribute | Recorded Finding |
|---|---|
| File | `cron-test.log` |
| Owner | `root` |
| Group | `root` |
| Numeric permission mode | `0644` |
| Intended workload account | `labadmin` |
| Ordinary write authorization | Insufficient for the intended unprivileged account |

The complete original terminal output is not reproduced.

The recorded ownership and permission mode provide the relevant information for interpreting the ordinary access-control configuration.

A separate pre-resolution failed append command and its literal error output are not reproduced.

### Initial Permission Interpretation

The recorded numeric permission mode was:

```text
0644
```

For a regular file, the corresponding ordinary symbolic permissions are:

```text
-rw-r--r--
```

The symbolic representation is derived from the recorded numeric mode.

| Permission Class | Symbolic Permissions | Numeric Value |
|---|---|---:|
| Owner | `rw-` | 6 |
| Group | `r--` | 4 |
| Other | `r--` | 4 |

The file was owned by `root:root`.

Under traditional Unix permission evaluation, an ordinary process operating as `labadmin` would not receive owner-class write permission unless its relevant filesystem user credentials matched the file owner.

The applicable group or other class would depend on the process's relevant group credentials.

Both classes lacked ordinary write permission.

Consequently, membership in the file's associated group would not independently provide write access under mode `0644`.

This distinction avoids assuming that `labadmin` necessarily fell under the other permission class without inspecting the relevant process credentials.

### Traditional Permission Evaluation

Traditional owner, group, and other permission classes are not cumulative.

Under the traditional permission-bit model:

- The owner class applies when the relevant filesystem user identity matches the file owner.
- Otherwise, the group class applies when the relevant group credentials match the file group.
- The other class applies when neither the owner nor group class matches.

A process does not ordinarily fall back to another traditional permission class merely because its applicable class lacks the requested permission.

Linux normally evaluates filesystem access using the process's filesystem user and group credentials, including applicable supplementary groups.

These credentials generally correspond to the effective user and group identities in ordinary interactive sessions.

Configured account membership and the credentials of an already-running process are distinct.

### Additional Access-Control Considerations

Ordinary permission bits do not describe every mechanism that may influence filesystem access.

Additional considerations include:

- Extended POSIX ACLs.
- Process capabilities.
- Mandatory access controls.
- Immutable or append-only filesystem attributes.
- Read-only filesystem configuration.
- Directory traversal permissions.
- Filesystem-specific behavior.

Extended POSIX ACLs can introduce additional authorization entries and effective permission restrictions.

Appropriate process capabilities may bypass certain discretionary access-control restrictions.

An immutable file may prevent modification despite otherwise appropriate ordinary permissions.

An append-only attribute may restrict modification to append operations rather than permitting arbitrary overwrites.

No additional access-control mechanism was established as a contributing fault during INC-005.

### Why Cron Restoration Was Insufficient

The scheduled logging workflow required both an available scheduler and a writable output destination.

Even after cron became active, a task operating under an ordinary `labadmin` execution context could still encounter an authorization failure when attempting to append to the root-owned file.

For a simple shell command using output redirection, the shell normally opens the destination before executing the associated command.

If the destination cannot be opened, the associated command may not execute.

The ownership and permission findings therefore identified a separate condition requiring correction.

The exact scheduled process credentials and a failed automatic execution after cron restoration are not independently captured in the incident record.

The diagnosis is consistent with the documented intended workload account and ordinary permission configuration.

### Root Cause #2

The destination file was owned by `root:root` with mode `0644`.

Under the documented ordinary access model, the intended workload account lacked the required write permission.

The numeric permission mode itself was not inherently incorrect.

The principal authorization problem was the mismatch between the existing file owner and the intended account responsible for writing the log.

The event that originally caused the file to become owned by `root:root` was not established.

---

## Resolution #2 — Correct File Ownership and Permissions

The following corrective commands were documented:

```bash
sudo chown labadmin:labadmin /home/labadmin/support-lab/cron-test.log
sudo chmod 644 /home/labadmin/support-lab/cron-test.log
```

### Corrective Action Breakdown

| Command | Purpose |
|---|---|
| `sudo chown labadmin:labadmin` | Assign ownership to the intended user and group |
| `sudo chmod 644` | Establish the intended ordinary permission mode |

The ownership correction addressed the mismatch between the existing file owner and the intended workload account.

The permission command explicitly established the intended ordinary permission bits.

Because the original recorded mode was already `0644`, the `chmod` operation did not represent an expansion of the ordinary permission bits relative to the initial recorded configuration.

It reaffirmed the intended mode after the ownership correction.

### Ownership and Permission Transformation

| Attribute | Before | Expected After |
|---|---|---|
| Owner | `root` | `labadmin` |
| Group | `root` | `labadmin` |
| Numeric mode | `0644` | `0644` |
| Ordinary symbolic mode | `-rw-r--r--` | `-rw-r--r--` |
| Owner-class write access | `root` | `labadmin` |
| Group-class write access | Not granted | Not granted |
| Other-class write access | Not granted | Not granted |

The expected final metadata is derived from the recorded corrective commands.

The incident includes a post-resolution `ls -l` inspection but does not reproduce its complete literal output.

The expected ownership and mode are therefore distinguished from independently captured terminal output.

### Why Ownership Correction Was Appropriate

The intended workload account was `labadmin`.

Changing the file ownership to that account allowed its ordinary processes to receive the owner-class read and write permissions represented by mode `0644`, subject to applicable additional access controls.

This avoided granting write permission broadly to the group or other classes.

The correction also changed the account that ordinarily possessed owner-level control over the file's permission configuration.

The suitability of that ownership model depends on the intended operational and security requirements.

### Ownership and Permission Side Effects

Ownership and permission changes may affect additional filesystem security metadata.

Depending on the operation, filesystem, existing metadata, and execution privileges:

- Ownership changes may clear applicable set-user-ID or set-group-ID bits.
- Ownership changes may clear file capabilities.
- Changes to group-class permission bits may modify the mask of an extended POSIX ACL.
- Existing named ACL entries may have different effective permissions after a mode change.

These considerations are supplementary technical context.

No special permission bits, file capabilities, or extended ACL changes were established during INC-005.

The unchanged ordinary numeric mode does not independently establish that every aspect of the file's security metadata remained unchanged.

### Comparison of Corrective Approaches

| Approach | Assessment |
|---|---|
| Assign ownership to the intended workload account | Appropriate for the documented ownership model |
| Grant group write permission | May be appropriate under an authorized group-based access model |
| Grant other write permission | Unnecessarily broad for the documented requirement |
| Apply mode `0777` | Introduces unnecessary read, write, and execute access |
| Run the workload as root | Unnecessary privilege escalation for the documented requirement |
| Reinstall cron | Does not directly correct the file ownership mismatch |

These alternative approaches are included for technical comparison.

They are not presented as corrective actions attempted during INC-005.

### Least-Privilege Considerations

The ownership correction restored ordinary owner-class write access without introducing additional group or other write permission.

However, least privilege depends on the complete access requirements.

Mode `0644` permits ordinary group and other read access when the relevant directory path and other security controls permit it.

A more restrictive mode may be appropriate for sensitive logs.

No additional confidentiality-focused permission hardening was documented during this ticket.

---

## Post-Resolution Verification

The retained verification procedure addressed both the destination file and the cron service.

### Step 1 — Inspect Final File Metadata

The destination file was inspected using:

```bash
ls -l /home/labadmin/support-lab/cron-test.log
```

This command displays information such as file type, symbolic permission bits, ownership, group, size, and modification time.

Ordinary `ls -l` output does not directly display the numeric permission mode.

The expected ownership was:

```text
labadmin:labadmin
```

The expected numeric permission mode was:

```text
0644
```

The incident record retains the inspection command but does not reproduce its complete final output.

These expected values are derived from the corrective commands rather than presented as captured terminal output.

### Step 2 — Verify Manual File Modification

The destination file was tested using:

```bash
echo "verification entry" >> /home/labadmin/support-lab/cron-test.log
```

The command attempts to append the following text and a terminating newline:

```text
verification entry
```

The `>>` operator requests append redirection.

For an existing regular file, successful append redirection normally requires sufficient file write access and traversal access along the relevant path.

If the destination does not exist, append redirection may create it when permitted.

Creating a new file ordinarily requires write and execute permissions on the parent directory, together with traversal access and satisfaction of other applicable security conditions.

The resulting permissions of a newly created file may also be affected by the process umask and applicable default ACLs.

The shell normally establishes the redirection before executing the associated command.

The incident record reports that the destination accepted new output.

However, the exact effective and filesystem credentials associated with this verification command are not separately reproduced.

The successful append therefore establishes that the tested execution context could write to the destination.

A successful write performed by a privileged process would not independently establish ordinary write access by `labadmin`.

The reported manual verification is consistent with the intended ownership correction but is not presented as independently captured process-identity evidence.

### Step 3 — Inspect Log Contents

The destination file contents were inspected using:

```bash
cat /home/labadmin/support-lab/cron-test.log
```

The command displays the file contents when the invoking process has sufficient access.

The incident documentation reports that the destination accepted new output.

The complete file contents, previous file state, and exact terminal output are not reproduced.

Finding the verification string alone would not independently establish a new append if identical content already existed.

The documented successful append and reported new output together support the manual verification result.

The verification entry was generated manually and must not be attributed to automatic cron execution.

### Step 4 — Recheck Cron Service State

The scheduler was inspected again using:

```bash
systemctl is-active cron
systemctl is-enabled cron
```

The incident record describes cron as operational and configured for startup following remediation.

The earlier post-resolution results were recorded as:

```text
active
enabled
```

The final inspection sequence reinforces the documented service recovery.

Successful activation during a subsequent boot is not established by these commands.

## Verification Summary

| Verification Objective | Result |
|---|---|
| Identify inactive cron service | Recorded |
| Identify disabled cron service | Recorded |
| Start cron service | Documented |
| Enable cron service | Documented |
| Verify active state | Recorded |
| Verify enabled state | Recorded |
| Identify initial file ownership | Recorded |
| Identify initial mode `0644` | Recorded |
| Correct file ownership | Documented |
| Establish intended permission mode | Documented |
| Inspect final file metadata | Command documented |
| Capture exact final file metadata | Not reproduced |
| Verify manual file append | Reported successful |
| Inspect file contents | Command documented |
| Verify exact manual append credentials | Not independently established |
| Verify original scheduled task configuration | Not independently established |
| Verify automatic scheduled execution | Not independently established |
| Verify successful post-reboot startup | Not established |

## Manual Verification vs. Scheduled Execution

The service-state commands established that cron was active and enabled.

The manual verification command demonstrated that the destination accepted output under the tested execution context.

These results verify important components of the intended scheduled logging workflow.

However, they do not independently establish that the original scheduled task:

- Remained installed in the intended crontab.
- Had the expected execution interval.
- Ran under the intended account.
- Used the expected shell and environment.
- Was launched automatically by cron.
- Completed successfully.
- Generated new output without manual intervention.

The exact scheduled command exit status is not retained.

A cron journal entry may provide evidence that a task was launched or that a launch was attempted.

Such an entry does not independently establish successful command completion or successful output generation.

Cron jobs may also operate with a different environment from an interactive shell.

Differences in `PATH`, working directory, shell configuration, environment variables, and available permissions may affect task behavior.

The separate foundational cron exercise included automatic output verification, but that evidence does not establish automatic execution during INC-005.

### Additional End-to-End Verification

A more comprehensive operational verification procedure would include:

1. Confirm that the intended scheduled task exists.
2. Confirm its configured execution identity.
3. Inspect the scheduled command, environment, and destination path.
4. Verify destination accessibility under the intended execution account.
5. Record the existing file contents or relevant metadata.
6. Determine the next expected scheduled execution time.
7. Observe the expected execution without manually generating the same output.
8. Correlate available scheduler records with the expected execution.
9. Confirm that new output attributable to the intended task appeared.
10. Investigate command failures or unexpected output if necessary.

Using absolute executable paths where appropriate can reduce ambiguity caused by differences between interactive and scheduled execution environments.

The actual scheduling interval must be considered before determining whether execution has failed.

A task that has not yet reached its expected execution time should not automatically be classified as failed.

These steps represent supplementary operational recommendations rather than additional procedures executed during INC-005.

---

## Investigation Summary & Root Cause Analysis

The incident involved two infrastructure components and three relevant technical conditions.

| Diagnostic Area | Finding | Corrective Action |
|---|---|---|
| Scheduler activity | Cron inactive | Start cron |
| Startup configuration | Cron disabled | Enable cron |
| Destination authorization | Incorrect ownership | Assign intended owner and group |
| Destination permission mode | `0644` | Explicitly establish `0644` |

The inactive scheduler affected task-launch availability.

The disabled enablement state affected the intended automatic startup configuration.

The destination ownership mismatch affected the intended workload account's ordinary write authorization.

Restoring only one component would not necessarily restore the complete scheduled logging workflow.

No common initiating event linking the service state and file ownership configuration was established.

### Before & After Comparison

| Attribute | Before Resolution | After Resolution |
|---|---|---|
| Cron activity | `inactive` | `active` |
| Cron enablement | `disabled` | `enabled` |
| File ownership | `root:root` | Expected `labadmin:labadmin` |
| Ordinary permission mode | `0644` | Expected `0644` |
| Intended owner-class write access | Not granted to `labadmin` | Expected through ownership |
| Manual file modification | Write restriction identified | Reported successful |
| Automatic scheduled execution | Reported missing output | Not independently verified |

The final ownership and permission values are expected results derived from the documented corrective commands.

The service-state results and reported manual append represent the retained administrative and functional verification.

## Troubleshooting Decision Tree

The following workflow extends the independent troubleshooting methodology demonstrated during INC-005.

```mermaid
flowchart TD
    A["Scheduled Output Missing"]
    B["Inspect Scheduler Activity"]
    C{"Scheduler Active?"}
    D["Investigate and Restore Service if Authorized"]
    E{"Service Restoration Successful?"}
    F["Inspect Intended Startup Requirements"]
    G{"Enablement Configuration Appropriate?"}
    H["Correct Enablement if Required and Authorized"]
    I{"Enablement Correction Successful?"}
    J["Inspect Scheduled Task and Execution Identity"]
    K{"Task Configuration Appropriate?"}
    L["Investigate and Correct Task Configuration if Authorized"]
    M{"Task Configuration Corrected?"}
    N["Inspect Destination Ownership and Access Controls"]
    O{"Required Destination Access Available?"}
    P["Identify and Correct Authorization or Filesystem Fault"]
    Q{"Destination Correction Successful?"}
    R["Verify Write Operation Under Intended Account"]
    S{"Manual Write Successful?"}
    T["Determine Next Expected Scheduled Execution"]
    U{"Expected Execution Time Reached?"}
    V["Wait for Expected Execution"]
    W["Observe Scheduler and Destination Output"]
    X{"Output Attributable to Intended Task?"}
    Y["Document End-to-End Recovery"]
    Z["Investigate Task Environment, Logs and Runtime Failures"]
    AA["Continue Investigation or Escalate"]
    AB["Document Scoped Recovery and Pending Verification"]

    A --> B
    B --> C
    C -->|No| D
    D --> E
    E -->|Yes| F
    E -->|No| AA
    C -->|Yes| F
    F --> G
    G -->|No| H
    H --> I
    I -->|Yes| J
    I -->|No| AA
    G -->|Yes| J
    J --> K
    K -->|No| L
    L --> M
    M -->|Yes| N
    M -->|No| AA
    K -->|Yes| N
    N --> O
    O -->|No| P
    P --> Q
    Q -->|Yes| R
    Q -->|No| AA
    O -->|Yes| R
    R --> S
    S -->|No| AA
    S -->|Yes| T
    T --> U
    U -->|No| V
    V --> U
    U -->|Yes| W
    W --> X
    X -->|Yes| Y
    X -->|No| Z
    X -->|Verification Unavailable| AB
    Z --> AA
```

This conceptual workflow distinguishes scheduler availability, startup requirements, task configuration, destination authorization, and successful automatic execution.

Corrective actions must be authorized and verified before being treated as successful.

Failed restoration attempts require continued investigation or escalation.

An execution that is not yet due is distinguished from a failed execution.

When automatic verification is unavailable, the incident status should reflect the successfully tested components and remaining verification requirements.

The workflow is supplementary and does not represent additional procedures executed during INC-005.

## Relationship to Previous Troubleshooting Tickets

### Comparison with INC-003

INC-003 addressed a scheduled task failure involving cron availability.

INC-005 extended the independent investigation to include a separate filesystem authorization fault.

| Attribute | INC-003 | INC-005 |
|---|---|---|
| Completion method | Independent | Independent |
| Primary component | Cron | Cron |
| Service availability investigation | Yes | Yes |
| Startup configuration investigation | Yes | Yes |
| Additional destination ownership fault | Not identified | Identified |
| File ownership correction | Not documented | Documented |
| Troubleshooting scope | Scheduler-focused | Scheduler and destination authorization |

The progression demonstrates the importance of investigating workload dependencies beyond the initial failed component.

### Comparison with INC-002

INC-002 involved insufficient group write permission on a shared file.

INC-005 involved incorrect ownership of a file intended for a specific workload account.

| Attribute | INC-002 | INC-005 |
|---|---|---|
| Completion method | Independent | Independent |
| Affected resource | Shared team file | Scheduled output log |
| Initial owner | `root` | `root` |
| Initial group | `support` | `root` |
| Initial mode | `0640` | `0644` |
| Intended access model | Group-based modification | Owner-based modification |
| Primary correction | Add group write permission | Correct ownership |
| Final or expected mode | `0660` | `0644` |

These incidents demonstrate that similar write-access symptoms may require different corrective actions depending on the intended ownership and authorization model.

### Relationship to INC-004

INC-004 involved simultaneous SSH availability and shared-file permission failures.

INC-005 similarly required separate investigation of service availability and filesystem authorization.

Unlike INC-004, both infrastructure components investigated during INC-005 affected the same intended scheduled logging workflow.

Both tickets were completed independently.

### Relationship to Scheduled Task Administration

The foundational scheduled task administration exercise demonstrated:

- Cron service inspection.
- Crontab management.
- Periodic timestamp generation.
- Scheduled output inspection.
- Scheduler log review.
- Removal of a temporary scheduled task.

INC-005 independently applies related concepts to an unavailable scheduler and an incorrectly owned output file.

Evidence from the foundational exercise remains separate from the verification evidence for this incident.

---

## Supplementary Diagnostic Commands

The following commands extend the troubleshooting techniques demonstrated during INC-005.

They are provided as operational reference and are not presented as additional executed procedures during this ticket.

### Inspect Detailed Cron Service Information

```bash
systemctl status cron
```

Displays available information about the service's activity, substate, main process, and recent journal entries.

### Inspect Cron Processes

```bash
pgrep -a -x cron
```

Searches for processes whose process names exactly match `cron` and displays their process identifiers and command lines.

A matching process provides supporting evidence of scheduler availability but does not establish successful execution of a particular task.

### Review Current-Boot Cron Logs

```bash
sudo journalctl -u cron -b --no-pager
```

Displays available current-boot journal entries associated with the cron service.

Journal availability depends on logging configuration, access permissions, and retention.

Current-boot filtering may exclude relevant events from previous boots.

### Review Logs Across a Relevant Time Window

```bash
sudo journalctl -u cron --since "1 hour ago" --no-pager
```

Displays available cron journal entries within the specified time window.

The time window should be adjusted to match the incident.

Unlike a current-boot-only query, this command does not explicitly restrict results to the current boot.

A recorded task-launch event does not independently establish successful command completion.

### Inspect the Current User's Crontab

```bash
crontab -l
```

Displays the invoking user's installed crontab when one exists.

An account without an installed crontab may receive a corresponding diagnostic message.

This command does not display every system-wide scheduled task.

### Inspect the Intended User's Crontab

From an appropriately authorized administrative context:

```bash
sudo crontab -u labadmin -l
```

Displays the installed user crontab associated with `labadmin`, when available.

This can help establish the configured scheduled command, execution interval, and destination path.

Individual user crontabs normally execute tasks under the account associated with the crontab.

### Inspect System-Wide Cron Configuration

```bash
cat /etc/crontab
ls -l /etc/cron.d/
```

These commands assist with inspecting system-wide cron configuration and scheduled task files.

System crontabs may explicitly specify an execution user.

Additional scheduling locations may include:

```text
/etc/cron.hourly/
/etc/cron.daily/
/etc/cron.weekly/
/etc/cron.monthly/
```

Other scheduling mechanisms, including systemd timers and anacron where installed and configured, may also exist.

Inspection of `/etc/crontab` and `/etc/cron.d/` alone is not an exhaustive inventory of all scheduled workloads.

### Inspect the Intended Execution Identity

From the relevant user context:

```bash
whoami
id
```

These commands display the effective username and relevant user and group credentials.

They can strengthen verification of the identity used during manual access testing.

Interactive process credentials do not independently establish the credentials of a separately launched scheduled task.

### Inspect File Ownership and Numeric Permissions

```bash
stat -c '%A %a %U:%G %n' /home/labadmin/support-lab/cron-test.log
```

Displays:

- Symbolic permissions.
- Numeric permission mode.
- Owner.
- Group.
- File path.

This provides a more explicit representation of the numeric mode than ordinary `ls -l` output.

When the supplied path is a symbolic link, ordinary `ls -l` and GNU `stat` without dereferencing options normally describe the link itself.

The intended filesystem object should therefore be established before interpreting metadata or performing privileged changes.

### Inspect Destination Directory Permissions

```bash
ls -ld /home/labadmin/support-lab/
```

Displays the destination directory's metadata.

Directory permissions affect path traversal and operations involving directory entries.

A writable file may remain inaccessible if the invoking process cannot traverse the required directory path.

### Inspect Path Components

```bash
namei -l /home/labadmin/support-lab/cron-test.log
```

Displays available ownership and permission information for individual path components.

This can assist with identifying unexpected symbolic links and directory traversal restrictions.

Path inspection alone does not eliminate race conditions when another party can modify the relevant path.

### Inspect Extended ACLs

When the applicable utility is installed:

```bash
getfacl /home/labadmin/support-lab/cron-test.log
```

Displays applicable access ACL information.

Extended ACLs may influence effective permissions beyond a simplified interpretation of ordinary permission bits.

### Inspect Filesystem Attributes

```bash
lsattr /home/labadmin/support-lab/cron-test.log
```

May help identify immutable or append-only attributes on supported filesystems.

Not every filesystem supports the same attributes or reports them in the same manner.

### Inspect Filesystem and Mount Configuration

```bash
findmnt --target /home/labadmin/support-lab/cron-test.log
```

Helps identify the filesystem associated with the supplied path and its relevant mount configuration.

This may assist with investigating read-only mounts or unexpected filesystem conditions.

### Test Write Authorization

From the intended workload account:

```bash
test -w /home/labadmin/support-lab/cron-test.log
echo $?
```

An exit status of `0` indicates that the shell's write-access test succeeded.

A nonzero result indicates that the test did not establish write accessibility.

The `echo $?` command reports the exit status of the immediately preceding command.

The result must be interpreted according to the shell implementation, relevant process credentials, and applicable filesystem access controls.

A successful accessibility test does not guarantee that a subsequent write will succeed.

Filesystem capacity, changing permissions, path substitution, and other runtime conditions may still affect the actual operation.

### Inspect Recent Log Output

```bash
tail -n 5 /home/labadmin/support-lab/cron-test.log
```

Displays up to the final five lines of the file.

Comparing the relevant output before and after an expected scheduled execution can help establish whether new content appeared.

### Monitor Log Output

```bash
tail -f /home/labadmin/support-lab/cron-test.log
```

By default, GNU `tail -f` displays the final ten lines and follows subsequent additions.

The monitoring process can normally be stopped with `Ctrl+C` when running in the foreground.

Following an open file descriptor may not automatically follow a replacement file created during log rotation.

### Follow Output by Filename

```bash
tail -F /home/labadmin/support-lab/cron-test.log
```

GNU `tail -F` is equivalent to following by name with retry behavior.

This can be useful when a destination file is renamed, removed, or replaced during log rotation.

Neither monitoring command independently identifies the process responsible for new output.

### Inspect File Modification Metadata

```bash
stat /home/labadmin/support-lab/cron-test.log
```

Displays available file metadata, including timestamps and size.

Changes in size or modification time can support verification that the file was modified.

They do not independently identify the process or account responsible for the modification.

### Inspect Filesystem Capacity

```bash
df -h /home/labadmin/support-lab/
df -i /home/labadmin/support-lab/
```

The first command displays capacity information for the filesystem containing the supplied path using human-readable units.

It does not report the individual directory's storage consumption.

The second command displays inode usage information where supported.

Appending to an existing regular file does not ordinarily require allocating a new file inode.

However, inode exhaustion may prevent workloads from creating new output files, replacement logs, or temporary files.

Insufficient available data-block capacity may prevent an existing file from growing.

No filesystem capacity or inode exhaustion fault was established during INC-005.

### Inspect System Time

```bash
timedatectl status
```

Displays available system time, timezone, and synchronization information.

Incorrect time configuration or misunderstood scheduling intervals may affect expectations concerning when a scheduled task should execute.

No time-related fault was established during this incident.

---

## Confidentiality, Integrity & Availability

### Confidentiality

Scheduled tasks and application logs may contain sensitive operational information, including:

- User account identifiers.
- Internal file paths.
- Scheduled command arguments.
- Application configuration details.
- Authentication information.
- Credentials embedded in scripts or environment variables.
- Internal system identifiers.
- Application log contents.

The account names and paths included in this report represent the controlled homelab environment.

The test string `verification entry` does not contain sensitive operational information.

No passwords, private keys, authentication tokens, or sensitive production log contents are reproduced in this Markdown.

Crontab entries, journal output, scripts, and application logs should be reviewed for sensitive information before external publication.

#### Log File Read Permissions

The documented ordinary permission mode was:

```text
0644
```

This mode grants ordinary read access through the owner, group, and other classes.

Actual access also depends on directory traversal permissions, extended ACLs, mandatory access controls, and other applicable restrictions.

The ownership correction restored the intended account's ordinary write access without granting additional group or other write permission.

However, mode `0644` may be inappropriate for logs containing sensitive information.

Potential alternatives include:

| Mode | Potential Application |
|---|---|
| `0600` | Owner-only ordinary read and write access |
| `0640` | Owner read/write and authorized group read access |
| `0644` | Owner read/write with broader ordinary read access |

The appropriate mode depends on the intended workload and authorized consumers.

These alternatives represent supplementary security considerations rather than additional hardening implemented during INC-005.

### Integrity

The corrective actions addressed the identified scheduler and filesystem conditions.

Cron was started and enabled.

The destination file was assigned to the intended owner and group, and its intended ordinary permission mode was established.

Relevant integrity practices include:

- Confirm the intended scheduled task and execution identity.
- Establish authorization before restoring a previously inactive scheduler.
- Review existing scheduled workloads where appropriate.
- Preserve unrelated scheduled tasks and configuration.
- Verify the intended filesystem object before changing ownership.
- Avoid unnecessary privilege escalation.
- Preserve existing log contents.
- Verify each corrected component independently.

#### Scheduled Task Integrity

A scheduler may execute commands automatically without direct interactive supervision.

The integrity of scheduled commands, scripts, configuration files, and executable paths is therefore important.

An inactive or disabled scheduler may have been intentionally configured that way for maintenance, security containment, or another authorized operational requirement.

Restoring cron can permit other installed scheduled workloads to execute when their scheduling conditions are met.

Existing scheduled tasks should therefore be reviewed when the reason for a scheduler shutdown is unknown and the operational circumstances require it.

Scheduled commands should reference appropriately trusted executable paths.

Scripts and executable search paths that are writable by unauthorized users may introduce command substitution, integrity, or privilege-related risks.

The initiating event behind the cron state was not established during INC-005.

No scheduled command or crontab modification was documented.

#### File Ownership Integrity

The ownership correction transferred ordinary owner-class control of the file to `labadmin`.

This was consistent with the documented intended workload account.

However, ordinary owner write access is not equivalent to append-only authorization.

The account may also be able to overwrite or truncate the file, subject to applicable restrictions.

The file owner can ordinarily modify its permission configuration, subject to additional security controls.

The suitability of workload-owned logs depends on the intended integrity, retention, and audit requirements.

Security-sensitive audit logs may require a different ownership model, restricted modification privileges, or protected external log storage.

No append-only configuration, protected audit storage, or external log collection was implemented during INC-005.

#### Privileged File Modification

Administrative ownership and permission changes should target the intended filesystem object.

Unexpected symbolic links, path substitution, or changes made by other users can affect the target of privileged operations.

GNU `chown` normally dereferences symbolic links unless applicable options request otherwise.

GNU `chmod` normally follows a symbolic link supplied directly as a command-line operand and modifies the referenced object's permissions.

Recursive operations and command-specific options may have different behavior.

Administrators should inspect the intended file identity and path components before performing privileged changes.

Inspection alone does not eliminate race conditions when another party can subsequently modify the relevant path.

Ownership and permission changes should also account for applicable ACLs, special permission bits, and file capabilities.

No symbolic-link attack, resource substitution, or unauthorized modification was established during this incident.

#### Verification Data Integrity

The manual append introduced the following test content into the destination file:

```text
verification entry
```

This was a controlled verification entry rather than an automatically generated application or scheduler record.

Test entries should be clearly distinguished from genuine workload-generated records.

In operational environments, writing test data into an existing application or audit log should be authorized and should not compromise the reliability of the retained evidence.

No removal of the verification entry is documented during INC-005.

### Availability

The incident affected the intended scheduled logging workflow.

Cron inactivity prevented new task launches through the inactive scheduler.

The disabled state affected the intended ordinary startup configuration.

Incorrect destination ownership affected the intended workload account's ordinary write authorization.

The documented corrective actions restored scheduler activity and enablement and allowed the tested manual append to succeed.

Relevant availability practices include:

- Verify service activity separately from enablement.
- Confirm that the intended scheduled task exists.
- Verify the configured execution identity.
- Confirm destination accessibility.
- Preserve access required by other authorized consumers.
- Monitor scheduled output for expected updates.
- Investigate missing output even when the scheduler is active.
- Monitor filesystem capacity and inode availability where applicable.
- Consider log growth, retention, and rotation requirements.
- Verify automatic execution following remediation.

#### Missed Scheduled Executions

Ordinary cron scheduling does not generally replay every execution missed while the scheduler was unavailable.

Some workloads may require separate recovery procedures for missed work.

Other scheduling mechanisms may provide different catch-up behavior depending on their configuration.

Restoring cron availability does not independently establish that previously missed work was recovered.

No missed-task recovery procedure was documented during INC-005.

#### Log Rotation and Ownership

Log rotation may rename an existing file and create a replacement destination.

The ownership and permission configuration of a newly created log may differ from that of the previous file if the rotation configuration or application behavior is inappropriate.

A recurring ownership problem may therefore require investigation of the process responsible for creating or replacing the log.

This is a supplementary troubleshooting consideration.

Log rotation was not established as the cause of the ownership mismatch during INC-005.

#### Scheduled Workload Reliability

Operationally important scheduled tasks may benefit from:

- Expected-output monitoring.
- Failure detection.
- Appropriate error logging.
- Failure notification.
- Runtime and overlap controls.
- Storage and retention management.

These measures can help detect failures that service-state inspection alone would not identify.

No automated monitoring, failure notification, or log rotation implementation was documented during this incident.

### Supplementary Change & Recovery Considerations

The corrective actions affected separate infrastructure components.

Reversing the cron service restoration could interrupt other scheduled workloads.

Reversing the ownership correction could recreate the destination authorization failure or affect other authorized consumers.

Any rollback should account for:

- Current service activity and enablement.
- Other scheduled workloads.
- Intended startup requirements.
- Current file identity, ownership, and permissions.
- Extended ACLs and other security metadata where applicable.
- Existing log contents.
- Intervening authorized changes.
- Dependencies on the restored functionality.

No rollback operation was documented during INC-005.

These considerations represent supplementary operational guidance rather than additional implemented controls.

---

## Key Findings

- A scheduled logging workflow depends on scheduler availability, task configuration, execution identity, and destination accessibility.
- Cron activity and enablement are separate systemd conditions.
- An inactive scheduler and a disabled scheduler configuration represent different operational problems.
- A disabled service is not necessarily prohibited from starting.
- An enabled service is not guaranteed to start successfully during a future boot.
- An active scheduler does not establish successful execution of a particular scheduled task.
- Correct ordinary permission bits do not guarantee appropriate access when file ownership is incorrect.
- Mode `0644` grants ordinary write permission only through the owner class.
- Both the group and other classes lack ordinary write permission under mode `0644`.
- Correcting ownership can restore required access without expanding ordinary permission bits.
- Ownership and permission changes may affect additional security metadata.
- Running a workload as root is not an appropriate default solution to an authorization problem.
- Manual output generation and automatic scheduled execution are distinct verification activities.
- File metadata changes alone do not establish which process generated output.
- Missed scheduled executions are not necessarily replayed when cron restarts.
- Complete workflow recovery requires verification of the intended automatic operation.
- Incident closure must reflect the actual verification scope.

## Technical Skills Demonstrated

### Linux Service Administration

- Cron service activity inspection
- Systemd enablement inspection
- Service restoration
- Service startup configuration
- Post-resolution service-state verification

### Linux Filesystem Administration

- File ownership inspection
- Numeric permission interpretation
- Owner, group, and other permission analysis
- Targeted ownership correction
- Explicit permission configuration
- Manual file modification testing

### Scheduled Task Troubleshooting

- Scheduler availability analysis
- Scheduled workload dependency identification
- Output destination troubleshooting
- Component-level verification

### Troubleshooting & Incident Handling

- Independent incident investigation
- Independent technical decision-making
- Multi-fault troubleshooting
- Technical fault isolation
- Root cause analysis
- Dependency-based troubleshooting
- Independent corrective action selection
- Targeted remediation
- Component-level functional verification
- Evidence-based incident documentation
- Identification of verification boundaries

### Related Security & Operational Knowledge

- Least-privilege principles
- Authorization-aware remediation
- Scheduled workload integrity
- Log confidentiality and integrity considerations
- Recognition of end-to-end verification requirements
- Change-management and recovery considerations

The related security and operational knowledge reflects technical interpretation and supplementary guidance.

It does not imply that every discussed security control was implemented during the incident.

## Professional Relevance

Scheduled tasks are commonly used in Linux environments to support application maintenance, reporting, monitoring scripts, backup workflows, data processing, and routine infrastructure administration.

A scheduled workload may fail even when the scheduler itself appears healthy.

Failures can originate from the scheduled command, execution environment, process identity, filesystem authorization, storage capacity, or other dependencies.

INC-005 demonstrates the ability to independently investigate a multi-fault Linux incident, identify contributing infrastructure conditions, select appropriate corrective actions, and verify restored functionality within the documented testing scope.

The incident also demonstrates the importance of investigating workload dependencies rather than assuming that restoration of the initial failed component resolves every associated problem.

The troubleshooting techniques are relevant to responsibilities commonly associated with:

- Linux Support Engineer
- Technical Support Engineer
- Application Support Analyst
- Network Operations Center (NOC) Technician
- Linux Web Hosting Support
- IT Infrastructure Support
- Junior Linux System Administrator

## Documentation & Evidence

### Primary Incident Reference

| Reference Attribute | Details |
|---|---|
| Source document | `(DailyReview)Lab-1 Troubleshooting-Scenarios-Portfolio-REVISED.docx` |
| Incident reference | Ticket #005 |
| Original incident title | Scheduled Log Update Failure |
| Recorded completion date | September 2, 2026 |
| Completion method | Independent practical troubleshooting |
| Evidence type | Written troubleshooting record |

This incident belongs to the independently completed Homelab 1 troubleshooting ticket collection.

It is separate from the guided practice exercises documented elsewhere in the repository.

### Documented Scheduler Evidence

The incident record includes:

- Initial cron activity inspection.
- Recorded `inactive` result.
- Initial cron enablement inspection.
- Recorded `disabled` result.
- Cron service start command.
- Cron service enable command.
- Post-resolution activity inspection.
- Recorded `active` result.
- Post-resolution enablement inspection.
- Recorded `enabled` result.
- Final service-state inspection.

### Documented Filesystem Evidence

The incident record includes:

- Inspection of the destination log file.
- Initial ownership of `root:root`.
- Initial numeric permission mode of `0644`.
- Identification of insufficient ordinary write access for `labadmin`.
- Ownership correction to `labadmin:labadmin`.
- Explicit configuration of mode `0644`.
- Post-resolution file metadata inspection.
- Manual append verification command.
- File content inspection command.
- Reported successful output modification.

### Evidence Attribution

This report distinguishes between:

- Independently completed practical troubleshooting activities.
- Recorded diagnostic findings and command results.
- Documented corrective commands.
- Reported functional verification.
- Derived symbolic permission representations.
- Expected post-resolution file metadata.
- Broader Homelab 1 environment information.
- Conceptual Mermaid diagrams.
- Supplementary diagnostic commands.
- Supplementary operational recommendations.

Complete raw terminal transcripts and dedicated screenshots are not reproduced in this Markdown.

The conceptual diagrams represent troubleshooting architecture and methodology rather than captured system execution traces.

The original record does not independently establish automatic execution of the scheduled task following remediation.

The manually generated verification entry is not presented as automatic cron output.

## Incident Scope & Limitations

The independently completed practical scope included:

- Inspection of cron activity and enablement.
- Identification of inactive and disabled cron states.
- Starting and enabling cron.
- Verification of active and enabled states.
- Destination file ownership inspection.
- Numeric permission interpretation.
- Identification of the intended account's ordinary write-access restriction.
- File ownership correction.
- Explicit permission configuration.
- Post-resolution file metadata inspection.
- Reported successful manual output modification.
- File content inspection.

The following activities or outcomes are not claimed as completed or established within INC-005:

- Identification of the initiating events behind the service and ownership conditions.
- Cron package reinstallation.
- Cron service configuration file modification.
- Service masking or unmasking.
- Creation or modification of the original scheduled task.
- Independent verification of the original crontab entry.
- Independent verification of the exact execution interval.
- Independently captured scheduled process credentials.
- Independently captured manual verification process credentials.
- Complete literal post-resolution file metadata.
- Automatic execution of the original scheduled task following remediation.
- Successful scheduled command completion.
- Recovery of missed scheduled executions.
- Successful post-reboot service activation.
- Extended ACL implementation.
- Filesystem attribute modification.
- Filesystem capacity remediation.
- Inode exhaustion remediation.
- Log rotation configuration.
- Automated failure monitoring or notification.
- Service or permission rollback testing.

The exact fault-injection procedures are not established in the retained incident record.

The investigation, diagnosis, corrective actions, and documented verification activities were completed independently within a controlled homelab environment.

The incident is distinct from the guided practice scenarios and does not represent a customer or production incident.

Independent completion does not change the documented technical verification boundaries.

## Final Incident Status

### Scheduler Recovery

| Resolution Attribute | Final Result |
|---|---|
| Initial activity state | `inactive` |
| Initial enablement state | `disabled` |
| Corrective action | Start and enable cron |
| Verified activity state | `active` |
| Verified enablement state | `enabled` |
| Post-reboot verification | Not established |
| Final status | Scheduler activity and enablement restored |

### Destination File Recovery

| Resolution Attribute | Final Result |
|---|---|
| Initial ownership | `root:root` |
| Initial numeric mode | `0644` |
| Corrective action | Correct ownership and establish mode `0644` |
| Expected final ownership | `labadmin:labadmin` |
| Expected final numeric mode | `0644` |
| Manual file append | Reported successful |
| Exact verification process identity | Not independently established |
| Final status | Tested destination write operation restored |

### Overall Resolution

The independently conducted investigation identified and addressed separate scheduler and filesystem conditions affecting the intended scheduled logging workflow.

Cron was restored to an active and enabled state.

The destination file ownership was corrected to match the intended workload account.

The destination subsequently accepted manually generated output.

These results establish recovery of the tested scheduler configuration and destination write operation.

The retained verification procedure does not independently establish successful automatic execution of the original scheduled task.

**Completion classification: Independently completed homelab troubleshooting ticket.**

**Final status: Identified scheduler and file authorization faults corrected. Cron activity, enablement, and manual destination write operation verified. Automatic scheduled execution remains unverified in the retained incident record.**

---

## Related Documentation

- [Scheduled Task Administration](../../02-system-administration/scheduled-task-administration.md)
- [Process & Service Management](../../02-system-administration/process-and-service-management.md)
- [Users, Groups & Permissions](../../02-system-administration/users-groups-and-permissions.md)
- [Logging & Log Analysis](../../02-system-administration/logging-and-log-analysis.md)
- [Package & File Management](../../02-system-administration/package-and-file-management.md)
- [Storage & Filesystem Management](../../02-system-administration/storage-and-filesystem-management.md)
- [INC-002 — Shared File Permission Failure](INC-002-shared-file-permission-failure.md)
- [INC-003 — Scheduled Task Failure](INC-003-scheduled-task-failure.md)
- [INC-004 — Multi-Fault SSH & Shared File Incident](INC-004-ssh-and-shared-file-failure.md)
