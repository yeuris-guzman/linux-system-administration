# Linux Troubleshooting Methodology & Diagnostic Decision Workflows

## Overview

This document establishes a structured troubleshooting methodology based on the Ubuntu Server & Remote Administration homelab.

The methodology emphasizes evidence collection, dependency analysis, fault isolation, targeted remediation, and functional verification.

It consolidates troubleshooting principles developed through foundational Linux administration exercises, guided troubleshooting practice, and six independently completed troubleshooting tickets.

The objective is to demonstrate technical reasoning, diagnostic decision-making, and systematic problem resolution rather than command memorization alone.

## Objectives

- Establish the reported problem and affected functionality.
- Identify affected systems, services, accounts, and resources.
- Investigate relevant technical dependencies.
- Collect and interpret diagnostic evidence.
- Distinguish symptoms from contributing causes.
- Identify multiple faults when applicable.
- Apply the smallest justified corrective action.
- Retest the originally affected functionality.
- Distinguish runtime recovery from persistent configuration.
- Document findings, corrective actions, and verification boundaries.
- Preserve confidentiality, integrity, and availability.
- Recognize when further investigation or escalation is necessary.

## Documentation Scope

This document consolidates the topics covered in the original Lab 1 Linux Troubleshooting Quick Reference & Decision Guide.

Additional technical clarifications, diagnostic workflows, and independent incident mappings connect these principles to practical Linux administration and infrastructure support.

The workflows represent recommended troubleshooting approaches.

They do not establish that every listed diagnostic command, corrective action, or verification procedure was executed during every exercise.

Actual incident-specific actions and results are documented separately in the corresponding technical documents and completed independent incident reports.

## Lab Environment

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 Pro |
| Guest operating system | Ubuntu Server 24.04 LTS |
| Virtualization platform | Oracle VirtualBox |
| Virtual machine | Ubuntu-Server01 |
| Guest hostname | `ubuntu-server01` |
| Network interface | `enp0s3` |
| Observed IPv4 address | `10.0.2.15/24` |
| Virtual NAT gateway | `10.0.2.2` |
| Administrative account | `labadmin` |
| Practice account | `junior1` |
| Service manager | systemd |
| Task scheduler | cron |
| Remote administration | OpenSSH |
| Package management | APT |

The observed IPv4 addressing represents the controlled lab configuration rather than guaranteed permanent DHCP assignments.

---

## 1. General Troubleshooting Methodology

### Core Troubleshooting Principle

The foundational troubleshooting methodology follows four fundamental stages:

1. Inspect.
2. Understand.
3. Act.
4. Verify.

Administrative changes should follow evidence collection and interpretation rather than precede them.

### Structured Troubleshooting Lifecycle

```mermaid
flowchart TD
    A["Identify Reported Symptom"]
    B["Establish Scope and Impact"]
    C["Identify Relevant Dependencies"]
    D["Collect Diagnostic Evidence"]
    E["Identify Contributing Fault"]
    F{"Correction Justified and Authorized?"}
    G["Apply Targeted Correction"]
    H["Retest Original Functionality"]
    I{"Required Functionality Restored?"}
    J["Verify Relevant System State"]
    K["Document Findings and Limitations"]
    L["Investigate Remaining Symptoms"]
    M{"Further Investigation Appropriate?"}
    N["Preserve Evidence and Escalate"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F -->|"Yes"| G
    F -->|"No"| N
    G --> H
    H --> I
    I -->|"Yes"| J
    J --> K
    I -->|"No"| L
    L --> M
    M -->|"Yes"| D
    M -->|"No"| N
    N --> K
```

### Troubleshooting Stages

| Stage | Purpose |
|---|---|
| Symptom identification | Establish the reported problem |
| Scope identification | Determine affected resources and impact |
| Evidence collection | Inspect relevant system state |
| Fault isolation | Identify contributing technical causes |
| Remediation | Apply justified corrective actions |
| Functional verification | Retest the originally affected operation |
| State verification | Confirm relevant runtime and configuration state |
| Documentation | Record findings and limitations |
| Escalation | Transfer unresolved issues when appropriate |

### Operational Principles

- Avoid assuming the cause before collecting evidence.
- Investigate relevant dependencies.
- Preserve useful diagnostic information.
- Avoid unnecessary restarts and reboots.
- Avoid broad permission changes.
- Confirm process identity before termination.
- Make targeted and authorized changes.
- Retest after corrective actions.
- Continue investigating when additional symptoms remain.
- Escalate when the required action exceeds available authorization or expertise.

Successful command execution does not independently establish successful incident resolution.

---

## 2. Master Troubleshooting Decision Map

Different symptoms require different diagnostic starting points.

```mermaid
flowchart TD
    A["Identify Reported Problem"]

    A --> B["Network Connectivity"]
    A --> C["System Performance"]
    A --> D["Service or Process"]
    A --> E["Remote SSH Access"]
    A --> F["Permissions and Ownership"]
    A --> G["Storage and File Creation"]
    A --> H["Logging and Application Output"]
    A --> I["Scheduled Tasks"]
    A --> J["Package Management"]
    A --> K["Virtualization"]

    B --> B1["Interface, Address, Route, DNS"]
    C --> C1["CPU, Memory, Load, Processes"]
    D --> D1["Unit, Process, Listener, Logs"]
    E --> E1["TCP Path, SSH, Authentication"]
    F --> F1["Identity, Groups, Ownership, Mode"]
    G --> G1["Mount, Capacity, Inodes, Access"]
    H --> H1["Location, Content, Time, Output"]
    I --> I1["Scheduler, Task, Identity, Destination"]
    J --> J1["Package State, Metadata, Dependencies"]
    K --> K1["Guest, Hypervisor, Host"]
```

The map identifies initial investigation paths rather than mandatory troubleshooting sequences.

The appropriate sequence depends on the reported symptoms and available evidence.

A single incident may involve multiple technical domains.

---

## 3. Network Connectivity Troubleshooting

### Common Symptoms

- Server cannot reach external networks.
- Network interface lacks an expected IP address.
- Local gateway appears unreachable.
- Hostname resolution fails.
- Required application connectivity fails.

### Interface and Address Inspection

```bash
ip link
ip addr
```

Determine whether:

- The expected interface exists.
- The interface is administratively enabled.
- Lower-layer and operational state are appropriate.
- The expected IP address and prefix are present.

Administrative UP state, lower-layer carrier indication, and operational state describe different aspects of interface availability.

An administratively enabled interface does not independently establish working connectivity.

### Routing Inspection

```bash
ip route
```

Determine whether:

- The expected connected route exists.
- The expected default route exists.
- The configured next hop is appropriate.
- The intended destination has an applicable routing path.

The default invocation normally displays the main IPv4 routing table.

Additional routing tables and policy-routing rules may affect route selection.

A missing default route does not necessarily prevent access to every external destination if applicable more-specific routes exist.

### Supplementary Destination-Specific Routing Check

```bash
ip route get 8.8.8.8
```

This command examines the route the kernel would select for the specified destination under the supplied routing context.

It does not transmit a connectivity test packet or independently establish destination reachability.

### Connectivity Testing

```bash
ping -c 4 10.0.2.2
ping -c 4 8.8.8.8
```

The first command tests ICMP reachability to the observed virtual NAT gateway.

The second command tests ICMP reachability to an external IPv4 destination.

ICMP filtering, rate limiting, or destination behavior can affect ping results independently of application connectivity.

A gateway that does not respond to ICMP echo requests may still forward traffic.

### Name Resolution

```bash
resolvectl status
resolvectl query google.com
```

These commands support investigation of resolver configuration and name resolution.

Successful resolution may involve cached information or another configured resolution mechanism.

It does not independently establish that a particular upstream DNS server was contacted successfully.

### Application Connectivity

Reference command syntax:

```text
curl -I <URL>
```

Replace the placeholder with an appropriate authorized destination.

For HTTP and HTTPS, `curl -I` requests response headers using the HEAD method.

An HTTP response provides application-layer evidence beyond basic ICMP reachability.

However:

- An HTTP error response may still demonstrate successful communication with a responding server.
- A successful HEAD request does not establish that every application function is operational.
- Some applications do not support HEAD requests.
- The exact destination used during the foundational HTTPS verification is not established by this reference example.

### Network Diagnostic Workflow

```mermaid
flowchart TD
    A["Reported Connectivity Failure"]
    B["Inspect Interface and Address"]
    C{"Interface and Address Appropriate?"}
    D["Investigate Link or Address Configuration"]
    E["Inspect Destination Routing"]
    F{"Applicable Route Available?"}
    G["Investigate Routing Configuration"]
    H["Test Relevant Network Reachability"]
    I{"Required IP Connectivity Available?"}
    J["Investigate Local Path, NAT, Filtering or Upstream Network"]
    K["Test Name Resolution if Required"]
    L{"Required Resolution Available?"}
    M["Investigate Resolver Configuration"]
    N["Test Required Application Protocol"]
    O{"Original Functionality Available?"}
    P["Investigate Transport, TLS or Application"]
    Q["Document Verification"]

    A --> B
    B --> C
    C -->|"No"| D
    C -->|"Yes"| E
    D --> B
    E --> F
    F -->|"No"| G
    G --> E
    F -->|"Yes"| H
    H --> I
    I -->|"No"| J
    J --> H
    I -->|"Yes"| K
    K --> L
    L -->|"No"| M
    M --> K
    L -->|"Yes or Not Required"| N
    N --> O
    O -->|"No"| P
    P --> N
    O -->|"Yes"| Q
```

The workflow represents a recommended diagnostic sequence.

Individual tests should be selected according to the original connectivity requirement.

### Diagnostic Interpretation

| Observation | Investigation Direction |
|---|---|
| Expected interface missing | Device recognition or virtualization |
| Interface administratively down | Interface configuration |
| Expected IPv4 address missing | Address assignment or DHCP |
| Applicable route missing | Routing configuration |
| Gateway ping fails | Local path, gateway, or ICMP filtering |
| External IP connectivity fails | Routing, NAT, filtering, or upstream connectivity |
| IP connectivity works; resolution fails | Resolver configuration or name resolution |
| Resolution works; application fails | Transport, TLS, service, or application behavior |

These observations identify investigation directions rather than automatically proving a root cause.

### Related Documentation

- [Network Configuration](../01-server-deployment/network-configuration.md)
- [INC-001 — External Network Connectivity Failure](../04-troubleshooting/completed-incidents/INC-001-external-connectivity-failure.md)

---

## 4. Missing IP Configuration & Network Persistence

### Common Symptoms

- Expected network interface has no IPv4 address.
- Connectivity returns after manual intervention but fails following reboot.
- Persistent network configuration is missing or incorrect.

### Initial Investigation

```bash
ip link
ip addr
ip route
```

Investigate:

- Interface availability.
- Administrative and operational state.
- Virtual network adapter configuration.
- Virtual cable connection where applicable.
- DHCP or static address configuration.
- Persistent network configuration.
- Applicable network-management backend.

Missing IPv4 configuration does not automatically establish that Netplan requires modification.

### Runtime Interface Activation

Representative command:

```bash
sudo ip link set dev enp0s3 up
```

This requests administrative activation of the interface.

It does not independently establish successful DHCP assignment or persistent address configuration.

### Persistent Network Configuration

Inspect the applicable Netplan configuration before making changes.

After identifying and correcting the relevant YAML configuration:

```bash
sudo netplan generate
sudo netplan apply
```

`netplan generate` generates backend configuration from applicable Netplan settings.

`netplan apply` applies the configured network settings.

Successful generation does not establish that the resulting configuration provides the required connectivity.

Persistent behavior depends on the saved configuration, applicable backend, and successful subsequent activation.

### Verification

```bash
ip addr
ip route
ping -c 4 10.0.2.2
ping -c 4 8.8.8.8
```

Additional name-resolution and application tests should match the original requirement.

### Runtime vs. Persistent Configuration

| Operation | Configuration Scope |
|---|---|
| Manual interface activation | Runtime interface state |
| Manual route addition | Runtime routing state |
| Saved Netplan YAML | Persistent network configuration |
| Netplan application | Applies configured network settings |
| Post-reboot testing | Verifies observed persistence |

### Foundational Exercise Application

The foundational network recovery exercise demonstrated restoration of network configuration and subsequent persistence following reboot.

That result should not be attributed automatically to every later network incident.

INC-001 documented runtime routing recovery without independently establishing persistent routing recovery across reboot.

### Operational Considerations

Before modifying network configuration on a remotely administered server:

- Maintain an appropriate console or recovery path.
- Preserve the applicable configuration.
- Evaluate the effect on existing remote connections.
- Validate configuration where applicable.
- Verify connectivity after applying changes.
- Test persistence when required and authorized.

### Related Documentation

- [Network Configuration](../01-server-deployment/network-configuration.md)
- [Virtual Machine Deployment](../01-server-deployment/virtual-machine-deployment.md)

---

## 5. System Performance Troubleshooting

### Common Symptoms

- Server responds slowly.
- Applications experience delays.
- CPU utilization appears elevated.
- Available memory is reduced.
- System load increases unexpectedly.

### Initial Resource Inspection

```bash
top
uptime
free -h
```

These commands provide an initial view of CPU activity, system load, memory availability, and swap usage.

### Resource Interpretation

| Indicator | Investigation Direction |
|---|---|
| High CPU idle percentage | CPU largely idle during the measured interval |
| Low CPU idle percentage | Investigate CPU accounting categories |
| Reduced available memory | Investigate memory demand and pressure |
| Swap utilization | Evaluate alongside other memory indicators |
| Elevated load average | Investigate runnable and uninterruptible tasks |
| High process CPU usage | Evaluate the responsible workload |
| High process memory usage | Investigate process memory requirements |

Non-idle CPU accounting can include user time, system time, I/O wait, interrupt handling, steal time, and other categories.

Low idle time does not automatically establish that application computation is the primary performance problem.

Swap utilization alone does not establish current memory pressure.

### Load Average

Linux load averages represent averaged demand from runnable tasks and tasks in uninterruptible sleep over 1, 5, and 15 minutes.

Load average is not a CPU utilization percentage.

Interpret load relative to available processing resources, task states, workload behavior, and other performance indicators.

### Process-Level Investigation

```bash
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head
```

These commands identify processes with comparatively high reported CPU or memory utilization.

The CPU percentage reported by `ps` generally reflects CPU usage over the process lifetime.

The memory percentage reflects resident memory relative to physical memory.

These values should not be interpreted as complete measurements of current application performance.

### Performance Investigation Workflow

```mermaid
flowchart TD
    A["Reported Performance Issue"]
    B["Inspect CPU, Memory and Load"]
    C["Identify Dominant Resource Concern"]
    D["Inspect Relevant Processes"]
    E{"Workload Behavior Expected?"}
    F["Document Expected Activity and Continue Monitoring"]
    G["Investigate Process Purpose and Dependencies"]
    H{"Corrective Action Justified?"}
    I["Apply Authorized Correction"]
    J["Verify Resource and Application Behavior"]
    K["Continue Investigation or Escalate"]

    A --> B
    B --> C
    C --> D
    D --> E
    E -->|"Yes"| F
    E -->|"No"| G
    G --> H
    H -->|"Yes"| I
    I --> J
    H -->|"No"| K
```

High resource utilization may be legitimate for the current workload.

A process should not be terminated solely because it appears near the top of a resource listing.

### Related Documentation

- [System Baseline](../01-server-deployment/system-baseline.md)
- [Process & Service Management](../02-system-administration/process-and-service-management.md)

---

## 6. Process Identification & Controlled Termination

### Common Symptoms

- Process becomes unresponsive.
- Unexpected process remains active.
- Process consumes excessive resources.
- A workload requires controlled termination.

### Process Identification

Reference command syntax:

```text
pgrep -a PROCESS_NAME
ps aux | grep PROCESS_PATTERN
```

Replace the placeholders with appropriate process names or matching patterns.

By default, `pgrep` normally matches process names.

The `-a` option displays the matching process IDs and full command lines; it does not change matching to the full command line.

Text-based `grep` searches may match unrelated processes, including the search command itself.

Confirm the intended process identity before sending termination signals.

### Supplementary Exact Process-Name Matching

```bash
pgrep -a -x cron
```

The `-x` option requires an exact match against the applicable process name.

This example is supplementary diagnostic guidance.

### Controlled Termination Workflow

```mermaid
flowchart TD
    A["Problematic Process Suspected"]
    B["Identify Process and PID"]
    C["Evaluate Purpose and Dependencies"]
    D{"Termination Authorized?"}
    E["Request Termination with SIGTERM"]
    F["Verify Original Process State"]
    G{"Original Process Still Active?"}
    H["Verify Affected Functionality"]
    I["Investigate Remaining Process"]
    J{"Forceful Termination Justified?"}
    K["Reconfirm Process Identity and PID"]
    L["Send SIGKILL"]
    M["Continue Investigation or Escalate"]

    A --> B
    B --> C
    C --> D
    D -->|"Yes"| E
    D -->|"No"| M
    E --> F
    F --> G
    G -->|"No"| H
    G -->|"Yes"| I
    I --> J
    J -->|"Yes"| K
    K --> L
    L --> F
    J -->|"No"| M
```

### Termination Request

Reference syntax:

```text
kill PID
```

The default signal is SIGTERM.

SIGTERM requests termination and allows a process to handle the signal where supported.

It does not guarantee graceful shutdown or immediate termination.

### Forceful Termination

Reference syntax:

```text
kill -9 PID
```

SIGKILL cannot be caught, blocked, or ignored by the target process.

It prevents ordinary signal-handling cleanup.

Termination may still be delayed while a process remains in certain uninterruptible kernel operations.

### Signal Comparison

| Signal | Number | Purpose |
|---|---:|---|
| SIGTERM | 15 | Request termination |
| SIGKILL | 9 | Force termination |

### Verification Considerations

- Reconfirm process identity before additional termination attempts.
- Account for possible PID reuse.
- Determine whether the process is managed by a service manager.
- Investigate automatic process restarts where applicable.
- Verify the affected workload after termination.

For managed services, an appropriate service-management operation may be preferable to terminating an individual process.

### Foundational Exercise Boundary

The foundational lab included separate SIGTERM and SIGKILL exercises.

The SIGKILL exercise does not establish that SIGTERM failed against the same process.

### Related Documentation

- [Process & Service Management](../02-system-administration/process-and-service-management.md)

---

## 7. Shell Job Control

### Common Symptoms

- Foreground process occupies the terminal.
- A running command needs to be temporarily suspended.
- A stopped job needs to resume in the background.
- A background job needs to return to the foreground.

### Job Inspection

```bash
jobs
jobs -l
```

Shell job identifiers are distinct from Linux process identifiers.

Job-control operations normally apply to jobs associated with the current shell.

### Job-Control Operations

| Operation | Purpose |
|---|---|
| `Ctrl+Z` | Normally send SIGTSTP to the foreground process group |
| `jobs` | Inspect current shell jobs |
| `jobs -l` | Inspect jobs and associated PIDs |
| `bg %1` | Resume the specified stopped job in the background |
| `fg %1` | Move the specified job into the foreground |
| `Ctrl+C` | Normally send SIGINT to the foreground process group |

The job identifier must correspond to an existing job.

SIGTSTP and SIGINT do not guarantee the expected state transition in every process.

### Foundational Practice

The foundational lab used controlled `sleep` processes to practice:

- Foreground execution.
- Job suspension.
- Background execution.
- Foreground restoration.
- Process interruption.
- Job and process inspection.

### Diagnostic Principle

A process occupying a terminal does not necessarily require termination.

Shell job control may provide an appropriate alternative.

### Related Documentation

- [Process & Service Management](../02-system-administration/process-and-service-management.md)

---

## 8. Service & Application Availability Troubleshooting

### Common Symptoms

- Service is unavailable.
- Application cannot accept connections.
- Expected daemon process is missing.
- Required network port is not listening.
- Service stops unexpectedly.

### Service Inspection

Reference command syntax:

```text
systemctl status SERVICE
systemctl is-active SERVICE
pgrep -a PROCESS_NAME
```

Determine the expected unit type, process behavior, and application requirements.

Not every active systemd unit requires a continuously running process.

### Listener Inspection

For a service expected to accept TCP connections:

```bash
sudo ss -tlnp
```

Listener inspection is relevant when the affected service is expected to accept TCP connections.

A service may operate without a network listener.

### Journal Investigation

Reference syntax:

```text
journalctl -u SERVICE -n 10
```

Review relevant service history, startup failures, dependency errors, configuration errors, and recent events.

A historical error does not automatically establish the cause of a current outage.

### Service Troubleshooting Workflow

```mermaid
flowchart TD
    A["Service or Application Unavailable"]
    B["Inspect Unit State"]
    C["Inspect Expected Process and Listener"]
    D["Review Relevant Logs"]
    E["Investigate Configuration and Dependencies"]
    F{"Contributing Fault Identified?"}
    G["Determine Appropriate Correction"]
    H["Validate Configuration if Applicable"]
    I["Apply Authorized Correction"]
    J["Verify Relevant Runtime State"]
    K["Retest Original Functionality"]
    L{"Functionality Restored?"}
    M["Document Recovery"]
    N["Continue Investigation or Escalate"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F -->|"Yes"| G
    F -->|"No"| N
    G --> H
    H --> I
    I --> J
    J --> K
    K --> L
    L -->|"Yes"| M
    L -->|"No"| N
```

### Targeted Service Recovery

Depending on the identified fault, an appropriate corrective operation may include:

```text
sudo systemctl start SERVICE
```

Or, when justified:

```text
sudo systemctl restart SERVICE
```

These are separate operations.

A restart should not be used automatically when a service is reported unavailable.

Configuration errors, missing dependencies, authorization failures, and storage restrictions may require different corrective actions.

Where available, use a service-specific configuration validation mechanism before restarting a service following configuration changes.

### Verification Layers

| Layer | Verification |
|---|---|
| Unit state | `systemctl status` or `systemctl is-active` |
| Process state | `pgrep` or `ps` |
| Listener state | `ss`, where applicable |
| Service history | `journalctl` |
| Configuration | Appropriate validation mechanism |
| Application functionality | Retest the originally affected operation |

### Related Documentation

- [Process & Service Management](../02-system-administration/process-and-service-management.md)
- [Logging & Log Analysis](../02-system-administration/logging-and-log-analysis.md)

---

## 9. Service Runtime State & Startup Configuration

### Diagnostic Principle

Current service activity and unit enablement represent different administrative concerns.

### State Inspection

Reference command syntax:

```text
systemctl status SERVICE
systemctl is-active SERVICE
systemctl is-enabled SERVICE
```

### State Interpretation

| Attribute | Meaning |
|---|---|
| Loaded | Unit configuration has been loaded |
| Active | Unit is currently active according to its type |
| Inactive | Unit is not currently active |
| Failed | Unit entered a failed state |
| Enabled | Applicable unit enablement relationships exist |
| Disabled | Applicable unit enablement relationships are absent |

Other unit states and enablement classifications are possible.

### Common State Combinations

| Runtime State | Enablement | Interpretation |
|---|---|---|
| Active | Enabled | Currently active and enabled |
| Active | Disabled | Currently active without ordinary enablement |
| Inactive | Enabled | Currently inactive despite enablement |
| Inactive | Disabled | Currently inactive and disabled |

A disabled unit may still be activated through dependencies, socket activation, timers, or other mechanisms.

An enabled unit is not guaranteed to start successfully during a future boot.

### Runtime Recovery

```text
sudo systemctl start SERVICE
```

This requests current activation.

### Startup Configuration

```text
sudo systemctl enable SERVICE
```

This establishes applicable unit enablement relationships.

It does not necessarily start the service immediately.

### Post-Reboot Failure Investigation

If a service operates following manual activation but is unavailable after reboot:

1. Inspect current unit state.
2. Inspect unit enablement.
3. Review current-boot journal entries.
4. Investigate dependencies and configuration.
5. Correct the identified cause.
6. Verify current functionality.
7. Verify startup behavior when appropriate and authorized.

### Independent Incident Startup Verification

| Ticket | Documented Finding |
|---|---|
| INC-003 | Cron initially disabled; subsequently enabled |
| INC-004 | SSH service and socket enablement checked |
| INC-005 | Cron initially disabled; subsequently enabled |
| INC-006 | Cron confirmed enabled following recovery |

An additional enablement change was not documented in INC-004 or INC-006.

Actual reboot verification was not documented in these four independent incidents.

### Related Documentation

- [Process & Service Management](../02-system-administration/process-and-service-management.md)
- [Scheduled Task Administration](../02-system-administration/scheduled-task-administration.md)

---

## 10. Log & Journal Investigation

### Common Symptoms

- Application reports an unexplained error.
- Service stops unexpectedly.
- Historical failure requires investigation.
- Expected log output is missing.
- A controlled test requires live observation.

### File-Based Log Investigation

| Requirement | Command |
|---|---|
| Locate a filesystem entry | `find` |
| Inspect a large text file | `less` |
| Display a smaller file | `cat` |
| Locate matching text | `grep` |
| Inspect final file lines | `tail -n` |
| Observe additional file output | `tail -f` |

### Representative Log Investigation

```bash
find . -name "application.log"
less logs/application.log
grep -in "error" logs/application.log
tail -n 10 logs/application.log
```

These commands illustrate related diagnostic operations.

The correct log location must be established before inspection.

Search results may be incomplete because of access restrictions, retention, inaccessible paths, or unsuitable matching criteria.

Missing log entries do not independently establish that the associated event never occurred.

### Live Log Monitoring

```bash
tail -f logs/application.log
```

The foundational lab used two SSH sessions to observe simulated application log generation.

One session monitored the log while another appended a simulated error entry.

The exercise demonstrated live observation of newly written log content.

It did not establish an actual web service health-check failure.

### Supplementary Log-Rotation Consideration

```bash
tail -F logs/application.log
```

With GNU `tail`, `-F` follows the filename and retries when the file becomes unavailable.

This can be useful when a log is replaced or rotated.

Ordinary `tail -f` normally follows the opened file descriptor.

The `tail -F` example is supplementary guidance rather than a documented action from the foundational live-monitoring exercise.

### systemd Journal Investigation

Service-associated entries:

```text
journalctl -u SERVICE
```

Recent matching entries:

```text
journalctl -u SERVICE -n 10
```

Time-filtered entries:

```text
journalctl -u SERVICE --since "10 minutes ago"
```

Recent error-or-higher-severity entries:

```bash
journalctl -p err -n 20
```

The `err` priority filter includes error, critical, alert, and emergency entries.

Current-boot entries:

```bash
journalctl -b
```

Preceding available boot entries:

```bash
journalctl -b -1
```

Available journal evidence depends on access permissions, retention, and logging configuration.

Previous-boot entries may not be available.

### Log Correlation Workflow

```mermaid
flowchart TD
    A["Log Evidence Required"]
    B["Identify Relevant Source and Timeframe"]
    C{"Evidence Available and Accessible?"}
    D["Inspect and Filter Relevant Entries"]
    E["Compare with Reported Symptoms"]
    F{"Supporting Evidence Available?"}
    G["Correlate with System State"]
    H["Collect Additional Evidence"]
    I["Document Evidence Limitations"]
    J["Determine Supported Finding"]

    A --> B
    B --> C
    C -->|"Yes"| D
    C -->|"No"| I
    D --> E
    E --> F
    F -->|"Yes"| G
    G --> J
    F -->|"No"| H
    H --> B
```

### Log Interpretation

Before attributing a log entry to an incident, determine:

- Whether its timestamp matches the incident timeframe.
- Whether the affected service matches the reported symptom.
- Whether the message describes a relevant technical condition.
- Whether other evidence supports the interpretation.
- Whether the condition is current or historical.
- Whether the entry describes a cause, consequence, or unrelated event.

### Historical Error Interpretation

The foundational lab included PAM, vmwgfx, and RETBleed-related journal entries.

These entries were not automatically treated as the cause of the reported SSH connectivity issue.

An error message alone does not establish incident causation.

### Related Documentation

- [Logging & Log Analysis](../02-system-administration/logging-and-log-analysis.md)

---

## 11. SSH & Remote Connectivity Troubleshooting

### Common Symptoms

- SSH connection refused.
- SSH connection times out.
- SSH negotiation fails.
- Authentication fails.
- Expected SSH listener is unavailable.
- Remote administration becomes inaccessible.

### Lab Connection Path

```mermaid
flowchart TD
    A["Windows PowerShell SSH Client"]
    B["Host Endpoint 127.0.0.1:2222"]
    C["VirtualBox NAT Port Forwarding"]
    D["Guest Endpoint 10.0.2.15:22"]
    E["OpenSSH Listener and Service"]
    F["SSH Negotiation and Authentication"]
    G["Remote Shell Session"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
```

The host forwarding port and guest service port do not need to be identical.

The observed host-side forwarding endpoint was bound to the IPv4 loopback address.

This describes the configured direct access path rather than every possible indirect access mechanism.

### Host-Side TCP Testing

From Windows PowerShell:

```powershell
Test-NetConnection 127.0.0.1 -Port 2222
```

A successful TCP test establishes TCP connection availability to the tested endpoint at the time of testing.

It does not independently establish successful SSH negotiation, authentication, or remote shell access.

### Guest-Side Service Investigation

```bash
systemctl status ssh
systemctl is-active ssh
systemctl is-active ssh.socket
pgrep -a sshd
sudo ss -tlnp
```

SSH service state and socket state should be evaluated separately where socket activation is applicable.

With socket activation, systemd may maintain the listening socket and activate the associated SSH service when required.

An inactive SSH service does not necessarily establish that the socket is unavailable.

### Supplementary TCP/22 Listener Inspection

```bash
sudo ss -ltnp 'sport = :22'
```

This filters listening TCP sockets by local port 22.

The actual expected listening port must be established before applying the filter.

### Journal Investigation

```bash
journalctl -u ssh
```

Review relevant startup, shutdown, authentication, and service events.

Where socket activation is relevant, supplementary investigation may include:

```bash
journalctl -u ssh.socket
```

### SSH Configuration Validation

```bash
sudo sshd -t
```

This checks SSH daemon configuration validity and host-key sanity.

Successful validation does not independently establish:

- An available listening socket.
- Successful network connectivity.
- Successful authentication.
- Successful remote shell access.

### Verbose SSH Diagnostics

From Windows PowerShell:

```powershell
ssh -v -p 2222 labadmin@127.0.0.1
```

Verbose SSH output can help distinguish:

- TCP connection establishment.
- SSH protocol negotiation.
- Host-key verification.
- Authentication.
- Session establishment.

Review verbose diagnostic output before external publication because it may contain account names, host information, key fingerprints, and local filesystem paths.

### Diagnostic Interpretation

| Observation | Investigation Direction |
|---|---|
| Host TCP test fails | Endpoint, forwarding, filtering, or guest listener |
| SSH service inactive | Unit state and activation requirements |
| SSH socket inactive | Socket configuration and activation |
| Expected listener missing | Service, socket, or binding configuration |
| TCP succeeds but SSH negotiation fails | SSH protocol or configuration |
| Host-key verification fails | Host identity and trusted-key information |
| Authentication fails | Account, credentials, keys, or access policy |
| Remote shell opens | Verify identity and required functionality |

Do not bypass host-key verification merely to suppress a connection error.

An unexpected host-key change requires appropriate investigation.

### Listening Socket vs. Existing Connection

```bash
sudo ss -tlnp
ss -tn
```

The first command inspects listening TCP sockets.

The second displays non-listening TCP sockets, which may include different connection states.

A listening socket does not establish that a client has successfully authenticated.

### Functional Verification

From Windows PowerShell:

```powershell
ssh -p 2222 labadmin@127.0.0.1
```

After establishing the remote session:

```bash
whoami
hostname
```

Additional checks should match the original remote administration requirement.

Successful authentication using an administrative account does not establish that another affected account can authenticate successfully.

### Foundational Exercise Boundary

The foundational SSH connection-refused investigation and controlled SSH service interruption were separate documented activities.

The successful SSH connection does not independently establish a specific corrective action for the original connection-refused condition.

### Related Documentation

- [SSH Configuration & Troubleshooting](../03-remote-administration/ssh-configuration-and-troubleshooting.md)
- [INC-004 — Multi-Fault SSH & Shared File Incident](../04-troubleshooting/completed-incidents/INC-004-ssh-and-shared-file-failure.md)

---

## 12. Ownership & Permission Troubleshooting

### Common Symptoms

- File modification returns `Permission denied`.
- User cannot create files in a shared directory.
- User belongs to the expected group but access still fails.
- Application cannot write to its expected destination.

### Identity Inspection

```bash
id
id junior1
getent group support
```

Determine the affected account and its applicable group credentials.

`id` without a username reports the current process's identity and group information.

`id junior1` queries identity information for the specified account.

Configured group membership and active process credentials may differ following account changes.

A new login session may be necessary for updated supplementary group membership to become effective.

### Resource Inspection

```bash
ls -l /tmp/shared-team.txt
ls -ld /srv/linuxsupport
```

Inspect ownership, group ownership, and ordinary permission bits.

The `-d` option displays directory metadata rather than directory contents.

These paths represent separate lab exercises.

### Ordinary Permission Selection

```mermaid
flowchart TD
    A["Process Requests Resource Access"]
    B{"Applicable User Identity Matches Owner?"}
    C["Evaluate Owner Permission Class"]
    D{"Applicable Group Identity Matches?"}
    E["Evaluate Group Permission Class"]
    F["Evaluate Other Permission Class"]
    G["Determine Whether Required Access Is Allowed"]

    A --> B
    B -->|"Yes"| C
    B -->|"No"| D
    D -->|"Yes"| E
    D -->|"No"| F
    C --> G
    E --> G
    F --> G
```

This diagram represents ordinary Linux owner, group, and other permission-class selection.

The ordinary permission classes are not cumulative.

For example, a matching owner does not automatically receive additional permissions from the group or other classes when owner permissions are insufficient.

ACLs, applicable privileges, security policies, filesystem restrictions, and other access-control mechanisms can affect the actual authorization decision.

### File vs. Directory Permissions

| Permission | Regular File | Directory |
|---|---|---|
| Read | Read contents | List entry names |
| Write | Modify contents | Modify directory entries |
| Execute | Permit execution attempts | Traverse or search |

Creating a file normally requires write and execute permission on the containing directory.

Accessing a file by pathname also requires appropriate traversal permissions on parent directories.

Deleting or renaming a file primarily depends on the applicable containing-directory permissions and additional restrictions rather than the file's own write bit alone.

### Group Access Investigation

Verify three separate conditions:

1. The affected process has the required group credentials.
2. The resource has the expected owning group.
3. The applicable group permissions allow the required operation.

Existing group membership alone does not establish sufficient access.

### Supplementary Access-Control Diagnostics

```bash
namei -l /tmp/shared-team.txt
getfacl /tmp/shared-team.txt
```

`namei -l` helps inspect pathname components and their associated metadata.

`getfacl` displays applicable access-control list information when the utility and filesystem support it.

These are supplementary diagnostic commands.

### Permission Troubleshooting Workflow

```mermaid
flowchart TD
    A["Permission Denied"]
    B["Identify Affected Execution Context"]
    C["Inspect Active Group Credentials"]
    D["Inspect Resource Ownership and Mode"]
    E["Inspect Parent Directories and Additional Controls"]
    F{"Missing Required Access Identified?"}
    G["Apply Smallest Authorized Correction"]
    H["Retest as Affected User"]
    I{"Required Operation Successful?"}
    J["Verify and Document Resulting Access"]
    K["Continue Investigation or Escalate"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F -->|"Yes"| G
    F -->|"No"| K
    G --> H
    H --> I
    I -->|"Yes"| J
    I -->|"No"| K
```

### Targeted Permission Correction

For a resource that should permit modification by its owning group:

```text
sudo chmod g+w PATH
```

This adds group write permission.

It does not grant access exclusively to one specific group member.

The correct target, owning group, access requirements, and applicable ACL behavior must be established before execution.

### Affected-User Verification

```bash
su - junior1
id
```

Retest the originally affected operation under the appropriate user context.

Administrative success does not establish affected-user success.

### Shell Redirection Consideration

For a command such as:

```bash
echo "verification entry" >> application.log
```

The shell normally opens the destination for append before executing the redirected command.

The applicable shell execution context therefore requires sufficient destination access.

Adding `sudo` to the command before the redirection does not automatically elevate the shell's redirection operation.

### Foundational Exercise Application

The foundational shared-directory exercise demonstrated that:

- `junior1` belonged to `linuxsupport`.
- The directory group was changed to `linuxsupport`.
- Group ownership alone did not resolve the creation failure.
- Adding the required group write permission restored file creation.

The foundational `linuxsupport` group and independent-ticket `support` group represent distinct lab contexts.

### Related Documentation

- [Users, Groups & Permissions](../02-system-administration/users-groups-and-permissions.md)
- [INC-002 — Shared File Permission Failure](../04-troubleshooting/completed-incidents/INC-002-shared-file-permission-failure.md)

---

## 13. Shared Directory Group Inheritance

### Common Symptom

A shared directory has the expected owning group, but newly created files receive a different group.

### Initial Investigation

```bash
id
ls -ld /srv/linuxsupport
ls -l /srv/linuxsupport
```

Compare the directory's owning group with the group assigned to newly created files.

### Directory setgid

On Linux filesystems supporting the applicable behavior, directory setgid causes newly created files and subdirectories to inherit the directory's owning group.

Representative configuration:

```bash
sudo chmod g+s /srv/linuxsupport
```

### Group Inheritance Comparison

| Configuration | Typical Result |
|---|---|
| Directory without setgid | New file may receive the creator's effective group |
| Directory with setgid | New file inherits the directory's owning group |

Filesystem behavior and creation context can affect the result.

Setgid does not independently grant group write permission.

Resulting access also depends on creation modes, umask, and applicable default ACLs.

### Documented Decision-Guide Example

The original troubleshooting decision guide describes the following file-creation comparison:

| File | Group Inheritance Behavior |
|---|---|
| `test.txt` | Received the creator's group |
| `ticket2.txt` | Inherited the shared directory's group following setgid configuration |

This example illustrates the difference between ordinary file group assignment and directory group inheritance.

The example is attributed to the decision guide rather than presented as a reproduced terminal transcript.

### Functional Verification

Following an authorized change:

1. Establish the affected-user context.
2. Create a controlled test file.
3. Inspect the resulting ownership and group.
4. Verify the required collaborative access.

Setgid was not documented as a corrective action in independent tickets INC-002 or INC-004.

### Related Documentation

- [Users, Groups & Permissions](../02-system-administration/users-groups-and-permissions.md)

---

## 14. Storage Capacity & Inode Troubleshooting

### Common Symptoms

- File creation fails.
- Application cannot create new output files.
- Filesystem reports insufficient space.
- Logging stops despite apparently available storage capacity.

### Initial Storage Inspection

```bash
lsblk
df -h
df -i
```

These commands inspect different storage characteristics.

### Path-Specific Investigation

For the filesystem associated with the INC-006 lab directory:

```bash
findmnt -T /mnt/ticket006
df -h /mnt/ticket006
df -i /mnt/ticket006
```

`findmnt -T` is supplementary diagnostic guidance for identifying the mounted filesystem associated with the specified path.

It does not independently establish that the specified directory is itself a mount point.

Path-specific `df` checks help avoid investigating an unrelated filesystem.

### Storage Resource Distinction

| Resource | Command |
|---|---|
| Block devices | `lsblk` |
| Mounted filesystem identification | `findmnt` |
| Filesystem data-block capacity | `df -h` |
| Filesystem inode availability | `df -i` |
| LVM physical volumes | `sudo pvs` |
| LVM volume groups | `sudo vgs` |
| LVM logical volumes | `sudo lvs` |

LVM volume group capacity is distinct from available capacity within a mounted filesystem.

### File Creation Failure Workflow

```mermaid
flowchart TD
    A["File Creation Failure"]
    B["Capture Exact Error"]
    C["Identify Filesystem and Inspect Access"]
    D["Inspect Data-Block and Inode Availability"]
    E{"Data Capacity Exhausted?"}
    F["Investigate Data Allocation"]
    G["Apply Authorized Capacity Remediation"]
    H{"Inodes Exhausted?"}
    I["Identify Disposable Excessive Files"]
    J["Perform Authorized Cleanup"]
    K["Investigate Other Restrictions"]
    L["Verify Resource Availability"]
    M["Retest Required File Operation"]
    N{"Required Operation Successful?"}
    O["Document Recovery"]
    P["Continue Investigation or Escalate"]

    A --> B
    B --> C
    C --> D
    D --> E
    E -->|"Yes"| F
    F --> G
    G --> L
    E -->|"No"| H
    H -->|"Yes"| I
    I --> J
    J --> L
    H -->|"No"| K
    K --> P
    L --> M
    M --> N
    N -->|"Yes"| O
    N -->|"No"| P
```

Other possible causes include quotas, read-only filesystems, authorization failures, and filesystem-specific allocation restrictions.

Multiple storage constraints may exist simultaneously.

### Capacity vs. Inode Availability

A filesystem can retain available data-block capacity while lacking free inodes.

Creating an additional regular file normally requires allocation of an inode.

Appending data to an existing file does not normally require allocating another inode.

Existing-file modification still depends on applicable permissions, data-block availability, and other filesystem resources.

Inode allocation behavior varies between filesystem implementations.

### Documented INC-006 Storage Findings

The original incident documented:

```bash
touch /mnt/ticket006/test.txt
df -h /mnt/ticket006
df -i /mnt/ticket006
```

The reported file creation error was:

```text
No space left on device
```

The documented filesystem observations were:

| Measurement | Observed Result |
|---|---|
| Filesystem size | Approximately 16 MiB |
| Used capacity | Approximately 24 KiB |
| Available capacity | Approximately 15 MiB |
| Data-block utilization | Approximately 1% |
| Free inodes | 0 |
| Initial inode utilization | 100% |
| Inode utilization after cleanup | Approximately 5% |

The capacity values are approximate interpretations of the rounded human-readable output.

The filesystem type was not established in the independent incident report.

### Documented Corrective Action

```bash
sudo rm -f /mnt/ticket006/log-*
```

The incident identified the matching files as disposable lab-generated files.

Removing these files restored free inode availability.

This command was specific to the controlled incident.

It is not a general-purpose recommendation for deleting application logs.

### Supplementary Cleanup Safeguards

Before performing an authorized cleanup:

- Confirm the affected filesystem.
- Inspect the intended matching files.
- Confirm the files are disposable.
- Preserve required logs and diagnostic evidence.
- Evaluate retention and recovery requirements.
- Verify wildcard scope.
- Avoid unnecessary recursive deletion.
- Verify the resulting resource availability.

A supplementary preview command for regular files matching the lab-specific naming pattern is:

```bash
find /mnt/ticket006 -maxdepth 1 -type f -name 'log-*' -print
```

This preview identifies matching regular files only.

It is not an exact representation of every filesystem entry that the original shell wildcard could match.

The preview was not documented as an executed command in INC-006.

### Verification Boundary

Restored inode availability was documented.

Subsequent application log generation and growth were documented following scheduler recovery.

A separately recorded successful repetition of the original `touch` command was not retained.

### Diagnostic Principle

Available data-block capacity alone does not establish that new filesystem objects can be created.

Investigate the actual exhausted or restricted resource rather than assuming that every insufficient-space error represents exhausted data capacity.

### Related Documentation

- [Storage & Filesystem Management](../02-system-administration/storage-and-filesystem-management.md)
- [INC-006 — Scheduled Application Logging Failure](../04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md)

---

## 15. Package Management Troubleshooting

### Common Symptoms

- Required software is unavailable.
- Expected executable cannot be located.
- Package installation status is uncertain.
- Unnecessary dependencies require review.

### Package Investigation

```bash
dpkg -l tree
apt search '^tree$'
apt show tree
```

Determine whether the package is installed, whether an appropriate package is available, and whether its metadata matches the requirement.

A package appearing in `dpkg -l` output does not automatically establish that it is installed.

Inspect the reported package status.

For example, `ii` normally indicates a package selected for installation and currently installed, with no error flag displayed.

Available APT package information depends on configured repositories and locally available package metadata.

### Package Lifecycle Workflow

```mermaid
flowchart TD
    A["Required Software Unavailable"]
    B["Inspect Installed Package State"]
    C{"Package Installed?"}
    D["Investigate Executable and Configuration"]
    E["Search Available Packages"]
    F["Inspect Package Metadata"]
    G{"Installation Appropriate and Authorized?"}
    H["Install Package"]
    I["Verify Package State"]
    J["Test Required Executable"]
    K{"Required Functionality Available?"}
    L["Document Verification"]
    M["Investigate Failure or Escalate"]

    A --> B
    B --> C
    C -->|"Yes"| D
    D --> J
    C -->|"No"| E
    E --> F
    F --> G
    G -->|"Yes"| H
    G -->|"No"| M
    H --> I
    I --> J
    J --> K
    K -->|"Yes"| L
    K -->|"No"| M
```

### Package Installation

```bash
sudo apt install tree
```

### Verification

```bash
dpkg -l tree
tree --version
```

Package installation status and executable functionality represent different verification layers.

### Package Removal Comparison

| Operation | Purpose |
|---|---|
| `apt remove` | Remove software; applicable configuration may remain |
| `apt purge` | Remove software and applicable package-managed configuration |
| `apt autoremove` | Remove eligible automatically installed dependencies |

Purging a package does not necessarily remove all user-generated files, application data, or manually created configuration.

Purge and autoremove address different administrative requirements.

### Dependency Cleanup Preview

```bash
sudo apt autoremove --dry-run
```

This previews proposed automatically removable dependencies without performing their removal.

Review the proposed changes before authorizing an actual removal.

The proposed results may change before execution.

### Foundational Exercise Application

The foundational package-management exercise included inspection, installation, executable verification, removal, and dependency-cleanup preview using the `tree` package.

A purge operation is included as reference guidance rather than a documented action in that exercise.

### Related Documentation

- [Package & File Management](../02-system-administration/package-and-file-management.md)

---

## 16. Filesystem Searching & Configuration Change Safety

### Locating Files and Text

When a file location is unknown:

```bash
find . -name "server.conf"
```

When a file is known but matching content is required:

```bash
grep -in "error" logs/application.log
```

### Search Method Comparison

| Requirement | Appropriate Tool |
|---|---|
| Locate filesystem entries | `find` |
| Locate matching text | `grep` |
| Inspect large files | `less` |
| Inspect final file lines | `tail` |
| Observe newly written data | `tail -f` |

The correct search location and matching criteria must be established.

Search results may be incomplete because of access restrictions or unsuitable search parameters.

### Configuration Change Workflow

```mermaid
flowchart TD
    A["Configuration Change Required"]
    B["Identify Correct Configuration and Dependencies"]
    C["Preserve Required Existing Configuration"]
    D["Review Proposed Change and Impact"]
    E["Apply Authorized Modification"]
    F["Validate Configuration"]
    G{"Validation Successful?"}
    H["Test Required Functionality"]
    I{"Expected Result Achieved?"}
    J["Verify and Document"]
    K["Evaluate Recovery or Rollback"]
    L["Restore Prior Configuration if Appropriate"]
    M["Revalidate and Retest"]
    N{"Required Functionality Restored?"}
    O["Document Recovery and Remaining Issue"]
    P["Preserve Evidence and Escalate"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G -->|"Yes"| H
    G -->|"No"| K
    H --> I
    I -->|"Yes"| J
    I -->|"No"| K
    K --> L
    L --> M
    M --> N
    N -->|"Yes"| O
    N -->|"No"| P
```

Rollback is appropriate only when the prior configuration is suitable, recoverable, and authorized for restoration.

### Local Configuration Copy

The foundational file-management exercise included:

```bash
cp server.conf server.conf.bak
```

A local copy can preserve file contents before modification.

It is not equivalent to a verified or resilient backup.

Consider:

- Required metadata preservation.
- Ownership and permission restrictions.
- Sensitive configuration content.
- Appropriate storage location.
- Recovery requirements.
- Backup integrity and recoverability.

### Configuration Validation

Where applicable, use a service-specific validation mechanism.

For example:

```bash
sudo sshd -t
```

Successful configuration validation does not independently establish successful application functionality.

### Recovery Considerations

If a change fails:

- Preserve relevant failure evidence.
- Evaluate whether rollback is appropriate.
- Restore the correct prior configuration when authorized.
- Revalidate the configuration.
- Retest the originally affected functionality.
- Escalate if recovery cannot be established.

The rollback workflow represents recommended operational guidance.

A complete backup-and-restore procedure was not independently demonstrated by the foundational file-copy exercise.

### Related Documentation

- [Package & File Management](../02-system-administration/package-and-file-management.md)
- [SSH Configuration & Troubleshooting](../03-remote-administration/ssh-configuration-and-troubleshooting.md)

---

## 17. Scheduled Task Troubleshooting

### Common Symptoms

- Expected scheduled output is missing.
- Cron task no longer executes.
- Scheduled application cannot write to its destination.
- Scheduler operates following manual activation but is unavailable after startup.

### Scheduler Investigation

```bash
systemctl status cron
systemctl is-active cron
systemctl is-enabled cron
pgrep -a cron
```

Determine whether the scheduler is active, whether the expected process is present, and whether startup configuration meets the requirement.

### Task Configuration Inspection

```bash
crontab -l
```

This command inspects the invoking user's crontab.

It does not automatically display every user or system-wide scheduled task.

### Supplementary Scheduling Investigation

When authorized, additional inspection may include:

```bash
sudo crontab -u labadmin -l
cat /etc/crontab
ls -l /etc/cron.d
```

These commands inspect other relevant scheduling locations.

They are supplementary guidance rather than a claim that each was executed in the independent incidents.

### Scheduled Task Dependencies

A scheduled workload may depend on:

- Scheduler availability.
- Correct task configuration.
- Correct schedule.
- Execution identity.
- Environment variables.
- PATH configuration.
- Working directory.
- Command availability.
- File and directory permissions.
- Filesystem allocation resources.
- Application-specific dependencies.

Cron execution context can differ from an interactive shell.

A command succeeding interactively does not independently establish that it will succeed when scheduled.

### Scheduled Task Diagnostic Workflow

```mermaid
flowchart TD
    A["Expected Scheduled Output Missing"]
    B["Inspect Scheduler State"]
    C{"Scheduler Active?"}
    D["Investigate Scheduler Availability"]
    E["Inspect Applicable Task Configuration"]
    F["Inspect Schedule, Command and Environment"]
    G["Inspect Execution Identity"]
    H["Inspect Destination Permissions and Storage"]
    I["Review Scheduler and Application Logs"]
    J{"Contributing Fault Identified?"}
    K["Apply Authorized Correction"]
    L["Observe Appropriate Scheduled Interval"]
    M{"Expected Output Generated?"}
    N["Verify Startup Requirements"]
    O["Document Verification"]
    P["Investigate Remaining Dependencies or Escalate"]

    A --> B
    B --> C
    C -->|"No"| D
    D --> J
    C -->|"Yes"| E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J -->|"Yes"| K
    J -->|"No"| P
    K --> L
    L --> M
    M -->|"Yes"| N
    N --> O
    M -->|"No"| P
```

Multiple faults may require repeated investigation and corrective stages.

### Cron Schedule Recognition

Ordinary user crontab format:

```text
* * * * * command
```

| Field | Meaning |
|---:|---|
| 1 | Minute |
| 2 | Hour |
| 3 | Day of month |
| 4 | Month |
| 5 | Day of week |

System crontabs such as `/etc/crontab` include an additional username field.

### Foundational Scheduled Task

```cron
* * * * * date >> /home/labadmin/support-lab/cron-test.log
```

This entry schedules the command once per minute according to applicable cron scheduling behavior.

### Scheduler Log Investigation

```bash
journalctl -u cron --since "10 minutes ago"
```

Scheduler journal entries can provide evidence of attempted command execution.

They do not independently establish successful command completion.

### Output Verification

```bash
cat /home/labadmin/support-lab/cron-test.log
```

New timestamp entries observed at the expected interval can provide evidence of automatic execution.

The verification interval should correspond to the configured schedule.

### Manual vs. Automatic Verification

| Verification | What It Establishes |
|---|---|
| Cron active | Current unit activity |
| Cron process present | Matching process availability |
| Cron enabled | Applicable startup enablement |
| Task entry present | Scheduled configuration exists |
| Manual append succeeds | Write access under the tested context |
| Expected scheduled output appears | Evidence of automatic workload execution |

Manual write success does not independently establish automatic scheduled execution.

### Independent Incident Comparison

| Ticket | Documented Functional Verification |
|---|---|
| INC-003 | New automatically generated timestamps |
| INC-005 | Successful manual append |
| INC-006 | New application log entries and observed growth |

The INC-003 timestamp test demonstrated scheduled execution of the test workload rather than successful execution of every potentially affected task.

INC-005 did not retain separate evidence of automatic scheduled output following remediation.

INC-006 did not retain the exact scheduled command, schedule, or executing crontab account.

### Related Documentation

- [Scheduled Task Administration](../02-system-administration/scheduled-task-administration.md)
- [INC-003 — Scheduled Task Failure](../04-troubleshooting/completed-incidents/INC-003-scheduled-task-failure.md)
- [INC-005 — Scheduled Log Update Failure](../04-troubleshooting/completed-incidents/INC-005-scheduled-log-update-failure.md)
- [INC-006 — Scheduled Application Logging Failure](../04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md)

---

## 18. Virtualization & Host-Level Troubleshooting

### Common Symptoms

- Virtual machine fails to boot.
- Virtual machine hangs following a resource configuration change.
- Expected virtual CPU resources are unavailable.
- Guest behavior changes depending on host virtualization configuration.

### Diagnostic Escalation Workflow

```mermaid
flowchart TD
    A["Virtual Machine Failure"]
    B["Inspect Guest Symptoms"]
    C["Inspect Virtual Machine Configuration"]
    D["Review VirtualBox Logs"]
    E{"Guest or VM Fault Identified?"}
    F["Apply Authorized Guest or VM Correction"]
    G["Investigate Host Virtualization Environment"]
    H["Inspect Compatibility and Physical Support"]
    I{"Host Change Justified and Authorized?"}
    J["Apply Supported Host Correction"]
    K["Retest Virtual Machine"]
    L["Verify Expected Guest Resources"]
    M{"Required Functionality Restored?"}
    N["Document Findings"]
    O["Continue Investigation or Escalate"]

    A --> B
    B --> C
    C --> D
    D --> E
    E -->|"Yes"| F
    F --> K
    E -->|"No"| G
    G --> H
    H --> I
    I -->|"Yes"| J
    J --> K
    I -->|"No"| O
    K --> L
    L --> M
    M -->|"Yes"| N
    M -->|"No"| O
```

A failure observed inside a virtual machine does not necessarily originate within the guest operating system.

Host configuration changes should follow evidence supporting their necessity.

### Foundational Virtualization Incident

The documented deployment exercise included:

- Successful operation with one virtual CPU.
- Boot problems when two virtual CPUs were configured.
- Investigation of VirtualBox logs.
- Investigation of the Windows virtualization environment.
- Host configuration changes.
- Successful subsequent operation with two virtual CPUs.

### Guest Resource Verification

```bash
nproc
lscpu
```

The documented `nproc` result confirmed two available processing units following recovery.

### Technical Interpretation

The investigation associated the failure with the host virtualization environment.

The presence of Microsoft hypervisor-related execution paths does not independently establish a virtualization fault.

The documented recovery does not establish that every similar VirtualBox failure has the same cause.

The exact post-recovery virtualization backend was not independently established.

### Operational Considerations

Host virtualization changes may affect:

- WSL2.
- Hypervisor-dependent applications.
- Virtualization-based security.
- Other virtual machines.
- Host security configuration.

Disabling virtualization-related security features should not be treated as a universal troubleshooting recommendation.

Evaluate compatibility, security requirements, authorization, and operational impact before making host-level changes.

### Related Documentation

- [Virtual Machine Deployment](../01-server-deployment/virtual-machine-deployment.md)
- [Virtualization Troubleshooting](../01-server-deployment/virtualization-troubleshooting.md)
- [System Baseline](../01-server-deployment/system-baseline.md)

---

## 19. Multi-Fault Incident Troubleshooting

### Diagnostic Principle

An incident may contain multiple independent or interacting technical faults.

Correcting one fault does not establish complete recovery.

The original operation must be retested to identify remaining failure conditions.

### Multi-Fault Investigation Workflow

```mermaid
flowchart TD
    A["Reported Incident"]
    B["Identify Affected Functions"]
    C["Identify Contributing Fault"]
    D{"Correction Justified and Authorized?"}
    E["Apply Targeted Correction"]
    F["Retest Original Functionality"]
    G{"Required Functions Verified?"}
    H["Identify Remaining Symptoms"]
    I["Investigate Additional Dependencies"]
    J{"Further Investigation Appropriate?"}
    K["Document Verified Recovery"]
    L["Document Partial Recovery and Escalate"]

    A --> B
    B --> C
    C --> D
    D -->|"Yes"| E
    D -->|"No"| L
    E --> F
    F --> G
    G -->|"Yes"| K
    G -->|"No"| H
    H --> I
    I --> J
    J -->|"Yes"| C
    J -->|"No"| L
```

### Independent Multi-Fault Incidents

| Ticket | Contributing Fault Domains |
|---|---|
| INC-004 | SSH availability and shared-file permissions |
| INC-005 | Scheduler availability and destination-file ownership |
| INC-006 | Directory ownership, inode availability, and scheduler availability |

### INC-004 — Separate Functional Requirements

The incident involved remote SSH access and shared-file modification.

Restoring SSH did not independently correct the file permission problem.

Separate verification was required for the two functions.

The documented SSH login used `labadmin`, while shared-file modification was verified using `junior1`.

Successful SSH authentication using `junior1` was not independently established.

### INC-005 — Scheduler and Destination Dependencies

The scheduled logging workload depended on both scheduler availability and destination write access.

Starting and enabling cron did not independently correct the destination-file ownership problem.

The incident documented successful manual file modification following ownership and permission correction.

Automatic scheduled execution was not separately verified.

### INC-006 — Sequential Fault Isolation

```mermaid
flowchart TD
    A["Scheduled Application Logging Failure"]
    B["Incorrect Directory Ownership"]
    C["Correct Directory Ownership"]
    D["File Creation Reports Insufficient Space"]
    E["Available Data Capacity but No Free Inodes"]
    F["Remove Identified Disposable Files"]
    G["Verify Restored Inode Availability"]
    H["Investigate Missing Scheduled Output"]
    I["Cron Inactive and No Matching Process"]
    J["Start Cron"]
    K["Verify Scheduler and Application Output"]
    L["Verify Cron Enablement"]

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
```

The diagram summarizes the documented incident sequence rather than reproducing raw terminal output.

The incident documented restored directory access, restored inode availability, active cron state, new application log entries, observed log growth, and enabled cron state.

A separate successful post-cleanup file creation command was not retained.

### Diagnostic Lesson

Troubleshooting should follow the affected workflow and its dependencies.

Stopping after the first successful corrective action can leave additional faults unresolved.

Incident closure should reflect the functionality actually verified rather than assume complete recovery from successful administrative commands.

### Related Documentation

- [INC-004 — Multi-Fault SSH & Shared File Incident](../04-troubleshooting/completed-incidents/INC-004-ssh-and-shared-file-failure.md)
- [INC-005 — Scheduled Log Update Failure](../04-troubleshooting/completed-incidents/INC-005-scheduled-log-update-failure.md)
- [INC-006 — Scheduled Application Logging Failure](../04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md)

---

## 20. Verification Methodology

### Core Principle

A corrective command completing successfully does not independently establish incident resolution.

Verification must address the originally affected functionality.

### Verification Layers

| Layer | Purpose |
|---|---|
| Configuration | Confirm intended configuration exists |
| Runtime | Confirm expected current system state |
| Process | Confirm expected process availability |
| Listener | Confirm expected network listener availability |
| Identity | Confirm applicable execution context |
| Resource | Confirm required resource availability |
| Functional | Retest the originally affected operation |
| Persistence | Confirm required behavior survives relevant lifecycle events |

Not every incident requires every verification layer.

The appropriate scope depends on the original requirement.

### Change-to-Verification Mapping

| Corrective Action | Appropriate Verification |
|---|---|
| Interface activation | Interface state and required connectivity |
| IP configuration change | Address, route, and connectivity |
| Runtime route addition | Route selection and destination reachability |
| Persistent network change | Connectivity and required persistence |
| Service activation | Unit, expected process, and functionality |
| Service restart | Relevant state, logs, and application behavior |
| Permission change | Resulting access and affected-user operation |
| Ownership change | Resulting ownership and required access |
| Directory setgid | Group ownership of newly created files |
| Package installation | Installed status and executable functionality |
| Process termination | Process state and affected workload |
| Cron activation | Scheduler state and expected task execution |
| Cron entry removal | Task absence and expected output cessation |
| Inode cleanup | Restored inode availability and required file operations |

These are recommended verification methods.

They should not be interpreted as a claim that every listed verification was performed in every incident.

### Foundational Verification Examples

The foundational lab included:

- Network address and routing inspection following configuration changes.
- Connectivity testing.
- Reboot persistence testing for the foundational network configuration.
- Service-state and process inspection.
- Affected-user file creation testing.
- Group inheritance inspection.
- Package installation and executable verification.
- Observation of newly generated scheduled timestamps.
- Observation of scheduled output cessation after removing a test entry.

### Verification Boundaries

Distinguish between:

- Successful command execution and successful application functionality.
- Runtime recovery and persistent configuration.
- Service activation and workload execution.
- Listening sockets and authenticated sessions.
- Administrative access and affected-user access.
- Manual file modification and automatic scheduled output.
- Available data-block capacity and available inodes.
- Documented observations and inferred results.
- Partial recovery and complete verified recovery.

---

## 21. Independent Troubleshooting Ticket Mapping

The following six incidents were independently completed within the controlled Ubuntu Server homelab.

They are separate from the guided troubleshooting exercises.

The summaries below identify the diagnostic methodology, documented corrective actions, and principal verification boundaries.

### INC-001 — External Network Connectivity Failure

**Completion date:** August 31, 2026.

| Stage | Documented Finding |
|---|---|
| Symptom | External network connectivity unavailable |
| Interface | `enp0s3` |
| IPv4 address | `10.0.2.15/24` |
| Gateway | `10.0.2.2` |
| Initial gateway test | 0% packet loss |
| External destination | `8.8.8.8` |
| External connectivity error | Network is unreachable |
| Contributing fault | Missing default route |

#### Documented Corrective Action

```bash
sudo ip route add default via 10.0.2.2 dev enp0s3
```

#### Documented Verification

- Restored default route.
- Successful gateway reachability test.
- Successful external IP reachability test.

#### Verification Boundary

The incident established runtime routing recovery.

The underlying reason the default route was missing was not established.

Persistent routing recovery across reboot was not independently verified.

**Methodology demonstrated:** Layered network troubleshooting and routing fault isolation.

[View INC-001](../04-troubleshooting/completed-incidents/INC-001-external-connectivity-failure.md)

### INC-002 — Shared File Permission Failure

**Completion date:** August 31, 2026.

| Stage | Documented Finding |
|---|---|
| Affected account | `junior1` |
| Affected file | `/tmp/shared-team.txt` |
| Symptom | Permission denied |
| Group membership | `support` |
| File ownership | `root:support` |
| Initial mode | `0640` |
| Contributing fault | Missing group write permission |
| Final mode | `0660` |

#### Documented Corrective Action

```bash
sudo chmod g+w /tmp/shared-team.txt
```

#### Documented Verification

- Resulting file permissions inspected.
- Successful append performed as `junior1`.
- Updated file contents inspected.

#### Verification Boundary

The correction granted write permission to the applicable owning-group class rather than exclusively to `junior1`.

No ownership change was required for the documented correction.

**Methodology demonstrated:** Identity, ownership, permission analysis, and targeted access restoration.

[View INC-002](../04-troubleshooting/completed-incidents/INC-002-shared-file-permission-failure.md)

### INC-003 — Scheduled Task Failure

**Completion date:** September 1, 2026.

| Stage | Documented Finding |
|---|---|
| Symptom | Expected scheduled execution unavailable |
| Cron runtime state | Inactive |
| Cron enablement | Disabled |
| Cron process | No matching process |
| Journal evidence | Clean service deactivation |

#### Documented Corrective Actions

```bash
sudo systemctl start cron
sudo systemctl enable cron
```

#### Documented Scheduled Verification

```cron
* * * * * date >> /home/labadmin/support-lab/cron-test.log
```

Verification included:

- Active cron state.
- Enabled cron state.
- Matching cron process.
- Newly generated scheduled timestamps.

#### Verification Boundary

The scheduled timestamp test demonstrated successful execution of the test workload.

It did not establish successful execution of every originally affected scheduled task.

Actual reboot verification was not documented.

The journal evidence did not establish who or what initiated the earlier service deactivation.

**Methodology demonstrated:** Service investigation, startup configuration, and automatic workload verification.

[View INC-003](../04-troubleshooting/completed-incidents/INC-003-scheduled-task-failure.md)

### INC-004 — Multi-Fault SSH & Shared File Incident

**Completion date:** September 1, 2026.

| Stage | Documented Finding |
|---|---|
| Reported affected account | `junior1` |
| SSH service | Inactive |
| SSH socket | Inactive |
| SSH process | No matching process |
| Expected TCP/22 listener | Unavailable |
| Shared file | `/tmp/shared-team.txt` |
| File ownership | `root:support` |
| Initial file mode | `0600` |

#### Documented SSH Corrective Actions

```bash
sudo systemctl start ssh.socket
sudo systemctl start ssh
```

#### Documented Permission Corrective Actions

```bash
sudo chmod g+r /tmp/shared-team.txt
sudo chmod g+w /tmp/shared-team.txt
```

#### Documented Verification

SSH verification included:

- SSH service and socket state.
- TCP/22 listener inspection.
- SSH configuration validation.
- SSH process inspection.
- Unit enablement checks.
- Successful remote SSH access using `labadmin`.

The documented remote login command was:

```powershell
ssh -p 2222 labadmin@127.0.0.1
```

Shared-file verification included successful modification and content inspection as `junior1`.

#### Verification Boundary

The successful remote login established SSH functionality using `labadmin`.

Successful remote authentication using the originally affected account, `junior1`, was not independently established.

The resulting ordinary file mode of `0660` is derived from the documented initial mode and corrective commands.

It is not presented as separately retained final permission output.

The journal evidence described clean termination and deactivation without establishing the initiating person or mechanism.

An additional enablement change and actual reboot verification were not documented.

**Methodology demonstrated:** Separate fault-domain isolation and independent functional verification.

[View INC-004](../04-troubleshooting/completed-incidents/INC-004-ssh-and-shared-file-failure.md)

### INC-005 — Scheduled Log Update Failure

**Completion date:** September 2, 2026.

| Stage | Documented Finding |
|---|---|
| Symptom | Expected scheduled log output unavailable |
| Affected account | `labadmin` |
| Cron runtime state | Inactive |
| Cron enablement | Disabled |
| Initial file ownership | `root:root` |
| Initial file mode | `0644` |
| Corrected ownership | `labadmin:labadmin` |
| Corrected mode | `0644` |

The affected file was:

```text
/home/labadmin/support-lab/cron-test.log
```

#### Documented Corrective Actions

```bash
sudo systemctl start cron
sudo systemctl enable cron
sudo chown labadmin:labadmin /home/labadmin/support-lab/cron-test.log
sudo chmod 644 /home/labadmin/support-lab/cron-test.log
```

The original `0644` mode already permitted owner write access.

Incorrect ownership prevented the intended non-owner account from receiving that owner write permission.

Correcting ownership addressed the principal documented file-access problem.

The `chmod 644` command maintained the intended ordinary permission mode rather than introducing a new write bit.

#### Documented Functional Verification

```bash
echo "verification entry" >> /home/labadmin/support-lab/cron-test.log
cat /home/labadmin/support-lab/cron-test.log
```

The incident also documented restored cron activity, enablement, and corrected file metadata.

#### Verification Boundary

Successful manual append established write capability under the tested execution context.

Automatic scheduled execution was not separately verified following remediation.

Actual reboot verification was not documented.

**Methodology demonstrated:** Scheduler and destination authorization dependency analysis.

[View INC-005](../04-troubleshooting/completed-incidents/INC-005-scheduled-log-update-failure.md)

### INC-006 — Scheduled Application Logging Failure

**Completion date:** September 2, 2026.

| Stage | Documented Finding |
|---|---|
| Symptoms | Missing scheduled output and file creation failure |
| Affected directory | `/mnt/ticket006` |
| Fault domain 1 | Incorrect directory ownership |
| Fault domain 2 | Filesystem inode exhaustion |
| Fault domain 3 | Inactive cron service |
| Initial data-block utilization | Approximately 1% |
| Initial inode utilization | 100% |
| Initial free inodes | 0 |
| Inode utilization after cleanup | Approximately 5% |

#### Documented Corrective Actions

Directory ownership correction:

```bash
sudo chown labadmin /mnt/ticket006
```

This command changes the owner without explicitly changing the owning group.

Controlled cleanup of identified disposable files:

```bash
sudo rm -f /mnt/ticket006/log-*
```

Scheduler recovery:

```bash
sudo systemctl start cron
```

#### Documented Verification

- Directory access restored.
- Free inode availability restored.
- Cron returned to active state.
- Matching cron process present.
- New application log entries observed.
- Application log size increasing.
- Cron confirmed enabled.

The affected output file was:

```text
/mnt/ticket006/application.log
```

#### Verification Boundary

The cron journal described prior activity followed by a service stop.

The incident did not establish the initiating person or mechanism.

The exact scheduled command, schedule, executing crontab account, and filesystem type were not established in the retained incident report.

A separate successful post-cleanup repetition of the original `touch` command was not retained.

Cron was confirmed enabled; an additional enablement change was not documented.

Actual reboot verification was not documented.

**Methodology demonstrated:** Sequential multi-fault isolation across authorization, filesystem allocation, and scheduler availability.

[View INC-006](../04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md)

---

## 22. Diagnostic Starting Points

| Reported Symptom | Initial Investigation |
|---|---|
| External connectivity unavailable | Interface, addressing, routing |
| Hostname resolution fails | Resolver configuration and query |
| Interface lacks expected IPv4 address | Link, addressing, DHCP, configuration |
| Server responds slowly | CPU, memory, load, processes |
| Process appears unresponsive | Process identity, state, dependencies |
| Service unavailable | Unit, process, listener, logs |
| Service unavailable after reboot | Enablement, boot logs, dependencies |
| SSH connection fails | TCP path, socket, service, authentication |
| Permission denied | Identity, ownership, permissions |
| Shared files receive unexpected group | Directory ownership and setgid |
| File creation reports insufficient space | Filesystem capacity and inodes |
| Expected log entries missing | Location, access, application behavior |
| Scheduled task fails | Scheduler, task, identity, destination |
| Required package unavailable | Package status and metadata |
| Virtual machine fails to boot | Guest, virtual machine, hypervisor, host |

These starting points are not substitutes for evidence-based investigation.

---

## 23. Incident Documentation Standards

### Required Documentation Elements

A completed troubleshooting report should identify:

- Incident identifier.
- Reported issue.
- Affected environment.
- Observed symptoms.
- Relevant diagnostic commands.
- Documented findings.
- Identified contributing causes.
- Corrective actions.
- Functional verification.
- Relevant system-state verification.
- Remaining limitations.
- Final incident status.

### Evidence Classification

| Classification | Interpretation |
|---|---|
| Documented command | Command retained in the original source |
| Documented finding | Result described in the original source |
| Derived finding | Result inferred from documented actions or configuration |
| Reconstructed example | Representative syntax without retained exact command history |
| Supplementary diagnostic | Additional recommended investigation technique |
| Conceptual diagram | Explanation of dependencies or workflow |
| Unverified condition | Condition not independently established |

Supplementary commands should not be presented as executed actions.

Derived results should not be presented as separately captured terminal output.

Conceptual diagrams should not be presented as original terminal evidence.

### Guided vs. Independent Troubleshooting

Guided practice demonstrates application of technical concepts within structured exercises.

Independent troubleshooting tickets demonstrate separately completed incident investigation, corrective actions, and verification.

The two classifications remain distinct throughout this repository.

---

## 24. Confidentiality, Integrity & Availability

### Confidentiality

Diagnostic evidence may contain sensitive information.

Relevant examples include:

- Account names.
- Internal network addressing.
- Authentication events.
- SSH connection details.
- SSH key fingerprints.
- Process command-line arguments.
- Configuration files.
- Configuration backups.
- Application logs.
- Environment variables.
- Filesystem paths.

Review diagnostic output before external publication.

Do not publish passwords, private keys, authentication tokens, or sensitive production information.

Controlled lab identifiers should not automatically be treated as appropriate for disclosure in every environment.

Protect sensitive configuration copies with appropriate access restrictions.

### Integrity

Corrective actions should preserve required configuration, data, and diagnostic evidence.

Relevant safeguards include:

- Confirm the correct target.
- Verify the affected execution context.
- Preserve required configuration before modification.
- Validate configuration where applicable.
- Avoid unnecessary ownership changes.
- Avoid excessive permission grants.
- Preserve unrelated group memberships.
- Verify wildcard scope before deletion.
- Identify disposable files before cleanup.
- Preserve required logs and incident evidence.
- Avoid unnecessary recursive operations.
- Evaluate recovery and rollback requirements.
- Document the actual corrective action.
- Distinguish observed and inferred results.

### Availability

Administrative actions can interrupt required services and workloads.

Relevant safeguards include:

- Maintain an appropriate recovery path.
- Evaluate service dependencies.
- Avoid unnecessary restarts and reboots.
- Verify process identity before termination.
- Prefer appropriate graceful termination requests.
- Preserve remote administration access.
- Evaluate scheduled workload interruptions.
- Assess host virtualization change impact.
- Obtain appropriate authorization before disruptive changes.
- Verify the originally affected functionality.
- Distinguish current recovery from startup persistence.
- Escalate when recovery cannot be established safely.

These safeguards represent operational guidance rather than claims that every safeguard was implemented during every exercise.

---

## 25. Core Troubleshooting Rules

The original troubleshooting decision guide emphasized five recurring principles.

### Rule 1 — Verify Before Assuming

Use diagnostic evidence to establish the current condition.

Do not assume that a reported symptom identifies its underlying cause.

### Rule 2 — Investigate Relevant Dependencies

Work through the technical layers associated with the reported symptom.

Do not assume that a failure originates in the component where it becomes visible.

### Rule 3 — Make the Smallest Justified Change

Avoid broad corrective actions when a targeted modification can address the identified cause.

Evaluate authorization, dependencies, and operational impact.

### Rule 4 — Retest the Original Symptom

Verify the operation that originally failed.

Do not substitute unrelated administrative success for functional recovery.

### Rule 5 — Verify the Actual System State

A command completing successfully is not sufficient evidence of complete incident resolution.

Confirm the required runtime, configuration, access, resource, or application state.

Document remaining limitations when complete verification is unavailable.

---

## Technical Competencies Reinforced

| Technical Domain | Competency |
|---|---|
| Troubleshooting methodology | Structured evidence-based investigation |
| Networking | Layered connectivity and routing diagnostics |
| Network persistence | Runtime and persistent configuration distinction |
| System performance | CPU, memory, load, and process interpretation |
| Process administration | Controlled identification and termination |
| Shell administration | Interactive job control |
| Service administration | Runtime, process, listener, and enablement analysis |
| Remote administration | SSH path and authentication troubleshooting |
| Access control | Identity, ownership, and permission analysis |
| Shared resources | Group access and directory inheritance |
| Storage administration | Capacity and inode fault isolation |
| Logging | File-based and journal evidence correlation |
| Package administration | Package state and executable verification |
| Scheduled tasks | Scheduler and workload dependency analysis |
| Virtualization | Guest-to-host fault isolation |
| Multi-fault incidents | Sequential and independent fault isolation |
| Verification | Functional recovery and evidence boundaries |
| Documentation | Structured incident reporting |
| Operational security | Controlled changes and CIA considerations |

## Professional Relevance

The troubleshooting methodology supports practical responsibilities associated with:

- Network Operations Center operations.
- Linux technical support.
- Application support.
- Infrastructure support.
- Linux web hosting support.
- Remote system administration.
- Junior Linux system administration.

The emphasis is on understanding system dependencies, interpreting evidence, identifying contributing faults, applying targeted corrections, and verifying the required functionality.

The six completed independent tickets provide practical examples of these principles within the controlled lab environment.

## Documentation & Evidence

### Primary Source

| Attribute | Details |
|---|---|
| Source | Lab-1 Linux Troubleshooting Quick Reference & Decision Guide |
| Original topics | 31 |
| Documentation type | Troubleshooting reference and decision guide |
| Environment | Controlled Ubuntu Server homelab |
| Primary purpose | Diagnostic decision-making and verification |

### Supporting Incident Documentation

| Attribute | Details |
|---|---|
| Source | Lab-1 Troubleshooting-Scenarios-Portfolio-REVISED |
| Independent tickets | 6 |
| Completion period | August 31–September 2, 2026 |
| Primary purpose | Investigation, remediation, and verification |

The original decision-guide topics are consolidated into technical workflows rather than reproduced as separate memorization notes.

Additional storage and multi-fault troubleshooting sections connect the methodology to the completed independent incidents.

Representative command syntax and supplementary diagnostics are distinguished from documented incident-specific execution.

## Scope & Limitations

This document describes troubleshooting methodology rather than a complete terminal execution transcript.

The following are not claimed:

- Execution of every supplementary diagnostic command.
- Complete raw terminal output for every exercise.
- Production infrastructure administration.
- Comprehensive application monitoring deployment.
- Automated incident remediation.
- Formal forensic evidence acquisition.
- Complete backup-and-restore testing.
- Reboot verification for every service change.
- Successful automatic execution of every scheduled workload.
- Successful authentication for every originally affected account.
- Implementation of every recommended operational safeguard.

Incident-specific execution and verification should be interpreted according to the corresponding technical document or completed independent incident report.

## Final Status

| Documentation Area | Status |
|---|---|
| General troubleshooting methodology | Documented |
| Network troubleshooting | Documented |
| Network configuration persistence | Documented |
| System performance and process workflows | Documented |
| Shell job control | Documented |
| Service and startup troubleshooting | Documented |
| SSH troubleshooting | Documented |
| Ownership and permission troubleshooting | Documented |
| Directory group inheritance | Documented |
| Storage and inode troubleshooting | Documented |
| Logging and journal investigation | Documented |
| Package management troubleshooting | Documented |
| Configuration change safety | Documented |
| Scheduled task troubleshooting | Documented |
| Virtualization troubleshooting | Documented |
| Multi-fault investigation methodology | Documented |
| Independent ticket mappings | 6 included |
| Functional verification methodology | Documented |
| CIA and operational considerations | Included |
| Evidence classification standards | Included |

This document consolidates the troubleshooting principles developed throughout the homelab and connects them to the six independently completed troubleshooting tickets.

**Classification: Supporting Technical Reference.**

---

## Repository Navigation

- [Main Repository](../README.md)
- [Server Deployment](../01-server-deployment/)
- [System Administration](../02-system-administration/)
- [Remote Administration](../03-remote-administration/)
- [Troubleshooting](../04-troubleshooting/)
- [Guided Troubleshooting Practice](../04-troubleshooting/guided-practice/)
- [Completed Independent Incidents](../04-troubleshooting/completed-incidents/)
- [Linux Command Reference](command-reference.md)
