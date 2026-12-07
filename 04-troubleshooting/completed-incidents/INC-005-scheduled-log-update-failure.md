# INC-005 — Scheduled Log Update Failure

## 1. Incident Overview

| Attribute | Details |
|---|---|
| Ticket ID | INC-005 |
| Incident | Scheduled Log Update Failure |
| Project | Homelab 1 — Ubuntu Server & Remote Administration |
| Completion date | September 2, 2026 |
| Classification | Independently completed troubleshooting ticket |
| Environment | Controlled Linux homelab |
| Affected system | Ubuntu-Server01 |
| Reporting administrator | labadmin |
| Affected components | Cron scheduler and destination log file |
| Technical categories | Service management, task scheduling, and filesystem access control |
| Root cause #1 | Inactive cron service |
| Additional scheduler finding | Cron disabled for startup |
| Root cause #2 | Incorrect file ownership preventing intended write access |
| Resolution | Restore cron activity and enablement, then correct file ownership and permissions |
| Status | Completed — Both identified faults corrected and manual output verified; automatic scheduled execution not independently established |

This ticket demonstrates independent troubleshooting of a multi-component Linux workflow involving scheduled-task execution, systemd service management, filesystem ownership, permission analysis, targeted remediation, and functional verification.

The incident was completed within a controlled homelab environment rather than a production system.

---

## 2. Reported Issue

The administrator `labadmin` reported that a scheduled task on Ubuntu-Server01 should periodically append output to the following log file:

```text
/home/labadmin/support-lab/cron-test.log
```

The log file was no longer receiving its expected new entries.

The affected workflow depended on two essential components:

1. The cron scheduler had to be available to execute the scheduled task.
2. The destination log file had to accept output from the intended execution context.

Restoring only one component would not necessarily restore the complete workflow.

### Troubleshooting Objectives

- Investigate the missing scheduled output.
- Inspect cron's current runtime state.
- Inspect cron's startup enablement.
- Restore scheduler availability.
- Retest the affected workflow.
- Continue investigating the destination file if the problem persists.
- Inspect file ownership and permission bits.
- Determine why the intended user lacks write access.
- Restore the required access without granting broad write permissions.
- Verify scheduler activity and enablement.
- Verify that the destination accepts new output.
- Distinguish manual output verification from automatic scheduled execution.

---

## 3. Lab Environment

### Infrastructure

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 |
| Hypervisor | Oracle VirtualBox |
| Guest operating system | Ubuntu Server 24.04 LTS |
| Virtual machine | Ubuntu-Server01 |
| Hostname | ubuntu-server01 |
| Service manager | systemd |
| Task scheduler | cron |
| Administrative account | labadmin |

The infrastructure details provide context from the foundational homelab environment.

This incident focused on local Linux scheduling and filesystem access rather than network connectivity.

### Scheduled Workflow

| Component | Configuration |
|---|---|
| Scheduler service | cron.service |
| Intended behavior | Periodically append output to a log file |
| Destination | /home/labadmin/support-lab/cron-test.log |
| Intended file owner | labadmin |
| Initial file owner | root |
| Initial file group | root |
| Initial file mode | 0644 |
| Intended corrected ownership | labadmin:labadmin |
| Intended corrected file mode | 0644 |

### Execution Context

| Identity | Evidence |
|---|---|
| Reporting administrator | labadmin |
| Intended file owner and user | labadmin |
| Actual scheduled-process credentials | Not independently retained |
| Actual manual verification credentials | Not independently retained |

The original incident identifies the expected periodic logging behavior and intended file access.

It does not retain the exact installed crontab entry, execution interval, scheduled command, or independently captured scheduled-process credentials.

The foundational cron exercise used a scheduled date command, but that separate exercise does not establish the exact workload configuration during INC-005.

---

## 4. Technologies & Tools

| Technology or tool | Purpose |
|---|---|
| Ubuntu Server | Affected Linux operating system |
| Oracle VirtualBox | Virtualized lab infrastructure |
| systemd | Linux service management |
| systemctl | Inspect and modify service activity and enablement |
| cron | Time-based task scheduling |
| Linux filesystem | Destination file storage |
| Linux users and groups | Ownership and authorization |
| Linux permission bits | Determine applicable file access |
| ls | Inspect file ownership and permissions |
| chown | Correct file ownership and group assignment |
| chmod | Configure file permission bits |
| echo | Generate manual verification content |
| Shell redirection | Append output to the destination file |
| cat | Inspect resulting file contents |
| sudo | Execute authorized administrative operations |

---

## 5. Troubleshooting Methodology

The investigation treated the incident as a workflow involving both task scheduling and destination-file authorization.

```mermaid
flowchart TD
    A["Scheduled log not updating"] --> B["Investigate scheduler"]
    B --> C["Cron inactive and disabled"]
    C --> D["Start and enable cron"]
    D --> E["Verify scheduler state"]
    E --> F["Retest affected workflow"]
    F --> G["Destination still cannot accept intended output"]
    G --> H["Inspect ownership and permissions"]
    H --> I["Identify missing intended write access"]
    I --> J["Correct ownership and permissions"]
    J --> K["Verify manual append"]
    K --> L["Inspect resulting content"]
    L --> M["Recheck cron state"]
    M --> N["Document verified results and remaining validation"]
```

### Workflow Dependencies

| Component | Required condition |
|---|---|
| Scheduler | Available to launch scheduled tasks |
| Startup configuration | Configured according to intended operational requirements |
| Task definition | Correctly installed and scheduled |
| Execution context | Appropriate user and environment |
| Command or script | Available and able to execute |
| Destination path | Accessible |
| Destination file | Writable by the intended execution context |
| Functional verification | Expected output generated through the intended workflow |

The original incident established problems involving scheduler availability, startup configuration, and destination-file authorization.

The remaining workflow dependencies provide supplementary troubleshooting context rather than additional confirmed faults.

### Investigation Strategy

The original troubleshooting methodology describes:

1. Confirming the missing scheduled output.
2. Investigating cron's service and startup state.
3. Considering process, service, and log information.
4. Restoring the scheduler.
5. Retesting the workflow.
6. Continuing the investigation when the destination still cannot accept output.
7. Inspecting destination-file ownership and permissions.
8. Applying the required correction.
9. Verifying the resulting output and scheduler state.

The retained command evidence establishes the service-state checks, corrective commands, file inspection, ownership and permission changes, and manual output verification.

Separate process inspection and journal command outputs were not retained for this ticket.

---

## 6. Issue 1 — Cron Service Unavailable

### Step 1 — Inspect Cron Runtime Activity

The original incident record documents:

```bash
systemctl is-active cron
```

Documented result:

```text
inactive
```

The cron service was not active.

An inactive cron service cannot launch new scheduled tasks through that service while it remains unavailable.

This finding explained why the expected cron-dependent workflow could not operate normally.

### Step 2 — Inspect Cron Startup Enablement

The original incident record documents:

```bash
systemctl is-enabled cron
```

Documented result:

```text
disabled
```

The cron service was disabled for its normal startup configuration.

This represented a separate configuration deficiency because the intended operational requirement was for cron to be available automatically through the applicable startup configuration.

### Runtime Activity vs. Startup Enablement

| State | Meaning |
|---|---|
| Active | The unit is currently active. |
| Inactive | The unit is currently inactive. |
| Enabled | The unit has applicable enablement links or configuration. |
| Disabled | The unit is not enabled through its normal installation configuration. |
| Failed | The unit entered a failure state. |
| Masked | Unit activation is blocked by masking, including ordinary manual and dependency-triggered activation. |

Runtime activity and startup enablement are separate conditions.

A disabled service may still be started manually or through applicable dependencies and other activation mechanisms.

An enabled service is not necessarily running.

Enablement alone does not guarantee successful service activation during a future boot.

Masking does not necessarily stop an already-running unit.

No masked cron unit was identified during INC-005.

### Scheduler Investigation Summary

| Investigation area | Documented finding |
|---|---|
| Cron runtime activity | Inactive |
| Cron startup enablement | Disabled |
| Ability to launch new cron tasks | Unavailable while the service remained inactive |
| Intended startup configuration | Not satisfied |
| Underlying event responsible | Not established |

### Confirmed Immediate Technical Cause

Cron was inactive, preventing the scheduler from launching new tasks through its normal service operation.

The disabled enablement state represented an additional startup configuration deficiency.

---

## 7. Resolution #1 — Restore Cron

The original incident record documents the following corrective commands:

```bash
sudo systemctl start cron
sudo systemctl enable cron
```

### Step 1 — Start the Cron Service

```bash
sudo systemctl start cron
```

This requests activation of the cron service.

Starting the service addresses its current runtime availability.

It does not independently modify startup enablement.

### Step 2 — Enable the Cron Service

```bash
sudo systemctl enable cron
```

This configures the unit's applicable enablement links according to its installation configuration.

Enabling the service addresses the intended automatic startup configuration.

Without an additional activation operation, `systemctl enable` does not necessarily start an inactive service.

### Corrective Action Summary

| Corrective command | Objective |
|---|---|
| `sudo systemctl start cron` | Restore current scheduler activity. |
| `sudo systemctl enable cron` | Restore intended startup enablement. |

The original two-command sequence is preserved.

A supplementary equivalent administrative operation in an appropriate environment is:

```bash
sudo systemctl enable --now cron
```

The combined command requests enablement and immediate activation.

It is provided as a technical reference rather than a command confirmed as executed during INC-005.

### Step 3 — Verify Cron Runtime Activity

The original incident record documents:

```bash
systemctl is-active cron
```

Documented result:

```text
active
```

### Step 4 — Verify Cron Startup Enablement

The original incident record documents:

```bash
systemctl is-enabled cron
```

Documented result:

```text
enabled
```

### Scheduler State Transformation

```mermaid
flowchart LR
    A["Cron inactive and disabled"] --> B["Start cron"]
    B --> C["Enable cron"]
    C --> D["Verify active state"]
    D --> E["Verify enabled state"]
    E --> F["Scheduler state restored"]
    F --> G["Retest affected workflow"]
```

### Scheduler Verification Summary

| Verification area | Before | After |
|---|---|---|
| Runtime activity | Inactive | Active |
| Startup enablement | Disabled | Enabled |

The original incident confirms that cron returned active and enabled.

### Step 5 — Retest the Workflow

After restoring cron, the original troubleshooting narrative records an intermediate workflow retest.

The destination still could not accept the intended output.

The exact retest command and resulting error were not retained.

Rather than assuming that restoring cron resolved the complete incident, the investigation continued to the destination file.

---

## 8. Issue 2 — Incorrect Log File Ownership

### Step 1 — Continue Investigating the Destination

The intermediate workflow retest indicated that restoring scheduler activity alone was insufficient.

The investigation therefore examined the destination file's ownership and permissions.

A separate automatic execution attempt and its exact failure output were not retained.

The documented file metadata independently established an access-control problem for the intended user.

### Step 2 — Inspect Destination File Metadata

The original incident record documents:

```bash
ls -l /home/labadmin/support-lab/cron-test.log
```

The documented findings were:

```text
Owner: root
Group: root
Mode: 0644
```

The complete original terminal output was not retained.

The equivalent basic symbolic permission representation is:

```text
-rw-r--r--
```

### Step 3 — Analyze File Ownership

| Attribute | Documented value |
|---|---|
| File owner | root |
| Assigned group | root |
| Intended user | labadmin |
| Numeric permissions | 0644 |
| Intended operation | Append output |

The file was located within `labadmin`'s home-directory hierarchy but was owned by `root`.

A file's location within a user's home directory does not automatically establish that the user owns the file or has permission to modify it.

The file's actual ownership and applicable access-control settings must be inspected.

### Step 4 — Analyze Permission Classes

| Permission class | Symbolic | Numeric | Basic permissions |
|---|---|---:|---|
| Owner | rw- | 6 | Read and write |
| Group | r-- | 4 | Read only |
| Other | r-- | 4 | Read only |

Under the documented basic permission model, `labadmin` was not the file owner.

The original incident identifies the other permission class as applicable to `labadmin`.

That class provided read access but not write access.

Even if the group permission class had applied, it also lacked write permission.

Consequently, the documented mode did not provide ordinary non-owner write access.

### Linux Permission Selection

Under the basic Linux discretionary access-control model:

1. The owner class applies when the process's filesystem UID matches the file owner.
2. Otherwise, the group class applies when the process's filesystem GID or a supplementary group matches the assigned file group.
3. If neither condition applies, the other class is evaluated.

The filesystem UID and GID ordinarily match the effective UID and GID.

The basic permission classes are not cumulative.

Extended ACLs, filesystem attributes, capabilities, mandatory access controls, and mount restrictions may affect access decisions in other environments.

### Ownership and Authorization Relationship

```mermaid
flowchart TD
    A["Intended user: labadmin"] --> B["Destination owned by root:root"]
    B --> C{"User matches file owner?"}
    C -->|No| D["Evaluate applicable non-owner class"]
    D --> E["Group and other permissions: r--"]
    E --> F["Write permission unavailable"]
    F --> G["Intended append denied under basic permissions"]
    C -->|Yes| H["Evaluate owner permissions"]
```

The diagram illustrates the basic permission model relevant to the incident.

It does not establish independently captured scheduled-process credentials.

### File Investigation Summary

| Investigation area | Documented finding |
|---|---|
| Destination file | /home/labadmin/support-lab/cron-test.log |
| File owner | root |
| Assigned group | root |
| Numeric mode | 0644 |
| Intended user | labadmin |
| Non-owner write permission | Absent |
| Required correction | Restore intended ownership and appropriate permissions |

### Confirmed Immediate Technical Cause

The destination file was owned by `root:root` and had permissions of `0644`.

The intended user lacked ordinary write access under the documented basic permission model.

The appropriate correction was to restore intended ownership rather than grant write access broadly.

---

## 9. Resolution #2 — Correct File Ownership and Permissions

The original incident record documents:

```bash
sudo chown labadmin:labadmin /home/labadmin/support-lab/cron-test.log
sudo chmod 644 /home/labadmin/support-lab/cron-test.log
```

### Step 1 — Correct File Ownership

```bash
sudo chown labadmin:labadmin /home/labadmin/support-lab/cron-test.log
```

#### Command Breakdown

| Component | Purpose |
|---|---|
| `sudo` | Execute an authorized administrative operation. |
| `chown` | Change file ownership. |
| `labadmin:labadmin` | Set the file owner and assigned group. |
| File path | Identify the affected destination file. |

This correction assigns the file to the intended user and group.

With the documented basic mode of `0644`, the owner permission class provides read and write access.

Changing ownership therefore addresses the intended user's access problem without granting write permission to group or other.

### Step 2 — Configure Appropriate Permissions

```bash
sudo chmod 644 /home/labadmin/support-lab/cron-test.log
```

#### Command Breakdown

| Numeric value | Permission class | Permissions |
|---|---|---|
| 6 | Owner | Read and write |
| 4 | Group | Read only |
| 4 | Other | Read only |

The original file mode was already documented as `0644`.

The `chmod` operation explicitly established the intended basic permission configuration.

The ownership correction was the essential change that allowed the intended user to receive owner-class write permission.

The original two-command sequence is preserved.

### Ownership and Permission Transformation

Before correction:

```text
Owner: root
Group: root
Mode: 0644
```

Intended state after correction:

```text
Owner: labadmin
Group: labadmin
Mode: 0644
```

| Attribute | Before | Intended corrected state |
|---|---|---|
| File owner | root | labadmin |
| Assigned group | root | labadmin |
| Numeric mode | 0644 | 0644 |
| Owner permissions | rw- | rw- |
| Group permissions | r-- | r-- |
| Other permissions | r-- | r-- |
| Intended user's applicable class | Non-owner | Owner |
| Intended user's basic write access | Denied | Allowed |

```mermaid
flowchart LR
    A["root:root with mode 0644"] --> B["Change ownership to labadmin:labadmin"]
    B --> C["Establish mode 0644"]
    C --> D["labadmin receives owner permissions"]
    D --> E["Owner write permission available"]
    E --> F["Verify destination output"]
```

The corrected metadata state follows from the documented corrective commands.

A post-resolution metadata inspection was performed, but the complete literal output was not retained.

### Least-Privilege Rationale

The correction restored the intended user's ownership rather than expanding write access to unrelated users.

It did not require:

- Granting write permission to the other permission class.
- Granting group write permission.
- Assigning execute permissions to the log file.
- Recursively changing ownership of the home directory.
- Recursively changing directory permissions.
- Modifying unrelated application files.

Correcting ownership restored the intended user's basic write access without expanding the basic group or other permission bits.

However, write-access restoration and confidentiality are separate considerations.

Mode `0644` permits group and other read access at the file-permission level, subject to directory traversal and other access restrictions.

The suitability of these read permissions depends on the log's sensitivity and intended access policy.

Sensitive logs may require more restrictive permissions, such as `0600` or `0640`.

These alternative modes are supplementary examples rather than additional hardening performed during INC-005.

### Administrative Execution Context

The ownership and permission changes require appropriate authorization.

No broad permission expansion or unrelated ownership modification was documented.

---

## 10. Post-Resolution Verification

The original incident record retains five verification commands following the file ownership and permission corrections.

### Step 1 — Inspect Corrected File Metadata

```bash
ls -l /home/labadmin/support-lab/cron-test.log
```

This command inspects the file's:

- Type.
- Symbolic permission bits.
- Owner.
- Assigned group.
- Size.
- Modification timestamp.
- Name.

The intended corrected state was `labadmin:labadmin` with mode `0644`.

### Step 2 — Verify Manual File Modification

The original incident record documents:

```bash
echo "verification entry" >> /home/labadmin/support-lab/cron-test.log
```

The command manually appends the following text:

```text
verification entry
```

The original incident reports that the destination accepted new output.

### Shell Redirection

| Component | Purpose |
|---|---|
| `echo` | Generate text output. |
| `"verification entry"` | Specify the controlled test content. |
| `>>` | Open the destination for append operations. |
| Destination path | Identify the affected log file. |

The shell performs the redirection using its applicable security credentials.

The successful append is consistent with the intended ownership correction.

However, the original record does not independently capture the credentials of the process that performed the manual verification.

The successful operation is therefore retained as documented without assigning unsupported execution-context evidence.

### Step 3 — Inspect Resulting File Contents

```bash
cat /home/labadmin/support-lab/cron-test.log
```

This command displays the file's contents.

The original verification narrative reports that the destination accepted new output.

The manually generated verification entry must not be attributed to automatic cron execution.

### Step 4 — Recheck Cron Runtime Activity

```bash
systemctl is-active cron
```

The original final verification reports that cron was operational.

### Step 5 — Recheck Cron Startup Enablement

```bash
systemctl is-enabled cron
```

The original final verification reports that cron was configured for startup.

### Verification Summary

| Verification objective | Result |
|---|---|
| Inspect corrected file metadata | Completed |
| Manually append verification content | Reported successful |
| Inspect resulting file contents | Completed |
| Recheck cron runtime activity | Completed |
| Recheck cron startup enablement | Completed |

The documented verification establishes restored scheduler state and successful manual destination modification.

The distinction between manual and automatic execution is addressed in Section 11.

---

## 11. Manual Verification vs. Automatic Scheduled Execution

A successful manual write and a healthy scheduler are important verification results.

However, they do not independently establish that the original scheduled task executes successfully.

### Manual Verification

The documented manual operation was:

```bash
echo "verification entry" >> /home/labadmin/support-lab/cron-test.log
```

This operation tests whether the destination accepts output under the credentials and conditions of the invoking shell.

It does not require cron to launch the command.

### Automatic Scheduled Execution

Complete scheduled-workflow verification would require evidence that:

- The intended task remains installed.
- The scheduled command is correct.
- The intended execution account is correct.
- The scheduled time is reached.
- The scheduler launches the task.
- The task executes successfully.
- The destination receives the expected output without manual generation.
- The observed output can be attributed to the intended scheduled task.

These additional verification results were not independently retained during INC-005.

### Verification Comparison

| Verification activity | What it establishes |
|---|---|
| `systemctl is-active cron` | Current scheduler activity |
| `systemctl is-enabled cron` | Scheduler enablement configuration |
| `ls -l` | File metadata at the time of inspection |
| Manual `echo` append | Destination accepts output under the tested execution context |
| `cat` | File contents can be inspected under the invoking context |
| Observe and correlate automatically generated output | Functional execution of the intended scheduled workload |
| Verify after reboot | Behavior following the tested reboot |

### Workflow Verification Model

```mermaid
flowchart TD
    A["Cron active and enabled"] --> B["Scheduler state verified"]
    C["Manual append succeeds"] --> D["Destination write operation verified"]
    B --> E["Identified component faults corrected"]
    D --> E
    E --> F{"Automatic scheduled output observed and correlated?"}
    F -->|Yes| G["End-to-end scheduled workflow verified"]
    F -->|No or not tested| H["Record remaining verification requirement"]
```

The original incident establishes successful component-level remediation and manual output verification.

The final automatic-execution branch represents supplementary verification guidance.

### Supplementary End-to-End Verification Procedure

For a comparable authorized environment:

1. Inspect the intended task definition.
2. Confirm the expected execution account.
3. Confirm the expected schedule.
4. Inspect the command, script, environment, and destination.
5. Identify the expected output format.
6. Record the destination's current contents or modification state.
7. Wait for an expected execution opportunity.
8. Inspect relevant scheduler invocation records.
9. Confirm that the expected new output appeared without manual generation.
10. Correlate the output format and timing with the intended scheduled task.
11. Consider whether another process could have generated the same output.

The observation period must account for the actual schedule.

A task should not be classified as failed merely because its expected execution time has not yet occurred.

A changed modification timestamp or newly appended line alone does not necessarily identify the process responsible.

Where practical, an authorized controlled test with distinguishable output can strengthen attribution.

The separate foundational cron exercise included automatic output verification.

That evidence does not establish automatic execution during INC-005.

---

## 12. Combined Root Cause Analysis & Before/After Comparison

### Root Cause Analysis

| Finding | Immediate technical cause | Effect |
|---|---|---|
| Scheduler unavailable | Cron inactive | Scheduler could not launch new tasks normally |
| Startup configuration deficiency | Cron disabled | Intended startup enablement was absent |
| Destination authorization failure | File owned by root:root with mode 0644 | Intended user lacked ordinary write access |

The incident involved two principal technical faults:

1. Scheduler unavailability.
2. Incorrect destination-file ownership.

Disabled startup enablement was an additional scheduler configuration deficiency.

The intermediate workflow retest demonstrated the importance of continuing the investigation after restoring the scheduler.

### Before & After Comparison

| Investigation area | Before resolution | After resolution |
|---|---|---|
| Cron activity | Inactive | Active |
| Cron enablement | Disabled | Enabled |
| File owner | root | labadmin — intended corrected state |
| Assigned group | root | labadmin — intended corrected state |
| File permissions | 0644 | 0644 — explicitly configured |
| Intended user write access | Absent under basic permissions | Restored by intended ownership correction |
| Manual destination modification | Write restriction identified | Reported successful |
| Automatic scheduled execution | Expected output missing | Not independently verified |

The documented corrections addressed both identified technical faults.

### Relationship to Previous Tickets

INC-002 demonstrated shared-file permission troubleshooting through correction of group write access.

INC-003 demonstrated scheduler activity, startup enablement, and scheduled-output investigation.

INC-004 demonstrated independent investigation of simultaneous SSH and shared-file faults.

INC-005 combines service management and filesystem authorization within one dependent workflow.

Unlike two unrelated symptoms, both identified faults affected components required by the expected scheduled logging operation.

---

## 13. Troubleshooting Decision Tree & Fast Reference

### Troubleshooting Decision Tree

```mermaid
flowchart TD
    A["Scheduled log output missing"] --> B["Inspect cron runtime state"]
    B --> C{"Cron active?"}
    C -->|No| D["Investigate and restore cron"]
    C -->|Yes| E["Inspect startup requirements"]
    D --> E
    E --> F{"Required enablement configured?"}
    F -->|No| G["Correct enablement when authorized"]
    F -->|Yes| H["Verify scheduler state"]
    G --> H
    H --> I["Retest affected workflow"]
    I --> J{"Expected output confirmed?"}
    J -->|Yes| K["Correlate output with intended task"]
    J -->|No| L["Inspect task definition and execution context"]
    L --> M["Inspect destination ownership and permissions"]
    M --> N{"Required write access available?"}
    N -->|No| O["Apply minimum appropriate correction"]
    N -->|Yes| P["Investigate other workflow dependencies"]
    O --> Q["Perform controlled manual verification"]
    P --> Q
    Q --> R{"Manual operation succeeds?"}
    R -->|No| M
    R -->|Yes| S["Verify expected automatic execution"]
    S --> T{"Automatic output confirmed and correlated?"}
    T -->|Yes| U["Complete workflow verified"]
    T -->|No or not tested| V["Document remaining verification requirement"]
    K --> T
```

The decision tree expands the original troubleshooting methodology.

The task-definition inspection and automatic-output correlation branches are supplementary guidance rather than additional completed actions established by the original incident.

### Fast Troubleshooting Sequence

```text
Scheduled output missing
Check cron activity
Check startup enablement
Restore scheduler state
Retest workflow
Inspect destination ownership
Inspect permission bits
Correct intended access
Verify manual output
Recheck scheduler state
Document remaining automatic verification
```

### Documented Initial Scheduler Inspection

```bash
systemctl is-active cron
systemctl is-enabled cron
```

### Documented Scheduler Correction

```bash
sudo systemctl start cron
sudo systemctl enable cron
```

### Documented Scheduler Verification

```bash
systemctl is-active cron
systemctl is-enabled cron
```

### Documented Intermediate Retest

The original troubleshooting narrative records that the workflow was retested after scheduler restoration.

The destination still could not accept the intended output.

The exact intermediate retest command and resulting error were not retained.

### Documented Destination Inspection

```bash
ls -l /home/labadmin/support-lab/cron-test.log
```

### Documented Ownership and Permission Correction

```bash
sudo chown labadmin:labadmin /home/labadmin/support-lab/cron-test.log
sudo chmod 644 /home/labadmin/support-lab/cron-test.log
```

### Documented Final Verification

```bash
ls -l /home/labadmin/support-lab/cron-test.log

echo "verification entry" >> /home/labadmin/support-lab/cron-test.log
cat /home/labadmin/support-lab/cron-test.log

systemctl is-active cron
systemctl is-enabled cron
```

The original command sequences are preserved.

These commands are specific to the documented homelab configuration.

Do not apply the corrective commands to unrelated services or files without verifying the intended configuration and authorization requirements.

---

## 14. Supplementary Diagnostic Commands

The following commands provide additional investigation options for comparable incidents.

They are supplementary references rather than additional commands confirmed as executed during INC-005.

### Inspect Detailed Cron Service State

```bash
systemctl status cron
```

This displays detailed information about the service, including its current state and available recent journal messages.

For selected unit properties:

```bash
systemctl show cron -p ActiveState -p SubState -p UnitFileState -p MainPID -p Result
```

These properties provide additional service-level diagnostic context.

### Inspect Cron Processes

```bash
pgrep -a cron
```

This searches for matching process names and displays matching process IDs and full command lines.

For an exact process-name match:

```bash
pgrep -ax cron
```

A running scheduler process does not independently establish successful execution of a specific scheduled workload.

### Inspect Cron Journal Entries

```bash
sudo journalctl -u cron -b
```

This inspects journal entries associated with the cron service during the current boot.

For recent entries:

```bash
sudo journalctl -u cron --since "15 minutes ago"
```

Logs may provide evidence of:

- Scheduler startup.
- Scheduler shutdown.
- Service failures.
- Scheduled command invocation.
- Relevant execution messages.

Available logging depends on system configuration, permissions, and retention.

A scheduler log showing that a command was launched does not necessarily establish that the command completed successfully or produced the expected output.

### Inspect the Current User's Crontab

```bash
crontab -l
```

This displays the invoking user's installed crontab when one exists.

An account without an installed crontab may receive a corresponding diagnostic message.

### Inspect the Intended User's Crontab

From an appropriately authorized administrative context:

```bash
sudo crontab -u labadmin -l
```

This displays the installed user crontab associated with `labadmin`, when available.

Individual user crontabs normally execute tasks under the account associated with the crontab.

The actual installed task definition must be inspected rather than inferred from the reporting user's identity or destination path.

### Inspect System-Wide Cron Configuration

```bash
cat /etc/crontab
ls -l /etc/cron.d/
```

System crontabs can explicitly specify the account used to execute a task.

These locations are relevant starting points but do not represent an exhaustive inventory of every scheduled workload.

Other scheduling mechanisms, including systemd timers and application-specific schedulers, may also exist.

### Inspect Systemd Timers

```bash
systemctl list-timers --all
```

This displays available systemd timer information.

It can help determine whether a workload uses systemd scheduling rather than cron.

No systemd timer fault was established during INC-005.

### Inspect Current Execution Credentials

```bash
whoami
id
```

These commands help identify the current user and applicable user and group credentials.

They can strengthen the evidence associated with a manual verification operation.

### Inspect Configured Account Information

```bash
id labadmin
getent passwd labadmin
getent group labadmin
```

These commands provide relevant account and group information.

Configured account membership and the credentials of an existing process may differ following account changes.

### Inspect Destination Metadata

```bash
ls -l /home/labadmin/support-lab/cron-test.log
```

For additional metadata:

```bash
stat /home/labadmin/support-lab/cron-test.log
```

For a concise ownership and permission summary:

```bash
stat -c '%A %a %U %G %n' /home/labadmin/support-lab/cron-test.log
```

For file size and modification time:

```bash
stat -c '%s %y %n' /home/labadmin/support-lab/cron-test.log
```

A modification timestamp can support output investigation.

It does not independently identify the process responsible for the modification.

### Inspect Parent Directory Permissions

```bash
ls -ld /home/labadmin/support-lab
namei -l /home/labadmin/support-lab/cron-test.log
```

These commands help investigate directory permissions and symbolic links along the destination path.

Appending to an existing file generally requires file write access and search permission through the relevant parent directories.

Creating a missing file generally requires write and search permissions on its containing directory.

### Inspect POSIX ACLs

```bash
getfacl /home/labadmin/support-lab/cron-test.log
```

This displays basic access-control information and applicable extended ACL entries.

When an extended ACL exists, its mask can restrict the effective permissions of named users, the owning group entry, and named group entries.

The owner and other ACL entries are not restricted by the ACL mask.

The availability of `getfacl` depends on the installed tools.

### Inspect Filesystem Attributes

```bash
lsattr /home/labadmin/support-lab/cron-test.log
```

Attributes such as immutable or append-only may affect permitted file modifications independently of ordinary permission bits.

Filesystem support for these attributes varies.

### Inspect Filesystem Mount Configuration

```bash
findmnt --target /home/labadmin/support-lab/cron-test.log
```

This identifies the filesystem containing the destination and provides relevant mount information.

A read-only filesystem can prevent ordinary modifications even when permission bits appear appropriate.

### Inspect Available Filesystem Capacity

```bash
df -h /home/labadmin/support-lab
df -i /home/labadmin/support-lab
```

These commands inspect filesystem block capacity and inode usage.

A full filesystem can prevent additional data from being written.

Inode exhaustion can prevent creation of new files even when block capacity remains available.

Appending to an existing file does not ordinarily require allocating a new inode for that file.

No storage-capacity or inode-exhaustion fault was established during INC-005.

### Inspect Recent Log Content

```bash
tail -n 10 /home/labadmin/support-lab/cron-test.log
```

This displays the final ten lines of the file.

### Monitor New Log Output

```bash
tail -f /home/labadmin/support-lab/cron-test.log
```

This follows additional output associated with the opened file.

For a log that may be replaced during rotation:

```bash
tail -F /home/labadmin/support-lab/cron-test.log
```

The `-F` option follows the file by name and retries when necessary.

Live monitoring can help observe output during an expected execution period.

### Correlate Scheduler Activity and Output

For a comparable scheduled workload, relevant investigation commands may include:

```bash
date
sudo journalctl -u cron --since "15 minutes ago"
stat -c '%s %y %n' /home/labadmin/support-lab/cron-test.log
tail -n 10 /home/labadmin/support-lab/cron-test.log
```

Compare:

- The expected execution time.
- The scheduler's recorded invocation.
- The destination modification time.
- The expected output format.
- The possibility of another process generating similar output.

These observations provide supporting evidence.

They do not necessarily establish definitive process attribution without additional correlation.

### Preliminary Write-Access Check

From the intended user's context:

```bash
test -w /home/labadmin/support-lab/cron-test.log && echo "Writable"
```

This provides a preliminary write-access check.

It does not replace a controlled functional test because additional restrictions or changing filesystem conditions may affect the actual operation.

---

## 15. Confidentiality, Integrity & Availability

### Confidentiality

Log files may contain sensitive operational or application information.

The documented permission correction established mode `0644`, which permits group and other read access at the file-permission level.

Actual access also depends on parent-directory permissions and other applicable access restrictions.

Correcting ownership restored intended write access without expanding the basic group or other permission bits.

However, the suitability of the existing read permissions depends on the log's sensitivity and intended access policy.

Before publishing additional evidence, review:

- Scheduled commands and scripts.
- Application log contents.
- User and group information.
- Authentication credentials.
- Environment variables.
- Sensitive filesystem paths.
- API tokens or other application secrets.

No passwords, tokens, or private keys are included in the documented incident-specific commands.

### Integrity

The incident demonstrates the importance of assigning files to the intended owner.

The ownership correction restored the intended user's basic ability to modify the destination without granting write access broadly.

The documented mode retained read-only group and other permission classes.

The manually appended verification entry was controlled test content.

It must not be represented as automatically generated application or scheduler output.

In production environments, verification should avoid introducing misleading records into sensitive operational, audit, or application logs.

### Availability

The incident involved two essential workflow components:

- Scheduler availability.
- Destination-file write access.

Starting cron restored its runtime activity.

Enabling cron restored the intended startup configuration.

Correcting destination ownership addressed the documented file authorization fault.

Complete automatic workflow availability requires the separate verification described in Section 11.

### Supplementary Scheduler Safeguards

Before starting or enabling a scheduler in a comparable environment:

- Confirm the intended service configuration.
- Review applicable scheduled workloads.
- Consider whether unexpected tasks may execute after restoration.
- Verify the intended execution accounts.
- Inspect potentially disruptive scheduled commands.
- Confirm the intended startup requirements.
- Verify the affected workload independently.

Starting a scheduler may allow installed tasks to execute when their schedules become due.

Standard cron should not be assumed to replay every execution missed while the service was inactive.

Missed-run behavior depends on the scheduling mechanism and configuration.

### Supplementary File Ownership Safeguards

Before modifying file ownership or permissions:

- Confirm the intended owner and assigned group.
- Verify the destination file's identity and type.
- Inspect applicable parent-directory permissions.
- Record the existing ownership and permissions.
- Inspect extended ACLs where applicable.
- Consider application-specific ownership requirements.
- Avoid unnecessary recursive changes.

Privileged ownership and permission changes must account for symbolic links and paths that another user can replace.

A file located within a user's home-directory hierarchy is not automatically safe for privileged modification.

Preliminary metadata inspection alone cannot eliminate path-replacement race conditions.

### Supplementary Rollback Considerations

A rollback procedure should preserve the original access-control state before applying changes.

Relevant information may include:

- Original owner.
- Original assigned group.
- Original permission bits.
- Extended ACLs.
- Relevant filesystem attributes.
- Application-specific access requirements.

Restoring the original `root:root` ownership in this incident would reintroduce the documented access problem under the basic permission model.

Stopping or disabling cron could also affect unrelated scheduled workloads.

Any rollback must therefore be authorized and evaluated against the intended operational requirements.

No rollback operation was documented during INC-005.

---

## 16. Technical Skills, Professional Relevance & Certification Connections

### Technical Skills Demonstrated

| Technical area | Demonstrated skill |
|---|---|
| Workflow troubleshooting | Investigating dependent components within one operational workflow |
| Multi-fault investigation | Continuing investigation after the first correction |
| Linux service management | Inspecting and restoring cron runtime activity |
| Startup configuration | Inspecting and restoring service enablement |
| Task scheduling | Investigating a cron-dependent workload |
| Filesystem administration | Inspecting file ownership and permissions |
| Ownership management | Assigning the intended owner and group |
| Permission analysis | Distinguishing owner and non-owner access |
| Least privilege | Restoring ownership rather than broadening write permissions |
| Shell operations | Generating and appending controlled test output |
| Functional verification | Verifying destination modification and scheduler state |
| Evidence integrity | Distinguishing manual verification from automatic execution |
| Incident documentation | Recording corrective actions, outcomes, and limitations |

### Professional Relevance

This ticket demonstrates practical troubleshooting skills relevant to:

- Linux support engineers.
- Technical support engineers.
- Application support analysts.
- Network Operations Center technicians and analysts.
- Infrastructure support technicians.
- Entry-level system administrators.

Scheduled workflows commonly depend on several components operating correctly together.

A healthy service does not guarantee that every workload associated with that service is functioning.

The incident demonstrates the importance of continuing an investigation after restoring one component and verifying the remaining dependencies.

### CompTIA A+

The incident reinforced structured troubleshooting principles:

- Identify the reported problem.
- Investigate related workflow components.
- Determine immediate technical causes.
- Implement targeted corrections.
- Retest after remediation.
- Continue investigating when additional faults remain.
- Document verified results.

### CompTIA Network+

The connection to networking was limited.

The identified faults involved local scheduler availability and filesystem authorization rather than a network connectivity failure.

The investigation demonstrates the importance of avoiding unnecessary network troubleshooting when the available evidence identifies local system faults.

### CompTIA Security+

The incident reinforced:

- Discretionary access control.
- User and group authorization.
- Least privilege.
- Appropriate file ownership.
- Permission-class analysis.
- Configuration integrity.
- Availability of required services.

The ownership correction restored intended write access rather than granting write permission to the other permission class.

The incident involved operational and access-control configuration problems rather than a confirmed cybersecurity attack.

### Linux Administration

Linux administration represents the strongest technical connection.

The investigation combined:

- Cron service management.
- Runtime activity inspection.
- Startup enablement.
- File ownership analysis.
- Permission-class analysis.
- Ownership correction.
- Permission configuration.
- Shell output redirection.
- Manual functional verification.

The principal documented commands were:

```bash
systemctl
ls
chown
chmod
echo
cat
```

---

## 17. Interview-Quality Response

I independently investigated a scheduled log update failure on an Ubuntu Server virtual machine.

The expected workflow depended on two components: the cron scheduler had to execute the scheduled task, and the destination log file had to accept its output.

I first inspected cron's runtime activity and startup enablement.

I found that cron was inactive and disabled. I started and enabled the service, then verified that it returned active and enabled.

After restoring the scheduler, I retested the workflow. The destination still could not accept the intended output, so I continued investigating rather than assuming the incident was resolved.

I found that the log file was owned by root:root with permissions of 0644.

The intended user, labadmin, lacked ordinary write access because the applicable non-owner permission class did not provide write permission.

I corrected the file ownership to labadmin:labadmin and established the intended mode of 0644.

The ownership correction restored the intended owner-class write access without granting broad write permissions to unrelated users.

I then performed a controlled manual append, inspected the resulting file contents, and rechecked cron's runtime and enablement states.

Both identified technical faults were corrected, and the destination accepted manually generated output.

The troubleshooting ticket was completed. However, the retained verification establishes successful manual file modification and restored scheduler state rather than independently confirmed automatic execution of the original scheduled task.

For complete end-to-end verification, I would also inspect the intended task definition, confirm its execution context, and correlate automatically generated output with the expected scheduled execution.

The main lesson was that restoring a scheduler does not guarantee that its workload succeeds. The execution context, destination permissions, and expected automatic output must also be verified.

---

## 18. Documentation & Evidence

### Primary Incident Reference

Original document title:

**Lab 1 — Troubleshooting Scenarios & Incident Reports**

Original source filename:

```text
(DailyReview)Lab-1 Troubleshooting-Scenarios-Portfolio-REVISED.docx
```

Original incident:

**Ticket #005 — Scheduled Log Update Failure**

Completion date:

**September 2, 2026**

Original completion classification:

**Completed**

The original troubleshooting decision tree concludes with a resolved outcome.

The revised documentation preserves that completion classification while distinguishing the verified component-level results from the remaining automatic-execution evidence limitation.

### Documented Scheduler Evidence

The original incident record retains:

- The reported missing scheduled log output.
- The workflow-based troubleshooting methodology.
- The initial cron activity inspection.
- The initial inactive result.
- The initial cron enablement inspection.
- The initial disabled result.
- The exact cron start command.
- The exact cron enable command.
- The post-resolution activity inspection.
- The post-resolution enablement inspection.
- Confirmation that cron returned active and enabled.
- The intermediate workflow retest described in the troubleshooting narrative.

### Documented File Authorization Evidence

The original incident record retains:

- The affected destination path.
- The initial file metadata inspection.
- Original root:root ownership.
- Original mode of 0644.
- Identification of missing intended write access.
- The exact ownership correction.
- The exact permission configuration command.
- The post-resolution metadata inspection.
- The manual append verification command.
- The content inspection command.
- Confirmation that the destination accepted new output.
- Final scheduler-state verification.

### Additional Original Documentation

The original source also retains:

- A troubleshooting decision tree.
- A fast troubleshooting sequence.
- An interview-quality explanation.
- Certification connections.
- The principal troubleshooting lesson.

### Evidence Attribution

The incident-specific commands and documented findings are derived from the original independent troubleshooting ticket.

The symbolic permission representation of `-rw-r--r--` is derived from the documented basic mode of `0644`.

The intended corrected metadata state follows from the documented ownership and permission commands.

The original document records summarized findings rather than complete terminal transcripts for every diagnostic operation.

Conceptual diagrams, expanded command explanations, supplementary diagnostic commands, security safeguards, and end-to-end verification guidance provide additional technical context.

They are not presented as separately retained terminal output or additional actions performed during the incident.

---

## 19. Final Incident Assessment

### Incident Scope & Limitations

The original incident establishes independent investigation and correction of two technical faults affecting a scheduled logging workflow.

The retained evidence does not establish:

#### Scheduler Evidence Limitations

- The exact installed crontab entry.
- The exact scheduled command or script.
- The original execution interval.
- Independently captured scheduled-process credentials.
- Complete cron process inspection output.
- Complete cron journal output.
- The underlying event responsible for cron becoming inactive.
- The underlying event responsible for cron becoming disabled.
- Successful automatic startup after a reboot.
- Successful automatic execution of the original scheduled task following remediation.
- Recovery of any previously missed scheduled executions.

#### Filesystem Evidence Limitations

- The complete initial file metadata output.
- The complete post-resolution file metadata output.
- The exact intermediate workflow retest command and resulting error.
- A separately retained automatic write failure following scheduler restoration.
- The underlying event responsible for incorrect file ownership.
- The exact administrative account-switching sequence.
- Independently captured credentials for the manual append operation.
- The complete resulting log contents.
- Extended ACL inspection or modification.
- Filesystem attribute inspection.

#### General Scope Limitations

- Production infrastructure administration.
- A confirmed cybersecurity incident.
- Network connectivity faults.
- Storage-capacity or inode-exhaustion faults.

These limitations preserve the distinction between documented troubleshooting outcomes and supplementary technical knowledge.

### Key Lesson

A scheduler can be healthy while its workload still fails because the destination is not writable.

Restoring scheduler activity is not equivalent to restoring the complete scheduled workflow.

Retesting after the first correction helps identify remaining faults.

The task definition, execution context, command behavior, destination authorization, and expected output must also be considered.

Manual output generation and automatic scheduled execution represent different verification objectives.

Each component should be verified independently before claiming complete workflow recovery.

### Final Incident Status

**Status: Completed — Both identified faults corrected and manual output verified. Automatic scheduled execution was not independently established in the retained evidence.**

| Resolution objective | Result |
|---|---|
| Identify missing scheduled output | Completed |
| Inspect cron runtime activity | Completed |
| Identify inactive cron service | Completed |
| Inspect cron startup enablement | Completed |
| Identify disabled enablement | Completed |
| Restore cron runtime activity | Completed |
| Restore cron startup enablement | Completed |
| Verify active scheduler state | Successful |
| Verify enabled scheduler state | Successful |
| Retest workflow after scheduler restoration | Documented |
| Continue investigation of remaining fault | Completed |
| Inspect destination ownership | Completed |
| Identify missing intended write access | Completed |
| Correct destination ownership | Completed |
| Establish intended file permissions | Completed |
| Perform manual append verification | Successful |
| Inspect resulting file contents | Completed |
| Recheck scheduler state | Completed |
| Verify automatic scheduled execution | Not independently established |
| Verify startup after reboot | Not established |
| Identify underlying events responsible for both faults | Not established |
| Correct both identified immediate technical faults | Completed |
| Original troubleshooting ticket | Completed |

This independently completed troubleshooting ticket demonstrates multi-component workflow investigation, Linux service management, startup configuration, filesystem authorization, targeted remediation, and evidence-aware functional verification.

---

## Related Documentation

- [Project Overview](../../README.md)
- [Scheduled Task Administration](../../02-system-administration/scheduled-task-administration.md)
- [Process & Service Management](../../02-system-administration/process-and-service-management.md)
- [Users, Groups & Permissions](../../02-system-administration/users-groups-and-permissions.md)
- [Logging & Log Analysis](../../02-system-administration/logging-and-log-analysis.md)
- [Package & File Management](../../02-system-administration/package-and-file-management.md)
- [Storage & Filesystem Management](../../02-system-administration/storage-and-filesystem-management.md)
- [Troubleshooting Portfolio](../README.md)
- [Guided Practice Scenarios](../guided-practice/README.md)
- [INC-002 — Shared File Permission Failure](INC-002-shared-file-permission-failure.md)
- [INC-003 — Scheduled Task Failure](INC-003-scheduled-task-failure.md)
- [INC-004 — SSH & Shared File Failure](INC-004-ssh-and-shared-file-failure.md)
- [INC-006 — Application Logging Failure](INC-006-application-logging-failure.md)
- [Linux Command Reference](../../documentation/command-reference.md)
- [Linux Troubleshooting Methodology](../../documentation/troubleshooting-methodology.md)
