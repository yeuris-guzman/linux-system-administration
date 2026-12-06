# SSH Configuration & Troubleshooting

## Overview

This document covers the configuration, verification, and troubleshooting of remote SSH administration within the Ubuntu Server homelab.

After establishing network connectivity and verifying OpenSSH service health, I transitioned from local VirtualBox console administration to remote administration using Windows PowerShell.

The exercise demonstrated how virtualization, network addressing, TCP connectivity, Linux services, listening sockets, authentication, and remote sessions interact.

**Activity classification:** Foundational guided administration and troubleshooting.

## Objectives

- Establish remote SSH access through VirtualBox NAT port forwarding.
- Verify OpenSSH service activity and enablement.
- Distinguish service activity from listening socket availability.
- Investigate an SSH connection refusal using a layered troubleshooting approach.
- Verify remote server identity, account identity, and session information.
- Interpret SSH connection endpoints and TCP socket states.
- Use simultaneous SSH sessions for live log monitoring.
- Apply security-conscious remote administration practices.

## Lab Environment

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 |
| Hypervisor | Oracle VirtualBox |
| Guest operating system | Ubuntu Server 24.04 LTS |
| Virtual machine | Ubuntu-Server01 |
| Guest hostname | ubuntu-server01 |
| Guest network mode | NAT |
| Guest IPv4 address | 10.0.2.15/24 |
| Guest network interface | enp0s3 |
| SSH implementation | OpenSSH |
| SSH service | ssh.service |
| Guest SSH port | TCP/22 |
| Host forwarding port | TCP/2222 |
| Remote administration account | labadmin |
| SSH client environment | Windows PowerShell |

The IPv4 address represents the documented DHCP-assigned address during the exercise.

## Technologies & Tools

- Ubuntu Server
- Oracle VirtualBox
- OpenSSH
- Windows PowerShell
- systemd
- systemctl
- journalctl
- ss
- pgrep
- Linux shell and session utilities

---

## 1. Remote Administration Architecture

The Ubuntu Server virtual machine operated behind VirtualBox NAT.

To establish SSH access from the Windows host, I configured a NAT port-forwarding rule that directed connections from the host loopback endpoint to the guest SSH service.

```mermaid
flowchart TD
    A["Windows Host - PowerShell"] --> B["127.0.0.1:2222"]
    B --> C["VirtualBox NAT Port Forwarding"]
    C --> D["Ubuntu Server - 10.0.2.15:22"]
    D --> E["OpenSSH Server"]
    E --> F["labadmin Remote Shell"]
```

This architecture allowed remote administration without requiring the guest virtual machine to use a bridged network adapter.

The host-side destination port and guest-side service port did not need to match.

## 2. VirtualBox NAT Port Forwarding

### Documented Forwarding Configuration

| Parameter | Value |
|---|---|
| Protocol | TCP |
| Host IP | 127.0.0.1 |
| Host port | 2222 |
| Guest IP | 10.0.2.15 |
| Guest port | 22 |

The original lab documentation explicitly records `10.0.2.15` as the guest destination address in the forwarding rule.

The resulting connection path was:

```text
Windows host endpoint        Ubuntu guest endpoint

127.0.0.1:2222       ---->   10.0.2.15:22
```

### Host Loopback Binding

Binding the host-side forwarding endpoint to `127.0.0.1` limited direct access to connections originating through the Windows host's IPv4 loopback interface.

This reduced direct exposure compared with binding the forwarding endpoint to all host interfaces.

It did not establish that every possible indirect access path was unavailable. Additional proxies, tunnels, forwarding rules, or other host configurations could affect accessibility.

### Guest Address Dependency

The forwarding rule referenced the documented guest IPv4 address.

Because the guest obtained its address through DHCP, a subsequent address change could require reviewing or updating the forwarding configuration.

The exercise did not establish that the address was permanently reserved.

### NAT Forwarding vs. SSH Configuration

The forwarding rule did not change the OpenSSH server's listening port.

- Windows-side connection endpoint: TCP/2222.
- Ubuntu-side SSH service: TCP/22.

VirtualBox NAT forwarding and OpenSSH service configuration operate at different layers.

NAT port forwarding is also not a substitute for host or guest firewall policy.

---

## 3. SSH Service Verification

Before transitioning to remote administration, I verified the operational state of the OpenSSH service.

### Service Status

```bash
systemctl status ssh
```

The original lab documented the service as loaded and active.

This command provides information such as:

- Unit load state.
- Operational state.
- Main process identifier, when available.
- Recent service messages.

### Runtime Activity

```bash
systemctl is-active ssh
```

Documented result:

```text
active
```

### Service Enablement

```bash
systemctl is-enabled ssh
```

Documented result:

```text
enabled
```

These checks established different properties of the service.

| State | Interpretation |
|---|---|
| active | The unit was operational at the time of inspection. |
| enabled | The unit had an enablement configuration supporting automatic activation. |

An enabled service is not necessarily currently active, and an active service is not necessarily enabled.

Enablement alone does not prove that a subsequent boot will successfully start the service.

Service activity also does not independently prove that the expected TCP port is listening or that remote authentication succeeds.

---

## 4. SSH Listener Verification

I inspected listening TCP sockets to verify that the expected SSH port was available inside Ubuntu Server.

### Documented Command

```bash
sudo ss -tlnp | grep :22
```

The original lab documentation reports that SSH was listening on TCP port 22.

### Command Interpretation

| Option | Purpose |
|---|---|
| `-t` | Display TCP sockets. |
| `-l` | Display listening sockets. |
| `-n` | Display numerical addresses and ports. |
| `-p` | Display available process information associated with sockets. |

The pipeline filtered the command output for the text `:22`.

### Supplementary Exact-Port Filter

The original text filter can also match other ports containing the same character sequence, such as TCP/2222.

A more precise supplementary diagnostic command is:

```bash
sudo ss -ltnp 'sport = :22'
```

This filters listening TCP sockets by their local port.

This exact-port command is provided as additional technical guidance rather than as a separately documented action from the original exercise.

### Listener Address Interpretation

When inspecting listening sockets, the local address is important.

| Example | General interpretation |
|---|---|
| `127.0.0.1:22` | IPv4 loopback listener. |
| `10.0.2.15:22` | Listener associated with the specified guest IPv4 address. |
| `0.0.0.0:22` | IPv4 wildcard listener. |
| `[::]:22` | IPv6 wildcard listener; IPv4 behavior depends on socket and system configuration. |

These are explanatory examples.

The original exercise establishes that SSH was listening on TCP/22, but the complete listener output and exact binding addresses were not retained.

A listening socket establishes that a socket is available to accept connection attempts. It does not independently establish successful routing, forwarding, authentication, or remote shell access.

---

## 5. SSH Connection Refused Investigation

### Initial Symptom

The initial SSH connection attempt from Windows returned:

```text
Connection refused
```

Rather than immediately restarting OpenSSH or changing VirtualBox settings, I investigated the connection path in stages.

A connection refusal can indicate that a connection attempt was actively rejected, including situations involving an unavailable listener or an intermediary rejecting the connection.

The error alone does not establish which component caused the rejection.

### Step 1 — Verify Host-Side TCP Connectivity

From Windows PowerShell:

```powershell
Test-NetConnection 127.0.0.1 -Port 2222
```

Documented result:

```text
TcpTestSucceeded : True
```

This established that the host-side TCP forwarding endpoint was reachable during the diagnostic test.

It did not independently establish that SSH negotiation, authentication, or remote shell access would succeed.

### Step 2 — Verify the Guest SSH Service

From the Ubuntu Server console:

```bash
systemctl is-active ssh
```

Documented result:

```text
active
```

The SSH service was active when inspected.

### Step 3 — Verify the Guest TCP Listener

```bash
sudo ss -tlnp | grep :22
```

The original lab documentation reports that SSH was listening on TCP/22.

This distinguished service activity from network listener availability.

### Step 4 — Retry with Verbose SSH Diagnostics

From Windows PowerShell:

```powershell
ssh -v -p 2222 labadmin@127.0.0.1
```

The connection succeeded.

The verbose retry established successful SSH connectivity and remote access through the configured forwarding endpoint.

### Investigation Flow

```mermaid
flowchart TD
    A["Initial SSH Connection Refused"] --> B["Test Host TCP Port 2222"]
    B --> C["TCP Test Successful"]
    C --> D["Verify SSH Service"]
    D --> E["Service Active"]
    E --> F["Inspect Guest TCP Port 22"]
    F --> G["SSH Listener Reported"]
    G --> H["Retry with Verbose SSH"]
    H --> I["SSH Connection Successful"]
    I --> J["Verify Remote Session"]
```

### Investigation Summary

| Diagnostic stage | Documented result |
|---|---|
| Initial SSH connection | Refused |
| Host TCP/2222 test | Successful |
| Guest SSH service | Active |
| Guest TCP/22 listener | Present |
| Verbose SSH retry | Successful |
| Remote shell access | Verified |

## 6. Root Cause Assessment

The initial connection failure was resolved from the user's perspective when the subsequent SSH attempt succeeded.

However, the original lab documentation does not establish:

- The exact cause of the initial connection refusal.
- A specific configuration defect responsible for the refusal.
- A corrective service restart.
- A corrective firewall modification.
- A corrective port-forwarding modification.

Verbose mode provided additional diagnostic visibility. It was not established as the mechanism that repaired the connection.

**Root cause:** Undetermined.

**Documented outcome:** Successful subsequent SSH connection and verified remote administration.

No unnecessary service restart or configuration change was performed before diagnostic evidence was gathered.

The consolidated SSH Connection Refused incident in the Primary Lab Document describes this same foundational investigation and is not counted as a separate independent troubleshooting ticket.

---

## 7. Verbose SSH Client Diagnostics

The documented successful connection used:

```powershell
ssh -v -p 2222 labadmin@127.0.0.1
```

| Component | Purpose |
|---|---|
| `ssh` | Launch the OpenSSH client. |
| `-v` | Enable verbose diagnostic output. |
| `-p 2222` | Specify the host-side destination port. |
| `labadmin` | Specify the remote account. |
| `127.0.0.1` | Specify the host loopback destination. |

Verbose output can assist with investigating:

- Destination and port selection.
- TCP connection establishment.
- SSH protocol negotiation.
- Server host key processing.
- Authentication attempts.
- Session establishment.

### Supplementary Verbosity Levels

```powershell
ssh -vv -p 2222 labadmin@127.0.0.1
ssh -vvv -p 2222 labadmin@127.0.0.1
```

These commands provide progressively more detailed debugging information.

They are supplementary diagnostic examples, not additional recorded connection attempts from the original exercise.

Verbose output should be reviewed before publication because it can contain account names, local paths, host information, and authentication-related metadata.

---

## 8. Remote Session Verification

After establishing the SSH connection, I verified that the remote shell belonged to the expected Ubuntu Server and administrative account.

### Hostname Verification

```bash
hostname
```

Documented result:

```text
ubuntu-server01
```

### Account Verification

```bash
whoami
```

Documented result:

```text
labadmin
```

### Login Session Verification

```bash
who
```

The original lab documented the following sessions:

| Terminal | Interpretation |
|---|---|
| `tty1` | Local VirtualBox console session. |
| `pts/0` | Remote SSH pseudo-terminal session. |

The server simultaneously maintained a local console session and a remote SSH session.

The terminal identifiers represent the recorded session arrangement. They are not permanent identifiers for future connections.

Together, these checks verified the expected remote host, account, and session context.

---

## 9. SSH Connection Environment Variables

### SSH_CONNECTION

```bash
echo $SSH_CONNECTION
```

The original lab documentation records approximately:

```text
10.0.2.2 51447 10.0.2.15 22
```

The values are presented as approximate recorded connection information, not as a verbatim retained terminal capture.

The variable normally contains four fields:

```text
client_ip client_port server_ip server_port
```

| Field | Approximate recorded value | Interpretation |
|---|---|---|
| Client IP | 10.0.2.2 | Client-side address observed by the SSH server. |
| Client port | 51447 | Connection-specific client source port. |
| Server IP | 10.0.2.15 | Guest-side server address. |
| Server port | 22 | Guest-side SSH destination port. |

### SSH_CLIENT

```bash
echo $SSH_CLIENT
```

The original source confirms that this command was executed but does not retain its exact output.

The variable normally contains three fields:

```text
client_ip client_port server_port
```

Unlike `SSH_CONNECTION`, it does not include the server IP address.

### Supplementary Variable Inspection

```bash
printf '%s\n' "$SSH_CONNECTION"
printf '%s\n' "$SSH_CLIENT"
```

These are supplementary examples for inspecting the variables while preserving their values as individual arguments.

SSH environment variables provide useful session context but should not be treated as independent cryptographic proof of identity or immutable forensic evidence.

## 10. NAT Endpoint Interpretation

The Windows SSH client connected to:

```text
127.0.0.1:2222
```

The Ubuntu guest observed approximately:

```text
10.0.2.2:51447 --> 10.0.2.15:22
```

```mermaid
flowchart TD
    A["Windows SSH Client"] --> B["Host Destination: 127.0.0.1:2222"]
    B --> C["VirtualBox NAT"]
    C --> D["Guest-Observed Client: 10.0.2.2:51447"]
    D --> E["Guest Destination: 10.0.2.15:22"]
    E --> F["OpenSSH Session"]
```

NAT processing can affect the endpoints observed by the guest.

The address `10.0.2.2` represents the client-side address reported from the guest's perspective in this exercise. It should not automatically be interpreted as the Windows host's physical network interface address.

The source port `51447` was connection-specific and was not a permanently configured SSH service port.

---

## 11. Active TCP Connection Inspection

After establishing remote access, I inspected the TCP connection using:

```bash
ss -tn
```

The original lab documentation confirms that the active SSH connection endpoints were inspected.

The complete socket output was not retained.

### Listening vs. Non-Listening TCP Sockets

| Command | Purpose |
|---|---|
| `sudo ss -tlnp` | Inspect listening TCP sockets and available process information. |
| `ss -tn` | Inspect non-listening TCP sockets using numerical endpoints. |

The second command does not exclusively display established connections. Individual TCP states must be interpreted.

### Supplementary Established-Connection Filters

```bash
ss -tn state established
```

To narrow the inspection to established connections using local TCP port 22:

```bash
ss -tn state established '( sport = :22 )'
```

These filters are supplementary diagnostic examples.

### Verification Layers

```mermaid
flowchart TD
    A["SSH Service State"] --> B["Listening TCP Socket"]
    B --> C["Network and NAT Connectivity"]
    C --> D["TCP Connection Establishment"]
    D --> E["SSH Negotiation and Authentication"]
    E --> F["Remote Shell"]
    F --> G["Host, Account and Session Verification"]
```

Each layer provides a different type of evidence.

A successful check at one layer does not automatically establish successful operation at every subsequent layer.

---

## 12. Controlled SSH Service Troubleshooting

Before the remote administration exercise, I performed a separate controlled SSH service outage and recovery exercise through the local VirtualBox console.

This activity is documented in detail in [Process & Service Management](../02-system-administration/process-and-service-management.md).

### Controlled Service Shutdown

```bash
sudo systemctl stop ssh
```

I inspected the resulting service and process state:

```bash
systemctl status ssh
pgrep -a sshd
```

I also inspected the service journal:

```bash
journalctl -u ssh
journalctl -u ssh -n 10
```

The original lab documented an inactive service, no matching sshd process from the process check, and journal messages consistent with a controlled service shutdown.

### Service Restoration

```bash
sudo systemctl start ssh
```

I verified the resulting service, process, and journal information:

```bash
systemctl status ssh
pgrep -a sshd
journalctl -u ssh -n 5
```

The original lab documented successful service restoration and a newly running SSH daemon process.

### Evidence Boundaries

This exercise established service-level shutdown and restoration.

It did not independently establish that every SSH-related socket was unavailable during the outage or that a new remote login was performed immediately after restoration.

The later remote administration exercise established successful SSH access separately.

The controlled service outage was not the established cause of the subsequent initial connection refusal.

---

## 13. SSH Socket Activation Considerations

Depending on the Ubuntu and OpenSSH configuration, systemd socket activation can participate in SSH listener management.

An active `ssh.socket` unit may maintain a listening socket or activate the associated service when a connection arrives.

Consequently:

- An inactive `ssh.service` does not always establish that TCP/22 is unavailable.
- The absence of an sshd process does not independently establish that no socket is listening.
- Service state, socket state, and listener availability should be inspected separately.

### Supplementary Socket Inspection

```bash
systemctl status ssh.socket
systemctl list-sockets --all
```

### Supplementary Unit Inspection

```bash
systemctl cat ssh.service
systemctl cat ssh.socket
```

These commands assist with understanding the effective unit definitions and socket activation configuration.

They are supplementary examples for this foundational SSH exercise.

The original source does not establish the exact `ssh.socket` state during the initial connection-refused investigation.

---

## 14. Remote Administration and Simultaneous SSH Sessions

Successful SSH access allowed Linux administration to be performed remotely rather than exclusively through the VirtualBox console.

During a later foundational logging exercise, I used two simultaneous SSH sessions to monitor an application log while generating a simulated event.

### Session 1 — Live Log Monitoring

```bash
tail -f logs/application.log
```

This left the foreground command running while waiting for additional log entries.

### Session 2 — Simulated Event Generation

```bash
echo "ERROR Web service health check failed" >> logs/application.log
```

The original lab documents that the new entry immediately appeared in the first session.

```mermaid
flowchart TD
    A["SSH Session 2"] --> B["Append Simulated Error"]
    B --> C["logs/application.log"]
    C --> D["SSH Session 1 - tail -f"]
    D --> E["New Log Entry Displayed"]
```

The foreground monitoring process was subsequently stopped using `Ctrl+C`.

The relative log path refers to the application log used during the foundational file-management and logging exercises.

The appended message was a deliberately simulated application event. It did not represent an independently verified web server failure.

This activity demonstrated simultaneous remote administration and live log observation.

It is described in greater detail in [Logging & Log Analysis](../02-system-administration/logging-and-log-analysis.md).

---

## 15. SSH Troubleshooting Methodology

The following workflow combines the documented investigation with supplementary diagnostic techniques.

Not every step or command in this workflow was required or executed during the original connection-refused incident.

### Step 1 — Verify the Intended Destination

Confirm:

- Expected server address.
- Host-side forwarding address.
- Host-side destination port.
- Guest-side SSH port.
- Intended remote account.

### Step 2 — Test TCP Connectivity

From the Windows host:

```powershell
Test-NetConnection 127.0.0.1 -Port 2222
```

Determine whether the intended host-side TCP endpoint is reachable.

### Step 3 — Inspect Guest Network Configuration

From the local console, when remote access is unavailable:

```bash
ip -br addr
ip route
```

Verify the guest address, interface configuration, and relevant routing information.

Compare the guest address with the NAT forwarding rule.

### Step 4 — Inspect Service and Listener State

```bash
systemctl status ssh
systemctl status ssh.socket
sudo ss -ltnp 'sport = :22'
```

Distinguish unit activity, socket activation, and listening socket availability.

### Step 5 — Inspect Relevant Logs

```bash
journalctl -u ssh -b -n 30 --no-pager
```

Review available SSH journal entries associated with the current boot.

Correlate relevant messages with the failure time rather than treating every historical error as the current root cause.

### Step 6 — Perform Verbose Client Diagnostics

```powershell
ssh -v -p 2222 labadmin@127.0.0.1
```

Determine how far the connection progresses through TCP establishment, SSH negotiation, authentication, and session creation.

### Step 7 — Verify the Remote Session

```bash
hostname
whoami
who
echo $SSH_CONNECTION
```

Confirm the intended server, account, and remote session context.

### Step 8 — Document the Outcome

Record:

- Original symptom.
- Diagnostic commands and observed results.
- Confirmed root cause, when established.
- Corrective actions actually performed.
- Post-change verification.
- Remaining uncertainties.

Do not claim a specific repair solely because a subsequent connection attempt succeeded.

---

## 16. Common SSH Failure Conditions

The following table provides supplementary troubleshooting guidance.

These conditions are not presented as additional incidents completed during this foundational exercise.

| Symptom | Possible contributing conditions | Diagnostic approach |
|---|---|---|
| Connection refused | Unavailable listener, incorrect forwarding destination, active rejection | Inspect service, socket, listener, and forwarding configuration. |
| Connection timed out | Dropped traffic, routing failure, filtering, unavailable destination | Inspect network configuration, connectivity, forwarding, and firewall policy. |
| Permission denied | Authentication failure, incorrect account, account restrictions | Inspect verbose SSH output and authentication-related logs. |
| Host key verification failure | Changed server key, incorrect destination, stale trusted key | Verify the intended server identity through a trusted method. |
| Unexpected remote hostname | Incorrect destination or forwarding target | Inspect hostname, connection endpoints, and forwarding configuration. |
| Service active but SSH unavailable | Incorrect listener binding, filtering, socket configuration, forwarding failure | Inspect the actual listener and complete connection path. |

These symptoms guide investigation but do not independently establish a root cause.

---

## 17. Supplementary Diagnostic Command Reference

The following commands extend the troubleshooting workflow.

Their inclusion does not establish that they were all executed during the original SSH exercise.

| Command | Purpose |
|---|---|
| `ip -br addr` | Inspect interface addresses in a concise format. |
| `ip route` | Inspect the main routing table. |
| `ip route show table all` | Inspect routes across available routing tables. |
| `ip rule show` | Inspect routing policy rules. |
| `sudo ss -ltnp 'sport = :22'` | Inspect listening TCP sockets on local port 22. |
| `ss -tn state established` | Inspect established TCP connections. |
| `journalctl -u ssh -b -n 30 --no-pager` | Inspect recent available SSH journal entries from the current boot. |
| `journalctl -u ssh -f` | Follow new SSH journal entries. |
| `pgrep -a -x sshd` | Inspect processes whose names exactly match sshd. |
| `systemctl status ssh.socket` | Inspect the SSH socket unit. |
| `systemctl list-sockets --all` | Inspect available systemd socket units. |
| `systemctl show ssh -p ActiveState -p SubState -p MainPID` | Inspect selected SSH service properties. |
| `sudo sshd -t` | Validate SSH daemon configuration and applicable key sanity checks. |
| `sudo sshd -T` | Display effective SSH daemon configuration. |
| `id` | Inspect the current process identity and group information. |
| `tty` | Identify the terminal associated with standard input. |
| `sudo ufw status verbose` | Inspect UFW status and configuration information. |

### Conditional SSH Configuration Inspection

```bash
sudo sshd -T -C user=labadmin,addr=10.0.2.2,host=client.example
```

This supplementary example evaluates effective SSH daemon configuration using supplied connection parameters.

The hostname `client.example` is illustrative and does not represent a verified client hostname from the lab.

Additional connection parameters may be necessary when evaluating configuration rules that depend on other connection properties.

### SSH Client Configuration Inspection

From PowerShell:

```powershell
ssh -G -p 2222 labadmin@127.0.0.1
```

This displays the evaluated SSH client configuration without establishing an SSH session.

### Diagnostic Boundaries

- A successful configuration syntax check does not prove remote connectivity.
- Effective configuration output does not establish that a running service has loaded every current configuration change.
- Process presence does not prove listener availability.
- UFW status does not independently describe every possible packet-filtering mechanism.
- Journal availability depends on retention, permissions, and logging configuration.

---

## 18. SSH Security Considerations

The following considerations explain security principles relevant to remote administration.

They distinguish the implemented lab configuration from supplementary security recommendations.

### Confidentiality

SSH provides encrypted communication when the connection is successfully negotiated using appropriate cryptographic configuration.

This protects remote administration traffic against passive inspection of its plaintext contents.

The original exercise did not independently inspect negotiated cryptographic algorithms or perform packet-level encryption validation.

Sensitive information such as passwords, private keys, and authentication tokens should not be included in portfolio documentation.

### Integrity

SSH provides mechanisms for protecting session integrity and authenticating the server through its host key.

Server host keys and user authentication keys serve different purposes:

- Server host keys help establish server identity.
- User authentication keys can establish the identity of an authorized client account.

Independent verification of a server host key fingerprint is important when establishing or re-establishing trust.

Public-key authentication can reduce reliance on password-based authentication when properly implemented.

The original SSH exercise does not establish the implementation of key-based authentication, password authentication restrictions, or independent host fingerprint verification.

These remain supplementary security considerations.

### Availability

SSH availability depends on multiple components:

- Guest network connectivity.
- Correct NAT forwarding configuration.
- Appropriate firewall policy.
- Service and socket availability.
- Valid daemon configuration.
- Account and authentication availability.

Service configuration changes should be performed carefully to avoid unintentionally losing remote administrative access.

A reload and a restart are not equivalent operations.

A reload may allow a supported service to re-read configuration without a full stop-and-start cycle. A restart changes the service lifecycle and may affect availability.

The exact impact on existing sessions depends on the service and unit configuration.

### Supplementary Safe Configuration Change Workflow

```mermaid
flowchart TD
    A["Maintain Local Console or Existing Administrative Access"] --> B["Review and Back Up Configuration"]
    B --> C["Apply Intended Configuration Change"]
    C --> D["Validate SSH Configuration"]
    D --> E{"Validation Successful?"}
    E -->|No| F["Correct or Restore Configuration"]
    F --> D
    E -->|Yes| G["Apply Supported Reload or Restart"]
    G --> H["Verify Service and Listener"]
    H --> I["Test a Separate SSH Session"]
    I --> J["Confirm Access Before Closing Existing Session"]
```

A supplementary configuration validation command is:

```bash
sudo sshd -t
```

The appropriate activation procedure depends on the installed OpenSSH and systemd configuration, including any socket activation behavior.

This workflow is recommended guidance, not a claim that every step was performed during the original exercise.

### Network Exposure

The documented forwarding endpoint used `127.0.0.1` rather than an externally accessible host address.

This reduced direct exposure of the forwarded SSH endpoint.

The exercise did not establish a complete production SSH hardening baseline, external exposure assessment, or comprehensive firewall audit.

---

## 19. Verification Summary

| Verification activity | Documented outcome |
|---|---|
| NAT port forwarding | Host TCP/2222 mapped to guest TCP/22. |
| SSH service activity | Active. |
| SSH service enablement | Enabled. |
| Host-side TCP connectivity | Successful. |
| Guest-side SSH listener | TCP/22 listener reported. |
| Verbose SSH connection | Successful. |
| Remote hostname | ubuntu-server01. |
| Remote account | labadmin. |
| Local and remote sessions | tty1 and pts/0 observed. |
| SSH connection information | Approximate client and server endpoints recorded. |
| SSH_CLIENT inspection | Executed; exact output not retained. |
| Active TCP connection inspection | Completed using ss -tn. |
| Simultaneous SSH sessions | Successfully used for live log monitoring. |
| Simulated log event | New entry displayed in the monitoring session. |
| Monitoring cleanup | Foreground tail process stopped using Ctrl+C. |
| Initial refusal root cause | Undetermined. |

The documented outcome establishes successful remote SSH administration through the configured VirtualBox NAT forwarding rule.

---

## 20. Technical Skills Demonstrated

### Remote Linux Administration

- Establishing SSH access from Windows PowerShell.
- Verifying remote host and account identity.
- Inspecting local and remote login sessions.
- Maintaining simultaneous remote sessions.

### Network Connectivity

- Configuring VirtualBox NAT port forwarding.
- Distinguishing host-side and guest-side TCP ports.
- Testing host-side TCP connectivity.
- Interpreting guest-observed connection endpoints.
- Inspecting listening and non-listening TCP sockets.

### Service Troubleshooting

- Inspecting OpenSSH service state.
- Distinguishing service activity from enablement.
- Correlating service, process, listener, and journal information.
- Using verbose SSH client diagnostics.

### Diagnostic Reasoning

- Investigating a connection failure in stages.
- Gathering evidence before changing configuration.
- Distinguishing successful recovery from confirmed root cause.
- Verifying the final remote session.
- Recognizing limitations in available diagnostic evidence.

### Operational Monitoring

- Maintaining simultaneous SSH sessions.
- Following an application log in real time.
- Observing a deliberately generated test event.
- Stopping the foreground monitoring process.

## 21. Professional Relevance

The documented activities are relevant to entry-level infrastructure and technical support responsibilities, including:

- Network Operations Center support.
- Linux system administration.
- Technical support engineering.
- Infrastructure operations.
- Remote server troubleshooting.
- Application support and log investigation.

The exercise demonstrates practical troubleshooting across virtualization, network connectivity, service administration, and remote access layers.

It also demonstrates the importance of evidence-based incident documentation and avoiding unsupported root cause conclusions.

---

## 22. Documentation & Evidence

This document is based on the original Homelab 1 written records.

Primary source:

- Lab-1 Primary Lab Document
  - Sections 16–21: Service administration and troubleshooting.
  - Sections 22–25: Remote SSH administration and connection verification.
  - Section 47: Live log monitoring.
  - Section 55.5: Consolidated SSH Connection Refused incident.
  - Section 56: Final lab environment.

The original records contain documented commands, configuration values, observations, and troubleshooting outcomes.

The diagrams and explanatory tables in this repository are documentation aids derived from those records.

They are not original terminal captures or independently collected network evidence.

Supplementary commands and hypothetical configurations are identified separately from the documented practical activities.

## 23. Lab Scope & Limitations

The foundational exercise established remote SSH access and practical troubleshooting within a controlled virtualized environment.

The available written records do not establish:

- The exact cause of the initial SSH connection refusal.
- Complete original listener and verbose SSH output.
- The exact authentication method used.
- Implementation of SSH key-based authentication.
- Independent server host fingerprint verification.
- Implementation of password authentication restrictions.
- Completed SCP, SFTP, or rsync file-transfer exercises.
- A comprehensive SSH hardening implementation.
- Exact SSH socket state during the initial refusal.
- A complete packet-level analysis of the SSH connection.
- Production deployment or external network exposure testing.

The original lab does not include retained screenshots or raw terminal captures for this exercise.

Approximate output, derived diagrams, supplementary examples, and documented observations are distinguished throughout this document.

## 24. Final Status

**Status: Foundational practical exercise completed.**

Remote SSH administration was successfully established and verified.

The documented investigation demonstrated host-side TCP testing, guest service inspection, listener verification, verbose SSH diagnostics, remote session verification, and TCP connection inspection.

The initial connection refusal did not have a conclusively established root cause.

The successful subsequent connection and verified remote shell established functional access without requiring an unsupported corrective-action claim.

---

## Related Documentation

- [Server Deployment Overview](../01-server-deployment/README.md)
- [Virtual Machine Deployment](../01-server-deployment/virtual-machine-deployment.md)
- [Virtualization Troubleshooting](../01-server-deployment/virtualization-troubleshooting.md)
- [Network Configuration](../01-server-deployment/network-configuration.md)
- [System Baseline](../01-server-deployment/system-baseline.md)
- [Process & Service Management](../02-system-administration/process-and-service-management.md)
- [Users, Groups & Permissions](../02-system-administration/users-groups-and-permissions.md)
- [Logging & Log Analysis](../02-system-administration/logging-and-log-analysis.md)
- [Scheduled Task Administration](../02-system-administration/scheduled-task-administration.md)
- [Remote Administration Overview](README.md)
- [Guided Practice Scenarios](../04-troubleshooting/guided-practice/README.md)
- [INC-004 — SSH and Shared File Failure](../04-troubleshooting/completed-incidents/INC-004-ssh-and-shared-file-failure.md)
- [Command Reference](../documentation/command-reference.md)
- [Troubleshooting Methodology](../documentation/troubleshooting-methodology.md)
