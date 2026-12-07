# Linux Troubleshooting Methodology

## Overview

This document establishes a structured troubleshooting methodology developed throughout Homelab 1 — Ubuntu Server & Remote Administration.

The methodology focuses on identifying technical faults through systematic investigation, evidence collection, targeted remediation, and functional verification.

It combines:

- Foundational Linux system administration.
- Network connectivity troubleshooting.
- Process and service investigation.
- SSH and remote connectivity troubleshooting.
- User, group, and filesystem permission analysis.
- Storage capacity and inode troubleshooting.
- Log and journal investigation.
- Package management.
- Scheduled task troubleshooting.
- Virtualization and host-level troubleshooting.
- Independently completed troubleshooting tickets.

This document expands the original Lab 1 Linux Troubleshooting Quick Reference & Decision Guide, which was designed as a 5–10 minute review of troubleshooting symptoms, investigation workflows, diagnostic commands, and verification.

The master troubleshooting map provides a concise diagnostic starting point, while subsequent sections provide detailed technical explanations and practical examples.

---

## Objectives

- Develop a repeatable troubleshooting methodology.
- Identify affected infrastructure components and dependencies.
- Interpret Linux diagnostic command output.
- Distinguish symptoms from underlying technical causes.
- Apply targeted and authorized corrective actions.
- Identify multiple contributing faults.
- Verify restored functionality.
- Distinguish runtime recovery from persistent configuration.
- Document technical findings and verification limitations.

---

## Documentation Scope

The methodology incorporates concepts from:

- Foundational Homelab 1 practical activities.
- Six guided practice scenarios comprising 21 individual troubleshooting exercises.
- Six independently completed troubleshooting tickets.
- Supporting Linux command and conceptual reference documentation.

Supplementary commands, diagnostic workflows, and operational recommendations are included to reinforce technical understanding.

Their inclusion does not establish that every supplementary command was executed during the original practical activities.

All documented activities were performed or developed within a controlled homelab environment rather than a production infrastructure environment.

---

## Lab Environment

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 |
| Virtualization platform | Oracle VirtualBox |
| Guest operating system | Ubuntu Server 24.04 LTS |
| Virtual machine | Ubuntu-Server01 |
| Guest CPU allocation | 2 virtual CPUs |
| Guest memory allocation | 3 GB |
| Virtual disk allocation | 30 GB |
| Network mode | NAT |
| Guest network interface | enp0s3 |
| Documented guest IPv4 address | 10.0.2.15/24 |
| Documented default gateway | 10.0.2.2 |
| Administrative account | labadmin |
| Testing account | junior1 |
| Foundational shared-access group | linuxsupport |
| Additional troubleshooting group | support |
| Host SSH forwarding port | TCP 2222 |
| Guest SSH service port | TCP 22 |

The documented IPv4 address represents the observed DHCP-assigned address during the lab.

The linuxsupport and support groups belong to distinct practical exercises and should not be treated as interchangeable.

---

## 1. General Troubleshooting Methodology

### Structured Investigation

The fundamental troubleshooting methodology consists of eight stages.

1. Identify the reported symptom.
2. Identify the affected component and relevant dependencies.
3. Gather diagnostic evidence.
4. Isolate the likely technical cause.
5. Apply the smallest justified corrective action.
6. Retest the original affected operation.
7. Verify the actual system state and affected functionality.
8. Document the findings and outcome.

```mermaid
flowchart TD
    A["Identify reported symptom"] --> B["Identify affected component and dependencies"]
    B --> C["Gather diagnostic evidence"]
    C --> D["Isolate likely technical cause"]
    D --> E{"Authorized corrective action established?"}
    E -->|Yes| F["Apply targeted correction"]
    E -->|No| G["Continue investigation or escalate"]
    F --> H["Retest original operation"]
    H --> I{"Original symptom resolved?"}
    I -->|No| C
    I -->|Yes| J["Verify system state and affected functionality"]
    J --> K{"Complete recovery established?"}
    K -->|Yes| L["Document outcome"]
    K -->|No| C
```

### Core Troubleshooting Habit

```text
INSPECT
   ↓
UNDERSTAND
   ↓
ACT
   ↓
VERIFY
```

The objective is to understand the affected system before modifying its configuration.

Avoid immediately:

- Restarting services without investigation.
- Rebooting systems without identifying relevant evidence.
- Terminating unidentified processes.
- Broadly modifying filesystem permissions.
- Removing files without confirming their purpose.
- Changing multiple unrelated settings simultaneously.

Corrective actions should be justified by the available evidence and appropriate operational authorization.

### Symptom vs. Root Cause

A symptom describes the observed problem.

A root cause describes an underlying technical condition responsible for that problem.

| Symptom | Possible technical cause |
|---|---|
| SSH connection refused | Missing listener or unavailable service |
| Permission denied | Incorrect ownership or insufficient access permissions |
| Hostname resolution failure | Incorrect DNS resolver configuration |
| File creation failure | Block exhaustion, inode exhaustion, or access restrictions |
| Scheduled output missing | Inactive scheduler, incorrect task configuration, or destination access failure |

These relationships represent possible causes rather than automatic conclusions.

---

## 2. Master Troubleshooting Decision Map

The following map preserves the ten original diagnostic categories from the Lab 1 troubleshooting guide.

Storage troubleshooting is included as an additional category supported by the independent INC-006 troubleshooting ticket.

```mermaid
flowchart TD
    A["Identify reported problem"]

    A --> B["Network"]
    A --> C["Performance"]
    A --> D["Process"]
    A --> E["Service"]
    A --> F["SSH"]
    A --> G["Permissions"]
    A --> H["Logging / Application"]
    A --> I["Package Management"]
    A --> J["Cron"]
    A --> K["Virtualization"]
    A --> L["Storage"]

    B --> B1["Interface → IP → Route → Gateway → External IP → DNS → Application"]
    C --> C1["top → uptime → free → Processes → CPU/RAM consumers"]
    D --> D1["Identify PID → SIGTERM → Verify → Escalate if justified"]
    E --> E1["Status → Process → Applicable listener → Logs → Verify"]
    F --> F1["TCP reachability → SSH service → Listener → Logs → Verbose diagnostics"]
    G --> G1["Identity → Groups → Ownership → Permissions → Retest"]
    H --> H1["find → less → grep → tail → tail -f"]
    I --> I1["Check → Search → Inspect → Install → Verify"]
    J --> J1["Service → Crontab → Schedule → Command → Journal → Output"]
    K --> K1["Guest → VirtualBox → Logs → Host virtualization"]
    L --> L1["Filesystem → Access → Blocks → Inodes → Retest"]
```

These sequences provide diagnostic starting points rather than mandatory procedures for every incident.

Select the investigation path according to the reported symptoms, affected dependencies, available evidence, and operational requirements.

For command-specific references, see Section 22.

---

## 3. Network Connectivity Troubleshooting

### Common Symptoms

- Network interface unavailable.
- Missing IPv4 configuration.
- Missing default route.
- Default gateway unreachable.
- External network connectivity unavailable.
- Hostname resolution failure.
- Application connectivity failure.

### Layered Network Investigation

Network troubleshooting should progress through the relevant connectivity dependencies.

```mermaid
flowchart TD
    A["Network connectivity failure"] --> B["Inspect interface"]
    B --> C["Inspect IP configuration"]
    C --> D["Inspect routing table"]
    D --> E["Test gateway reachability"]
    E --> F["Test external IP reachability"]
    F --> G["Inspect DNS resolution"]
    G --> H["Test application connectivity"]
    H --> I["Verify affected functionality"]
```

### Interface Inspection

```bash
ip link
```

Inspect:

- Interface existence.
- Administrative state.
- Reported link state.
- Interface identification.

An administratively enabled interface does not necessarily establish physical or virtual link availability.

### IP Configuration

```bash
ip addr
```

Inspect:

- Assigned IP addresses.
- Prefix lengths.
- Interface association.
- Expected addressing configuration.

An assigned IP address does not independently establish network connectivity.

### Routing Inspection

```bash
ip route
```

Inspect:

- Connected networks.
- Default route.
- Expected gateway.
- Interface associated with relevant routes.

The default route is used for destinations that do not match a more specific applicable route.

### Gateway Reachability

```bash
ping -c 4 10.0.2.2
```

This command tests ICMP reachability to the documented VirtualBox NAT gateway.

If the gateway is unreachable, investigate:

- Interface configuration.
- Link availability.
- Local addressing.
- Neighbor resolution.
- Routing configuration.
- Relevant filtering.

A failed ICMP test does not independently establish that all connectivity to the destination is unavailable.

### External IP Reachability

```bash
ping -c 4 8.8.8.8
```

This test helps distinguish external IP connectivity from hostname resolution.

If the gateway is reachable but external IP connectivity fails, investigate:

- Routing.
- NAT.
- Firewall policies.
- Upstream connectivity.
- Destination-specific filtering.

### DNS Investigation

```bash
resolvectl status
resolvectl query google.com
```

Inspect:

- Resolver configuration.
- Interface-associated DNS settings.
- Hostname resolution results.
- Relevant runtime resolver configuration.

Successful external IP connectivity combined with failed hostname resolution supports further DNS investigation.

It does not independently establish the exact DNS-related cause.

### Application Connectivity

Supplementary HTTP or HTTPS diagnostic template:

```bash
curl -I <URL>
```

Replace the placeholder with the intended URL.

Successful DNS resolution does not independently establish application availability.

Application connectivity may depend on:

- Transport-layer connectivity.
- Destination ports.
- Firewall policies.
- TLS negotiation.
- Application configuration.
- Authentication.
- Remote service availability.

### Diagnostic Interpretation

| Observed result | Relevant investigation |
|---|---|
| Interface missing or unavailable | Interface and virtual adapter configuration |
| Expected IP address missing | Addressing, DHCP, and persistent configuration |
| Default route missing | Routing configuration |
| Gateway unreachable | Local connectivity, addressing, routing, and filtering |
| External IP unreachable | Routing, NAT, filtering, and upstream connectivity |
| External IP reachable but DNS fails | Resolver configuration and DNS communication |
| DNS succeeds but application fails | Transport, TLS, service, or application dependencies |

### Related Documentation

- [Network Configuration](../01-server-deployment/network-configuration.md)
- [Linux Command Reference](command-reference.md)

---

## 4. Missing IP Configuration & Network Persistence

### Investigation Workflow

When an interface lacks its expected IPv4 address:

1. Identify the interface.
2. Inspect its administrative and link state.
3. Inspect current IP configuration.
4. Determine whether persistent network configuration exists.
5. Inspect the intended DHCP or static addressing configuration.
6. Correct the identified fault.
7. Verify addressing and routing.
8. Verify persistence when required.

```bash
ip link
ip addr
ip route
ls -l /etc/netplan
```

### Temporary Interface Configuration

Supplementary example:

```bash
sudo ip link set dev enp0s3 up
```

This changes the current administrative state of the interface.

It does not independently:

- Assign an IPv4 address.
- Establish a DHCP lease.
- Configure a default route.
- Establish persistent network configuration.

### Persistent Netplan Configuration

Illustrative configuration representing the DHCP-based lab configuration:

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
```

The example does not establish the exact original configuration filename or renderer.

### Configuration Validation and Application

```bash
sudo netplan generate
sudo netplan apply
```

`netplan generate` generates backend configuration from the Netplan definitions.

`netplan apply` applies the configured network settings.

Applying network configuration may interrupt remote connectivity.

Before modifying network configuration, preserve relevant configuration and ensure an appropriate recovery path is available.

### Verification

```bash
ip addr
ip route
ping -c 4 10.0.2.2
```

When persistence is required, verify the expected configuration after an appropriate restart or reboot.

### Foundational Lab Finding

The foundational lab demonstrated:

- An interface without the expected IPv4 configuration.
- Investigation of interface state and persistent configuration.
- Creation of persistent DHCP-based Netplan configuration.
- Recovery of network connectivity.
- Verification of persistent configuration following reboot.

### Key Distinction

| Configuration type | Purpose |
|---|---|
| Runtime interface modification | Changes current interface state |
| Persistent Netplan configuration | Defines network configuration for subsequent application and startup |

---

## 5. System Performance Troubleshooting

### Common Symptoms

- Slow system response.
- High CPU utilization.
- Memory pressure.
- Excessive resource consumption.
- Increased system load.
- Unresponsive applications.

### Initial Investigation

```bash
top
uptime
free -h
```

### CPU Investigation

Inspect CPU statistics displayed by `top`.

Relevant indicators include:

- User CPU time.
- System CPU time.
- Idle CPU time.
- I/O wait.
- Resource-consuming processes.

High idle CPU percentage generally indicates that substantial CPU time is idle during the observed interval.

Low idle CPU percentage indicates that less CPU time is idle.

CPU statistics must be interpreted alongside workload behavior and other performance indicators.

### Memory Investigation

```bash
free -h
```

Inspect:

- Total memory.
- Used memory.
- Available memory.
- Swap allocation and utilization.

Available memory is generally more useful than free memory alone when evaluating memory available to additional workloads.

Existing swap usage does not independently establish current memory pressure.

### Load Average

```bash
uptime
```

Linux load averages represent the average number of tasks that are runnable or in uninterruptible sleep over the reported intervals.

Load average is not CPU utilization percentage.

Interpret load alongside:

- Available CPU capacity.
- CPU utilization.
- Task states.
- I/O behavior.
- Workload characteristics.

### Identify Resource-Consuming Processes

```bash
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head
```

These commands provide initial views of processes sorted by CPU and memory usage.

The output represents a diagnostic snapshot rather than a complete performance history.

### Performance Investigation Workflow

```mermaid
flowchart TD
    A["System performance complaint"] --> B["Inspect CPU, memory and load"]
    B --> C["Identify resource-consuming processes"]
    C --> D["Inspect process identity and workload"]
    D --> E["Determine likely cause"]
    E --> F{"Corrective action justified?"}
    F -->|Yes| G["Apply targeted correction"]
    F -->|No| H["Continue investigation"]
    G --> I["Recheck performance and affected functionality"]
```

### Foundational Lab Scope

The foundational performance activities reinforced:

- CPU utilization interpretation.
- Available memory interpretation.
- Swap investigation.
- Load-average interpretation.
- Task-state recognition.
- Identification of resource-consuming processes.

These activities established baseline performance investigation skills rather than a formal benchmark or production performance assessment.

### Related Documentation

- [System Baseline](../01-server-deployment/system-baseline.md)
- [Linux Command Reference](command-reference.md)

---

## 6. Process Identification & Controlled Termination

### Identify the Process

```bash
ps aux
pgrep -a <process>
```

Replace the process placeholder before execution.

Alternative process-search template:

```bash
ps aux | grep '<pattern>'
```

A text-based process search may also match the search command itself or unrelated processes.

Confirm the intended process before taking corrective action.

### Process Identification

Inspect:

- Process identifier.
- Process name.
- Command-line arguments.
- Process owner.
- Process state.
- Resource utilization.
- Relevant service dependencies.

### Graceful Termination

```bash
kill <PID>
```

The default signal sent by `kill` is SIGTERM.

SIGTERM requests process termination and may allow the application to perform appropriate cleanup.

A successful signal-delivery command does not independently establish that the process has terminated.

### Verification

```bash
pgrep -a <process>
```

Confirm whether the original process remains present.

If it remains active, investigate:

- Process state.
- Signal handling.
- Service supervision.
- Automatic restart behavior.
- Operational importance.

### Forced Termination

```bash
kill -9 <PID>
```

SIGKILL forces termination without allowing normal application-level signal handling or cleanup.

Use only when justified and authorized.

A process in an uninterruptible kernel wait may not disappear immediately after SIGKILL is delivered.

### Signal Comparison

| Signal | Number | Purpose |
|---|---|---|
| SIGTERM | 15 | Request termination |
| SIGKILL | 9 | Force termination |
| SIGINT | 2 | Interrupt execution |
| SIGTSTP | 20 on the documented Linux architecture | Request suspension |

Signal numbers may vary across architectures for certain signals.

### Process Troubleshooting Workflow

```mermaid
flowchart TD
    A["Problematic process suspected"] --> B["Identify process and confirm PID"]
    B --> C["Inspect process state and dependencies"]
    C --> D{"Termination justified?"}
    D -->|No| E["Continue investigation"]
    D -->|Yes| F["Request termination using SIGTERM"]
    F --> G["Verify process state"]
    G --> H{"Original process remains?"}
    H -->|No| I["Verify affected functionality"]
    H -->|Yes| J["Investigate remaining process state"]
    J --> K{"Forced termination justified?"}
    K -->|No| E
    K -->|Yes| L["Send SIGKILL"]
    L --> M["Verify process state and affected functionality"]
```

### Foundational Lab Scope

The foundational process exercises demonstrated:

- Process identification.
- Process-state inspection.
- SIGTERM-based termination.
- Separate SIGKILL-based termination.
- Process verification.

A separate post-SIGKILL process-search result was not retained in the original practical documentation.

### Related Documentation

- [Process and Service Management](../02-system-administration/process-and-service-management.md)

---

## 7. Shell Job Control

### Foreground and Background Jobs

A shell job represents a command or pipeline managed by the current shell.

A process identifier represents an operating-system process.

Job identifiers and process identifiers are not interchangeable.

### Common Job-Control Operations

```bash
jobs
jobs -l
```

Inspect jobs associated with the current shell.

Suspend a foreground job:

```text
Ctrl+Z
```

Resume a suspended job in the background:

```bash
bg %1
```

Return a job to the foreground:

```bash
fg %1
```

Interrupt a foreground job:

```text
Ctrl+C
```

The job number must correspond to the actual job being managed.

### Job-Control Comparison

| Operation | Purpose |
|---|---|
| Ctrl+Z | Normally requests suspension of the foreground job |
| jobs | Displays shell-managed jobs |
| jobs -l | Displays job information including process identifiers |
| bg | Resumes an appropriate job in the background |
| fg | Brings a job into the foreground |
| Ctrl+C | Normally sends an interrupt to the foreground process group |

Ctrl+C does not guarantee that every application terminates.

Application signal handling may affect the outcome.

### Foundational Lab Scope

The foundational exercises used controlled sleep processes to demonstrate:

- Foreground execution.
- Job suspension.
- Background execution.
- Foreground restoration.
- Job interruption.
- Job-state verification.

---

## 8. Service & Application Availability Troubleshooting

### Initial Service Investigation

```bash
systemctl status <service>
systemctl is-active <service>
```

Inspect:

- Unit load state.
- Active state.
- Service-specific substate.
- Main process information.
- Recent service messages.

### Process Investigation

```bash
pgrep -a <process>
```

A matching process does not independently establish complete service functionality.

Some service types do not maintain a continuously running process.

### Listener Investigation

```bash
sudo ss -tlnp
```

Inspect applicable TCP listeners and associated process information.

Not every service requires a network listener.

### Service Journal

```bash
journalctl -u <service> -n 10
```

Inspect recent messages relevant to the affected service.

### Service Recovery

When justified by the investigation:

```bash
sudo systemctl start <service>
```

Or:

```bash
sudo systemctl restart <service>
```

A restart may interrupt existing connections or application workloads.

Inspect relevant evidence before restarting a service.

### Configuration Reload

Supplementary example:

```bash
sudo systemctl reload <service>
```

Reload behavior depends on the service implementation and unit configuration.

Not every service supports reload.

A reload should not be assumed to be equivalent to a restart.

### Service Troubleshooting Workflow

```mermaid
flowchart TD
    A["Service unavailable"] --> B["Inspect unit state"]
    B --> C["Inspect applicable process state"]
    C --> D["Inspect applicable listeners"]
    D --> E["Review relevant logs"]
    E --> F["Identify likely technical cause"]
    F --> G{"Authorized correction established?"}
    G -->|Yes| H["Apply targeted correction"]
    G -->|No| I["Continue investigation or escalate"]
    H --> J["Verify service and process state"]
    J --> K["Retest affected functionality"]
    K --> L{"Service functionality restored?"}
    L -->|Yes| M["Document outcome"]
    L -->|No| E
```

### Foundational SSH Service Outage

The foundational lab included a controlled SSH service outage.

The investigation reinforced:

- Service-state inspection.
- Process identification.
- Journal investigation.
- Controlled service restoration.
- Post-recovery service verification.

Service availability and successful remote SSH authentication represent distinct verification levels.

---

## 9. Service Runtime State & Startup Configuration

### Systemd State Interpretation

| State | Interpretation |
|---|---|
| Loaded | The unit definition has been loaded |
| Active | The unit is active according to systemd |
| Inactive | The unit is not currently active |
| Failed | The unit entered a failed state |
| Enabled | Applicable unit-file enablement configuration exists |
| Disabled | Applicable enablement configuration is absent |

An active unit is not necessarily associated with a continuously running process.

A disabled service may still be started manually or activated through dependencies, sockets, timers, or other mechanisms.

An enabled service is not guaranteed to start successfully.

### Runtime and Enablement Inspection

```bash
systemctl is-active <service>
systemctl is-enabled <service>
```

### Common State Combinations

| Runtime state | Enablement state | General interpretation |
|---|---|---|
| Active | Enabled | Currently active and enabled |
| Active | Disabled | Currently active without normal enablement |
| Inactive | Enabled | Not currently active despite enablement |
| Inactive | Disabled | Not currently active and not enabled |

### Runtime Recovery

```bash
sudo systemctl start <service>
```

Starts the service without necessarily changing its enablement configuration.

### Startup Enablement

```bash
sudo systemctl enable <service>
```

Configures applicable unit-file enablement without necessarily starting the service immediately.

### Combined Operation

Supplementary example:

```bash
sudo systemctl enable --now <service>
```

This combines enablement with an immediate start request where supported.

### Troubleshooting Startup Problems

If a service works after manual startup but is unavailable following reboot, investigate:

- Enablement configuration.
- Boot-time service logs.
- Dependencies.
- Configuration validity.
- Required files and resources.
- Service activation mechanisms.

### Verification Boundary

Enablement verification establishes applicable startup configuration.

Successful startup following reboot requires separate observation.

### Independent Ticket Relevance

INC-003 and INC-005 demonstrated inactive and disabled cron service conditions.

INC-006 demonstrated an inactive cron service whose enablement was verified following recovery.

INC-006 did not establish that enablement required correction.

---

## 10. Log & Journal Investigation

### File-Based Log Investigation

Locate a relevant file:

```bash
find <directory> -name '<pattern>'
```

Inspect a file:

```bash
less <file>
```

Search for matching content:

```bash
grep '<pattern>' <file>
```

Inspect recent lines:

```bash
tail -n 10 <file>
```

Monitor appended content:

```bash
tail -f <file>
```

Supplementary log-following option:

```bash
tail -F <file>
```

`tail -F` follows a filename and retries when the file becomes unavailable, which can be useful when logs are replaced or rotated.

### Log Investigation Workflow

```mermaid
flowchart TD
    A["Log evidence required"] --> B["Identify relevant log source"]
    B --> C{"File location known?"}
    C -->|No| D["Locate relevant file"]
    C -->|Yes| E["Inspect file"]
    D --> E
    E --> F["Filter relevant messages"]
    F --> G["Correlate timestamps and symptoms"]
    G --> H{"Live observation required?"}
    H -->|Yes| I["Monitor relevant log output"]
    H -->|No| J["Document relevant findings"]
    I --> J
```

### Systemd Journal

Inspect service-specific history:

```bash
journalctl -u <service>
```

Inspect recent service entries:

```bash
journalctl -u <service> -n 10
```

Inspect a relevant time window:

```bash
journalctl -u <service> --since "<time>"
```

Inspect recent error-priority or more severe entries:

```bash
journalctl -p err -n 20
```

Inspect the current boot:

```bash
journalctl -b
```

Inspect the previous retained boot:

```bash
journalctl -b -1
```

Previous-boot records depend on journal retention and storage configuration.

### Historical vs. Current Failures

A historical error does not independently establish a current service failure.

Evaluate:

- Timestamp.
- Affected service.
- Process identity.
- Reported symptoms.
- Current service state.
- Supporting diagnostic evidence.

The foundational lab included PAM, vmwgfx, and RETBleed-related journal entries.

These entries were not automatically treated as the cause of the investigated SSH condition.

### Controlled Application Log Monitoring

The foundational lab used two SSH sessions to demonstrate live application-log monitoring.

Monitoring session:

```bash
tail -f logs/application.log
```

Separate session:

```bash
echo "ERROR Web service health check failed" >> logs/application.log
```

The appended message was a simulated application error used to demonstrate live log monitoring.

It did not establish an actual web-service health-check failure.

The monitoring session displayed the appended entry.

Monitoring was stopped using:

```text
Ctrl+C
```

### Log Evidence Interpretation

| Finding | Appropriate interpretation |
|---|---|
| Historical service error | Investigate relevance to the current incident |
| Recent matching error | Supports further investigation |
| Clean service shutdown | Supports orderly termination rather than an observed crash |
| New application entry | Establishes additional recorded output |
| No new entries | Requires investigation of application behavior and logging dependencies |

### Related Documentation

- [Log Analysis](../02-system-administration/log-analysis.md)

---

## 11. SSH & Remote Connectivity Troubleshooting

### Documented SSH Architecture

```mermaid
flowchart LR
    A["Windows PowerShell"] --> B["127.0.0.1:2222"]
    B --> C["VirtualBox NAT port forwarding"]
    C --> D["10.0.2.15:22"]
    D --> E["Ubuntu OpenSSH service"]
    E --> F["labadmin session"]
```

| Component | Documented value |
|---|---|
| Host endpoint | 127.0.0.1 |
| Host forwarding port | TCP 2222 |
| Guest IPv4 address | 10.0.2.15 |
| Guest SSH port | TCP 22 |
| Administrative SSH account | labadmin |

The host forwarding port and guest service port do not need to match.

### Host TCP Reachability

From Windows PowerShell:

```powershell
Test-NetConnection 127.0.0.1 -Port 2222
```

A successful TCP connectivity test establishes reachability to the tested endpoint.

It does not independently establish successful SSH authentication.

### Guest Service Investigation

```bash
systemctl status ssh
systemctl status ssh.socket
systemctl is-active ssh
sudo ss -tlnp
```

Depending on the Ubuntu OpenSSH configuration, socket activation may participate in establishing the listening endpoint.

Inspect the applicable service and socket state.

### SSH Configuration Validation

```bash
sudo sshd -t
```

This validates applicable SSH server configuration and related startup requirements.

Successful validation does not independently establish that the SSH service is running or remotely reachable.

### SSH Journal

```bash
journalctl -u ssh
```

Review messages relevant to the investigated connection attempt or service condition.

### Verbose Client Diagnostics

From Windows PowerShell:

```powershell
ssh -v -p 2222 labadmin@127.0.0.1
```

Verbose diagnostics can provide information about:

- Connection establishment.
- Protocol negotiation.
- Host-key verification.
- Authentication attempts.
- Session establishment.

### Functional Verification

```powershell
ssh -p 2222 labadmin@127.0.0.1
```

After authentication, supplementary session-verification commands include:

```bash
hostname
whoami
who
echo "$SSH_CONNECTION"
echo "$SSH_CLIENT"
```

### Listening vs. Non-Listening TCP Sockets

```bash
ss -tlnp
ss -tn
```

| Command | Purpose |
|---|---|
| ss -tlnp | Displays listening TCP sockets and available process information |
| ss -tn | Displays non-listening TCP sockets in applicable connection states |

`ss -tn` is not restricted exclusively to established TCP connections.

Supplementary established-connection filter:

```bash
ss -tn state established
```

### SSH Investigation Workflow

```mermaid
flowchart TD
    A["SSH connection fails"] --> B["Inspect client endpoint and TCP reachability"]
    B --> C{"TCP endpoint reachable?"}
    C -->|No| D["Investigate forwarding, filtering and listener"]
    C -->|Yes| E["Investigate SSH negotiation and authentication"]
    D --> F["Inspect service and socket state"]
    F --> G["Inspect listener and relevant logs"]
    E --> G
    G --> H["Identify justified correction"]
    H --> I["Apply authorized correction"]
    I --> J["Retest actual SSH login"]
    J --> K{"Login successful?"}
    K -->|Yes| L["Verify session identity and functionality"]
    K -->|No| G
```

### Foundational Connection Refused Investigation

The foundational lab documented:

- An initial SSH connection refusal.
- Subsequent successful TCP connectivity testing.
- Active SSH service state.
- A listening guest SSH endpoint.
- Successful verbose SSH connection and authentication.

The exact initiating cause and specific corrective action responsible for the initial connection refusal were not independently established.

### Related Documentation

- [SSH Remote Administration](../03-remote-administration/ssh-remote-administration.md)

---

## 12. Ownership & Permission Troubleshooting

### Common Symptoms

- Permission denied.
- Unable to read a file.
- Unable to modify a file.
- Unable to create a file in a directory.
- Unexpected access after group configuration changes.

### Identify the Execution Context

```bash
whoami
id
```

Inspect configured account information:

```bash
id <user>
getent passwd <user>
getent group <group>
```

Configured group membership does not independently establish the active supplementary groups of an existing process or session.

### Inspect Resource Ownership and Permissions

```bash
ls -l <file>
ls -ld <directory>
```

Inspect:

- Resource owner.
- Resource group.
- Owner permissions.
- Group permissions.
- Other permissions.
- Relevant special permission bits.

### Permission Interpretation

| Permission | Regular file | Directory |
|---|---|---|
| Read | Read file contents | List directory entries |
| Write | Modify file contents | Modify directory entries when other requirements are satisfied |
| Execute | Execute an applicable file | Traverse or search the directory |

Directory operations may depend on permissions throughout the relevant path.

Supplementary path inspection:

```bash
namei -l <path>
```

Supplementary ACL inspection:

```bash
getfacl <path>
```

### Traditional Permission Selection

Under ordinary discretionary permission evaluation without additional ACL or privilege considerations:

1. If the execution identity matches the resource owner, evaluate owner permissions.
2. Otherwise, if an applicable group matches the resource group, evaluate group permissions.
3. Otherwise, evaluate other permissions.

The traditional owner, group, and other permission classes are not simply combined.

Additional ACLs, capabilities, privileged execution, mandatory access-control policies, mount options, and filesystem attributes may affect access decisions.

### Targeted Permission Changes

Supplementary command templates:

```bash
sudo chown <owner>:<group> <path>
sudo chmod g+w <path>
```

Apply ownership or permission changes only when justified by the intended access policy.

Avoid broad permissions such as unrestricted write access when narrower permissions satisfy the requirement.

### Permission Investigation Workflow

```mermaid
flowchart TD
    A["Permission denied"] --> B["Identify execution identity"]
    B --> C["Inspect active group credentials"]
    C --> D["Inspect resource ownership"]
    D --> E["Inspect applicable permissions and path"]
    E --> F["Determine missing access requirement"]
    F --> G{"Authorized correction established?"}
    G -->|Yes| H["Apply smallest justified change"]
    G -->|No| I["Investigate additional restrictions or escalate"]
    H --> J["Retest original operation as intended user"]
    J --> K{"Access restored?"}
    K -->|Yes| L["Verify intended access policy"]
    K -->|No| I
```

### Foundational Two-Stage Permission Investigation

The foundational lab investigated write access for junior1 to:

```text
/srv/linuxsupport
```

The investigation established:

- junior1 belonged to the linuxsupport group.
- Directory group ownership initially required correction.
- Correct group ownership alone did not restore write access.
- The applicable group write permission was also missing.
- Adding the required group write permission restored the tested file-creation operation.

This demonstrated that correct group membership and resource group ownership do not independently establish sufficient access.

### Related Documentation

- [Users, Groups and Permissions](../02-system-administration/users-groups-and-permissions.md)

---

## 13. Shared Directory Group Inheritance

### Group Inheritance Problem

A shared directory may have the intended group ownership while newly created files receive a different group.

The foundational lab demonstrated this behavior using:

```text
/srv/linuxsupport
```

### Directory Setgid

The setgid permission on a directory normally causes newly created filesystem objects to inherit the directory's group.

Supplementary command:

```bash
sudo chmod g+s /srv/linuxsupport
```

Inspect the resulting directory permissions:

```bash
ls -ld /srv/linuxsupport
```

### Documented Foundational Results

| File | Documented ownership |
|---|---|
| test.txt | junior1:junior1 |
| ticket2.txt | junior1:linuxsupport |

The second file demonstrated the intended group inheritance following the directory setgid configuration.

### Group Inheritance vs. Write Access

Setgid controls group inheritance.

It does not independently grant:

- Group write access.
- Directory traversal access.
- File modification access.
- Access through restrictive ACLs.

File creation permissions may also depend on the creating process, requested creation mode, umask, and applicable default ACLs.

### Verification

Inspect the directory:

```bash
ls -ld /srv/linuxsupport
```

Inspect the newly created file:

```bash
ls -l /srv/linuxsupport/ticket2.txt
```

Verify both:

- Expected group inheritance.
- Intended functional access.

---

## 14. Storage Capacity & Inode Troubleshooting

### Common Symptoms

- No space left on device.
- File creation failure.
- Application logging failure.
- Unexpected filesystem capacity.
- Missing expected filesystem mount.

### Identify the Affected Filesystem

Supplementary diagnostic templates:

```bash
findmnt --target <path>
findmnt --mountpoint <path>
lsblk
```

The containing filesystem and intended mountpoint should be identified before remediation.

If an expected filesystem is not mounted, operations against its intended mount directory may affect the underlying filesystem instead.

### Block Capacity

```bash
df -h <path>
```

Inspect:

- Filesystem size.
- Used capacity.
- Available capacity.
- Reported utilization.
- Mount location.

### Inode Availability

```bash
df -i <path>
```

Inspect:

- Total inodes.
- Used inodes.
- Available inodes.
- Inode utilization.

Filesystem block exhaustion and inode exhaustion can occur independently or simultaneously.

### New File Creation vs. Existing File Modification

Creating a new regular file generally requires an available inode on an inode-based filesystem.

Appending to an existing regular file does not ordinarily require allocating another inode for that file.

However, applications may require additional inodes when:

- Creating temporary files.
- Creating new log files.
- Replacing existing files.
- Rotating logs.
- Creating other filesystem objects.

Existing-file modification still depends on applicable access permissions, block availability, and other filesystem resources.

Inode allocation behavior varies between filesystem implementations.

The error No space left on device does not independently establish which filesystem resource is exhausted.

### Storage Troubleshooting Workflow

```mermaid
flowchart TD
    A["Capture exact file operation error"] --> B["Identify filesystem and mount state"]
    B --> C["Inspect access requirements"]
    C --> D{"Access or mount fault confirmed?"}
    D -->|Yes| E["Apply authorized targeted correction"]
    D -->|No| F["Inspect block and inode availability"]
    E --> G{"Original operation succeeds?"}
    G -->|Yes| H["Verify complete affected workflow"]
    G -->|No| I{"Allocation failure remains?"}
    I -->|Yes| F
    I -->|No| J["Investigate remaining fault or escalate"]
    F --> K{"Which resources are exhausted?"}
    K -->|Blocks only| L["Investigate block allocation"]
    K -->|Inodes only| M["Investigate inode consumption"]
    K -->|Both| N["Investigate both constraints"]
    K -->|Neither| O["Investigate other restrictions"]
    L --> P{"Authorized correction established?"}
    M --> P
    N --> P
    O --> P
    P -->|No| J
    P -->|Yes| Q["Apply targeted remediation"]
    Q --> R["Recheck relevant filesystem resources"]
    R --> S{"Original operation succeeds?"}
    S -->|Yes| H
    S -->|No| J
    H --> T{"Complete workflow restored?"}
    T -->|Yes| U["Document recovery"]
    T -->|No| J
```

### Documented INC-006 Storage Findings

The independent INC-006 troubleshooting ticket investigated file creation and scheduled application logging failures under:

```text
/mnt/ticket006
```

The original investigation documented:

```bash
touch /mnt/ticket006/test.txt
df -h /mnt/ticket006
df -i /mnt/ticket006
```

| Measurement | Documented result |
|---|---|
| Filesystem size | Approximately 16M |
| Used capacity | Approximately 24K |
| Available capacity | Approximately 15M |
| Block utilization | Approximately 1% |
| Free inodes | 0 |
| Inode utilization | 100% |
| Inode utilization following cleanup | Approximately 5% |

The capacity values preserve the rounded human-readable units reported in the original documentation.

The filesystem type was not established in the independent troubleshooting ticket.

### Documented Corrective Action

The original controlled lab remediation included:

```bash
sudo rm -f /mnt/ticket006/log-*
df -i /mnt/ticket006
```

The removed files were documented as disposable lab files responsible for excessive inode consumption.

This command is retained as historical documentation of the controlled exercise.

It is not a general-purpose storage cleanup recommendation.

### Supplementary Cleanup Safeguards

Before removing files:

1. Identify the affected filesystem.
2. Verify the intended path and mount state.
3. Identify the exhausted resource.
4. Inspect proposed cleanup candidates.
5. Confirm that the files are disposable.
6. Consider application dependencies and retention requirements.
7. Preserve required evidence or backups.
8. Obtain appropriate authorization.
9. Apply targeted remediation.
10. Verify actual resource recovery.

Supplementary candidate-inspection example:

```bash
find /mnt/ticket006 -maxdepth 1 -type f -name 'log-*' -print
```

This command was not documented as an executed INC-006 command.

It is not an exact representation of every filesystem entry that the original shell wildcard could match.

Previewing files does not eliminate races between inspection and removal.

Remaining hard links or open references may delay resource reclamation.

Successful command execution does not independently establish that the required resources were recovered.

### Verification Boundary

INC-006 established that inode exhaustion prevented new file creation.

It did not independently establish that inode exhaustion prevented appending to an existing application log.

Restored inode availability was documented.

A separate successful repetition of the original file-creation command was not retained.

Subsequent application log generation and growth were documented following scheduler recovery.

### Related Documentation

- [Storage and LVM](../02-system-administration/storage-and-lvm.md)
- [INC-006 — Scheduled Application Logging Failure](../04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md)

---

## 15. Package Management Troubleshooting

### Inspect Installation State

```bash
dpkg -l <package>
```

Interpret the package status rather than relying solely on the presence of a package name.

### Search Available Packages

```bash
apt search <package>
```

### Inspect Package Metadata

```bash
apt show <package>
```

Inspect relevant information such as:

- Package description.
- Version.
- Dependencies.
- Installation requirements.

### Install an Approved Package

```bash
sudo apt install <package>
```

Package installation changes system state and should be authorized.

### Functional Verification

Verify:

- Package database state.
- Expected executable availability.
- Expected application behavior.

### Foundational Package Example

The foundational lab practiced package management using tree.

```bash
dpkg -l tree
apt search '^tree$'
apt show tree
sudo apt install tree
dpkg -l tree
tree --version
tree /srv/linuxsupport
```

The exercise demonstrated package inspection, installation, and functional verification.

### Remove, Purge and Autoremove

| Operation | Purpose |
|---|---|
| apt remove | Removes the package while potentially retaining configuration |
| apt purge | Removes the package and applicable package-managed configuration |
| apt autoremove | Removes eligible automatically installed packages no longer required |

Purging a package does not necessarily remove all user-generated data or application files.

### Documented Package Removal

```bash
sudo apt remove tree
```

The foundational lab documented removal of the tree package.

The exact post-removal verification command was not independently retained.

### Safer Dependency Cleanup

```bash
sudo apt autoremove --dry-run
```

This previews the proposed operation without performing package removal.

Review the proposed changes before authorizing actual cleanup.

The dry-run exercise does not establish that unused dependencies were subsequently removed.

### Package Troubleshooting Workflow

```mermaid
flowchart TD
    A["Required software unavailable"] --> B["Inspect package installation state"]
    B --> C{"Package installed?"}
    C -->|No| D["Search and inspect package metadata"]
    D --> E["Install approved package"]
    C -->|Yes| F["Investigate executable and configuration"]
    E --> G["Verify package state"]
    F --> G
    G --> H["Test required functionality"]
```

---

## 16. Filesystem Searching & Configuration Change Safety

### Find vs. Grep

Use find to locate filesystem objects.

```bash
find <directory> -name '<pattern>'
```

Use grep to locate matching text.

```bash
grep '<pattern>' <file>
```

| Command | Primary purpose |
|---|---|
| find | Locate filesystem objects |
| grep | Search text content |
| less | Inspect file content interactively |
| tail | Inspect recent lines or monitor appended content |

### Configuration Backup

Before modifying an important configuration file, preserve an appropriate copy when authorized.

Supplementary example:

```bash
sudo cp -a /path/to/config /path/to/config.backup
```

The source and destination paths are illustrative placeholders.

Backup procedures should consider:

- Ownership.
- Permissions.
- Sensitive configuration content.
- Available storage.
- Existing backup policy.
- Application-specific recovery requirements.

### Configuration Change Workflow

```mermaid
flowchart TD
    A["Configuration change required"] --> B["Inspect current configuration"]
    B --> C["Preserve appropriate backup"]
    C --> D["Apply targeted change"]
    D --> E["Validate configuration"]
    E --> F{"Validation successful?"}
    F -->|Yes| G["Apply configuration if required"]
    F -->|No| H["Correct or restore configuration"]
    G --> I["Retest affected functionality"]
    I --> J{"Expected functionality restored?"}
    J -->|Yes| K["Document change"]
    J -->|No| H
    H --> L["Validate restored configuration"]
    L --> M["Verify recovery or escalate"]
```

### Backup vs. Restore Verification

Creating a backup does not independently establish:

- Backup integrity.
- Successful restoration.
- Application consistency.
- Complete disaster-recovery capability.

The foundational file-management activities demonstrated file copying and backup organization.

A complete configuration restoration exercise was not independently established by those activities.

---

## 17. Scheduled Task Troubleshooting

### Common Symptoms

- Scheduled task does not execute.
- Expected output file is missing.
- Existing output file stops receiving new entries.
- Scheduler unavailable.
- Scheduled execution fails following reboot.

### Scheduler Investigation

```bash
systemctl status cron
systemctl is-active cron
systemctl is-enabled cron
pgrep -a cron
```

Inspect current scheduler state, applicable startup configuration, and supporting process information.

### Inspect User Crontab

```bash
crontab -l
```

This displays the crontab associated with the current execution context.

Supplementary authorized inspection of another user's crontab:

```bash
sudo crontab -u <user> -l
```

A user crontab does not represent every system-wide scheduled task.

### Cron Schedule Fields

```text
minute hour day-of-month month day-of-week command
```

| Field | General range |
|---|---|
| Minute | 0–59 |
| Hour | 0–23 |
| Day of month | 1–31 |
| Month | 1–12 |
| Day of week | 0–7 |

Both 0 and 7 represent Sunday in the documented cron implementation.

System-wide crontab formats may additionally require an execution username.

### Foundational Scheduled Task

```cron
* * * * * date >> /home/labadmin/support-lab/cron-test.log
```

The foundational lab used this entry to append a timestamp every minute.

### Scheduled Task Investigation

Inspect:

- Scheduler state.
- Intended crontab account.
- Schedule syntax.
- Command and arguments.
- Required executable paths.
- Execution environment.
- Destination ownership and permissions.
- Available filesystem resources.
- Relevant logs.

Cron execution environments may differ from interactive shell environments.

### Scheduler Journal

```bash
journalctl -u cron --since "10 minutes ago"
```

Inspect relevant scheduler activity.

A scheduler invocation record does not independently establish that the invoked command completed successfully.

### Functional Output Verification

```bash
cat ~/support-lab/cron-test.log
```

Supplementary monitoring:

```bash
tail -f ~/support-lab/cron-test.log
```

Verify that expected output appears without manually executing the scheduled workload.

### Scheduled Task Troubleshooting Workflow

```mermaid
flowchart TD
    A["Expected scheduled output missing"] --> B["Inspect scheduler state"]
    B --> C{"Scheduler available?"}
    C -->|No| D["Investigate service state and logs"]
    D --> E["Restore scheduler if authorized"]
    C -->|Yes| F["Inspect task definition"]
    E --> F
    F --> G["Inspect schedule and execution identity"]
    G --> H["Inspect command, paths and destination access"]
    H --> I["Inspect relevant filesystem resources"]
    I --> J["Review scheduler and application logs"]
    J --> K["Correct identified fault"]
    K --> L["Observe expected scheduled execution"]
    L --> M{"Expected output generated?"}
    M -->|Yes| N["Verify applicable startup configuration"]
    M -->|No| J
    N --> O["Document outcome"]
```

### Foundational Scheduled Task Cleanup

The foundational lab removed the test crontab entry following verification.

The crontab was inspected again.

The output file remained available.

No additional timestamp was observed during the documented post-removal observation period.

This establishes cessation of observed test output within that period rather than indefinite verification.

### Independent Scheduled Task Troubleshooting Examples

| Ticket | Identified faults | Documented verification |
|---|---|---|
| INC-003 | Inactive and disabled cron service | Cron restored and enabled; automatically generated test timestamps reported |
| INC-005 | Inactive and disabled cron service; incorrect destination-file ownership and insufficient write access | Cron restored and enabled; manual append verified; automatic scheduled execution not independently established |
| INC-006 | Incorrect directory ownership; inode exhaustion; inactive cron service | Directory access reported restored; inode availability recovered; cron restored; scheduled application output reported generated; enablement verified |

### Verification Distinctions

An active scheduler does not independently establish successful execution of a particular scheduled workload.

A successful manual append verifies destination write access under the tested execution context.

It does not independently establish automatic scheduled execution.

Automatically generated timestamps support verification of the tested scheduled workload.

Observed application log growth and new entries support functional output verification.

Correlation with the intended task definition, execution account, schedule, invocation records, and expected output provides stronger attribution to the scheduled workload.

INC-006 did not retain the exact scheduled command, schedule, or executing crontab account.

Service enablement does not independently establish successful startup after reboot.

### Related Documentation

- [Cron and Scheduled Tasks](../02-system-administration/cron-and-scheduled-tasks.md)

---

## 18. Virtualization & Host-Level Troubleshooting

### Common Symptoms

- Virtual machine fails to boot.
- Guest becomes unresponsive.
- Guest fails following virtual hardware changes.
- Virtualization performance changes unexpectedly.
- Guest resources do not match expected allocation.

### Guest-Level Investigation

```bash
hostnamectl
lscpu
nproc
free -h
lsblk
```

Inspect the guest operating system and visible resources.

### Hypervisor-Level Investigation

Inspect:

- Virtual CPU allocation.
- Memory allocation.
- Virtual disk configuration.
- Virtual network adapter configuration.
- Virtual machine state.
- VirtualBox diagnostic logs.

### Host-Level Investigation

Consider:

- Available host resources.
- Hardware virtualization support.
- Host hypervisor configuration.
- Microsoft virtualization dependencies.
- Virtualization-based security configuration.
- Compatibility between virtualization components.

The presence of Microsoft hypervisor-related VirtualBox log messages does not independently establish a virtualization failure.

### Virtualization Troubleshooting Workflow

```mermaid
flowchart TD
    A["Virtual machine failure"] --> B["Inspect guest configuration"]
    B --> C["Inspect virtual hardware configuration"]
    C --> D["Review VirtualBox logs"]
    D --> E["Inspect host resources and virtualization dependencies"]
    E --> F["Identify supported corrective action"]
    F --> G["Apply authorized change"]
    G --> H["Retest original virtual machine operation"]
    H --> I["Verify expected guest resources"]
```

### Foundational Multi-vCPU Boot Failure

The foundational lab documented:

- Successful guest operation with one virtual CPU.
- Guest boot failure following allocation of two virtual CPUs.
- Investigation of VirtualBox diagnostic information.
- Microsoft hypervisor and host virtualization-related findings.
- Modification of relevant host virtualization configuration.
- Successful subsequent guest operation with two virtual CPUs.

Guest CPU allocation was verified using:

```bash
nproc
```

The reported result was two available processing units.

The exact host configuration changes and final virtualization backend were not independently established in the retained documentation.

The observed recovery supports the relevance of host virtualization dependencies in this specific lab environment.

It does not establish that Microsoft virtualization components universally prevent VirtualBox operation.

### Related Documentation

- [Virtual Machine Deployment](../01-server-deployment/virtual-machine-deployment.md)
- [Virtualization Troubleshooting](../01-server-deployment/virtualization-troubleshooting.md)

---

## 19. Multi-Fault Incident Troubleshooting

### Multiple Contributing Faults

A single reported symptom may result from multiple independent or interacting technical conditions.

Correcting the first identified fault does not necessarily resolve the complete incident.

### Multi-Fault Investigation

```mermaid
flowchart TD
    A["Identify original symptom"] --> B["Investigate earliest relevant dependency"]
    B --> C["Identify confirmed fault"]
    C --> D["Apply targeted correction"]
    D --> E["Verify corrected component"]
    E --> F["Retest original symptom"]
    F --> G{"Original symptom resolved?"}
    G -->|No| H["Investigate remaining dependencies"]
    H --> C
    G -->|Yes| I["Verify complete affected workflow"]
    I --> J{"Recovery established?"}
    J -->|No| H
    J -->|Yes| K["Document findings and outcome"]
```

### Independent INC-006 Example

The independent scheduled application logging failure demonstrated three contributing faults.

| Investigation stage | Identified fault |
|---|---|
| Stage 1 | Incorrect directory ownership |
| Stage 2 | Filesystem inode exhaustion |
| Stage 3 | Inactive cron service |

The documented investigation progressed through:

```text
Inspect directory access
        ↓
Correct directory ownership
        ↓
Investigate remaining file creation failure
        ↓
Identify inode exhaustion
        ↓
Recover inode availability
        ↓
Investigate missing scheduled output
        ↓
Identify inactive cron service
        ↓
Restore cron service
        ↓
Verify application log output
        ↓
Verify cron enablement
```

The original ticket reported restored directory access, recovered inode availability, restored cron activity, and new application log output.

The exact initiating mechanism responsible for the multiple technical conditions was not established.

### Operational Lesson

Investigate and verify each identified condition individually.

Do not assume that the first successful correction establishes complete recovery.

---

## 20. Verification Methodology

### Component-Level Verification

Confirm that the corrected technical component has reached its intended state.

Examples:

- Expected IP address present.
- Required route available.
- Service active.
- Expected process present.
- Applicable TCP listener available.
- Correct ownership and permissions.
- Available filesystem resources.

### Functional Verification

Retest the original affected operation.

Examples:

- Successful SSH login.
- Successful file creation.
- Successful file modification.
- Successful hostname resolution.
- Expected application response.
- Expected scheduled output.

### Persistence Verification

When required, establish that the intended configuration survives the relevant restart or reboot.

Examples:

- Persistent network configuration.
- Applicable service enablement.
- Required filesystem mount configuration.
- Persistent application configuration.

Configured persistence and observed post-reboot behavior represent different verification levels.

### Verification Levels

| Level | Purpose |
|---|---|
| Command execution | Establish whether a command completed |
| Configuration inspection | Establish the observed configuration |
| Runtime inspection | Establish current component state |
| Functional testing | Establish whether the tested operation works |
| Persistence testing | Establish behavior following the relevant restart |
| Evidence correlation | Strengthen attribution of observed recovery |

### Verification Workflow

```mermaid
flowchart TD
    A["Corrective action completed"] --> B["Inspect corrected component"]
    B --> C["Retest original affected operation"]
    C --> D{"Operation successful?"}
    D -->|No| E["Continue investigation"]
    D -->|Yes| F["Verify dependent functionality"]
    F --> G{"Persistence required?"}
    G -->|Yes| H["Verify applicable persistence"]
    G -->|No| I["Document observed outcome"]
    H --> I
```

### Verification Boundaries

Do not claim:

- Successful authentication based only on TCP reachability.
- Successful application recovery based only on service activity.
- Automatic scheduled execution based only on a manual append.
- Successful post-reboot behavior based only on enablement.
- Successful restoration based only on backup creation.
- Complete incident resolution based only on command success.

Document remaining limitations when the available evidence does not establish a particular verification level.

---

## 21. Independent Troubleshooting Ticket Mapping

The following six troubleshooting tickets were independently completed within the controlled Homelab 1 environment.

### INC-001 — Network Connectivity Failure

Technical areas:

- IPv4 configuration.
- Default routing.
- Gateway reachability.
- External connectivity.
- DNS resolution.
- Functional network verification.

The documented investigation included a gateway retest following the relevant routing correction.

The ticket demonstrates layered network investigation and verification of restored connectivity.

### INC-002 — File Permission Failure

Technical areas:

- Execution identity.
- Group membership.
- File ownership.
- Traditional Linux permissions.
- Targeted permission remediation.

The investigation involved junior1 and:

```text
/tmp/shared-team.txt
```

The documented file ownership was root:support.

The required group write permission was missing.

The targeted group-write correction restored the tested append operation.

### INC-003 — Scheduled Task Failure

Technical areas:

- Cron service availability.
- Startup enablement.
- Process investigation.
- Journal analysis.
- Scheduled output verification.

The investigation identified inactive and disabled cron service conditions.

The service was restored and enabled.

Automatically generated test timestamps were reported.

The original retained crontab example contains a leading comment marker, so the exact installed active entry should not be inferred solely from that retained line.

### INC-004 — SSH and Shared File Failure

Technical areas:

- SSH service and socket investigation.
- TCP listener verification.
- Remote authentication.
- Shared file permissions.
- Multi-fault investigation.

The ticket documented inactive SSH service and socket conditions and insufficient shared-file group permissions.

Remote SSH functionality was verified using labadmin.

The shared-file write operation was verified using junior1.

Successful SSH authentication as labadmin does not independently establish successful SSH authentication as junior1.

### INC-005 — Scheduled Task and Destination Permission Failure

Technical areas:

- Cron service state.
- Startup enablement.
- Destination-file ownership.
- File permissions.
- Manual functional verification.

The investigation identified inactive and disabled cron service conditions and incorrect ownership of the scheduled output destination.

Cron was restored and enabled.

Destination ownership and permissions were corrected.

A successful manual append was documented.

Automatic scheduled execution following remediation was not independently established.

### INC-006 — Scheduled Application Logging Failure

Technical areas:

- Directory ownership.
- Filesystem block capacity.
- Inode exhaustion.
- Targeted storage remediation.
- Cron service investigation.
- Application output verification.
- Multi-fault troubleshooting.

The investigation identified incorrect directory ownership, inode exhaustion, and an inactive cron service.

The original ticket reported restored directory access, recovered inode availability, restored cron service activity, new application log entries, observed log growth, and verified cron enablement.

The exact scheduled command, schedule, executing crontab account, and filesystem type were not established in the retained troubleshooting ticket documentation.

### Ticket Classification

These six tickets represent independently completed troubleshooting exercises.

They are distinct from:

- Foundational practical activities.
- Six guided practice scenarios.
- Twenty-one individual guided troubleshooting exercises.
- Supplementary reference workflows.

### Related Documentation

- [Troubleshooting Portfolio](../04-troubleshooting/README.md)
- [Guided Practice Scenarios](../04-troubleshooting/guided-practice/README.md)

---

## 22. Diagnostic Starting Points

Commands containing angle-bracket placeholders are templates.

Replace the placeholders with the appropriate values before execution.

Do not enter the angle brackets literally.

| Reported problem | Initial diagnostic commands |
|---|---|
| Interface configuration | `ip link`, `ip addr` |
| Routing | `ip route` |
| Gateway reachability | `ping -c 4 <gateway>` |
| External connectivity | `ping -c 4 <destination>` |
| DNS resolution | `resolvectl status`, `resolvectl query <hostname>` |
| Application connectivity | `curl -I <URL>` |
| System performance | `top`, `uptime`, `free -h` |
| Process investigation | `pgrep -a <process>`, `ps aux` |
| Shell job investigation | `jobs`, `jobs -l` |
| Service state | `systemctl status <service>`, `systemctl is-active <service>` |
| Startup configuration | `systemctl is-enabled <service>` |
| Service journal | `journalctl -u <service> -b` |
| TCP listeners | `ss -tlnp` |
| Non-listening TCP sockets | `ss -tn` |
| SSH TCP reachability | `Test-NetConnection <host> -Port <port>` |
| SSH configuration | `sudo sshd -t` |
| SSH verbose diagnostics | `ssh -v -p <port> <user>@<host>` |
| Current execution identity | `whoami`, `id` |
| Configured account information | `id <user>`, `getent passwd <user>` |
| Configured group information | `getent group <group>` |
| File ownership and permissions | `ls -l <path>` |
| Directory ownership and permissions | `ls -ld <path>` |
| Path permissions | `namei -l <path>` |
| Access control lists | `getfacl <path>` |
| Locate files | `find <directory> -name '<pattern>'` |
| Inspect file contents | `less <file>`, `cat <file>` |
| Search text | `grep '<pattern>' <file>` |
| Recent log entries | `tail -n 10 <file>` |
| Live log monitoring | `tail -f <file>` |
| Follow potentially rotated logs | `tail -F <file>` |
| Package installation state | `dpkg -l <package>` |
| Package search | `apt search <package>` |
| Package metadata | `apt show <package>` |
| Scheduler state | `systemctl status cron` |
| User crontab | `crontab -l` |
| Scheduler process | `pgrep -a cron` |
| Scheduler journal | `journalctl -u cron -b` |
| Scheduler enablement | `systemctl is-enabled cron` |
| Containing filesystem | `findmnt --target <path>` |
| Expected mountpoint | `findmnt --mountpoint <path>` |
| Filesystem block capacity | `df -h <path>` |
| Filesystem inode availability | `df -i <path>` |
| Block devices | `lsblk`, `lsblk -f` |
| LVM physical volumes | `sudo pvs` |
| LVM volume groups | `sudo vgs` |
| LVM logical volumes | `sudo lvs` |
| Guest system identity | `hostnamectl` |
| Guest CPU configuration | `lscpu`, `nproc` |

Test-NetConnection is a Windows PowerShell command.

Some Linux diagnostic commands depend on installed packages, permissions, filesystem support, or system configuration.

The reference combines documented practical commands and supplementary diagnostic options.

It does not establish execution of every listed command during every troubleshooting exercise.

### Command Interpretation Safeguards

- Select commands according to the actual symptom.
- Verify the intended execution context.
- Use elevated privileges only when required and authorized.
- Interpret output within the relevant operational context.
- Distinguish historical evidence from current failures.
- Distinguish configuration from runtime state.
- Distinguish component availability from functional recovery.
- Protect sensitive diagnostic information.

### Related Documentation

- [Linux Command Reference](command-reference.md)

---

## 23. Incident Documentation Standards

A completed troubleshooting ticket should clearly communicate the technical investigation and observed outcome.

### Required Documentation Elements

| Element | Purpose |
|---|---|
| Ticket identifier | Establish unique reference |
| Reported symptom | Describe the original problem |
| Environment | Identify relevant infrastructure |
| Investigation | Document diagnostic actions |
| Technical findings | Explain observed conditions |
| Identified cause | Explain supported technical causes |
| Corrective action | Document authorized remediation |
| Verification | Establish observed recovery |
| Limitations | Identify unsupported or unverified conclusions |
| Lessons learned | Preserve relevant troubleshooting knowledge |

### Evidence Classification

Distinguish between:

- Documented command execution.
- Reported command output.
- Technical interpretation.
- Reconstructed configuration examples.
- Supplementary diagnostic recommendations.
- Expected results.
- Independently established verification.

Do not present reconstructed or supplementary commands as documented execution.

### Root Cause Documentation

Document the technical conditions established by the investigation.

Do not attribute a fault to a particular person, initiating event, or administrative action unless the available evidence supports that attribution.

### Professional Documentation

Troubleshooting documentation should be:

- Technically accurate.
- Clearly structured.
- Reproducible where appropriate.
- Consistent in terminology.
- Explicit about verification boundaries.
- Free of unnecessary sensitive information.

---

## 24. Confidentiality, Integrity & Availability

Troubleshooting activities should preserve confidentiality, integrity, and availability.

### Confidentiality

Protect:

- Passwords.
- Private SSH keys.
- Authentication tokens.
- Sensitive configuration.
- Personal information.
- Confidential application logs.

Diagnostic output should be reviewed before external publication.

### Integrity

Preserve:

- Original configuration where appropriate.
- Relevant diagnostic evidence.
- Accurate command documentation.
- Expected ownership and permissions.
- Authorized application and system changes.

Avoid modifying unrelated components or presenting unsupported results.

### Availability

Consider:

- Service interruption.
- Remote access loss.
- Application dependencies.
- Storage availability.
- Scheduler availability.
- Recovery requirements.

A technically successful corrective action may still have operational consequences.

### Security-Aware Remediation

Apply the smallest authorized correction that restores the intended functionality.

Examples:

- Grant required group access instead of unrestricted permissions.
- Restore an intended service without unnecessarily exposing unrelated services.
- Remove confirmed disposable files rather than indiscriminately deleting logs.
- Preserve required evidence before modifying affected resources.

These principles reinforce security-aware troubleshooting rather than establishing implementation of a complete production security-control framework.

---

## 25. Core Troubleshooting Rules

### Five Original Core Troubleshooting Rules

#### 1. Do Not Assume. Verify.

Establish the actual system state through relevant diagnostic evidence.

Reported symptoms and initial assumptions guide investigation but do not independently establish technical causes.

#### 2. Do Not Skip Layers.

Investigate the earliest relevant dependency before investigating dependent functionality.

For example, verify network configuration and transport connectivity before attributing an SSH failure to authentication.

#### 3. Do Not Make Broad Changes First.

Apply the smallest justified and authorized corrective action.

Avoid unnecessary restarts, reboots, forced process termination, unrestricted permissions, and unrelated configuration changes.

#### 4. Always Retest the Original Symptom.

Correcting one abnormal condition does not necessarily resolve the complete incident.

Retesting helps identify additional contributing faults.

#### 5. A Successful Command Is Not Enough.

Verify the actual system state and affected functionality.

Command success, service activity, or configuration changes do not independently establish complete operational recovery.

### Supplementary Troubleshooting Principles

#### 6. Distinguish Runtime State from Persistent Configuration.

A temporary correction may restore current functionality without establishing persistence across service restarts or system reboots.

#### 7. Consider Host and Infrastructure Dependencies.

Virtualized system failures may involve guest configuration, hypervisor configuration, host resources, or host virtualization dependencies.

---

## Technical Competencies Reinforced

### Linux System Administration

- Operating-system diagnostics.
- Process identification and control.
- Systemd service investigation.
- Package management.
- User and group administration.
- Filesystem permissions.
- Storage resource inspection.

### Network Troubleshooting

- Interface investigation.
- IPv4 addressing.
- Routing inspection.
- Gateway and external connectivity.
- DNS resolution.
- Application connectivity.

### Remote Administration

- SSH service investigation.
- TCP listener inspection.
- NAT port-forwarding analysis.
- Remote authentication verification.
- Remote session diagnostics.

### Security-Aware Troubleshooting

- Least-privilege remediation.
- Execution-context verification.
- Ownership and permission analysis.
- Sensitive-data protection.
- Evidence preservation.

### Operational Investigation

- Log and journal analysis.
- Historical event correlation.
- Scheduled task troubleshooting.
- Multi-fault investigation.
- Functional verification.

### Virtualization Troubleshooting

- Guest resource inspection.
- Virtual hardware investigation.
- Hypervisor log analysis.
- Host virtualization dependency investigation.

### Technical Documentation

- Structured troubleshooting tickets.
- Technical cause identification.
- Corrective-action documentation.
- Verification boundaries.
- Accurate classification of practical activities.

---

## Professional Relevance

The methodology reinforces foundational competencies relevant to:

- Network Operations Center technician roles.
- Technical support roles.
- Linux support roles.
- Application support roles.
- IT infrastructure support roles.
- Entry-level system administration roles.

The controlled exercises demonstrate structured technical investigation and documentation.

They do not represent production incident ownership or professional operational experience.

---

## Documentation & Evidence

The methodology is supported by the original Homelab 1 documentation:

- Lab-1 Primary Lab Document.
- Lab-1 Linux Command Reference.
- Lab-1 Linux Concepts, Command Understanding & Extensions.
- Lab-1 Guided Practice Scenarios.
- (DailyReview)Lab-1 Troubleshooting-Scenarios-Portfolio-REVISED.
- (DailyReview)Lab-1 Linux Troubleshooting Quick reference & Decision Guide.

These source documents establish the foundational activities, guided troubleshooting procedures, independently completed troubleshooting tickets, and supporting conceptual knowledge.

Supplementary diagnostic workflows expand the original material without establishing additional undocumented practical execution.

---

## Scope & Limitations

This document represents a controlled Ubuntu Server homelab troubleshooting methodology.

It does not independently establish:

- Production infrastructure administration.
- Production incident response.
- Enterprise monitoring platform deployment.
- Continuous infrastructure monitoring.
- Production automation implementation.
- Comprehensive performance benchmarking.
- Complete disaster-recovery testing.
- Execution of every supplementary command.
- Implementation of every recommended operational safeguard.

Incident-specific execution and verification should be interpreted according to the corresponding technical document or independently completed troubleshooting ticket.

---

## Final Status

| Component | Status |
|---|---|
| Foundational Linux troubleshooting methodology | Documented |
| Network troubleshooting methodology | Documented |
| Process and service troubleshooting | Documented |
| SSH troubleshooting | Documented |
| Permission troubleshooting | Documented |
| Storage and inode troubleshooting | Documented |
| Log and journal investigation | Documented |
| Package management troubleshooting | Documented |
| Scheduled task troubleshooting | Documented |
| Virtualization troubleshooting | Documented |
| Guided practice scenarios | 6 documented scenarios |
| Individual guided exercises | 21 documented exercises |
| Independent troubleshooting tickets | 6 independently completed tickets |
| Functional verification methodology | Documented |
| Security-aware troubleshooting principles | Documented |

The methodology provides a structured foundation for subsequent networking, infrastructure, remote administration, and security operations homelabs.

---

## Repository Navigation

- [Main Repository README](../README.md)
- [Server Deployment](../01-server-deployment/README.md)
- [System Administration](../02-system-administration/README.md)
- [Remote Administration](../03-remote-administration/README.md)
- [Troubleshooting Portfolio](../04-troubleshooting/README.md)
- [Linux Command Reference](command-reference.md)
