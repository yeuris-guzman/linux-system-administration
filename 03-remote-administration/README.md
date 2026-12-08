# Remote Administration

## Overview

This section documents the configuration, verification, and troubleshooting of remote Linux administration using Secure Shell (SSH) within the Ubuntu Server & Remote Administration homelab.

Remote access was established from a Windows host to an Ubuntu Server virtual machine using OpenSSH and Oracle VirtualBox NAT port forwarding.

The practical activities demonstrate experience in:

- SSH remote administration.
- VirtualBox NAT port forwarding.
- TCP connectivity verification.
- SSH client diagnostics.
- Linux service and socket administration.
- TCP listener inspection.
- Remote authentication and session verification.
- SSH configuration validation.
- Simultaneous remote administration sessions.
- Live application log monitoring.
- Structured remote connectivity troubleshooting.
- Independent multi-fault troubleshooting.

The remote administration environment builds upon the server deployment and Linux system administration activities completed earlier in the homelab.

---

## Remote Administration Highlights

| Accomplishment | Status |
|---|---|
| OpenSSH remote administration | Completed |
| VirtualBox NAT port forwarding | Configured |
| Windows-to-Ubuntu TCP connectivity | Verified |
| Initial SSH connection failure investigation | Completed |
| Successful remote authentication | Verified |
| Remote hostname and account verification | Completed |
| SSH connection endpoint inspection | Completed |
| SSH service administration | Completed |
| SSH socket troubleshooting | Completed |
| Simultaneous remote SSH sessions | Verified |
| Live application log monitoring | Verified |
| Independent SSH and shared-file troubleshooting | Completed |

The initial SSH connection refusal was followed by successful remote access, although its exact underlying cause was not conclusively established.

---

## Technical Documentation

| Document | Description |
|---|---|
| [SSH Configuration & Troubleshooting](ssh-configuration-and-troubleshooting.md) | Remote access architecture, SSH connectivity, service diagnostics, session verification, and remote log monitoring |
| [INC-004 — SSH & Shared File Failure](../04-troubleshooting/completed-incidents/INC-004-ssh-and-shared-file-failure.md) | Independently completed troubleshooting ticket involving SSH service availability and shared-file permissions |
| [Process & Service Management](../02-system-administration/process-and-service-management.md) | Foundational process management and systemd service administration |
| [Users, Groups & Permissions](../02-system-administration/users-groups-and-permissions.md) | Linux identity administration, ownership, and permission troubleshooting |
| [Logging & Log Analysis](../02-system-administration/logging-and-log-analysis.md) | System journals, application logs, and live monitoring |

The supporting documents contain detailed technical procedures, diagnostic commands, documented observations, corrective actions, verification results, and applicable evidence limitations.

---

## Project Objectives

- Establish secure remote Linux administration using SSH.
- Configure VirtualBox NAT port forwarding.
- Understand the distinction between host and guest network endpoints.
- Investigate failed SSH connection attempts.
- Verify TCP connectivity independently of SSH authentication.
- Inspect SSH service and socket states.
- Identify listening TCP ports and associated processes.
- Validate SSH daemon configuration.
- Verify the identity of the remote server and authenticated account.
- Inspect SSH connection endpoint information.
- Operate simultaneous remote administration sessions.
- Observe application log events remotely.
- Investigate independent SSH and filesystem permission failures.
- Apply targeted corrective actions.
- Verify each affected function independently.
- Document troubleshooting findings and limitations.

---

## 1. Lab Environment

### Host Environment

| Component | Configuration |
|---|---|
| Operating system | Windows 10 |
| Virtualization platform | Oracle VirtualBox 7.2.14 |
| Administration interface | Windows PowerShell |
| Remote access client | OpenSSH |
| Host forwarding address | `127.0.0.1` |
| Host forwarding port | TCP 2222 |

### Guest Environment

| Component | Configuration |
|---|---|
| Virtual machine | Ubuntu-Server01 |
| Guest hostname | `ubuntu-server01` |
| Operating system | Ubuntu Server 24.04 LTS |
| Virtual CPU allocation | 2 vCPUs |
| Allocated memory | 3 GB |
| Virtual disk capacity | 30 GB |
| Network mode | NAT |
| Network interface | `enp0s3` |
| Observed IPv4 address | `10.0.2.15/24` |
| IPv4 address assignment | DHCP |
| Observed default gateway | `10.0.2.2` |
| Guest SSH port | TCP 22 |

The guest IPv4 address represents the observed DHCP assignment rather than a manually configured static address.

See [Server Deployment & Configuration](../01-server-deployment/README.md) for the underlying virtual machine and network configuration.

### Administrative Accounts

| Account or Group | Purpose |
|---|---|
| `labadmin` | Primary administrative account used for verified remote SSH access |
| `junior1` | Additional account used in permission-related exercises |
| `linuxsupport` | Group used in foundational shared-directory administration |
| `support` | Separate group used in independent troubleshooting tickets |

Successful remote authentication as `labadmin` does not independently establish successful remote authentication as `junior1`.

The `linuxsupport` and `support` groups belong to distinct practical activities.

---

## 2. Remote Administration Architecture

### SSH Connectivity Architecture

```mermaid
flowchart TD
    A["Windows 10 Host"]
    B["PowerShell and OpenSSH Client"]
    C["127.0.0.1:2222"]
    D["VirtualBox NAT Port Forwarding"]
    E["Ubuntu Server - 10.0.2.15:22"]
    F["OpenSSH Server"]
    G["Authenticated Remote Shell"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
```

The architecture illustrates the documented SSH connection path from the Windows host to the Ubuntu Server virtual machine.

### NAT Port Forwarding Configuration

| Configuration Element | Value |
|---|---|
| Protocol | TCP |
| Host IP address | `127.0.0.1` |
| Host port | 2222 |
| Guest IP address | `10.0.2.15` |
| Guest port | 22 |
| Destination service | OpenSSH |

The Windows OpenSSH client connects to the host-side forwarding endpoint.

VirtualBox forwards the connection to the Ubuntu Server SSH endpoint.

### Host Port vs. Guest Port

| Endpoint | Port |
|---|---:|
| Windows-side forwarding endpoint | 2222 |
| Ubuntu Server SSH endpoint | 22 |

The host forwarding port and guest SSH listening port serve different purposes.

TCP 2222 was used as the Windows-side forwarding port.

The Ubuntu SSH endpoint continued using TCP 22.

The forwarding configuration does not establish that the Ubuntu SSH daemon was reconfigured to listen on TCP 2222.

### Host-Side Access Scope

The forwarding endpoint was configured using the Windows loopback address:

`127.0.0.1`

Binding the forwarding endpoint to loopback limits ordinary access to that endpoint from other network hosts.

This does not independently establish that every other potential access path to the virtual machine is unavailable.

The configuration is not represented as a comprehensive SSH hardening implementation.

### Remote SSH Connection

The documented Windows-side SSH command was:

```powershell
ssh -p 2222 labadmin@127.0.0.1
```

| Command Element | Purpose |
|---|---|
| `ssh` | Invoke the OpenSSH client |
| `-p 2222` | Specify the host-side forwarding port |
| `labadmin` | Identify the intended remote account |
| `127.0.0.1` | Connect to the Windows loopback endpoint |

---

## 3. Technologies & Tools

| Technology or Tool | Application |
|---|---|
| Ubuntu Server | Remote Linux administration |
| Oracle VirtualBox | Virtualized server infrastructure |
| VirtualBox NAT | Guest network connectivity |
| NAT port forwarding | Host-to-guest SSH connectivity |
| Windows PowerShell | Windows-side administration and diagnostics |
| OpenSSH | Secure remote shell access |
| TCP | Transport-layer connectivity |
| systemd | Service and socket administration |
| journald | Service and system event investigation |
| Linux CLI | Remote diagnostics and administration |
| `ss` | Socket and listener inspection |
| `tail` | Live application log observation |

---

## 4. SSH Connectivity Troubleshooting

### Initial Connection Failure

The initial SSH connection attempt returned:

```text
Connection refused
```

The investigation evaluated the Windows forwarding endpoint, guest SSH service, and guest TCP listener.

The error did not independently establish which component caused the initial failure.

### Step 1 — Host-Side TCP Connectivity

The Windows-side TCP endpoint was tested using:

```powershell
Test-NetConnection 127.0.0.1 -Port 2222
```

The documented TCP connectivity test succeeded.

This established that the tested host-side TCP endpoint was reachable at the time of verification.

It did not independently establish:

- Successful SSH protocol negotiation.
- Successful remote authentication.
- Correct remote account authorization.
- Availability of a usable remote shell.

### Step 2 — Guest SSH Service Inspection

The Ubuntu SSH service was inspected using:

```bash
systemctl is-active ssh
```

The service was reported as active.

An active service state provides relevant diagnostic information but does not independently establish successful remote access.

### Step 3 — Guest TCP Listener Inspection

The guest SSH listening port was inspected using:

```bash
sudo ss -tlnp | grep :22
```

The documented inspection identified a listener associated with TCP port 22.

The command examines TCP listening sockets and associated process information where available.

The `grep` expression is a text filter and may also match other output containing the same character sequence.

A more precise supplementary listener filter is:

```bash
sudo ss -ltnp 'sport = :22'
```

The supplementary command is provided as additional diagnostic guidance rather than an independently documented command from the initial connection investigation.

### Step 4 — Verbose SSH Diagnostics

The connection was retried using verbose SSH client output:

```powershell
ssh -v -p 2222 labadmin@127.0.0.1
```

Verbose mode provides additional information about the SSH connection process.

Relevant diagnostic information may include:

- Connection establishment.
- Protocol negotiation.
- Server identification.
- Host key verification.
- Authentication attempts.
- Session establishment.

The subsequent SSH connection succeeded.

Verbose mode provided diagnostic visibility rather than directly repairing the underlying connectivity problem.

### Documented Connection Recovery

| Diagnostic Step | Result |
|---|---|
| Initial SSH connection | Connection refused |
| Host-side TCP connectivity test | Successful |
| Guest SSH service inspection | Active |
| Guest TCP 22 listener inspection | Listener identified |
| Verbose SSH connection retry | Successful |
| Remote shell access | Verified |

### Root Cause Assessment

The initial SSH connection refusal was investigated successfully enough to establish subsequent remote access.

However, the exact underlying cause of the original refusal was not conclusively established.

The retained documentation does not establish that a service restart, firewall modification, or NAT port-forwarding change corrected the initial failure.

The exact SSH socket state during the original connection refusal was not retained.

The investigation therefore distinguishes successful recovery from confirmed root cause identification.

See [SSH Configuration & Troubleshooting](ssh-configuration-and-troubleshooting.md) for the complete diagnostic investigation.

---

## 5. Remote Session Verification

Successful SSH connection establishment was followed by verification of the remote server, authenticated account, and active session.

### Remote System and Account Identification

The documented commands included:

```bash
hostname
whoami
who
```

| Verification | Documented Result |
|---|---|
| Remote hostname | `ubuntu-server01` |
| Authenticated account | `labadmin` |
| Local terminal session | `tty1` |
| Remote terminal session | `pts/0` |

The hostname and account checks established that the SSH connection reached the intended Ubuntu Server environment using the intended administrative account.

The terminal identifiers represent observations from the documented sessions rather than permanently assigned session identifiers.

### SSH Connection Variables

The SSH connection environment was inspected using:

```bash
echo $SSH_CONNECTION
echo $SSH_CLIENT
```

The original documentation includes the following approximate `SSH_CONNECTION` observation:

```text
10.0.2.2 51447 10.0.2.15 22
```

### Connection Field Interpretation

| Field | Interpretation |
|---|---|
| `10.0.2.2` | Client address observed by the guest SSH server |
| `51447` | Approximate connection-specific client source port |
| `10.0.2.15` | Guest server IPv4 address |
| `22` | Guest SSH destination port |

The `SSH_CONNECTION` variable describes the connection endpoints as observed by the SSH server.

Because VirtualBox NAT port forwarding was involved, the guest-observed client address differed from the Windows loopback address used to initiate the connection.

The client source port was specific to the observed connection.

The exact `SSH_CLIENT` output was not retained.

The approximate connection observation is not represented as a complete packet capture or exact network traffic record.

### TCP Socket Inspection

The documented session inspection also included:

```bash
ss -tn
```

This command displays non-listening TCP sockets using numerical address and port information.

Individual socket states must be interpreted.

The command does not exclusively display established TCP connections.

A supplementary command for specifically inspecting established TCP connections is:

```bash
ss -tn state established
```

### Remote Verification Principles

- TCP connectivity does not establish successful SSH authentication.
- Successful SSH authentication does not establish unrestricted administrative authorization.
- A remote shell should be verified against the intended hostname and account.
- Session identifiers and temporary source ports may change between connections.
- Guest-observed network endpoints may differ from client-side endpoints when NAT is involved.

---

## 6. SSH Service, Socket & Listener Administration

### SSH Service Administration

The foundational system administration activities included controlled SSH service interruption and restoration.

The practical activities covered:

- SSH service-state inspection.
- Associated process inspection.
- Controlled service shutdown.
- Inactive service-state verification.
- Service journal investigation.
- Service restoration.
- Service restart.
- Startup configuration inspection.

Representative commands:

```bash
systemctl status ssh
systemctl is-active ssh
systemctl is-enabled ssh
pgrep -a sshd
```

See [Process & Service Management](../02-system-administration/process-and-service-management.md) for the detailed foundational service administration activities.

### SSH Service vs. Socket Activation

Ubuntu Server can use systemd socket activation for OpenSSH.

| Component | Purpose |
|---|---|
| `ssh.service` | Manages SSH service operation |
| `ssh.socket` | Manages socket-based activation where configured |
| TCP listener | Accepts incoming TCP connection attempts |
| `sshd` | OpenSSH server process |
| SSH authentication | Establishes the identity of the connecting user |
| Remote shell | Provides the authenticated administration session |

Socket activation allows a listening socket to exist independently of a continuously running SSH daemon process.

An inactive SSH service does not necessarily establish that the SSH endpoint is unavailable when socket activation remains operational.

Similarly, a running service does not independently establish successful remote authentication.

### Service and Socket Inspection

Relevant diagnostic commands include:

```bash
systemctl status ssh
systemctl status ssh.socket
systemctl is-active ssh
systemctl is-active ssh.socket
systemctl is-enabled ssh
systemctl is-enabled ssh.socket
```

Runtime state and startup configuration represent different properties.

A unit can be active without being enabled, or enabled without currently being active.

Other units and dependencies may also activate a service.

### Listener and Process Inspection

Relevant diagnostic commands include:

```bash
sudo ss -ltnp
pgrep -a sshd
```

These commands provide complementary information about listening TCP sockets and running SSH processes.

The absence of a continuously running SSH daemon does not independently establish listener unavailability when socket activation is applicable.

### SSH Configuration Validation

Relevant guided and independent troubleshooting activities included SSH daemon configuration validation.

```bash
sudo sshd -t
```

The command checks the SSH daemon configuration and performs applicable configuration-related validation.

Successful validation does not independently establish:

- Active SSH service operation.
- TCP listener availability.
- Network connectivity.
- Successful remote authentication.
- Correct authorization for every user.

The validation result must be considered alongside service state, listener information, and functional connection testing.

### Distinct SSH Practical Activities

| Activity | Classification |
|---|---|
| Controlled SSH service interruption and restoration | Foundational administration |
| Initial SSH connection refusal investigation | Foundational remote administration |
| SSH-related guided troubleshooting exercises | Guided practice |
| INC-004 SSH and shared-file recovery | Independent troubleshooting ticket |

These activities are separately documented.

The foundational service shutdown exercise is not represented as proof of a complete SSH listener outage because the socket state during that exercise was not independently established.

---

## 7. Simultaneous Remote Sessions & Live Log Monitoring

The remote administration activities included operating two simultaneous SSH sessions to observe controlled application log events.

### Remote Logging Architecture

```mermaid
flowchart TD
    A["Windows Host"]
    B["SSH Session 1"]
    C["SSH Session 2"]
    D["Live Log Monitoring"]
    E["Controlled Event Generation"]
    F["Application Log"]
    G["New Event Observed"]

    A --> B
    A --> C
    B --> D
    C --> E
    E --> F
    F --> D
    D --> G
```

Both sessions accessed the same Ubuntu Server environment.

One session monitored the application log while the second generated a controlled log event.

### Session 1 — Live Monitoring

The documented monitoring command was:

```bash
tail -f logs/application.log
```

The command was executed using the applicable practice workspace as the working directory.

The `-f` option follows the file and displays newly appended output.

This allows an administrator to observe events as they are written.

### Session 2 — Controlled Event Generation

The second session appended a simulated application error:

```bash
echo "ERROR Web service health check failed" >> logs/application.log
```

The `>>` shell redirection operator appends the generated text to the existing file.

The event was deliberately generated for the exercise.

It does not establish that an actual web server or health-check service experienced a failure.

### Functional Verification

| Verification | Result |
|---|---|
| First remote SSH session | Established |
| Second remote SSH session | Established |
| Live monitoring command | Executed |
| Controlled application event | Generated |
| New event observed in monitoring session | Successful |
| Monitoring command termination | Completed |

The monitoring command was stopped using `Ctrl+C`.

Stopping the monitoring process did not independently establish that the SSH session was disconnected or that the monitored log was deleted.

### Practical Skills Demonstrated

- Operating simultaneous remote administration sessions.
- Observing application events remotely.
- Correlating generated events with monitored output.
- Understanding file-based log monitoring.
- Separating application behavior from monitoring behavior.
- Managing foreground processes within a remote shell.

The exercise demonstrates manual live log monitoring rather than implementation of a centralized monitoring or SIEM platform.

See [Logging & Log Analysis](../02-system-administration/logging-and-log-analysis.md) for the supporting foundational logging activities.

---

## 8. SSH Troubleshooting Methodology

The remote administration activities reinforce a layered troubleshooting approach.

```mermaid
flowchart TD
    A["Reported SSH Failure"]
    B["Verify Client and Destination"]
    C["Inspect Network and NAT Forwarding"]
    D["Test TCP Connectivity"]
    E["Inspect SSH Service and Socket"]
    F["Inspect Listener and Processes"]
    G["Review Configuration and Logs"]
    H["Investigate Authentication"]
    I["Apply Targeted Correction"]
    J["Retest Remote Access"]
    K["Verify Hostname and Account"]
    L["Document Results"]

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

The diagram represents a general diagnostic framework.

The appropriate investigation sequence depends on the reported symptoms and available evidence.

### Troubleshooting Layers

| Layer | Investigation Focus |
|---|---|
| Client | SSH command, destination, port, and client diagnostics |
| Network | Interface addressing, routing, and connectivity |
| NAT forwarding | Host endpoint and guest destination |
| Transport | TCP connectivity and listener availability |
| Service | SSH service and socket state |
| Configuration | SSH daemon settings and validation |
| Authentication | Account identity and applicable authentication controls |
| Authorization | Account permissions and permitted operations |
| Functional verification | Remote shell and intended administrative activity |

### SSH Failure Interpretation

| Symptom | Relevant Investigation |
|---|---|
| Connection refused | Listener availability, forwarding configuration, or active rejection |
| Connection timeout | Network reachability, filtering, routing, or unavailable endpoint |
| Permission denied | Authentication failure or applicable access restrictions |
| Host key verification failure | Server identity, known host information, or changed host keys |
| TCP connection succeeds but SSH fails | Protocol negotiation, authentication, or service behavior |
| SSH login succeeds but file access fails | User identity, ownership, permissions, or other access controls |

These symptoms guide the investigation rather than independently establishing a definitive root cause.

### Verification Levels

Successful remote administration requires distinguishing between:

1. Network reachability.
2. TCP connectivity.
3. SSH protocol negotiation.
4. Server identity verification.
5. User authentication.
6. Remote shell establishment.
7. Account authorization.
8. Successful execution of the intended operation.

A successful result at one level does not independently establish successful operation at every subsequent level.

See [Troubleshooting Methodology](../documentation/troubleshooting-methodology.md) for the complete troubleshooting framework.

---

## 9. Independent Troubleshooting Ticket — INC-004

### SSH & Shared File Failure

INC-004 was independently completed within the controlled Ubuntu Server homelab.

The ticket involved two separate reported problems:

- Failed remote SSH access.
- Failed modification of a shared file.

The investigation evaluated each symptom independently rather than assuming both problems had a common root cause.

### SSH Investigation

The documented findings included:

- Inactive SSH service.
- Inactive SSH socket.
- No identified SSH listener.
- No identified running SSH daemon.

These findings established the immediate service availability problem.

The exact actor or underlying event responsible for the shutdown was not established.

### SSH Corrective Actions

The documented corrective commands were:

```bash
sudo systemctl start ssh.socket
sudo systemctl start ssh
```

The commands restored the applicable SSH socket and service operation.

### Server-Side Verification

The documented verification included:

- SSH service activity.
- SSH socket activity.
- TCP listener availability.
- SSH daemon process inspection.
- SSH configuration validation.
- Startup configuration inspection.

Relevant documented verification commands included:

```bash
systemctl is-active ssh
systemctl is-active ssh.socket
sudo sshd -t
systemctl is-enabled ssh
systemctl is-enabled ssh.socket
```

The exact startup enablement results were not retained.

A corrective enablement change was not documented.

### Remote Access Verification

The Windows-side functional connection test was:

```powershell
ssh -p 2222 labadmin@127.0.0.1
```

Successful remote access was established using `labadmin`.

A separate successful SSH login as `junior1` was not established.

Post-reboot SSH recovery was not independently verified.

### Shared-File Permission Investigation

The separate file modification failure involved:

| Component | Documented Value |
|---|---|
| Affected file | `/tmp/shared-team.txt` |
| File owner | `root` |
| Assigned group | `support` |
| Initial permission mode | `0600` |
| Affected user | `junior1` |

The affected user belonged to the intended `support` group.

However, the file did not provide the required group permissions.

The missing group write permission prevented the intended modification under the documented permission model.

### Shared-File Corrective Actions

The documented commands were:

```bash
sudo chmod g+r /tmp/shared-team.txt
sudo chmod g+w /tmp/shared-team.txt
```

The commands restored group read and write permission without changing the documented owner or assigned group.

### Permission Transformation

| Stage | Permission Mode |
|---|---|
| Initial documented mode | `0600` |
| After adding group read | `0640` |
| After adding group write | `0660` |

The intermediate and final modes are derived from the documented initial mode and corrective commands.

Separate intermediate and final permission metadata outputs were not retained.

The permission changes apply to the applicable group permission class rather than exclusively to `junior1`.

### Functional File Access Verification

The original file modification operation was repeated:

```bash
echo "hello world" >> /tmp/shared-team.txt
```

The original ticket documents successful execution of the append operation as `junior1`.

The resulting file contents were inspected using:

```bash
cat /tmp/shared-team.txt
```

Successful content inspection was documented.

The complete resulting file contents and a separate identification of the account performing the content inspection were not retained.

### Independent Verification Results

| Verification | Documented Outcome |
|---|---|
| SSH service restoration | Successful |
| SSH socket restoration | Successful |
| SSH listener restoration | Successful |
| Remote authentication as `labadmin` | Successful |
| Shared-file modification as `junior1` | Successful |
| Resulting file content inspection | Successful |
| Remote authentication as `junior1` | Not separately established |
| Final file permission metadata | Not retained |
| Corrective service enablement change | Not documented |
| Post-reboot SSH verification | Not established |

### Final Ticket Assessment

**Status: Resolved within tested scope.**

SSH access was restored and verified using `labadmin`.

Shared-file modification was restored and verified using `junior1`.

A separate successful SSH login as `junior1` would be required to establish complete recovery of that user's reported remote-access problem.

The ticket demonstrates independent multi-fault investigation, service and socket troubleshooting, targeted permission correction, and separate functional verification.

See [INC-004 — SSH & Shared File Failure](../04-troubleshooting/completed-incidents/INC-004-ssh-and-shared-file-failure.md) for the complete independent troubleshooting investigation.

---

## 10. Relationship to Guided and Independent Troubleshooting

The foundational remote administration activities established practical knowledge applied during subsequent guided and independent troubleshooting exercises.

### Troubleshooting Classification

| Activity Category | Completed |
|---|---:|
| Foundational troubleshooting incidents | 6 |
| Guided practice scenarios | 6 |
| Individual exercises within guided scenarios | 21 |
| Independent troubleshooting tickets | 6 |

The 21 individual guided exercises are contained within the six guided practice scenarios.

They are not additional independent troubleshooting tickets.

All six independent troubleshooting tickets were completed independently within the controlled homelab environment.

### Independent Troubleshooting Portfolio

| Ticket | Relevant Technical Focus |
|---|---|
| [INC-001 — External Connectivity Failure](../04-troubleshooting/completed-incidents/INC-001-external-connectivity-failure.md) | Network configuration and connectivity |
| [INC-002 — Shared File Permission Failure](../04-troubleshooting/completed-incidents/INC-002-shared-file-permission-failure.md) | Linux permissions and account access |
| [INC-003 — Scheduled Task Failure](../04-troubleshooting/completed-incidents/INC-003-scheduled-task-failure.md) | Cron and automated task execution |
| [INC-004 — SSH & Shared File Failure](../04-troubleshooting/completed-incidents/INC-004-ssh-and-shared-file-failure.md) | SSH service, socket, and filesystem permissions |
| [INC-005 — Scheduled Log Update Failure](../04-troubleshooting/completed-incidents/INC-005-scheduled-log-update-failure.md) | Scheduled execution and log output |
| [INC-006 — Application Logging Failure](../04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md) | Application logging and system diagnostics |

INC-004 directly applies the remote administration competencies developed during the foundational lab.

The remaining independent tickets demonstrate related Linux administration and troubleshooting capabilities.

See [Guided Practice Scenarios](../04-troubleshooting/guided-practice/README.md) and [Troubleshooting Overview](../04-troubleshooting/README.md) for the complete troubleshooting portfolio.

---

## 11. Representative Diagnostic Commands

### Windows-Side Remote Administration

| Command | Purpose |
|---|---|
| `ssh -p 2222 labadmin@127.0.0.1` | Establish the remote SSH connection |
| `ssh -v` | Enable verbose SSH client diagnostics |
| `Test-NetConnection` | Test connectivity to a specified TCP endpoint |

### Linux Network and Listener Diagnostics

| Command | Purpose |
|---|---|
| `ip addr` | Inspect interface addressing |
| `ip link` | Inspect interface state |
| `ip route` | Inspect routing information |
| `ss -ltnp` | Inspect listening TCP sockets and processes |
| `ss -tn` | Inspect non-listening TCP sockets |
| `ping` | Test applicable IP reachability |

### SSH Service and Socket Diagnostics

| Command | Purpose |
|---|---|
| `systemctl status ssh` | Inspect SSH service status |
| `systemctl status ssh.socket` | Inspect SSH socket status |
| `systemctl is-active` | Inspect runtime unit state |
| `systemctl is-enabled` | Inspect unit enablement |
| `pgrep -a sshd` | Identify matching SSH daemon processes |
| `sudo sshd -t` | Validate SSH daemon configuration |
| `journalctl -u ssh` | Inspect SSH service journal entries |
| `journalctl -u ssh.socket` | Inspect SSH socket journal entries |

### Remote Session Verification

| Command | Purpose |
|---|---|
| `hostname` | Identify the remote system |
| `whoami` | Identify the current account |
| `who` | Inspect recorded login sessions |
| `id` | Inspect user and group identities |
| `echo $SSH_CONNECTION` | Inspect SSH connection endpoints |
| `echo $SSH_CLIENT` | Inspect SSH client connection information |

### Logging and Permission Diagnostics

| Command | Purpose |
|---|---|
| `tail -f` | Observe newly appended log entries |
| `grep` | Filter relevant text |
| `cat` | Inspect file contents |
| `ls -l` | Inspect file ownership and permissions |
| `chmod` | Modify filesystem permission bits |
| `getent group` | Inspect group information |

These commands summarize relevant diagnostic capabilities.

Some entries represent general command syntax or supplementary diagnostic options rather than exact commands retained from every original exercise.

See [Linux Command Reference](../documentation/command-reference.md) for additional command documentation.

---

## 12. Security & Operational Considerations

SSH provides encrypted remote communication and supports secure administrative access when appropriately configured.

The practical activities reinforce the importance of evaluating remote access across confidentiality, integrity, and availability.

### Confidentiality

- Use encrypted protocols for remote administration.
- Protect administrative credentials.
- Verify the identity of the remote SSH server.
- Restrict remote access to intended network endpoints.
- Avoid exposing unnecessary connection and authentication information.
- Review diagnostic output before public disclosure.

### Integrity

- Validate SSH configuration before applicable changes.
- Apply targeted permission corrections.
- Preserve appropriate file ownership.
- Verify the identity of the account performing an operation.
- Confirm that corrective actions restore the intended functionality.
- Avoid unnecessary unrestricted permission changes.

### Availability

- Inspect both service and socket activation states.
- Verify TCP listener availability.
- Evaluate dependencies before interrupting administrative services.
- Maintain an alternative management path where practical.
- Retest remote access after service recovery.
- Distinguish current service recovery from persistent startup configuration.

These considerations represent applicable operational principles and lessons.

They are not represented as a comprehensive production security hardening or compliance implementation.

### Practical Implementation Boundaries

| Capability | Homelab 1 Classification |
|---|---|
| SSH remote administration | Completed |
| NAT port forwarding | Completed |
| SSH connectivity troubleshooting | Completed |
| SSH service and socket diagnostics | Completed |
| Remote session verification | Completed |
| Simultaneous SSH sessions | Completed |
| SSH key-based authentication | Practical completion not established |
| SCP file transfers | Practical completion not established |
| SFTP file transfers | Practical completion not established |
| rsync synchronization | Practical completion not established |
| Comprehensive SSH hardening | Practical completion not established |
| Multifactor authentication | Practical completion not established |

These classifications apply specifically to the retained Homelab 1 remote administration documentation.

They do not establish the completion status of related technologies demonstrated in separate homelab projects.

---

## 13. Technical Skills Demonstrated

### Remote Linux Administration

- OpenSSH client operation.
- Remote Linux shell administration.
- Remote system identification.
- Remote account verification.
- SSH connection endpoint inspection.
- Simultaneous remote session management.

### Networking and Connectivity

- VirtualBox NAT networking.
- NAT port-forwarding configuration.
- Host and guest endpoint interpretation.
- TCP connectivity testing.
- TCP listener inspection.
- Layered network and service diagnostics.

### Linux Service Administration

- SSH service-state inspection.
- SSH socket-state inspection.
- Systemd service and socket administration.
- Runtime state and startup configuration interpretation.
- SSH daemon process inspection.
- SSH configuration validation.
- Service recovery verification.

### Logging and Monitoring

- Remote application log inspection.
- Live file-based log monitoring.
- Simultaneous event generation and observation.
- System journal investigation.
- Diagnostic evidence correlation.

### Structured Troubleshooting

- SSH connection failure investigation.
- Client-side and server-side fault isolation.
- Multi-fault investigation.
- Targeted corrective actions.
- User-specific functional verification.
- Filesystem permission troubleshooting.
- Technical documentation.
- Evidence limitation assessment.

---

## 14. Professional Relevance

The completed activities demonstrate foundational competencies relevant to:

- Network Operations Center (NOC) Technician or Analyst.
- Linux Support Engineer.
- Technical Support Engineer.
- Application Support Analyst.
- IT Infrastructure Support.
- Junior Linux System Administrator.

Relevant operational responsibilities include:

- Investigating failed remote administration connections.
- Verifying network and service availability.
- Diagnosing SSH connectivity and authentication problems.
- Inspecting Linux services and listening ports.
- Supporting user access and filesystem permissions.
- Monitoring application logs remotely.
- Restoring affected services.
- Verifying corrective actions.
- Documenting technical troubleshooting tickets.

The independently completed INC-004 ticket demonstrates the application of multiple technical domains within a single troubleshooting investigation.

It also demonstrates the importance of maintaining separate diagnostic paths when multiple symptoms are reported.

---

## 15. Documentation & Evidence

The remote administration documentation is based on the original written Homelab 1 records.

### Primary Sources

- Lab-1 Primary Lab Document.
- Lab-1 Troubleshooting Scenarios Portfolio.

### Supporting Sources

- Lab-1 Linux Command Reference.
- Lab-1 Linux Concepts, Command Understanding & Extensions.
- Lab-1 Guided Practice Scenarios.
- Lab-1 Linux Troubleshooting Quick Reference & Decision Guide.

The supporting technical Markdown documents consolidate relevant procedures, recorded observations, corrective actions, verification results, and technical explanations.

### Evidence Classification

| Content | Evidence Basis |
|---|---|
| NAT port forwarding | Documented configuration |
| Initial SSH connection refusal | Documented symptom |
| Windows TCP connectivity | Documented test result |
| Guest SSH service and listener | Documented observations |
| Successful SSH connection | Documented remote session |
| Remote hostname and account | Documented command results |
| SSH connection endpoints | Approximate recorded observation |
| Simultaneous SSH sessions | Documented practical activity |
| Live application log monitoring | Documented event observation |
| INC-004 corrective actions | Independent troubleshooting ticket |
| INC-004 remote access recovery | Documented functional verification |
| INC-004 shared-file recovery | Documented user-specific verification |
| Derived permission modes | Interpretation of documented commands |
| Architecture diagrams | Reconstructed technical representations |
| Supplementary commands | Additional diagnostic guidance |

Homelab 1 does not contain a dedicated screenshot or packet capture portfolio.

The documentation relies primarily on written technical records, recorded command results, configuration information, troubleshooting observations, and verification outcomes.

Approximate observations, reconstructed diagrams, derived configuration states, and supplementary commands are identified accordingly.

---

## 16. Project Status

| Component | Status |
|---|---|
| Ubuntu Server remote administration | Operational |
| VirtualBox NAT port forwarding | Configured |
| Windows-to-Ubuntu SSH connectivity | Verified |
| Remote authentication as `labadmin` | Verified |
| Remote system identification | Verified |
| Remote account identification | Verified |
| SSH connection endpoint inspection | Completed |
| Foundational SSH service administration | Completed |
| SSH socket troubleshooting | Completed |
| Simultaneous SSH sessions | Verified |
| Live application log monitoring | Verified |
| Independent INC-004 investigation | Completed |
| INC-004 SSH recovery | Verified as `labadmin` |
| INC-004 shared-file recovery | Verified as `junior1` |
| Supporting technical documentation | Completed |
| Independent troubleshooting tickets | 6 of 6 completed |

The completed remote administration activities established a functional SSH management environment and provided practical experience investigating Linux service availability, remote connectivity, and user access problems.

---

## Scope & Limitations

This project represents practical remote Linux administration within a controlled virtualized homelab.

It does not represent professional production infrastructure administration.

The exact underlying cause of the initial SSH connection refusal was not conclusively established.

The successful verbose SSH retry does not independently establish that verbose mode corrected the original problem.

The approximate SSH connection endpoint observation is not presented as a complete packet capture or exact traffic record.

The exact SSH socket state during the initial foundational connection refusal was not retained.

The foundational SSH service interruption does not independently establish a complete listener outage.

The simulated application error used during remote log monitoring does not establish an actual application failure.

INC-004 established successful remote SSH access as `labadmin` and successful shared-file modification as `junior1`.

A separate successful remote SSH login as `junior1` was not established.

The final shared-file permission mode is derived from the documented initial state and corrective commands rather than separately retained metadata output.

A corrective SSH enablement change and post-reboot SSH verification were not documented for INC-004.

SSH key authentication, SCP, SFTP, rsync, multifactor authentication, and comprehensive SSH hardening are not represented as verified practical implementations within this section.

Dedicated screenshots, packet captures, and complete raw terminal histories are not retained for this foundational lab.

Technical findings are presented within the scope of the original written records and documented verification results.

---

## Related Documentation

- [SSH Configuration & Troubleshooting](ssh-configuration-and-troubleshooting.md)
- [Server Deployment & Configuration](../01-server-deployment/README.md)
- [Network Configuration](../01-server-deployment/network-configuration.md)
- [System Administration](../02-system-administration/README.md)
- [Process & Service Management](../02-system-administration/process-and-service-management.md)
- [Users, Groups & Permissions](../02-system-administration/users-groups-and-permissions.md)
- [Logging & Log Analysis](../02-system-administration/logging-and-log-analysis.md)
- [Guided Practice Scenarios](../04-troubleshooting/guided-practice/README.md)
- [Troubleshooting Overview](../04-troubleshooting/README.md)
- [INC-004 — SSH & Shared File Failure](../04-troubleshooting/completed-incidents/INC-004-ssh-and-shared-file-failure.md)
- [Linux Command Reference](../documentation/command-reference.md)
- [Troubleshooting Methodology](../documentation/troubleshooting-methodology.md)
- [Main Repository README](../README.md)
