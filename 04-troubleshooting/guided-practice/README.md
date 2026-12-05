# Guided Linux Troubleshooting Practice

## Overview

This section documents the guided troubleshooting exercises associated with the Ubuntu Server & Remote Administration homelab.

The exercises cover Linux network connectivity, remote administration, service management, process performance, access control, filesystem administration, and historical incident investigation.

The guided practice material establishes structured troubleshooting techniques for identifying technical faults, interpreting diagnostic evidence, selecting targeted corrective actions, and verifying affected functionality.

These exercises provide foundational preparation for the six independently completed troubleshooting tickets documented in the [Completed Incidents](../completed-incidents/) section.

## Practice Objectives

- Develop structured Linux troubleshooting methodology.
- Identify infrastructure and application availability faults.
- Distinguish network, service, authentication, authorization, and storage failures.
- Interpret current system state and historical diagnostic evidence.
- Establish and test probable technical causes.
- Select targeted corrective actions.
- Verify the originally affected functionality.
- Recognize operational security and availability considerations.
- Apply foundational troubleshooting techniques to independent incidents.

## Lab Environment

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 Pro |
| Guest operating system | Ubuntu Server 24.04 LTS |
| Virtualization platform | Oracle VirtualBox |
| Virtual machine | Ubuntu-Server01 |
| Guest hostname | `ubuntu-server01` |
| Network adapter | VirtualBox NAT |
| Linux network interface | `enp0s3` |
| Observed guest IPv4 address | `10.0.2.15/24` |
| Virtual NAT gateway | `10.0.2.2` |
| Administrative account | `labadmin` |
| Practice user account | `junior1` |
| Practice support group | `support` |
| Remote administration | OpenSSH |
| Guest SSH port | TCP/22 |
| Host SSH forwarding endpoint | `127.0.0.1:2222` |
| Service manager | systemd |
| Task scheduler | cron |
| Practice configuration file | `/opt/practice/app.conf` |
| Practice storage image | `/tmp/storage-lab.img` |
| Practice filesystem | ext4 |
| Practice mount location | `/mnt/storage-lab` |

The addressing information represents the observed homelab configuration rather than a guarantee of permanent DHCP assignments.

The practice configuration file and storage environment are specific to the guided exercises and are distinct from resources used in the independent troubleshooting tickets.

## Guided Practice Coverage

| Practice Category | Scenarios |
|---|---:|
| SSH Troubleshooting | 3 |
| Network Connectivity Troubleshooting | 5 |
| Services, Processes & systemd Troubleshooting | 4 |
| Users, Groups & Permissions Troubleshooting | 3 |
| Storage & Filesystem Troubleshooting | 3 |
| Logs & Incident Investigation | 3 |
| **Total** | **21** |

The scenario count represents the exercises documented in the original guided practice material.

The 21 guided scenarios are not classified as additional independently completed incident tickets.

## Documentation Classification

This overview consolidates the original guided practice document while preserving its technical organization and troubleshooting methodology.

The documentation includes:

- Source-derived scenario descriptions.
- Diagnostic commands.
- Controlled fault-replication procedures.
- Corrective action techniques.
- Expected verification results.
- Conceptual troubleshooting diagrams.
- Supplementary technical explanations.
- Operational security and recovery considerations.

Commands and expected results describe the guided procedures unless explicitly identified as findings from an independent ticket.

The inclusion of a command does not independently establish that every documented procedure was executed or that its complete terminal output was retained.

Disruptive replication procedures are intended exclusively for authorized, controlled lab environments.

---

## 1. SSH Troubleshooting

### Objective

Identify remote administration failures by distinguishing network connectivity, TCP reachability, SSH listener availability, service state, protocol negotiation, authentication, and account authorization.

### Guided Scenarios

| Scenario | Technical Focus |
|---|---|
| SSH service/socket inactive | Service, socket, listener, and process availability |
| Wrong SSH port | TCP reachability and client configuration |
| Authentication failure | Credentials, accounts, keys, and access policy |

### Scenario 1.1 — SSH Service/Socket Inactive

#### Reported Symptom

SSH connectivity fails because the expected SSH service and socket are inactive.

#### Diagnostic Commands

```bash
systemctl is-active ssh
systemctl is-active ssh.socket
sudo ss -tlnp | grep ':22'
pgrep -a sshd
```

#### Diagnostic Interpretation

The guided investigation correlates:

- SSH service state.
- SSH socket state.
- TCP/22 listener availability.
- SSH process availability.

Inactive service and socket states, together with the absence of the expected listener and SSH process, support the conclusion that the expected SSH server is unavailable to accept connections.

#### Documented Corrective Action

```bash
sudo systemctl start ssh.socket
sudo systemctl start ssh
```

The corrective action reflects the service and socket configuration used in the guided environment.

Not every OpenSSH deployment requires both units to remain active simultaneously.

Socket activation may allow systemd to manage the listening socket and activate the SSH service when required.

#### Expected Verification

- Appropriate SSH service and socket state.
- Expected listener availability.
- Relevant SSH process state.
- Successful remote login.

The original guided exercise requires functional SSH verification rather than relying exclusively on systemd state.

### Scenario 1.2 — Wrong SSH Port

#### Reported Symptom

SSH connectivity fails even though the server and expected SSH service are operational.

#### Diagnostic Commands

From Windows PowerShell:

```powershell
Test-NetConnection 127.0.0.1 -Port 2222
```

The guided exercise compares the known correct destination port with the suspected incorrect port.

#### Diagnostic Interpretation

| Finding | Investigation Direction |
|---|---|
| Correct port succeeds, incorrect port fails | Destination port and client configuration |
| Both ports fail | Network path, NAT, firewall, listener, or server availability |
| TCP succeeds but SSH negotiation fails | Protocol or service configuration |
| SSH negotiation succeeds but authentication fails | Credentials, account, or access policy |

A successful TCP connection establishes connectivity to the tested endpoint.

It does not independently establish the identity of the listening application or successful SSH authentication.

Connection refusal, connection timeout, and authentication rejection represent different diagnostic conditions.

#### Documented Corrective Action

Correct the SSH destination port or relevant client configuration.

The following command illustrates the expected administrative connection through the lab's configured NAT forwarding endpoint:

```powershell
ssh -p 2222 labadmin@127.0.0.1
```

#### Expected Verification

Retest the correct TCP endpoint and establish an actual SSH session.

### Scenario 1.3 — Authentication Failure

#### Reported Symptom

SSH reaches the server, but authentication fails with an error such as:

```text
Permission denied
```

#### Diagnostic Commands

From Windows PowerShell:

```powershell
Test-NetConnection 127.0.0.1 -Port 2222
```

From Ubuntu Server:

```bash
systemctl is-active ssh
sudo ss -tlnp | grep ':22'
id junior1
```

The account-specific `id junior1` command illustrates the original guided user-inspection procedure.

#### Diagnostic Interpretation

When the connection reaches the expected SSH server and authentication fails, investigate the authentication and authorization layers rather than immediately changing network configuration.

Potential investigation areas include:

- Incorrect username.
- Incorrect password.
- Incorrect or unavailable SSH key.
- Account restrictions.
- Authentication policy.
- Access authorization configuration.

An existing user account does not independently establish authorization to connect through SSH.

#### Documented Corrective Action

Correct the identified authentication or authorization problem without weakening unrelated access controls.

#### Expected Verification

Establish an actual SSH login using the intended account.

Authentication log investigation is covered in Scenario 6.1.

### SSH Diagnostic Considerations

The original listener inspection uses a text-based filter:

```bash
sudo ss -tlnp | grep ':22'
```

The filter can match text other than an exact local TCP/22 port.

A more specific supplementary diagnostic command is:

```bash
sudo ss -ltnp 'sport = :22'
```

The original process inspection uses:

```bash
pgrep -a sshd
```

The `-a` option displays matching process identifiers and command lines. It does not change the matching operation to full command-line matching.

The host-side TCP/2222 endpoint and guest-side TCP/22 listener represent different components of the VirtualBox NAT forwarding path.

Successful remote administration depends on the relevant network path, forwarding configuration, listener, SSH negotiation, authentication, and authorization.

### Relationship to Independent Troubleshooting

The service and socket investigation techniques directly reinforce the SSH portion of INC-004.

INC-004 documented inactive SSH service and socket states, no SSH daemon process, and no TCP/22 listener.

The independent ticket restored the affected service and socket and verified an actual remote login from Windows.

The guided wrong-port and authentication-failure scenarios are separate exercises.

An incorrect destination port or authentication failure was not established as the root cause of INC-004.

### Related Documentation

- [SSH Configuration & Troubleshooting](../../03-remote-administration/ssh-configuration-and-troubleshooting.md)
- [Process & Service Management](../../02-system-administration/process-and-service-management.md)
- [INC-004 — Multi-Fault SSH & Shared File Incident](../completed-incidents/INC-004-ssh-and-shared-file-failure.md)

---

## 2. Network Connectivity Troubleshooting

### Objective

Identify network connectivity failures through structured inspection of interface state, IPv4 addressing, routing, local and remote reachability, and DNS resolution.

### Guided Scenarios

| Scenario | Technical Focus |
|---|---|
| Network interface down | Interface availability |
| Missing IPv4 address | Address assignment and network configuration |
| Missing default route | Routing and remote network reachability |
| DNS resolution failure | Resolver configuration and name resolution |
| NOC-style network incident | Structured network fault isolation |

### Scenario 2.1 — Network Interface Down

#### Reported Symptom

The server cannot communicate through the affected network interface or accept expected remote connections.

#### Diagnostic Commands

```bash
ip link show enp0s3
ip addr show enp0s3
ping -c 4 8.8.8.8
```

#### Controlled Fault Replication

```bash
sudo ip link set enp0s3 down
```

This operation can interrupt network connectivity and remote administration.

An available VirtualBox console or equivalent recovery path is required before performing the exercise.

#### Documented Corrective Action

```bash
sudo ip link set enp0s3 up
```

Administrative interface activation does not independently guarantee operational carrier, valid addressing, or immediate DHCP recovery.

#### Expected Verification

```bash
ip link show enp0s3
ip addr show enp0s3
ping -c 4 8.8.8.8
```

Retest the originally affected service, such as SSH.

### Scenario 2.2 — Missing IPv4 Address

#### Reported Symptom

The network interface is administratively up, but the expected IPv4 address is unavailable.

#### Diagnostic Commands

```bash
ip link show enp0s3
ip -4 addr show enp0s3
ip route
ping -c 4 8.8.8.8
```

#### Controlled Fault Replication

```bash
sudo ip -4 addr flush dev enp0s3
```

The command removes applicable IPv4 addresses from the specified interface.

It does not necessarily remove IPv6 addresses or disable every possible form of network connectivity.

#### Documented Corrective Action

```bash
sudo netplan apply
```

The command applies the available Netplan configuration.

Successful recovery depends on valid configuration and the associated networking backend.

#### Expected Verification

```bash
ip -4 addr show enp0s3
ip route
ping -c 4 8.8.8.8
```

Verify restored IPv4 configuration, appropriate routing, and the originally affected functionality.

### Scenario 2.3 — Missing Default Route

#### Reported Symptom

The server has an active network interface and valid IPv4 configuration.

Local network communication works, but remote destinations are unavailable.

#### Diagnostic Commands

```bash
ip link show enp0s3
ip -4 addr show enp0s3
ip route
ping -c 4 10.0.2.2
ping -c 4 8.8.8.8
```

#### Network Context

| Component | Address |
|---|---|
| Server IPv4 address | `10.0.2.15/24` |
| Local subnet | `10.0.2.0/24` |
| Virtual NAT gateway | `10.0.2.2` |
| External test destination | `8.8.8.8` |

The server can communicate with an on-link destination using its connected subnet route without requiring a default route.

Remote destinations require an applicable route.

A default route is normally used when no more-specific applicable route exists.

Removing the default route does not necessarily prevent access to every remote destination if other applicable routes remain available.

#### Controlled Fault Replication

```bash
sudo ip route del default via 10.0.2.2
```

#### Documented Corrective Action

```bash
sudo ip route add default via 10.0.2.2 dev enp0s3
```

This is a runtime routing correction.

It does not independently establish persistent routing configuration across a reboot or network configuration reload.

#### Expected Verification

```bash
ip route
ping -c 4 10.0.2.2
ping -c 4 8.8.8.8
```

Gateway reachability and external IP reachability are separate verification conditions.

The originally affected service should also be retested when applicable.

### Scenario 2.4 — DNS Resolution Failure

#### Reported Symptom

The server can reach external IP addresses but cannot access expected resources by hostname.

#### Diagnostic Commands

```bash
ping -c 4 8.8.8.8
ping -c 4 google.com
resolvectl status
resolvectl query google.com
```

A hostname-based ping involves both name resolution and ICMP communication with the resolved destination.

A failed hostname-based ping does not independently establish a DNS failure.

The resolver query provides more specific name-resolution evidence through the configured resolution mechanisms.

#### Controlled Fault Replication

```bash
sudo resolvectl dns enp0s3 192.0.2.1
sudo resolvectl flush-caches
resolvectl status
```

The address `192.0.2.1` belongs to the TEST-NET-1 documentation range.

It was used as the invalid or unreachable DNS destination in the guided exercise.

A documentation address is not inherently guaranteed to be unreachable in every possible network configuration.

#### Documented Corrective Action

```bash
sudo resolvectl revert enp0s3
```

The original guided document records that applying Netplan did not remove the manual resolver override in this exercise.

The runtime override was removed using `resolvectl revert`.

This demonstrates the distinction between persistent network configuration and temporary resolver settings.

The revert operation may reset additional per-interface resolver settings, not exclusively the manually configured DNS server.

#### Expected Verification

```bash
resolvectl status
ping -c 4 8.8.8.8
ping -c 4 google.com
resolvectl query google.com
```

Verify restored name resolution and the required network connectivity.

### Scenario 2.5 — NOC-Style Network Incident

#### Reported Symptom

The server cannot access resources outside its local network.

The guided incident combines the preceding network troubleshooting techniques into a structured fault-isolation workflow.

#### Source-Derived Diagnostic Commands

```bash
ip link show enp0s3
ip -4 addr show enp0s3
ip route
ping -c 4 10.0.2.2
ping -c 4 8.8.8.8
```

#### Diagnostic Interpretation

| Finding | Interpretation |
|---|---|
| Interface up | Basic administrative interface availability |
| Expected IPv4 address present | Basic IPv4 addressing established |
| Local gateway reachable | Tested local communication working |
| External IP unreachable | Investigate routing, gateway, filtering, or upstream path |

The presence of a default route does not independently establish that its gateway or upstream path is operational.

The investigation should use each diagnostic result to narrow the probable failure domain rather than immediately restarting networking or changing configuration.

If external IP connectivity works but hostname-based access fails, the DNS investigation from Scenario 2.4 becomes relevant.

#### Expected Verification

```bash
ip route
ping -c 4 10.0.2.2
ping -c 4 8.8.8.8
```

Verify the originally affected application or service after correcting the identified fault.

### Network Troubleshooting Decision Tree

```mermaid
flowchart TD
    A["Reported Network Connectivity Failure"]
    B["Inspect Interface and Link State"]
    C{"Required Interface Available?"}
    D["Investigate Interface or Link Configuration"]
    E["Inspect IPv4 Configuration"]
    F{"Required Address Available?"}
    G["Investigate DHCP or Address Configuration"]
    H["Inspect Route to Destination"]
    I{"Applicable Route Available?"}
    J["Investigate Routing Configuration"]
    K["Test Relevant Local Path"]
    L{"Required Local Path Working?"}
    M["Investigate Local Network Path"]
    N["Test External Reachability"]
    O{"Required External Path Working?"}
    P["Investigate Gateway, Upstream Path or Filtering"]
    Q{"Name Resolution Required?"}
    R["Test Name Resolution"]
    S{"Name Resolution Working?"}
    T["Investigate Resolver Configuration"]
    U["Test Originally Affected Service"]
    V{"Original Function Working?"}
    W["Investigate Remaining Dependencies"]
    X["Document Verified Functionality"]
    Y{"Cause Established and Correction Authorized?"}
    Z["Apply Targeted Correction"]
    AA["Collect Additional Evidence or Escalate"]

    A --> B
    B --> C
    C -->|No| D
    C -->|Yes| E
    E --> F
    F -->|No| G
    F -->|Yes| H
    H --> I
    I -->|No| J
    I -->|Yes| K
    K --> L
    L -->|No| M
    L -->|Yes| N
    N --> O
    O -->|No| P
    O -->|Yes| Q
    Q -->|Yes| R
    Q -->|No| U
    R --> S
    S -->|No| T
    S -->|Yes| U
    U --> V
    V -->|Yes| X
    V -->|No| W

    D --> Y
    G --> Y
    J --> Y
    M --> Y
    P --> Y
    T --> Y
    W --> Y

    Y -->|Yes| Z
    Y -->|No| AA
    Z --> B
```

The diagram represents a conceptual diagnostic workflow for the lab's external IPv4 connectivity scenarios.

The actual investigation should adapt to the affected protocol, destination, available evidence, and network design.

An unsuccessful ICMP test should be interpreted in context because filtering or protocol-specific behavior can affect its result.

Successful ICMP connectivity does not independently establish that every application protocol is operational.

### Relationship to Independent Troubleshooting

INC-001 independently applied the interface, addressing, routing, and reachability investigation techniques reinforced by this practice category.

The independent incident documented:

- Interface up.
- IPv4 address `10.0.2.15/24` present.
- Connected subnet route present.
- Default route missing.
- Gateway `10.0.2.2` reachable with 0% packet loss.
- External IP test returning `Network is unreachable`.

The independent repair restored the default route:

```bash
sudo ip route add default via 10.0.2.2 dev enp0s3
```

The incident report confirms that the default route was restored, the gateway remained reachable, and external IP connectivity succeeded.

The guided interface-down, missing-address, and DNS-override exercises are separate from INC-001.

Those conditions were not established as additional root causes of the independent incident.

The runtime repair in INC-001 does not independently establish persistent route recovery after reboot.

### Related Documentation

- [Network Configuration](../../01-server-deployment/network-configuration.md)
- [SSH Configuration & Troubleshooting](../../03-remote-administration/ssh-configuration-and-troubleshooting.md)
- [INC-001 — External Network Connectivity Failure](../completed-incidents/INC-001-external-connectivity-failure.md)

---

## 3. Services, Processes & systemd Troubleshooting

### Objective

Identify service and process availability problems through systemd inspection, configuration validation, process analysis, resource utilization inspection, and service journal review.

### Guided Scenarios

| Scenario | Technical Focus |
|---|---|
| Service stopped | Current service availability |
| Service disabled at boot | Startup configuration |
| Service fails due to bad configuration | Configuration validation and journal analysis |
| Process consuming excessive CPU | Process identification and performance troubleshooting |

### Scenario 3.1 — Service Stopped

#### Reported Symptom

Scheduled jobs stop running because the cron service is inactive.

#### Diagnostic Commands

```bash
systemctl is-active cron
systemctl status cron
pgrep -a cron
journalctl -u cron -b
```

The investigation correlates service state, process availability, and relevant service journal evidence.

An inactive service is not necessarily a failed or crashed service.

#### Controlled Fault Replication

```bash
sudo systemctl stop cron
```

Stopping cron can interrupt other scheduled workloads.

The operation is intended for the controlled practice environment.

#### Documented Corrective Action

```bash
sudo systemctl start cron
```

#### Expected Verification

```bash
systemctl is-active cron
systemctl status cron
pgrep -a cron
```

The expected service and process state should be restored.

As an additional functional verification requirement, the originally affected scheduled workload should be tested whenever possible.

Service activity alone does not prove successful execution of every scheduled task.

### Scenario 3.2 — Service Disabled at Boot

#### Reported Symptom

The service works when started manually but lacks the expected automatic startup configuration.

#### Diagnostic Commands

```bash
systemctl is-active cron
systemctl is-enabled cron
```

The guided scenario distinguishes an active service from a disabled unit-file state.

#### Controlled Fault Replication

```bash
sudo systemctl disable cron
```

Ordinary service disablement does not normally stop the currently running service.

#### Documented Corrective Action

```bash
sudo systemctl enable cron
```

#### Expected Verification

```bash
systemctl is-active cron
systemctl is-enabled cron
```

The expected result is an active service with enabled startup configuration.

Enabled status does not independently establish successful activation following a future reboot.

#### Related systemd Operations

```bash
sudo systemctl enable --now cron
sudo systemctl disable --now cron
```

These are alternative administrative operations rather than a sequence that should be executed together.

| Operation | Purpose |
|---|---|
| `start` | Request current activation |
| `stop` | Request current deactivation |
| `enable` | Configure applicable unit activation relationships |
| `disable` | Remove applicable enablement relationships |
| `enable --now` | Enable and request current activation |
| `disable --now` | Disable and request current deactivation |

Disabled units may still be activated manually or through other applicable mechanisms.

An active systemd unit does not universally require a continuously running process.

### Scenario 3.3 — Service Fails Due to Bad Configuration

#### Reported Symptom

The SSH service fails to start following an invalid configuration change.

#### Diagnostic Commands

```bash
systemctl status ssh
sudo sshd -t
journalctl -u ssh -b
```

The investigation distinguishes a stopped service from a service that attempted activation but failed because of invalid configuration.

#### Configuration Backup

The guided exercise includes creating a local backup of the SSH server configuration before introducing the invalid setting.

The backup procedure provides a local recovery reference.

It does not constitute a comprehensive backup of every SSH configuration dependency or a resilient off-system backup.

The backup destination should be verified before copying to avoid overwriting an existing required backup.

#### Controlled Fault Replication

The exercise describes introducing an intentionally invalid SSH configuration directive.

The invalid configuration is checked using:

```bash
sudo sshd -t
```

The guided procedure then stops the affected SSH units and attempts service activation with the invalid configuration.

```bash
sudo systemctl stop ssh
sudo systemctl stop ssh.socket
sudo systemctl start ssh
```

These operations can interrupt administrative access.

They are intended only for the authorized lab environment with an available recovery console.

#### Documented Corrective Action

Remove the invalid configuration directive and validate the corrected configuration:

```bash
sudo sshd -t
```

Successful validation should be established using the command's exit status and diagnostic output rather than relying exclusively on an absence of output.

Restore the appropriate SSH service and socket state.

#### Expected Verification

- Corrected SSH configuration passes validation.
- Appropriate service and socket state restored.
- Expected TCP listener available.
- Actual remote SSH login succeeds.

Configuration validation does not independently establish comprehensive SSH security or successful remote connectivity.

The intentionally invalid configuration exercise is not an established root cause of independent incident INC-004.

### Scenario 3.4 — Process Consuming Excessive CPU

#### Reported Symptom

System performance is degraded even though services and processes appear to be running.

#### Diagnostic Techniques

The guided exercise uses system load information, memory inspection, interactive process monitoring, and PID-specific process inspection.

Relevant diagnostic commands include:

```bash
uptime
free -h
top
pgrep -a yes
```

A representative PID-specific inspection is:

```bash
ps -p <PID> -o pid,ppid,%cpu,%mem,cmd
```

Replace `<PID>` with the actual identified process identifier before executing the command.

#### Controlled Fault Replication

```bash
yes > /dev/null &
```

The `yes` utility continuously generates output.

Redirecting its output to `/dev/null` discards the generated data without eliminating the associated CPU consumption.

The trailing `&` launches the command asynchronously as a background shell job.

The operation intentionally generates CPU load and should be limited to the controlled practice environment.

#### Documented Corrective Action

Identify the intended test process and terminate it using its process identifier.

```bash
kill <PID>
```

Ordinary `kill` sends SIGTERM by default.

The signal requests termination but does not guarantee that the process exits immediately.

The process identity and purpose must be established before termination.

SIGKILL should not be used as the default corrective action.

#### Expected Verification

- Identified test process no longer running.
- CPU utilization reassessed.
- System load reassessed.
- Originally affected performance restored.

Relevant verification commands include:

```bash
pgrep -a yes
top
uptime
```

### CPU Utilization vs. Load Average

| Metric | Interpretation |
|---|---|
| CPU utilization | Processor activity during the applicable measurement interval |
| Load average | Averaged demand from runnable and certain uninterruptible tasks |
| One-minute load | Shorter-term averaged demand |
| Five-minute load | Intermediate averaged demand |
| Fifteen-minute load | Longer-term averaged demand |

Linux load averages are not CPU utilization percentages.

They may remain elevated temporarily after a resource-intensive process has terminated.

High CPU utilization alone does not establish that a process is malfunctioning.

Expected workload behavior and operational impact must be considered.

### Relationship to Independent Troubleshooting

This practice category reinforces service and process investigation techniques applied in INC-003, INC-004, INC-005, and INC-006.

The independent incidents demonstrate different service-related conditions:

| Ticket | Documented Condition |
|---|---|
| INC-003 | Cron inactive and disabled |
| INC-004 | SSH service and socket inactive |
| INC-005 | Cron inactive and disabled, with a separate destination-file access fault |
| INC-006 | Cron inactive, with separate directory ownership and inode exhaustion faults |

The independent tickets do not establish that excessive CPU utilization or invalid SSH configuration caused these incidents.

INC-003 additionally verified scheduled execution using newly generated timestamp entries.

INC-005 documented a successful manual destination-file append and restored cron activity and enablement.

INC-006 documented restored cron activity and newly generated application log entries.

These verification results should remain distinct.

### Related Documentation

- [Process & Service Management](../../02-system-administration/process-and-service-management.md)
- [System Baseline](../../01-server-deployment/system-baseline.md)
- [Scheduled Task Administration](../../02-system-administration/scheduled-task-administration.md)
- [Logging & Log Analysis](../../02-system-administration/logging-and-log-analysis.md)

---

## 4. Users, Groups & Permissions Troubleshooting

### Objective

Identify Linux access failures by evaluating user identity, active group membership, filesystem ownership, and effective permission requirements.

### Guided Scenarios

| Scenario | Technical Focus |
|---|---|
| Incorrect file ownership | User and group ownership |
| Incorrect file permissions | Required read and write authorization |
| Missing required group membership | Supplementary group administration |

### Practice Resources

| Resource | Configuration |
|---|---|
| Affected user | `junior1` |
| Practice file | `/opt/practice/app.conf` |
| Shared access group | `support` |

The `support` group used in these exercises is distinct from the `linuxsupport` group used in the foundational shared-directory administration exercise.

The guided practice file is also distinct from `/tmp/shared-team.txt`, which was used in independent incidents INC-002 and INC-004.

### Scenario 4.1 — Incorrect File Ownership

#### Reported Symptom

User `junior1` cannot modify the intended configuration file.

The reported error is:

```text
Permission denied
```

#### Diagnostic Commands

```bash
ls -l /opt/practice/app.conf
id junior1
```

The guided scenario describes a root-owned file for which the affected user lacks the required write access.

The investigation determines whether the file's ownership matches its intended administrative purpose.

#### Controlled Fault Replication

The guided exercise includes preparing the root-owned practice file:

```bash
sudo touch /opt/practice/app.conf
```

The intended parent directory must already exist.

If the file already exists, `touch` does not automatically change its ownership or permission mode.

The initial ownership and permissions must therefore be verified.

The guided procedure tests modification under the affected user account.

#### Documented Corrective Action

```bash
sudo chown junior1:junior1 /opt/practice/app.conf
```

The command changes both the file owner and owning group.

This correction is appropriate for the described exercise because the file is intended to be owned and modified by `junior1`.

Ownership should not be changed merely because an arbitrary user encounters a permission-denied error.

#### Expected Verification

- Intended ownership established.
- Required permissions available.
- File modification succeeds under `junior1`.
- Expected new content can be read.

### Scenario 4.2 — Incorrect File Permissions

#### Reported Symptom

User `junior1` owns the file and can read it but cannot modify its contents.

#### Diagnostic Commands

```bash
id junior1
ls -l /opt/practice/app.conf
```

The investigation identifies a permission problem rather than an ownership problem.

The affected user is the owner, but the applicable owner permissions do not provide the required write access.

#### Corrective Action Technique

The guided exercise addresses the file's permission configuration.

A targeted supplementary example of granting owner write permission is:

```bash
sudo chmod u+w /opt/practice/app.conf
```

This example grants owner write permission without granting additional group or other write access.

It illustrates the minimum-change principle and is not presented as a verbatim retained terminal transcript.

#### Expected Verification

Inspect the resulting file permissions and retest the original modification under `junior1`.

Successful administrative modification alone would not establish that the affected user can modify the file.

### Scenario 4.3 — Missing Required Group Membership

#### Reported Symptom

The file's owning group has the required write permission, but `junior1` cannot modify the file because the user lacks the required group membership.

#### Diagnostic Commands

```bash
ls -l /opt/practice/app.conf
id junior1
groups junior1
```

#### Controlled Practice Configuration

```bash
sudo chown root:support /opt/practice/app.conf
sudo chmod 664 /opt/practice/app.conf
```

The corresponding ordinary permission configuration is:

```text
-rw-rw-r--
```

The guided scenario assumes that `junior1` is not yet a member of the required `support` group.

Test under the affected user context:

```bash
su - junior1
echo "support-setting=true" >> /opt/practice/app.conf
```

The expected result under the described initial access configuration is a denied write operation.

#### Documented Corrective Action

From an appropriately authorized administrative context:

```bash
sudo usermod -aG support junior1
```

| Option | Purpose |
|---|---|
| `-a` | Append to the supplementary group list |
| `-G` | Specify supplementary groups |

Omitting `-a` when using `-G` can replace existing supplementary group assignments rather than preserving them.

Group membership should only be granted when authorized for the intended role.

#### Expected Verification

Start a new login-style shell:

```bash
su - junior1
id
```

Confirm that the required group is available to the current session.

Then retest the affected operation:

```bash
echo "support-setting=true" >> /opt/practice/app.conf
cat /opt/practice/app.conf
```

The expected result is successful modification through the intended group-based authorization.

### Configured Groups vs. Active Credentials

```bash
id junior1
```

Displays identity and group information associated with the specified account.

```bash
id
```

Displays identity and group information associated with the current execution context.

An existing process may retain credentials that differ from recently updated account configuration.

A new login session or another appropriate credential-refresh mechanism may therefore be required.

### Ownership vs. Permissions vs. Group Membership

| Identified Fault | Administrative Technique |
|---|---|
| Incorrect owner or group | `chown` |
| Incorrect permission bits | `chmod` |
| Missing supplementary group membership | `usermod -aG` |
| Stale session credentials | Establish an appropriate new session |

Traditional owner, group, and other permission classes are not simply combined to grant the maximum permissions available.

Extended ACLs, active process credentials, parent-directory traversal permissions, filesystem restrictions, and additional security mechanisms may also affect authorization.

Regular-file write permission is not inherently limited to appending.

The shell normally opens the destination associated with `>>` before executing the associated command.

If the destination does not exist, redirection may attempt to create it, subject to the applicable directory and filesystem permissions.

The execution context performing redirection must have the required destination access.

### Relationship to Independent Troubleshooting

The independent tickets demonstrate several distinct access-control failures.

#### INC-002 — Missing Group Write Permission

The independent incident documented:

- Affected user: `junior1`.
- Affected file: `/tmp/shared-team.txt`.
- File ownership: `root:support`.
- Existing membership in `support`.
- Initial permissions: `-rw-r-----`.
- Missing group write permission.

The documented correction was:

```bash
sudo chmod g+w /tmp/shared-team.txt
```

The incident report records the resulting permissions as:

```text
-rw-rw----
```

The original modification was successfully retested as `junior1`.

The user's group membership was already correct.

Adding the user to `support` was not the required repair.

#### INC-004 — Missing Group Read and Write Permissions

The independent incident documented:

- Affected file: `/tmp/shared-team.txt`.
- File ownership: `root:support`.
- Existing membership in `support`.
- Initial permissions: `-rw-------`.

The documented corrections were:

```bash
sudo chmod g+r /tmp/shared-team.txt
sudo chmod g+w /tmp/shared-team.txt
```

The ordinary permission bits implied by these corrections are:

```text
-rw-rw----
```

This final mode is derived from the documented initial mode and corrective commands.

The incident report confirms that the write succeeded as `junior1` and the new content appeared.

The SSH failure in INC-004 was investigated and repaired separately.

#### INC-005 — Incorrect Log File Ownership

The independent incident documented incorrect ownership of:

```text
/home/labadmin/support-lab/cron-test.log
```

The file was owned by `root:root`, and `labadmin` lacked the required write access under the documented mode `0644`.

The documented corrections were:

```bash
sudo chown labadmin:labadmin /home/labadmin/support-lab/cron-test.log
sudo chmod 644 /home/labadmin/support-lab/cron-test.log
```

The incident report confirms that the destination accepted new output.

The scheduler fault was corrected separately.

The retained verification documents a manual append rather than independently confirmed automatic scheduled execution.

#### INC-006 — Incorrect Directory Ownership

The independent incident documented an ownership-related access problem affecting:

```text
/mnt/ticket006
```

The documented ownership correction was:

```bash
sudo chown labadmin /mnt/ticket006
```

This command changes the directory owner without explicitly changing its owning group.

The incident report records subsequent investigation of a separate filesystem allocation failure.

The guided practice file ownership exercises must not be confused with the directory ownership correction in INC-006.

### Access-Control Troubleshooting Principle

The independent incidents demonstrate why permission-denied errors require investigation before administrative changes are applied.

The appropriate correction depends on whether the identified problem is:

- Incorrect ownership.
- Missing permission bits.
- Missing group membership.
- Stale process credentials.
- Another applicable access restriction.

The guided group-membership exercise reinforces a diagnostic possibility.

It does not establish that missing group membership caused INC-002 or INC-004.

### Related Documentation

- [Users, Groups & Permissions](../../02-system-administration/users-groups-and-permissions.md)
- [Package & File Management](../../02-system-administration/package-and-file-management.md)
- [INC-002 — Shared File Permission Failure](../completed-incidents/INC-002-shared-file-permission-failure.md)
- [INC-004 — Multi-Fault SSH & Shared File Incident](../completed-incidents/INC-004-ssh-and-shared-file-failure.md)
- [INC-005 — Scheduled Log Update Failure](../completed-incidents/INC-005-scheduled-log-update-failure.md)
- [INC-006 — Scheduled Application Logging Failure](../completed-incidents/INC-006-application-logging-failure.md)

---

## 5. Storage & Filesystem Troubleshooting

### Objective

Identify filesystem availability and allocation failures by distinguishing data-block capacity, inode availability, and mount configuration.

### Guided Scenarios

| Scenario | Technical Focus |
|---|---|
| Filesystem/disk space full | Data-block capacity exhaustion |
| Inode exhaustion | Filesystem object allocation |
| Filesystem not mounted | Mount availability and expected storage access |

### Isolated Storage Practice Environment

The original guided document describes a file-backed ext4 filesystem used for controlled storage troubleshooting.

| Component | Configuration |
|---|---|
| Storage image | `/tmp/storage-lab.img` |
| Logical image size | 100 MiB |
| Filesystem type | ext4 |
| Mount mechanism | Loop-backed mounting |
| Mount location | `/mnt/storage-lab` |
| Capacity exhaustion test file | `fillfile` |
| Inode exhaustion test pattern | `file_*` |
| Capacity recovery verification file | `test.txt` |
| Inode recovery verification file | `newfile` |
| Mount verification file | `mount-test.txt` |

This storage environment is separate from `/mnt/ticket006`, which was used in independent incident INC-006.

The guided ext4 filesystem and loop-backed configuration must not be attributed to the independent ticket without supporting evidence.

### Conceptual Storage Architecture

```mermaid
flowchart TD
    A["Ubuntu Server Virtual Machine"]
    B["Underlying Guest Filesystem"]
    C["100 MiB File-Backed Storage Image"]
    D["Loop Device"]
    E["ext4 Filesystem"]
    F["Mount at /mnt/storage-lab"]
    G["Data-Block Exhaustion Exercise"]
    H["Inode Exhaustion Exercise"]
    I["Missing Mount Exercise"]
    J["Remove Identified Disposable Fill File"]
    K["Remove Identified Disposable Test Files"]
    L["Restore Expected Mount"]
    M["Verify Capacity and Required Operation"]
    N["Verify Inodes and File Creation"]
    O["Verify Existing Data and New Writes"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F

    F --> G
    F --> H
    F --> I

    G --> J
    H --> K
    I --> L

    J --> M
    K --> N
    L --> O
```

The diagram represents the storage architecture and three distinct troubleshooting scenarios described in the guided practice document.

### Storage Environment Preparation

The original guided setup includes:

```bash
sudo truncate -s 100M /tmp/storage-lab.img
sudo mkfs.ext4 -F /tmp/storage-lab.img
sudo mkdir -p /mnt/storage-lab
sudo mount -o loop /tmp/storage-lab.img /mnt/storage-lab
```

#### Command Interpretation

| Command | Purpose |
|---|---|
| `truncate -s 100M` | Set the logical size of the storage image |
| `mkfs.ext4 -F` | Create an ext4 filesystem on the specified image |
| `mkdir -p` | Create the intended mount directory |
| `mount -o loop` | Mount the image using a loop device |

The image represents file-backed storage rather than a separate physical disk.

The `truncate` operation may create a sparse file whose allocated storage grows as data is written.

The 100 MiB logical image size does not equal the filesystem's usable application capacity because filesystem metadata and other allocation requirements consume part of the available space.

Both resizing an existing image and formatting it can destroy required data.

The `mkfs.ext4 -F` operation must only target the confirmed disposable lab image.

### Storage Safety Requirements

Before intentionally exhausting filesystem resources:

- Confirm that the storage image is disposable.
- Confirm that the expected image is mounted at the intended location.
- Verify the associated filesystem source and type.
- Confirm sufficient capacity in the underlying guest and host storage.
- Preserve unrelated application data.
- Establish an appropriate recovery path.

Supplementary exact mount-point inspection:

```bash
findmnt --mountpoint /mnt/storage-lab
```

Supplementary filesystem inspection:

```bash
df -hT /mnt/storage-lab
lsblk -f
losetup -a
```

The expected mount source must be verified rather than assuming that the presence of `/mnt/storage-lab` establishes an active mount.

If the expected mount is absent, writing to the directory may consume resources on the underlying guest filesystem instead.

### Scenario 5.1 — Filesystem/Disk Space Full

#### Reported Symptom

An application cannot write additional data and reports:

```text
No space left on device
```

#### Diagnostic Commands

```bash
df -h
sudo du -sh /mnt/storage-lab/*
```

The `df` command reports filesystem-wide resource usage.

The `du` command estimates storage consumption associated with specified filesystem objects.

The wildcard used in the original `du` command may omit hidden entries, depending on shell configuration.

The two commands provide different forms of diagnostic evidence.

#### Controlled Fault Replication

The original guided exercise describes filling the isolated practice filesystem with a test file:

```bash
sudo dd if=/dev/zero of=/mnt/storage-lab/fillfile bs=1M
```

The command has no explicit block-count limit.

It is intended to continue writing until the isolated filesystem cannot allocate additional space.

This operation must not be performed unless the expected disposable filesystem has been positively identified and its isolation verified.

An absent or incorrect mount could cause the command to consume space on an unintended filesystem.

The command is retained as documentation of the guided exercise, not as a general-purpose production procedure.

#### Documented Corrective Action

After identifying the test file and confirming that it is authorized for removal:

```bash
sudo rm /mnt/storage-lab/fillfile
```

The correction removes the identified disposable test file rather than indiscriminately removing application data.

#### Expected Verification

```bash
df -h /mnt/storage-lab
echo "storage test" | sudo tee /mnt/storage-lab/test.txt
cat /mnt/storage-lab/test.txt
```

Expected results:

- Available filesystem capacity restored.
- Test data successfully written.
- Expected test content successfully read.

The privileged `tee` operation establishes write capability under its elevated execution context.

It does not independently establish write capability for an unprivileged application account.

### Scenario 5.2 — Inode Exhaustion

#### Reported Symptom

The system reports `No space left on device` even though the filesystem appears to have available data-block capacity.

#### Diagnostic Commands

```bash
df -h /mnt/storage-lab
df -i /mnt/storage-lab
```

The guided exercise distinguishes available storage blocks from available inode resources.

An inode is a filesystem data structure associated with a filesystem object.

Large numbers of small or empty files can exhaust inode availability without consuming all available data-block capacity.

Not every filesystem uses a fixed inode allocation model.

#### Controlled Fault Replication

The original guided document includes an empty-file generation loop:

```bash
sudo bash -c 'i=1; while touch /mnt/storage-lab/file_$i 2>/dev/null; do i=$((i+1)); done; echo "Stopped at file $i"'
```

The operation repeatedly attempts to create test files until a creation operation fails.

The loop suppresses diagnostic error output.

Its termination does not independently establish inode exhaustion because other failures could also prevent file creation.

The expected mount and disposable environment must be verified before executing this resource-exhaustion exercise.

The guided document then describes a separate file creation attempt:

```bash
sudo touch /mnt/storage-lab/newfile
```

The expected failure is investigated using filesystem capacity and inode measurements.

The test path must not already exist if the objective is to demonstrate failure to allocate a new filesystem object.

#### Documented Corrective Action

After establishing that the matching entries are authorized disposable test files:

```bash
sudo rm -f /mnt/storage-lab/file_*
```

The wildcard is expanded by the invoking shell before `sudo` executes the removal command.

The complete matching scope must be reviewed.

A large wildcard expansion may exceed the system's argument-size limitations.

The original removal command is preserved as part of the guided practice record rather than presented as a universal cleanup method.

#### Expected Verification

```bash
df -i /mnt/storage-lab
df -h /mnt/storage-lab
sudo touch /mnt/storage-lab/newfile
ls -l /mnt/storage-lab/newfile
```

Expected results:

- Inode availability restored.
- Data-block capacity available.
- New file successfully created.
- Expected verification file present.

This verification procedure belongs to the guided storage exercise.

It does not establish that the same file creation retest was performed during independent incident INC-006.

### Inode Recovery Considerations

Removing a directory entry does not necessarily reclaim the associated inode immediately.

Remaining hard links or open file references may prevent resource reclamation.

Appending to an existing regular file does not normally require allocating a new inode for that file.

Additional data blocks or other metadata resources may still be required.

Inode exhaustion directly explains failures to create new filesystem objects.

Whether it also prevents a particular application logging workflow depends on that workflow's actual file creation and allocation requirements.

### Scenario 5.3 — Filesystem Not Mounted

#### Reported Symptom

The expected application storage directory exists, but the files associated with the intended filesystem are unavailable.

#### Diagnostic Commands

```bash
findmnt /mnt/storage-lab
lsblk -f
losetup -a
```

The presence of a directory does not independently establish that the intended filesystem is mounted there.

The absence of an expected mount can explain why the associated data is unavailable.

It does not independently establish whether the underlying data remains intact.

#### Controlled Fault Replication

```bash
cd ~
sudo umount /mnt/storage-lab
```

Changing the current working directory avoids retaining that particular shell's working directory within the mount.

Other processes may still keep the filesystem busy and prevent unmounting.

The guided exercise then checks mount availability:

```bash
findmnt /mnt/storage-lab
```

For explicit mount-point verification, the following supplementary form can be used:

```bash
findmnt --mountpoint /mnt/storage-lab
```

A filesystem lookup using `findmnt --target` may identify the underlying filesystem containing the directory when the expected separate mount is absent.

#### Documented Corrective Action

```bash
sudo mount -o loop /tmp/storage-lab.img /mnt/storage-lab
```

The operation restores the intended loop-backed filesystem mount.

#### Expected Verification

```bash
findmnt /mnt/storage-lab
ls -l /mnt/storage-lab
echo "mount test" | sudo tee /mnt/storage-lab/mount-test.txt
cat /mnt/storage-lab/mount-test.txt
```

Expected results:

- Intended filesystem mounted.
- Expected existing data accessible.
- New test data successfully written.
- New test content successfully read.

Existing data should be verified rather than assuming that remounting alone establishes data integrity.

The privileged write test does not independently establish an application's unprivileged access configuration.

### Storage Diagnostic Comparison

| Diagnostic Area | Command |
|---|---|
| Filesystem data-block capacity | `df -h` |
| Filesystem inode availability | `df -i` |
| Filesystem type and capacity | `df -hT` |
| File and directory storage consumption | `du` |
| Block device and filesystem information | `lsblk -f` |
| Mount information | `findmnt` |
| Loop device information | `losetup -a` |

The error `No space left on device` does not independently identify the exhausted resource.

Storage troubleshooting should evaluate the affected filesystem, allocation behavior, mount configuration, and required application access.

No final storage image deletion or comprehensive loop-device cleanup is claimed in this overview.

### Relationship to Independent Troubleshooting

INC-006 independently applied filesystem allocation and ownership investigation techniques reinforced by this practice category.

The independent incident used:

```text
/mnt/ticket006
```

The guided practice environment used:

```text
/mnt/storage-lab
```

These are separate resources.

#### Independent Incident Findings

The INC-006 incident report documents:

- Incorrect directory ownership.
- A file creation attempt returning `No space left on device`.
- Available data-block capacity.
- Exhausted inode availability.
- Excessive disposable test files.
- An inactive cron service.

The independent capacity investigation used:

```bash
df -h /mnt/ticket006
df -i /mnt/ticket006
```

The retained incident report describes approximately 1% data-block utilization and 100% inode utilization before the inode correction.

The documented cleanup was:

```bash
sudo rm -f /mnt/ticket006/log-*
```

The removal targeted disposable files identified within the independent lab incident.

The incident report records inode utilization decreasing to approximately 5% after cleanup.

The independent incident subsequently restored cron activity and documented newly generated application log entries.

#### Evidence Boundaries

The independent incident does not establish:

- That `/mnt/ticket006` used the guided 100 MiB storage image.
- That `/mnt/ticket006` was formatted as ext4 during the incident.
- That the guided loop-device setup was performed as part of INC-006.
- That a missing mount caused the independent incident.
- That the guided `fillfile` or `file_*` test patterns were used in INC-006.
- That the guided `newfile` creation retest was performed during INC-006.
- That inode exhaustion independently prevented appending to an already-existing log file.

The guided storage exercises reinforce diagnostic understanding.

The independent incident report remains the authoritative reference for the actual INC-006 findings, corrections, and retained verification.

### Related Documentation

- [Storage & Filesystem Management](../../02-system-administration/storage-and-filesystem-management.md)
- [Package & File Management](../../02-system-administration/package-and-file-management.md)
- [INC-006 — Scheduled Application Logging Failure](../completed-incidents/INC-006-application-logging-failure.md)

---

## 6. Logs & Incident Investigation

### Objective

Investigate current and historical Linux incidents using service state, authentication evidence, system journals, timestamps, severity filtering, and component-specific log analysis.

### Guided Scenarios

| Scenario | Technical Focus |
|---|---|
| Failed SSH authentication investigation | Authentication evidence and access troubleshooting |
| Historical service failure investigation | Current state versus historical service events |
| System-wide log investigation | Identifying an initially unknown affected component |

### Scenario 6.1 — Failed SSH Authentication Investigation

#### Reported Symptom

The user can reach the SSH service but cannot authenticate successfully.

#### Diagnostic Commands

```bash
systemctl is-active ssh
sudo ss -tlnp | grep ':22'
sudo journalctl -u ssh -b --since "10 minutes ago"
```

Filter relevant authentication messages:

```bash
sudo journalctl -u ssh -b --since "10 minutes ago" | grep -i "failed"
```

The investigation correlates service availability, connection behavior, authentication failure, account information, and relevant journal entries.

A failed authentication event is not automatically evidence of malicious activity.

#### Controlled Fault Replication

The original guided document describes an incorrect-password replication involving the lab account `junior1`.

From Windows PowerShell:

```powershell
ssh -p 2222 junior1@127.0.0.1
```

The guided exercise describes entering an incorrect password to generate failed authentication events.

This is an authorized lab authentication exercise rather than unauthorized credential guessing.

The source identifies an incorrect password as the cause in this replication.

#### Documented Corrective Action

Use the correct authorized credentials or correct the identified authentication problem.

#### Expected Verification

From Windows PowerShell:

```powershell
ssh -p 2222 junior1@127.0.0.1
```

After successful authentication:

```bash
whoami
```

Expected identity:

```text
junior1
```

The expected verification establishes successful authentication and the resulting user context.

No actual password or private authentication material is reproduced.

### Scenario 6.2 — Historical Service Failure Investigation

#### Reported Symptom

A simulated monitoring report indicates that SSH experienced a failure, but the service appears operational when the investigation begins.

#### Inspect Current State

```bash
systemctl is-active ssh
systemctl status ssh
```

#### Establish the Investigation Window

```bash
date
```

Inspect recent service journal entries:

```bash
sudo journalctl -u ssh -b --since "15 minutes ago"
```

Filter relevant messages:

```bash
sudo journalctl -u ssh -b --since "15 minutes ago" | grep -Ei "failed|error|invalid"
```

Inspect error-priority and higher-severity entries:

```bash
sudo journalctl -u ssh -b -p err
```

The investigation window should correspond to the reported incident time.

Time zones, clock configuration, and available journal retention may affect interpretation.

#### Historical Event Interpretation

The guided scenario describes the following event sequence:

1. SSH attempted service activation.
2. An invalid configuration prevented successful activation.
3. The invalid configuration was corrected.
4. The service was restored.
5. Current functionality was verified.

An operational service at the time of investigation does not establish that a previous monitoring report was incorrect.

#### Controlled Fault Replication

The original historical investigation includes an intentionally invalid SSH directive:

```text
InvalidPracticeOption yes
```

This is an intentionally invalid example rather than a legitimate OpenSSH configuration setting.

Validate the configuration:

```bash
sudo sshd -t
```

The guided replication then describes stopping the service and socket and attempting service activation with the invalid configuration:

```bash
sudo systemctl stop ssh
sudo systemctl stop ssh.socket
sudo systemctl start ssh
```

The configuration backup and recovery-console considerations described in Scenario 3.3 also apply here.

#### Documented Corrective Action

Remove the invalid directive and validate the corrected configuration:

```bash
sudo sshd -t
```

Restore the appropriate service and socket state:

```bash
sudo systemctl start ssh
sudo systemctl start ssh.socket
```

#### Expected Verification

```bash
systemctl is-active ssh
sudo sshd -t
sudo ss -tlnp | grep ':22'
```

From Windows PowerShell:

```powershell
ssh -p 2222 junior1@127.0.0.1
```

The expected result combines current service state, configuration validation, listener availability, and actual remote functionality.

Historical configuration failures should be correlated with the reported incident timeline rather than assumed to explain every earlier SSH failure.

### Scenario 6.3 — System-Wide Log Investigation

#### Reported Symptom

A user reports that the server experienced an earlier problem, but the affected component is unknown and the system currently appears operational.

#### Inspect Current System State

```bash
uptime
systemctl --failed
```

These commands provide initial system and unit-state information.

They do not establish comprehensive system health.

#### Inspect System-Wide Errors

```bash
sudo journalctl -b -p err
```

Restrict the investigation to a relevant time window:

```bash
sudo journalctl -b -p err --since "30 minutes ago"
```

#### Inspect Available Boot History

```bash
journalctl --list-boots
```

Inspect errors from the preceding available boot:

```bash
sudo journalctl -b -1 -p err
```

The preceding boot must be available in the retained journal history.

Logging configuration and retention may limit historical evidence.

#### Identify and Investigate the Relevant Component

After identifying a potentially relevant service:

```bash
systemctl status <service>
sudo journalctl -u <service> -b --since "30 minutes ago"
```

Replace `<service>` with the actual identified service name.

Additional text filtering:

```bash
sudo journalctl -b | grep -Ei "failed|error|critical"
```

The investigation progresses from system-wide evidence to component-specific analysis.

The presence of an error message alone does not establish the cause of the reported incident.

### Current State vs. Historical Evidence

| Diagnostic Method | Investigation Purpose |
|---|---|
| `systemctl status` | Current unit state and recent associated information |
| `systemctl is-active` | Current active state |
| `systemctl --failed` | Units currently in a failed state |
| `journalctl -b` | Available current-boot journal entries |
| `journalctl -b -1` | Available preceding-boot journal entries |
| `journalctl -u` | Unit-associated journal filtering |
| `journalctl --since` | Time-based journal filtering |
| `journalctl -p err` | Priority levels 0 through 3 |
| `grep -Ei` | Case-insensitive extended regular-expression filtering |

Journal priority filtering and text-pattern filtering are not equivalent.

A message containing the word `error` does not necessarily have an error-priority classification.

An error-priority message may contain none of the selected search keywords.

Text filtering may therefore omit relevant events.

### Evidence Hierarchy

The original guided practice material emphasizes progression from observation to correlated evidence and verified resolution.

| Evidence Stage | Example |
|---|---|
| Current-state observation | SSH is active now |
| Historical evidence | Journal entries describe an earlier SSH failure |
| Correlated evidence | Relevant configuration errors correspond to the incident time |
| Root-cause evidence | Configuration validation identifies a relevant invalid directive |
| Verified resolution | Configuration valid, service operational, and actual SSH login successful |

A configuration validation failure supports the identified cause when it corresponds to the affected service and relevant incident conditions.

The investigation should evaluate whether timestamps, affected components, symptoms, and additional supporting evidence agree before assigning a root cause.

### Log Investigation Workflow

```mermaid
flowchart TD
    A["Reported Incident or Monitoring Alert"]
    B["Inspect Current System State"]
    C["Establish Incident Time Window"]
    D["Identify Relevant Boot"]
    E{"Affected Component Known?"}
    F["Inspect Component-Specific Journal"]
    G["Inspect System-Wide Journal"]
    H["Filter by Time, Severity and Relevant Text"]
    I["Identify Relevant Component and Events"]
    J["Correlate Symptoms and Supporting Evidence"]
    K{"Cause Sufficiently Established?"}
    L["Collect Additional Evidence"]
    M{"Further Investigation Possible?"}
    N["Escalate or Document Unresolved Cause"]
    O{"Corrective Action Still Required?"}
    P{"Correction Authorized and Appropriate?"}
    Q["Apply Targeted Correction"]
    R["Verify Current State and Original Functionality"]
    S{"Recovery Verified?"}
    T["Document Findings and Evidence Limitations"]

    A --> B
    B --> C
    C --> D
    D --> E
    E -->|Yes| F
    E -->|No| G
    F --> H
    G --> H
    H --> I
    I --> J
    J --> K
    K -->|No| L
    L --> M
    M -->|Yes| J
    M -->|No| N
    K -->|Yes| O
    O -->|Yes| P
    P -->|Yes| Q
    P -->|No| N
    Q --> R
    O -->|No| R
    R --> S
    S -->|Yes| T
    S -->|No| L
```

The diagram represents a conceptual investigation methodology rather than a captured incident timeline.

### Relationship to Independent Troubleshooting

The guided journal investigation techniques reinforce service-related evidence interpretation in INC-003, INC-004, and INC-006.

The independent incident reports document the following:

| Ticket | Retained Journal Finding |
|---|---|
| INC-003 | Clean cron service deactivation |
| INC-004 | Clean SSH termination/deactivation |
| INC-006 | Earlier cron activity followed by service stoppage |

The clean deactivation evidence in INC-003 and INC-004 supports an orderly service shutdown rather than an established crash.

It does not independently identify who initiated the shutdown or why it occurred.

The historical invalid-configuration exercise and incorrect-password replication are separate guided scenarios.

Neither should be presented as an established root cause of the independent service incidents.

The retained INC-005 report identifies service state and enablement findings but does not preserve specific executed journal commands or corresponding journal output.

### Related Documentation

- [Logging & Log Analysis](../../02-system-administration/logging-and-log-analysis.md)
- [Process & Service Management](../../02-system-administration/process-and-service-management.md)
- [SSH Configuration & Troubleshooting](../../03-remote-administration/ssh-configuration-and-troubleshooting.md)

---

## Integrated Troubleshooting Methodology

The guided practice exercises establish a consistent troubleshooting approach across multiple Linux infrastructure components.

```mermaid
flowchart TD
    A["Identify Reported Problem"]
    B["Establish Expected Functionality"]
    C["Safely Confirm or Reproduce Symptom"]
    D["Collect Relevant Diagnostic Evidence"]
    E["Establish and Test Probable Cause"]
    F{"Cause Sufficiently Established?"}
    G["Revise Theory and Collect Additional Evidence"]
    H{"Further Investigation Possible?"}
    I["Evaluate Corrective Action and Change Impact"]
    J{"Correction Authorized and Appropriate?"}
    K["Implement Targeted Correction"]
    L["Verify Original Functionality"]
    M{"Expected Functionality Restored?"}
    N["Investigate Remaining Faults"]
    O["Document Findings and Verified Resolution"]
    P["Escalate or Document Unresolved Condition"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F -->|No| G
    G --> H
    H -->|Yes| D
    H -->|No| P
    F -->|Yes| I
    I --> J
    J -->|No| P
    J -->|Yes| K
    K --> L
    L --> M
    M -->|No| N
    N --> D
    M -->|Yes| O
```

The methodology emphasizes evidence-based troubleshooting rather than immediately applying corrective commands without identifying the relevant technical condition.

If the incident cannot be safely reproduced, the cause cannot be established, or the required change is unauthorized, additional evidence collection or escalation may be necessary.

Multiple symptoms should be investigated independently until evidence establishes a relationship.

A successful corrective command is not equivalent to verified functional recovery.

## Cross-Domain Diagnostic Reference

| Reported Symptom | Initial Investigation Area |
|---|---|
| Remote SSH connection unavailable | Network path, TCP endpoint, service, and listener |
| SSH authentication rejected | Credentials, account, keys, and authorization |
| Interface unavailable | Interface and link state |
| IPv4 connectivity unavailable | Addressing and routing |
| Local connectivity works but remote connectivity fails | Routing, gateway, and upstream path |
| External IP works but hostname resolution fails | DNS and resolver configuration |
| Scheduled jobs unavailable | Cron service, process, configuration, and workload |
| Service fails to start | Service state, configuration, and journal |
| Service works manually but lacks automatic startup | Unit-file enablement |
| Excessive CPU utilization | Process identity, workload, and resource usage |
| File access denied | Identity, ownership, permissions, and access policy |
| Group access unavailable | Configured membership and active session credentials |
| File creation reports insufficient space | Data-block capacity, inodes, and allocation behavior |
| Expected storage unavailable | Mount configuration and filesystem availability |
| Historical service alert | Time-correlated service journal evidence |
| Unknown historical system failure | System-wide journal and component correlation |

The investigation areas represent diagnostic starting points rather than guaranteed root causes.

---

## Relationship to Independent Troubleshooting Tickets

The guided practice exercises reinforce foundational troubleshooting techniques subsequently represented in the six independently completed Linux incident reports.

The independent incident reports provide separate documentation of actual findings, corrective actions, and retained verification.

### Independent Ticket Summary

| Ticket | Completion Date | Primary Technical Focus |
|---|---|---|
| INC-001 | 2026-08-31 | External network connectivity and routing |
| INC-002 | 2026-08-31 | Group-based file authorization |
| INC-003 | 2026-09-01 | Cron service availability and scheduled execution |
| INC-004 | 2026-09-01 | Independent SSH and shared-file faults |
| INC-005 | 2026-09-02 | Scheduler availability and destination-file authorization |
| INC-006 | 2026-09-02 | Directory ownership, inode exhaustion, and scheduler availability |

### Guided-to-Independent Skill Mapping

| Guided Practice Area | Related Independent Tickets |
|---|---|
| SSH troubleshooting | INC-004 |
| Network connectivity troubleshooting | INC-001 |
| Services, processes, and systemd | INC-003, INC-004, INC-005, INC-006 |
| Users, groups, and permissions | INC-002, INC-004, INC-005, INC-006 |
| Storage and filesystem troubleshooting | INC-006 |
| Logs and incident investigation | INC-003, INC-004, INC-006 |

The mapping identifies relevant diagnostic techniques.

It does not establish that every guided scenario or command was repeated during the related independent incident.

### Independent Incident Findings

#### INC-001 — External Network Connectivity Failure

The server retained valid IPv4 configuration and local gateway connectivity but lacked the required default route.

The documented repair restored the default route through `10.0.2.2`.

Verification established restored routing and external IP connectivity.

**Key distinction:** Local connectivity does not establish remote network reachability.

#### INC-002 — Shared File Permission Failure

The affected user already belonged to the file's owning group, but the group lacked write permission.

The documented repair added only group write permission.

Verification established successful modification under the affected user account.

**Key distinction:** Correct group membership does not establish that the group has the required permission.

#### INC-003 — Scheduled Task Failure

The cron scheduler was inactive and disabled, with no running cron process.

The documented repair started cron and enabled its startup configuration.

The incident report confirms that newly generated timestamp entries demonstrated scheduled-task execution.

**Key distinction:** An active service does not independently establish successful workload execution.

#### INC-004 — Multi-Fault SSH & Shared File Incident

The SSH service and socket were inactive, with no expected listener or SSH daemon process.

Separately, the affected shared file lacked group read and write permissions.

The documented repairs restored SSH service availability and the required group permissions.

The incident report confirms a successful remote login using `labadmin` and successful shared-file modification using `junior1`.

**Key distinction:** Multiple symptoms in one ticket do not necessarily share one root cause.

#### INC-005 — Scheduled Log Update Failure

The cron scheduler was inactive and disabled.

The destination log file was also incorrectly owned by `root:root`, preventing the intended user from writing under the documented permission configuration.

The documented repairs restored cron activity and enablement and corrected the destination file's ownership and permissions.

The incident report confirms that a manual append succeeded.

Automatic scheduled execution is not independently established by the retained manual append verification.

**Key distinction:** A scheduler may be operational while its workload remains unable to write to the intended destination.

#### INC-006 — Scheduled Application Logging Failure

The incident documented three technical faults:

- Incorrect directory ownership.
- Exhausted inode availability.
- Inactive cron service.

The documented corrections addressed each condition separately.

The incident report confirms corrected directory ownership, restored inode availability, restored cron activity, and newly generated application log entries.

The final enabled state of cron was checked.

The retained incident report does not document an additional `systemctl enable cron` operation.

**Key distinction:** Available data-block capacity does not establish available inode resources, and filesystem recovery does not independently establish scheduler availability.

### Functional Verification Comparison

| Ticket | Retained Verification |
|---|---|
| INC-001 | Routing table, gateway reachability, and external IP connectivity |
| INC-002 | Corrected file permissions and successful affected-user modification |
| INC-003 | Cron activity, enablement, process state, and new scheduled timestamp entries |
| INC-004 | Successful remote SSH login and successful affected-user file modification |
| INC-005 | Cron activity, enablement, and successful manual destination-file append |
| INC-006 | Corrected ownership, restored inode availability, cron activity, and newly generated application log entries |

The verification methods are intentionally distinguished.

For example, INC-003 includes documented scheduled timestamp generation, while INC-005 preserves manual destination-file write verification.

The independent ticket records should not be expanded to claim verification procedures performed only in the guided exercises.

### Completed Independent Tickets

- [INC-001 — External Network Connectivity Failure](../completed-incidents/INC-001-external-connectivity-failure.md)
- [INC-002 — Shared File Permission Failure](../completed-incidents/INC-002-shared-file-permission-failure.md)
- [INC-003 — Scheduled Task Failure](../completed-incidents/INC-003-scheduled-task-failure.md)
- [INC-004 — Multi-Fault SSH & Shared File Incident](../completed-incidents/INC-004-ssh-and-shared-file-failure.md)
- [INC-005 — Scheduled Log Update Failure](../completed-incidents/INC-005-scheduled-log-update-failure.md)
- [INC-006 — Scheduled Application Logging Failure](../completed-incidents/INC-006-application-logging-failure.md)

---

## Confidentiality, Integrity & Availability

### Confidentiality

The guided exercises involve diagnostic information that may disclose sensitive operational details.

Examples include:

- User account identifiers.
- Authentication events.
- Internal network addressing.
- Filesystem paths.
- Process command-line arguments.
- SSH configuration.
- Service configuration backups.
- Application and system logs.
- Filesystem and mount information.

Diagnostic information should be reviewed before external publication.

Passwords, private keys, authentication tokens, and sensitive production log contents should not be included in portfolio documentation.

The documented identifiers and paths represent controlled homelab resources.

Complete configuration backups and system journals should not be published without reviewing their contents.

### Integrity

Controlled fault replication and corrective actions can modify system configuration, process state, and filesystem contents.

Relevant operational safeguards include:

- Perform fault replication only in an authorized lab.
- Verify the intended target before making changes.
- Preserve required configuration backups.
- Validate SSH configuration before service restoration.
- Confirm process identity before termination.
- Preserve unrelated supplementary group memberships.
- Apply only the required ownership or permission correction.
- Avoid unnecessary recursive ownership or permission changes.
- Confirm the intended disposable image before filesystem creation.
- Verify the expected mount before generating test data.
- Avoid overwriting required storage images.
- Review the complete scope of file removal.
- Preserve required application data and security evidence.
- Distinguish observed evidence from assumptions.
- Preserve the distinction between guided and independent evidence.

The storage formatting and resource-exhaustion procedures are specific to the controlled guided environment.

They are not general-purpose production remediation procedures.

### Availability

Several guided exercises intentionally describe conditions that can interrupt system functionality.

Potential impacts include:

- Loss of network connectivity.
- Loss of remote SSH access.
- Service interruption.
- Interrupted scheduled workloads.
- Filesystem resource exhaustion.
- Unavailable mounted storage.
- Increased CPU utilization.
- Interrupted application operation.

Relevant availability safeguards include:

- Maintain an available recovery console before network changes.
- Avoid disrupting the only administrative SSH session.
- Evaluate scheduled workload dependencies before stopping cron.
- Limit CPU-intensive exercises to controlled environments.
- Verify storage isolation before generating test data.
- Monitor underlying guest and host storage capacity.
- Avoid unmounting filesystems required by active workloads.
- Restore temporary network and resolver configuration appropriately.
- Avoid unnecessary service restarts.
- Verify the originally affected functionality after recovery.
- Document incomplete recovery and unresolved faults.

These safeguards represent operational guidance rather than claims that every listed control was independently implemented during every guided scenario.

## Technical Competencies Reinforced

### Network Troubleshooting

- Interface and link-state interpretation.
- IPv4 addressing inspection.
- DHCP and network configuration troubleshooting.
- Routing table analysis.
- Default gateway troubleshooting.
- Local and remote reachability testing.
- Runtime DNS configuration.
- DNS resolution troubleshooting.
- TCP endpoint verification.
- Structured network fault isolation.

### Linux Service & Process Administration

- systemd service inspection.
- Service activity and enablement interpretation.
- Service activation and deactivation.
- SSH configuration backup.
- Configuration validation.
- Process identification.
- PID-specific process inspection.
- CPU and memory utilization analysis.
- Load-average interpretation.
- SIGTERM-based process termination.
- Post-remediation performance verification.

### Linux Access Administration

- User and group inspection.
- File ownership troubleshooting.
- File permission interpretation.
- Targeted ownership correction.
- Targeted permission correction.
- Supplementary group administration.
- Active session credential verification.
- Affected-user functional testing.
- Least-privilege awareness.

### Storage & Filesystem Administration

- File-backed storage preparation.
- ext4 filesystem creation.
- Loop-backed mounting.
- Filesystem capacity inspection.
- Directory-level storage consumption analysis.
- Inode utilization inspection.
- Controlled data-block exhaustion.
- Controlled inode exhaustion.
- Mount availability troubleshooting.
- Loop device inspection.
- Targeted disposable-file cleanup.
- Filesystem resource recovery.
- Existing-data and new-write verification.

### Remote Administration

- SSH connectivity troubleshooting.
- Service, socket, and listener inspection.
- NAT port-forwarding awareness.
- SSH configuration validation.
- Authentication failure investigation.
- Account authorization awareness.
- Functional remote login verification.

### Incident Investigation

- Current-state assessment.
- Historical journal investigation.
- Investigation time-window establishment.
- Boot-specific journal inspection.
- Service-specific log analysis.
- Severity and text filtering.
- Authentication event correlation.
- System-wide to component-specific investigation.
- Evidence-based root cause analysis.
- Targeted corrective action selection.
- Multi-fault incident investigation.
- Functional verification.
- Documentation of findings and limitations.

These competencies describe the technical coverage reinforced by the guided material.

They should not be interpreted as independent execution evidence for every individual command.

## Certification Alignment

| Certification | Relevant Practice Areas |
|---|---|
| CompTIA A+ | Systematic troubleshooting, operating systems, storage, service diagnostics, and performance analysis |
| CompTIA Network+ | TCP/IP, addressing, routing, DNS, ports, NAT, and connectivity troubleshooting |
| CompTIA Security+ | Authentication, authorization, access control, least privilege, and security log analysis |

The exercises reinforce practical concepts associated with these certifications.

They are homelab training activities rather than official certification performance-based examinations.

## Professional Relevance

The guided troubleshooting exercises provide foundational preparation for infrastructure and technical support responsibilities involving Linux systems.

The documented practice areas are relevant to:

- Network Operations Center operations.
- Linux technical support.
- Application support.
- Infrastructure support.
- Remote system administration.
- Linux web hosting support.
- Junior Linux system administration.

The guided material reinforces structured diagnostic reasoning and complements the independently completed troubleshooting tickets.

The independent incident reports provide the primary practical troubleshooting evidence within this repository.

## Documentation & Evidence

### Guided Practice Source

| Reference Attribute | Details |
|---|---|
| Source document | `Lab-1 Guided Practice Scenarios.docx` |
| Documentation category | Guided troubleshooting practice |
| Practice categories | 6 |
| Documented scenarios | 21 |
| Environment | Controlled Linux homelab |
| Evidence format | Written guided practice documentation |

The original guided practice document contains scenario descriptions, diagnostic commands, expected findings, controlled fault-replication procedures, corrective action techniques, verification criteria, troubleshooting decision trees, and certification connections.

### Independent Incident Source

| Reference Attribute | Details |
|---|---|
| Source document | `(DailyReview)Lab-1 Troubleshooting-Scenarios-Portfolio-REVISED.docx` |
| Documentation category | Independent homelab troubleshooting |
| Completed incidents | 6 |
| Completion period | August 31–September 2, 2026 |
| Environment | Controlled Linux homelab |
| Evidence format | Written incident reports |

The independent incident document contains reported issues, troubleshooting methodology, retained evidence, root causes, corrective actions, verification findings, and technical explanations.

### Evidence Interpretation

The guided practice source establishes the documented training scenarios and associated procedures.

The independent incident source establishes the separately documented incident findings and corrective actions.

Representative commands and conceptual diagrams are included to explain the associated troubleshooting techniques.

Supplementary explanations and operational safeguards provide additional technical context.

Expected results are not presented as complete verbatim terminal output.

No dedicated raw terminal transcripts or screenshots are reproduced.

The original documents remain the supporting references for their respective documentation categories.

## Scope & Limitations

The guided practice documentation covers six technical categories and 21 documented troubleshooting scenarios.

The six independently completed troubleshooting tickets are documented separately.

The following are not claimed:

- Twenty-one independently completed troubleshooting incidents.
- Twenty-seven independently completed incidents.
- Production support ticket experience.
- Comprehensive execution verification for every guided command.
- Exact CPU utilization measurements or process identifiers.
- Complete raw authentication log captures.
- Production infrastructure fault injection.
- Production application recovery.
- Comprehensive post-reboot service verification.
- Automated monitoring platform implementation.
- Enterprise incident management platform operation.
- Comprehensive security control implementation.
- Final guided storage image deletion or loop-device cleanup.
- Complete raw terminal evidence for every scenario.
- Independent execution of procedures documented only in guided practice.

The guided and independent documentation remains subject to the final repository-wide technical, confidentiality, integrity, and publication review.

## Final Status

| Documentation Area | Status |
|---|---|
| Guided practice categories | 6 documented |
| Guided troubleshooting scenarios | 21 documented |
| SSH troubleshooting | Documented |
| Network troubleshooting | Documented |
| Service and process troubleshooting | Documented |
| User and group administration | Documented |
| Storage and filesystem troubleshooting | Documented |
| Log and incident investigation | Documented |
| Conceptual troubleshooting diagrams | 4 included |
| Independent ticket relationships | 6 mapped |
| Independent incident evidence | Separately documented |
| Guided and independent classifications | Preserved |
| Production incident experience | Not claimed |

The guided practice exercises establish a structured foundation for Linux infrastructure troubleshooting, remote administration, service diagnostics, process management, filesystem analysis, access-control investigation, and log analysis.

The six independently completed troubleshooting tickets demonstrate the separate application of relevant diagnostic techniques, targeted corrective actions, and functional verification.

**Classification: Guided Linux Troubleshooting Practice.**

---

## Repository Navigation

- [Main Repository](../../README.md)
- [Server Deployment](../../01-server-deployment/)
- [System Administration](../../02-system-administration/)
- [Remote Administration](../../03-remote-administration/)
- [Troubleshooting](../)
- [Completed Independent Incidents](../completed-incidents/)
