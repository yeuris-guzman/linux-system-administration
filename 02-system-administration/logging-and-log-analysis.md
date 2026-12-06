# Linux Logging & Log Analysis

## Overview

This document covers Linux system journal investigation, application log analysis, command-line text processing, live remote monitoring, and scheduled-task output verification within the Ubuntu Server homelab.

I practiced investigating service events using journalctl, interpreting historical errors, searching simulated application logs, combining diagnostic commands, and observing new log entries through simultaneous SSH sessions.

These activities were subsequently applied to scheduled-task verification using cron.

**Activity classification:** Foundational guided administration and troubleshooting.

## Objectives

- Inspect service-specific system journal entries.
- Investigate controlled service shutdown and recovery events.
- Filter journal entries by severity and boot.
- Correlate historical errors with current system behavior.
- Generate simulated application log entries.
- Search and filter logs using grep.
- Inspect recent file contents using tail.
- Combine diagnostic commands using pipelines.
- Navigate and search files interactively using less.
- Locate configuration and diagnostic files using find.
- Monitor application logs through simultaneous SSH sessions.
- Verify scheduled-task execution through journal and file evidence.

## Lab Environment

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 |
| Hypervisor | Oracle VirtualBox |
| Guest operating system | Ubuntu Server 24.04 LTS |
| Virtual machine | Ubuntu-Server01 |
| Administrative account | labadmin |
| Remote administration | OpenSSH |
| Service manager | systemd |
| System logging | systemd journal |
| Practice workspace | /home/labadmin/support-lab |
| Simulated application log | logs/application.log |
| Scheduled-task service | cron |
| Scheduled-task output | cron-test.log |

## Technologies & Tools

- Ubuntu Server
- systemd
- journalctl
- systemctl
- OpenSSH
- pgrep
- grep
- tail
- less
- find
- Linux shell pipelines and redirection
- cron

---

## 1. Linux Logging Architecture

Linux systems can generate diagnostic information through multiple logging mechanisms.

The foundational exercise used two distinct sources of log information:

| Log source | Purpose |
|---|---|
| systemd journal | Inspect service activity, system messages, and historical events. |
| Simulated application log | Practice text searching, filtering, and live file monitoring. |

A third output file was subsequently generated through scheduled cron execution.

```mermaid
flowchart TD
    A["Linux System"] --> B["System Services"]
    A --> C["Simulated Application Events"]
    A --> D["Scheduled Tasks"]
    B --> E["systemd Journal"]
    C --> F["application.log"]
    D --> G["cron-test.log"]
    E --> H["journalctl"]
    F --> I["grep, tail, less"]
    G --> J["cat, tail"]
```

The system journal contained actual service and system events.

The application log contained deliberately simulated events generated for the exercise.

The cron output file contained timestamps produced through the documented scheduled command.

These evidence sources are not interchangeable.

Journal availability depends on logging configuration, retention, permissions, and the availability of the relevant records.

The exercise did not establish a centralized logging infrastructure.

---

## 2. Service-Specific Journal Inspection

I inspected SSH-related journal entries using:

```bash
journalctl -u ssh
```

The `-u` option filters available journal entries associated with the specified systemd unit.

To narrow the inspection to recent entries:

```bash
journalctl -u ssh -n 10
```

The `-n 10` option limits the displayed results to the ten most recent matching entries, when available.

### Diagnostic Purpose

Service-specific journal inspection can help identify:

- Service startup and shutdown activity.
- Configuration-related failures.
- Authentication-related messages.
- Process termination information.
- Relevant historical events.

The journal provides historical evidence that complements current service and process inspection.

A historical journal message does not independently establish the current operational state of a service.

---

## 3. Controlled SSH Service Event Analysis

Before establishing routine remote SSH administration, I performed a controlled SSH service shutdown and recovery exercise through the local VirtualBox console.

Using the local console preserved an administrative access path while SSH service behavior was investigated.

### Step 1 — Stop the SSH Service

```bash
sudo systemctl stop ssh
```

This deliberately stopped the SSH service.

The initiating administrative action was known because the outage was intentionally created for the exercise.

### Step 2 — Inspect Service State

```bash
systemctl status ssh
```

The original documentation records approximately:

```text
Active: inactive (dead)
Previous Main PID: 832
code=exited
status=0/SUCCESS
```

This is a reconstructed representation of the documented observations rather than a verbatim retained terminal capture.

The successful process exit status supported the conclusion that the controlled service shutdown was orderly.

### Step 3 — Inspect the Underlying Process

```bash
pgrep -a sshd
```

The original lab documents that no matching process output was returned.

This provided additional evidence that the previously running SSH daemon was no longer present in the process check.

The absence of a matching sshd process does not independently establish that every SSH-related listening socket is unavailable.

### Step 4 — Inspect Service History

```bash
journalctl -u ssh
journalctl -u ssh -n 10
```

The original source describes a sequence similar to:

```text
Stopping ssh.service - OpenBSD Secure Shell server...
ssh.service: Deactivated successfully.
Stopped ssh.service - OpenBSD Secure Shell server.
```

Together with the documented `status=0/SUCCESS` observation, these messages supported the conclusion that the service underwent a clean shutdown rather than an unexpected crash.

An orderly shutdown message does not independently identify the person or mechanism that initiated a shutdown.

In this exercise, the initiating action was established separately through the deliberate service-stop command.

### Investigation Summary

| Evidence source | Documented observation |
|---|---|
| Service status | Inactive |
| Process exit status | 0/SUCCESS |
| Process inspection | No matching sshd output |
| Journal | Orderly service shutdown |
| Initiating action | Controlled administrative service stop |

---

## 4. SSH Service Recovery Verification

After investigating the controlled shutdown, I restored the service.

```bash
sudo systemctl start ssh
```

Recovery was verified using:

```bash
systemctl status ssh
pgrep -a sshd
journalctl -u ssh -n 5
```

The original lab documents:

- The service returned to `active (running)`.
- A new sshd process appeared.
- Recent service journal entries were inspected.

The exact new PID from this recovery exercise was not retained.

A later service restart exercise documented a separate PID transition. That later transition is not substituted for the earlier recovery result.

### Recovery Verification Layers

```mermaid
flowchart TD
    A["Controlled SSH Shutdown"] --> B["Inspect Service State"]
    B --> C["Inspect Process State"]
    C --> D["Review Journal Evidence"]
    D --> E["Restore SSH Service"]
    E --> F["Verify Active Service"]
    F --> G["Verify Running Process"]
    G --> H["Inspect Recovery Journal"]
```

The exercise established service-level shutdown and recovery.

It did not independently establish the absence of every SSH-related listening socket during the outage or an immediate successful remote login after restoration.

The subsequent remote SSH administration exercise established successful end-to-end access separately.

See [Process & Service Management](process-and-service-management.md) and [SSH Configuration & Troubleshooting](../03-remote-administration/ssh-configuration-and-troubleshooting.md).

---

## 5. Journal Severity Filtering

Beyond inspecting SSH-specific entries, I practiced filtering broader system journal information by message priority.

### Error-Priority Inspection

```bash
journalctl -p err -n 20
```

This displayed up to twenty recent available journal entries matching the selected priority filter.

The `-p err` filter includes error-priority messages and messages with higher severity.

### Syslog Severity Levels

| Numerical priority | Severity | Included by `-p err` |
|---|---|---|
| 0 | Emergency | Yes |
| 1 | Alert | Yes |
| 2 | Critical | Yes |
| 3 | Error | Yes |
| 4 | Warning | No |
| 5 | Notice | No |
| 6 | Informational | No |
| 7 | Debug | No |

Lower numerical values represent higher severity.

The filter does not independently establish that every returned message is relevant to the current incident.

Message severity is one factor in prioritizing investigation.

### Current Boot Inspection

```bash
journalctl -b -p err
```

This filters available error-or-higher-priority messages associated with the current boot.

### Previous Boot Inspection

```bash
journalctl -b -1 -p err
```

This filters available error-or-higher-priority messages associated with the preceding boot represented in the journal.

Previous-boot investigation is useful when an issue occurred before a reboot.

The availability of previous-boot entries depends on journal persistence and retention.

An absence of previous-boot records does not establish that no earlier errors occurred.

---

## 6. Historical Error Interpretation

During the broader journal investigation, the original lab documented historical entries involving:

| Message category | General diagnostic context |
|---|---|
| PAM | Authentication-related activity. |
| pam_lastlog.so | Messages associated with a PAM module. |
| vmwgfx | Virtual graphics driver-related activity. |
| RETBleed | CPU security or mitigation-related messages. |

These categories were treated as evidence requiring correlation.

The complete original message contents were not retained.

The entries do not independently establish:

- An active authentication failure.
- A currently malfunctioning graphics subsystem.
- Successful exploitation of a vulnerability.
- A confirmed cause of an unrelated service incident.

### Evidence Correlation

A relevant log entry should be evaluated against:

- Its timestamp.
- The affected service or application.
- The reported symptoms.
- Current system state.
- Other diagnostic observations.
- Recent configuration changes, when known.

```mermaid
flowchart TD
    A["Historical Error Identified"] --> B["Check Timestamp"]
    B --> C["Identify Related Component"]
    C --> D["Compare with Reported Symptoms"]
    D --> E["Inspect Current System State"]
    E --> F{"Evidence Supports Relevance?"}
    F -->|No| G["Retain as Context"]
    F -->|Yes| H["Continue Targeted Investigation"]
```

No configuration changes were made solely because an error appeared in the journal.

This reinforced the distinction between finding an error message and establishing a root cause.

---

## 7. Simulated Application Logging Environment

The earlier filesystem administration exercise established a dedicated practice workspace.

```text
/home/labadmin/support-lab/
├── server.conf
├── notes.txt
└── logs/
    └── application.log
```

This structure represents the documented practice environment rather than an original terminal capture.

### Working Directory Verification

The documented workspace was accessed using:

```bash
cd ~/support-lab
pwd
```

Recorded working directory:

```text
/home/labadmin/support-lab
```

The application log was therefore accessible using the relative path:

```text
logs/application.log
```

Its corresponding absolute path was:

```text
/home/labadmin/support-lab/logs/application.log
```

The practice log was deliberately created for learning Linux text-processing and monitoring techniques.

It was not generated by a deployed production application.

See [Package & File Management](package-and-file-management.md) for the original workspace creation sequence.

---

## 8. Generating Simulated Log Events

I generated simulated application events using output redirection.

The original source records the following command pattern:

```bash
echo "MESSAGE" >> logs/application.log
```

`MESSAGE` represents the simulated event text.

The original lab confirms that the log contained informational, warning, and error entries.

The complete original sequence of event messages was not retained.

### Illustrative Log Entries

```text
INFO Application started
WARNING Response delayed
ERROR Connection failed
```

These entries are explanatory examples rather than verbatim original log records.

### Output Redirection

| Operator | General behavior |
|---|---|
| `>` | Redirect standard output, normally truncating an existing target file. |
| `>>` | Redirect standard output in append mode. |

The documented exercise used append redirection to preserve existing log contents while adding new entries.

When using truncating redirection, the shell can open and truncate the target before the associated command executes.

Consequently, a command failure does not necessarily prevent an existing file from being truncated.

### Operational Considerations

Append redirection is useful for adding entries to an existing file.

However, it does not independently provide:

- Comprehensive concurrent logging guarantees.
- Structured event formatting.
- Log integrity protection.
- Log rotation.
- Centralized log collection.
- Automated alerting.

These capabilities were outside the implemented scope of the exercise.

---

## 9. Log Searching with grep

I practiced filtering the simulated application log using four documented grep commands.

### Case-Sensitive Searching

```bash
grep "ERROR" logs/application.log
```

This searches for lines matching the supplied pattern.

The command is case-sensitive by default.

### Case-Insensitive Searching

```bash
grep -i "error" logs/application.log
```

The `-i` option ignores case distinctions during matching.

### Display Matching Line Numbers

```bash
grep -n "ERROR" logs/application.log
```

The `-n` option includes the input line number associated with each matching line.

### Combine Search Options

```bash
grep -in "error" logs/application.log
```

This combines case-insensitive matching with line-number display.

### Search Option Summary

| Option | Purpose |
|---|---|
| No additional option | Default pattern matching. |
| `-i` | Ignore case distinctions. |
| `-n` | Include matching line numbers. |
| `-in` | Combine both options. |

GNU grep uses basic regular expressions by default.

The original patterns were simple text expressions.

Matching line numbers represent positions within the input at the time of inspection. They are not permanent event identifiers.

### Exit Status Interpretation

For ordinary grep execution:

| Exit status | Meaning |
|---|---|
| 0 | At least one matching line was selected. |
| 1 | No matching lines were selected. |
| 2 | An error occurred. |

No matching output should be interpreted in context.

An unsuccessful search does not automatically establish that no relevant incident occurred.

The search may have used an incorrect pattern, inspected the wrong file, or encountered unavailable evidence.

---

## 10. Inspecting Recent Log Entries

### Default End-of-File Inspection

```bash
tail logs/application.log
```

By default, tail displays the final ten lines of the selected input, when available.

### Limit the Displayed Output

```bash
tail -n 3 logs/application.log
```

This displays the final three lines.

The original exercise used both commands to inspect the end of the simulated application log.

### Beginning vs. End of File

| Utility | General purpose |
|---|---|
| `head` | Inspect the beginning of input. |
| `tail` | Inspect the end of input. |

The original source discusses this distinction.

A separate head command was not established as an executed action during this logging exercise.

### Evidence Interpretation

Application logs commonly receive new entries at the end of a file.

However, the final lines are not necessarily the most recent events according to their embedded timestamps.

Delayed writes, imported records, clock differences, or other application behavior can affect event ordering.

File position and event chronology should therefore be interpreted separately when necessary.

---

## 11. Combining Commands with Pipelines

I combined tail and grep to inspect error entries within a limited portion of the log.

### Documented Command

```bash
tail -n 4 logs/application.log | grep "ERROR"
```

The pipeline performs two operations:

1. tail reads the final four lines of the application log.
2. grep searches that output for lines matching ERROR.

```mermaid
flowchart TD
    A["application.log"] --> B["tail -n 4"]
    B --> C["Final Four Lines"]
    C --> D["grep ERROR"]
    D --> E["Matching Error Lines"]
```

The pipe operator connects the standard output of the first command to the standard input of the second command.

### Pipeline Scope

This command does not search the entire application log.

It searches only the lines produced by tail.

No matching output therefore does not establish that the complete file contains no errors.

### Supplementary Pipeline Diagnostics

In Bash, a pipeline normally returns the exit status of its final command.

An earlier command may fail without its exit status becoming the overall pipeline status.

A supplementary way to inspect the individual command statuses is:

```bash
tail -n 4 logs/application.log | grep "ERROR"
printf '%s\n' "${PIPESTATUS[@]}"
```

The second command must inspect the Bash pipeline status information before another command replaces it.

Another supplementary Bash option is:

```bash
set -o pipefail
```

With pipefail enabled, a pipeline returns the status of the rightmost command that exits unsuccessfully, or zero if all commands succeed.

These are additional diagnostic techniques, not separately documented operations from the original logging exercise.

---

## 12. Interactive Log Inspection

I opened the simulated application log interactively using:

```bash
less logs/application.log
```

This allowed the file to be navigated and searched without displaying its entire contents at once.

The original lab confirms that navigation and searching were practiced.

The exact individual keyboard actions were not retained in the primary exercise narrative.

### Supplementary Navigation Reference

| Key or command | Purpose |
|---|---|
| Space | Move forward approximately one screen. |
| `b` | Move backward approximately one screen. |
| `g` | Move to the beginning of the file. |
| `G` | Move to the end of the file. |
| `/pattern` | Search forward for a pattern. |
| `?pattern` | Search backward for a pattern. |
| `n` | Repeat the search in its original direction. |
| `N` | Repeat the search in the opposite direction. |
| `q` | Exit less. |

These controls are provided as supplementary reference.

### File Inspection Tool Selection

| Utility | Typical use |
|---|---|
| `cat` | Display or concatenate file contents. |
| `less` | Interactively navigate and search text. |
| `grep` | Select lines matching a pattern. |
| `tail` | Inspect the end of a file or follow appended data. |

The appropriate utility depends on the size of the input and the information required.

---

## 13. Locating Configuration & Diagnostic Files

I practiced locating files from the current working directory.

### Search by Filename

```bash
find . -name "server.conf"
```

This searches the directory hierarchy beginning at the current directory for objects whose names match the supplied pattern.

### Search Using a Wildcard

```bash
find . -name "*.txt"
```

This searches for names matching the supplied wildcard pattern.

The quotation marks prevent the shell from expanding the wildcard before passing it to find.

The original exercise documents both commands.

### Supplementary Regular-File Filter

```bash
find . -type f -name "*.txt"
```

The `-type f` expression restricts matching results to regular files.

This is a supplementary refinement rather than an additional recorded action from the original exercise.

### File Discovery vs. Content Searching

| Requirement | Appropriate utility |
|---|---|
| Locate an unknown configuration file path. | find |
| Locate matching text within a known log file. | grep |
| Inspect the end of a known log file. | tail |
| Interactively navigate a known file. | less |

The exercise demonstrated that locating a resource and investigating its contents are separate administrative operations.

---

## 14. Live Application Log Monitoring

I used two simultaneous SSH sessions to simulate observing application behavior while a new event occurred.

### SSH Session 1 — Start Monitoring

```bash
tail -f logs/application.log
```

The command remained running in the foreground while waiting for additional data.

### SSH Session 2 — Generate a Simulated Event

```bash
echo "ERROR Web service health check failed" >> logs/application.log
```

This appended a deliberately simulated error message to the application log.

### Observed Result

The original source confirms that the following entry immediately appeared in the first SSH session:

```text
ERROR Web service health check failed
```

The recorded observation establishes that the newly appended entry was displayed during live monitoring.

The description of the entry appearing immediately is qualitative and does not represent a measured monitoring latency.

### Monitoring Architecture

```mermaid
flowchart TD
    A["SSH Session 2"] --> B["Append Simulated Error"]
    B --> C["logs/application.log"]
    D["SSH Session 1"] --> E["tail -f"]
    C --> E
    E --> F["New Entry Displayed"]
```

### Monitoring Cleanup

After observing the new entry, I stopped the foreground monitoring process using:

```text
Ctrl+C
```

In a normal interactive terminal configuration, this sends SIGINT to the foreground process group.

The original lab confirms that the monitoring command was stopped.

### Evidence Boundaries

The exercise established:

- Simultaneous remote SSH sessions.
- Live monitoring of a selected file.
- Controlled generation of a simulated event.
- Observation of the newly appended entry.
- Foreground monitoring cleanup.

The error message did not establish an actual web service health-check failure.

The exercise did not implement a real application health-check mechanism or automated monitoring platform.

---

## 15. Log Rotation Considerations

The original monitoring exercise used:

```bash
tail -f logs/application.log
```

GNU tail normally follows the open file descriptor when using its default follow behavior.

If an application log is renamed and replaced during rotation, following the original descriptor may continue monitoring the old file rather than the replacement.

### Supplementary Filename-Following Examples

```bash
tail -F logs/application.log
```

The equivalent long-option form is:

```bash
tail --follow=name --retry logs/application.log
```

This requests filename-based following and continued retry behavior when the file becomes unavailable.

These commands can be useful when monitoring logs that may be replaced.

The appropriate monitoring behavior depends on the application's logging and rotation mechanism.

The original exercise did not establish:

- Executed log rotation.
- Configured logrotate policies.
- Monitoring across a demonstrated rotation event.
- Guaranteed collection of every event during file replacement.

These considerations are supplementary operational guidance.

---

## 16. Scheduled-Task Log Analysis

The later cron exercise connected scheduled-task administration with the logging techniques practiced earlier.

### Step 1 — Verify Scheduler State

```bash
systemctl status cron
systemctl is-enabled cron
```

The original lab records the scheduler as:

```text
active
enabled
```

These observations established current service activity and enablement configuration as separate properties.

Enablement does not independently establish successful operation after a future reboot.

### Step 2 — Inspect the User Crontab

```bash
crontab -l
```

This inspected the current user's scheduled tasks.

### Step 3 — Configure the Test Schedule

```bash
crontab -e
```

The following entry was added:

```cron
* * * * * date >> /home/labadmin/support-lab/cron-test.log
```

The five asterisks configured the command to run every minute under normal cron scheduling conditions.

The command generated a timestamp and appended its standard output to the specified absolute file path.

### Step 4 — Verify the Configuration

```bash
crontab -l
```

The configured schedule was inspected after editing.

### Step 5 — Verify Automatic Output

```bash
cat ~/support-lab/cron-test.log
```

The original source confirms that multiple timestamps appeared without manually executing the date command.

This provided functional evidence that the scheduled task produced its intended output.

The complete original timestamp values were not retained.

### Step 6 — Inspect Scheduler Journal Activity

```bash
journalctl -u cron --since "10 minutes ago"
```

This inspected available cron-related journal entries within the specified relative time window.

Scheduler journal entries can provide evidence of attempted command execution.

They do not necessarily establish successful command completion or correct output.

The automatically generated timestamps provided separate functional evidence.

### Verification Architecture

```mermaid
flowchart TD
    A["cron Service Active"] --> B["User Crontab Configured"]
    B --> C["Schedule Evaluated"]
    C --> D["date Command Executed"]
    D --> E["Output Appended"]
    E --> F["cron-test.log"]
    F --> G["Inspect Generated Timestamps"]
    C --> H["Inspect cron Journal"]
```

---

## 17. Scheduled-Task Cleanup & Verification

After verifying that the test schedule worked, I reopened the user crontab.

```bash
crontab -e
```

The test entry was removed.

### Verify Schedule Removal

```bash
crontab -l
```

The original source confirms that the test schedule was no longer present.

Removing the schedule did not delete the existing output file.

### Inspect Remaining Output

```bash
tail -n 2 ~/support-lab/cron-test.log
```

After waiting and checking again, no new timestamp appeared.

This established that no additional scheduled output was observed during the documented post-cleanup observation period.

It does not establish indefinite future behavior.

Removing a scheduled entry also does not necessarily terminate a command that is already running.

### Scheduled-Task Evidence Summary

| Verification stage | Documented outcome |
|---|---|
| Scheduler state | Active and enabled. |
| Schedule configuration | Every-minute test entry added. |
| Configuration verification | Entry inspected using crontab -l. |
| Automatic execution | Multiple timestamps appeared. |
| Journal inspection | Recent cron activity reviewed. |
| Schedule cleanup | Test entry removed. |
| Post-cleanup configuration | Removal verified. |
| Post-cleanup output | No new timestamp during observation. |

See [Scheduled Task Administration](scheduled-task-administration.md) for the complete scheduled-task exercise.

---

## 18. Structured Log-Based Troubleshooting

The following methodology combines the documented exercises with supplementary diagnostic guidance.

Not every step was required or executed during each original practical activity.

### Step 1 — Identify the Reported Symptom

Determine:

- Affected service or application.
- Reported failure.
- Approximate incident time.
- Expected behavior.
- Relevant recent changes, when known.

### Step 2 — Inspect Current System State

Use appropriate service, process, network, or filesystem checks.

Do not rely exclusively on historical logs when determining current availability.

### Step 3 — Identify Relevant Log Sources

Determine whether the investigation requires:

- Service-specific journal entries.
- Broader system journal entries.
- Application logs.
- Scheduled-task output.
- Other relevant diagnostic records.

### Step 4 — Narrow the Evidence

Filter by relevant criteria such as:

- Service or unit.
- Time window.
- Boot.
- Severity.
- Search pattern.

Ensure that the selected filter does not unintentionally exclude important evidence.

### Step 5 — Correlate Events

Compare log entries with:

- Reported symptoms.
- Current system state.
- Process and service observations.
- Configuration information.
- Other available evidence.

### Step 6 — Identify a Supported Cause

Distinguish confirmed findings from possible contributing conditions.

Do not treat an unrelated historical error as an established root cause.

### Step 7 — Apply and Verify a Targeted Correction

When a corrective action is justified, verify both the resulting system state and the intended functional outcome.

### Step 8 — Document the Evidence

Record:

- Original symptom.
- Relevant diagnostic commands.
- Observed results.
- Supported cause, when established.
- Actual corrective actions.
- Verification results.
- Remaining uncertainties.

```mermaid
flowchart TD
    A["Identify Reported Symptom"] --> B["Inspect Current State"]
    B --> C["Identify Relevant Logs"]
    C --> D["Filter and Correlate Evidence"]
    D --> E{"Cause Supported?"}
    E -->|No| F["Collect Additional Evidence"]
    F --> C
    E -->|Yes| G["Apply Targeted Correction"]
    G --> H["Verify Functional Outcome"]
    H --> I["Document Findings"]
```

---

## 19. Supplementary Diagnostic Commands

The following commands extend the original logging and troubleshooting exercises.

Their inclusion does not establish that they were executed during the documented practical sequence.

### System Journal Diagnostics

| Command | Purpose |
|---|---|
| `journalctl -u ssh -b --no-pager` | Inspect available SSH journal entries from the current boot without using a pager. |
| `journalctl -u ssh -f` | Follow new journal entries associated with SSH. |
| `journalctl -k -b` | Inspect available current-boot kernel messages. |
| `journalctl --list-boots` | List boots represented in available journal records. |
| `journalctl --disk-usage` | Report disk usage associated with journal files. |

Journal access may require additional privileges depending on the account and system configuration.

### Literal Text Searching

```bash
grep -F "ERROR" logs/application.log
```

The `-F` option treats the supplied pattern as a fixed string rather than a regular expression.

### Search for Multiple Event Categories

```bash
grep -Ein 'ERROR|WARNING' logs/application.log
```

This combines:

- Extended regular expressions.
- Case-insensitive matching.
- Matching line-number display.

The expression searches for lines matching either event category.

### Count Matching Lines

```bash
grep -c "ERROR" logs/application.log
```

This counts matching lines rather than every individual occurrence of the pattern.

### Inspect Surrounding Context

```bash
grep -n -C 3 "ERROR" logs/application.log
```

This displays matching lines with line numbers and up to three surrounding lines on each side.

Nearby context can help explain the circumstances associated with a matching event.

### Time Configuration Inspection

```bash
timedatectl status
```

This can provide information about system time, timezone, and synchronization status.

Accurate time information is important when correlating events across systems.

The original exercise did not establish an independent time synchronization audit.

### Network Listener Inspection

```bash
sudo ss -ltnp
```

This inspects listening TCP sockets and available associated process information.

It can complement service and journal investigation when troubleshooting network-accessible applications.

A journal message or active service state does not independently establish successful end-to-end connectivity.

---

## 20. Security & Operational Considerations

### Confidentiality

System and application logs may contain sensitive information, including:

- Account names.
- Internal network addresses.
- Authentication-related information.
- Application paths.
- Session identifiers.
- Credentials or tokens recorded unintentionally.

Access to diagnostic records should be limited according to operational requirements.

Logs should be inspected and appropriately redacted before public disclosure.

The original application log used simulated event data.

The exercise did not establish a comprehensive log-access security assessment.

### Integrity

Logs can support incident investigation, but their reliability depends on how they are generated, stored, protected, and retained.

Important considerations include:

- Authorized write access.
- Accurate timestamps.
- Event completeness.
- Retention and rotation behavior.
- Protection against unauthorized modification.
- Reliable collection and preservation.

The exercise demonstrated local log inspection and event correlation.

It did not implement tamper-resistant logging, cryptographic log verification, or forensic evidence acquisition.

### Availability

Diagnostic records should remain available when required for troubleshooting.

Excessive log growth, insufficient storage, permission problems, and retention policies can affect access to relevant evidence.

The original exercise did not implement automated log rotation, storage monitoring, or centralized log redundancy.

These remain supplementary operational considerations.

---

## 21. Documented Verification Results

### System Journal Investigation

| Verification activity | Recorded outcome |
|---|---|
| Controlled SSH service stop | Completed. |
| Service state inspection | Inactive service observed. |
| Process exit status | 0/SUCCESS recorded. |
| Process inspection | No matching sshd output. |
| Shutdown journal inspection | Orderly shutdown messages observed. |
| SSH service restoration | Completed. |
| Recovery service state | Active and running. |
| Recovery process inspection | New sshd process observed. |
| Recovery journal inspection | Completed. |
| Severity filtering | Completed. |
| Current-boot inspection | Completed. |
| Previous-boot inspection | Completed. |
| Historical error interpretation | Correlated rather than treated as automatic root cause. |

### Application Log Analysis

| Verification activity | Recorded outcome |
|---|---|
| Simulated event generation | Informational, warning, and error entries created. |
| grep searching | Four documented search variations practiced. |
| Recent file inspection | Default tail and three-line inspection practiced. |
| Pipeline filtering | Final four lines filtered for ERROR. |
| Interactive file inspection | Navigation and searching practiced using less. |
| File discovery | Two documented find searches practiced. |
| Simultaneous SSH sessions | Established. |
| Live log monitoring | Completed. |
| Simulated health-check error | Appended and observed. |
| Monitoring cleanup | Completed using Ctrl+C. |

### Scheduled-Task Log Verification

| Verification activity | Recorded outcome |
|---|---|
| Scheduler inspection | Active and enabled. |
| Test schedule creation | Completed. |
| Configuration verification | Completed. |
| Automatic output generation | Multiple timestamps observed. |
| Scheduler journal inspection | Completed. |
| Test schedule removal | Completed. |
| Post-cleanup verification | No new timestamp during the observation period. |

The documented activities were successfully completed within their stated scope.

---

## 22. Technical Skills Demonstrated

### System Logging

- Inspecting service-specific journal entries.
- Investigating controlled service shutdown and recovery.
- Filtering journal entries by severity.
- Inspecting current and previous boot records.
- Correlating historical messages with current system behavior.

### Application Log Analysis

- Generating controlled simulated events.
- Using append redirection.
- Searching logs with grep.
- Combining case-insensitive searching and line-number display.
- Inspecting recent file contents with tail.
- Combining commands through pipelines.
- Navigating and searching files with less.
- Locating diagnostic files using find.

### Remote Monitoring

- Maintaining simultaneous SSH sessions.
- Following an application log in real time.
- Generating a controlled test event from a separate session.
- Observing newly appended log entries.
- Stopping foreground monitoring.

### Scheduled-Task Verification

- Inspecting scheduler state.
- Verifying scheduled-task configuration.
- Inspecting automatic command output.
- Reviewing scheduler journal information.
- Verifying schedule removal and subsequent output behavior.

### Diagnostic Reasoning

- Distinguishing historical evidence from current system state.
- Correlating multiple diagnostic sources.
- Avoiding unsupported root cause conclusions.
- Separating simulated events from actual service incidents.
- Verifying operational results rather than relying exclusively on command completion.

## 23. Professional Relevance

The documented activities are relevant to entry-level Linux administration, Network Operations Center support, infrastructure operations, technical support, and application support.

Examples of related responsibilities include:

- Investigating unavailable services.
- Reviewing service and application logs.
- Searching diagnostic records for relevant events.
- Monitoring application behavior during troubleshooting.
- Correlating reported symptoms with system activity.
- Investigating scheduled-task failures.
- Documenting supported findings and verification results.

The exercise demonstrates practical command-line investigation and evidence-based troubleshooting within a controlled Linux environment.

---

## 24. Documentation & Evidence

This document is based on the original Homelab 1 written records.

### Primary Source

- Lab-1 Primary Lab Document
  - Sections 16–18: Controlled SSH service shutdown, investigation, and recovery.
  - Section 21: Broader journal investigation.
  - Sections 39–40: Practice workspace and path recognition.
  - Sections 41–47: Simulated application logging, text processing, file discovery, and live monitoring.
  - Sections 50–54: Scheduled-task administration and output verification.

### Evidence Classification

The original written records establish the practical commands, configuration values, observations, and documented outcomes.

The system journal investigation involved actual system and service events.

The application log contained deliberately simulated events.

The cron output file contained timestamps produced through the documented scheduled task.

Diagrams, reconstructed output, and illustrative log entries are documentation aids rather than original terminal captures.

Supplementary commands and operational recommendations are identified separately from the documented practical activities.

## 25. Lab Scope & Limitations

The foundational exercise established local Linux log investigation, command-line text processing, simultaneous SSH monitoring, and scheduled-task output verification.

The inspected original source passages do not establish:

- Complete original journal output.
- Complete original simulated application log contents.
- Exact recovery PID from the controlled SSH service restoration.
- Exact individual less navigation actions.
- Measured live-monitoring latency.
- An actual web service health-check failure.
- Implementation of a production application monitoring system.
- Configured log rotation.
- Centralized logging or SIEM integration.
- Automated alerting.
- Tamper-resistant log storage.
- Independent time synchronization verification.
- Forensic log acquisition or chain-of-custody procedures.
- Comprehensive production logging security or retention policies.

The original lab does not include retained screenshots or raw terminal captures for these exercises.

## 26. Final Status

**Status: Foundational practical exercises completed.**

The documented activities established successful service journal investigation, severity and boot filtering, simulated application log analysis, command-line text processing, live remote monitoring, and scheduled-task output verification.

The exercise demonstrated practical diagnostic techniques while preserving the distinction between observed evidence, simulated events, supplementary knowledge, and confirmed operational outcomes.

---

## Related Documentation

- [System Administration Overview](README.md)
- [Process & Service Management](process-and-service-management.md)
- [Package & File Management](package-and-file-management.md)
- [Storage & Filesystem Management](storage-and-filesystem-management.md)
- [Scheduled Task Administration](scheduled-task-administration.md)
- [SSH Configuration & Troubleshooting](../03-remote-administration/ssh-configuration-and-troubleshooting.md)
- [Guided Practice Scenarios](../04-troubleshooting/guided-practice/README.md)
- [INC-003 — Scheduled Task Failure](../04-troubleshooting/completed-incidents/INC-003-scheduled-task-failure.md)
- [INC-005 — Scheduled Log Update Failure](../04-troubleshooting/completed-incidents/INC-005-scheduled-log-update-failure.md)
- [INC-006 — Application Logging Failure](../04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md)
- [Command Reference](../documentation/command-reference.md)
- [Troubleshooting Methodology](../documentation/troubleshooting-methodology.md)
