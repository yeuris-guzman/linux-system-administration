# Remote Administration

## Overview

This section documents the foundational Linux remote administration activities completed within the Ubuntu Server & Remote Administration homelab.

The practical activities focus on establishing, investigating, and verifying SSH connectivity between a Windows host and an Ubuntu Server virtual machine running in Oracle VirtualBox.

The section covers:

- VirtualBox NAT port forwarding.
- Windows PowerShell SSH client access.
- TCP connectivity testing.
- SSH service and socket investigation.
- TCP listener inspection.
- SSH connection troubleshooting.
- Remote authentication and session verification.
- Local and remote session identification.
- Simultaneous SSH sessions.
- Remote application log observation.
- Structured troubleshooting and functional verification.

The remote administration environment supports subsequent Linux administration, guided troubleshooting practice, and independently completed troubleshooting tickets.

## Objectives

- Establish SSH connectivity between the Windows host and Ubuntu Server.
- Configure VirtualBox NAT port forwarding.
- Distinguish host forwarding ports from guest service ports.
- Investigate SSH connection failures using layered diagnostics.
- Inspect SSH service, socket, process, and listener state.
- Distinguish TCP connectivity from successful SSH authentication.
- Verify remote system identity and execution context.
- Interpret SSH connection information.
- Distinguish listening sockets from active TCP connections.
- Use simultaneous SSH sessions for administrative investigation.
- Observe newly generated application log entries remotely.
- Apply structured troubleshooting and functional verification.
- Document technical findings and applicable evidence limitations.

---

## 1. Lab Environment

### Host Environment

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 |
| Virtualization platform | Oracle VirtualBox 7.2.14 |
| Host administration interface | Windows PowerShell |
| Remote access client | OpenSSH client |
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
| Storage configuration | LVM |
| Network mode | NAT |
| Network interface | `enp0s3` |
| Observed IPv4 address | `10.0.2.15/24` |
| IPv4 assignment | DHCP |
| Observed default gateway | `10.0.2.2` |
| Remote access service | OpenSSH Server |
| Guest SSH port | TCP 22 |

The guest IPv4 address represents the observed DHCP assignment within the controlled homelab environment.

The retained documentation does not establish whether a permanent DHCP reservation existed.

Ubuntu Server is identified as version 24.04 LTS because the exact point release is not consistently established in the original documentation.

### Administrative Accounts

| Account | Purpose |
|---|---|
| `labadmin` | Primary administrative account used for documented SSH access |
| `junior1` | Testing account used in permission-related exercises |

Successful SSH authentication as labadmin does not independently establish successful SSH authentication as junior1.

The remote administration environment builds upon the infrastructure established in the [Server Deployment & Configuration](../01-server-deployment/) section.

---

## 2. Technical Documentation

| Document | Primary Focus |
|---|---|
| [SSH Configuration & Troubleshooting](ssh-configuration-and-troubleshooting.md) | NAT port forwarding, SSH connectivity, service and socket diagnostics, authentication, session verification, and remote administration |

The detailed technical document covers:

- SSH connectivity architecture.
- VirtualBox NAT port forwarding.
- Host and guest endpoint configuration.
- Initial connection-refusal investigation.
- Host-side TCP connectivity testing.
- Guest-side service inspection.
- SSH listener verification.
- Verbose SSH diagnostics.
- Remote authentication.
- Remote session identification.
- SSH connection variables.
- TCP socket interpretation.
- Service and socket activation concepts.
- Remote administration workflows.
- Security considerations.
- Functional verification and evidence limitations.

This README summarizes the practical remote administration competencies and their relationship to the broader homelab.

---

## 3. Remote Administration Architecture

### 3.1 SSH Connectivity Architecture

```mermaid
flowchart TD
    A["Windows 10 Host"]
    B["Windows PowerShell - OpenSSH Client"]
    C["Host Endpoint 127.0.0.1:2222"]
    D["Oracle VirtualBox NAT Port Forwarding"]
    E["Ubuntu Server 10.0.2.15:22"]
    F["OpenSSH Server"]
    G["SSH Authentication"]
    H["Remote Shell - labadmin"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
```

The Windows host connects to a local TCP forwarding endpoint.

VirtualBox forwards the connection to the Ubuntu Server SSH endpoint within the NAT network.

The SSH server continues using TCP port 22 inside the guest operating system.

### 3.2 NAT Port Forwarding Configuration

| Configuration | Documented Value |
|---|---|
| Protocol | TCP |
| Host IP address | `127.0.0.1` |
| Host port | `2222` |
| Guest IP address | `10.0.2.15` |
| Guest port | `22` |

The forwarding configuration establishes the following connection path:

```text
Windows PowerShell
        |
        v
127.0.0.1:2222
        |
        v
VirtualBox NAT Port Forwarding
        |
        v
10.0.2.15:22
        |
        v
Ubuntu Server SSH Endpoint
```

### 3.3 Host Port vs. Guest Port

| Port | Function |
|---|---|
| TCP 2222 | Host-side VirtualBox forwarding endpoint |
| TCP 22 | Guest-side SSH service endpoint |

The host forwarding port is distinct from the port used by the SSH server inside the guest.

The documented forwarding configuration does not establish that the SSH daemon was reconfigured to listen on TCP port 2222.

### 3.4 Host-Side Access Scope

The documented forwarding endpoint uses the Windows host loopback address.

```text
127.0.0.1
```

This limits direct access to the documented forwarding endpoint to the host's loopback interface under the configured forwarding arrangement.

It does not independently establish that every other potential remote access path is unavailable.

The configuration does not represent an internet-facing SSH deployment.

### 3.5 Remote SSH Connection

The documented Windows PowerShell connection command was:

```powershell
ssh -p 2222 labadmin@127.0.0.1
```

The command specifies:

- SSH as the remote access protocol.
- TCP port 2222 as the destination port.
- labadmin as the requested remote account.
- The Windows host loopback address as the forwarding endpoint.

VirtualBox forwards the connection to the guest SSH endpoint.

---

## 4. SSH Connectivity & Session Verification

### 4.1 Initial SSH Connection Failure

The foundational remote administration exercise encountered an initial SSH connection refusal.

Reported symptom:

```text
Connection refused
```

The investigation examined multiple layers of the remote access path rather than immediately modifying the SSH configuration.

### 4.2 Host-Side TCP Connectivity Testing

The Windows host forwarding endpoint was tested using PowerShell:

```powershell
Test-NetConnection 127.0.0.1 -Port 2222
```

The documented result indicated:

```text
TcpTestSucceeded : True
```

This established successful TCP connectivity to the tested host-side forwarding endpoint at the time of the test.

It did not independently establish:

- Successful SSH protocol negotiation.
- Successful server identity verification.
- Successful user authentication.
- Complete guest-side application functionality.
- Successful execution of remote administrative commands.

### 4.3 Guest-Side SSH Service Inspection

The SSH service state was inspected from the Ubuntu Server environment.

```bash
systemctl is-active ssh
```

Documented result:

```text
active
```

The result established that systemd reported the SSH service as active.

An active service state does not independently establish successful remote authentication.

### 4.4 Guest-Side TCP Listener Inspection

The original investigation used:

```bash
sudo ss -tlnp | grep :22
```

The documented result established the presence of an SSH-related TCP port 22 listener.

The command combines socket inspection with text filtering.

The text filter can also match unrelated output containing the same character sequence.

A more precise supplementary diagnostic command is:

```bash
sudo ss -ltnp 'sport = :22'
```

The supplementary command filters listening TCP sockets by local port 22.

It is included as technical guidance rather than a claim that it was executed during the original foundational investigation.

### 4.5 Verbose SSH Diagnostics

The connection was subsequently retried using verbose SSH output:

```powershell
ssh -v -p 2222 labadmin@127.0.0.1
```

Verbose SSH output provides diagnostic information associated with:

- Connection establishment.
- SSH protocol negotiation.
- Host-key processing.
- Authentication attempts.
- Session establishment.

The original documentation reports successful remote access during the verbose retry.

The verbose option increases diagnostic output.

It does not independently repair an SSH connectivity problem.

### 4.6 Documented Connection Recovery

| Investigation | Documented Result |
|---|---|
| Initial SSH connection attempt | Connection refused |
| Host TCP 2222 connectivity test | Successful |
| Guest SSH service inspection | Active |
| Guest TCP 22 listener inspection | Listening |
| Verbose SSH retry | Successful |

The retained documentation does not establish the definitive underlying cause of the initial connection refusal.

It also does not establish a specific service restart, configuration modification, or other corrective action responsible for the successful retry.

The successful retry establishes restored functional connectivity at the time of verification.

It does not independently establish root-cause certainty.

### 4.7 Remote System & Account Verification

Following successful SSH authentication, the remote environment was verified using:

```bash
hostname
whoami
who
```

### Documented Session Observations

| Command | Documented Observation |
|---|---|
| `hostname` | `ubuntu-server01` |
| `whoami` | `labadmin` |
| `who` | Local and remote login sessions |

The original documentation identified:

| Session | Interpretation |
|---|---|
| `tty1` | Local VirtualBox console session |
| `pts/0` | Remote SSH pseudo-terminal session |

These observations support successful remote access to the intended Ubuntu Server environment using the intended administrative account.

A pseudo-terminal identifier alone does not universally establish that a session originated through SSH.

Its interpretation depends on the surrounding session context.

### 4.8 SSH Connection Variables

The remote session was further investigated using:

```bash
echo $SSH_CONNECTION
echo $SSH_CLIENT
```

The original documentation includes the following approximate SSH_CONNECTION observation:

```text
10.0.2.2 51447 10.0.2.15 22
```

### SSH_CONNECTION Field Interpretation

| Field | Approximate Observed Value |
|---|---|
| Client address as seen by the guest | `10.0.2.2` |
| Client source port | `51447` |
| Server address | `10.0.2.15` |
| Server port | `22` |

The SSH_CONNECTION variable describes the connection endpoints as observed by the SSH server.

The client address reflects the documented NAT-mediated connection context.

The temporary client source port is distinct from the configured host forwarding port.

| Port | Interpretation |
|---|---|
| `51447` | Approximate observed temporary client source port |
| `2222` | Configured Windows host forwarding port |
| `22` | Guest SSH destination port |

The exact SSH_CLIENT output was not retained in the original documentation.

The approximate SSH_CONNECTION observation is not presented as a complete packet capture or exact network traffic record.

### 4.9 TCP Socket Verification

The foundational investigation also inspected TCP connections using:

```bash
ss -tn
```

The original documentation reports observing an established SSH connection.

The command displays non-listening TCP sockets numerically by default.

It is not restricted exclusively to established connections.

A supplementary established-state filter is:

```bash
ss -tn state established
```

This additional command illustrates a more specific diagnostic approach.

Its inclusion does not establish execution during the original foundational investigation.

Detailed connection observations are maintained in the [SSH Configuration & Troubleshooting](ssh-configuration-and-troubleshooting.md) document.

---

## 5. SSH Service, Socket & Listener Administration

### 5.1 SSH Service Administration

The foundational system administration activities used the SSH service to demonstrate controlled service inspection, interruption, restoration, and restart.

Relevant commands include:

```bash
systemctl status ssh
systemctl is-active ssh
systemctl is-enabled ssh
pgrep -a sshd
```

These commands inspect different aspects of the SSH environment.

| Command | Verification Focus |
|---|---|
| `systemctl status ssh` | Unit state and associated service information |
| `systemctl is-active ssh` | Current unit activity |
| `systemctl is-enabled ssh` | Unit-file enablement state |
| `pgrep -a sshd` | Matching SSH daemon processes |

### 5.2 SSH Service vs. Socket Activation

Depending on the installed OpenSSH and systemd configuration, SSH connections may be accepted through service-managed listening or systemd socket activation.

```mermaid
flowchart TD
    A["Incoming SSH Connection"]
    B{"Configured Activation Model"}
    C["Service-Managed Listener"]
    D["Systemd Socket Listener"]
    E["SSH Service Activation"]
    F["OpenSSH Connection Processing"]
    G["SSH Authentication"]
    H["Remote Session"]

    A --> B
    B --> C
    B --> D
    C --> F
    D --> E
    E --> F
    F --> G
    G --> H
```

The diagram represents conceptual activation models.

It does not establish that both models were independently configured and tested during the foundational remote administration exercise.

An inactive SSH service does not necessarily establish that the SSH endpoint is unavailable.

An active socket unit may accept connections and trigger service activation according to the configured activation model.

### 5.3 Service & Socket Inspection

Relevant diagnostic commands include:

```bash
systemctl status ssh
systemctl status ssh.socket
systemctl is-active ssh
systemctl is-active ssh.socket
systemctl is-enabled ssh
systemctl is-enabled ssh.socket
```

Service activity, socket activity, and enablement represent distinct administrative conditions.

An enabled unit is not guaranteed to activate successfully.

A disabled unit may still be activated manually or through another applicable activation mechanism.

### 5.4 Listener & Process Inspection

```bash
sudo ss -tlnp
pgrep -a sshd
```

| Inspection | Purpose |
|---|---|
| Listening TCP sockets | Determine whether an applicable TCP endpoint is listening |
| Process inspection | Determine whether matching SSH daemon processes exist |
| Unit-state inspection | Determine the state reported by systemd |
| Functional SSH testing | Determine whether the intended remote connection succeeds |

A listening TCP socket does not independently establish successful SSH authentication.

The absence of a continuously running SSH daemon process does not independently establish endpoint unavailability when socket activation is applicable.

### 5.5 SSH Configuration Validation

Relevant guided and independent troubleshooting activities included SSH daemon configuration validation.

```bash
sudo sshd -t
```

This command checks SSH daemon configuration validity and host-key sanity.

Successful configuration validation does not independently establish:

- Successful service startup.
- Listener availability.
- Successful protocol negotiation.
- Successful user authentication.
- Comprehensive SSH security hardening.

Configuration validation should be combined with the applicable service, listener, and functional verification steps.

### 5.6 Controlled Foundational SSH Service Outage

The foundational system administration exercise included a controlled SSH service interruption.

The documented investigation involved:

- Inspecting the SSH service.
- Stopping the service from the local administrative environment.
- Inspecting the resulting service state.
- Searching for matching SSH daemon processes.
- Reviewing SSH journal entries.
- Restoring the service.
- Inspecting the recovered service and process state.

Relevant commands included:

```bash
sudo systemctl stop ssh
systemctl status ssh
pgrep -a sshd
journalctl -u ssh -n 10
sudo systemctl start ssh
systemctl status ssh
pgrep -a sshd
```

The original documentation reports an orderly service termination and subsequent service restoration.

The retained evidence does not independently establish a complete SSH listener outage during this specific exercise.

It also does not establish that a new remote SSH login was immediately performed following this particular service restoration.

Stopping an SSH service does not necessarily terminate every existing remote session.

The resulting behavior depends on the service configuration, process relationships, and applicable activation model.

### 5.7 Distinct SSH Practical Activities

| Activity | Classification |
|---|---|
| Controlled SSH service interruption and restoration | Foundational system administration |
| Initial SSH connection refusal and successful retry | Foundational remote administration |
| SSH service and socket troubleshooting procedures | Guided troubleshooting practice |
| INC-004 SSH and shared-file recovery | Independently completed troubleshooting ticket |

These activities must remain distinct.

Their commands and verification results should not be combined into a single unsupported incident timeline.

---

## 6. SSH Troubleshooting Methodology

### 6.1 Layered Remote Access Investigation

SSH connectivity depends on multiple infrastructure and application layers.

```mermaid
flowchart TD
    A["SSH Connection Failure"]
    B["Inspect Client Command and Destination"]
    C["Verify Network and Forwarding Configuration"]
    D["Test TCP Connectivity"]
    E["Inspect SSH Service and Socket State"]
    F["Inspect Applicable TCP Listener"]
    G["Review Configuration and Journal Evidence"]
    H["Investigate Protocol and Authentication"]
    I["Apply Justified Correction"]
    J["Retest Original SSH Operation"]
    K{"Functional Remote Access Established?"}
    L["Investigate Remaining Condition"]
    M["Verify Remote Identity and Intended Operation"]
    N["Document Findings and Limitations"]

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
    K -->|No| L
    L --> B
    K -->|Yes| M
    M --> N
```

The workflow represents a supplementary structured troubleshooting approach.

The exact investigation sequence should depend on the observed symptoms and available evidence.

A corrective configuration change is not always required when functionality is restored or the investigation identifies no justified change.

### 6.2 Client-Side Investigation

Relevant checks include:

- Confirming the intended destination address.
- Confirming the requested destination port.
- Confirming the intended remote username.
- Inspecting SSH client diagnostic output.
- Testing TCP connectivity to the intended endpoint.

Representative commands:

```powershell
Test-NetConnection 127.0.0.1 -Port 2222
ssh -v -p 2222 labadmin@127.0.0.1
```

### 6.3 Network & Forwarding Investigation

Relevant checks include:

- Guest interface state.
- Guest IPv4 configuration.
- Guest routing configuration.
- VirtualBox network mode.
- Virtual network adapter connectivity.
- Host forwarding address.
- Host forwarding port.
- Guest forwarding destination.
- Guest SSH service port.
- Applicable firewall and access-control conditions.

Representative guest-side commands:

```bash
ip link
ip addr
ip route
```

A working host-side TCP endpoint does not independently establish that every downstream component is functioning correctly.

### 6.4 Service & Listener Investigation

Relevant commands include:

```bash
systemctl status ssh
systemctl status ssh.socket
systemctl is-active ssh
systemctl is-active ssh.socket
pgrep -a sshd
sudo ss -ltnp 'sport = :22'
```

The applicable service and socket activation configuration must be considered when interpreting these results.

### 6.5 Configuration & Journal Investigation

Representative commands include:

```bash
sudo sshd -t
journalctl -u ssh
journalctl -u ssh -n 10
journalctl -u ssh.socket
```

The commands provide configuration and diagnostic information.

Their inclusion does not establish that every command was executed during every foundational or guided investigation.

Historical errors must be correlated with the affected service, event timestamp, current state, and reported symptom.

The presence of an error message alone does not establish the current root cause.

### 6.6 SSH Failure Interpretation

| Observed Symptom | Potential Investigation Areas |
|---|---|
| Connection refused | Destination port, listener availability, forwarding configuration, or active connection rejection |
| Connection timed out | Reachability, packet filtering, routing, forwarding, or destination availability |
| Host-key verification failure | Server identity, known-host records, or an unexpected server-key change |
| Permission denied | Authentication method, username, credentials, or access policy |
| Connection closed | Service behavior, protocol negotiation, access policy, or session conditions |
| Remote operation denied | Execution identity, authorization, ownership, permissions, or application policy |

These symptoms identify possible investigation areas rather than definitive root causes.

### 6.7 Verification Levels

| Verification Layer | Purpose |
|---|---|
| Transport connectivity | Establish whether a TCP connection can be made |
| Service and socket state | Inspect applicable SSH components |
| Listener availability | Establish whether the expected endpoint is listening |
| Protocol negotiation | Establish SSH protocol communication |
| Server identity | Verify the expected SSH host identity |
| Authentication | Establish acceptance of the intended user authentication |
| Session verification | Confirm access to the intended remote environment |
| Authorization | Confirm permission to perform the intended operation |
| Persistence | Verify required configuration after restart or reboot when applicable |

Each verification layer establishes a different condition.

Successful authentication does not independently establish unrestricted administrative authorization.

Additional diagnostic workflows are documented in the [Linux Troubleshooting Methodology](../documentation/troubleshooting-methodology.md).

---

## 7. Remote Log Observation

### 7.1 Simultaneous SSH Sessions

The foundational logging exercise used two simultaneous SSH sessions connected to the Ubuntu Server environment.

The exercise demonstrated how one remote session could monitor a log file while another session generated controlled application log content.

The practice workspace was:

```text
/home/labadmin/support-lab/
```

The controlled application log was:

```text
/home/labadmin/support-lab/logs/application.log
```

### 7.2 Monitoring Session

From the practice workspace, the first SSH session executed:

```bash
tail -f logs/application.log
```

The command displayed existing recent content and continued observing newly appended file content.

### 7.3 Controlled Event Generation

The second SSH session appended a simulated application error:

```bash
echo "ERROR Web service health check failed" >> logs/application.log
```

The original documentation reports that the newly appended message immediately appeared in the monitoring session.

The message was intentionally generated for the controlled exercise.

It does not establish that an actual web-service health-check failure occurred.

### 7.4 Remote Logging Architecture

```mermaid
flowchart TD
    A["Windows Host"]
    B["SSH Session 1"]
    C["SSH Session 2"]
    D["tail -f logs/application.log"]
    E["Append Simulated Application Error"]
    F["Ubuntu Server Application Log"]
    G["New Entry Observed in Monitoring Session"]

    A --> B
    A --> C
    B --> D
    C --> E
    E --> F
    F --> D
    D --> G
```

The workflow illustrates the relationship between remote administrative sessions, controlled log generation, and live observation.

### 7.5 Monitoring Termination

The monitoring operation was subsequently stopped using:

```text
Ctrl+C
```

This terminated the foreground monitoring command.

It did not independently establish that the application log was deleted or that the SSH session was disconnected.

### 7.6 Documented Verification

| Verification Area | Documented Result |
|---|---|
| Simultaneous SSH sessions | Established |
| Remote log monitoring | Demonstrated |
| Controlled application message generation | Completed |
| Newly appended log content | Observed |
| Monitoring command termination | Completed |

The exercise demonstrates remote administrative investigation and live log observation.

It does not represent continuous infrastructure monitoring, deployment of an enterprise monitoring platform, or investigation of an actual production application outage.

Additional logging activities are documented in [Logging & Log Analysis](../02-system-administration/logging-and-log-analysis.md).

---

## 8. Relationship to Guided Troubleshooting Practice

The foundational remote administration activities provide the technical knowledge supporting subsequent guided troubleshooting exercises.

### 8.1 SSH-Specific Guided Exercises

The original guided practice documentation includes three SSH-specific exercises.

| Guided Exercise | Primary Investigation Area |
|---|---|
| SSH Service/Socket Inactive | Service and socket availability |
| Wrong SSH Port | Client destination port and forwarding configuration |
| Authentication Failure | SSH authentication and access investigation |

These exercises are part of the broader guided practice collection.

They are not additional independently completed troubleshooting tickets.

### 8.2 Related Guided Service Exercises

Additional guided exercises reinforce SSH-related service administration.

| Guided Exercise | Related Competency |
|---|---|
| Service Fails Due to Bad Configuration | Configuration validation and service recovery |
| Failed SSH Authentication Investigation | Authentication-related log investigation |
| Historical Service Failure Investigation | Correlation of historical journal evidence |
| System-Wide Log Investigation | Identification and interpretation of relevant system events |

The guided documentation contains controlled fault conditions, investigation procedures, remediation steps, and expected verification results.

The inclusion of a guided procedure does not independently establish that every command or expected result was retained as actual execution evidence.

### 8.3 Guided Troubleshooting Competencies

The guided exercises reinforce:

- Layered SSH investigation.
- Service and socket-state inspection.
- TCP listener verification.
- Configuration validation.
- Client destination-port verification.
- Authentication troubleshooting.
- Journal investigation.
- Targeted remediation.
- Functional remote access verification.

### 8.4 Practical Activity Classifications

| Classification | Scope |
|---|---|
| Foundational troubleshooting incidents | Six incidents embedded within the original primary lab activities |
| Guided practice scenarios | Six scenarios comprising 21 individual troubleshooting exercises |
| Independent troubleshooting tickets | Six separately documented, independently completed troubleshooting tickets |

The six foundational incidents span the broader Homelab 1 environment.

They are not limited exclusively to remote administration.

[View Guided Troubleshooting Practice](../04-troubleshooting/guided-practice/)

---

## 9. Relationship to Independent Troubleshooting Tickets

The foundational remote administration activities provide technical knowledge applied throughout the independent troubleshooting portfolio.

### 9.1 INC-004 — SSH & Shared File Failure

INC-004 investigated two affected operations within the controlled homelab environment:

- Remote SSH connectivity.
- Shared-file modification.

The documented investigation identified inactive SSH service and socket conditions together with insufficient shared-file group permissions.

### 9.2 SSH Investigation

The original ticket documented:

- Network reachability investigation.
- SSH service-state inspection.
- SSH socket-state inspection.
- SSH daemon process inspection.
- TCP port 22 listener inspection.
- SSH journal investigation.

The retained documentation does not establish successful pre-remediation TCP port 22 connectivity.

The service journal indicated an orderly termination rather than an established service crash.

The exact actor or underlying reason responsible for the shutdown was not established.

### 9.3 SSH Recovery

The original ticket documented the following recovery commands:

```bash
sudo systemctl start ssh.socket
sudo systemctl start ssh
```

The recovery was investigated using:

```bash
systemctl is-active ssh
systemctl is-active ssh.socket
sudo ss -tlnp | grep ':22'
sudo sshd -t
pgrep -a sshd
systemctl is-enabled ssh
systemctl is-enabled ssh.socket
```

These commands address different aspects of SSH service recovery.

The enablement checks represent startup configuration inspection.

The original ticket does not establish that a corrective enablement change was required or performed.

### 9.4 Functional Remote Access Verification

The Windows host executed:

```powershell
ssh -p 2222 labadmin@127.0.0.1
```

The original ticket reports successful remote SSH authentication as labadmin.

This establishes functional remote access for the tested account.

It does not independently establish successful SSH authentication as junior1.

### 9.5 Shared-File Permission Investigation

The second affected operation involved:

```text
/tmp/shared-team.txt
```

The affected testing account was:

```text
junior1
```

The relevant group was:

```text
support
```

The original investigation identified root ownership, support group ownership, and insufficient group read and write permissions.

The documented remediation used:

```bash
sudo chmod g+r /tmp/shared-team.txt
sudo chmod g+w /tmp/shared-team.txt
```

The original ticket reports successful file modification as junior1.

The group used in this independent ticket is distinct from the linuxsupport group used in the foundational shared-directory exercise.

### 9.6 Independent Verification Boundaries

| Verification Area | Documented Result |
|---|---|
| SSH service restoration | Verified |
| SSH socket restoration | Verified |
| SSH listener availability | Verified |
| SSH configuration validation | Documented |
| SSH daemon process inspection | Documented |
| Startup configuration inspection | Documented |
| Remote SSH authentication as labadmin | Successful |
| Shared-file modification as junior1 | Successful |
| Remote SSH authentication as junior1 | Not established |
| Corrective enablement change | Not documented |
| Post-reboot SSH verification | Not established |

The SSH authentication and shared-file modification tests used different accounts.

These verification results must not be merged into a claim that junior1 successfully authenticated remotely.

[View INC-004 — SSH & Shared File Failure](../04-troubleshooting/completed-incidents/INC-004-ssh-and-shared-file-failure.md)

### 9.7 Related Independent Troubleshooting Tickets

| Ticket | Related Competency |
|---|---|
| [INC-001 — External Connectivity Failure](../04-troubleshooting/completed-incidents/INC-001-external-connectivity-failure.md) | Network interface, IPv4 routing, gateway reachability, and connectivity investigation |
| [INC-002 — Shared File Permission Failure](../04-troubleshooting/completed-incidents/INC-002-shared-file-permission-failure.md) | Execution identity, group membership, and authorized file modification |

These tickets reinforce technical dependencies relevant to remote administration.

They remain separately documented independent troubleshooting exercises.

---

## 10. Technologies, Tools & Verification

### 10.1 Technologies & Platforms

| Technology | Purpose |
|---|---|
| Windows 10 | Host operating system |
| Windows PowerShell | Host-side administrative interface |
| Oracle VirtualBox | Virtual machine hosting |
| VirtualBox NAT | Guest network connectivity and port forwarding |
| Ubuntu Server 24.04 LTS | Remote Linux administration environment |
| OpenSSH client | Remote SSH connectivity |
| OpenSSH Server | Remote authentication and session establishment |
| systemd | Service and socket administration |
| TCP/IP | Network and transport connectivity |
| systemd journal | Service and authentication-related investigation |

### 10.2 Windows-Side Diagnostic Commands

| Command | Primary Purpose |
|---|---|
| `Test-NetConnection` | Test connectivity to an intended TCP endpoint |
| `ssh -p` | Specify the SSH destination port |
| `ssh -v` | Display verbose SSH diagnostic information |

### 10.3 Linux Network & Service Commands

| Command | Primary Purpose |
|---|---|
| `ip link` | Inspect network interface state |
| `ip addr` | Inspect interface addressing |
| `ip route` | Inspect routing information |
| `systemctl status` | Inspect unit state and associated information |
| `systemctl is-active` | Inspect current unit activity |
| `systemctl is-enabled` | Inspect unit-file enablement state |
| `pgrep -a` | Identify matching processes and command lines |
| `ss -tlnp` | Inspect listening TCP sockets and available process information |
| `ss -tn` | Inspect non-listening TCP sockets numerically |
| `sshd -t` | Validate SSH daemon configuration and host-key sanity |
| `journalctl` | Investigate relevant journal entries |

### 10.4 Remote Session Commands

| Command | Primary Purpose |
|---|---|
| `hostname` | Display the remote system hostname |
| `whoami` | Display the current effective username |
| `who` | Display recorded login sessions |
| `echo $SSH_CONNECTION` | Display SSH connection endpoint information |
| `echo $SSH_CLIENT` | Display SSH client connection information |

### 10.5 Remote Logging Commands

| Command | Primary Purpose |
|---|---|
| `tail -f` | Observe newly appended file content |
| `echo` | Generate text output |
| `>>` | Append command output to a destination |
| `Ctrl+C` | Normally interrupt the foreground process group |

The command tables summarize relevant tools associated with the foundational, guided, and independent remote administration activities.

They do not establish that every command was executed during every investigation.

Detailed command syntax and execution context are maintained in the [Linux Command Reference](../documentation/command-reference.md).

### 10.6 Foundational Remote Administration Verification

| Verification Area | Documented Result |
|---|---|
| VirtualBox NAT port forwarding | Configured |
| Host forwarding endpoint | TCP 2222 |
| Guest SSH endpoint | TCP 22 |
| Initial connection refusal | Investigated |
| Host-side TCP connectivity | Verified |
| Guest SSH service activity | Verified |
| Guest SSH listener availability | Verified |
| Verbose SSH retry | Successful |
| Remote authentication as labadmin | Successful |
| Remote hostname | Verified |
| Remote execution identity | Verified |
| Local and remote session identification | Documented |
| SSH connection information | Inspected |
| Established SSH connection | Observed |
| Simultaneous SSH sessions | Demonstrated |
| Remote application log monitoring | Demonstrated |
| Controlled application log entry | Observed |

### 10.7 Verification Limitations

The foundational remote administration activities do not independently establish:

- The definitive cause of the initial SSH connection refusal.
- A specific corrective action responsible for the successful retry.
- Successful remote authentication for every local user.
- Successful remote access after every service restart.
- A complete listener outage during the foundational service interruption.
- Successful post-reboot SSH access for every practical exercise.
- Comprehensive SSH security hardening.
- Internet-facing remote access deployment.
- Continuous remote infrastructure monitoring.

The detailed technical documentation distinguishes the observed results from supplementary diagnostic guidance.

---

## 11. Confidentiality, Integrity & Availability

Remote administration introduces security and availability considerations that must be evaluated according to the intended environment.

### 11.1 Confidentiality

Recommended administrative safeguards include:

- Protect administrative credentials.
- Protect private authentication material.
- Restrict remote access to authorized users.
- Verify the intended SSH server identity.
- Avoid unnecessary exposure of remote access endpoints.
- Review SSH diagnostic output before external publication.
- Protect sensitive configuration and log content.
- Use appropriate authentication mechanisms.
- Avoid disclosing unnecessary system or network information.

SSH provides encrypted communication when correctly established.

Encrypted transport does not independently establish that the remote endpoint is trusted or that every administrative operation is authorized.

### 11.2 Integrity

Recommended administrative safeguards include:

- Verify the intended remote system.
- Confirm the intended execution identity.
- Inspect the relevant SSH configuration before modification.
- Preserve appropriate configuration copies.
- Validate configuration changes.
- Avoid unnecessary permission expansion.
- Investigate unexpected host-key changes.
- Apply targeted and authorized corrective actions.
- Preserve relevant troubleshooting evidence.
- Document observed results accurately.

A host-key warning should not be bypassed without establishing the reason for the unexpected identity condition.

### 11.3 Availability

Recommended administrative safeguards include:

- Maintain an appropriate console or recovery path.
- Consider existing remote sessions before changing SSH configuration.
- Inspect service and socket dependencies.
- Validate configuration before disruptive changes.
- Avoid unnecessary service restarts.
- Verify listener availability.
- Retest remote authentication.
- Verify required startup configuration.
- Verify post-reboot functionality when persistence is required.

The VirtualBox console provides a separate administrative access path within the controlled homelab.

This is particularly useful when troubleshooting remote access failures.

### 11.4 Remote Access Exposure

The documented VirtualBox forwarding endpoint uses:

```text
127.0.0.1:2222
```

This configuration demonstrates host-local forwarding rather than an intentionally internet-facing SSH deployment.

Using a nondefault host forwarding port does not independently provide strong authentication or comprehensive security protection.

NAT and port forwarding are not substitutes for appropriate host and guest security controls.

### 11.5 Security Scope

The remote administration documentation reinforces security-aware administrative practices.

The original foundational activities do not independently establish completed practical implementation of:

- SSH key-based authentication.
- SCP file-transfer workflows.
- rsync file-transfer or synchronization workflows.
- Multi-factor authentication.
- Centralized authentication.
- Enterprise remote access management.
- Comprehensive SSH daemon hardening.
- Internet-facing SSH security controls.

These technologies and safeguards should not be presented as completed practical competencies without supporting evidence.

The security considerations in this section represent documented principles and recommended administrative safeguards rather than a claim that every safeguard was implemented.

---

## 12. Technical Skills Demonstrated

### 12.1 Practical Remote Administration Competencies

| Technical Domain | Practical Competency |
|---|---|
| Virtual networking | VirtualBox NAT port forwarding |
| Remote connectivity | Windows-to-Linux SSH access |
| TCP/IP troubleshooting | Host and guest endpoint investigation |
| Transport diagnostics | TCP connectivity testing |
| Linux administration | Remote command-line administration |
| Service investigation | SSH service-state inspection |
| Socket investigation | SSH socket and activation-state inspection |
| Listener diagnostics | TCP listener inspection |
| Process investigation | SSH daemon process identification |
| SSH troubleshooting | Verbose connection diagnostics |
| Authentication verification | Successful remote login as the intended tested account |
| Session verification | Remote hostname and execution identity inspection |
| Connection analysis | SSH endpoint and source-port interpretation |
| Socket analysis | Listening and non-listening TCP socket interpretation |
| Remote log observation | Simultaneous SSH sessions and live log investigation |
| Structured troubleshooting | Layered investigation and functional retesting |
| Technical documentation | Documented commands, findings, and verification results |

The service, socket, and configuration investigation competencies include the applicable foundational, guided, and independent activities documented within the broader homelab.

Their verification boundaries remain specific to the corresponding exercise or ticket.

### 12.2 Supporting Security Knowledge

The remote administration activities also reinforce:

- Remote access exposure considerations.
- Authentication and authorization distinctions.
- SSH server identity verification.
- Least-privilege principles.
- Sensitive-data protection.
- Configuration change safety.
- Service availability considerations.
- Evidence preservation.
- Targeted and authorized remediation.

These represent supporting security knowledge and security-aware administrative practices.

They do not establish implementation of a comprehensive remote access security framework.

### 12.3 Professional Relevance

The practical activities reinforce foundational competencies relevant to:

- Network Operations Center technician roles.
- Linux technical support.
- Remote technical support.
- Application support.
- Linux web hosting support.
- IT infrastructure support.
- Junior Linux system administration.

The section demonstrates practical familiarity with remote Linux access, TCP connectivity investigation, SSH service diagnostics, session verification, and remote log observation.

These competencies were developed within a controlled homelab environment rather than through production infrastructure administration.

---

## 13. Documentation, Evidence & Section Status

### 13.1 Primary Documentation Source

| Attribute | Details |
|---|---|
| Source | Lab-1 Primary Lab Document |
| Environment | Controlled Ubuntu Server homelab |
| Documentation scope | SSH connectivity, remote administration, troubleshooting, and verification |
| Technical documents | 1 |
| Evidence type | Documented commands, reported observations, and verification results |

### 13.2 Supporting Documentation Sources

The remote administration documentation is additionally supported by:

- Lab-1 Linux Command Reference.
- Lab-1 Linux Concepts, Command Understanding & Extensions.
- Lab-1 Guided Practice Scenarios.
- (DailyReview)Lab-1 Troubleshooting-Scenarios-Portfolio-REVISED.
- (DailyReview)Lab-1 Linux Troubleshooting Quick reference & Decision Guide.

The Primary Lab Document establishes the foundational remote administration activities.

The supporting documents provide command explanations, conceptual knowledge, guided troubleshooting procedures, independent troubleshooting tickets, and structured diagnostic workflows.

### 13.3 Evidence Classification

The technical documentation distinguishes:

- Documented command execution.
- Reported command output.
- Reported observations.
- Approximate connection information.
- Derived technical findings.
- Reconstructed command examples.
- Supplementary diagnostic recommendations.
- Expected results.
- Verification limitations.

Architecture diagrams and troubleshooting workflows are explanatory representations rather than original terminal captures or packet captures.

The documentation does not claim the availability of a complete screenshot collection, original shell-history export, or raw terminal transcript.

### 13.4 Source Consistency

The host operating system is identified as Windows 10, consistent with the original primary lab environment documentation.

Ubuntu Server is identified as version 24.04 LTS because the exact point release is not consistently established in the original documentation.

The guest IPv4 address represents the observed DHCP assignment.

Permanent DHCP reservation status is not established.

The SSH_CONNECTION values are presented as approximate documented observations rather than exact retained network traffic records.

### 13.5 Scope & Limitations

The remote administration activities do not independently establish:

- Production remote infrastructure administration.
- Enterprise remote access management.
- Internet-facing SSH deployment.
- Comprehensive SSH hardening.
- SSH key-based authentication implementation.
- Completed SCP or rsync workflows.
- Multi-factor authentication implementation.
- Centralized identity management.
- Continuous infrastructure monitoring.
- Deployment of an enterprise monitoring platform.
- Complete root-cause certainty for every connection failure.
- Successful authentication for every local account.
- Execution of every supplementary diagnostic command.
- Implementation of every recommended operational safeguard.

The documented activities establish foundational remote Linux administration and SSH troubleshooting experience within a controlled homelab environment.

### 13.6 Section Status

| Component | Status |
|---|---|
| VirtualBox NAT port forwarding | Completed |
| Host-side SSH connectivity configuration | Completed |
| Initial SSH connection-refusal investigation | Completed |
| Host-side TCP connectivity testing | Verified |
| Guest SSH service inspection | Completed |
| Guest SSH listener inspection | Completed |
| Verbose SSH connection diagnostics | Completed |
| Remote authentication as labadmin | Verified |
| Remote system identification | Verified |
| Remote execution identity | Verified |
| Local and remote session identification | Completed |
| SSH connection variable inspection | Completed |
| TCP socket inspection | Completed |
| Simultaneous SSH sessions | Demonstrated |
| Remote application log monitoring | Completed |
| Controlled application log entry observation | Verified |
| Technical documentation | Prepared |

The foundational remote administration activities establish the practical SSH connectivity and troubleshooting knowledge supporting subsequent Linux administration, guided troubleshooting practice, and independently completed troubleshooting tickets.

**Classification: Foundational Linux Remote Administration & SSH Troubleshooting.**

---

## Repository Navigation

### Remote Administration Documentation

- [SSH Configuration & Troubleshooting](ssh-configuration-and-troubleshooting.md)

### Additional Repository Sections

- [Main Repository](../README.md)
- [Server Deployment](../01-server-deployment/)
- [System Administration](../02-system-administration/)
- [Troubleshooting](../04-troubleshooting/)
- [Guided Troubleshooting Practice](../04-troubleshooting/guided-practice/)
- [Independently Completed Troubleshooting Tickets](../04-troubleshooting/completed-incidents/)
- [Linux Command Reference](../documentation/command-reference.md)
- [Troubleshooting Methodology](../documentation/troubleshooting-methodology.md)
