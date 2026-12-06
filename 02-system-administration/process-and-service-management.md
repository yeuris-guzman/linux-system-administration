
# Linux Process & Service Management

## Overview

A hands-on Linux system administration and troubleshooting exercise focused on process identification, resource monitoring, shell job control, signal-based process termination, systemd service administration, and journal-based investigation.

The foundational exercises used temporary sleep processes to demonstrate process control and the OpenSSH service to demonstrate service-state inspection, controlled service shutdown, recovery, and verification.

The troubleshooting approach emphasized identifying affected components, collecting diagnostic evidence, understanding observed behavior, implementing targeted corrective actions, and verifying recovery.

These activities established practical administration skills applicable to Linux support, infrastructure troubleshooting, application support, and service availability investigations.

## Administration Objectives

- Identify and inspect running Linux processes.
- Interpret process identifiers, ownership, states, and resource utilization.
- Filter process information using command pipelines.
- Identify processes using name-based matching.
- Monitor CPU, memory, swap, and system load.
- Manage foreground, suspended, and background shell jobs.
- Distinguish shell job identifiers from process identifiers.
- Practice SIGTERM and SIGKILL using disposable processes.
- Apply appropriate process termination and escalation principles.
- Inspect systemd service state and associated processes.
- Investigate a controlled OpenSSH service shutdown.
- Analyze service-specific and system-wide journal entries.
- Restore service functionality and verify recovery.
- Distinguish runtime service state from unit enablement.
- Verify process replacement following a service restart.

## 1. Lab Environment

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 |
| Virtualization platform | Oracle VirtualBox 7.2.14 |
| Virtual machine name | Ubuntu-Server01 |
| Linux hostname | `ubuntu-server01` |
| Guest operating system | Ubuntu Server 24.04 LTS |
| CPU allocation | 2 vCPUs |
| Configured memory | 3 GB RAM |
| Virtual disk | 30 GB |
| Storage management | LVM |
| Network adapter mode | NAT |
| Service management | systemd |
| Service investigated | OpenSSH |
| Service unit | `ssh.service` |
| Associated process | `sshd` |
| Process-control workload | Temporary `sleep` processes |
| Administrative access during outage | VirtualBox console |
| Exercise classification | Foundational guided administration and troubleshooting |
| Source incident reference | Primary Lab Document, Section 55.4 |
| Lab period | August–September 2026 |

Ubuntu Server 24.04 LTS is used throughout this documentation because the original lab records contain inconsistent point-release references.

The controlled SSH service outage was performed through the VirtualBox console rather than relying on the affected SSH service for administrative access.

## 2. Technologies & Tools

| Technology or Tool | Application |
|---|---|
| Ubuntu Server | Linux administration |
| `ps` | Process enumeration and inspection |
| `grep` | Process-output filtering |
| `head` | Output limitation |
| `pgrep` | Process identification |
| `top` | System and process monitoring |
| `uptime` | System uptime and load-average inspection |
| `sleep` | Disposable process-control workload |
| Shell job control | Foreground and background execution |
| Linux signals | Process interruption, suspension, and termination |
| `kill` | Signal delivery |
| systemd | Service management |
| `systemctl` | Service inspection and control |
| `journalctl` | System and service journal investigation |
| OpenSSH | Service administration and controlled recovery |
| VirtualBox console | Independent administrative access |

## 3. Process Administration Methodology

The original lab established a structured approach to process administration.

```mermaid
flowchart TD
    A["Identify Process"]
    B["Inspect Process and Resource Usage"]
    C["Determine Appropriate Action"]
    D["Apply Targeted Process Control"]
    E["Verify Result"]
    F{"Additional Action Required?"}
    G["Document Outcome"]
    H["Investigate and Escalate if Appropriate"]

    A --> B --> C --> D --> E --> F
    F -->|No| G
    F -->|Yes| H --> B
```

The methodology emphasizes understanding process behavior before implementing corrective actions.

A process consuming substantial CPU or memory is not automatically malfunctioning.

Its operational purpose, workload, dependencies, and effect on system functionality should be evaluated before termination.

## 4. Process Identification & Inspection

### Process Enumeration

The following command was executed to inspect the Linux process table:

```bash
ps aux
```

The command provides a snapshot of process information, including process ownership, identifiers, resource utilization, process states, and associated commands.

### Process Information Fields

| Field | Interpretation |
|---|---|
| `USER` | Process user |
| `PID` | Process identifier |
| `%CPU` | CPU utilization measurement |
| `%MEM` | Percentage of physical memory represented by resident memory |
| `VSZ` | Virtual memory size |
| `RSS` | Resident memory size |
| `TTY` | Associated terminal, when applicable |
| `STAT` | Process state and additional flags |
| `START` | Process start information |
| `TIME` | Accumulated CPU time |
| `COMMAND` | Associated command information |

The complete process table can contain substantial information.

Filtering and targeted process identification provide more efficient methods for investigating specific workloads.

### Limit Process Output

```bash
ps aux | head
```

The command passes process information to `head`, which displays the first ten lines by default.

When the process output includes a header, the result normally contains the header and up to nine process entries.

The command does not automatically identify the processes consuming the most resources unless the output is explicitly sorted.

### Filter Process Output

```bash
ps aux | grep <name>
```

The placeholder `<name>` represents the process name or search pattern being investigated.

The original lab used SSH-related process filtering as an example:

```bash
ps aux | grep ssh
```

The pipe operator passes the standard output of `ps aux` to the standard input of `grep`.

The resulting output contains lines matching the supplied pattern.

Because `grep` searches the complete input line, it can match text appearing in command arguments or other displayed fields.

It may also match its own command line.

A matching output line should therefore be inspected before being treated as evidence of the intended process.

### Direct Process Identification

The following commands were practiced:

```bash
pgrep <process>
pgrep -a <process>
```

| Command | Purpose |
|---|---|
| `pgrep <process>` | Identify process IDs matching the supplied pattern |
| `pgrep -a <process>` | Display matching process IDs and associated command lines |

By default, `pgrep` matches process names using extended regular expressions.

On Linux, the process name used for default matching is normally limited to 15 characters.

The `-a` option displays the associated command line but does not change the default matching scope.

### Supplementary Process Matching Options

```bash
pgrep -x sshd
pgrep -af sshd
```

| Command | Purpose |
|---|---|
| `pgrep -x sshd` | Match the complete process name |
| `pgrep -af sshd` | Match the full command line and display matching command lines |

These commands provide additional process-identification options.

Their execution is not claimed during the original foundational process exercise.

Full-command-line matching can return additional processes containing the supplied pattern.

The intended process instance should be verified before sending a signal or performing another administrative action.

## 5. System Performance & Process Monitoring

The following command was executed to inspect system activity:

```bash
top
```

The original exercise included six performance monitoring areas.

| Monitoring Area | Investigation Purpose |
|---|---|
| Load averages | Evaluate recent system workload |
| CPU idle percentage | Inspect CPU activity |
| Available memory | Evaluate memory availability |
| Swap utilization | Inspect swap consumption |
| Process states | Review running, sleeping, stopped, and zombie processes |
| Process resource utilization | Identify CPU- or memory-consuming processes |

The original written records establish that these areas were reviewed but do not retain exact numerical measurements.

Detailed interpretation of CPU activity, load averages, memory, swap, and storage resources is available in [Linux System Baseline & Resource Verification](../01-server-deployment/system-baseline.md).

### Process State Interpretation

| State | Interpretation |
|---|---|
| `R` | Running or runnable |
| `S` | Interruptible sleep |
| `D` | Uninterruptible sleep |
| `T` | Stopped by a signal |
| `t` | Stopped during tracing |
| `Z` | Zombie process awaiting collection of its exit status |
| `I` | Idle kernel thread |

The table provides supplementary interpretation of common Linux process-state indicators.

It does not establish that every listed state was individually observed during the original exercise.

Sleeping processes are normal on a functioning Linux system.

A stopped process remains present but is not currently executing normally.

A zombie process has already terminated but retains a process-table entry until its exit status is collected.

Sending another termination signal to a zombie does not resolve the underlying issue.

Investigation may instead involve the parent process and its handling of child-process termination.

### Identify CPU-Consuming Processes

```bash
ps aux --sort=-%cpu | head
```

The command sorts process information by descending CPU utilization and displays the first lines of the resulting output.

The `%CPU` value reported by `ps` generally represents accumulated CPU time relative to elapsed process lifetime.

It differs from the interval-based CPU utilization measurements commonly displayed by `top`.

### Identify Memory-Consuming Processes

```bash
ps aux --sort=-%mem | head
```

The command sorts process information by descending memory utilization.

This provides a starting point for identifying processes with substantial resident memory consumption.

Resident memory can include shared pages.

Summing RSS values across multiple processes can therefore double-count shared memory.

### Performance Investigation Workflow

The original Primary Lab Document establishes the following diagnostic sequence:

```mermaid
flowchart TD
    A["Server Reported Slow"]
    B["Inspect top and uptime"]
    C["Evaluate CPU, Load, Memory and Swap"]
    D["Identify Suspicious Resource Consumption"]
    E["Inspect Processes Sorted by CPU or Memory"]
    F["Investigate the Specific Process"]

    A --> B --> C --> D --> E --> F
```

The workflow represents documented troubleshooting methodology rather than a separately completed slow-server incident.

It reinforces that resource consumption should be investigated before terminating processes.

## 6. Shell Job Control

The foundational exercises used harmless temporary sleep processes to demonstrate foreground execution, process suspension, background execution, and shell job management.

### Step 1 — Start a Foreground Process

```bash
sleep 1000
```

The command starts a process that waits for approximately 1,000 seconds unless interrupted or terminated.

When executed normally in an interactive shell, the process occupies the foreground and the shell waits for it to finish or change state.

### Step 2 — Suspend the Foreground Process

While the process was running, the following keyboard combination was used:

```text
Ctrl+Z
```

Under normal interactive terminal job-control settings, this sends SIGTSTP to the foreground process group.

The sleep process was suspended rather than terminated.

A suspended process remains present and can subsequently be resumed.

### Step 3 — Inspect Shell Jobs

```bash
jobs
jobs -l
```

The commands were used to inspect the suspended job.

The original exercise documented:

| Identifier | Recorded Value |
|---|---|
| Shell job ID | 1 |
| Process ID | 1344 |

The `jobs -l` command also displays process identifiers associated with the shell's jobs.

### Job ID vs. Process ID

| Identifier | Purpose |
|---|---|
| Job ID | Identifies a job within the current shell |
| PID | Identifies a process within its applicable PID namespace |

Shell job identifiers are used with job-control commands such as `bg` and `fg`.

Process identifiers are used with process-management tools such as `ps` and `kill`.

A shell job can contain multiple processes, such as those participating in a pipeline.

A job ID and PID therefore represent related but different concepts.

The documented PID of 1344 belongs to the original temporary process and should not be reused as a current process target.

### Step 4 — Resume the Job in the Background

```bash
bg %1
```

The suspended job resumed execution in the background.

The shell became available for additional commands while the sleep process continued running.

The `%1` argument refers to job number 1 within the current shell.

### Step 5 — Return the Job to the Foreground

```bash
fg %1
```

The background job was returned to the foreground.

The shell again waited for the foreground job to finish or change state.

### Step 6 — Interrupt the Foreground Process

```text
Ctrl+C
```

Under normal interactive terminal settings, this sends SIGINT to the foreground process group.

The sleep process was interrupted and terminated.

SIGINT does not universally guarantee process termination because applications can handle or ignore the signal.

### Step 7 — Verify Job Completion

```bash
jobs
```

The original documentation reports that no active jobs remained in the current shell.

This verified the outcome of the temporary job-control exercise.

It did not establish that no other processes existed elsewhere on the system.

### Direct Background Execution

The following command was also practiced:

```bash
sleep 1000 &
```

The ampersand starts the command asynchronously as a background job.

The shell remains available for additional commands.

Background execution does not independently establish that a process will continue after logout or terminal closure.

### Shell Job Control Workflow

```mermaid
flowchart TD
    A["sleep 1000"]
    B["Foreground Process"]
    C["Ctrl+Z"]
    D["Suspended Job"]
    E["bg %1"]
    F["Background Execution"]
    G["fg %1"]
    H["Foreground Execution"]
    I["Ctrl+C"]
    J["Process Terminated"]
    K["jobs - Verify"]

    A --> B --> C --> D
    D --> E --> F --> G --> H
    D --> G
    H --> I --> J --> K
```

The diagram represents the documented job-control relationships and practical exercise sequence.

### Job Control Summary

| Operation | Effect |
|---|---|
| `sleep 1000` | Start a foreground process |
| `Ctrl+Z` | Suspend the foreground job under normal terminal settings |
| `jobs` | Inspect jobs managed by the current shell |
| `jobs -l` | Inspect jobs with process identifiers |
| `bg %1` | Resume the selected job in the background |
| `fg %1` | Bring the selected job to the foreground |
| `Ctrl+C` | Interrupt the foreground process group |
| `sleep 1000 &` | Start a background job directly |

## 7. Signal-Based Process Termination

The original lab included separate practical exercises involving SIGTERM and SIGKILL.

Disposable sleep processes were used to avoid intentionally terminating unrelated workloads.

### Identify the Target Process

A temporary background process was created:

```bash
sleep 1000 &
```

The process was identified using:

```bash
jobs -l
pgrep -a sleep
```

The commands provided shell job and process information before signal delivery.

If multiple matching processes exist, the intended process must be distinguished from unrelated instances.

Process identifiers can also be reused after a process terminates.

A previously recorded PID should not be assumed to identify the same process indefinitely.

### Exercise 1 — SIGTERM

The temporary process was terminated using:

```bash
kill <PID>
```

The placeholder `<PID>` represents the verified process identifier.

By default, `kill` sends SIGTERM, signal 15.

SIGTERM requests termination and allows an application an opportunity to perform cleanup.

An application may handle, block, or ignore SIGTERM.

Successful signal delivery does not independently establish that termination or cleanup has completed.

### Documented SIGTERM Result

The shell reported:

```text
Terminated
```

The process was subsequently checked using:

```bash
pgrep -a sleep
```

The original documentation reports that no matching sleep process remained.

This provided post-termination verification within the observed lab environment.

### Exercise 2 — SIGKILL

A separate temporary sleep process was created for the forced-termination exercise.

The following command was used:

```bash
kill -9 <PID>
```

The `-9` option sends SIGKILL, signal 9.

SIGKILL cannot be caught, blocked, or ignored by the target process.

It prevents the application from performing its normal signal-handling and cleanup procedures.

Although SIGKILL is a forced-termination mechanism, process exit may be delayed under certain kernel conditions, such as uninterruptible sleep.

### Documented SIGKILL Result

The shell reported:

```text
Killed
```

The original written documentation does not retain a separate post-SIGKILL `pgrep` result.

The exercise is therefore documented using the recorded shell notification rather than an invented additional verification command.

SIGTERM and SIGKILL were tested against separate temporary processes.

No actual escalation following unsuccessful SIGTERM delivery is claimed.

### Signal Comparison

| Signal | Number | Typical Purpose |
|---|---:|---|
| SIGINT | 2 | Interrupt a process |
| SIGTERM | 15 | Request termination |
| SIGKILL | 9 | Force termination |
| SIGTSTP | 20 on common Linux architectures | Request terminal-generated suspension |
| SIGCONT | Architecture-dependent | Resume a stopped process |

Signal numbers can vary across architectures.

Symbolic signal names are useful when writing portable administrative procedures.

### SIGTERM vs. SIGKILL

| Consideration | SIGTERM | SIGKILL |
|---|---|---|
| Requests termination | Yes | Forced termination |
| Application can handle signal | Yes | No |
| Application can block or ignore signal | Yes | No |
| Opportunity for normal application cleanup | Yes | No |
| Preferred initial termination approach | Generally | No |
| Appropriate escalation mechanism | Not applicable | When justified |

The opportunity for cleanup does not guarantee that an application will successfully complete cleanup.

### Recommended Termination Workflow

```mermaid
flowchart TD
    A["Problematic Process"]
    B["Identify and Inspect Process"]
    C["Confirm Current PID and Dependencies"]
    D["Attempt SIGTERM if Appropriate"]
    E["Allow Appropriate Time and Verify"]
    F{"Process Still Running?"}
    G["Document Result"]
    H["Investigate Remaining Process"]
    I{"Forced Termination Justified?"}
    J["Send SIGKILL"]
    K["Verify Termination and Service Impact"]
    L["Continue Investigation"]

    A --> B --> C --> D --> E --> F
    F -->|No| G
    F -->|Yes| H --> I
    I -->|Yes| J --> K --> G
    I -->|No| L
```

The workflow represents the troubleshooting methodology established during the lab.

It is not presented as a single executed escalation sequence.

For systemd-managed services, the applicable service-management interface is generally preferable to directly terminating an arbitrary associated process.

Service restart policies and dependencies can affect the outcome of direct process termination.

## 8. systemd Service Administration

The OpenSSH service was used to demonstrate the relationship between service units, associated processes, and process identifiers.

### Service Architecture

```mermaid
flowchart TD
    A["systemd"]
    B["ssh.service"]
    C["sshd Main Process"]
    D["Current Main PID"]
    E["Associated Processes"]

    A --> B --> C --> D
    B --> E
```

A systemd service unit represents a managed service configuration and lifecycle.

A service can contain one or more associated processes.

The service unit identity can remain consistent while the underlying process identifiers change.

The service name `ssh.service` identifies the OpenSSH service unit used during the lab.

The process name `sshd` identifies the OpenSSH server process.

### Service and Process Inspection

| Command | Diagnostic Purpose |
|---|---|
| `systemctl status ssh` | Inspect service state and associated information |
| `pgrep -a sshd` | Identify matching OpenSSH server processes |
| `journalctl -u ssh` | Inspect journal entries associated with the SSH service |

These commands provide complementary diagnostic information.

A service-state check does not independently establish that a network listener is available.

Similarly, process existence does not establish successful authentication or end-to-end application functionality.

## 9. Establishing the SSH Service Baseline

Before intentionally stopping the service, its working state was inspected using:

```bash
systemctl status ssh
```

The original documentation recorded:

```text
Loaded: loaded
Active: active (running)
Main PID: 832
```

The excerpt represents the relevant recorded service fields rather than a complete terminal-output capture.

### Service Status Interpretation

| Field | Interpretation |
|---|---|
| `Loaded: loaded` | systemd successfully loaded the unit definition |
| `Active: active (running)` | The service was active with a running process |
| `Main PID: 832` | Main process associated with that service instance |

The PID of 832 identified the documented OpenSSH process instance at the time of inspection.

It was not a permanent service identifier.

The initial service state established a known operational baseline for the controlled service-level outage.

A separate network listener or remote SSH login test was not documented as part of this specific baseline inspection.

## 10. Controlled SSH Service Outage

### Exercise Context

The original lab intentionally stopped the OpenSSH service to practice structured service troubleshooting.

Administrative access was maintained through the VirtualBox console.

This prevented the exercise from depending exclusively on the service being investigated.

### Step 1 — Introduce the Controlled Service Shutdown

```bash
sudo systemctl stop ssh
```

The command requested that systemd stop the OpenSSH service.

Rather than immediately restarting it, the resulting service and process states were investigated.

### Step 2 — Inspect Service State

```bash
systemctl status ssh
```

The original source records an approximate service-status result:

```text
Active: inactive (dead)

Previous Main PID: 832
code=exited
status=0/SUCCESS
```

This excerpt is a reconstruction of the relevant written observations rather than verbatim terminal output.

The service was inactive.

The recorded successful exit status indicated that the previous main process exited successfully.

The exit status alone would not identify the shutdown initiator.

In this controlled exercise, the initiator was known because the service had intentionally been stopped.

### Step 3 — Inspect the Associated Process

```bash
pgrep -a sshd
```

The command returned no output.

This established that no matching OpenSSH server process was reported by the command at the time of inspection.

### Diagnostic Evidence

| Diagnostic Check | Documented Result |
|---|---|
| `systemctl status ssh` | Service inactive |
| Previous process exit status | `0/SUCCESS` |
| `pgrep -a sshd` | No matching output |
| Shutdown initiator | Known controlled service-stop operation |

The service and process checks provided complementary evidence of the controlled service shutdown.

### Socket Activation Consideration

Ubuntu OpenSSH installations can use systemd socket activation.

Under an applicable socket-activated configuration, `ssh.socket` can remain available even when `ssh.service` is inactive.

An incoming connection can potentially activate the service.

The original controlled outage does not retain separate verification of:

- `ssh.socket` state.
- TCP port 22 listener availability.
- Host-side NAT port forwarding.
- A failed remote SSH connection.
- Existing SSH session behavior.

The documented outcome is therefore classified as a controlled SSH service-level outage rather than independently verified loss of every SSH access path.

## 11. Service Journal Investigation

Before restoring the OpenSSH service, the journal was investigated.

### Inspect Service-Specific Journal Entries

```bash
journalctl -u ssh
```

The command displays available journal entries associated with the SSH service unit.

### Inspect Recent Service Entries

```bash
journalctl -u ssh -n 10
```

The command limits the displayed results to the ten most recent matching entries, subject to available records and access permissions.

### Documented Journal Findings

The original lab records describe a sequence similar to:

```text
Stopping ssh.service - OpenBSD Secure Shell server...
ssh.service: Deactivated successfully.
Stopped ssh.service - OpenBSD Secure Shell server.
```

These messages represent approximate excerpts retained in the written documentation.

They are not presented as a complete raw journal export.

### Interpretation

The recorded journal sequence supported the conclusion that the service underwent a clean shutdown.

This was consistent with:

- The intentional service-stop command.
- The inactive service state.
- The successful process exit status.
- The absence of a matching `sshd` process.

The combined evidence did not indicate that an unexpected crash caused this controlled outage.

### Troubleshooting Assessment

| Evidence | Significance |
|---|---|
| Intentional stop operation | Established the known shutdown initiator |
| Inactive service state | Confirmed the service was no longer active |
| Successful exit status | Supported successful process exit |
| No matching `sshd` output | Supported the process-level observation |
| Clean journal shutdown sequence | Corroborated the controlled service shutdown |

The investigation was completed before corrective action was applied.

This reinforced the importance of understanding the current service condition rather than immediately restarting an affected service without collecting diagnostic evidence.

## 12. SSH Service Recovery

### Step 1 — Restore the Service

```bash
sudo systemctl start ssh
```

The command requested that systemd start the OpenSSH service.

Successful command completion was not treated as sufficient proof of recovery.

### Step 2 — Verify Service State

```bash
systemctl status ssh
```

The service returned to:

```text
Active: active (running)
```

### Step 3 — Verify Process Existence

```bash
pgrep -a sshd
```

A new OpenSSH server process identifier was reported.

The exact new PID from this recovery step is not retained.

The later documented restart PIDs of 1479 and 1494 belong to a separate service-restart exercise.

### Step 4 — Inspect Recent Journal Entries

```bash
journalctl -u ssh -n 5
```

Recent service journal entries were inspected as part of recovery verification.

The complete post-recovery journal output is not retained.

### Recovery Verification Architecture

```mermaid
flowchart TD
    A["Start SSH Service"]
    B["systemctl status ssh"]
    C["pgrep -a sshd"]
    D["journalctl -u ssh -n 5"]
    E["Service-Level Recovery Verified"]

    A --> B
    A --> C
    A --> D

    B --> E
    C --> E
    D --> E
```

### Documented Recovery Results

| Verification Area | Result |
|---|---|
| Service startup | Successful |
| Runtime service state | Active and running |
| Associated process | New matching `sshd` process reported |
| Recent service journal | Inspected |
| TCP listener verification | Not separately documented |
| Immediate remote SSH login | Not separately documented |

The service state, process information, and journal inspection established functional recovery at the service level.

Complete end-to-end SSH access was investigated separately during the subsequent remote administration exercise.

Detailed network listener, port forwarding, and remote connection verification are available in [SSH Configuration and Troubleshooting](../03-remote-administration/ssh-configuration-and-troubleshooting.md).

## 13. Active vs. Enabled Service State

The original lab separately investigated runtime service state and unit enablement.

### Runtime State Verification

```bash
systemctl is-active ssh
```

Documented result:

```text
active
```

The command established that the SSH service unit was active at the time of inspection.

### Unit Enablement Verification

```bash
systemctl is-enabled ssh
```

Documented result:

```text
enabled
```

The command established that the unit was enabled according to its systemd installation configuration.

### Runtime State vs. Enablement

| Property | Meaning |
|---|---|
| Active | Unit is currently in an active runtime state |
| Enabled | Unit is configured for activation through its applicable installation relationships |

For a conventional enabled service, these installation relationships commonly cause the service to be started as part of system startup.

However, enablement does not independently establish that a service will successfully start after reboot.

A disabled service can also be activated manually, through dependencies, through socket activation, or through other applicable activation mechanisms.

### Common State Combinations

| Runtime State | Enablement | Interpretation |
|---|---|---|
| Active | Enabled | Active now and enabled for configured activation |
| Active | Disabled | Active now without conventional unit enablement |
| Inactive | Enabled | Not active now despite unit enablement |
| Inactive | Disabled | Not active now and not conventionally enabled |

These represent common combinations rather than every possible systemd unit state.

Other enablement states can include static, indirect, masked, or generated configurations.

### Supplementary Service Management Commands

```bash
sudo systemctl enable ssh
sudo systemctl disable ssh
```

| Command | Purpose |
|---|---|
| `systemctl enable` | Configure applicable unit installation relationships |
| `systemctl disable` | Remove applicable unit installation relationships |

These commands are provided for conceptual comparison.

Their execution is not claimed during this specific controlled SSH service exercise.

Enabling a service does not normally start it immediately unless an appropriate option such as `--now` is supplied.

Disabling a service does not normally stop an already active service unless explicitly requested.

### Documented Outcome

The SSH service was verified as both active and enabled.

A separate post-reboot SSH service verification was not documented as part of this particular exercise.

## 14. Service Restart & PID Verification

The original lab also included a separate OpenSSH service-restart exercise.

### Restart the Service

```bash
sudo systemctl restart ssh
```

The command requested a restart of the OpenSSH service.

### Documented PID Comparison

| Verification Stage | Main PID |
|---|---:|
| Before restart | 1479 |
| After restart | 1494 |

The PID change demonstrated that the service's underlying process instance was replaced during the documented restart.

### Service Identity vs. Process Instance

```mermaid
flowchart TD
    A["ssh.service"]
    B["Main PID 1479"]
    C["systemctl restart ssh"]
    D["Main PID 1494"]
    E["ssh.service Identity Retained"]

    A --> B --> C --> D --> E
```

The service unit retained its identity while the associated main process changed.

The documented PID comparison does not independently establish that every dependent connection or application operation remained functional.

### Recorded SSH Process Identifiers

| Exercise | Recorded PID |
|---|---:|
| Initial service baseline | 832 |
| Controlled service recovery | New PID reported; exact value not retained |
| Before separate restart | 1479 |
| After separate restart | 1494 |

These identifiers belong to distinct stages of the original lab.

They should not be combined into an unsupported continuous process history.

## 15. Broader System Journal Investigation

Beyond the service-specific SSH investigation, the original lab included system-wide journal filtering.

### Inspect Recent Error-Priority Entries

```bash
journalctl -p err -n 20
```

The command displays up to twenty recent matching journal entries at error priority or higher severity.

### Journal Priority Levels

| Numeric Priority | Name |
|---:|---|
| 0 | emerg |
| 1 | alert |
| 2 | crit |
| 3 | err |
| 4 | warning |
| 5 | notice |
| 6 | info |
| 7 | debug |

The `-p err` filter includes priorities 0 through 3.

It does not exclusively select entries with priority 3.

### Historical Journal Findings

The original lab records identified historical messages associated with:

| Message Category | General Technical Context |
|---|---|
| PAM / `pam_lastlog.so` | Authentication and session-management components |
| `vmwgfx` | Linux graphics-driver activity relevant to certain virtual graphics environments |
| RETBleed | CPU speculative-execution security mitigation context |

The complete original messages, timestamps, and associated diagnostic context are not retained.

The listed categories are not presented as confirmed causes of the controlled SSH service outage.

They also do not independently establish a current authentication failure, graphics malfunction, or exploitable CPU vulnerability.

### Evidence Correlation

Journal entries should be evaluated against:

- Event timestamps.
- Relevant service or application.
- Reported symptoms.
- Current system state.
- Other diagnostic observations.
- Available historical context.

An error appearing in a journal does not automatically establish the root cause of a current problem.

No corrective changes were made solely because these historical errors appeared in the journal.

## 16. Current-Boot & Previous-Boot Investigation

The original lab included boot-specific journal filtering.

### Inspect Current-Boot Errors

```bash
journalctl -b -p err
```

The command displays available current-boot journal entries at error priority or higher severity.

### Inspect Previous-Boot Errors

```bash
journalctl -b -1 -p err
```

The command displays matching entries associated with the preceding available boot in the journal.

Previous-boot investigation can assist when a problem occurred before a system restart.

However, previous-boot records may be unavailable because of journal storage configuration, retention limits, access permissions, or other environmental conditions.

### Supplementary Boot Inspection

```bash
journalctl --list-boots
```

The command lists boots represented in the available journal records.

Its execution is not claimed during the original foundational journal exercise.

### Journal Investigation Boundaries

| Observation | Interpretation |
|---|---|
| Current-boot error | Requires correlation with current symptoms |
| Previous-boot error | Provides historical diagnostic context |
| No matching journal entries | Does not independently establish that no problem occurred |
| Clean service shutdown message | Supports successful shutdown but may not identify the initiator |
| Successful service startup message | Supports startup but does not independently establish complete application functionality |

Detailed journal interpretation and application log investigation are available in [Logging and Log Analysis](logging-and-log-analysis.md).

## 17. Structured Service Troubleshooting Methodology

The controlled SSH service exercise established a repeatable approach to service troubleshooting.

```mermaid
flowchart TD
    A["Service Reported Unavailable"]
    B["Inspect Service State"]
    C["Inspect Associated Processes"]
    D["Review Relevant Journal Entries"]
    E["Correlate Diagnostic Evidence"]
    F["Determine Likely Cause"]
    G["Apply Targeted Corrective Action"]
    H["Verify Service and Process State"]
    I["Inspect Post-Recovery Logs"]
    J["Verify Required Listener and Application Functionality"]
    K["Document Outcome"]

    A --> B --> C --> D --> E --> F
    F --> G --> H --> I --> J --> K
```

The original controlled exercise established the service-state, process, journal, and recovery portions of this workflow.

Listener and end-to-end application verification represent additional recommended checks when investigating a network-accessible service.

### Verification Layers

| Layer | Example Diagnostic | Purpose |
|---|---|---|
| Service state | `systemctl status ssh` | Inspect systemd unit state |
| Process | `pgrep -a sshd` | Identify matching server processes |
| Journal | `journalctl -u ssh` | Investigate service events |
| Socket activation | `systemctl status ssh.socket` | Inspect applicable socket unit state |
| Network listener | `sudo ss -tlnp` | Inspect listening TCP sockets |
| Client connectivity | SSH connection test | Verify the required remote access path |
| Enablement | `systemctl is-enabled ssh` | Inspect unit enablement |
| Persistence | Post-reboot verification | Establish startup behavior |

The socket, listener, client connectivity, and persistence checks are included as supplementary verification guidance for this specific controlled outage.

Some of these checks were practiced during separate remote administration and troubleshooting exercises.

The required verification layers should be selected according to the reported symptom and operational objective.

## 18. Documented Command Reference

### Process Administration

| Command | Documented Purpose |
|---|---|
| `ps aux` | Inspect the process table |
| `ps aux \| head` | Limit process output |
| `ps aux \| grep <name>` | Filter process information |
| `pgrep <process>` | Identify matching process IDs |
| `pgrep -a <process>` | Display matching processes and command lines |
| `top` | Monitor system and process activity |
| `ps aux --sort=-%cpu \| head` | Identify CPU-consuming processes |
| `ps aux --sort=-%mem \| head` | Identify memory-consuming processes |

### Shell Job Control and Signals

| Command or Operation | Documented Purpose |
|---|---|
| `sleep 1000` | Start a temporary foreground process |
| `Ctrl+Z` | Suspend the foreground job |
| `jobs` | Inspect current shell jobs |
| `jobs -l` | Inspect jobs and process identifiers |
| `bg %1` | Resume the selected job in the background |
| `fg %1` | Return the selected job to the foreground |
| `Ctrl+C` | Interrupt the foreground process |
| `sleep 1000 &` | Start a temporary background process |
| `kill <PID>` | Send SIGTERM to the selected process |
| `kill -9 <PID>` | Send SIGKILL to a separate temporary process |
| `pgrep -a sleep` | Identify or verify matching sleep processes |

### Service Administration and Journal Investigation

| Command | Documented Purpose |
|---|---|
| `systemctl status ssh` | Inspect SSH service state |
| `sudo systemctl stop ssh` | Introduce the controlled service shutdown |
| `pgrep -a sshd` | Inspect matching SSH server processes |
| `journalctl -u ssh` | Inspect service journal entries |
| `journalctl -u ssh -n 10` | Inspect recent service shutdown entries |
| `sudo systemctl start ssh` | Restore the service |
| `journalctl -u ssh -n 5` | Inspect recent entries following recovery |
| `systemctl is-active ssh` | Verify runtime state |
| `systemctl is-enabled ssh` | Verify unit enablement |
| `sudo systemctl restart ssh` | Practice service restart |
| `journalctl -p err -n 20` | Inspect recent error-priority entries |
| `journalctl -b -p err` | Inspect current-boot errors |
| `journalctl -b -1 -p err` | Inspect previous-boot errors |

The commands represent documented activities across multiple foundational exercises rather than a single continuous administrative session.

## 19. Supplementary Diagnostic Commands

The following commands provide additional diagnostic options for similar process and service incidents.

Their execution is not claimed during the specific foundational exercises described in this document.

### Inspect a Specific Process

```bash
ps -p <PID> -o pid,ppid,user,stat,%cpu,%mem,comm
```

The command displays selected information about a specified process, including its parent-process identifier, owner, state, and resource utilization.

### Inspect Service Unit Configuration

```bash
systemctl cat ssh.service
systemctl show ssh.service -p ActiveState -p SubState -p MainPID
```

| Command | Purpose |
|---|---|
| `systemctl cat ssh.service` | Inspect unit files and applicable drop-in configuration |
| `systemctl show` | Inspect selected service properties |

Unit configuration and runtime properties provide different views of service behavior.

### Inspect Failed Units

```bash
systemctl --failed
```

The command lists units currently in a failed state.

An intentionally stopped inactive service is not necessarily a failed unit.

### Inspect Socket Activation and Network Listeners

```bash
systemctl status ssh.socket
systemctl is-active ssh.socket
sudo ss -tlnp
```

These commands can assist with distinguishing service state from socket activation and TCP listener availability.

### Inspect Recent Service Events

```bash
journalctl -u ssh --since "10 minutes ago"
```

The command filters available SSH service journal entries by a specified recent time window.

Time-based filtering can assist with correlating journal events with a reported incident.

These supplementary commands are diagnostic examples rather than additional completed practical activities.

## 20. Relationship to Subsequent Troubleshooting Exercises

The foundational process and service exercises established concepts used in later guided practice and independent troubleshooting.

### Foundational SSH Service Outage

The original Primary Lab Document identifies the controlled SSH service outage as foundational incident 55.4.

The exercise involved:

- Establishing an initial service baseline.
- Intentionally stopping the SSH service.
- Inspecting service and process state.
- Investigating the service journal.
- Restoring the service.
- Verifying service-level recovery.

### Guided Troubleshooting Practice

Related guided practice exercises include:

| Exercise | Relevant Foundational Skill |
|---|---|
| SSH Service/Socket Inactive | Service, socket, and process investigation |
| Service Stopped (cron) | Runtime service inspection and recovery |
| Service Disabled at Boot (cron) | Unit enablement investigation |
| Service Fails Due to Bad Configuration (SSH) | Service startup and configuration investigation |
| Process Consuming Excessive CPU | Process resource inspection and targeted termination |
| Historical Service Failure Investigation | Journal-based troubleshooting |
| System-Wide Log Investigation | System journal filtering and evidence correlation |

These exercises belong to the separate six guided practice scenarios containing 21 individual troubleshooting exercises.

They are documented in [Guided Troubleshooting Practice](../04-troubleshooting/guided-practice/README.md).

### Independent Troubleshooting Tickets

| Ticket | Related Administration Skills |
|---|---|
| [INC-003 — Scheduled Task Failure](../04-troubleshooting/completed-incidents/INC-003-scheduled-task-failure.md) | Service state, process inspection, enablement, and recovery |
| [INC-004 — SSH and Shared File Failure](../04-troubleshooting/completed-incidents/INC-004-ssh-and-shared-file-failure.md) | SSH service, socket, listener, and remote access investigation |
| [INC-005 — Scheduled Log Update Failure](../04-troubleshooting/completed-incidents/INC-005-scheduled-log-update-failure.md) | Scheduler service state and enablement investigation |
| [INC-006 — Application Logging Failure](../04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md) | Service investigation combined with storage and application log troubleshooting |

The foundational exercises, guided practice scenarios, and independently completed troubleshooting tickets represent separate activities.

The independent tickets extend foundational administration concepts into more structured troubleshooting investigations.

## 21. Supplementary Security & Operational Considerations

The following considerations represent recommended practices rather than additional security controls verified during the original exercises.

### Confidentiality

Process listings and journal entries can contain environment-specific or sensitive information, including:

- Usernames.
- Process command-line arguments.
- Credentials supplied as command arguments.
- Authentication tokens.
- Internal filesystem paths.
- Service configuration information.
- Network addresses.
- Authentication-related journal entries.

Complete process listings and journal exports should be reviewed before public disclosure.

The documented process identifiers are retained only where necessary to explain the controlled exercises.

Credentials, private keys, authentication tokens, and unnecessary host identifiers are not reproduced.

### Integrity

Process termination and service-management operations can affect application behavior and system configuration.

Recommended practices include:

- Verify the intended process and its current PID.
- Understand the process's operational purpose.
- Investigate service dependencies before corrective actions.
- Use appropriate administrative permissions.
- Preserve relevant diagnostic evidence.
- Prefer appropriate service-management procedures for managed services.
- Allow applications an opportunity for normal cleanup where possible.
- Avoid forced termination unless justified.
- Verify the outcome of corrective actions.

Forced termination can interrupt pending writes, transactions, and application cleanup.

The original exercises used disposable sleep processes and a deliberately stopped lab service.

### Availability

Stopping or restarting a service can affect active users, dependent applications, and remote administrative access.

The controlled SSH service outage was performed through the VirtualBox console.

This provided an administrative access path independent of the affected service.

Similar operations in remotely administered environments should incorporate:

- Assessment of affected workloads and users.
- Identification of service dependencies.
- Appropriate change authorization.
- Alternative administrative access.
- Recovery and rollback planning.
- Service and process verification.
- Listener and application connectivity verification where applicable.

Restoring an active service state does not independently establish complete application availability.

## 22. Technical Skills Demonstrated

| Technical Area | Demonstrated Skills |
|---|---|
| Process administration | Process enumeration, ownership inspection, PID identification, output filtering |
| Performance monitoring | CPU, load, memory, swap, process states, and resource-based sorting |
| Shell job control | Foreground execution, suspension, background execution, continuation |
| Signal-based administration | SIGINT, SIGTSTP, SIGTERM, and SIGKILL concepts and practical process control |
| systemd administration | Service inspection, controlled shutdown, startup, and restart |
| Service verification | Runtime state, associated process inspection, and PID comparison |
| Unit enablement | Distinguishing active state from enabled configuration |
| Journal investigation | Service-specific, recent-entry, severity, and boot-based filtering |
| Troubleshooting | Evidence collection, diagnostic correlation, targeted recovery, verification |
| Operational awareness | Maintaining administrative access and evaluating service dependencies |
| Security awareness | Sensitive diagnostic information and controlled administrative operations |
| Technical documentation | Command interpretation, recorded observations, and verification limitations |

These competencies are relevant to Linux support, technical support, NOC, application support, IT infrastructure support, and junior system administration roles.

The exercises emphasize investigating process and service behavior before implementing corrective actions.

## 23. Documentation & Evidence

### Primary Source

`Lab-1 Primary Lab Document.docx`

Relevant sections:

- Section 10 — Process administration.
- Section 11 — Real-time performance and process monitoring.
- Section 12 — Shell job control.
- Section 13 — Process termination with signals.
- Section 14 — systemd service administration.
- Section 15 — Establishing the SSH service baseline.
- Section 16 — Controlled SSH service outage.
- Section 17 — Investigating the service with journalctl.
- Section 18 — SSH service recovery.
- Section 19 — Active versus enabled service state.
- Section 20 — Service restart and PID verification.
- Section 21 — Broader journal investigation.
- Section 55.4 — Consolidated controlled SSH service outage.
- Section 56 — Final lab environment.

### Related Supporting Sources

- `Lab-1 Linux Command Reference.docx`
- `Lab-1 Linux Concepts, Command Understanding & Extensions.docx`
- `Lab-1 Guided Practice Scenarios.docx`
- `(DailyReview)Lab-1 Troubleshooting-Scenarios-Portfolio-REVISED.docx`
- `(DailyReview)Lab-1 Linux Troubleshooting Quick reference & Decision Guide.docx`

The supporting sources provide related command knowledge, troubleshooting exercises, and diagnostic methodology.

### Evidence Classification

| Content Type | Evidence Basis |
|---|---|
| Process enumeration and filtering | Documented practical activities |
| Performance monitoring areas | Original written observations |
| Shell job-control sequence | Documented practical exercise |
| Job ID 1 and PID 1344 | Recorded identifiers |
| SIGTERM exercise | Documented command and verification result |
| SIGKILL exercise | Documented command and shell notification |
| Initial SSH service PID 832 | Recorded service observation |
| Controlled service shutdown | Documented administrative action |
| Inactive service and successful exit status | Approximate recorded service-status excerpt |
| Clean shutdown journal messages | Approximate written journal excerpts |
| SSH service recovery | Documented service, process, and journal verification |
| Active and enabled state | Documented command results |
| Restart PIDs 1479 and 1494 | Recorded process identifiers |
| Historical journal categories | Original written observations |
| Boot-specific journal filtering | Documented practical activities |
| Mermaid diagrams | Reconstructed technical representations |
| Supplementary commands | Additional diagnostic guidance |
| Security considerations | Recommended operational practices |

Dedicated screenshots and complete raw terminal-output captures are not available for these foundational exercises.

Verification statements reflect the original written lab observations rather than independently reproduced command output.

### Scope & Limitations

- The activities represent foundational guided administration and troubleshooting within a controlled local homelab.
- They are separate from the six guided practice scenarios and six independently completed troubleshooting tickets.
- The process-control exercises used temporary sleep processes.
- SIGTERM and SIGKILL were practiced against separate process instances.
- No actual escalation following unsuccessful SIGTERM delivery is claimed.
- A separate post-SIGKILL process check is not retained.
- Exact numerical performance measurements are not retained.
- The controlled SSH service shutdown was intentionally introduced through systemd.
- Administrative access was maintained through the VirtualBox console.
- Service recovery was verified through service state, process existence, and journal inspection.
- The exact new process identifier from the controlled service recovery is not retained.
- The later restart PIDs belong to a separate exercise.
- Socket activation and network listener availability were not independently verified during the controlled service outage.
- Immediate end-to-end remote SSH recovery was not independently established during that specific exercise.
- Active and enabled states were verified, but a separate post-reboot SSH service test is not retained.
- Historical journal errors were not treated as confirmed causes of the current incident.
- No corrective changes were made solely because historical journal errors were observed.
- Supplementary commands and security recommendations are not presented as additional completed practical activities.
- Production-grade service monitoring, automated alerting, and formal availability testing are not claimed.

## 24. Final Status

The foundational Linux process and service administration exercises were successfully completed.

### Process Administration Outcomes

| Verification Area | Documented Outcome |
|---|---|
| Process enumeration | Completed |
| Process filtering | Completed |
| Name-based process identification | Completed |
| Performance monitoring | Completed |
| CPU and memory process sorting | Completed |
| Foreground and background job control | Completed |
| Job suspension and continuation | Completed |
| SIGTERM exercise | Completed and verified |
| SIGKILL exercise | Completed with recorded shell notification |

### Service Administration Outcomes

| Verification Area | Documented Outcome |
|---|---|
| Initial SSH service baseline | Active and running |
| Controlled service shutdown | Completed |
| Inactive service state | Verified |
| Associated process absence | Verified through `pgrep` |
| Clean shutdown journal evidence | Inspected |
| SSH service recovery | Successful at service level |
| Recovered service state | Active and running |
| Associated process recovery | New matching process reported |
| Unit enablement | Enabled |
| Separate restart PID comparison | 1479 to 1494 |
| Historical journal investigation | Completed |
| Current and previous boot filtering | Completed |

The completed activities established practical experience with Linux process management, service administration, resource investigation, journal analysis, controlled recovery, and evidence-based troubleshooting.

These skills provided the foundation for subsequent remote administration, scheduled task administration, application log investigation, guided troubleshooting practice, and independently completed troubleshooting tickets.

---

## Related Documentation

- [System Administration Overview](README.md)
- [Linux System Baseline & Resource Verification](../01-server-deployment/system-baseline.md)
- [Linux Network Configuration](../01-server-deployment/network-configuration.md)
- [Logging and Log Analysis](logging-and-log-analysis.md)
- [Scheduled Task Administration](scheduled-task-administration.md)
- [SSH Configuration and Troubleshooting](../03-remote-administration/ssh-configuration-and-troubleshooting.md)
- [Guided Troubleshooting Practice](../04-troubleshooting/guided-practice/README.md)
- [INC-003 — Scheduled Task Failure](../04-troubleshooting/completed-incidents/INC-003-scheduled-task-failure.md)
- [INC-004 — SSH and Shared File Failure](../04-troubleshooting/completed-incidents/INC-004-ssh-and-shared-file-failure.md)
- [Linux Command Reference](../documentation/command-reference.md)
- [Troubleshooting Methodology](../documentation/troubleshooting-methodology.md)
- [Troubleshooting Overview](../04-troubleshooting/README.md)
- [Main Repository README](../README.md)
