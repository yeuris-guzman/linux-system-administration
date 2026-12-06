# Guided Linux Troubleshooting Practice

## Overview

This document presents the guided troubleshooting exercises developed during Homelab 1 — Ubuntu Server & Remote Administration.

The exercises reinforce systematic infrastructure troubleshooting through controlled failure conditions, diagnostic investigation, targeted remediation, and functional verification.

| Scenario | Technical area | Exercises |
|---|---|---:|
| 1 | SSH troubleshooting | 3 |
| 2 | Network connectivity | 5 |
| 3 | Services, processes, and systemd | 4 |
| 4 | Users, groups, and permissions | 3 |
| 5 | Storage and filesystems | 3 |
| 6 | Logs and incident investigation | 3 |
| **Total** | | **21** |

## Project Classification

These six guided practice scenarios comprise 21 individual troubleshooting exercises.

They are distinct from:

- The six foundational troubleshooting incidents summarized in the Primary Lab Document.
- The six independently completed troubleshooting tickets.

The guided exercises provide structured troubleshooting procedures and expected verification outcomes.

They are not presented as 21 independently completed incidents or as a collection of separately retained terminal-output captures.

For independent troubleshooting evidence, see the [Troubleshooting Portfolio](../README.md).

## Lab Environment

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 |
| Hypervisor | Oracle VirtualBox 7.2.14 |
| Guest operating system | Ubuntu Server 24.04 LTS |
| Virtual machine | Ubuntu-Server01 |
| Hostname | ubuntu-server01 |
| CPU allocation | 2 vCPUs |
| Memory allocation | 3 GB RAM |
| Virtual disk | 30 GB |
| Network mode | VirtualBox NAT |
| Network interface | enp0s3 |
| Guest IPv4 address | 10.0.2.15/24 |
| Default gateway | 10.0.2.2 |
| Host SSH endpoint | 127.0.0.1:2222 |
| Guest SSH port | TCP 22 |
| Administration account | labadmin |
| Permission-testing account | junior1 |
| Guided shared-access group | support |
| Guided configuration file | /opt/practice/app.conf |
| Guided storage image | /tmp/storage-lab.img |
| Guided storage mount point | /mnt/storage-lab |

The guided `support` group is distinct from the `linuxsupport` group used during foundational shared-directory administration.

The guided storage environment is also distinct from `/mnt/ticket006`, which was used during independent INC-006.

## Troubleshooting Methodology

Each exercise follows an evidence-based troubleshooting approach.

```mermaid
flowchart TD
    A["Identify reported symptom"] --> B["Inspect relevant system state"]
    B --> C["Collect diagnostic evidence"]
    C --> D["Isolate affected component"]
    D --> E["Identify likely cause"]
    E --> F["Implement targeted correction"]
    F --> G["Retest original operation"]
    G --> H{"Expected functionality restored?"}
    H -->|No| B
    H -->|Yes| I["Verify resulting system state"]
    I --> J["Document findings"]
```

The exercises emphasize:

- Inspecting before modifying.
- Troubleshooting infrastructure dependencies in layers.
- Distinguishing symptoms from causes.
- Making targeted corrections.
- Retesting after changes.
- Verifying actual functionality.
- Distinguishing runtime recovery from persistent configuration.
- Documenting evidence limitations.

See [Linux Troubleshooting Methodology](../../documentation/troubleshooting-methodology.md).

## Controlled Practice Safety

Several exercises intentionally introduce failures.

These procedures are intended for an authorized, isolated virtual machine rather than production infrastructure.

Before introducing a controlled failure:

- Confirm the intended system and affected resources.
- Preserve local console or alternative administrative access.
- Record the original configuration.
- Preserve appropriate configuration backups.
- Understand the recovery procedure.
- Avoid modifying unrelated services or data.
- Restore the intended lab configuration before continuing.

Commands containing placeholders such as `<PID>`, `<username>`, `<IP>`, `<PORT>`, or `<service>` require substitution with the appropriate verified value.

Supplementary safeguards are distinguished from the original guided procedures. Diagnostic explanations and decision trees provide additional technical context rather than separately retained execution evidence.

---

## Scenario 1 — SSH Troubleshooting

### Objective

Investigate SSH connectivity failures by distinguishing network reachability, service availability, listening ports, protocol negotiation, authentication, authorization, and functional remote access.

### Exercise 1.1 — SSH Service/Socket Inactive

#### Symptom

The SSH client cannot establish a connection because the SSH service and socket are inactive.

#### Diagnostic Investigation

Inspect the service and socket:

```bash
systemctl is-active ssh
systemctl is-active ssh.socket
```

Inspect the TCP listener:

```bash
sudo ss -tlnp | grep ':22'
```

Inspect SSH processes:

```bash
pgrep -a sshd
```

#### Interpretation

The combined failure condition consists of:

- Inactive SSH service.
- Inactive SSH socket.
- No expected TCP port 22 listener.
- No running SSH daemon.

Together, these observations support the conclusion that the SSH server is unavailable to accept the expected connection.

An inactive SSH service alone does not necessarily establish unavailability in a socket-activated configuration.

#### Resolution

Restore the documented SSH components:

```bash
sudo systemctl start ssh.socket
sudo systemctl start ssh
```

#### Verification

Repeat the relevant diagnostic checks:

```bash
systemctl is-active ssh
systemctl is-active ssh.socket
pgrep -a sshd
sudo ss -tlnp | grep ':22'
```

Perform an actual remote SSH connection using the appropriate lab account.

| Component | Expected result |
|---|---|
| SSH service | Active |
| SSH socket | Active |
| SSH daemon | Running in the documented configuration |
| TCP port 22 | Listening |
| Remote SSH login | Successful |

#### Key Lesson

Service state, process state, listener availability, and successful authentication represent different verification layers.

---

### Exercise 1.2 — Wrong SSH Port

#### Symptom

SSH connection attempts fail even though the server and SSH service are operational.

#### Diagnostic Investigation

From Windows PowerShell, test the intended endpoint:

```powershell
Test-NetConnection <IP> -Port <PORT>
```

The documented host-side forwarding endpoint is:

```powershell
Test-NetConnection 127.0.0.1 -Port 2222
```

Compare the known correct port with the suspected incorrect port.

#### Interpretation

| Observation | Diagnostic implication |
|---|---|
| Correct port succeeds; incorrect port fails | Investigate the client destination port or connection configuration. |
| Both ports fail | Investigate the network path, NAT forwarding, firewall, listener, or server availability. |
| TCP connection succeeds; SSH login fails | Investigate SSH negotiation, authentication, or account restrictions. |

The VirtualBox forwarding configuration maps host TCP port 2222 to guest TCP port 22.

```mermaid
flowchart LR
    A["Windows SSH client"] --> B["127.0.0.1:2222"]
    B --> C["VirtualBox NAT forwarding"]
    C --> D["10.0.2.15:22"]
    D --> E["OpenSSH server"]
```

#### Resolution

Correct the SSH destination port or relevant client configuration.

#### Verification

Retest TCP connectivity to the correct port.

Perform an actual SSH connection and verify successful login.

#### Key Lesson

A failed connection does not automatically indicate that the SSH server is down. The client may be targeting an incorrect endpoint.

---

### Exercise 1.3 — Authentication Failure

#### Symptom

The SSH client reaches the server but authentication fails with an error such as:

```text
Permission denied
```

#### Diagnostic Investigation

From PowerShell:

```powershell
Test-NetConnection <IP> -Port <PORT>
```

On Ubuntu:

```bash
systemctl is-active ssh
sudo ss -tlnp | grep ':22'
```

Inspect the intended user:

```bash
id <username>
```

#### Interpretation

When TCP connectivity works, the SSH service is available, the expected listener exists, and the account is recognized, investigate SSH negotiation, authentication, and authorization rather than immediately modifying network configuration.

Potential investigation areas include:

- Incorrect credentials.
- SSH key configuration.
- Account restrictions.
- Authentication policy.
- User authorization.

The existence of an account does not establish that the account is authorized to log in through SSH.

#### Resolution

Identify and correct the specific authentication or authorization problem.

Do not weaken authentication policy merely to bypass a failed login.

#### Verification

Repeat the SSH login using the intended account and approved authentication method.

Confirm successful authentication and the expected session context.

#### Key Lesson

Successful TCP connectivity does not establish successful SSH authentication.

---

### Master SSH Troubleshooting Decision Tree

```mermaid
flowchart TD
    A["SSH connection fails"] --> B["Inspect intended destination and network path"]
    B --> C{"TCP endpoint reachable?"}
    C -->|No| D["Inspect NAT, firewall, service, socket and listener"]
    C -->|Yes| E{"SSH protocol negotiation succeeds?"}
    E -->|No| F["Inspect client diagnostics and protocol configuration"]
    E -->|Yes| G{"Authentication succeeds?"}
    G -->|No| H["Inspect user, credentials and authentication policy"]
    G -->|Yes| I{"Account and session access permitted?"}
    I -->|No| J["Inspect authorization and account restrictions"]
    I -->|Yes| K["Verify successful remote session"]
    D --> L["Apply targeted correction"]
    F --> L
    H --> L
    J --> L
    L --> B
```

This diagram represents conceptual troubleshooting layers. Authentication and authorization checks can overlap during SSH connection establishment.

### Fast Troubleshooting Reference

| Investigation | Command or action |
|---|---|
| Host TCP connectivity | `Test-NetConnection 127.0.0.1 -Port 2222` |
| SSH service state | `systemctl is-active ssh` |
| SSH socket state | `systemctl is-active ssh.socket` |
| TCP listener | `sudo ss -tlnp` |
| SSH processes | `pgrep -a sshd` |
| User identity | `id <username>` |
| Functional verification | Actual SSH login |

### Certification Connections

- **CompTIA A+:** Structured troubleshooting and remote access.
- **CompTIA Network+:** TCP connectivity, ports, NAT forwarding, and service reachability.
- **CompTIA Security+:** Authentication, authorization, and secure remote administration.
- **Linux administration:** systemd, process inspection, socket inspection, and OpenSSH.

See [SSH Configuration & Troubleshooting](../../03-remote-administration/ssh-configuration-and-troubleshooting.md).

---

## Scenario 2 — Network Connectivity Troubleshooting

### Objective

Investigate connectivity failures by inspecting interface state, IPv4 addressing, routing, gateway reachability, external connectivity, and DNS resolution.

Network fault replication must be performed with local console or alternative recovery access available.

### Exercise 2.1 — Network Interface Down

#### Symptom

The server loses network connectivity because the intended network interface is down.

#### Diagnostic Investigation

```bash
ip link show enp0s3
ip addr show enp0s3
ping -c 4 8.8.8.8
```

Inspect whether the interface is administratively enabled and whether the expected addressing and connectivity are available.

An administratively enabled interface does not independently establish operational link connectivity.

#### Controlled Failure Replication

```bash
sudo ip link set enp0s3 down
```

This operation can interrupt remote administration.

#### Resolution

```bash
sudo ip link set enp0s3 up
```

#### Verification

```bash
ip link show enp0s3
ip addr show enp0s3
ping -c 4 8.8.8.8
```

Confirm interface recovery, expected addressing, and external connectivity.

If addressing or routing does not recover automatically, investigate the corresponding network configuration rather than assuming that enabling the interface restored every dependency.

#### Key Lesson

Interface state is a foundational network dependency, but interface recovery alone does not establish complete connectivity.

---

### Exercise 2.2 — Missing IPv4 Address

#### Symptom

The interface is available, but the expected IPv4 address is missing.

#### Diagnostic Investigation

```bash
ip link show enp0s3
ip -4 addr show enp0s3
ip route
ping -c 4 8.8.8.8
```

#### Interpretation

An operational interface without the required IPv4 configuration may be unable to communicate through the intended IPv4 network.

Investigate address assignment and persistent network configuration.

#### Controlled Failure Replication

```bash
sudo ip -4 addr flush dev enp0s3
```

This removes IPv4 addresses from the selected interface and may interrupt active network sessions.

#### Resolution

Reapply the documented Netplan configuration:

```bash
sudo netplan apply
```

#### Verification

```bash
ip -4 addr show enp0s3
ip route
ping -c 4 8.8.8.8
```

Confirm that the expected IPv4 address and routing configuration are restored.

#### Key Lesson

Interface availability and IP address assignment are separate troubleshooting layers.

Runtime address removal does not necessarily modify persistent Netplan configuration.

---

### Exercise 2.3 — Missing Default Route

#### Symptom

The server can communicate with its local network but cannot reach an external IPv4 destination.

#### Diagnostic Investigation

```bash
ip link show enp0s3
ip -4 addr show enp0s3
ip route
ping -c 4 10.0.2.2
ping -c 4 8.8.8.8
```

#### Interpretation

| Observation | Meaning |
|---|---|
| Interface available | Basic interface state is present. |
| Valid IPv4 address | Expected addressing is present. |
| Gateway reachable | Communication with the local gateway is available. |
| Default route missing | No default path exists for destinations without a more specific route. |
| External connectivity fails | Investigate routing and upstream connectivity. |

Local communication can remain available through a connected subnet route even when the default route is absent.

#### Controlled Failure Replication

```bash
sudo ip route del default via 10.0.2.2
```

#### Resolution

```bash
sudo ip route add default via 10.0.2.2 dev enp0s3
```

Inspect the existing routing table before modifying routes to avoid unintended conflicts.

#### Verification

```bash
ip route
ping -c 4 10.0.2.2
ping -c 4 8.8.8.8
```

Confirm that the expected default route exists and that both local gateway and external connectivity are available.

#### Key Lesson

Successful local connectivity does not establish successful external connectivity.

The documented route correction modifies runtime routing. Persistent configuration requires separate consideration.

---

### Exercise 2.4 — DNS Resolution Failure

#### Symptom

External IPv4 connectivity works, but hostname resolution fails.

#### Diagnostic Investigation

```bash
ping -c 4 8.8.8.8
ping -c 4 google.com
resolvectl status
resolvectl query google.com
```

#### Interpretation

Successful communication with an external IP address combined with failed hostname resolution supports investigation of DNS configuration and resolver behavior.

A failed hostname-based ping alone does not establish a DNS failure because ICMP filtering or destination behavior can also affect the result.

Use a direct resolver query to investigate name resolution.

#### Controlled Failure Replication

Configure an intentionally unsuitable DNS server for the isolated lab:

```bash
sudo resolvectl dns enp0s3 192.0.2.1
sudo resolvectl flush-caches
```

Inspect the resulting resolver configuration:

```bash
resolvectl status
```

The address `192.0.2.1` belongs to an IPv4 documentation range and is used here as a controlled failure example.

#### Resolution

The original guided exercise documents that applying Netplan did not remove the manually configured runtime DNS override in this environment.

The attempted configuration reapplication was:

```bash
sudo netplan apply
```

The documented recovery command was:

```bash
sudo resolvectl revert enp0s3
```

This removes manually configured per-link resolver settings and allows the applicable resolver configuration to be restored.

#### Verification

```bash
resolvectl status
ping -c 4 8.8.8.8
ping -c 4 google.com
resolvectl query google.com
```

Confirm the expected resolver configuration and successful hostname resolution.

#### Runtime DNS Lesson

The observed behavior demonstrates that persistent network configuration and manually applied runtime resolver settings can represent separate configuration layers.

The behavior observed in this lab should not be generalized to every Netplan or systemd-resolved configuration.

#### Key Lesson

When external IP connectivity works but hostname resolution fails, investigate DNS before unnecessarily modifying interface or routing configuration.

---

### Exercise 2.5 — NOC-Style Network Incident

#### Symptom

A server is reported as unable to communicate with an external destination.

The objective is to isolate the affected network layer without immediately restarting services or changing configuration.

#### Diagnostic Investigation

```bash
ip link show enp0s3
ip -4 addr show enp0s3
ip route
ping -c 4 10.0.2.2
ping -c 4 8.8.8.8
```

#### Evidence-Based Reasoning

| Diagnostic observation | Next consideration |
|---|---|
| Interface unavailable | Investigate interface and link state. |
| IPv4 address missing | Investigate address assignment. |
| Required route missing | Investigate routing configuration. |
| Gateway unreachable | Investigate local connectivity and gateway behavior. |
| Gateway reachable; external destination fails | Investigate routing, gateway forwarding, or upstream connectivity. |
| External IP reachable; hostname fails | Investigate DNS resolution. |
| Network and DNS tests succeed | Investigate the affected application or service. |

Each successful diagnostic test narrows the investigation.

It does not necessarily eliminate every possible fault within that layer.

#### Resolution

Apply the correction supported by the collected evidence.

Do not assume a particular root cause before completing the relevant diagnostic investigation.

#### Verification

```bash
ip route
ping -c 4 10.0.2.2
ping -c 4 8.8.8.8
```

Then verify the originally affected application or service.

#### Interview-Level Explanation

I would inspect interface state, IPv4 addressing, routing, gateway connectivity, and external reachability in a logical sequence. Each successful test helps narrow the possible causes. Once the affected layer is identified, I would apply a targeted correction and verify the original failed operation.

#### Key Lesson

A systematic diagnostic sequence is more reliable than immediately restarting networking or changing unrelated configuration.

---

### Master Network Troubleshooting Decision Tree

```mermaid
flowchart TD
    A["Connectivity failure"] --> B{"Interface available?"}
    B -->|No| C["Investigate interface state"]
    B -->|Yes| D{"Expected IPv4 address present?"}
    D -->|No| E["Investigate address assignment"]
    D -->|Yes| F{"Required route present?"}
    F -->|No| G["Investigate routing"]
    F -->|Yes| H{"Gateway reachable?"}
    H -->|No| I["Investigate local network path"]
    H -->|Yes| J{"External IP reachable?"}
    J -->|No| K["Investigate gateway or upstream path"]
    J -->|Yes| L{"Hostname resolution works?"}
    L -->|No| M["Investigate DNS"]
    L -->|Yes| N["Investigate affected application"]
    C --> O["Retest after correction"]
    E --> O
    G --> O
    I --> O
    K --> O
    M --> O
    N --> O
```

ICMP results must be interpreted in context because filtering can affect reachability tests.

### Fast Troubleshooting Reference

| Layer | Command |
|---|---|
| Interface | `ip link show enp0s3` |
| IPv4 address | `ip -4 addr show enp0s3` |
| Routing | `ip route` |
| Gateway | `ping -c 4 10.0.2.2` |
| External IP | `ping -c 4 8.8.8.8` |
| Resolver configuration | `resolvectl status` |
| DNS query | `resolvectl query google.com` |

### Certification Connections

- **CompTIA A+:** Network troubleshooting methodology and operating-system configuration.
- **CompTIA Network+:** Interface state, IPv4 addressing, routing, gateways, DNS, and layered troubleshooting.
- **CompTIA Security+:** Recognition of network configuration and availability issues.
- **Linux administration:** iproute2, Netplan, systemd-resolved, and runtime network configuration.

See [Network Configuration & Connectivity Verification](../../01-server-deployment/network-configuration.md).

---

## Scenario 3 — Services, Processes & systemd Troubleshooting

### Objective

Investigate service availability, startup configuration, configuration errors, and resource-consuming processes.

### Exercise 3.1 — Service Stopped

#### Symptom

A service-dependent operation fails because the required cron service is stopped.

#### Diagnostic Investigation

```bash
systemctl is-active cron
systemctl status cron
pgrep -a cron
journalctl -u cron -b
```

#### Interpretation

Service state and process inspection establish whether the scheduler is currently operating.

Journal information provides historical context concerning service activity, shutdown, or failure.

A clean service shutdown does not independently establish who initiated it.

#### Controlled Failure Replication

```bash
sudo systemctl stop cron
```

#### Resolution

```bash
sudo systemctl start cron
```

#### Verification

```bash
systemctl is-active cron
systemctl status cron
pgrep -a cron
```

Confirm that the service is active and the expected process exists.

These checks establish scheduler availability. Successful execution of a specific scheduled workload requires separate functional verification.

#### Key Lesson

Inspect service state, process state, and logs before implementing a correction.

---

### Exercise 3.2 — Service Disabled at Boot

#### Symptom

A service may operate during the current session but lack the intended startup configuration.

#### Diagnostic Investigation

```bash
systemctl is-active cron
systemctl is-enabled cron
```

#### Interpretation

| State | Meaning |
|---|---|
| Active | The service is currently active. |
| Enabled | Applicable enablement configuration is present. |
| Inactive | The service is not currently active. |
| Disabled | The applicable enablement configuration is absent. |

An active service can be disabled, and an enabled service can be inactive.

#### Controlled Failure Replication

```bash
sudo systemctl disable cron
```

Disabling the service does not necessarily stop an already running service.

#### Resolution

```bash
sudo systemctl enable cron
```

#### Verification

```bash
systemctl is-active cron
systemctl is-enabled cron
```

#### Combined Operations

The guided reference also includes:

```bash
sudo systemctl enable --now cron
sudo systemctl disable --now cron
```

These combine enablement or disablement with the corresponding runtime operation.

They are reference commands and should not both be executed as part of a single recovery procedure.

#### Key Lesson

Runtime activity and startup configuration must be verified separately.

Enablement does not independently prove successful startup after reboot.

---

### Exercise 3.3 — Service Fails Due to Bad Configuration

#### Symptom

The SSH service fails to start because its configuration contains an invalid directive.

#### Diagnostic Investigation

```bash
systemctl status ssh
sudo sshd -t
journalctl -u ssh -b
```

#### Interpretation

The service status identifies the operational failure.

Configuration validation and journal information help determine whether invalid configuration is responsible.

#### Controlled Failure Replication

Perform this exercise from the local VM console.

Preserve the original configuration using the documented backup command:

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.practice-backup
```

Supplementary safeguard: confirm that the backup destination does not contain an existing recovery copy that must be preserved.

The exercise specifies adding the following intentionally invalid directive to `/etc/ssh/sshd_config`:

```text
ThisIsNotAValidSSHOption yes
```

Validate the configuration:

```bash
sudo sshd -t
```

Then introduce the controlled service failure:

```bash
sudo systemctl stop ssh
sudo systemctl stop ssh.socket
sudo systemctl start ssh
```

The invalid directive is intended to cause configuration validation and service startup to fail.

#### Resolution

Remove the intentionally invalid directive.

Validate the corrected configuration:

```bash
sudo sshd -t
```

A successful validation normally produces no output. The command's successful exit status should also be considered.

Restore the documented service and socket:

```bash
sudo systemctl start ssh
sudo systemctl start ssh.socket
```

#### Verification

```bash
systemctl is-active ssh
sudo ss -tlnp | grep ':22'
```

From Windows PowerShell:

```powershell
ssh -p 2222 junior1@127.0.0.1
```

Confirm successful remote login.

The verification account documented for this guided exercise is `junior1`.

#### Key Lesson

Configuration validation, service activity, listener availability, and successful remote login establish different aspects of recovery.

---

### Exercise 3.4 — Process Consuming Excessive CPU

#### Symptom

System performance degrades because a process consumes excessive CPU resources.

#### Diagnostic Investigation

```bash
uptime
free -h
top
pgrep -a yes
```

Inspect the identified process:

```bash
ps -p <PID> -o pid,ppid,%cpu,%mem,cmd
```

#### Interpretation

A running process is not necessarily a healthy or appropriately behaving workload.

Investigate the relationship between process activity, resource consumption, and the reported performance problem.

Load average is not a CPU utilization percentage.

#### Controlled Failure Replication

```bash
yes > /dev/null &
```

This creates a CPU-intensive background process.

Use only the isolated lab environment and terminate the controlled workload promptly after collecting the required evidence.

#### Resolution

Identify the correct process:

```bash
pgrep -a yes
```

Confirm the intended PID before requesting termination:

```bash
kill <PID>
```

Normal `kill` sends SIGTERM by default.

Do not immediately use SIGKILL when orderly termination is sufficient.

#### Verification

```bash
pgrep -a yes
top
uptime
```

Confirm that the controlled workload has terminated and that CPU activity returns toward the expected baseline.

Load averages can remain elevated temporarily because they represent historical averaging windows.

#### Key Lesson

Process identification and resource analysis should precede termination.

A successful termination command must be followed by verification.

---

### Master Service & Process Troubleshooting Decision Tree

```mermaid
flowchart TD
    A["Service or performance problem"] --> B{"Required service active?"}
    B -->|No| C["Inspect status and journal"]
    C --> D["Validate configuration and dependencies"]
    D --> E["Apply targeted correction"]
    B -->|Yes| F{"Expected functionality available?"}
    F -->|No| G["Inspect processes, listeners and dependencies"]
    F -->|Yes| H{"Performance abnormal?"}
    H -->|Yes| I["Inspect CPU, memory and processes"]
    I --> J["Identify responsible workload"]
    J --> E
    G --> E
    H -->|No| K["Verify required startup configuration"]
    E --> L["Retest original operation"]
    L --> K
```

### Fast Troubleshooting Reference

| Investigation | Command |
|---|---|
| Service activity | `systemctl is-active <service>` |
| Service details | `systemctl status <service>` |
| Startup configuration | `systemctl is-enabled <service>` |
| Service journal | `journalctl -u <service> -b` |
| SSH configuration | `sudo sshd -t` |
| Live resource usage | `top` |
| System load | `uptime` |
| Memory | `free -h` |
| Process identification | `pgrep -a <process>` |

### Certification Connections

- **CompTIA A+:** Operating-system services, performance, and troubleshooting.
- **CompTIA Network+:** Availability of network-facing services and listening endpoints.
- **CompTIA Security+:** Configuration integrity, controlled remediation, and service availability.
- **Linux administration:** systemd, process management, signals, resource inspection, and journal analysis.

See:

- [Process & Service Management](../../02-system-administration/process-and-service-management.md)
- [Scheduled Task Administration](../../02-system-administration/scheduled-task-administration.md)

---

## Scenario 4 — Users, Groups & Permissions Troubleshooting

### Objective

Investigate Linux access failures by distinguishing file ownership, applicable permission classes, group membership, and active session credentials.

The exercises use:

```text
/opt/practice/app.conf
```

The affected user is `junior1`.

Administrative changes should be performed from the authorized administrative account, while functional access tests should be performed under the affected user's context.

Return to the administrative session before performing privileged corrective actions.

### Exercise 4.1 — Incorrect File Ownership

#### Symptom

The intended user cannot modify the configuration file because it has incorrect ownership and the applicable permissions do not allow the operation.

#### Diagnostic Investigation

```bash
ls -l /opt/practice/app.conf
id junior1
```

The documented initial permission mode is:

```text
-rw-r--r--
```

This corresponds to mode 0644.

| Permission class | Permissions |
|---|---|
| Owner | Read and write |
| Group | Read only |
| Other | Read only |

The file is owned by root rather than the intended user.

#### Interpretation

The owner has write permission, but `junior1` is not the owner and cannot use the owner's permission bits.

Under the documented permission configuration, neither the group nor other permission class provides write access.

Inspect the file owner, group owner, permission bits, and intended access policy before modifying ownership.

#### Controlled Failure Replication

The original exercise creates the file using:

```bash
sudo touch /opt/practice/app.conf
```

This assumes that the parent directory exists and that the file is newly created.

If the file already exists, `touch` does not change its ownership. Verify the actual file state before proceeding.

Test access as the affected user:

```bash
su - junior1
echo "test-setting=true" >> /opt/practice/app.conf
```

Expected failure:

```text
Permission denied
```

#### Resolution

Return to the authorized administrative session and correct ownership:

```bash
sudo chown junior1:junior1 /opt/practice/app.conf
```

This correction is appropriate because the intended access policy for this exercise assigns ownership to `junior1`.

Changing ownership is not a universal requirement for resolving permission failures.

#### Verification

Inspect the resulting ownership:

```bash
ls -l /opt/practice/app.conf
```

Retest as the affected user:

```bash
su - junior1
echo "test-setting=true" >> /opt/practice/app.conf
cat /opt/practice/app.conf
```

Confirm that the append succeeds and the expected content is readable.

#### Key Lesson

Ownership determines which permission class may apply, but correct ownership alone does not guarantee the required access.

---

### Exercise 4.2 — Incorrect File Permissions

#### Symptom

The intended user owns the file but cannot modify it because owner write permission is missing.

#### Diagnostic Investigation

```bash
id junior1
ls -l /opt/practice/app.conf
```

#### Controlled Failure Replication

```bash
sudo chmod u-w /opt/practice/app.conf
```

Test as the affected user:

```bash
su - junior1
echo "another-setting=true" >> /opt/practice/app.conf
```

Expected result:

```text
Permission denied
```

Test reading the file:

```bash
cat /opt/practice/app.conf
```

The original exercise distinguishes successful reading from failed writing.

#### Interpretation

The user has the intended ownership but lacks the permission required for modification.

The failure is therefore different from the incorrect-ownership exercise.

#### Resolution

Return to the administrative session and restore owner write permission:

```bash
sudo chmod u+w /opt/practice/app.conf
```

#### Verification

```bash
ls -l /opt/practice/app.conf
```

Retest as the affected user:

```bash
su - junior1
echo "another-setting=true" >> /opt/practice/app.conf
cat /opt/practice/app.conf
```

Confirm successful modification and readable content.

#### Key Lesson

Read and write permissions authorize different operations.

Successful reading does not establish write access.

---

### Exercise 4.3 — User Missing Required Group Membership

#### Symptom

The shared file has the intended group ownership and group write permission, but the affected user lacks the required group membership.

#### Diagnostic Investigation

```bash
ls -l /opt/practice/app.conf
id junior1
```

#### Controlled Failure Replication

Configure the shared file:

```bash
sudo chown root:support /opt/practice/app.conf
sudo chmod 664 /opt/practice/app.conf
```

This exercise assumes that the `support` group exists and that `junior1` does not already have the relevant active group credentials.

Test as the affected user:

```bash
su - junior1
echo "support-setting=true" >> /opt/practice/app.conf
```

Expected result:

```text
Permission denied
```

#### Interpretation

Mode 0664 provides:

| Permission class | Permissions |
|---|---|
| Owner | Read and write |
| Group | Read and write |
| Other | Read only |

The affected user cannot use the group write permission unless the relevant group credentials apply.

#### Resolution

Return to the authorized administrative session:

```bash
sudo usermod -aG support junior1
```

The options mean:

- `-a`: Append to the existing supplementary group list.
- `-G`: Specify supplementary groups.

#### Verification

Start a new login session:

```bash
su - junior1
```

Inspect the current session credentials:

```bash
id
```

Confirm that the `support` group is present.

Retest the original operation:

```bash
echo "support-setting=true" >> /opt/practice/app.conf
cat /opt/practice/app.conf
```

#### Important Session Distinction

```bash
id junior1
```

This inspects the account's identity and group information.

```bash
id
```

This inspects the credentials associated with the current execution context.

A recently modified group membership may not be reflected in an existing session.

#### Key Lesson

Correct resource permissions do not establish access unless the intended user has the applicable active credentials.

---

### Linux Permission Troubleshooting Reference

Example:

```text
-rw-rw-r--
```

| Component | Meaning |
|---|---|
| `-` | Regular file |
| `rw-` | Owner permissions |
| `rw-` | Group permissions |
| `r--` | Other permissions |

For ordinary discretionary permission checks, the applicable owner, group, or other class is selected according to the relevant credentials and resource ownership.

The classes are not simply added together.

Additional ACLs, privileged access, capabilities, parent-directory permissions, and other security controls can affect the final decision.

### Master Permission Troubleshooting Decision Tree

```mermaid
flowchart TD
    A["Permission denied"] --> B["Identify affected user and requested operation"]
    B --> C["Establish intended access policy"]
    C --> D["Inspect active credentials and resource ownership"]
    D --> E["Determine applicable permission class"]
    E --> F{"Ownership matches intended policy?"}
    F -->|No| G["Correct ownership if authorized and necessary"]
    F -->|Yes| H{"Required group credentials present if applicable?"}
    H -->|No| I["Correct authorized membership and refresh session"]
    H -->|Yes| J{"Applicable permissions allow operation?"}
    J -->|No| K["Apply targeted permission correction"]
    J -->|Yes| L["Inspect ACLs, parent directories and other restrictions"]
    G --> M["Retest as affected user"]
    I --> M
    K --> M
    L --> M
    M --> N{"Operation succeeds?"}
    N -->|No| D
    N -->|Yes| O["Verify intended access policy"]
```

A user does not necessarily need to own a file to have legitimate access.

Ownership, group membership, and permission changes must reflect the intended authorization policy.

### Fast Troubleshooting Reference

| Investigation | Command |
|---|---|
| Current credentials | `id` |
| Account information | `id junior1` |
| File ownership and permissions | `ls -l /opt/practice/app.conf` |
| Ownership correction | `chown` |
| Permission correction | `chmod` |
| Supplementary group assignment | `usermod -aG` |
| New login session | `su - junior1` |
| Functional verification | Repeat the original access operation |

### Certification Connections

- **CompTIA A+:** Operating-system accounts, file permissions, and troubleshooting.
- **CompTIA Security+:** Authorization, least privilege, and access control.
- **Linux administration:** User identities, ownership, permission classes, group membership, and session credentials.

See [Users, Groups & Permissions](../../02-system-administration/users-groups-and-permissions.md).

---

## Scenario 5 — Storage & Filesystem Troubleshooting

### Objective

Distinguish filesystem data-block exhaustion, inode exhaustion, and missing mount conditions.

These exercises use a disposable file-backed ext4 filesystem.

They must not be performed against production storage, the guest root filesystem, or any image containing required data.

### Guided Storage Environment

```mermaid
flowchart TD
    A["Disposable 100 MiB image"] --> B["/tmp/storage-lab.img"]
    B --> C["Loop-backed ext4 filesystem"]
    C --> D["/mnt/storage-lab"]
    D --> E["Data-block exhaustion"]
    D --> F["Inode exhaustion"]
    D --> G["Missing mount"]
```

The guided storage image is distinct from the filesystem investigated during independent INC-006.

### Supplementary Storage Safety Requirements

Before formatting, filling, or deleting files:

- Confirm that the image path refers to the intended disposable lab file.
- Confirm that the image does not contain required data.
- Confirm that the image is not already attached to an active filesystem that would be damaged by formatting.
- Confirm that the intended mount point is not associated with unrelated storage.
- Verify the loop device and its backing image.
- Confirm that sufficient host and guest storage remains available.
- Inspect the intended deletion targets.
- Preserve required application data and diagnostic evidence.

Useful supplementary checks include:

```bash
findmnt --mountpoint /mnt/storage-lab
lsblk -f
sudo losetup -a
```

The mount-point check must identify the intended filesystem before capacity-exhaustion or inode-exhaustion commands are executed.

If the filesystem is not mounted, stop the exercise and investigate.

Otherwise, writing beneath `/mnt/storage-lab` could consume resources on the underlying filesystem.

These safeguards supplement the original guided procedure.

---

### Exercise 5.1 — Filesystem / Disk Space Full

#### Symptom

An application cannot create or extend files because the affected filesystem has insufficient available data-block capacity.

The expected failure includes:

```text
No space left on device
```

#### Diagnostic Investigation

```bash
df -h
sudo du -sh /mnt/storage-lab/*
```

Expected diagnostic observations include:

- Filesystem utilization approximately 100%.
- Available filesystem capacity approximately zero.
- The generated `fillfile` identified as the principal storage consumer.

#### Interpretation

The `df` command reports filesystem-level capacity and usage.

The `du` command estimates storage consumption associated with selected filesystem entries.

Their results can differ because of filesystem metadata, sparse files, hard links, deleted-but-open files, and other filesystem behavior.

#### Controlled Failure Replication

Create the disposable practice image:

```bash
sudo truncate -s 100M /tmp/storage-lab.img
sudo mkfs.ext4 -F /tmp/storage-lab.img
sudo mkdir -p /mnt/storage-lab
sudo mount -o loop /tmp/storage-lab.img /mnt/storage-lab
```

The `100M` argument represents 100 MiB with the documented GNU utility syntax.

Formatting the image destroys any existing filesystem contents within that image.

Verify the intended mounted filesystem before proceeding.

The original guided exercise fills the isolated filesystem using:

```bash
sudo dd if=/dev/zero of=/mnt/storage-lab/fillfile bs=1M
```

This command intentionally writes until the operation encounters a limiting condition.

Do not execute it unless the intended disposable filesystem has been verified.

The expected capacity-exhaustion error is:

```text
No space left on device
```

Confirm the affected filesystem's utilization:

```bash
df -h /mnt/storage-lab
```

#### Resolution

Remove the controlled fill file:

```bash
sudo rm /mnt/storage-lab/fillfile
```

#### Verification

```bash
df -h /mnt/storage-lab
```

Perform the documented functional write test:

```bash
echo "storage test" | sudo tee /mnt/storage-lab/test.txt
cat /mnt/storage-lab/test.txt
```

Confirm recovered filesystem capacity and successful test-file writing.

The use of `sudo tee` establishes a privileged write test rather than ordinary-user write authorization.

#### Key Lesson

Available capacity and successful file operations should both be verified after storage remediation.

---

### Exercise 5.2 — Inode Exhaustion

#### Symptom

File creation fails despite available filesystem data-block capacity.

#### Diagnostic Investigation

```bash
df -h /mnt/storage-lab
df -i /mnt/storage-lab
```

#### Interpretation

A filesystem can have available data blocks but lack the metadata resources required to create new files.

On the documented ext4 practice filesystem, inode exhaustion can prevent file creation even when data-block usage is relatively low.

#### Controlled Failure Replication

Verify that the intended disposable image is mounted.

Before generating test files:

- Confirm that the `file_*` namespace does not contain existing or unrelated files.
- Confirm that the verification target `newfile` does not already exist.
- Confirm that the intended cleanup operation will affect only disposable exercise files.

These are supplementary safeguards.

The original guided exercise uses:

```bash
sudo bash -c 'i=1; while touch /mnt/storage-lab/file_$i 2>/dev/null; do i=$((i+1)); done; echo "Stopped at file $i"'
```

This loop attempts to create sequentially named files until a `touch` operation fails.

If matching files already exist, `touch` may update their timestamps instead of allocating new inodes.

The stopping condition alone does not prove inode exhaustion. The command suppresses error output, and other conditions could also cause failure.

Inspect both filesystem capacity and inode availability:

```bash
df -h /mnt/storage-lab
df -i /mnt/storage-lab
```

The expected inode exhaustion condition includes zero available inodes and approximately 100% inode utilization.

The documented file-creation test is:

```bash
sudo touch /mnt/storage-lab/newfile
```

Expected error:

```text
No space left on device
```

For this test to demonstrate failed new-file creation, the target must not already exist.

#### Resolution

Inspect the intended generated files before cleanup.

The original cleanup command is:

```bash
sudo rm -f /mnt/storage-lab/file_*
```

This operation must be limited to authorized disposable exercise files.

The wildcard is expanded by the invoking shell before `sudo` runs.

Removing files may not immediately release their inodes if additional hard links or open file references remain.

#### Verification

```bash
df -i /mnt/storage-lab
df -h /mnt/storage-lab
sudo touch /mnt/storage-lab/newfile
ls -l /mnt/storage-lab/newfile
```

Confirm recovered inode availability and successful creation of the intended new file.

#### Key Lesson

A filesystem can report available storage capacity while being unable to create additional files.

Inspect both data-block capacity and inode availability.

---

### Exercise 5.3 — Filesystem Not Mounted

#### Symptom

An expected filesystem or its contents are unavailable because the filesystem is not mounted at the intended location.

#### Diagnostic Investigation

```bash
findmnt /mnt/storage-lab
lsblk -f
losetup -a
```

Inspect whether the expected filesystem is mounted and whether the backing storage remains available.

Additional privileged loop-device inspection may be required depending on the environment.

#### Interpretation

The existence of a directory does not establish that a filesystem is mounted there.

An unmounted filesystem does not necessarily indicate deleted data.

Writing to an unmounted mount-point directory can place data on the underlying filesystem instead.

#### Controlled Failure Replication

Leave the mounted filesystem's directory before unmounting:

```bash
cd ~
sudo umount /mnt/storage-lab
```

Inspect the mount state:

```bash
findmnt /mnt/storage-lab
```

#### Resolution

Remount the documented disposable image:

```bash
sudo mount -o loop /tmp/storage-lab.img /mnt/storage-lab
```

#### Verification

```bash
findmnt /mnt/storage-lab
ls -l /mnt/storage-lab
```

Confirm that the mount corresponds to the intended disposable filesystem before writing.

Perform the documented functional write test:

```bash
echo "mount test" | sudo tee /mnt/storage-lab/mount-test.txt
cat /mnt/storage-lab/mount-test.txt
```

Confirm that the intended filesystem is mounted and that the privileged test write succeeds.

#### Key Lesson

Verify mount state before investigating apparently missing filesystem contents or performing storage modifications.

---

### Data-Block Exhaustion vs. Inode Exhaustion

| Diagnostic characteristic | Data-block exhaustion | Inode exhaustion |
|---|---|---|
| Available data blocks | Exhausted or insufficient | May remain available |
| Available inodes | May remain available | Exhausted |
| Possible error | No space left on device | No space left on device |
| Primary inspection | `df -h` | `df -i` |
| Typical controlled cause | Large fill file | Large number of small files |
| Recovery verification | Available capacity and functional write | Available inodes and new-file creation |

The same error message can result from different underlying storage conditions.

The error message alone does not establish which filesystem resource has been exhausted.

### Master Storage Troubleshooting Decision Tree

```mermaid
flowchart TD
    A["Storage operation fails"] --> B{"Expected filesystem mounted?"}
    B -->|No| C["Inspect mount and backing storage"]
    B -->|Yes| D{"Sufficient available data blocks?"}
    D -->|No| E["Investigate storage consumption"]
    D -->|Yes| F{"Available inodes?"}
    F -->|No| G["Investigate inode consumption"]
    F -->|Yes| H["Inspect permissions, quotas and other restrictions"]
    C --> I["Apply targeted correction"]
    E --> I
    G --> I
    H --> I
    I --> J["Verify filesystem state"]
    J --> K["Retest original operation"]
```

### Fast Troubleshooting Reference

| Investigation | Command |
|---|---|
| Filesystem capacity | `df -h` |
| Inode availability | `df -i` |
| Storage consumers | `du -sh` |
| Mount information | `findmnt` |
| Exact mount-point inspection | `findmnt --mountpoint /mnt/storage-lab` |
| Block devices and filesystem information | `lsblk -f` |
| Loop-device relationships | `losetup -a` |
| Functional verification | Controlled file creation and reading |

### Certification Connections

- **CompTIA A+:** Storage, filesystems, and operating-system troubleshooting.
- **CompTIA Security+:** Availability, controlled remediation, and data protection.
- **Linux administration:** Filesystem capacity, inode allocation, mount management, loop-backed storage, and functional verification.

See [Storage & Filesystem Management](../../02-system-administration/storage-and-filesystem-management.md).

---

## Scenario 6 — Logs & Incident Investigation

### Objective

Investigate authentication failures, historical service errors, and system-wide abnormal events using service state, journal information, timestamps, severity filtering, and supporting evidence.

### Exercise 6.1 — Failed SSH Authentication Investigation

#### Symptom

An SSH login attempt fails despite the service being available.

The controlled authentication failure in this exercise is caused by an incorrect password.

#### Diagnostic Investigation

```bash
systemctl is-active ssh
sudo ss -tlnp | grep ':22'
```

Inspect recent SSH journal entries:

```bash
sudo journalctl -u ssh -b --since "10 minutes ago"
```

Filter relevant failed-authentication messages:

```bash
sudo journalctl -u ssh -b --since "10 minutes ago" | grep -i "failed"
```

#### Interpretation

Service activity and listener availability establish that the SSH server is available at the inspected layers.

Authentication logs provide additional evidence concerning the failed login.

The documented controlled failure involves an incorrect password. Other authentication failures can involve SSH keys, account restrictions, or authentication policy.

Text filtering may omit relevant messages that use different wording.

Review the unfiltered time-bounded journal when necessary.

#### Controlled Failure Replication

From Windows PowerShell:

```powershell
ssh -p 2222 junior1@127.0.0.1
```

Enter an intentionally incorrect password for the authorized test account.

Do not repeatedly generate failed login attempts or bypass applicable authentication protections.

#### Evidence Investigation

```bash
sudo journalctl -u ssh -b --since "10 minutes ago"
sudo journalctl -u ssh -b --since "10 minutes ago" | grep -i "failed"
```

Correlate the authentication attempt with the relevant timestamp and account information.

#### Resolution

Use the correct password through the approved authentication method.

Do not disclose or retain the actual password in public portfolio documentation.

#### Verification

```powershell
ssh -p 2222 junior1@127.0.0.1
```

After login:

```bash
whoami
```

Confirm the expected user context.

#### Key Lesson

A failed authentication event is evidence of a failed login attempt. It does not independently establish malicious activity or account compromise.

---

### Exercise 6.2 — Historical Service Failure Investigation

#### Symptom

A service reportedly failed earlier but is currently operational.

#### Diagnostic Investigation

Inspect current service state:

```bash
systemctl is-active ssh
systemctl status ssh
```

Define the relevant investigation window:

```bash
sudo journalctl -u ssh -b --since "15 minutes ago"
```

Filter relevant events:

```bash
sudo journalctl -u ssh -b --since "15 minutes ago" | grep -Ei "failed|error|invalid"
```

Inspect error-priority journal entries:

```bash
sudo journalctl -u ssh -b -p err
```

#### Interpretation

Current service activity does not establish that the service was continuously available.

Historical failure messages must be correlated with the affected component, reported symptom, and relevant time window.

#### Controlled Failure Replication

Use local console access and preserve the intended SSH configuration.

The exercise specifies an intentionally invalid directive:

```text
InvalidPracticeOption yes
```

Validate the configuration:

```bash
sudo sshd -t
```

Generate the controlled service failure:

```bash
sudo systemctl stop ssh
sudo systemctl stop ssh.socket
sudo systemctl start ssh
```

#### Resolution

Remove the intentionally invalid directive.

Validate the corrected configuration:

```bash
sudo sshd -t
```

Restore the service and socket:

```bash
sudo systemctl start ssh
sudo systemctl start ssh.socket
```

#### Verification

```bash
systemctl is-active ssh
sudo sshd -t
sudo ss -tlnp | grep ':22'
```

From Windows PowerShell:

```powershell
ssh -p 2222 junior1@127.0.0.1
```

Confirm current service functionality.

Review the historical journal evidence separately.

#### Key Lesson

Historical failure evidence and current operational health can coexist.

An earlier error does not automatically establish a current outage.

---

### Exercise 6.3 — System-Wide Log Investigation

#### Symptom

A system experienced abnormal behavior, and the affected component has not yet been identified.

#### Diagnostic Investigation

Inspect failed units:

```bash
systemctl --failed
```

Inspect current-boot error-priority messages:

```bash
sudo journalctl -b -p err
```

Narrow the investigation window:

```bash
sudo journalctl -b -p err --since "30 minutes ago"
```

Inspect available boot history:

```bash
journalctl --list-boots
```

Inspect previous-boot errors when the corresponding journal records are available:

```bash
sudo journalctl -b -1 -p err
```

#### Interpretation

| Observation | Diagnostic meaning |
|---|---|
| Failed unit | A systemd unit is currently represented in a failed state. |
| Current-boot error | An error occurred during the current boot. |
| Previous-boot error | Historical evidence from an earlier boot. |
| Time-correlated service error | Potentially relevant evidence requiring further investigation. |

An error-priority filter includes error and more severe priorities.

The absence of failed units does not establish that every application is healthy.

#### Component-Specific Investigation

After identifying a potentially relevant service:

```bash
systemctl status <service>
sudo journalctl -u <service> -b --since "30 minutes ago"
```

Additional text filtering:

```bash
sudo journalctl -b | grep -Ei "failed|error|critical"
```

Text matching and journal priority filtering are different mechanisms.

A message containing the word `error` does not necessarily have journal error priority.

#### Resolution

Identify a corrective action supported by correlated diagnostic evidence.

Do not restart unrelated services or modify configuration solely because an error message exists.

#### Verification

Inspect the affected component's current state and repeat the originally reported operation.

Document relevant historical evidence, corrective actions, and remaining uncertainty.

#### Key Lesson

Log investigation requires correlation rather than simply identifying error messages.

---

### Master Log Investigation Decision Tree

```mermaid
flowchart TD
    A["Reported abnormal behavior"] --> B["Identify relevant time window"]
    B --> C["Inspect current system and service state"]
    C --> D["Inspect relevant journal records"]
    D --> E{"Relevant error identified?"}
    E -->|No| F["Expand investigation"]
    E -->|Yes| G{"Timestamp and component match?"}
    G -->|No| F
    G -->|Yes| H{"Supporting evidence matches symptom?"}
    H -->|No| F
    H -->|Yes| I["Identify supported cause"]
    I --> J["Implement targeted correction"]
    J --> K["Verify current functionality"]
    F --> D
```

### Evidence Hierarchy

| Evidence level | Example |
|---|---|
| Current state | SSH is active now. |
| Historical evidence | SSH failed earlier. |
| Correlated evidence | A relevant configuration error appears at the incident timestamp. |
| Root-cause evidence | Configuration validation identifies the invalid directive associated with the failure. |
| Verified resolution | Configuration is valid, service is active, and remote login succeeds. |

An error message alone should not be treated as conclusive root-cause evidence.

### Log Command Quick Reference

| Investigation | Command |
|---|---|
| Failed units | `systemctl --failed` |
| Current-boot errors | `sudo journalctl -b -p err` |
| Recent current-boot errors | `sudo journalctl -b -p err --since "30 minutes ago"` |
| Service-specific journal | `sudo journalctl -u <service> -b` |
| Recent service events | `sudo journalctl -u <service> -b --since "30 minutes ago"` |
| Available boot history | `journalctl --list-boots` |
| Previous-boot journal | `sudo journalctl -b -1` |
| Previous-boot errors | `sudo journalctl -b -1 -p err` |

Additional text filtering:

```bash
sudo journalctl -b | grep -Ei "failed|error|critical"
```

### Certification Connections

- **CompTIA A+:** Structured troubleshooting, service inspection, and functional verification.
- **CompTIA Network+:** Distinguishing network connectivity from service and application failures.
- **CompTIA Security+:** Authentication investigation, security-event interpretation, and log analysis.
- **Linux administration:** journalctl, systemctl, grep, configuration validation, severity filtering, and historical investigation.

See [Logging & Log Analysis](../../02-system-administration/logging-and-log-analysis.md).

---

## Guided Practice & Independent Ticket Relationships

The independent troubleshooting portfolio applies several concepts reinforced during these guided exercises.

The following mapping identifies related technical skills without duplicating the complete independent ticket reports.

| Independent ticket | Related guided practice |
|---|---|
| [INC-001 — External Connectivity Failure](../completed-incidents/INC-001-external-connectivity-failure.md) | Interface state, IPv4 addressing, default routing, and connectivity verification. |
| [INC-002 — Shared File Permission Failure](../completed-incidents/INC-002-shared-file-permission-failure.md) | Ownership, group membership, and applicable write permissions. |
| [INC-003 — Scheduled Task Failure](../completed-incidents/INC-003-scheduled-task-failure.md) | Scheduler activity, process inspection, and startup configuration. |
| [INC-004 — SSH & Shared File Failure](../completed-incidents/INC-004-ssh-and-shared-file-failure.md) | SSH service and socket availability, functional login verification, and shared-file permissions. |
| [INC-005 — Scheduled Log Update Failure](../completed-incidents/INC-005-scheduled-log-update-failure.md) | Scheduler recovery, file ownership, and write verification. |
| [INC-006 — Application Logging Failure](../completed-incidents/INC-006-application-logging-failure.md) | Directory ownership, inode exhaustion, scheduler availability, and multi-fault troubleshooting. |

The independent tickets contain their own incident-specific evidence and verification limitations.

Guided exercise procedures should not be substituted for missing independent ticket evidence.

## Technical Skills Reinforced

| Technical area | Skills |
|---|---|
| Network troubleshooting | Interface inspection, IPv4 addressing, routing, gateway testing, DNS, and layered diagnostics. |
| Remote administration | SSH, NAT forwarding, TCP connectivity, service availability, and authentication. |
| Service administration | systemd activity, startup configuration, service recovery, and configuration validation. |
| Process administration | Process identification, CPU inspection, resource analysis, and controlled termination. |
| Access control | Ownership, permission classes, supplementary groups, and affected-user verification. |
| Storage troubleshooting | Data-block capacity, inode availability, mount state, and controlled filesystem operations. |
| Log investigation | Service journals, time windows, severity filtering, boot history, and evidence correlation. |
| Incident methodology | Fault isolation, targeted remediation, functional verification, and documentation. |

## Professional Relevance

These guided exercises reinforce foundational skills relevant to:

- Network Operations Center technicians and analysts.
- Linux support.
- Technical support.
- Infrastructure support.
- Application support.
- Entry-level system administration.

The exercises provide structured practice in recognizing infrastructure dependencies, interpreting diagnostic output, and selecting appropriate corrective actions.

They are presented as controlled homelab practice rather than production infrastructure administration.

## Evidence Integrity & Operational Security

The original guided practice document contains troubleshooting procedures, command examples, expected results, explanations, and verification criteria.

This repository document preserves those procedures while adding technical clarifications and supplementary operational safeguards.

The documentation distinguishes:

- Guided procedures from independent ticket evidence.
- Expected verification results from retained original output.
- Original command examples from supplementary recommendations.
- Controlled fault replication from naturally occurring failures.
- Runtime recovery from persistent configuration.
- Service availability from application functionality.

Before publishing additional diagnostic evidence, review it for credentials, private keys, personal information, unrelated host details, and sensitive configuration.

## Documentation & Evidence

Primary source:

- Lab-1 Guided Practice Scenarios.

Supporting original records:

- Lab-1 Primary Lab Document.
- Lab-1 Linux Command Reference.
- Lab-1 Linux Concepts, Command Understanding & Extensions.
- Lab-1 Troubleshooting Scenarios Portfolio.
- Lab-1 Linux Troubleshooting Quick Reference & Decision Guide.

The guided practice document provides the primary source for the 21 exercises.

Supporting records establish related foundational administration concepts and independently completed incident investigations.

## Scope & Limitations

The guided practice collection establishes structured troubleshooting practice in an isolated Linux virtual machine.

It does not establish:

- Production infrastructure administration experience.
- Twenty-one independently completed troubleshooting tickets.
- Separate original terminal-output retention for every command.
- Successful execution of every supplementary recommendation.
- Complete persistence testing for every recovery procedure.
- Enterprise monitoring or automation platform deployment.
- Comprehensive testing of every possible infrastructure failure.

## Final Status

**Status: Six guided troubleshooting scenarios documented, comprising 21 individual exercises.**

The guided practice collection reinforces Linux infrastructure troubleshooting and provides a technical foundation for the six independently completed troubleshooting tickets.

---

## Repository Navigation

- [Project Overview](../../README.md)
- [Server Deployment](../../01-server-deployment/README.md)
- [System Administration](../../02-system-administration/README.md)
- [Remote Administration](../../03-remote-administration/README.md)
- [Troubleshooting Portfolio](../README.md)
- [Linux Command Reference](../../documentation/command-reference.md)
- [Linux Troubleshooting Methodology](../../documentation/troubleshooting-methodology.md)
