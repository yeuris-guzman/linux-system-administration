# SSH Configuration & Troubleshooting

## Overview

A hands-on Linux remote administration exercise focused on OpenSSH
connectivity, VirtualBox NAT port forwarding, service verification,
remote session inspection, and structured connectivity troubleshooting.

The exercise established remote administrative access to an Ubuntu
Server virtual machine from a Windows host using the OpenSSH client
through PowerShell.

An initial SSH connection refusal was investigated through TCP
connectivity testing, service state inspection, listener verification,
and verbose SSH diagnostics.

Successful subsequent connectivity was established and verified
through remote system, user, session, and connection inspection.

The exercise demonstrates practical skills relevant to Linux
administration, technical support, Network Operations Center
(NOC) operations, and infrastructure troubleshooting.

## Objectives

- Establish remote access to an Ubuntu Server virtual machine.
- Configure VirtualBox NAT port forwarding for SSH.
- Distinguish host-side and guest-side network endpoints.
- Verify SSH service availability and enablement.
- Inspect TCP listening sockets.
- Test host-side TCP connectivity.
- Investigate SSH connection refusal.
- Use verbose OpenSSH client diagnostics.
- Verify remote hostname and effective user identity.
- Inspect recorded local and remote login sessions.
- Examine SSH connection environment variables.
- Inspect TCP connection information.
- Operate simultaneous remote administrative sessions.
- Apply layered remote connectivity troubleshooting.
- Evaluate security considerations associated with SSH access.
- Distinguish successful connectivity from confirmed root cause resolution.

## Lab Environment

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 Pro |
| Guest operating system | Ubuntu Server 24.04 LTS |
| Virtualization platform | Oracle VirtualBox 7.2.14 |
| Virtual machine | Ubuntu-Server01 |
| Guest hostname | `ubuntu-server01` |
| Guest network adapter | `enp0s3` |
| VirtualBox network mode | NAT |
| Guest IPv4 configuration | DHCP |
| Observed guest IPv4 address | `10.0.2.15/24` |
| Default gateway | `10.0.2.2` |
| SSH server | OpenSSH Server |
| SSH client | OpenSSH Client |
| Command environment | Windows PowerShell |
| SSH service | `ssh.service` |
| Remote administration account | `labadmin` |
| Host forwarding address | `127.0.0.1` |
| Host forwarding port | TCP 2222 |
| Guest SSH port | TCP 22 |
| Exercise classification | Guided practical implementation |

The guest IPv4 address represents the DHCP-assigned address
observed during the documented exercise.

It should not be interpreted as a permanently assigned static
address.

## Technologies & Tools

| Technology or Tool | Application |
|---|---|
| OpenSSH Server | Remote Linux access |
| OpenSSH Client | SSH connection initiation |
| Oracle VirtualBox | Virtualized server environment |
| VirtualBox NAT | Guest network connectivity |
| NAT port forwarding | Host-to-guest SSH access |
| Windows PowerShell | Host-side command environment |
| `Test-NetConnection` | TCP connectivity testing |
| `systemctl` | SSH service verification |
| `ss` | Socket and connection inspection |
| `pgrep` | Process identification |
| `journalctl` | Service-related diagnostic logs |
| `hostname` | Remote system identification |
| `whoami` | Effective user identification |
| `who` | Recorded login session inspection |
| Shell environment variables | SSH endpoint inspection |
| `tail` | Live application log monitoring |

## Remote Administration Architecture

The Ubuntu Server virtual machine operated behind VirtualBox NAT.

The Windows host initiated SSH connections through a host-side
loopback forwarding endpoint.

VirtualBox forwarded matching TCP connections to the SSH
endpoint within the Ubuntu guest.

```mermaid
flowchart TD
    subgraph HOST["Windows 10 Pro Host"]
        A["OpenSSH Client through PowerShell"]
        B["Destination: 127.0.0.1:2222"]
        A --> B
    end

    C["VirtualBox NAT Port Forwarding"]

    subgraph GUEST["Ubuntu Server Guest"]
        D["Guest SSH Endpoint: 10.0.2.15:22"]
        E["OpenSSH Server"]
        F["Remote Shell: labadmin"]
        G["Observed Client: 10.0.2.2:51447"]

        D --> E
        E --> F
        G -.-> E
    end

    B --> C
    C --> D
```

The diagram represents the logical connection architecture
and approximate guest-observed client endpoint documented
during the exercise.

It is a conceptual reconstruction rather than a packet capture.

The host-side TCP port and guest-side TCP port serve
different purposes.

The SSH client connects to TCP port 2222 on the Windows host,
while the SSH server inside the virtual machine receives the
forwarded connection on TCP port 22.

The guest SSH service was not reconfigured to listen on
TCP port 2222 for this exercise.

## VirtualBox NAT Port Forwarding

### Port Forwarding Configuration

The documented forwarding configuration used the following
network endpoints.

| Setting | Value |
|---|---|
| Protocol | TCP |
| Host IP address | `127.0.0.1` |
| Host port | `2222` |
| Guest IP address | `10.0.2.15` |
| Guest port | `22` |

The configured host-side endpoint was:

```text
127.0.0.1:2222
```

The corresponding guest-side endpoint was:

```text
10.0.2.15:22
```

The forwarding rule provided a connection path from the
Windows host to the guest SSH endpoint.

### Host Loopback Binding

The address `127.0.0.1` belongs to the IPv4 loopback
address range.

A forwarding listener bound specifically to this address
restricts direct connections through that listener to the
host's local networking context.

This reduces direct network exposure compared with binding
the forwarding endpoint to external host interfaces or
all available IPv4 interfaces.

Loopback binding does not independently prevent access
through separately configured proxies, tunnels, or other
forwarding mechanisms.

It also does not establish comprehensive host or guest
security.

Other network adapters, forwarding rules, listening services,
and firewall configurations must be considered when evaluating
overall exposure.

### Guest Address Dependency

The forwarding configuration referenced the guest IPv4
address observed during the exercise.

Because the guest used DHCP, its address should not be
assumed to remain unchanged indefinitely.

If the guest address changes, an explicitly configured
forwarding destination may require review or adjustment.

No DHCP reservation or static guest address configuration
is claimed as part of this exercise.

### NAT Forwarding vs. SSH Configuration

VirtualBox NAT forwarding and OpenSSH server configuration
operate at different technical layers.

| Component | Function |
|---|---|
| VirtualBox NAT forwarding | Maps a host-side endpoint to a guest-side endpoint |
| OpenSSH server | Accepts and processes SSH connections |
| OpenSSH client | Initiates the SSH protocol connection |
| Authentication configuration | Determines permitted authentication behavior |
| Firewall configuration | Enforces applicable network traffic restrictions |

Changing the host forwarding port does not automatically
change the port on which the guest SSH service listens.

NAT forwarding is not a substitute for firewall enforcement,
authentication, or other security controls.

The relevant network and service configurations must remain
consistent with the intended connection path.

## SSH Service Verification

### Service Operational State

The SSH service was inspected using:

```bash
systemctl status ssh
```

The documented service state was active and running.

The command provides information about the systemd unit,
including its current state and available process details.

An active service state indicates that systemd considers
the service active at the inspected service-management layer.

It does not independently establish that the expected TCP
listener exists or that remote authentication will succeed.

### Service Activity Verification

The following command was also used:

```bash
systemctl is-active ssh
```

The documented result was:

```text
active
```

This established the active state of the SSH service at
the time of inspection.

### Service Enablement Verification

The SSH service enablement state was inspected using:

```bash
systemctl is-enabled ssh
```

The documented result was:

```text
enabled
```

The enabled state describes the unit-file enablement
configuration.

It indicates that applicable enablement relationships
have been established for the unit.

It does not independently guarantee successful service
startup during every subsequent boot.

### Service Verification Interpretation

| Verification | Purpose |
|---|---|
| `systemctl status ssh` | Inspect service state and available details |
| `systemctl is-active ssh` | Inspect current active state |
| `systemctl is-enabled ssh` | Inspect unit-file enablement state |
| Socket inspection | Verify the expected listening endpoint |
| SSH connection test | Verify functional remote connectivity |

These checks address different aspects of SSH availability.

Service state should be correlated with listener and
application-level verification.

## SSH Listener Verification

The guest's listening TCP sockets were inspected using:

```bash
sudo ss -tlnp | grep :22
```

### Command Breakdown

| Component | Purpose |
|---|---|
| `sudo` | Execute with authorized elevated privileges |
| `ss` | Inspect socket information |
| `-t` | Select TCP sockets |
| `-l` | Display listening sockets |
| `-n` | Display numerical addresses and ports |
| `-p` | Display associated process information when available |
| `grep :22` | Filter output containing the specified text |

The documented result identified a listening SSH endpoint
associated with TCP port 22.

The complete original socket output is not retained.

Exact listener addresses, socket identifiers, and associated
process details are therefore not reconstructed as captured
evidence.

### Text Filtering Limitation

The expression `grep :22` performs text-pattern matching.

It is not an exact socket-port filter and can also match
other output containing the same character sequence.

For example, TCP port 2222 could also match this pattern.

The relevant socket output must therefore be interpreted
rather than treating every matching line as definitive
proof of a TCP port 22 listener.

The following supplementary command provides a more
specific socket-level filter:

```bash
sudo ss -ltnp 'sport = :22'
```

This command selects listening TCP sockets matching local
port 22 and includes associated process information when
available.

It is provided as operational reference rather than an
additional executed procedure during the documented SSH
investigation.

### Listener Address Interpretation

The local address associated with a listening socket
affects which destination addresses can reach that socket.

The following examples are supplementary technical reference.

| Example Listener | Interpretation |
|---|---|
| `127.0.0.1:22` | IPv4 loopback-only listener |
| `10.0.2.15:22` | Listener bound to the specified guest IPv4 address |
| `0.0.0.0:22` | Listener bound to all local IPv4 addresses |
| `[::]:22` | IPv6 wildcard listener |

An IPv6 wildcard socket may also accept IPv4-mapped
connections depending on the applicable socket and
operating system configuration.

A wildcard listener does not independently establish
that the service is reachable from every external network.

Routing, NAT, firewall rules, and other access controls
can affect actual connectivity.

The exact original SSH listener binding was not retained
in the written lab record.

### Listener Verification Boundaries

A listening TCP socket establishes the presence of a
local listening endpoint at the time of inspection.

It does not independently establish:

- Successful VirtualBox NAT forwarding.
- Successful host-to-guest TCP connectivity.
- Successful SSH protocol negotiation.
- Successful authentication.
- Appropriate remote account authorization.
- Comprehensive network or firewall security.

## Initial SSH Connectivity Issue

### Reported Symptom

An initial attempt to establish an SSH connection from
the Windows host resulted in a connection refusal.

The intended connection path used the configured host
forwarding endpoint and guest SSH listener.

The complete original client error output is not retained.

The reported symptom is therefore described without
presenting a reconstructed terminal transcript.

### Connection Refusal Interpretation

A TCP connection refusal commonly indicates that the
connection attempt was actively rejected rather than
successfully established.

This can involve a TCP reset or an equivalent error
reported by the local networking stack.

No packet capture was performed to establish the exact
network-level behavior associated with the original refusal.

Potential causes can include:

- No listener at the targeted endpoint.
- Incorrect destination port.
- Incorrect forwarding configuration.
- An unavailable guest-side service.
- Active rejection by a firewall or network component.

These conditions represent possible diagnostic hypotheses.

None is established as the confirmed cause of the
documented initial connection refusal.

## Layered SSH Investigation

The investigation combined host-side and guest-side
diagnostics to evaluate the intended connection path.

### Step 1 — Verify Host-Side TCP Connectivity

The forwarding endpoint was tested from Windows PowerShell:

```powershell
Test-NetConnection 127.0.0.1 -Port 2222
```

The documented result included:

```text
TcpTestSucceeded : True
```

This represents the relevant result recorded in the written
lab documentation rather than a complete terminal export.

The successful test established that a TCP connection
could be made to the tested host-side endpoint at the
time of verification.

It did not independently establish successful forwarding
to the intended guest SSH service.

The test also did not verify SSH negotiation,
authentication, or remote system identity.

### Step 2 — Verify the Guest SSH Service

The SSH service was inspected inside Ubuntu:

```bash
systemctl is-active ssh
```

The documented result was:

```text
active
```

This established the service's active state during
the investigation.

### Step 3 — Verify the Guest TCP Listener

The listening TCP sockets were inspected:

```bash
sudo ss -tlnp | grep :22
```

The documented output identified the expected SSH listener.

This provided complementary evidence concerning the
guest-side service endpoint.

### Step 4 — Perform Verbose SSH Diagnostics

The SSH connection was retried using verbose client output:

```powershell
ssh -v -p 2222 labadmin@127.0.0.1
```

The connection succeeded.

The successful connection established functional SSH
connectivity through the intended forwarding endpoint.

### Step 5 — Verify the Remote Session

After establishing the remote connection, the accessed
environment was inspected using system, account, session,
and connection identification commands.

The detailed verification results are documented in the
following sections.

### Investigation Summary

| Diagnostic Layer | Verification | Documented Result |
|---|---|---|
| Host-side TCP endpoint | `Test-NetConnection` | Successful |
| Guest service state | `systemctl is-active ssh` | Active |
| Guest TCP listener | `ss` inspection | SSH listener identified |
| SSH protocol and authentication | Verbose SSH connection | Successful |
| Remote session | Hostname and user verification | Successful |

These checks established successful connectivity at
the time of the subsequent investigation.

They do not independently establish the exact cause
of the earlier connection refusal.

## Verbose SSH Client Diagnostics

The following command was used during the successful
connection attempt:

```powershell
ssh -v -p 2222 labadmin@127.0.0.1
```

### Command Breakdown

| Component | Purpose |
|---|---|
| `ssh` | Initiate an OpenSSH client connection |
| `-v` | Enable verbose diagnostic output |
| `-p 2222` | Select the destination TCP port |
| `labadmin` | Specify the remote login account |
| `127.0.0.1` | Specify the host-side forwarding address |

Verbose SSH output can provide diagnostic information
about different connection stages.

Depending on the client version and connection behavior,
these can include:

- Client configuration processing.
- Destination connection attempts.
- TCP connection establishment.
- SSH protocol negotiation.
- Cryptographic algorithm negotiation.
- Key exchange.
- Server host key processing.
- Authentication method selection.
- Authentication results.
- Session establishment.

The complete original verbose output is not retained.

Specific negotiated algorithms, host key fingerprints,
authentication methods, and protocol messages are not
presented as verified captured evidence.

### Supplementary Diagnostic Verbosity Levels

OpenSSH supports additional verbosity levels.

```powershell
ssh -vv -p 2222 labadmin@127.0.0.1
ssh -vvv -p 2222 labadmin@127.0.0.1
```

These supplementary commands can assist with investigating
connection negotiation and authentication failures.

Additional verbosity provides diagnostic information.

It does not itself repair SSH connectivity.

The successful connection following the verbose retry
does not establish that enabling verbosity resolved
the original issue.

## Root Cause Assessment

The initial SSH connection refusal was followed by
successful host-side TCP testing, guest service verification,
listener inspection, and a successful SSH connection.

No specific configuration correction or service restart
was documented as the action that resolved the initial
connection refusal.

The available evidence therefore establishes successful
subsequent connectivity but does not establish a confirmed
root cause for the original refusal.

### Documented Outcome

| Assessment | Result |
|---|---|
| Initial symptom | SSH connection refusal |
| Host-side TCP test | Successful during investigation |
| Guest SSH service | Active |
| Guest SSH listener | Identified |
| Subsequent SSH connection | Successful |
| Specific corrective configuration change | Not documented |
| Confirmed original root cause | Undetermined |
| Final operational result | Subsequent connectivity verified |

An observed recovery should not be presented as proof
that a particular corrective action was performed.

The successful operational result and unresolved original
cause are both retained in the documentation.

## Remote Session Verification

Successful SSH authentication and shell access were followed
by verification of the remote environment.

### Remote Hostname

The following command was executed:

```bash
hostname
```

The documented result was:

```text
ubuntu-server01
```

This confirmed that the accessed environment reported
the expected guest hostname.

A hostname is an operational identification attribute.

It is not a cryptographic substitute for verifying
the SSH server's host key.

### Remote User Identity

The effective user identity was inspected:

```bash
whoami
```

The documented result was:

```text
labadmin
```

This established that the remote shell was operating
under the expected effective user account.

It did not independently establish the complete set
of permissions or privileges available to that account.

### Remote Login Session Inspection

The following command was used:

```bash
who
```

The documented session information included:

| Terminal | Documented Session |
|---|---|
| `tty1` | Local console session |
| `pts/0` | Remote SSH terminal session |

The table represents the relevant session information
described in the written lab record.

It is not a complete verbatim command output.

The `who` command reports recorded login sessions using
available system login records.

It does not necessarily enumerate every process,
non-interactive SSH connection, or possible user session.

### Terminal Interpretation

A terminal such as `tty1` commonly represents a local
virtual console.

A terminal such as `pts/0` represents a pseudo-terminal
that may be allocated to an interactive SSH session
or another terminal-based application.

The pseudo-terminal identifier alone does not establish
that a session originated through SSH.

In this exercise, the known SSH connection and additional
session information supported the remote-session
interpretation.

## SSH Connection Environment Variables

OpenSSH provides environment variables that can assist
with identifying endpoints associated with a session.

### SSH_CONNECTION

The following command was executed within the remote
SSH session:

```bash
echo $SSH_CONNECTION
```

The original written record describes an approximate
connection value in the following format:

```text
10.0.2.2 51447 10.0.2.15 22
```

This represents approximate connection information
retained in the written lab documentation.

It is not presented as an independently captured
terminal transcript.

### Connection Field Interpretation

| Field | Approximate Recorded Value | Meaning |
|---|---|---|
| Client IP | `10.0.2.2` | Client-side address observed by the guest |
| Client port | `51447` | Guest-observed TCP source port |
| Server IP | `10.0.2.15` | Guest-side SSH endpoint address |
| Server port | `22` | Guest-side SSH destination port |

The `SSH_CONNECTION` variable normally contains four
space-separated values:

```text
client_ip client_port server_ip server_port
```

The approximate client-side source port was specific
to the observed connection.

It should not be interpreted as a permanently configured
SSH port or necessarily the original source port used
by the Windows client before NAT processing.

### SSH_CLIENT

The following command was also executed:

```bash
echo $SSH_CLIENT
```

The variable normally contains three space-separated
values:

```text
client_ip client_port server_port
```

The exact original output is not retained.

The command was used to examine connection information
associated with the remote SSH session.

### Supplementary Variable Inspection

Quoted variable expansion can preserve the variable's
string formatting and prevent shell word splitting
and pathname expansion.

```bash
printf '%s\n' "$SSH_CONNECTION"
printf '%s\n' "$SSH_CLIENT"
```

These commands are supplementary reference.

The original executed commands are retained separately
to preserve documentation accuracy.

### Environment Variable Limitations

SSH connection environment variables describe information
provided to the session environment.

They can assist with operational diagnostics but should
not be treated as independently authenticated forensic
records.

Environment variables may be modified within a shell
or affected by the execution context.

## NAT Endpoint Interpretation

The SSH client was initiated from the Windows host
using the loopback forwarding endpoint.

The Ubuntu guest observed the client-side address
associated with the VirtualBox NAT connection.

| Endpoint | Role |
|---|---|
| `127.0.0.1:2222` | Host-side forwarding destination |
| `10.0.2.2:51447` | Approximate client-side endpoint observed by the guest |
| `10.0.2.15:22` | Guest-side SSH server endpoint |

The observed client-side address inside the guest
does not necessarily identify the physical Windows
host's Ethernet or Wi-Fi interface address.

NAT processing can cause the guest to observe a
different source endpoint from the one used by the
original client application.

The approximate source port is connection-specific
and may differ between subsequent sessions.

These distinctions are important when interpreting
socket information, authentication logs, and connection
diagnostics in virtualized environments.

## Active TCP Connection Inspection

The guest's TCP socket information was inspected using:

```bash
ss -tn
```

### Command Breakdown

| Option | Purpose |
|---|---|
| `-t` | Select TCP sockets |
| `-n` | Display numerical addresses and ports |

The command was used to examine TCP connection information
associated with the remote administration exercise.

The complete original socket output is not retained.

The command does not exclusively filter sockets to the
established TCP state.

The displayed socket states and endpoints must be
interpreted individually.

### Supplementary Established Connection Filters

The following command specifically selects established
TCP connections:

```bash
ss -tn state established
```

An additional filter can restrict the results to
established connections using local TCP port 22:

```bash
ss -tn state established '( sport = :22 )'
```

These commands are supplementary diagnostic reference.

They are not presented as additional executed procedures
during the documented SSH exercise.

An established TCP connection alone does not establish
successful SSH authentication or the identity of the
remote user.

## Controlled SSH Service Troubleshooting

A separate guided service-management exercise involved
intentionally stopping and restoring the SSH service.

The operation was performed through the VirtualBox
console to retain local administrative access.

### Controlled Service Shutdown

The service was intentionally stopped:

```bash
sudo systemctl stop ssh
```

The service and process states were inspected:

```bash
systemctl status ssh
pgrep -a sshd
```

The documented results established an inactive SSH
service state.

The process inspection returned no matching `sshd`
processes at the time of verification.

This establishes the reported process-search result
rather than comprehensive proof that every possible
SSH-related process or socket was unavailable.

Associated service logs were reviewed:

```bash
journalctl -u ssh
journalctl -u ssh -n 10
```

The recorded journal activity indicated an orderly
service shutdown.

The known intentional stop established the administrative
context of the exercise.

Orderly shutdown messages alone would not independently
identify the account or process that initiated the stop.

### Service Restoration

The service was subsequently started:

```bash
sudo systemctl start ssh
```

The resulting state was inspected:

```bash
systemctl status ssh
pgrep -a sshd
journalctl -u ssh -n 5
```

The documented results established that the service
returned to an active running state and that a matching
SSH daemon process was present.

### Evidence Boundaries

The controlled service shutdown and restoration exercise
was separate from the initial SSH connection refusal.

The intentional shutdown must not be presented as the
confirmed cause of the earlier refusal.

The restoration checks established recovery at the
inspected service and process layers.

The available documentation does not independently
establish:

- Complete removal of SSH listening sockets during the stop.
- A failed remote connection during the controlled stop.
- An immediate successful remote connection after restoration.
- The exact SSH socket activation configuration.

Detailed implementation and process-management concepts
are documented in the related service-management file.

## SSH Socket Activation Considerations

Modern Ubuntu installations may use systemd socket
activation for OpenSSH, depending on the installed
package configuration and system state.

An active `ssh.socket` unit can maintain a listening
endpoint and activate `ssh.service` when an incoming
connection requires service activation.

Stopping `ssh.service` does not universally establish
that all SSH listening sockets have been removed.

A socket unit may remain active or reactivate the
associated service, depending on the applicable
configuration and unit relationships.

The documented exercise inspected the SSH service
and matching daemon processes.

The exact socket activation configuration during
the controlled shutdown was not independently
established.

### Supplementary Socket Inspection

The following commands can assist with investigating
SSH socket activation:

```bash
systemctl status ssh.socket
systemctl list-sockets --all
```

The service and socket unit definitions can also
be inspected:

```bash
systemctl cat ssh.service
systemctl cat ssh.socket
```

These commands are supplementary diagnostic reference.

No socket activation configuration change is claimed
as part of the documented exercise.

## Remote Administration Through SSH

After establishing remote connectivity, SSH provided
a command-line interface to the Ubuntu Server guest.

The remote administration environment supported
subsequent guided activities involving:

- Filesystem navigation.
- User and group administration.
- File and directory permission inspection.
- Process and service inspection.
- Package administration.
- Application log analysis.
- Scheduled-task administration.
- System resource inspection.

The remote session provided access according to the
authenticated account's applicable permissions.

Establishing an SSH session does not automatically
grant unrestricted administrative access.

Commands requiring elevated privileges remain subject
to the system's authorization configuration.

The detailed procedures are documented in their
corresponding administration files.

## Simultaneous SSH Sessions

Two simultaneous SSH sessions were used during the
application log monitoring exercise.

### Session 1 — Live Log Monitoring

From the support-lab directory, the application log
was monitored using:

```bash
tail -f logs/application.log
```

The command follows the opened file and displays
additional data as it becomes available.

If the file is rotated, renamed, or replaced,
additional handling may be required.

### Session 2 — Simulated Event Generation

A separate SSH session appended a simulated
application error:

```bash
echo "ERROR Web service health check failed" >> logs/application.log
```

The newly appended entry was observed in the first
SSH session.

This demonstrated the ability to maintain multiple
remote administrative sessions and observe changes
generated through a separate session.

The event was manually generated for controlled
diagnostic practice.

It was not evidence of an actual web service failure.

Detailed implementation and verification are documented
in the logging and log analysis file.

## SSH Troubleshooting Methodology

A structured SSH investigation should isolate failures
across the client, network path, forwarding configuration,
server listener, protocol negotiation, authentication,
and session establishment layers.

```mermaid
flowchart TD
    A["SSH Connection Failure"]
    B["Verify Destination and Forwarding Configuration"]
    C{"TCP Connectivity Successful?"}
    D["Inspect Network Path and NAT Forwarding"]
    E["Inspect Guest Service and Listener"]
    F["Perform Verbose SSH Diagnostics"]
    G{"Remote Session Established?"}
    H["Investigate Failed SSH Connection Stage"]
    I{"Cause Supported by Evidence?"}
    J["Perform Additional Diagnostics or Controlled Retest"]
    K["Apply Authorized Targeted Correction"]
    L["Retry SSH Connection"]
    M["Verify Remote Host and User"]
    N{"Original Cause Confirmed?"}
    O["Document Verified Cause and Actual Correction"]
    P["Document Successful Connectivity and Unresolved Cause"]

    A --> B
    B --> C
    C -->|No| D
    D --> E
    E --> I
    C -->|Yes| F
    F --> G
    G -->|No| H
    H --> E
    G -->|Yes| M
    I -->|No| J
    J --> B
    I -->|Yes| K
    K --> L
    L --> G
    M --> N
    N -->|Yes| O
    N -->|No| P
```

This diagram represents supplementary troubleshooting
methodology derived from the guided exercises.

It does not establish that every illustrated failure
condition was reproduced during the lab.

The workflow accommodates both evidence-supported
corrections and successful subsequent connectivity
without a confirmed original cause.

### Step 1 — Verify the Intended Destination

Confirm the expected:

- Destination address.
- Destination TCP port.
- Remote username.
- VirtualBox network mode.
- NAT forwarding configuration.
- Current guest IPv4 address.

The host forwarding port and guest SSH port must not
be confused.

### Step 2 — Test TCP Connectivity

Use the appropriate client-side connectivity tool:

```powershell
Test-NetConnection 127.0.0.1 -Port 2222
```

A failed TCP test indicates that further investigation
is required before successful SSH communication can
be established through that endpoint.

A successful test supports transport-layer connectivity
to the tested endpoint but does not replace SSH
protocol verification.

### Step 3 — Inspect Guest Network Configuration

When appropriate, inspect the guest's interface and
routing state.

Relevant considerations include:

- Interface operational state.
- Expected guest IP address.
- DHCP address changes.
- Address configuration persistence.
- NAT forwarding destination.
- Applicable network routes.
- Guest firewall configuration.

Detailed network deployment and configuration are
documented separately.

### Step 4 — Inspect Service and Listener State

Verify the SSH service:

```bash
systemctl status ssh
```

Inspect listening TCP sockets using the supplementary
exact-port filter:

```bash
sudo ss -ltnp 'sport = :22'
```

Evaluate the local listener address, port, and associated
process information when available.

Inspect socket activation configuration when service
and listener states appear inconsistent.

Service state and listener state provide related but
distinct diagnostic information.

### Step 5 — Inspect Relevant Logs

Review available SSH service journal entries.

Relevant log information may include:

- Service startup failures.
- Configuration-related errors.
- Authentication failures.
- Connection termination messages.
- Host key or permission-related errors.

Log availability depends on system configuration,
access permissions, and retention.

A log message should be correlated with the relevant
connection attempt before being identified as the
cause of the reported failure.

Depending on the system's logging configuration,
additional authentication messages may be available
through other logging sources.

### Step 6 — Perform Verbose Client Diagnostics

Use verbose SSH output to identify the stage at which
the connection succeeds or fails:

```powershell
ssh -v -p 2222 labadmin@127.0.0.1
```

Different failure stages require different diagnostic
approaches.

A transport failure should not automatically be
treated as an authentication failure.

Similarly, successful TCP connectivity does not
establish successful SSH authentication.

Unexpected server host key warnings require identity
verification rather than being bypassed to restore
connectivity.

### Step 7 — Verify the Remote Session

After successful connection establishment, verify
the expected environment:

```bash
hostname
whoami
who
echo $SSH_CONNECTION
```

These commands provide operational evidence about
the accessed system, user, and session.

Server host key verification remains a separate
security requirement.

### Step 8 — Document the Outcome

Record:

- The original reported symptom.
- Relevant network and service configuration.
- Diagnostic commands and observed results.
- Any confirmed root cause.
- Corrective actions actually performed.
- Final operational verification.
- Remaining uncertainties.

If the connection succeeds without a confirmed
cause or documented corrective change, record that
outcome accurately.

Do not invent a repair to complete an incident
report.

## Common SSH Failure Conditions

The following table provides supplementary diagnostic
reference.

These conditions are not presented as independently
reproduced failures during the documented SSH exercise.

| Potential Condition | Diagnostic Focus |
|---|---|
| Connection refused | Destination listener or active rejection |
| Connection timeout | Network path, filtering, or unavailable endpoint |
| Incorrect host forwarding port | VirtualBox NAT configuration |
| Incorrect guest destination | Guest address and forwarding configuration |
| Guest DHCP address change | Current address and forwarding destination |
| Inactive SSH service | Service state and journal |
| Missing TCP listener | Socket inspection and service configuration |
| Incorrect listener binding | Local listening addresses |
| Socket activation mismatch | SSH service and socket units |
| Host key verification failure | Trusted server identity |
| Authentication failure | Username, credentials, keys, and server policy |
| Incorrect key permissions | Client and server filesystem permissions |
| Algorithm negotiation failure | Client and server protocol compatibility |
| Session establishment failure | Authorization and session configuration |
| Unexpected disconnection | Network stability, service activity, and logs |

Each condition requires supporting evidence before
being identified as the cause of a specific incident.

## Supplementary Diagnostic Commands

The following commands extend the remote administration
and troubleshooting techniques addressed during the lab.

Unless otherwise identified, they are provided as
supplementary operational reference rather than additional
executed procedures during the documented SSH investigation.

### Guest Interface Inspection

```bash
ip -br addr
```

Displays a concise overview of network interfaces and
their assigned addresses.

This can assist with verifying that the current guest
address matches the forwarding configuration.

### Guest Routing Inspection

```bash
ip route
```

Normally displays routes from the main IPv4 routing table.

This command was used elsewhere in the Homelab 1
network configuration exercises.

It is included here as a related diagnostic technique
rather than an additional documented step during the
initial SSH refusal investigation.

The command does not enumerate every routing table
or policy-routing rule.

Supplementary routing inspection can include:

```bash
ip route show table all
ip rule show
```

These commands provide additional IPv4 routing table
and policy-routing information.

### Exact SSH Listener Inspection

```bash
sudo ss -ltnp 'sport = :22'
```

Displays listening TCP sockets matching local port 22.

Associated process information is included when
available to the invoking user.

### SSH Service Journal

```bash
journalctl -u ssh -b -n 30 --no-pager
```

Displays up to thirty matching journal entries associated
with the SSH service during the current boot.

### Live SSH Journal Monitoring

```bash
journalctl -u ssh -f
```

Follows newly available journal entries associated
with the SSH service.

This can assist with correlating a controlled connection
attempt with relevant server-side activity.

### SSH Daemon Process Inspection

```bash
pgrep -a -x sshd
```

Displays matching processes whose process name exactly
matches `sshd`, together with their command lines.

The result is limited to processes matching that
specific name at the time of inspection.

Depending on the OpenSSH version, related processes
may use different process names.

Process inspection does not replace socket or
application-level verification.

### SSH Service Properties

```bash
systemctl show ssh -p ActiveState -p SubState -p MainPID
```

Displays selected systemd properties associated
with the SSH service.

These properties can assist with evaluating service
state and the recorded main process identifier.

### SSH Configuration Syntax Validation

```bash
sudo sshd -t
```

Tests the SSH daemon configuration and performs
applicable configuration and host key sanity checks.

Successful validation does not independently establish:

- Successful remote connectivity.
- Appropriate authentication policy.
- Correct NAT forwarding.
- Appropriate firewall restrictions.
- Comprehensive SSH configuration security.

Configuration syntax validation is one component of
a broader change verification process.

### Effective SSH Configuration Inspection

```bash
sudo sshd -T
```

Displays the effective SSH daemon configuration
for the evaluated context.

Conditional `Match` rules may require additional
connection-specific parameters.

The `-C` option allows connection attributes to be
supplied when evaluating applicable conditional
configuration.

For example:

```bash
sudo sshd -T -C user=labadmin,addr=10.0.2.2,host=client.example
```

The hostname in this example is illustrative and does
not represent a verified hostname from the lab.

The supplied attributes should correspond to the
connection context being investigated.

Additional attributes, such as the local address
or local port, may be relevant depending on the
configured `Match` conditions.

The output should not be assumed to represent every
possible client or authentication context.

### SSH Client Configuration Inspection

From Windows PowerShell:

```powershell
ssh -G -p 2222 labadmin@127.0.0.1
```

Displays the evaluated OpenSSH client configuration
for the specified destination.

The command does not establish a remote connection.

It can assist with identifying unexpected client-side
configuration values.

### Remote Account Context

```bash
id
```

Displays user and group identity information for
the current process context.

This command was used elsewhere in Homelab 1 during
user and group administration.

It can complement `whoami` when investigating remote
account permissions.

It is not presented as an additional documented
verification step during the initial SSH investigation.

### Current Terminal Identification

```bash
tty
```

Displays the terminal associated with standard input,
when standard input is connected to a terminal.

A non-interactive SSH command may not have an
allocated pseudo-terminal.

### Guest Firewall Inspection

```bash
sudo ufw status verbose
```

Displays UFW status and available rule information
when UFW is installed.

An inactive UFW status does not independently establish
that no other packet-filtering rules exist.

No firewall configuration change is claimed as part
of the documented SSH connectivity exercise.

## SSH Security Considerations

The following security considerations provide
supplementary operational guidance.

They are not presented as additional security controls
implemented during the documented exercise.

### Confidentiality

SSH provides cryptographic protection for data in transit
after successful protocol and cryptographic negotiation.

Appropriate server identity verification is important
for establishing that the encrypted connection reaches
the intended server.

SSH encryption does not automatically protect:

- Files stored on the client or server.
- Data accessed through a compromised endpoint.
- Unprotected local authentication material.
- Sensitive information written to diagnostic logs.
- Data exposed outside the encrypted SSH channel.

Sensitive SSH-related information can include:

- Passwords.
- Private authentication keys.
- Authentication tokens.
- Internal network addresses.
- User account information.
- Local authentication key paths.
- SSH configuration details.
- Session and authentication logs.
- Verbose diagnostic output.

Private authentication keys and authentication secrets
must not be included in public portfolio documentation.

Verbose client output should be reviewed before sharing.

Even when passwords or private key contents are absent,
diagnostic output may disclose usernames, internal
addresses, local paths, and configuration information.

The documented addresses and account names in this
exercise represent the controlled lab environment.

### Integrity

#### Server Identity Verification

SSH server host keys provide a mechanism for verifying
the identity of the remote SSH server.

Host key fingerprints should be verified through a
trusted independent source when establishing trust
or investigating an unexpected host key change.

Potential legitimate explanations for a changed host
key include:

- Server reinstallation.
- Authorized host key rotation.
- Connection to a different virtual machine.
- Changes to the forwarding destination.

An unexpected host key can also indicate an unintended
or untrusted endpoint.

Host key warnings should not be bypassed merely to
restore connectivity.

Existing `known_hosts` entries should not be blindly
removed to suppress an identity verification warning.

Any update to a trusted host key record should follow
verification of the replacement server identity.

The original lab record does not retain a complete
host key verification transcript.

No independent fingerprint validation procedure is
claimed as completed during this exercise.

#### Public Key Authentication

OpenSSH supports public key authentication.

A client can demonstrate possession of a corresponding
private key through cryptographic signing without
transmitting that private key to the SSH server.

The server evaluates whether the authentication key
is authorized for the requested account.

Server host keys and user authentication keys serve
different security purposes.

| Key Type | Purpose |
|---|---|
| Server host key | Establish server identity |
| User authentication key | Authenticate the requesting user |

Operational considerations include:

- Protect private keys against unauthorized access.
- Apply appropriate key ownership and permissions.
- Consider passphrase protection for private keys.
- Protect server-side authorized key files.
- Restrict unauthorized changes to authentication files.
- Remove obsolete or unauthorized authentication keys.
- Verify server identity before authentication.

The exact authentication method used during the
documented successful connection is not independently
established by the retained connection summary.

Successful authentication alone does not identify
which authentication method was used.

No additional key generation or authentication
configuration procedure is claimed within this document.

#### Authentication Policy

SSH authentication behavior depends on the server's
effective configuration.

Relevant considerations include:

- Password authentication.
- Public key authentication.
- Keyboard-interactive authentication.
- Root login policy.
- Permitted users and groups.
- Authentication attempt limits.
- Conditional configuration rules.

Authentication restrictions should reflect operational
requirements and least-privilege principles.

Disabling an authentication method without confirming
that an authorized alternative works can result in
administrative lockout.

No comprehensive SSH authentication hardening policy
is claimed as implemented during this exercise.

#### Configuration Integrity

SSH configuration and authentication resources should
be protected against unauthorized modification.

Important practices include:

- Preserve existing configuration before significant changes.
- Review proposed configuration changes.
- Validate configuration syntax before activation.
- Verify effective configuration where appropriate.
- Protect authentication files and their parent directories.
- Preserve relevant diagnostic logs.
- Apply least-privilege administration.
- Avoid unsupported root cause conclusions.

Configuration syntax validation does not establish
that the configuration is secure or operationally
appropriate.

A successful SSH connection does not independently
establish that every security setting is correctly
configured.

### Availability

SSH availability depends on multiple components.

These include:

- Host and virtual machine availability.
- VirtualBox NAT forwarding.
- Guest interface configuration.
- Guest address consistency.
- SSH service or socket availability.
- Authentication dependencies.
- System resource availability.
- Applicable network access controls.

Administrative changes can unintentionally interrupt
remote access.

Maintaining an authorized alternative management path,
such as the VirtualBox console, can reduce the risk
of losing administrative access during troubleshooting.

The controlled SSH service shutdown was performed
through the local virtual machine console.

This preserved a separate management path for
service restoration.

#### Service Reload vs. Restart

A service reload and a service restart represent
different administrative operations.

A reload requests that a running service reload its
configuration when the unit and service support
that operation.

A restart stops and starts the service through
systemd.

The effects on existing SSH sessions depend on the
service implementation, process relationships, and
systemd unit configuration.

Neither operation should be assumed to be universally
non-disruptive.

When modifying SSH configuration, the appropriate
operation should be selected according to the installed
service configuration and operational requirements.

#### Supplementary Safe Change Workflow

A controlled SSH configuration change should include:

1. Confirm authorized administrative access.
2. Preserve the existing configuration.
3. Maintain an alternative management path.
4. Apply the intended configuration change.
5. Validate the SSH daemon configuration.
6. Review effective configuration where appropriate.
7. Reload or restart the service as required.
8. Verify the expected service and listener states.
9. Establish a new authorized SSH connection.
10. Verify the expected remote account and access.
11. Close the previous session only after successful verification.
12. Document the change and applicable recovery procedure.

If verification fails, the existing administrative
session or alternative management path can assist
with investigation and recovery.

This workflow represents supplementary guidance.

It is not presented as a completed SSH configuration
hardening or rollback exercise.

#### DHCP and Forwarding Availability

The guest address was assigned through DHCP.

A change to the guest address can affect connectivity
when the forwarding rule references an explicitly
configured destination address.

The current guest address and forwarding destination
should be verified when investigating unexpected
connectivity failures.

No additional address reservation or static addressing
procedure is claimed here.

### Network Exposure

The documented forwarding endpoint was bound to
the host's IPv4 loopback address.

This limited direct exposure through that specific
forwarding listener compared with binding it to
external host interfaces.

Using TCP port 2222 instead of the standard SSH
port does not provide meaningful authentication
protection by itself.

A non-default forwarding port is not a substitute for:

- Strong authentication.
- Trusted server identity verification.
- Appropriate access controls.
- Firewall restrictions.
- Security updates.
- Monitoring and logging.

The lab did not establish that the guest was exposed
to the public internet.

It also did not perform a comprehensive external
network exposure assessment.

## Verification Summary

| Verification Area | Documented Result |
|---|---|
| VirtualBox NAT networking | Configured |
| Host forwarding endpoint | `127.0.0.1:2222` |
| Guest SSH endpoint | `10.0.2.15:22` |
| Guest address configuration | DHCP |
| SSH service state | Active |
| SSH service enablement | Enabled |
| Guest SSH listener | Identified |
| Initial connection refusal | Investigated |
| Host-side TCP connectivity | Successful during investigation |
| Verbose SSH connection | Successful |
| Remote hostname | `ubuntu-server01` |
| Remote effective user | `labadmin` |
| Local and remote session inspection | Completed |
| SSH connection environment inspection | Completed |
| TCP socket inspection | Completed |
| Simultaneous SSH sessions | Demonstrated |
| Live simulated log observation | Verified |
| Controlled SSH service restoration | Verified at service and process layers |
| Original connection refusal root cause | Undetermined |
| Exact authentication method | Not independently established |
| Exact socket activation configuration | Not independently established |

These results reflect the written guided lab
implementation and verification records.

## Technical Skills Demonstrated

### Remote Linux Administration

- OpenSSH client operation
- Remote shell access
- Windows PowerShell-based administration
- Remote hostname verification
- Remote effective user verification
- Login session inspection
- Simultaneous SSH session operation

### Network Connectivity

- VirtualBox NAT port forwarding
- Host and guest endpoint differentiation
- TCP connectivity testing
- TCP listener inspection
- TCP connection inspection
- NAT endpoint interpretation
- Transport and application-layer differentiation

### Service Troubleshooting

- SSH service state verification
- Service enablement inspection
- SSH daemon process inspection
- Controlled service shutdown and restoration
- Service journal inspection
- Verbose SSH diagnostics

### Diagnostic Reasoning

- Layered connectivity troubleshooting
- Connection refusal investigation
- Configuration and operational state correlation
- Functional remote access verification
- Recognition of evidence limitations
- Accurate root cause documentation
- Distinction between observed recovery and confirmed repair

## Professional Relevance

The techniques practiced are relevant to responsibilities
commonly associated with:

- Linux Support Technician
- Linux Support Engineer
- Technical Support Engineer
- Network Operations Center (NOC) Technician
- Application Support Analyst
- Linux Web Hosting Support
- IT Infrastructure Support
- Junior Linux System Administrator

Remote administration is a foundational capability
for maintaining Linux servers, investigating service
failures, inspecting system resources, and performing
authorized configuration changes.

The exercise emphasizes verifying remote access across
multiple technical layers rather than relying solely
on service status or basic network connectivity.

It also demonstrates the importance of maintaining
an alternative administrative access path during
service troubleshooting.

## Documentation & Evidence

This document is based on the written Homelab 1
implementation and troubleshooting records.

Relevant primary lab document sections include:

- Sections 2 and 5–7 — Virtual machine networking,
  interface configuration, and connectivity verification.
- Sections 14–21 — SSH service management, controlled
  shutdown, restoration, and journal inspection.
- Sections 22–25 — NAT port forwarding, SSH connectivity
  investigation, and remote session verification.
- Section 47 — Simultaneous SSH sessions and live
  application log monitoring.
- Section 55 — Summarized guided troubleshooting activities.
- Sections 56–58 — Lab environment, technical skills,
  and troubleshooting methodology.

The documented commands and configuration values
represent the retained written lab information.

The Mermaid diagrams represent reconstructed technical
relationships and conceptual troubleshooting workflows.

Approximate SSH connection information is explicitly
distinguished from verbatim captured output.

Dedicated screenshots, complete verbose SSH transcripts,
and complete socket output are not available for this
exercise.

Commands executed elsewhere in Homelab 1 are identified
separately from supplementary diagnostic examples.

Supplementary security recommendations are distinguished
from documented hands-on activities.

Verification statements reflect the written lab results
rather than independently reproduced command output.

## Lab Scope & Limitations

The exercise was completed within a controlled
Ubuntu Server virtual machine.

It represents guided remote administration and
connectivity troubleshooting rather than professional
production infrastructure experience.

The documented implementation established SSH access
through VirtualBox NAT port forwarding.

The initial connection refusal was investigated and
successful subsequent connectivity was observed.

The original cause of that refusal was not conclusively
established.

The following activities are not claimed as completed
implementations within this document:

- Production SSH infrastructure deployment.
- Public internet SSH exposure.
- Comprehensive SSH security hardening.
- Enterprise authentication integration.
- Centralized SSH access management.
- SSH certificate authority deployment.
- Bastion host implementation.
- Multi-factor SSH authentication.
- Comprehensive firewall validation.
- Automated SSH intrusion prevention.
- SSH socket activation reconfiguration.
- SSH cryptographic algorithm hardening.
- Independent penetration testing.
- Automated remote server management.
- SSH configuration rollback testing.
- Independent server fingerprint validation.

Public key authentication is included as supplementary
technical context.

Specific key authentication procedures and secure file
transfer implementations are not claimed without
supporting documentation.

These activities represent potential extensions beyond
the practical scope established in this document.

## Final Status

The guided SSH configuration and remote administration
exercise was completed successfully.

Remote access to the Ubuntu Server virtual machine was
established through the configured VirtualBox NAT
forwarding endpoint.

The resulting SSH session was verified through remote
hostname, effective user identity, session, and
connection information inspection.

The initial connection refusal was investigated through
layered diagnostics, and successful subsequent
connectivity was confirmed.

The exact original cause remains undetermined.

The completed exercise provides a foundation for
remote Linux administration, infrastructure support,
network troubleshooting, application support, and
subsequent homelab implementations.

---

## Related Documentation

- [Virtual Machine Deployment](../01-server-deployment/virtual-machine-deployment.md)
- [Virtualization Troubleshooting](../01-server-deployment/virtualization-troubleshooting.md)
- [Network Configuration](../01-server-deployment/network-configuration.md)
- [System Baseline](../01-server-deployment/system-baseline.md)
- [Process & Service Management](../02-system-administration/process-and-service-management.md)
- [Users, Groups & Permissions](../02-system-administration/users-groups-and-permissions.md)
- [Logging & Log Analysis](../02-system-administration/logging-and-log-analysis.md)
- [Scheduled Task Administration](../02-system-administration/scheduled-task-administration.md)
