# Linux Process & Service Management

## Overview

A hands-on Linux system administration exercise focused on process
identification, process monitoring, shell job control, signal-based
process termination, and systemd service administration.

The exercise incorporated controlled process-management activities
using temporary sleep processes and a controlled OpenSSH service-level
outage within an Ubuntu Server virtual machine.

Service recovery was performed after inspecting service state,
underlying processes, and relevant system journal entries.

The troubleshooting methodology emphasized identifying affected
components, collecting diagnostic evidence, implementing targeted
corrective actions, and verifying recovery.

## Administration Objectives

- Identify and inspect Linux processes.
- Inspect process ownership, identifiers, and resource consumption.
- Filter process information using command-line utilities.
- Distinguish shell job identifiers from process identifiers.
- Manage foreground, background, and suspended jobs.
- Practice controlled process termination using Linux signals.
- Distinguish SIGTERM from SIGKILL.
- Inspect systemd service state.
- Establish a known-good OpenSSH service baseline.
- Investigate a controlled service-level outage.
- Correlate service state, process existence, and journal evidence.
- Restore the affected service.
- Distinguish runtime service state from unit enablement.
- Verify process identifier changes following service restart.
- Apply structured process and service troubleshooting methodology.

## Lab Environment

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 |
| Virtualization platform | Oracle VirtualBox 7.2.14 |
| Virtual machine name | Ubuntu-Server01 |
| Linux hostname | `ubuntu-server01` |
| Guest operating system | Ubuntu Server 24.04 LTS |
| CPU allocation | 2 vCPUs |
| Memory allocation | 3 GB RAM |
| Virtual disk capacity | 30 GB |
| Service manager | systemd |
| Service under investigation | OpenSSH |
| Service unit | `ssh.service` |
| Service process | `sshd` |
| Guest SSH port | TCP/22 |
| Administrative access during outage | VirtualBox console |
| Exercise classification | Guided administration and troubleshooting |

## Technologies & Tools

| Technology or Tool | Application |
|---|---|
| Ubuntu Server | Linux system administration |
| Linux shell | Command execution and job control |
| `ps` | Process enumeration and inspection |
| `grep` | Process-output filtering |
| `pgrep` | Process identification |
| `top` | Interactive process monitoring |
| `jobs` | Shell job inspection |
| `bg` | Background job continuation |
| `fg` | Foreground job continuation |
| `sleep` | Temporary process creation |
| `kill` | Process signal delivery |
| systemd | Service management |
| `systemctl` | Service inspection and administration |
| `journalctl` | System and service log investigation |
| OpenSSH | Remote administration service |

## Linux Process Inspection

### Process Enumeration

The following command was executed to inspect the Linux process table:

```bash
ps aux
```

The command provides a snapshot of processes visible to the utility.

Relevant information includes:

| Field | Interpretation |
|---|---|
| USER | Effective user associated with the process |
| PID | Process identifier |
| %CPU | Reported CPU utilization |
| %MEM | Reported memory utilization |
| VSZ | Virtual memory size |
| RSS | Resident memory size |
| STAT | Process state and additional flags |
| COMMAND | Command associated with the process |

Virtual memory size represents the process's virtual address-space
usage rather than its actual physical memory consumption.

Resident memory size represents memory currently resident in RAM
and can include shared memory pages.

Summing resident memory values across multiple processes can count
shared memory more than once.

Process identifiers distinguish individual process instances.

A PID is not a permanent application identifier and can be reused
after the associated process terminates.

The process table was inspected before performing process-control
operations.

### Limiting Process Output

The following command was practiced:

```bash
ps aux | head
```

The pipe passes the output of `ps aux` to the `head` utility.

By default, `head` displays the first ten lines of its input.

With the normal process-list header present, this produces the
header and up to nine process entries.

This provides a manageable view of a potentially large process
listing.

### Filtering Process Information

The following command pattern was practiced:

```text
ps aux | grep <name>
```

The placeholder `<name>` represents the process-related search
pattern and must be replaced before execution.

Commands containing angle-bracket placeholders are illustrative
syntax and must not be entered literally into the shell.

Angle brackets have special shell meanings associated with
input and output redirection.

The following executable example illustrates process-output
filtering:

```bash
ps aux | grep ssh
```

The command filters the process listing for lines matching
the supplied pattern.

Because `grep` searches text rather than process identities,
its results can include unrelated commands containing the
same pattern or the filtering command itself.

A matching line should therefore be inspected before treating
it as the intended process.

### Process Identification Using pgrep

The following command patterns were practiced:

```text
pgrep <process>
pgrep -a <process>
```

The placeholder `<process>` represents the process-name pattern
and must be replaced before execution.

| Command | Purpose |
|---|---|
| `pgrep` | Identify matching process IDs |
| `pgrep -a` | Display matching PIDs and associated command lines |

By default, `pgrep` uses a regular expression to match process
names.

On Linux, the process name used for default matching is normally
limited to 15 characters.

The `-a` option displays the associated command line but does
not change the default matching scope to the full command line.

The `-f` option can be used when full command-line matching
is required.

A matching process name alone does not guarantee identification
of the intended process instance.

Multiple processes can share the same name or match the same
regular expression.

The associated PID, ownership, command line, and operational
role should be considered before performing process-control
operations.

Full command-line matching is supplementary guidance rather
than an additional procedure confirmed during this exercise.

## Process Resource Monitoring

Process activity was inspected using:

```bash
top
```

The utility provides periodically refreshed information about
system resource utilization and process activity.

The broader system baseline exercise also incorporated:

```bash
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head
```

These commands helped identify processes with relatively high
reported CPU or memory utilization.

Resource consumption was evaluated as diagnostic information
rather than automatic evidence of a defective process.

The `%CPU` value reported by `ps` generally reflects CPU usage
relative to the process lifetime, while `top` provides sampled
activity over applicable measurement intervals.

Detailed CPU, memory, swap, and load-average interpretation
is documented in the Linux system baseline document.

The process-management exercise builds on that baseline by
introducing controlled process inspection and termination.

## Shell Job Control

The following activities demonstrate Bash-style interactive
shell job control.

The demonstrated keyboard shortcuts and job-management commands
depend on an interactive shell with job control enabled and
appropriate terminal settings.

### Foreground Process Creation

A temporary process was created using:

```bash
sleep 1000
```

The command normally waits for 1,000 seconds unless interrupted
or otherwise terminated.

Because the command was started in the foreground, the
interactive shell waited for the foreground job to complete.

The sleep process provided a controlled workload for practicing
job management without intentionally disrupting a system service.

### Suspend the Foreground Job

While the sleep process was running, the following keyboard
shortcut was used:

```text
Ctrl+Z
```

Under normal interactive terminal settings, this causes the
terminal to send SIGTSTP to the foreground process group.

The sleep job was suspended rather than terminated.

The suspended job remained available for subsequent continuation.

### Inspect Shell Jobs

The suspended job was inspected using:

```bash
jobs
jobs -l
```

| Command | Purpose |
|---|---|
| `jobs` | Display jobs managed by the current shell |
| `jobs -l` | Display job information with process identifiers |

The commands provided visibility into the suspended job and
its associated process identifier.

### Job ID vs. Process ID

The exercise established an important distinction between
shell job identifiers and operating system process identifiers.

| Identifier | Scope | Application |
|---|---|---|
| Job ID | Current shell | Shell job-control operations |
| PID | Operating system process namespace | Process inspection and signaling |

The original documentation illustrates this distinction using
job ID `[1]` and PID `1344`.

These values represent the documented example rather than
permanent identifiers.

A shell job can contain one process or multiple processes,
such as those associated with a pipeline.

A job identifier therefore does not necessarily correspond
to a single process in every situation.

### Resume the Job in the Background

The suspended job was resumed using:

```bash
bg %1
```

The command continued job number 1 in the background.

The sleep process resumed execution while the shell became
available for additional commands.

The job number must correspond to the intended job in the
current shell.

### Return the Job to the Foreground

The background job was returned to the foreground using:

```bash
fg %1
```

The command brought the selected job into the foreground.

The shell again waited for the foreground job.

### Interrupt the Foreground Process

The foreground sleep process was interrupted using:

```text
Ctrl+C
```

Under normal interactive terminal settings, this causes the
terminal to send SIGINT to the foreground process group.

The temporary sleep process terminated.

The shell job list was subsequently inspected:

```bash
jobs
```

The documented result indicated that no active jobs remained
in the current shell.

This verified completion of the controlled job-management
sequence.

An empty shell job list does not establish that no other
processes are running elsewhere on the system.

### Start a Background Process Directly

The following command was also practiced:

```bash
sleep 1000 &
```

The trailing ampersand starts the command asynchronously,
allowing the shell to continue accepting commands.

This differs from starting a foreground process, suspending
it, and subsequently resuming it with `bg`.

### Job Control Workflow

```mermaid
flowchart TD
    A["sleep 1000"]
    B["Foreground Job"]
    C["Ctrl+Z"]
    D["Suspended Job"]
    E["bg %1"]
    F["Background Job"]
    G["fg %1"]
    H["Foreground Job"]
    I["Ctrl+C"]
    J["Process Terminated"]
    K["Verify with jobs"]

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
```

The diagram represents the documented controlled job-management
sequence.

### Job Control Verification Summary

| Activity | Documented Outcome |
|---|---|
| Foreground process creation | Successful |
| Process suspension | Successful |
| Shell job inspection | Completed |
| Job ID and PID identification | Completed |
| Background continuation | Successful |
| Foreground continuation | Successful |
| Foreground interruption | Successful |
| Final shell job inspection | No active jobs remained |
| Direct background execution | Successful |

## Process Termination with Signals

The signal-handling exercise used temporary sleep processes
to practice controlled process termination.

SIGTERM and SIGKILL were tested on separate processes.

The exercise did not involve terminating a production
application or a critical operating system process.

### SIGTERM — Termination Request

#### Step 1 — Create a Temporary Process

```bash
sleep 1000 &
```

A temporary background process was created for the termination
exercise.

#### Step 2 — Identify the Process

```bash
jobs -l
pgrep -a sleep
```

The commands were used to inspect the shell job and identify
the associated sleep process.

The process identifier was confirmed before sending a signal.

Process identification is important because multiple processes
can share the same executable name.

#### Step 3 — Send SIGTERM

The documented command pattern was:

```text
kill <PID>
```

The placeholder `<PID>` must be replaced with the verified
numeric process identifier.

By default, `kill` sends SIGTERM, signal number 15.

SIGTERM requests process termination.

A process can handle SIGTERM and perform appropriate cleanup
before exiting.

However, graceful cleanup is not guaranteed.

Depending on its implementation and current state, a process
may ignore, block, or delay handling the signal.

Sending a signal requires appropriate permissions.

On Linux, signal-delivery authorization generally depends
on the relationship between the sending and receiving
process credentials or applicable capabilities.

Successful signal delivery does not independently establish
that the target process has completed termination.

The shell reported:

```text
Terminated
```

This represents the documented shell notification rather than
a complete terminal-output capture.

#### Step 4 — Verify Process Termination

```bash
pgrep -a sleep
```

The documented verification returned no matching sleep
processes.

This supported the conclusion that the temporary process
had terminated.

The verification applied to the controlled lab environment
at the time of the exercise.

### SIGKILL — Forced Termination

#### Step 1 — Create a Separate Temporary Process

Another temporary sleep process was created.

This was a separate exercise rather than an escalation
following unsuccessful SIGTERM delivery.

#### Step 2 — Send SIGKILL

The documented command pattern was:

```text
kill -9 <PID>
```

The `-9` option specifies SIGKILL.

SIGKILL cannot be caught, blocked, or ignored by the target
process.

It does not allow the application to execute its normal
user-space cleanup handlers.

The shell reported:

```text
Killed
```

This represents the documented notification from the
controlled termination exercise.

SIGKILL is intended to force termination, but process
disappearance is not necessarily immediate in every
operating system condition.

For example, a process waiting in uninterruptible sleep
may remain present until the relevant kernel operation
allows termination to complete.

#### Step 3 — Interpret the Result

The recorded shell notification established that the
temporary job was killed.

A separate post-SIGKILL `pgrep` result is not reproduced
because it is not explicitly recorded in the relevant
source section.

### Signal Comparison

| Signal | Purpose |
|---|---|
| SIGINT | Interrupt a process |
| SIGTERM | Request process termination |
| SIGKILL | Force process termination |
| SIGTSTP | Request process suspension |
| SIGCONT | Continue a stopped process |

Symbolic signal names improve readability and portability.

Signal numbers are not necessarily identical across every
operating system and processor architecture.

### Process Termination Methodology

The exercise provides a foundation for selecting appropriate
signals during process-related troubleshooting.

```mermaid
flowchart TD
    A["Identify Affected Process"]
    B["Inspect Process and Confirm PID"]
    C["Assess Permissions and Operational Impact"]
    D["Send SIGTERM"]
    E["Verify Process State"]
    F{"Process Terminated?"}
    G["Verify Expected Outcome"]
    H["Investigate Remaining Process"]
    I{"Forced Termination Appropriate?"}
    J["Send SIGKILL"]
    K["Verify Process State"]
    L["Continue Investigation"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F -->|Yes| G
    F -->|No| H
    H --> I
    I -->|Yes| J
    I -->|No| L
    J --> K
```

The diagram represents supplementary troubleshooting methodology
derived from the documented signal-handling exercises.

It does not establish that SIGTERM failed or that actual
signal escalation was required during the original exercise.

## systemd Service Administration

The OpenSSH server was used to practice systemd service
inspection and administration.

The service was managed through the `ssh.service` unit.

A systemd service unit can manage multiple processes.

The main PID identifies the process systemd recognizes
as the primary process for the service, where applicable.

The service unit name can remain consistent while its
underlying process identifiers change.

The exercise investigated the relationship between service
state, process existence, journal history, and administrative
service-control operations.

## Controlled SSH Service-Level Outage

### Incident Overview

| Parameter | Description |
|---|---|
| Exercise type | Controlled service-level outage |
| Affected service | OpenSSH |
| Service unit | `ssh.service` |
| Initial condition | Active and running |
| Fault introduction | Intentional service shutdown |
| Administrative access | VirtualBox console |
| Investigation tools | `systemctl`, `pgrep`, `journalctl` |
| Final condition | Service and process recovery |
| Classification | Guided troubleshooting |

The service was intentionally stopped to practice diagnosing
a service availability condition.

This was not an unexpected production outage.

The exercise was performed through the VirtualBox console,
providing an administrative access path independent of SSH.

The term service-level outage refers to the documented
inactive service and absent matching sshd process.

Network listener unavailability and failed client connectivity
were not separately verified during this controlled exercise.

## Initial SSH Service Baseline

### Step 1 — Inspect the Working Service

Before introducing the controlled outage, the following
command was executed:

```bash
systemctl status ssh
```

The original lab documentation records the following
relevant service information:

```text
Loaded: loaded
Active: active (running)
Main PID: 832
```

These values represent documented excerpts rather than
a complete raw terminal-output capture.

### Baseline Interpretation

| Field | Interpretation |
|---|---|
| Loaded | systemd successfully loaded the unit |
| Active | Current high-level unit state |
| running | Service runtime substate |
| Main PID | Primary process associated with the service |

The service was active and running before the controlled
outage was introduced.

PID 832 identified the documented process instance at
that point in the exercise.

The working state provided a reference against which
the stopped service could be compared.

## Fault Introduction

The OpenSSH service was intentionally stopped using:

```bash
sudo systemctl stop ssh
```

The command requested that systemd stop the service unit.

Because administrative access was available through the
VirtualBox console, the exercise did not depend on an
active SSH connection.

The service shutdown created a controlled condition for
investigating service state, process existence, and
journal evidence.

No external attack or application crash was introduced.

## Troubleshooting Investigation

### Step 1 — Inspect Service State

Following the controlled shutdown, the service was inspected:

```bash
systemctl status ssh
```

The original lab documentation records an approximate
result containing:

```text
Active: inactive (dead)

Previous Main PID: 832
code=exited
status=0/SUCCESS
```

This is a reconstructed excerpt based on the documented
observations rather than verbatim `systemctl` output.

The service was no longer active.

The recorded exit information indicated that the process
had exited successfully.

A successful exit status does not independently identify
who or what initiated a service shutdown.

The known intentional stop operation provided the
additional context required for this exercise.

### Step 2 — Verify Underlying Process State

The following command was executed:

```bash
pgrep -a sshd
```

The documented result returned no output.

No matching sshd process was identified by the command
at the time of verification.

The investigation therefore established two separate
observations:

| Diagnostic Source | Documented Finding |
|---|---|
| `systemctl status ssh` | Service inactive |
| `pgrep -a sshd` | No matching process identified |

Service state and process existence were evaluated
together rather than relying on a single diagnostic
command.

Process absence alone does not establish that every
possible socket or network listener associated with
a service is unavailable.

### Step 3 — Inspect Service Journal

Before restoring the service, the following command
was executed:

```bash
journalctl -u ssh
```

The command displays accessible journal entries associated
with the specified service unit.

The investigation was then narrowed to recent entries:

```bash
journalctl -u ssh -n 10
```

The `-n 10` option limits the output to the ten most
recent matching journal entries, where available.

Journal visibility depends on the permissions of the
calling user and the journal records retained by the system.

The original lab documentation describes a sequence
similar to:

```text
Stopping ssh.service - OpenBSD Secure Shell server...
ssh.service: Deactivated successfully.
Stopped ssh.service - OpenBSD Secure Shell server.
```

The messages represent approximate documented journal
content rather than a verbatim log export.

The sequence supported the conclusion that systemd
completed a clean service shutdown.

The journal findings were correlated with the known
intentional stop operation and recorded exit status.

### Step 4 — Correlate Diagnostic Findings

| Evidence | Documented Finding |
|---|---|
| Initial service state | Active and running |
| Fault introduction | Intentional systemctl stop |
| Subsequent service state | Inactive |
| Process inspection | No matching sshd process |
| Process exit status | `0/SUCCESS` |
| Service journal | Successful deactivation |

The combined findings supported the documented
conclusion that the service had been intentionally
stopped and had shut down cleanly.

The recorded evidence was consistent with an orderly
shutdown rather than an unexpected application crash.

## Root Cause Assessment

The immediate cause of the controlled service-level outage
was the intentional execution of:

```bash
sudo systemctl stop ssh
```

The service subsequently became inactive, and no
matching sshd process was identified.

The recorded exit status and journal messages supported
a successful service shutdown.

No underlying OpenSSH configuration defect, package
failure, authentication failure, or network fault was
established as part of this exercise.

The objective was to practice investigating a known
service availability condition before implementing
recovery.

## Resolution

After inspecting the service state, underlying process,
and journal evidence, the OpenSSH service was restored.

The following command was executed:

```bash
sudo systemctl start ssh
```

The command requested that systemd start the service unit.

Successful completion of a service-management command
was not treated as sufficient proof of recovery.

Additional service, process, and journal verification
was performed.

## Post-Resolution Verification

### Step 1 — Verify Service State

```bash
systemctl status ssh
```

The documented result included:

```text
Active: active (running)
```

The service returned to its active running state.

This established recovery at the systemd service-state
level.

### Step 2 — Verify Process Existence

```bash
pgrep -a sshd
```

A new sshd process identifier appeared following
service restoration.

This established that a matching OpenSSH process
was present after recovery.

The exact new PID from this particular start operation
is not reproduced because it is not specified in the
relevant source section.

### Step 3 — Inspect Recent Service Journal Entries

```bash
journalctl -u ssh -n 5
```

The recent service journal was inspected as part of
the recovery verification.

The original lab documentation records successful
service restoration but does not reproduce the complete
five-entry journal output.

No additional startup messages or timestamps are
invented.

### Recovery Verification Summary

| Verification Layer | Command | Documented Result |
|---|---|---|
| Service state | `systemctl status ssh` | Active and running |
| Process existence | `pgrep -a sshd` | New process identified |
| Journal history | `journalctl -u ssh -n 5` | Reviewed |

The documented verification established service and
process recovery within Ubuntu Server.

A dedicated TCP listener test and end-to-end SSH
connection test are not claimed as part of this
specific controlled outage procedure.

Subsequent remote SSH administration was successfully
established during a separate lab activity.

## Service Troubleshooting Methodology

```mermaid
flowchart TD
    A["Service-Level Failure"]
    B["Inspect Service State"]
    C["Inspect Associated Processes"]
    D["Review Recent Journal Entries"]
    E["Correlate Findings"]
    F["Determine Appropriate Corrective Action"]
    G["Restore Service"]
    H["Verify Service State"]
    I["Verify Process State"]
    J["Review Recent Logs"]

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

The exercise emphasized investigating a service failure
before immediately restarting the affected service.

Collecting evidence before remediation can preserve
useful diagnostic context and help distinguish between
different failure conditions.

Additional listener and application connectivity testing
may be required to establish complete service recovery
in an operational environment.

## Active vs. Enabled Service State

Runtime service state and unit-file enablement were inspected
separately.

### Runtime State Verification

The following command was executed:

```bash
systemctl is-active ssh
```

Documented result:

```text
active
```

The command reports the current active state of the
specified unit.

For this OpenSSH service, the previously documented
status output also established the running substate.

An active unit is not necessarily associated with
a continuously running process in every systemd
service type.

### Unit Enablement Verification

The following command was executed:

```bash
systemctl is-enabled ssh
```

Documented result:

```text
enabled
```

Enablement describes the unit-file installation state.

For a typical enabled service, the applicable unit
installation links support activation through relevant
systemd targets or dependencies.

This commonly supports automatic service activation
during system startup.

An enabled service is not necessarily running at the
current moment.

Enablement does not guarantee successful startup
following a reboot.

A disabled service may still be started manually or
activated through another mechanism.

### Service State Comparison

| Runtime State | Unit-File State | Interpretation |
|---|---|---|
| Active | Enabled | Active now and enabled |
| Active | Disabled | Active now despite being disabled |
| Inactive | Enabled | Not active despite being enabled |
| Inactive | Disabled | Not active and disabled |

These combinations illustrate the distinction between
runtime state and unit-file enablement.

They are not an exhaustive list of every possible
systemd unit state.

Services can also be activated through dependencies,
sockets, timers, or other mechanisms.

The exercise verified that `ssh.service` was active
and enabled.

It did not establish that every alternative activation
mechanism had been inspected.

No separate enablement configuration change is claimed
as part of this procedure.

## Service Restart & PID Verification

### Step 1 — Establish the Existing Process Identifier

During a subsequent service-restart exercise, the
documented SSH service process had PID:

```text
1479
```

### Step 2 — Restart the Service

The following command was executed:

```bash
sudo systemctl restart ssh
```

The command requested a service restart through systemd.

### Step 3 — Inspect the New Process Identifier

Following the restart, the documented service process
had PID:

```text
1494
```

### Restart Verification Results

| Parameter | Before Restart | After Restart |
|---|---|---|
| Service unit | `ssh.service` | `ssh.service` |
| Process identifier | 1479 | 1494 |

The observed PID change demonstrated that the service
unit retained its identity while the underlying
process instance changed.

The PID values belong to this separate restart exercise.

They are not presented as the initial PID and recovery
PID from the earlier controlled outage.

A changed PID supports identification of a new process
instance but does not independently establish complete
application functionality.

## Broader Journal Investigation

The lab also incorporated system journal inspection
beyond the OpenSSH service.

### Error-Priority and Boot-Specific Inspection

The following commands were executed:

```bash
journalctl -p err -n 20
journalctl -b -p err
journalctl -b -1 -p err
```

| Command | Investigation Scope |
|---|---|
| `journalctl -p err -n 20` | Up to twenty recent error-priority or more severe entries |
| `journalctl -b -p err` | Current-boot entries at error priority or higher severity |
| `journalctl -b -1 -p err` | Previous-boot entries at error priority or higher severity |

The selected priority includes emergency, alert, critical,
and error messages.

Previous-boot investigation depends on retained journal
records being available.

Journal visibility also depends on the calling user's
permissions.

### Documented Historical Observations

Historical journal entries included references associated
with:

- PAM and `pam_lastlog.so`.
- `vmwgfx`.
- RETBleed.

The original documentation records these categories
without reproducing complete log messages.

The entries were treated as diagnostic information
requiring correlation rather than automatically
identifying them as the cause of a current problem.

No corrective changes were made solely because these
historical entries appeared in the journal.

The historical journal entries were not attributed
to the controlled SSH service outage.

Detailed application logging and broader log-analysis
procedures are separate administration activities.

## Supplementary Diagnostic Commands

The following commands provide additional diagnostic
options for similar process and service investigations.

Unless explicitly identified otherwise, they represent
supplementary examples rather than additional procedures
confirmed during the original exercise.

### Targeted Process Inspection

```text
ps -p <PID> -o pid,ppid,user,stat,etime,%cpu,%mem,cmd
```

The placeholder `<PID>` must be replaced with the
verified numeric process identifier.

The command provides a focused view of a selected process.

| Field | Purpose |
|---|---|
| PID | Process identifier |
| PPID | Parent process identifier |
| USER | Effective user |
| STAT | Process state and additional flags |
| ETIME | Elapsed process lifetime |
| %CPU | Reported CPU utilization |
| %MEM | Reported memory utilization |
| CMD | Associated command line |

### Exact Process-Name Matching

```bash
pgrep -x sshd
pgrep -a -x sshd
```

The `-x` option requires the supplied pattern to match
the complete process name.

This can reduce unintended partial-name matches during
process identification.

The `-a` option additionally displays the associated
command line.

Exact process-name matching does not independently
establish that a particular matching process is the
intended administrative target.

### Explicit Signal Names

```text
kill -TERM <PID>
kill -KILL <PID>
```

These command patterns use symbolic signal names rather
than numeric signal identifiers.

They correspond to SIGTERM and SIGKILL respectively.

The placeholders must be replaced with verified numeric
process identifiers before execution.

Signals should only be sent with appropriate permissions
and after assessing operational impact.

### Service Properties and Unit Configuration

```bash
systemctl show ssh -p ActiveState -p SubState -p MainPID
systemctl cat ssh
```

| Command | Purpose |
|---|---|
| `systemctl show` | Inspect selected systemd unit properties |
| `systemctl cat` | Display backing unit files and applicable drop-ins |

These commands can provide additional visibility into
service runtime state, main process identifiers, unit
definitions, and configuration overrides.

### Socket Activation Inspection

```bash
systemctl status ssh.socket
systemctl list-sockets --all
```

These commands can help identify socket-based activation
mechanisms where applicable.

The presence and configuration of `ssh.socket` depend
on the installed OpenSSH package and system configuration.

Stopping `ssh.service` does not necessarily disable
a separately active socket capable of triggering
service activation.

No socket activation configuration change is claimed
during the original controlled outage.

### Network Listener Verification

The following command provides a supplementary method
of inspecting listening TCP sockets:

```bash
sudo ss -tlnp
```

| Option | Purpose |
|---|---|
| `-t` | Display TCP sockets |
| `-l` | Display listening sockets |
| `-n` | Display numerical addresses and ports |
| `-p` | Display associated process information where available |

The command can help distinguish service-state recovery
from network listener availability.

During subsequent SSH troubleshooting in Homelab 1,
the documented command was:

```bash
sudo ss -tlnp | grep :22
```

This filtered the listening TCP socket output for
lines containing the specified text pattern.

The filter is a textual search rather than an exact
TCP port comparison.

Matching output must therefore be inspected to confirm
the intended local listening port.

The filtered command belongs to the subsequent SSH
connectivity exercise.

Neither listener command is presented as a confirmed
verification step during the original controlled
service-level outage.

### Current-Boot Service Journal

```bash
journalctl -u ssh -b -n 20 --no-pager
```

The command limits journal inspection to the current
boot, the specified service unit, and up to twenty
recent matching entries.

The `--no-pager` option displays output without
opening the configured pager.

Results depend on accessible and retained journal
records.

## Documented Verification Results

| Verification Area | Documented Outcome |
|---|---|
| Process enumeration and filtering | Completed |
| Process identification | Completed |
| Process resource inspection | Completed |
| Foreground and background execution | Successful |
| Process suspension and continuation | Successful |
| Shell job inspection | Completed |
| Foreground interruption | Successful |
| SIGTERM exercise | Successful |
| Post-SIGTERM process inspection | No matching process |
| Separate SIGKILL exercise | Successful |
| Initial SSH service baseline | Active and running |
| Controlled service shutdown | Completed |
| Stopped service-state verification | Inactive |
| Stopped process-state verification | No matching sshd process |
| Service journal investigation | Completed |
| Clean shutdown assessment | Supported |
| Service restoration | Successful |
| Post-recovery service state | Active and running |
| Post-recovery process inspection | New process identified |
| Post-recovery journal inspection | Completed |
| Runtime state verification | Active |
| Unit enablement verification | Enabled |
| Service restart | Completed |
| Restart PID verification | 1479 to 1494 |
| Broader journal investigation | Completed |
| Current and previous boot inspection | Completed |

The documented results establish successful controlled
process-management exercises and OpenSSH service-level
recovery.

They do not establish comprehensive network service
availability, application security, or production
infrastructure validation.

## Evidence-Based Troubleshooting

The exercise reinforced several practical distinctions:

- Shell job identifiers and process IDs have different scopes.
- A suspended process has not necessarily terminated.
- Process-name matching requires verification of the intended
  process instance.
- Successful signal delivery does not independently establish
  completed process termination.
- SIGTERM requests termination without guaranteeing cleanup.
- SIGKILL does not permit normal application cleanup.
- Service state, process existence, and listener availability
  provide different diagnostic information.
- Successful process exit does not independently identify
  the shutdown initiator.
- Unit enablement is distinct from runtime service state.
- A changed PID does not establish complete application
  functionality.
- Historical journal errors require correlation before
  being attributed to a current incident.

The documented methodology emphasized investigation,
targeted remediation, and verification at the affected
infrastructure layer.

## Supplementary Security Considerations

### Confidentiality

Process listings and system journal entries can contain
environment-specific or sensitive information.

Potentially sensitive information includes:

- Usernames.
- Process command-line arguments.
- Authentication tokens.
- Credentials passed as command arguments.
- Internal filesystem paths.
- Service configuration details.
- Network addresses.
- Authentication-related journal entries.

Complete process listings and journal exports should
be reviewed before public disclosure.

The documentation includes only the process identifiers,
service information, and recorded observations necessary
to explain the controlled exercises.

Credentials, authentication tokens, private keys, and
unnecessary host-specific identifiers are not reproduced.

### Integrity

Process and service management operations can affect
application behavior and system configuration.

Before sending a signal, the intended process should
be identified and its operational role understood.

Process identifiers can be reused after termination.

An outdated PID can therefore refer to a different
process from the one originally investigated.

Forced termination can interrupt application cleanup,
pending writes, transactions, and other operations.

Process signals and service-management operations should
be performed with appropriate authorization and
operating system permissions.

Administrative privileges should not be used to bypass
process or service access restrictions without an
authorized operational requirement.

The controlled exercise used disposable sleep processes
and an intentionally stopped lab service.

No critical production process or unrelated application
was intentionally terminated.

### Availability

Stopping or restarting a service can affect dependent
applications and active users.

OpenSSH service changes can also affect remote
administrative access.

The controlled SSH outage was performed through the
VirtualBox console, providing an access path that
did not depend on the affected SSH service.

Similar operations in remotely administered environments
should incorporate:

- Identification of affected services and dependencies.
- Assessment of active users and connections.
- Appropriate change authorization.
- Preservation of relevant diagnostic evidence.
- Alternative administrative access.
- Recovery and rollback planning.
- Post-change service and process verification.
- Network listener and application connectivity testing.

These considerations represent supplementary operational
guidance rather than additional production procedures
performed during the lab.

## Technical Skills Demonstrated

### Linux Process Administration

- Process enumeration
- Process ownership inspection
- Process identifier verification
- Process-output filtering
- Process resource inspection
- Process-state interpretation
- Targeted process identification

### Shell Job Management

- Foreground process execution
- Background process execution
- Process suspension
- Shell job inspection
- Background job continuation
- Foreground job continuation
- Job ID and PID differentiation

### Signal-Based Process Management

- SIGINT interpretation
- SIGTSTP interpretation
- SIGTERM-based termination
- SIGKILL-based termination
- Process termination verification
- Signal selection and escalation principles

### systemd Service Administration

- Service-state inspection
- Service baseline establishment
- Controlled service shutdown
- Service startup and restart
- Main process identification
- Runtime state verification
- Unit enablement verification
- Service restart PID comparison

### Logging & Troubleshooting

- Service-specific journal inspection
- Recent journal-entry filtering
- Error-priority filtering
- Current-boot investigation
- Previous-boot investigation
- Service and process evidence correlation
- Root cause assessment
- Post-resolution verification

### Security & Operational Awareness

- Process and journal confidentiality
- Process-target verification
- Controlled administrative operations
- Signal authorization awareness
- Remote access availability awareness
- Service dependency considerations
- Evidence-based remediation

## Professional Relevance

This exercise demonstrates practical Linux administration
and infrastructure troubleshooting skills relevant to:

- Linux Support Technician
- Linux Support Engineer
- Technical Support Engineer
- Network Operations Center (NOC) Technician
- IT Infrastructure Support
- Junior Linux System Administrator

The exercise emphasizes investigating process and service
conditions before implementing corrective actions.

These skills are applicable to initial server health
investigations, application support, service availability
troubleshooting, and remote infrastructure administration.

The controlled OpenSSH outage also demonstrates the
importance of preserving administrative access while
investigating an affected service.

## Documentation & Evidence

This document is based on the original written Homelab 1
administration and troubleshooting records.

Relevant sections of the primary lab document include:

- Section 10 — Process administration.
- Section 11 — System performance and process monitoring.
- Section 12 — Shell job control.
- Section 13 — Process termination with signals.
- Section 14 — systemd service administration.
- Section 15 — SSH service baseline.
- Section 16 — Controlled SSH service outage.
- Section 17 — Service journal investigation.
- Section 18 — SSH service recovery.
- Section 19 — Active versus enabled service state.
- Section 20 — Service restart and PID verification.
- Section 21 — Broader journal investigation.
- Sections 22–23 — Subsequent SSH connectivity investigation.
- Section 55.4 — Consolidated controlled SSH service outage.
- Section 56 — Final lab environment.

The documented process identifiers and service-state
observations are retained from the original written
lab records.

Approximate service-status excerpts and journal messages
are identified as reconstructed representations rather
than verbatim terminal captures.

The Mermaid diagrams represent reconstructed workflows
and supplementary troubleshooting methodology.

Supplementary diagnostic commands and operational
considerations are distinguished from procedures
confirmed during the original guided exercise.

## Lab Scope & Limitations

This exercise was completed within a controlled local
virtualization environment.

The activities represent guided practical administration
and troubleshooting rather than professional production
experience or an independently completed incident.

The process-management exercises used temporary sleep
processes.

SIGTERM and SIGKILL were tested separately.

No actual escalation following unsuccessful SIGTERM
delivery is claimed.

The controlled OpenSSH service-level outage was
intentionally introduced through systemd service
administration.

Service recovery was verified through service state,
process existence, and journal inspection.

A complete network listener and end-to-end SSH connectivity
test was not documented as part of this specific recovery
procedure.

The subsequent remote SSH administration exercise provides
separate evidence of functional remote access.

The original documentation does not establish that
every socket activation mechanism, service dependency,
or affected connection was inspected during the outage.

Historical journal entries were reviewed without
implementing unsupported corrective changes.

Dedicated screenshots and complete raw terminal-output
records are not included in the relevant written
lab documentation.

The original lab records contain inconsistent Ubuntu
point releases of 24.04.4 and 24.04.5.

Ubuntu Server 24.04 LTS is therefore used throughout
this document.

Supplementary commands and security recommendations
are not presented as additional completed lab activities.

## Final Status

The documented process and service administration
exercises were successfully completed.

The temporary process-management exercises established
practical experience with:

- Process identification and inspection.
- Foreground and background execution.
- Shell job control.
- Process suspension and continuation.
- SIGTERM and SIGKILL.
- Process termination verification.

The controlled OpenSSH service-level outage was
investigated and successfully resolved.

The final documented service state was:

```text
Active: active (running)
```

The service was also verified as enabled.

The subsequent restart exercise demonstrated a process
identifier change from 1479 to 1494.

The completed activities provided a foundation for
subsequent Linux service administration, remote access
troubleshooting, application support, and structured
incident investigation.

---

## Related Documentation

- [Linux System Baseline & Resource Verification](../01-server-deployment/system-baseline.md)
- [Linux Network Configuration & Connectivity Verification](../01-server-deployment/network-configuration.md)
