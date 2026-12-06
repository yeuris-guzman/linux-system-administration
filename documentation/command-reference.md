# Linux Administration & Troubleshooting Command Reference

## Overview

This document provides a centralized command reference for the Ubuntu Server & Remote Administration homelab.

Commands are organized by technical domain, administrative purpose, and troubleshooting application.

The reference complements the repository's technical documentation, guided practice exercises, and six independently completed troubleshooting tickets.

## Objectives

- Select appropriate Linux diagnostic commands.
- Interpret system state and diagnostic results.
- Identify affected technical components.
- Distinguish diagnostic commands from corrective operations.
- Reinforce structured troubleshooting methodology.
- Apply targeted administrative and configuration changes.
- Verify service recovery and original functionality.
- Support Linux administration and technical support activities.

## Reference Scope

This document is based on the original Lab 1 Linux Command Reference and retains its 20 technical categories.

Supplementary technical explanations, diagnostic command variants, conceptual diagrams, and independent ticket mappings are included where appropriate.

The inclusion of a command does not establish that every example was executed during the homelab.

The completed incident reports provide the incident-specific findings, corrective actions, and documented verification results.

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
| Package manager | APT |
| Remote administration | OpenSSH |
| Guest SSH port | TCP/22 |
| Host forwarding endpoint | `127.0.0.1:2222` |

The network addressing represents the observed lab configuration rather than guaranteed permanent DHCP assignments.

## Command Usage Conventions

| Placeholder | Meaning |
|---|---|
| `<service>` | Applicable service or systemd unit |
| `<interface>` | Network interface |
| `<PID>` | Verified process identifier |
| `<process>` | Process name or matching pattern |
| `<name>` | Applicable search or matching value |
| `<user>` | Username |
| `<group>` | Group name |
| `<path>` | Filesystem path |
| `<directory>` | Directory path |
| `<file>` | File path |
| `<file/path>` | Applicable file or filesystem path |
| `<host>` | Hostname or IP address |
| `<hostname>` | Hostname |
| `<port>` | Network port |
| `<URL>` | Application URL |
| `<number>` | Required numeric value |
| `<job>` | Shell job identifier |
| `<command>` | Applicable shell command |
| `<time>` | Time expression |
| `<package>` | Package name or search expression |
| `<pattern>` | Search pattern |
| `<source>` | Source path |
| `<destination>` | Destination path |
| `<source-directory>` | Source directory |
| `<destination-directory>` | Destination directory |

Angle-bracket placeholders are explanatory notation and must be replaced before executing commands.

They are not literal shell arguments.

Commands using `sudo` require appropriate privilege delegation and authorization.

Command groups illustrate related operations and should not be interpreted as unconditional execution scripts.

---

## 1. System Identification & Resource Information

### Command Reference

| Command | Purpose |
|---|---|
| `hostname` | Display the current hostname |
| `hostnamectl` | Inspect system identity and operating environment |
| `uname -r` | Display the running kernel version |
| `nproc` | Display processing units available to the current process |
| `lscpu` | Inspect CPU architecture and processor information |
| `free -h` | Inspect memory and swap utilization |
| `uptime` | Inspect uptime and load averages |
| `top` | Monitor processes and system resource utilization |

### System Baseline Inspection

```bash
hostnamectl
uname -r
nproc
lscpu
free -h
uptime
top
```

### Diagnostic Interpretation

- `hostnamectl` can display hostname, operating system, kernel, architecture, and detected virtualization information.
- `uname -r` identifies the currently running kernel rather than every installed kernel.
- `nproc` reports logical processing units available to the current process, not necessarily physical CPU cores or every installed CPU.
- `lscpu` provides a broader view of processor architecture and recognized CPU resources.
- The available-memory field in `free -h` estimates memory available for additional workloads without swapping.
- Available memory is generally more useful than free memory alone when investigating memory pressure.
- Linux load averages represent averaged demand from runnable and certain uninterruptible tasks over 1, 5, and 15 minutes.
- Load averages are not CPU utilization percentages.
- `top` provides continuously updated process and resource information.

### Troubleshooting Application

These commands support investigation of incorrect server identity, unexpected vCPU availability, memory pressure, elevated system load, swap utilization, and resource-intensive processes.

### Related Documentation

- [Virtual Machine Deployment](../01-server-deployment/virtual-machine-deployment.md)
- [System Baseline](../01-server-deployment/system-baseline.md)
- [Process & Service Management](../02-system-administration/process-and-service-management.md)

---

## 2. Storage & Filesystems

### Command Reference

| Command | Purpose |
|---|---|
| `lsblk` | Display block devices and storage relationships |
| `df -h` | Inspect mounted filesystem capacity |
| `df -i` | Inspect filesystem inode availability |
| `ls -ld <directory>` | Inspect directory ownership and permissions |
| `sudo pvs` | Inspect LVM physical volumes |
| `sudo vgs` | Inspect LVM volume groups |
| `sudo lvs` | Inspect LVM logical volumes |

### Storage Inspection

```bash
lsblk
df -h
df -i
sudo pvs
sudo vgs
sudo lvs
```

### Storage Resource Relationships

```mermaid
flowchart TD
    A["Virtual Disk"]
    B["Partition"]
    C["LVM Physical Volume"]
    D["LVM Volume Group"]
    E["LVM Logical Volume"]
    F["Filesystem"]
    G["Mount Point"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
```

The diagram represents a conceptual LVM-backed storage arrangement consistent with the homelab.

Not every Linux storage configuration uses LVM or requires this exact arrangement.

### Diagnostic Interpretation

- `lsblk` identifies block devices and their relationships.
- `df -h` reports filesystem-level capacity rather than total physical disk capacity.
- Available filesystem capacity may exclude reserved blocks, depending on the filesystem.
- `df -i` reports filesystem-wide inode statistics where supported.
- Inode statistics reported for a directory path describe the filesystem containing that path, not only the directory.
- Available data-block capacity does not guarantee available inode resources.
- LVM volume group free capacity is distinct from available capacity inside an existing filesystem.
- LVM inspection commands do not resize storage resources.

### Independent Incident Application

INC-006 investigated a file creation failure despite available filesystem capacity.

```bash
ls -ld /mnt/ticket006
df -h /mnt/ticket006
df -i /mnt/ticket006
```

The documented findings included:

- Approximately 1% data-block utilization.
- 100% inode utilization.
- Zero free inodes.
- File creation returning `No space left on device`.

Removing identified disposable files restored inode availability.

The incident demonstrates why filesystem capacity and inode availability must be investigated separately.

### Related Documentation

- [Storage & Filesystem Management](../02-system-administration/storage-and-filesystem-management.md)
- [INC-006 — Scheduled Application Logging Failure](../04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md)

---

## 3. Network Interfaces, Addressing & Routing

### Command Reference

| Command | Purpose |
|---|---|
| `ip link` | Inspect network interfaces and link information |
| `ip link show <interface>` | Inspect a specific interface |
| `sudo ip link set <interface> up` | Administratively activate an interface |
| `ip addr` | Inspect assigned IP addresses and prefixes |
| `ip route` | Inspect the main IPv4 routing table |
| `ping -c 4 <host>` | Attempt four ICMP echo requests |

### Interface Inspection

```bash
ip link
ip link show enp0s3
ip addr
```

Administrative interface activation:

```bash
sudo ip link set enp0s3 up
```

Administrative UP state does not independently establish operational carrier, valid IP addressing, or successful DHCP configuration.

### Routing Inspection

```bash
ip route
```

The default invocation normally displays the main IPv4 routing table.

Routing decisions can also depend on policy-routing rules and other routing tables.

Within the applicable routing lookup, a default route provides a fallback when no more-specific route applies.

The presence of a default route does not independently establish that its next hop or upstream forwarding path is operational.

### Layered Connectivity Testing

```bash
ping -c 4 10.0.2.2
ping -c 4 8.8.8.8
ping -c 4 google.com
```

| Test | Diagnostic Purpose |
|---|---|
| Gateway IP | Test ICMP communication with the local gateway |
| External IP | Test reachability to an external IP destination |
| Hostname | Test name resolution and ICMP communication with the resolved destination |

A reachable gateway does not independently establish that the gateway can forward traffic to external networks.

A hostname may resolve successfully even when the subsequent ICMP test fails.

An unsuccessful ping does not automatically establish that the destination is unavailable because ICMP filtering and protocol-specific behavior can affect the result.

Successful ICMP communication does not establish that every application protocol is operational.

### Supplementary Routing Diagnostics

```bash
ip -4 addr show enp0s3
ip route get 8.8.8.8
ip rule show
```

The `ip route get` command performs a routing lookup for a destination without independently testing actual packet delivery.

The `ip rule show` command displays applicable routing-policy rules.

These additional forms support diagnostic precision and are not presented as commands executed in every incident.

### Independent Incident Application

INC-001 documented a valid IPv4 configuration, reachable local gateway, and missing default route.

The documented corrective command was:

```bash
sudo ip route add default via 10.0.2.2 dev enp0s3
```

The command restored runtime routing.

Persistent recovery across reboot or network reconfiguration was not independently verified in that ticket.

### Related Documentation

- [Network Configuration](../01-server-deployment/network-configuration.md)
- [INC-001 — External Network Connectivity Failure](../04-troubleshooting/completed-incidents/INC-001-external-connectivity-failure.md)

---

## 4. DNS & Application Connectivity

### Command Reference

| Command | Purpose |
|---|---|
| `resolvectl status` | Inspect systemd-resolved configuration |
| `resolvectl query <hostname>` | Query the configured resolution mechanism |
| `curl -I <URL>` | Request HTTP response headers |

### DNS Inspection

```bash
resolvectl status
resolvectl query google.com
```

`resolvectl status` displays resolver information, including applicable per-interface DNS configuration.

`resolvectl query` tests name resolution through systemd-resolved.

Successful name resolution may use cached information or other configured resolution mechanisms.

It does not necessarily establish that a new external DNS query was transmitted.

### HTTP/HTTPS Connectivity

The original command reference includes:

```bash
curl -I https://changelogs.ubuntu.com/meta-release-lts
```

For HTTP and HTTPS, `curl -I` requests response headers using the HEAD method.

This provides application-layer evidence beyond basic ICMP reachability.

When interpreting HTTPS connectivity, distinguish:

- Name resolution.
- TCP connection establishment.
- TLS negotiation.
- Certificate validation.
- HTTP response status.
- Expected application behavior.

Some applications handle HEAD requests differently from GET requests.

Receiving an HTTP response does not independently establish that the complete application is functioning correctly.

The example URL is retained from the original command reference.

No specific HTTP response status is claimed here.

### Layered Connectivity Troubleshooting

```mermaid
flowchart TD
    A["Reported Connectivity Failure"]
    B["Inspect Interface and Addressing"]
    C["Inspect Routing"]
    D["Test Relevant IP Reachability"]
    E["Test Name Resolution"]
    F["Test Required Application Protocol"]
    G["Verify Original Functionality"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
```

The diagram represents a conceptual diagnostic approach rather than a mandatory sequence for every network incident.

### Related Documentation

- [Network Configuration](../01-server-deployment/network-configuration.md)
- [Guided Troubleshooting Practice](../04-troubleshooting/guided-practice/)

---

## 5. Netplan & Persistent Network Configuration

### Command Reference

| Command | Purpose |
|---|---|
| `sudo netplan generate` | Generate backend configuration from Netplan settings |
| `sudo netplan apply` | Apply configured network settings |

### Configuration Workflow

```bash
sudo netplan generate
sudo netplan apply
```

### Diagnostic Interpretation

`netplan generate` processes available Netplan configuration and generates files for the applicable networking backend.

It can identify certain syntax and configuration errors.

Because backend configuration files are generated, it should not be classified as a completely read-only inspection operation.

Successful generation does not establish that the resulting configuration will provide the required connectivity.

`netplan apply` applies the configured network settings and may interrupt existing network connections.

Applying configuration is distinct from creating or correcting persistent YAML configuration.

### Supplementary Recovery Safeguard

```bash
sudo netplan try
```

This command can temporarily apply configuration and request confirmation, with an attempted rollback if confirmation is not received.

Rollback behavior has limitations and should not replace an appropriate recovery console.

This is a supplementary administrative safeguard rather than a documented action in INC-001.

### Post-Change Verification

```bash
ip link show enp0s3
ip addr
ip route
ping -c 4 10.0.2.2
ping -c 4 8.8.8.8
resolvectl status
```

Additional verification should match the original connectivity requirement.

Persistent configuration should be distinguished from temporary runtime changes made using the `ip` command.

Reboot persistence requires appropriate verification.

### Operational Consideration

Maintain an appropriate recovery path before changing network settings on a remotely administered server.

### Related Documentation

- [Network Configuration](../01-server-deployment/network-configuration.md)
- [Virtual Machine Deployment](../01-server-deployment/virtual-machine-deployment.md)

---

## 6. Process Inspection & Performance

### Command Reference

| Command | Purpose |
|---|---|
| `ps aux` | Display a process snapshot |
| `ps aux \| head` | Display the beginning of the process listing |
| `ps aux \| grep <name>` | Filter process-listing text |
| `ps aux --sort=-%cpu \| head` | Display processes sorted by CPU utilization |
| `ps aux --sort=-%mem \| head` | Display processes sorted by memory utilization |
| `pgrep <process>` | Locate matching process identifiers |
| `pgrep -a <process>` | Display matching PIDs and command lines |

### General Process Inspection

```bash
ps aux
ps aux | head
ps aux | grep ssh
```

`ps` provides a snapshot of processes visible to the current execution context.

Process visibility can depend on permissions, namespaces, and system configuration.

Filtering with `grep` may match unrelated text, including the filtering process itself.

### Resource-Intensive Process Inspection

```bash
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head
top
```

The CPU percentage reported by `ps` generally represents CPU usage over the process's lifetime rather than an instantaneous measurement.

The memory percentage represents resident memory relative to physical memory.

Resident memory can include shared pages, so individual process percentages should not automatically be interpreted as unique memory consumption.

High resource utilization does not independently establish abnormal behavior.

Expected workload requirements must also be considered.

### Process Identification

```bash
pgrep sshd
pgrep -a sshd
pgrep -a cron
```

`pgrep` normally matches process names using regular expressions.

The `-a` option displays matching PIDs and full command lines.

It does not change the matching operation to full-command-line matching.

### Supplementary Exact-Name Matching

```bash
pgrep -a -x sshd
pgrep -a -x cron
```

The `-x` option requires the matching pattern to match the entire applicable process name.

It does not independently enable full-command-line matching or disable regular-expression interpretation.

### Independent Incident Application

Process inspection supported service availability investigations in INC-003, INC-004, and INC-006.

Process presence alone does not establish that the associated service is accepting connections or successfully performing its workload.

### Related Documentation

- [Process & Service Management](../02-system-administration/process-and-service-management.md)
- [System Baseline](../01-server-deployment/system-baseline.md)

---

## 7. Shell Job Control

### Command Reference

| Command or Control | Purpose |
|---|---|
| `jobs` | Inspect jobs associated with the current shell |
| `jobs -l` | Display shell jobs with process identifiers |
| `bg %<job>` | Resume a stopped job in the background |
| `fg %<job>` | Move a job into the foreground |
| `<command> &` | Start an asynchronous background command |
| `Ctrl+C` | Normally send SIGINT to the foreground process group |
| `Ctrl+Z` | Normally send SIGTSTP to the foreground process group |

### Job Inspection

```bash
jobs
jobs -l
```

Shell job identifiers are distinct from Linux process identifiers.

Job-control operations normally apply to jobs managed by the current shell when job control is available and enabled.

### Background Execution

```bash
sleep 1000 &
jobs -l
```

The trailing `&` starts the command asynchronously.

Background execution does not independently guarantee that a process will survive shell termination or logout.

### Foreground and Background Transitions

```bash
bg %1
fg %1
```

The job identifier must correspond to an existing job in the current shell.

### Keyboard Controls

| Control | Typical Signal |
|---|---|
| `Ctrl+C` | SIGINT |
| `Ctrl+Z` | SIGTSTP |

These controls normally target the foreground process group through terminal job-control behavior.

SIGINT does not guarantee process termination.

SIGTSTP may be handled, blocked, or ignored by the target process.

### Conceptual Job-Control Workflow

```mermaid
flowchart TD
    A["Foreground Job"]
    B["Stopped Job"]
    C["Running Background Job"]
    D["Interrupt Signal Delivered"]

    A -->|"Ctrl+Z"| B
    B -->|"bg"| C
    B -->|"fg"| A
    C -->|"fg"| A
    A -->|"Ctrl+C"| D
```

The diagram represents typical interactive shell behavior when the relevant signals produce their expected effects.

### Related Documentation

- [Process & Service Management](../02-system-administration/process-and-service-management.md)

---

## 8. Process Termination

### Command Reference

| Command | Signal | Purpose |
|---|---|---|
| `kill <PID>` | SIGTERM | Request process termination |
| `kill -9 <PID>` | SIGKILL | Force process termination |

### Normal Termination

```bash
kill <PID>
```

The default signal is SIGTERM.

A process may handle the signal and perform cleanup before exiting.

Successful signal delivery does not independently establish that the process has terminated.

### Forceful Termination

```bash
kill -9 <PID>
```

SIGKILL cannot be caught, blocked, or ignored by the target process.

The process cannot perform its ordinary signal-handling cleanup in response to SIGKILL.

Termination may still be delayed when a task is blocked in certain uninterruptible kernel operations.

### Operational Considerations

Before terminating a process:

- Verify its PID and identity immediately before the operation.
- Account for possible PID reuse.
- Determine the process's purpose.
- Evaluate dependent services.
- Establish authorization.
- Prefer appropriate graceful termination when possible.
- Consider normal service-management operations.
- Verify the resulting process and service state.

For a systemd-managed service, an appropriate `systemctl stop` operation may be preferable to directly terminating an individual process.

### Verification

```bash
ps aux
pgrep -a <process>
```

Process absence should be interpreted together with the originally affected functionality.

A service manager may restart a terminated process depending on its configuration.

### Related Documentation

- [Process & Service Management](../02-system-administration/process-and-service-management.md)
- [Guided Troubleshooting Practice](../04-troubleshooting/guided-practice/)

---

## 9. systemd Service Management

### Command Reference

| Command | Purpose |
|---|---|
| `systemctl status <service>` | Inspect detailed unit state |
| `systemctl is-active <service>` | Inspect current active state |
| `systemctl is-enabled <service>` | Inspect unit-file enablement state |
| `sudo systemctl start <service>` | Request current activation |
| `sudo systemctl stop <service>` | Request current deactivation |
| `sudo systemctl restart <service>` | Request a service restart |
| `sudo systemctl enable <service>` | Configure applicable enablement relationships |

### Service Inspection

```bash
systemctl status ssh
systemctl is-active ssh
systemctl is-enabled ssh
```

`systemctl status` can provide:

- Current unit state.
- Relevant service process information.
- Main PID where applicable.
- Recent associated journal entries.
- Unit configuration information.

Some active systemd units do not require a continuously running process.

The expected process state depends on the unit type and configuration.

### Service Recovery

```bash
sudo systemctl start <service>
```

Starting a service requests current activation.

Successful activation does not independently establish sustained service operation or successful application functionality.

### Service Interruption

```bash
sudo systemctl stop <service>
```

Stopping a service can interrupt dependent workloads and remote administration.

### Service Restart

```bash
sudo systemctl restart <service>
```

A restart can interrupt existing connections or application workloads.

Configuration should be validated where appropriate before restarting a required service.

### Startup Configuration

```bash
sudo systemctl enable <service>
```

Enablement establishes applicable unit activation relationships.

It does not necessarily start the service immediately or guarantee successful activation during a future boot.

### Runtime State vs. Enablement

| Runtime State | Enablement | Interpretation |
|---|---|---|
| Active | Enabled | Currently active with enabled activation relationships |
| Active | Disabled | Currently active despite disabled unit-file enablement |
| Inactive | Enabled | Currently inactive despite enabled activation relationships |
| Inactive | Disabled | Currently inactive and disabled |

These are common combinations rather than every possible systemd state.

Runtime states can include:

- Active.
- Inactive.
- Activating.
- Deactivating.
- Failed.

Unit-file enablement states can include:

- Enabled.
- Disabled.
- Static.
- Masked.
- Indirect.

A disabled unit may still be activated through other applicable mechanisms.

### Socket Activation

A systemd socket unit may maintain a listening socket and trigger activation of its associated service.

For OpenSSH, service state, socket state, listening sockets, and actual remote connectivity may therefore require separate investigation.

Stopping `ssh.service` alone does not necessarily establish that the SSH listener is unavailable.

### Independent Incident Application

| Ticket | Documented Service Condition |
|---|---|
| INC-003 | Cron inactive and disabled |
| INC-004 | SSH service and socket inactive |
| INC-005 | Cron inactive and disabled |
| INC-006 | Cron inactive; enablement checked after recovery |

INC-006 documented starting cron and subsequently verifying its enabled state.

An additional cron enablement change was not documented in that ticket.

### Related Documentation

- [Process & Service Management](../02-system-administration/process-and-service-management.md)
- [Scheduled Task Administration](../02-system-administration/scheduled-task-administration.md)
- [SSH Configuration & Troubleshooting](../03-remote-administration/ssh-configuration-and-troubleshooting.md)

---

## 10. Journal & System Logging

### Command Reference

| Command | Purpose |
|---|---|
| `journalctl -u <service>` | Inspect unit-associated journal entries |
| `journalctl -u <service> -n <number>` | Inspect recent unit-associated entries |
| `journalctl -u <service> --since "<time>"` | Filter unit entries by time |
| `journalctl -p err -n <number>` | Inspect recent error-or-higher-priority entries |
| `journalctl -b -p err` | Inspect current-boot errors |
| `journalctl -b -1 -p err` | Inspect preceding-boot errors |

### Service-Specific Investigation

```bash
journalctl -u ssh
journalctl -u ssh -n 10
journalctl -u ssh --since "30 minutes ago"
```

These commands support investigation of service startup, shutdown, failures, and associated historical events.

The `-n` option limits the number of displayed matching entries.

Unit-associated journal entries do not necessarily include every application event or external application log.

Available output depends on journal retention, logging configuration, and access permissions.

### Severity Filtering

```bash
journalctl -p err -n 20
```

The `err` priority filter includes error-priority messages and higher-severity priorities.

| Numeric Priority | Severity |
|---:|---|
| 0 | Emergency |
| 1 | Alert |
| 2 | Critical |
| 3 | Error |
| 4 | Warning |
| 5 | Notice |
| 6 | Informational |
| 7 | Debug |

The `-p err` filter includes priorities 0 through 3.

### Boot-Specific Investigation

```bash
journalctl -b -p err
journalctl -b -1 -p err
```

The first command inspects relevant entries from the current boot.

The second command inspects the preceding available boot.

Previous-boot entries may be unavailable because of volatile journal storage or retention limits.

### Diagnostic Interpretation

Historical errors should be correlated with the reported incident time, affected service, current system state, configuration, and observed application behavior.

A historical error is not automatically the cause of a current incident.

A clean service shutdown does not independently identify who initiated the shutdown or why it occurred.

### Independent Incident Application

| Ticket | Documented Journal Finding |
|---|---|
| INC-003 | Clean cron deactivation |
| INC-004 | Clean SSH termination/deactivation |
| INC-006 | Previous cron activity followed by service stoppage |

Specific executed journal commands and corresponding output were not retained in the INC-005 incident report.

### Related Documentation

- [Logging & Log Analysis](../02-system-administration/logging-and-log-analysis.md)
- [Guided Troubleshooting Practice](../04-troubleshooting/guided-practice/)

---

## 11. SSH & TCP Connection Troubleshooting

### Command Reference

| Command | Purpose |
|---|---|
| `ssh -p <port> <user>@<host>` | Connect using a specified SSH port |
| `ssh -v -p <port> <user>@<host>` | Connect with verbose diagnostic output |
| `sudo ss -tlnp` | Inspect listening TCP sockets and associated processes |
| `ss -tn` | Inspect non-listening TCP sockets numerically |
| `Test-NetConnection <host> -Port <port>` | Test TCP connectivity from Windows |
| `whoami` | Identify the effective user |
| `who` | Inspect recorded login sessions |
| `echo $SSH_CONNECTION` | Inspect SSH connection endpoint information |
| `echo $SSH_CLIENT` | Inspect SSH client endpoint information |

### Lab SSH Connectivity

```mermaid
flowchart TD
    A["Windows SSH Client"]
    B["127.0.0.1:2222"]
    C["VirtualBox NAT Forwarding"]
    D["Ubuntu Server TCP/22"]

    A --> B
    B --> C
    C --> D
```

The host forwarding endpoint and guest SSH listener represent separate components of the connection path.

### Windows TCP Connectivity Test

Run from Windows PowerShell:

```powershell
Test-NetConnection 127.0.0.1 -Port 2222
```

A result of `TcpTestSucceeded : True` establishes successful TCP connectivity to the tested endpoint at the time of testing.

It does not independently establish successful SSH negotiation, host-key verification, authentication, or remote shell access.

### SSH Connection

Run from Windows PowerShell:

```powershell
ssh -p 2222 labadmin@127.0.0.1
```

Verbose connection diagnostics:

```powershell
ssh -v -p 2222 labadmin@127.0.0.1
```

Verbose output can help distinguish:

- Connection establishment.
- SSH protocol negotiation.
- Host-key verification.
- Authentication.
- Session establishment.

Verbose output should be reviewed before external publication.

### Linux Listener Inspection

```bash
sudo ss -tlnp
sudo ss -tlnp | grep :22
```

| Option | Purpose |
|---|---|
| `-t` | Select TCP sockets |
| `-l` | Select listening sockets |
| `-n` | Display numeric endpoint information |
| `-p` | Display associated process information where available |

The original text-based filter may match values other than the exact local TCP/22 port.

A supplementary exact-port filter is:

```bash
sudo ss -ltnp 'sport = :22'
```

A listening socket does not independently establish successful SSH negotiation or authentication.

### SSH Configuration Validation

The INC-004 incident report includes:

```bash
sudo sshd -t
```

This command checks SSH daemon configuration validity and the sanity of applicable host keys.

Successful validation does not independently establish listener availability or successful remote authentication.

### TCP Session Inspection

```bash
ss -tn
```

This command displays non-listening TCP sockets using numeric endpoint information.

The output can include different TCP connection states.

It should not be interpreted as a list containing only established application sessions.

### Remote Session Verification

```bash
whoami
who
echo $SSH_CONNECTION
echo $SSH_CLIENT
```

`whoami` reports the effective username.

`who` displays available recorded login-session information.

Its results depend on login-session accounting and are not a comprehensive inventory of every network connection.

### SSH Environment Variables

`SSH_CONNECTION` normally contains:

1. Client IP address.
2. Client source port.
3. Server IP address.
4. Server destination port.

`SSH_CLIENT` normally contains:

1. Client IP address.
2. Client source port.
3. Server destination port.

These variables describe the SSH session context in which they were established.

Endpoint values may reflect NAT or proxy-translated addresses rather than the original physical client address.

The variables may be absent outside an SSH session.

### Independent Incident Application

INC-004 documented inactive SSH service and socket units, an unavailable expected SSH process, and an unavailable expected TCP/22 listener.

The corrective actions restored the affected units.

Functional verification included an actual remote SSH login from Windows using `labadmin`.

### Related Documentation

- [SSH Configuration & Troubleshooting](../03-remote-administration/ssh-configuration-and-troubleshooting.md)
- [INC-004 — Multi-Fault SSH & Shared File Incident](../04-troubleshooting/completed-incidents/INC-004-ssh-and-shared-file-failure.md)

---

## 12. Users & Groups

### Command Reference

| Command | Purpose |
|---|---|
| `id` | Inspect current identity and group credentials |
| `id <user>` | Inspect specified account identity and groups |
| `getent passwd <user>` | Query configured user account information |
| `getent group <group>` | Query configured group information |
| `sudo groupadd <group>` | Create a group |
| `sudo adduser <user>` | Provision a user account |
| `sudo usermod -aG <group> <user>` | Append supplementary group membership |
| `su - <user>` | Establish another user's login-style environment |

### Identity Inspection

```bash
id
id junior1
getent passwd labadmin
getent group linuxsupport
```

`id` without a username reports credentials associated with the current execution context.

Specifying a username queries identity and group information for that account.

Configured group membership and active process credentials may differ after an account change.

### Group Information

```bash
getent group linuxsupport
```

This command queries group information through configured name-service mechanisms.

The explicit member list may not include every user whose primary GID corresponds to that group.

### User and Group Administration

```bash
sudo groupadd linuxsupport
sudo adduser junior1
sudo usermod -aG linuxsupport junior1
```

These are administrative command examples.

They should not be executed as an unconditional sequence on a system where the account or group already exists.

On Ubuntu, `adduser` normally provides a higher-level account provisioning interface.

### Supplementary Group Options

| Option | Purpose |
|---|---|
| `-a` | Append supplementary membership |
| `-G` | Specify supplementary groups |

Using `-G` without `-a` can replace existing supplementary group memberships.

Existing login sessions and processes may retain their previous group credentials until an appropriate new execution context is established.

### Affected-User Testing

```bash
su - junior1
id
whoami
```

Authentication and authorization requirements depend on the invoking identity and applicable configuration.

A new login-style session can establish updated group credentials.

Successful administrative access does not independently establish access under the affected user's identity.

### Lab Group Distinction

| Group | Documented Context |
|---|---|
| `linuxsupport` | Foundational shared-directory administration |
| `support` | Guided access-control exercises and independent shared-file tickets |

These groups should not be treated as interchangeable.

### Independent Incident Application

INC-002 and INC-004 documented existing membership in the required `support` group.

The necessary repairs involved file permission changes rather than adding missing group membership.

### Related Documentation

- [Users, Groups & Permissions](../02-system-administration/users-groups-and-permissions.md)
- [INC-002 — Shared File Permission Failure](../04-troubleshooting/completed-incidents/INC-002-shared-file-permission-failure.md)

---

## 13. Ownership & Permissions

### Command Reference

| Command | Purpose |
|---|---|
| `ls -ld <directory>` | Inspect directory metadata |
| `ls -l <file/path>` | Inspect file or directory contents metadata |
| `sudo chown :<group> <path>` | Change the owning group without specifying a new owner |
| `sudo chmod g+w <path>` | Add group write permission |
| `sudo chmod g+s <directory>` | Set the directory setgid bit |
| `sudo chmod 600 <file>` | Set ordinary permissions to owner read/write only |

### Ownership and Permission Inspection

```bash
ls -ld /srv/linuxsupport
ls -l /srv/linuxsupport
```

The `-d` option displays the directory itself rather than listing its contents.

Without `-d`, `ls -l` normally lists the contents of a directory supplied as an argument.

Ownership and ordinary permission bits provide important access-control evidence.

Effective access may also depend on:

- Parent-directory traversal permissions.
- Active user and group credentials.
- Access control lists.
- Filesystem restrictions.
- Security policies.
- Applicable privileges.

### Permission Classes

Under the ordinary Linux discretionary access-control model, the applicable owner, group, or other permission class is selected according to the process's credentials and file ownership.

The ordinary permission classes are not simply combined.

ACLs and applicable privileges can introduce additional access-control considerations.

### File vs. Directory Permissions

| Permission | Regular File | Directory |
|---|---|---|
| Read | Read file contents | List entry names |
| Write | Modify file contents | Modify directory entries |
| Execute | Attempt execution | Traverse or search the directory |

Creating or removing directory entries normally requires both write and execute permission on the containing directory.

Additional restrictions, including the sticky bit and ACLs, may affect the permitted operation.

### Group Ownership

```bash
sudo chown :linuxsupport /srv/linuxsupport
```

The command changes the owning group without explicitly changing the user owner.

The target and any symbolic-link behavior should be verified before privileged ownership changes.

Changing ownership can affect applicable special permission bits or other security metadata.

### Group Write Permission

```bash
sudo chmod g+w /srv/linuxsupport
```

The command adds group write permission.

It does not independently establish that every group member can perform the required operation.

### Directory setgid

```bash
sudo chmod g+s /srv/linuxsupport
```

On Linux filesystems supporting the applicable behavior, directory setgid causes newly created files and subdirectories to inherit the directory's owning group.

New subdirectories normally inherit the setgid bit as well.

Setgid does not independently grant group write permission.

Resulting permissions may also depend on creation modes, umask, and applicable default ACLs.

### Restricted File Permissions

The original command reference includes:

```bash
sudo chmod 600 /etc/netplan/01-netcfg.yaml
```

This example sets ordinary permissions to:

```text
-rw-------
```

The filename is retained from the original command reference.

It is not presented as independent confirmation that this exact filename was used during the original network recovery procedure.

The actual configuration path should be verified before applying a permission change.

Ordinary permission bits do not describe every applicable access-control mechanism.

### Permission Values

| Value | Permission |
|---:|---|
| 4 | Read |
| 2 | Write |
| 1 | Execute |
| 0 | No ordinary permission |

### Common File Modes

| Mode | Ordinary Permission Representation |
|---|---|
| `0600` | `-rw-------` |
| `0640` | `-rw-r-----` |
| `0644` | `-rw-r--r--` |
| `0660` | `-rw-rw----` |
| `0664` | `-rw-rw-r--` |

The appropriate mode depends on the intended access policy.

A more permissive mode is not automatically an appropriate corrective action.

### Independent Incident Application

| Ticket | Permission or Ownership Fault |
|---|---|
| INC-002 | Missing group write permission |
| INC-004 | Missing group read and write permissions |
| INC-005 | Incorrect log-file ownership |
| INC-006 | Incorrect directory ownership |

The exact corrective commands and retained verification results are provided in the independent ticket mapping section.

### Related Documentation

- [Users, Groups & Permissions](../02-system-administration/users-groups-and-permissions.md)
- [Completed Independent Incidents](../04-troubleshooting/completed-incidents/)

---

## 14. Package Management

### Command Reference

| Command | Purpose |
|---|---|
| `sudo apt update` | Refresh package metadata |
| `sudo apt upgrade -y` | Upgrade eligible packages with automatic confirmation |
| `dpkg -l <package>` | Inspect local package status |
| `apt search <package>` | Search available package information |
| `apt show <package>` | Inspect package metadata |
| `sudo apt install <package>` | Install software and required dependencies |
| `sudo apt remove <package>` | Remove installed software |
| `sudo apt purge <package>` | Remove software and applicable managed configuration |
| `sudo apt autoremove --dry-run` | Preview automatically removable dependencies |

### Package Metadata and Status

```bash
sudo apt update
dpkg -l tree
apt search tree
apt show tree
```

`apt update` refreshes package metadata from configured repositories.

It does not itself install package upgrades or security updates.

Repository warnings and errors should be reviewed rather than assuming every configured repository was successfully contacted.

`dpkg -l` reports package database status.

The presence of a package entry does not necessarily establish that the package is installed and configured.

### Common Package Status Indicators

| Indicator | Typical Meaning |
|---|---|
| `ii` | Desired state installed; current state installed |
| `rc` | Desired state removed; residual configuration files remain |

Additional package states may appear depending on installation history and current package conditions.

### Targeted Package Search

The foundational package-management exercise included the following more precise search:

```bash
apt search '^tree$'
```

The anchored expression restricts the regular-expression match to the exact text `tree`.

APT search behavior may also consider searchable package metadata.

### Package Installation

```bash
sudo apt install tree
dpkg -l tree
tree --version
```

The `tree` example corresponds to the foundational package-management exercise.

Package installation status and executable functionality provide different forms of verification.

### Package Removal

```bash
sudo apt remove tree
```

Ordinary package removal may retain package-managed configuration files.

A purge operation removes additional applicable managed configuration:

```bash
sudo apt purge <package>
```

Purging a package does not guarantee removal of every user-created file, application data directory, or external configuration.

The purge command is retained as a reference operation rather than a claim that it was performed during the tree exercise.

### Dependency Cleanup Preview

```bash
sudo apt autoremove --dry-run
```

This command previews automatically installed packages that APT considers no longer required.

The dry-run operation does not perform the proposed removals.

Results may change if package state or available metadata changes before the actual operation.

### Package Upgrades

The original reference includes:

```bash
sudo apt upgrade -y
```

The `-y` option automatically answers yes to applicable confirmation prompts.

A supplementary interactive review approach is:

```bash
sudo apt upgrade
```

Package upgrades can modify multiple installed packages and affect running services.

Automatic confirmation should not replace appropriate change review.

Neither form guarantees that every available update will be installed.

### Conceptual Package Lifecycle

```mermaid
flowchart TD
    A["Refresh Package Metadata"]
    B["Search and Inspect Package"]
    C["Review Proposed Installation"]
    D["Install Package"]
    E["Verify Package and Functionality"]
    F["Remove or Purge When Authorized"]
    G["Preview Dependency Cleanup"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
```

The diagram represents a conceptual package-management lifecycle.

Removal, purge, and dependency cleanup are separate operations performed only when required.

### Related Documentation

- [Package & File Management](../02-system-administration/package-and-file-management.md)

---

## 15. Filesystem Navigation & Creation

### Command Reference

| Command | Purpose |
|---|---|
| `pwd` | Display the current working directory |
| `cd <path>` | Change the working directory |
| `mkdir <directory>` | Create a directory |
| `mkdir -p <path>` | Create required directory paths |
| `touch <file>` | Create a file or update timestamps |
| `ls -R` | Recursively list directory contents |

### Navigation and Directory Creation

```bash
mkdir -p ~/support-lab/logs
cd ~/support-lab
pwd
```

The `-p` option creates missing parent directories as required.

It avoids an error when an applicable directory already exists.

An existing non-directory path component, insufficient permissions, or filesystem restrictions can still cause the operation to fail.

### File Creation

```bash
touch server.conf
touch notes.txt
touch logs/application.log
```

`touch` creates an empty file when the path does not exist and creation is permitted.

When the file already exists, it normally updates timestamps instead.

Successful `touch` execution against an existing file is therefore not necessarily evidence that a new filesystem object can be allocated.

A failed creation attempt may involve:

- Insufficient permissions.
- Parent-directory traversal restrictions.
- Read-only storage.
- Filesystem quotas.
- Data-block exhaustion.
- Inode exhaustion.

The actual error and supporting diagnostics determine the relevant failure domain.

### Directory Inspection

```bash
ls -R
```

The command recursively lists directory contents.

Hidden entries are normally excluded without an applicable option.

Recursive listing may produce substantial output on large directory trees.

### Independent Incident Application

INC-006 documented:

```bash
touch /mnt/ticket006/test.txt
```

The reported error was:

```text
No space left on device
```

Subsequent inspection identified inode exhaustion despite available data-block capacity.

The incident report does not retain a separate successful post-cleanup execution of this exact test command.

### Related Documentation

- [Package & File Management](../02-system-administration/package-and-file-management.md)
- [INC-006 — Scheduled Application Logging Failure](../04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md)

---

## 16. File Contents, Searching & Log Investigation

### Command Reference

| Command | Purpose |
|---|---|
| `cat <file>` | Display file contents |
| `less <file>` | Interactively inspect a file |
| `head` | Display the beginning of input |
| `head -n <number>` | Display a specified number of initial lines |
| `tail -n <number> <file>` | Display a specified number of final lines |
| `tail -f <file>` | Follow file growth |
| `grep <pattern> <file>` | Display matching lines |
| `grep -i <pattern> <file>` | Perform case-insensitive matching |
| `grep -n <pattern> <file>` | Display matching lines with line numbers |
| `grep -in <pattern> <file>` | Combine case-insensitive matching and line numbers |
| `find <path> -name "<pattern>"` | Locate filesystem entries by name |

### File Inspection

```bash
cat server.conf
less logs/application.log
head -n 5 logs/application.log
tail -n 5 logs/application.log
```

`cat` is useful for smaller files.

`less` provides interactive navigation and searching without printing the entire file at once.

`head` and `tail` display selected portions of input.

The final lines of a log file are not necessarily the chronologically newest events because records may arrive or be written out of order.

### Live Log Monitoring

```bash
tail -f logs/application.log
```

By default, `tail -f` follows the opened file descriptor and displays additional data.

Log rotation or replacement may require different follow behavior.

A supplementary alternative is:

```bash
tail -F logs/application.log
```

The `-F` option follows the filename and retries access when necessary.

Neither form guarantees comprehensive or lossless log collection.

### Log Filtering

```bash
grep "ERROR" logs/application.log
grep -i "error" logs/application.log
grep -n "ERROR" logs/application.log
grep -in "error" logs/application.log
```

The default `grep` matching mechanism uses basic regular expressions.

Text matching is distinct from structured log severity filtering.

Line numbers describe positions in the inspected file and are not permanent event identifiers.

### grep Exit Status

| Exit Status | Typical Meaning |
|---:|---|
| 0 | At least one matching line selected |
| 1 | No matching lines selected |
| 2 | An error occurred in ordinary GNU grep operation |

No matching lines does not automatically establish that an event never occurred.

The relevant log scope, retention, search pattern, and access permissions must also be considered.

### Filesystem Searching

```bash
find . -name "server.conf"
find . -name "*.txt"
```

Quoting the search pattern prevents premature wildcard expansion by the invoking shell.

The `-name` option matches filesystem entry names.

It does not restrict results to regular files unless an applicable type filter is added.

A supplementary regular-file search is:

```bash
find . -type f -name "*.txt"
```

Insufficient permissions or inaccessible directories can prevent a comprehensive search.

### Independent Incident Application

File-content inspection supported functional verification in INC-002, INC-003, INC-004, INC-005, and INC-006.

The presence of new file content does not independently establish which process or account generated it.

Attribution requires appropriate supporting evidence.

### Related Documentation

- [Logging & Log Analysis](../02-system-administration/logging-and-log-analysis.md)
- [Package & File Management](../02-system-administration/package-and-file-management.md)

---

## 17. Shell Output & Pipeline Operators

### Operator Reference

| Operator | Purpose |
|---|---|
| `\|` | Connect standard output to another command's standard input |
| `>` | Redirect standard output, normally replacing existing contents |
| `>>` | Redirect standard output in append mode |

### Pipelines

```bash
tail -n 4 logs/application.log | grep "ERROR"
```

The pipeline passes standard output from `tail` into `grep`.

Standard error is not automatically included in an ordinary pipeline.

In Bash, the default pipeline exit status normally reflects the final command.

The optional `pipefail` setting changes this behavior.

Consequently, a successful final command does not necessarily establish that every preceding command completed successfully.

### Output Replacement

```bash
command > file
```

This is explanatory syntax.

The shell normally opens or truncates the destination before executing the associated command.

An unsuccessful command can therefore leave a previously existing destination truncated.

Shell settings such as `noclobber` can prevent ordinary redirection from overwriting certain existing files.

Output replacement should only be used when overwriting is intentional.

### Output Appending

```bash
echo "ERROR Web service health check failed" >> logs/application.log
```

This example represents simulated application log generation from the foundational lab.

It is not evidence of an actual web service failure.

The append operator directs new output to the destination without ordinary truncation of existing contents.

It may create the destination if it does not already exist and creation is permitted.

Concurrent append operations do not independently guarantee complete, ordered, or non-interleaved application log records.

### Redirection and Privileges

Shell redirection is normally performed by the invoking shell before the associated command executes.

Running a command through `sudo` does not automatically elevate redirection performed by an unprivileged shell.

A supplementary example of authorized elevated appending is:

```bash
echo "verification entry" | sudo tee -a /path/to/file
```

The destination must be replaced with the actual authorized file path.

`tee` also writes the received data to standard output unless that output is redirected.

Elevated write success does not establish that an unprivileged application account can perform the same operation.

### Independent Incident Application

Shell append operations supported permission and workload verification in INC-002, INC-003, INC-004, and INC-005.

The exact scheduled command used in INC-006 is not retained in the incident report.

### Related Documentation

- [Logging & Log Analysis](../02-system-administration/logging-and-log-analysis.md)
- [Scheduled Task Administration](../02-system-administration/scheduled-task-administration.md)

---

## 18. File Copy, Move & Removal

### Command Reference

| Command | Purpose |
|---|---|
| `cp <source> <destination>` | Copy a file |
| `cp -r <source-directory> <destination-directory>` | Recursively copy a directory |
| `mv <source> <destination>` | Move or rename a filesystem entry |
| `rm <file>` | Remove a filesystem entry |
| `rm -i <file>` | Request confirmation before removal |
| `rmdir <directory>` | Remove an empty directory |
| `rm -r <directory>` | Recursively remove a directory tree |

### File Copy

```bash
cp server.conf server.conf.bak
```

The command creates a copy at the specified destination.

An existing destination may be overwritten.

An ordinary copy does not necessarily preserve every metadata attribute.

A local configuration copy is not equivalent to a verified, comprehensive, or resilient backup.

### File Rename and Move

```bash
mv server.conf.bak server.conf.backup
mkdir configs
mv server.conf.backup configs/
```

`mv` can rename or relocate filesystem entries.

Moving across filesystems may involve copying and removing the original rather than a single atomic rename operation.

Existing destinations and applicable permissions should be reviewed.

### Recursive Directory Copy

```bash
cp -r configs configs-backup
```

The command recursively copies the source directory.

The resulting directory layout depends on whether the destination already exists.

### File and Directory Removal

```bash
rm configs-backup/server.conf.backup
rmdir configs-backup
```

`rmdir` removes an empty directory.

It does not recursively remove directory contents.

Removing a filename does not necessarily immediately reclaim its underlying storage.

Other hard links or open file references may retain the underlying filesystem object.

### Interactive Removal

```bash
rm -i <file>
```

Interactive confirmation provides an additional opportunity to review a deletion.

It does not independently establish that the target is correct or that required backups exist.

### Recursive Removal

```bash
rm -r <directory>
```

Recursive removal can delete an entire directory hierarchy.

The complete target scope must be verified before execution.

### Independent Incident Application

INC-006 documented removal of identified disposable files:

```bash
sudo rm -f /mnt/ticket006/log-*
```

Important considerations:

- The wildcard is expanded by the invoking shell before `sudo` executes the command.
- Wildcard expansion depends on matching entries and shell behavior.
- The `-f` option suppresses ordinary confirmation prompts and ignores nonexistent operands.
- The operation is not recursive.
- The command does not guarantee that every removal operation will succeed.
- Storage reclamation may depend on remaining hard links and open file references.

The incident report records inode utilization decreasing from 100% to approximately 5% after the cleanup.

The command was specific to identified disposable files within the controlled incident.

It is not a general-purpose application log cleanup recommendation.

### Related Documentation

- [Package & File Management](../02-system-administration/package-and-file-management.md)
- [Storage & Filesystem Management](../02-system-administration/storage-and-filesystem-management.md)
- [INC-006 — Scheduled Application Logging Failure](../04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md)

---

## 19. Cron & Scheduled Tasks

### Command Reference

| Command | Purpose |
|---|---|
| `systemctl status cron` | Inspect scheduler state |
| `systemctl is-enabled cron` | Inspect scheduler enablement |
| `crontab -l` | List the invoking user's crontab |
| `crontab -e` | Edit the invoking user's crontab |
| `journalctl -u cron --since "<time>"` | Inspect time-filtered scheduler activity |

### Scheduler Inspection

```bash
systemctl status cron
systemctl is-active cron
systemctl is-enabled cron
pgrep -a cron
```

These commands provide information about scheduler state, enablement, and process availability.

An active scheduler does not establish that every configured task executes successfully.

### Scheduled Task Inspection

```bash
crontab -l
```

The command lists the crontab associated with the invoking user.

It does not automatically display every user crontab or system-wide scheduled task.

### Scheduled Task Administration

```bash
crontab -e
```

The command opens the invoking user's crontab for editing.

The foundational lab included the following scheduled entry:

```cron
* * * * * date >> /home/labadmin/support-lab/cron-test.log
```

The entry schedules the command once per minute according to the applicable cron scheduling behavior.

### Cron Schedule Fields

```text
* * * * * command
```

| Position | Field |
|---:|---|
| 1 | Minute |
| 2 | Hour |
| 3 | Day of month |
| 4 | Month |
| 5 | Day of week |

This format represents an ordinary user crontab entry.

System crontabs such as `/etc/crontab` include an additional username field.

### Scheduled Workload Dependencies

Successful scheduled execution may depend on:

- Scheduler availability.
- Correct schedule configuration.
- Execution identity.
- Environment variables.
- Working directory.
- Command availability and executable paths.
- Required file and directory permissions.
- Filesystem capacity and allocation resources.
- Application behavior.

Ordinary cron scheduling does not guarantee recovery of executions missed while the system or scheduler was unavailable.

### Scheduler Journal Inspection

```bash
journalctl -u cron --since "10 minutes ago"
```

Journal entries can help establish scheduler activity and attempted command execution.

A recorded command launch does not independently establish successful command completion or expected application output.

### Functional Verification

```bash
cat /home/labadmin/support-lab/cron-test.log
```

New timestamp entries observed at the expected schedule can provide evidence of scheduled execution.

A manual append verifies destination write capability under the execution context performing that append.

It does not independently establish automatic scheduled execution.

### Scheduled Workload Relationships

```mermaid
flowchart TD
    A["Cron Scheduler"]
    B["Eligible Scheduled Task"]
    C["Task Execution Context"]
    D["Required Command and Resources"]
    E["Destination Access and Allocation"]
    F["Expected Application Output"]
    G["Functional Verification"]

    A --> B
    B --> C
    C --> D
    D --> F
    C --> E
    E --> F
    F --> G
```

The diagram represents conceptual workload dependencies rather than an exact operating-system execution sequence.

Shell redirection may open the destination before the associated command executes.

### Independent Incident Comparison

| Ticket | Documented Faults |
|---|---|
| INC-003 | Inactive and disabled cron service |
| INC-005 | Inactive and disabled cron service; incorrect destination-file ownership |
| INC-006 | Incorrect directory ownership; inode exhaustion; inactive cron service |

### Verification Comparison

| Ticket | Documented Functional Verification |
|---|---|
| INC-003 | New scheduled timestamp entries |
| INC-005 | Successful manual destination-file append |
| INC-006 | Newly generated application log entries and observed log growth |

The three incidents demonstrate different workload dependencies and verification results.

They should not be presented as identical troubleshooting exercises.

### Related Documentation

- [Scheduled Task Administration](../02-system-administration/scheduled-task-administration.md)
- [INC-003 — Scheduled Task Failure](../04-troubleshooting/completed-incidents/INC-003-scheduled-task-failure.md)
- [INC-005 — Scheduled Log Update Failure](../04-troubleshooting/completed-incidents/INC-005-scheduled-log-update-failure.md)
- [INC-006 — Scheduled Application Logging Failure](../04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md)

---

## 20. System Control

### Command Reference

| Command | Purpose |
|---|---|
| `sudo reboot` | Request a system reboot |
| `sudo shutdown -h now` | Request immediate system shutdown |
| `sudo poweroff` | Request system power-off |

### System Reboot

```bash
sudo reboot
```

A reboot may be required following certain kernel, system, virtualization, or configuration changes.

The command requests a reboot rather than independently establishing successful system startup.

Rebooting interrupts running workloads and remote sessions.

It should not replace investigation of an unidentified technical fault.

### System Shutdown

```bash
sudo shutdown -h now
```

On the lab's systemd-based Ubuntu environment, this normally requests an immediate orderly shutdown and power-off.

Exact behavior depends on the applicable implementation and options.

### System Power-Off

```bash
sudo poweroff
```

The command requests an orderly system power-off through the applicable system-management mechanism.

### Operational Considerations

Before rebooting or shutting down a server:

- Confirm authorization.
- Evaluate affected workloads.
- Notify relevant users where appropriate.
- Preserve required diagnostic evidence.
- Confirm important changes are saved.
- Establish an appropriate recovery path.
- Verify required functionality following startup when applicable.

### Related Documentation

- [Virtual Machine Deployment](../01-server-deployment/virtual-machine-deployment.md)
- [Virtualization Troubleshooting](../01-server-deployment/virtualization-troubleshooting.md)
- [System Baseline](../01-server-deployment/system-baseline.md)

---

## Troubleshooting Command Selection

The following reference identifies common diagnostic starting points.

| Reported Symptom | Initial Diagnostic Commands |
|---|---|
| Incorrect server identity | `hostnamectl`, `whoami` |
| Unexpected CPU availability | `nproc`, `lscpu` |
| Memory pressure | `free -h`, `top` |
| Elevated system load | `uptime`, `top`, `ps aux` |
| Storage capacity issue | `df -h`, `lsblk` |
| File creation reports insufficient space | `df -h`, `df -i` |
| Directory access denied | `id`, `ls -ld` |
| File access denied | `id`, `ls -l` |
| Network interface unavailable | `ip link` |
| Missing IP configuration | `ip addr` |
| External connectivity unavailable | `ip route`, `ping` |
| Hostname resolution failure | `resolvectl status`, `resolvectl query` |
| HTTP/HTTPS connectivity failure | `curl -I` |
| SSH connection failure | `ss`, `systemctl status`, `ssh -v` |
| Service unavailable | `systemctl status`, `pgrep`, `journalctl` |
| Service startup configuration issue | `systemctl is-enabled` |
| Scheduled task unavailable | `systemctl status cron`, `crontab -l` |
| Historical service failure | `journalctl -u` |
| Unknown historical system error | `journalctl -b -p err` |
| Missing software | `dpkg -l`, `apt search` |
| Unknown configuration file location | `find` |
| Live application log investigation | `tail -f`, `grep` |

The listed commands represent initial investigation techniques rather than guaranteed root-cause identification.

---

## Independent Ticket Command Mapping

The following six command mappings summarize the independently completed troubleshooting incidents.

Commands are separated into diagnostic, corrective, and verification stages.

These summaries preserve the documented findings and distinguish actual verification from supplementary recommendations.

They do not replace the complete incident reports.

---

### INC-001 — External Network Connectivity Failure

**Completion date:** August 31, 2026.

#### Reported Issue

Ubuntu-Server01 remained locally accessible but could not reach external network resources.

#### Diagnostic Commands

```bash
ip link show enp0s3
ip -4 addr show enp0s3
ip route
ping -c 4 10.0.2.2
ping -c 4 8.8.8.8
```

#### Documented Findings

- Network interface `enp0s3` reported state UP.
- IPv4 address `10.0.2.15/24` was present.
- Connected subnet route was present.
- Default route was missing.
- Gateway test reported 0% packet loss.
- External IP test returned `Network is unreachable`.

#### Corrective Command

```bash
sudo ip route add default via 10.0.2.2 dev enp0s3
```

#### Verification Commands

```bash
ip route
ping -c 4 10.0.2.2
ping -c 4 8.8.8.8
```

#### Documented Result

The default route was restored, the local gateway remained reachable, and external IP connectivity succeeded.

#### Verification Boundary

The corrective command restored runtime routing.

Persistent recovery across reboot or network reconfiguration was not independently verified.

A DNS failure or DNS repair was not documented.

#### Primary Diagnostic Principle

Valid local addressing and gateway connectivity do not establish remote network reachability.

[View INC-001](../04-troubleshooting/completed-incidents/INC-001-external-connectivity-failure.md)

---

### INC-002 — Shared File Permission Failure

**Completion date:** August 31, 2026.

#### Reported Issue

User `junior1` could access Ubuntu-Server01 but could not modify the team's shared file.

#### Affected Resource

```text
/tmp/shared-team.txt
```

#### Diagnostic Commands

```bash
su - junior1
echo "hello world" >> /tmp/shared-team.txt
id
ls -l /tmp/shared-team.txt
```

#### Documented Findings

- The append operation returned `Permission denied`.
- User `junior1` was already a member of `support`.
- File ownership was `root:support`.
- Initial ordinary file mode was `0640`.
- Group read permission was present.
- Group write permission was missing.

#### Corrective Command

Executed with appropriate administrative privileges:

```bash
sudo chmod g+w /tmp/shared-team.txt
```

#### Verification Commands

Inspect the resulting permissions:

```bash
ls -l /tmp/shared-team.txt
```

Repeat the original operation as `junior1`:

```bash
echo "hello world" >> /tmp/shared-team.txt
cat /tmp/shared-team.txt
```

#### Documented Result

| Attribute | Before | After |
|---|---|---|
| Owner | `root` | `root` |
| Group | `support` | `support` |
| Ordinary mode | `0640` | `0660` |
| Group write | Unavailable | Available |
| Affected-user modification | Failed | Successful |

The table summarizes documented findings rather than reproducing a raw terminal capture.

#### Verification Boundary

The repair restored group write permission for eligible members of the owning group.

It was not an individual permission assignment exclusively for `junior1`.

User creation, group creation, and ownership changes were not required by the documented repair.

#### Primary Diagnostic Principle

Existing group membership does not establish sufficient group permissions.

[View INC-002](../04-troubleshooting/completed-incidents/INC-002-shared-file-permission-failure.md)

---

### INC-003 — Scheduled Task Failure

**Completion date:** September 1, 2026.

#### Reported Issue

A scheduled task was no longer executing as expected.

#### Diagnostic Commands

```bash
systemctl is-active cron
systemctl status cron
pgrep -a cron
systemctl is-enabled cron
sudo journalctl -u cron -b
```

#### Documented Findings

- Cron was inactive.
- Cron was disabled.
- No matching cron process was present.
- Journal inspection identified clean service deactivation.

#### Corrective Commands

```bash
sudo systemctl start cron
sudo systemctl enable cron
```

#### Service Verification

```bash
systemctl is-active cron
systemctl is-enabled cron
pgrep -a cron
```

#### Scheduled Workload Verification

The incident report documents editing the user crontab:

```bash
crontab -e
```

Documented scheduled test entry:

```cron
* * * * * date >> /home/labadmin/support-lab/cron-test.log
```

Output inspection:

```bash
cat ~/support-lab/cron-test.log
```

#### Documented Result

Cron returned to an active state, was enabled for startup, and had a running process.

New timestamp entries were generated in the scheduled output file.

#### Verification Boundary

The documented scheduled test demonstrated automatic execution.

The incident does not independently establish successful execution of every scheduled workload or recovery of previously missed tasks.

An actual reboot verification was not documented.

#### Primary Diagnostic Principle

Runtime service availability, startup configuration, and successful scheduled workload execution require separate verification.

[View INC-003](../04-troubleshooting/completed-incidents/INC-003-scheduled-task-failure.md)

---

### INC-004 — Multi-Fault SSH & Shared File Incident

**Completion date:** September 1, 2026.

#### Reported Issue

The incident involved unavailable remote SSH access and an independent shared-file access failure affecting `junior1`.

#### Fault Domain 1 — SSH Availability

The documented investigation evaluated:

- SSH service state.
- SSH socket state.
- SSH daemon availability.
- TCP/22 listener availability.
- Service history.
- Remote connectivity.

The following commands are relevant to the documented SSH checks and verification:

```bash
systemctl is-active ssh
systemctl is-active ssh.socket
sudo ss -tlnp | grep ':22'
pgrep -a sshd
```

#### Documented SSH Findings

- SSH service was inactive.
- SSH socket was inactive.
- The expected SSH daemon process was unavailable.
- The expected TCP/22 listener was unavailable.
- Service history indicated clean termination or deactivation.

The documented service history does not establish who initiated the shutdown or why.

#### SSH Corrective Commands

```bash
sudo systemctl start ssh.socket
sudo systemctl start ssh
```

#### SSH Service Verification

```bash
systemctl is-active ssh
systemctl is-active ssh.socket
sudo ss -tlnp | grep ':22'
sudo sshd -t
pgrep -a sshd
systemctl is-enabled ssh
systemctl is-enabled ssh.socket
```

#### Remote Functional Verification

Run from Windows PowerShell:

```powershell
ssh -p 2222 labadmin@127.0.0.1
```

The incident report confirms successful remote SSH access using `labadmin`.

#### Fault Domain 2 — Shared File Permissions

Affected resource:

```text
/tmp/shared-team.txt
```

The documented investigation established:

- User `junior1` belonged to `support`.
- File ownership was `root:support`.
- Initial ordinary file mode was `0600`.
- Required group read and write permissions were missing.

#### File Permission Corrective Commands

```bash
sudo chmod g+r /tmp/shared-team.txt
sudo chmod g+w /tmp/shared-team.txt
```

The ordinary resulting mode implied by these commands is `0660`.

This is a derived permission representation rather than a separately retained final permission listing.

#### Affected-User Verification

Performed as `junior1`:

```bash
echo "hello world" >> /tmp/shared-team.txt
cat /tmp/shared-team.txt
```

#### Documented Result

- Remote SSH access was restored.
- Shared-file modification was restored.
- SSH configuration and listener checks supported service verification.
- The affected-user append operation succeeded.

#### Verification Boundary

The successful remote SSH login used `labadmin`.

The shared-file modification was verified using `junior1`.

These are separate verification contexts.

The incident does not independently establish a successful remote SSH login using `junior1`.

The SSH enablement states were checked, but an additional enablement change was not documented.

An actual reboot verification was not documented.

#### Primary Diagnostic Principle

Multiple symptoms may require independent fault isolation, targeted corrective actions, and separate functional verification.

[View INC-004](../04-troubleshooting/completed-incidents/INC-004-ssh-and-shared-file-failure.md)

---

### INC-005 — Scheduled Log Update Failure

**Completion date:** September 2, 2026.

#### Reported Issue

A scheduled task associated with `labadmin` was no longer updating its expected log file.

#### Affected Resource

```text
/home/labadmin/support-lab/cron-test.log
```

#### Fault Domain 1 — Scheduler Availability

Diagnostic commands:

```bash
systemctl is-active cron
systemctl is-enabled cron
```

Documented findings:

- Cron was inactive.
- Cron was disabled.

#### Scheduler Corrective Commands

```bash
sudo systemctl start cron
sudo systemctl enable cron
```

#### Scheduler Verification

```bash
systemctl is-active cron
systemctl is-enabled cron
```

#### Fault Domain 2 — Destination-File Ownership

Diagnostic command:

```bash
ls -l /home/labadmin/support-lab/cron-test.log
```

Documented findings:

- File ownership was `root:root`.
- Ordinary file mode was `0644`.
- The intended `labadmin` account lacked the required write permission under the documented ownership and permission configuration.

#### File Ownership Corrective Commands

```bash
sudo chown labadmin:labadmin /home/labadmin/support-lab/cron-test.log
sudo chmod 644 /home/labadmin/support-lab/cron-test.log
```

#### File Metadata Verification

```bash
ls -l /home/labadmin/support-lab/cron-test.log
```

#### Manual Write Verification

```bash
echo "verification entry" >> /home/labadmin/support-lab/cron-test.log
cat /home/labadmin/support-lab/cron-test.log
```

#### Final Service Verification

```bash
systemctl is-active cron
systemctl is-enabled cron
```

#### Documented Result

- Cron returned to an active state.
- Cron was enabled for startup.
- File ownership was corrected.
- Ordinary file permissions were set to `0644`.
- The manual append operation succeeded.

#### Verification Boundary

The manual append demonstrates successful file modification under the execution context performing that operation.

It does not independently establish automatic scheduled execution.

The incident report does not retain a separate observation of new automatically generated output after the repair.

Specific executed process-inspection and journal-inspection commands are not retained in the incident report.

An actual reboot verification was not documented.

#### Primary Diagnostic Principle

Scheduler recovery does not independently resolve destination-file authorization problems.

Manual write verification and automatic scheduled execution must be distinguished.

[View INC-005](../04-troubleshooting/completed-incidents/INC-005-scheduled-log-update-failure.md)

---

### INC-006 — Scheduled Application Logging Failure

**Completion date:** September 2, 2026.

#### Reported Issue

A scheduled application process stopped writing new log data to its expected destination.

Attempts to create new files returned `No space left on device`.

#### Affected Resource

```text
/mnt/ticket006
```

#### Fault Domain 1 — Directory Ownership

Diagnostic command:

```bash
ls -ld /mnt/ticket006
```

The incident report identified incorrect root ownership as a contributing access problem affecting the expected `labadmin` access.

Root ownership alone does not universally establish an access failure; effective permissions and execution context must also be considered.

#### Directory Ownership Correction

```bash
sudo chown labadmin /mnt/ticket006
```

This command changes the directory owner without explicitly changing its owning group.

It is not a recursive ownership change.

The incident report confirms that directory ownership was corrected and verified.

The exact original and resulting directory permission modes are not retained.

#### Fault Domain 2 — Filesystem Inode Exhaustion

Diagnostic commands:

```bash
touch /mnt/ticket006/test.txt
df -h /mnt/ticket006
df -i /mnt/ticket006
```

Reported file creation error:

```text
No space left on device
```

#### Documented Filesystem Findings

| Attribute | Reported Result |
|---|---|
| Filesystem capacity | Approximately 16 MB |
| Data-block usage | Approximately 24 KB |
| Available capacity | Approximately 15 MB |
| Data-block utilization | Approximately 1% |
| Free inodes | 0 |
| Inode utilization | 100% |

The capacity figures summarize the approximate values recorded in the incident report.

They are not presented as a raw terminal capture.

#### Inode Exhaustion Interpretation

The filesystem retained available data-block capacity but had no free inodes.

This prevented allocation of additional filesystem objects requiring new inodes.

Appending data to an existing file does not normally require allocating another inode, although other storage and access requirements still apply.

#### Inode Recovery Command

```bash
sudo rm -f /mnt/ticket006/log-*
```

The command removed identified disposable excessive files in the controlled lab incident.

It should not be interpreted as a general log-deletion recommendation.

#### Inode Verification

```bash
df -i /mnt/ticket006
```

Documented inode utilization decreased from 100% to approximately 5%.

Free inode availability was restored.

#### Fault Domain 3 — Scheduler Availability

Scheduled output remained unavailable after the earlier corrective stages.

Diagnostic commands:

```bash
crontab -l
systemctl is-active cron
systemctl status cron
pgrep -a cron
journalctl -u cron -b
```

Documented findings:

- Cron was inactive.
- No matching cron process was present.
- Journal history showed previous cron activity followed by a service stop.

The exact scheduled command, schedule, and invoking crontab account are not retained in the incident report.

#### Scheduler Recovery Command

```bash
sudo systemctl start cron
```

The documented operation was `start`, not `restart`.

#### Scheduler Verification

```bash
systemctl is-active cron
pgrep -a cron
```

Cron returned to an active state and a matching process was present.

#### Final Functional Verification

```bash
ls -l /mnt/ticket006
cat /mnt/ticket006/application.log
systemctl is-enabled cron
```

#### Documented Result

- Directory access was restored.
- Free inode availability was restored.
- Cron returned to an active state.
- A matching cron process was present.
- `application.log` was present and observed increasing in size.
- New application log entries were present.
- Cron was confirmed enabled for startup.

#### Verification Boundary

The incident report does not retain a separate successful post-cleanup execution of the original `touch` command.

Restored inode availability and subsequent application output provide supporting recovery evidence, but a separately captured successful creation test should not be claimed.

The incident report attributes restored scheduled output to the recovery process.

Independent process-level attribution of each log entry is not retained.

An additional `systemctl enable cron` command was not documented.

An actual reboot verification was not documented.

#### Primary Diagnostic Principle

Directory access, filesystem allocation, and scheduler availability represent distinct workload dependencies.

Resolving one contributing fault does not establish that the complete application workflow has recovered.

[View INC-006](../04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md)

---

## Independent Ticket Summary

| Ticket | Primary Fault Domain | Functional Verification |
|---|---|---|
| INC-001 | Missing default route | Gateway and external IP connectivity |
| INC-002 | Missing group write permission | Shared-file modification as `junior1` |
| INC-003 | Inactive and disabled cron | New scheduled timestamp entries |
| INC-004 | SSH availability and file permissions | Remote login and affected-user file modification |
| INC-005 | Cron availability and file ownership | Successful manual append |
| INC-006 | Directory ownership, inodes, and cron | New application log entries and log growth |

All six tickets were independently completed within the controlled Ubuntu Server homelab.

The verification scope differs between incidents and should be interpreted according to the corresponding report.

---

## Diagnostic Commands vs. Corrective Operations

### Diagnostic Operations

Examples include:

```bash
hostnamectl
ip addr
ip route
df -h
df -i
id
ls -l
systemctl status cron
journalctl -u cron
pgrep -a cron
```

These commands primarily inspect system state.

Diagnostic operations may still expose sensitive information, consume resources, or require elevated privileges.

Connectivity tests can also generate network traffic.

### Configuration-Changing Operations

Examples include:

```bash
sudo netplan generate
sudo netplan apply
sudo systemctl start cron
sudo systemctl enable cron
sudo chmod g+w <path>
sudo chown :<group> <path>
sudo usermod -aG <group> <user>
```

These commands can generate configuration files or modify runtime state, persistent configuration, permissions, and account authorization.

The identified technical cause and required change should be established before execution.

### Potentially Disruptive Operations

Examples include:

```bash
sudo systemctl stop <service>
sudo systemctl restart <service>
kill -9 <PID>
rm -r <directory>
sudo apt upgrade -y
sudo reboot
sudo poweroff
```

These operations may interrupt services, remove data, terminate workloads, or modify multiple system components.

They require appropriate authorization, target verification, and impact assessment.

---

## Confidentiality, Integrity & Availability

### Confidentiality

Command output can disclose sensitive operational information.

Examples include:

- User account information.
- Internal network addresses.
- SSH connection endpoints.
- Process command-line arguments.
- Authentication events.
- Configuration file contents.
- Application logs.
- System journals.
- Filesystem paths.
- Environment variables.

Review diagnostic output before external publication.

Do not publish passwords, private keys, authentication tokens, or sensitive production information.

The account names, network addresses, and filesystem paths presented in this reference represent controlled homelab resources.

Private addressing and internal identifiers should not automatically be considered nonsensitive in every environment.

### Integrity

Administrative commands can modify configuration, ownership, permissions, package state, process state, and filesystem contents.

Relevant safeguards include:

- Verify the intended target and applicable symbolic-link behavior.
- Confirm authorization.
- Preserve required configuration and data.
- Distinguish local file copies from verified backups.
- Review proposed package changes.
- Validate configuration before applying changes.
- Preserve unrelated group memberships.
- Apply targeted permission corrections.
- Avoid unnecessary recursive operations.
- Review wildcard expansion before deletion.
- Identify disposable files before cleanup.
- Understand output redirection and truncation risks.
- Preserve relevant diagnostic evidence.
- Distinguish observed results from inferred results.
- Distinguish executed commands from supplementary examples.

Executing an administrative command does not independently establish that its resulting configuration is correct.

### Availability

Network changes, service operations, process termination, package upgrades, and system shutdown can interrupt required functionality.

Relevant safeguards include:

- Maintain an appropriate recovery path.
- Evaluate affected services and workloads.
- Avoid unnecessary service interruptions.
- Preserve remote administration access.
- Validate SSH configuration where appropriate.
- Verify process identity before termination.
- Prefer graceful termination when appropriate.
- Verify service state following corrective actions.
- Retest the originally affected operation.
- Distinguish current recovery from future startup behavior.
- Avoid assuming missed scheduled tasks will automatically execute.
- Document unresolved faults and incomplete verification.

These safeguards represent operational guidance rather than claims that every control was implemented during every lab exercise.

---

## Technical Competencies Reinforced

| Technical Domain | Competency |
|---|---|
| System identification | Host, kernel, CPU, and memory inspection |
| Storage administration | Block devices, filesystems, LVM, and inodes |
| Networking | Interface, addressing, routing, and reachability diagnostics |
| DNS | Resolver inspection and name-resolution testing |
| Network configuration | Netplan generation and application |
| Process management | Process identification and resource analysis |
| Shell administration | Foreground and background job control |
| Process recovery | Signal-based termination |
| Service administration | Runtime state and startup configuration |
| Logging | Time, severity, boot, and service filtering |
| Remote administration | SSH and TCP connectivity investigation |
| Account administration | User identity and group management |
| Access control | Ownership and permission troubleshooting |
| Package administration | Package inspection and lifecycle management |
| Filesystem administration | Navigation, creation, copying, and removal |
| Log investigation | Text searching and live file monitoring |
| Shell operations | Pipelines and output redirection |
| Scheduled tasks | Cron configuration and workload verification |
| System maintenance | Controlled reboot and shutdown |
| Incident troubleshooting | Evidence-based fault isolation and verification |

## Professional Relevance

This reference supports practical troubleshooting and administrative activities relevant to:

- Network Operations Center operations.
- Linux technical support.
- Application support.
- Infrastructure support.
- Linux web hosting support.
- Remote system administration.
- Junior Linux system administration.

Command recognition alone does not establish troubleshooting proficiency.

Effective troubleshooting requires interpreting diagnostic results, identifying the relevant failure domain, selecting an appropriate corrective action, and verifying the originally affected functionality.

The six independently completed troubleshooting tickets provide separate examples of this methodology.

## Documentation & Evidence

### Primary Source

| Attribute | Details |
|---|---|
| Source document | `Lab-1 Linux Command Reference.docx` |
| Technical categories | 20 |
| Documentation type | Linux command reference |
| Environment | Controlled Ubuntu Server homelab |
| Primary purpose | Command recognition and troubleshooting application |

### Supporting Incident Source

| Attribute | Details |
|---|---|
| Source document | `(DailyReview)Lab-1 Troubleshooting-Scenarios-Portfolio-REVISED.docx` |
| Independent incidents | 6 |
| Completion period | August 31–September 2, 2026 |
| Primary purpose | Documented incident investigation and recovery |

### Evidence Classification

| Content Type | Interpretation |
|---|---|
| Original reference commands | Commands included in the source reference |
| Foundational lab examples | Examples associated with documented foundational exercises |
| Independent ticket commands | Commands attributed to specific incident reports |
| Supplementary commands | Additional administrative or diagnostic guidance |
| Conceptual diagrams | Explanatory representations of technical relationships |
| Derived findings | Results inferred from documented commands or configuration |
| Verification summaries | Summaries of documented incident outcomes |

The command reference preserves the original technical categories while providing additional technical clarifications and incident-specific context.

## Scope & Limitations

This document is a command reference rather than a complete terminal execution transcript.

The following are not claimed:

- Independent execution of every listed command.
- Complete raw terminal output.
- Production infrastructure administration.
- Comprehensive Linux command coverage.
- Comprehensive application security validation.
- Automated monitoring platform deployment.
- Automated configuration management.
- Successful reboot verification for every service change.
- Successful execution of every scheduled workload.
- Implementation of every supplementary operational safeguard.
- Independent process-level attribution of every application log entry.

The individual technical documents and completed incident reports provide the relevant implementation and troubleshooting details.

## Final Status

| Reference Area | Status |
|---|---|
| Original technical categories | 20 documented |
| System and resource inspection | Documented |
| Storage and filesystem administration | Documented |
| Networking and DNS | Documented |
| Persistent network configuration | Documented |
| Process and service administration | Documented |
| SSH and remote administration | Documented |
| Users, groups, and permissions | Documented |
| Package and file management | Documented |
| Logging and scheduled tasks | Documented |
| System control | Documented |
| Independent ticket mappings | 6 included |
| Supplementary technical explanations | Included |
| Operational security considerations | Included |
| Evidence classifications | Included |

This reference consolidates Linux administrative and troubleshooting commands into a centralized resource supporting the repository's technical documentation and independently completed incident reports.

Documentation status does not independently establish live operational verification of every listed command.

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
- [Troubleshooting Methodology](troubleshooting-methodology.md)
