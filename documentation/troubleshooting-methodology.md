# Linux Troubleshooting Methodology

## Overview

This document presents the structured troubleshooting methodology developed throughout Homelab 1 — Ubuntu Server & Remote Administration.

The project focuses on evidence-based troubleshooting across Linux system administration, network connectivity, remote access, processes, services, permissions, storage, logging, and scheduled tasks.

Rather than treating troubleshooting as a collection of commands, this methodology emphasizes understanding system dependencies, interpreting diagnostic evidence, isolating affected components, implementing targeted corrections, and verifying functional recovery.

The workflows are based on foundational guided administration exercises, guided troubleshooting practice, and independently completed troubleshooting tickets.

For individual command syntax and usage, see the [Linux Command Reference](command-reference.md).

## Objectives

- Develop systematic Linux troubleshooting skills.
- Identify affected infrastructure components and dependencies.
- Interpret diagnostic output before making changes.
- Distinguish symptoms from contributing causes.
- Apply targeted and minimally disruptive corrections.
- Verify system state and functional recovery.
- Document findings, corrective actions, and verification results.
- Reinforce technical competencies relevant to infrastructure support and Network Operations Center environments.

## Documentation Scope

The project contains three distinct categories of practical work:

| Category | Purpose |
|---|---|
| Foundational guided administration and troubleshooting | Establish Linux administration skills and core diagnostic concepts. |
| Guided troubleshooting practice | Reinforce troubleshooting procedures through structured scenarios. |
| Independent troubleshooting tickets | Apply diagnostic reasoning to independently completed incident investigations. |

The Primary Lab Document also summarizes six foundational troubleshooting incidents encountered during the guided administration work.

These incidents belong to the foundational lab activities and are separate from the six guided practice scenarios and six independently completed troubleshooting tickets.

The guided practice collection contains six scenarios comprising 21 individual troubleshooting exercises.

The independent troubleshooting portfolio contains six completed tickets.

These categories represent different levels of instructional guidance and independent application.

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
| Storage architecture | LVM |
| Network interface | enp0s3 |
| Network configuration | VirtualBox NAT |
| Guest IPv4 address | 10.0.2.15/24 |
| Default gateway | 10.0.2.2 |
| Remote administration | OpenSSH |
| Host SSH forwarding endpoint | 127.0.0.1:2222 |
| Guest SSH port | TCP 22 |
| Administration account | labadmin |
| Permission-testing account | junior1 |
| Foundational shared group | linuxsupport |
| Foundational shared directory | /srv/linuxsupport |

The environment represents the documented lab configuration.

Later troubleshooting exercises use additional accounts, groups, files, and directories where applicable.

---

## 1. Core Troubleshooting Methodology

The foundational lab repeatedly applied an eight-stage troubleshooting methodology.

```mermaid
flowchart TD
    A["1. Identify the symptom"] --> B["2. Gather evidence"]
    B --> C["3. Isolate the affected layer"]
    C --> D["4. Form a likely cause"]
    D --> E["5. Make the smallest reasonable change"]
    E --> F["6. Retest the original problem"]
    F --> G{"Expected functionality restored?"}
    G -->|No| B
    G -->|Yes| H["7. Verify system state"]
    H --> I["8. Document the result"]
```

### Stage 1 — Identify the Symptom

Establish what is failing and determine the expected behavior.

Consider:

- The reported error or abnormal behavior.
- The affected user, service, or system.
- Whether the issue is reproducible.
- Whether other functionality remains available.
- The known scope of the problem.

### Stage 2 — Gather Evidence

Inspect relevant system information before modifying the environment.

Evidence may include:

- Interface and routing information.
- Process and service state.
- Resource utilization.
- File ownership and permissions.
- Journal and application logs.
- Filesystem capacity and inode availability.
- Configuration and scheduled-task information.

### Stage 3 — Isolate the Affected Layer

Identify which infrastructure component or dependency is associated with the failure.

Avoid troubleshooting unrelated components without supporting evidence.

### Stage 4 — Form a Likely Cause

Use the collected evidence to develop a plausible explanation.

Where possible, perform additional diagnostic tests to support or disprove that explanation before implementing a correction.

### Stage 5 — Make the Smallest Reasonable Change

Modify only the component necessary to address the identified problem.

Consider authorization, operational dependencies, recovery requirements, and potential service disruption.

### Stage 6 — Retest the Original Problem

Repeat the failed operation using the relevant user, service, or connection context.

A corrected configuration does not independently establish that the original problem has been resolved.

### Stage 7 — Verify System State

Confirm that the affected component is operating as expected.

Where relevant, distinguish runtime recovery from persistent configuration and startup behavior.

### Stage 8 — Document the Result

Record the reported issue, diagnostic evidence, identified causes, corrective actions, verification results, and remaining limitations.

---

## 2. Master Troubleshooting Decision Map

Different symptoms require different diagnostic starting points.

```mermaid
flowchart TD
    A["Reported infrastructure problem"] --> B{"Identify affected area"}

    B --> C["Network connectivity"]
    B --> D["Remote access"]
    B --> E["System performance"]
    B --> F["Process or service"]
    B --> G["Permissions"]
    B --> H["Storage"]
    B --> I["Logging"]
    B --> J["Packages and files"]
    B --> K["Scheduled tasks"]
    B --> L["Virtualization"]

    C --> M["Inspect relevant dependencies"]
    D --> M
    E --> M
    F --> M
    G --> M
    H --> M
    I --> M
    J --> M
    K --> M
    L --> M

    M --> N["Evaluate diagnostic evidence"]
    N --> O["Implement targeted correction"]
    O --> P["Retest and verify"]
```

The decision map provides diagnostic starting points rather than mandatory troubleshooting sequences.

An incident can involve multiple infrastructure components, and additional faults may become apparent after an initial correction.

---

## 3. Network Connectivity Troubleshooting

Network troubleshooting follows the dependencies required for successful communication.

```mermaid
flowchart TD
    A["Network connectivity problem"] --> B["Inspect interface"]
    B --> C["Verify IP addressing"]
    C --> D["Inspect routing"]
    D --> E["Test gateway connectivity"]
    E --> F["Test external IP connectivity"]
    F --> G["Investigate DNS resolution"]
    G --> H["Test application connectivity"]
```

### Diagnostic Workflow

| Layer | Diagnostic commands | Investigation objective |
|---|---|---|
| Interface | `ip link` | Verify interface existence and state. |
| Addressing | `ip addr` | Verify assigned addresses and prefixes. |
| Routing | `ip route` | Inspect local routes and default gateway configuration. |
| Gateway | `ping -c 4 10.0.2.2` | Test ICMP reachability to the documented gateway. |
| External connectivity | `ping -c 4 8.8.8.8` | Test external IP reachability. |
| DNS | `resolvectl status`, `resolvectl query google.com` | Inspect resolver configuration and name resolution. |
| Application | `curl -I <URL>` | Investigate HTTP or HTTPS endpoint communication. |

### Evidence Interpretation

- An administratively enabled interface does not necessarily have operational connectivity.
- An assigned IP address does not independently establish correct routing.
- Successful gateway connectivity does not establish external connectivity.
- Successful external IP connectivity does not establish DNS functionality.
- Successful DNS resolution does not establish application availability.
- Failed ICMP tests can result from filtering and do not independently prove that a destination is unavailable.

### Independent Application

INC-001 demonstrated a missing default route despite an operational interface, valid IPv4 configuration, and successful gateway connectivity.

Restoring the default route recovered the tested external connectivity.

The repair established runtime recovery. Persistent route configuration was not independently verified in that ticket.

See:

- [Network Configuration & Connectivity Verification](../01-server-deployment/network-configuration.md)
- [INC-001 — External Connectivity Failure](../04-troubleshooting/completed-incidents/INC-001-external-connectivity-failure.md)

---

## 4. Runtime Network State vs. Persistent Configuration

A network configuration can work temporarily without being configured to survive reboot.

### Runtime Configuration

Examples include:

```bash
sudo ip link set enp0s3 up
```

```bash
sudo ip route add default via 10.0.2.2 dev enp0s3
```

These operations modify current network state.

The default-route command was used during independent INC-001 troubleshooting.

### Persistent Configuration

Netplan provides persistent network configuration in the documented Ubuntu Server environment.

Relevant commands include:

```bash
sudo netplan generate
sudo netplan apply
```

### Verification Workflow

1. Inspect the current interface and address configuration.
2. Inspect routing and gateway information.
3. Identify whether the failure involves runtime state or persistent configuration.
4. Apply the appropriate authorized correction.
5. Retest connectivity.
6. Verify persistence after reboot when required.

Network configuration changes can interrupt remote administration.

Preserve appropriate recovery access before applying potentially disruptive changes.

The foundational network recovery included post-reboot verification of persistent network configuration. This does not establish that every original connectivity test was repeated after reboot.

See [Network Configuration & Connectivity Verification](../01-server-deployment/network-configuration.md).

---

## 5. System Performance Troubleshooting

Performance troubleshooting begins by identifying which system resource or workload may be associated with the reported symptom.

### Diagnostic Starting Points

```bash
top
uptime
free -h
```

Additional process inspection:

```bash
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head
```

### Performance Interpretation

| Metric | Diagnostic significance |
|---|---|
| CPU idle | Percentage of CPU time reported as idle during the measurement interval. |
| Load average | Average workload involving runnable and uninterruptible tasks. |
| Available memory | Estimated memory available for new workloads without swapping. |
| Swap usage | Potential evidence of memory pressure requiring additional context. |
| Process states | Information about running, sleeping, stopped, and other process conditions. |
| Resource-consuming processes | Processes potentially associated with CPU or memory pressure. |

Load averages should be interpreted relative to available CPU capacity, workload characteristics, and observation period.

Load average is not a CPU utilization percentage.

Swap usage alone does not establish current memory pressure.

A zombie process has terminated but remains represented in the process table until its exit status is collected.

### Troubleshooting Workflow

1. Confirm the reported performance symptom.
2. Inspect system load and resource utilization.
3. Identify potentially relevant processes.
4. Determine whether the workload is expected.
5. Investigate supporting service or application evidence.
6. Implement an authorized correction when justified.
7. Reassess performance and affected functionality.

The foundational lab established system resource inspection and performance interpretation skills.

This workflow is a diagnostic model rather than a claim that a comprehensive performance benchmark or production performance incident was completed.

See [System Baseline & Resource Verification](../01-server-deployment/system-baseline.md).

---

## 6. Process Identification & Controlled Termination

Process troubleshooting requires identifying the correct process and understanding its relationship to the affected workload.

### Process Identification

```bash
ps aux
pgrep sshd
pgrep -a sshd
```

These commands provide process information and help identify relevant PIDs.

A process-name match should be interpreted alongside process ownership, command-line information, and the expected workload.

### Controlled Termination

```mermaid
flowchart TD
    A["Identify affected process"] --> B["Confirm PID and process identity"]
    B --> C["Determine appropriate management method"]
    C --> D["Request orderly termination"]
    D --> E["Verify process state"]
    E --> F{"Further action required?"}
    F -->|Yes| G["Evaluate authorized escalation"]
    F -->|No| H["Verify affected functionality"]
    G --> I["Use SIGKILL only when justified"]
    I --> E
```

Normal termination request:

```bash
kill <PID>
```

Forced termination when justified:

```bash
kill -9 <PID>
```

Replace the PID placeholder with the verified target process identifier before execution.

### Interpretation Notes

- SIGTERM requests termination and can permit application-level cleanup.
- SIGKILL cannot be caught, blocked, or ignored by the target process.
- SIGKILL prevents normal application-level cleanup.
- Forced termination may not be immediately observable in every process state.
- A process may be restarted by a service manager or another supervising component.

The foundational lab included separate SIGTERM and SIGKILL exercises using controlled test processes.

For systemd-managed services, the service-management interface should generally be considered before directly terminating associated processes.

See [Process & Service Management](../02-system-administration/process-and-service-management.md).

---

## 7. Shell Job Control

Shell job control manages commands associated with an interactive shell.

### Job ID vs. PID

| Identifier | Meaning |
|---|---|
| Job ID | Identifier maintained by the current shell's job table. |
| PID | Operating-system process identifier. |

Relevant commands include:

```bash
jobs
jobs -l
```

### Foreground and Background Execution

```bash
sleep 1000 &
```

The ampersand starts the command asynchronously in the background.

When a corresponding stopped or background job exists:

```bash
bg %1
fg %1
```

The `bg` command resumes a stopped job in the background.

The `fg` command brings the selected job into the foreground.

These commands operate on shell job identifiers rather than directly specifying operating-system PIDs.

### Keyboard Interruptions

| Shortcut | Normal behavior |
|---|---|
| Ctrl+C | Sends SIGINT to the foreground process group. |
| Ctrl+Z | Sends SIGTSTP to the foreground process group. |

Suspending a process does not terminate it.

Background execution does not automatically establish process persistence after logout.

The foundational lab used controlled sleep processes to demonstrate these relationships.

---

## 8. Service & Application Availability Troubleshooting

A service can fail at several different operational layers.

```mermaid
flowchart TD
    A["Application or service unavailable"] --> B["Inspect service state"]
    B --> C["Inspect associated processes"]
    C --> D["Inspect service logs"]
    D --> E["Inspect configuration and dependencies"]
    E --> F["Implement targeted correction"]
    F --> G["Verify service state"]
    G --> H["Verify process or listener as applicable"]
    H --> I["Retest application functionality"]
```

### Diagnostic Commands

```bash
systemctl status ssh
pgrep -a sshd
journalctl -u ssh -n 10
```

For network-facing services, listener inspection can provide additional evidence:

```bash
sudo ss -tlnp
```

### Service, Process, and PID Relationships

A systemd service represents a managed unit.

Depending on the unit configuration, it may start or supervise one or more processes.

A PID identifies an individual operating-system process.

An active unit does not necessarily imply that a particular application process is running, that a required port is listening, or that the application is functioning correctly.

### Why Inspection Precedes Restart

Restarting a service immediately can:

- Interrupt existing users.
- Change the current process state.
- Temporarily conceal an intermittent failure.
- Remove useful volatile diagnostic evidence.
- Leave the underlying cause unresolved.

The foundational SSH outage exercise inspected service state, process state, and journal information before restoring the service.

See [Process & Service Management](../02-system-administration/process-and-service-management.md).

---

## 9. Service Runtime State & Startup Configuration

Systemd exposes several distinct properties that must not be treated as interchangeable.

| Property | Meaning |
|---|---|
| Loaded | The unit definition has been successfully loaded by systemd. |
| Active | The unit is currently in an active state. |
| Enabled | The unit has applicable enablement configuration. |

### Runtime Inspection

```bash
systemctl is-active ssh
```

### Startup Configuration Inspection

```bash
systemctl is-enabled ssh
```

### Runtime and Startup Operations

```bash
sudo systemctl start ssh
```

```bash
sudo systemctl enable ssh
```

Starting a service affects its current runtime state.

Enabling a service configures applicable startup relationships but does not necessarily start it immediately.

An enabled unit is not guaranteed to start successfully during boot.

Some units use static, socket-activated, dependency-based, or other activation mechanisms.

### Restart vs. Reload

| Operation | Purpose |
|---|---|
| `systemctl restart` | Stops and starts the service as applicable. |
| `systemctl reload` | Requests configuration reloading when supported. |

The foundational SSH restart exercise documented a main PID change:

| Stage | PID |
|---|---:|
| Before restart | 1479 |
| After restart | 1494 |

This demonstrates a process change associated with the documented restart.

A PID change does not independently establish successful application functionality.

A successful reload does not necessarily establish that every configuration change was applied.

### Verification

Verify the required combination of:

- Unit activity.
- Associated process state.
- Listener availability where applicable.
- Functional application behavior.
- Startup configuration.
- Actual post-reboot behavior when required.

---

## 10. Log & Journal Investigation

Log analysis helps reconstruct events, identify failure conditions, and correlate diagnostic findings.

### Service-Specific Investigation

```bash
journalctl -u ssh
journalctl -u ssh -n 10
```

### Time-Based Investigation

```bash
journalctl -u ssh --since "30 minutes ago"
```

### Severity-Based Investigation

```bash
journalctl -p err -n 20
```

Error-priority filtering includes error and more severe priorities, corresponding to priorities 0 through 3.

### Boot-Specific Investigation

```bash
journalctl -b
journalctl -b -1
```

Previous-boot information is available only when the relevant journal records have been retained and are accessible.

### Log Correlation

```mermaid
flowchart TD
    A["Reported symptom"] --> B["Identify relevant component"]
    B --> C["Identify relevant time window"]
    C --> D["Inspect service and system logs"]
    D --> E["Compare events with current state"]
    E --> F{"Evidence supports suspected cause?"}
    F -->|Yes| G["Plan targeted correction"]
    F -->|No| H["Investigate alternative causes"]
    H --> D
```

An error-level message does not automatically identify the cause of a current incident.

The foundational lab included PAM, vmwgfx, and RETBleed-related messages that were not automatically attributed to the SSH outage.

### Exit Status Interpretation

The controlled SSH shutdown exercise included:

```text
status=0/SUCCESS
```

This indicates a successful exit status for the associated process.

It does not establish that the service remained available after being stopped or identify who initiated the shutdown.

### File-Based Log Investigation

```bash
less logs/application.log
grep -in "error" logs/application.log
tail -n 4 logs/application.log
tail -f logs/application.log
```

The foundational application-log exercise used simulated log entries.

Live monitoring was demonstrated through simultaneous SSH sessions, with one session following the log and another generating a test entry.

The monitoring session was stopped using Ctrl+C.

This demonstrates live log observation rather than deployment of an enterprise monitoring platform.

### Shell Pipeline Considerations

```bash
tail -n 4 logs/application.log | grep "ERROR"
```

A pipeline connects the standard output of one command to the standard input of another.

The example searches only the selected final lines, not the entire log.

No matching output does not independently establish that an error never occurred.

See [Logging & Log Analysis](../02-system-administration/logging-and-log-analysis.md).

---

## 11. SSH & Remote Connectivity Troubleshooting

Remote SSH availability depends on multiple infrastructure components.

### Documented NAT Forwarding Path

```mermaid
flowchart LR
    A["Windows PowerShell SSH client"] --> B["127.0.0.1:2222"]
    B --> C["VirtualBox NAT forwarding"]
    C --> D["10.0.2.15:22"]
    D --> E["Ubuntu OpenSSH"]
```

The Windows host connects to the local forwarding endpoint.

VirtualBox forwards the connection to TCP port 22 inside the Ubuntu guest.

### Diagnostic Workflow

| Layer | Diagnostic approach |
|---|---|
| Client | Confirm target address, port, and connection syntax. |
| Host forwarding | Inspect VirtualBox NAT forwarding and host-side TCP connectivity. |
| Guest network | Verify the guest interface and address configuration. |
| SSH service | Inspect service and socket state. |
| TCP listener | Verify the expected listening endpoint. |
| Authentication | Inspect verbose SSH diagnostics and relevant logs. |
| Session | Verify successful login and expected user context. |

### Host-Side TCP Verification

```powershell
Test-NetConnection 127.0.0.1 -Port 2222
```

Successful TCP connectivity does not independently establish successful SSH authentication.

### Guest-Side Inspection

```bash
systemctl is-active ssh
sudo ss -tlnp | grep :22
```

### Functional Remote Access Test

```powershell
ssh -v -p 2222 labadmin@127.0.0.1
```

The foundational SSH connection-refused investigation subsequently established successful verbose SSH access.

The exact original cause of the initial refusal was not conclusively established.

### Listening Socket vs. Active Connection

A listening TCP socket represents an endpoint waiting for incoming TCP connection requests.

An established TCP connection indicates that TCP connection establishment has completed, but does not independently establish successful authentication or application functionality.

```bash
ss -tn
```

This command displays non-listening TCP sockets and is not restricted exclusively to established connections.

### SSH Connection Fields

The documented SSH connection example was approximately:

```text
10.0.2.2 51447 10.0.2.15 22
```

| Field | Interpretation |
|---|---|
| 10.0.2.2 | Client address observed by the guest. |
| 51447 | Client-side TCP port observed by the guest. |
| 10.0.2.15 | Server address. |
| 22 | Server-side SSH port. |

The host-side loopback forwarding endpoint and guest-observed client address represent different parts of the NAT connection path.

### Session Verification

```bash
hostname
whoami
who
echo $SSH_CONNECTION
echo $SSH_CLIENT
```

In the documented lab, tty1 represented the local console session and pts/0 represented the remote SSH session.

These terminal identifiers should be interpreted in context rather than treated as universal proof of a session's origin.

See [SSH Configuration & Troubleshooting](../03-remote-administration/ssh-configuration-and-troubleshooting.md).

---

## 12. Ownership & Permission Troubleshooting

Permission troubleshooting requires evaluating the affected user's credentials and the permissions associated with the target resource.

### Diagnostic Workflow

```mermaid
flowchart TD
    A["Permission denied"] --> B["Identify affected user"]
    B --> C["Inspect active group credentials"]
    C --> D["Inspect resource ownership"]
    D --> E["Inspect applicable permissions"]
    E --> F["Identify missing access requirement"]
    F --> G["Implement targeted permission correction"]
    G --> H["Retest as affected user"]
    H --> I{"Operation successful?"}
    I -->|No| C
    I -->|Yes| J["Verify resulting access configuration"]
```

### Diagnostic Commands

```bash
id
id junior1
getent group linuxsupport
ls -ld /srv/linuxsupport
```

### Linux Identity Model

Linux uses user and group identifiers to represent process credentials and resource ownership.

A user can have:

- A primary group.
- Supplementary groups.
- Active session credentials that may differ from recently modified account configuration.

### Linux Permission String Recognition

Example:

```text
drwxr-xr-x
```

| Component | Meaning |
|---|---|
| `d` | Directory object type. |
| `rwx` | Owner permissions. |
| `r-x` | Group permissions. |
| `r-x` | Other permissions. |

For directories:

- Read permits listing directory entry names.
- Write permits modifying directory entries, subject to applicable access requirements.
- Execute permits searching or traversing the directory.

Creating or removing directory entries generally requires both write and execute permissions on the parent directory.

Additional restrictions, including sticky-bit behavior, ACLs, and other security controls, can affect the final access decision.

### Conventional Permission Selection

For ordinary discretionary permission checks without additional ACL or privileged-access considerations:

1. The owner permission class applies when the relevant user identity matches the resource owner.
2. Otherwise, the group permission class applies when the relevant group credentials match the resource group.
3. Otherwise, the other permission class applies.

The three permission classes are not simply combined.

ACLs, capabilities, privileged access, and other security controls can affect the final access decision.

### Foundational Two-Stage Permission Failure

The foundational shared-directory exercise demonstrated why correcting group ownership alone was insufficient.

| Stage | Ownership | Derived mode | Result |
|---|---|---|---|
| Initial configuration | root:root | 0755 | File creation denied. |
| Group ownership corrected | root:linuxsupport | 0755 | File creation still denied. |
| Group write permission added | root:linuxsupport | 0775 | File creation succeeded. |

The permission modes represent the documented permission relationships.

The first correction changed the applicable group ownership but did not provide group write permission.

Retesting exposed the remaining permission problem.

This exercise demonstrates the importance of verifying the original failed operation after each corrective action.

See [Users, Groups & Permissions](../02-system-administration/users-groups-and-permissions.md).

---

## 13. Shared Directory Group Inheritance

Group inheritance and write access are related but distinct administrative concerns.

The foundational exercise used:

```text
/srv/linuxsupport
```

After correcting group ownership and write permissions, the directory setgid bit was configured.

```bash
sudo chmod g+s /srv/linuxsupport
```

The resulting directory permission configuration was equivalent to mode 2775.

### Documented Verification

| File | User owner | Group owner |
|---|---|---|
| test.txt | junior1 | junior1 |
| ticket2.txt | junior1 | linuxsupport |

The first file was created before setgid configuration.

The second file demonstrated inheritance of the shared directory's group after setgid configuration.

### Interpretation

- Supplementary group membership determines whether the relevant supplementary group credentials are available.
- Directory permissions determine whether the user can perform the requested directory operation.
- Directory setgid influences group inheritance for newly created objects.
- setgid does not independently guarantee group write permission on every newly created file.
- File creation modes, umask, and applicable ACLs can affect resulting permissions.

The original file-creation failure was resolved by correcting group ownership and group write permissions.

The later setgid configuration established the intended group inheritance behavior.

These are separate administrative outcomes.

---

## 14. Storage Capacity & Inode Troubleshooting

Storage troubleshooting requires distinguishing physical storage, logical allocation, filesystem capacity, inode availability, and mount state.

### Documented LVM Architecture

```mermaid
flowchart TD
    A["30 GB virtual disk"] --> B["LVM partition"]
    B --> C["Physical volume"]
    C --> D["ubuntu-vg volume group"]
    D --> E["ubuntu-lv logical volume"]
    D --> F["Unallocated VG capacity"]
    E --> G["Filesystem"]
    G --> H["Root mount point /"]
```

The documented storage configuration included:

- A 30 GB virtual disk.
- An approximately 28 GB LVM partition (`/dev/sda3`).
- The `ubuntu-vg` volume group.
- The `ubuntu-lv` logical volume.
- Approximately 14 GB allocated to the logical volume.
- Approximately 14 GB remaining unallocated within the volume group.

These values represent approximate historical lab capacities rather than exact current storage measurements.

Unallocated volume group capacity is not automatically available inside an existing filesystem.

The foundational lab inspected installer-configured LVM storage rather than independently performing advanced LVM expansion or restructuring.

### Diagnostic Commands

```bash
lsblk
df -h
df -i
sudo pvs
sudo vgs
sudo lvs
```

### Diagnostic Interpretation

| Observation | Investigation |
|---|---|
| Filesystem capacity exhausted | Investigate data consumption and applicable storage limits. |
| Available blocks but file creation fails | Investigate inode availability and other relevant limits. |
| Free volume group capacity | Determine whether capacity remains unallocated to logical volumes. |
| Expected filesystem missing | Investigate mount state and backing storage. |
| Permission denied | Inspect ownership, permissions, and effective credentials. |

Supplementary mount verification:

```bash
findmnt --mountpoint /mnt/ticket006
```

This command checks whether the specified path is an exact mount point.

Its inclusion is a supplementary diagnostic recommendation rather than a claim that it was executed during INC-006.

If the path is not an exact mount point, the filesystem containing it can be investigated using:

```bash
findmnt --target /mnt/ticket006
```

### Independent Application

INC-006 documented a file-creation failure despite substantial available filesystem capacity.

The recorded filesystem usage was approximately 1%, while inode utilization was 100% with zero free inodes.

Removing disposable excessive files reduced inode utilization to approximately 5%.

The incident also involved incorrect directory ownership and an inactive cron service.

See:

- [Storage & Filesystem Management](../02-system-administration/storage-and-filesystem-management.md)
- [INC-006 — Application Logging Failure](../04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md)

---

## 15. Package Management Troubleshooting

Package troubleshooting involves distinguishing repository metadata, local package status, executable availability, and functional behavior.

### Package Lifecycle

```mermaid
flowchart TD
    A["Refresh package metadata"] --> B["Search and inspect package"]
    B --> C["Install required package"]
    C --> D["Verify package status"]
    D --> E["Verify executable and functionality"]
    E --> F["Remove package when authorized"]
    F --> G["Inspect remaining package state"]
    G --> H["Preview dependency cleanup"]
```

### Diagnostic Commands

```bash
dpkg -l tree
apt search '^tree$'
apt show tree
```

### Functional Verification

```bash
tree --version
tree /srv/linuxsupport
```

The foundational lab used the tree package to demonstrate package discovery, installation, verification, functional use, removal, and simulated dependency cleanup.

### Removal Operations

| Operation | Purpose |
|---|---|
| `apt remove` | Removes the package while generally retaining applicable package-managed configuration. |
| `apt purge` | Removes the package and applicable package-managed configuration. |
| `apt autoremove` | Removes automatically installed packages considered unnecessary. |
| `apt autoremove --dry-run` | Previews the proposed dependency cleanup. |

The foundational exercise performed package removal and a dry-run dependency-cleanup operation.

Purging and actual dependency removal are not presented as independently completed operations in that exercise.

### Operational Considerations

- Inspect proposed package changes before confirming them.
- Consider dependencies and application availability.
- Distinguish package database status from executable availability.
- Verify functional behavior where applicable.
- Do not assume that package removal deletes all associated user-generated data.

See [Package & File Management](../02-system-administration/package-and-file-management.md).

---

## 16. Filesystem Searching & Configuration Change Safety

File-management troubleshooting begins by identifying the correct path, resource, and intended operation.

### Path Recognition

| Path type | Example | Meaning |
|---|---|---|
| Absolute path | `/home/labadmin/support-lab` | Path beginning at the filesystem root. |
| Relative path | `logs/application.log` | Path interpreted relative to the current working directory. |
| Home-relative expression | `~/support-lab` | Shell-expanded path relative to the applicable home directory. |

Verify the current working directory when using relative paths:

```bash
pwd
```

### Finding Files vs. Searching Contents

```bash
find . -name "server.conf"
```

```bash
grep -in "error" logs/application.log
```

The find command searches filesystem entries.

The grep command searches text for matching patterns.

### Configuration Change Safety

The foundational lab demonstrated configuration-file copying:

```bash
cp server.conf server.conf.bak
```

Creating a backup copy does not independently establish that restoration has been tested.

Before modifying a configuration:

1. Confirm the intended file and current configuration.
2. Preserve an appropriate recovery copy.
3. Understand the proposed change.
4. Apply the smallest necessary modification.
5. Validate configuration syntax where supported.
6. Reload or restart the affected service only when required.
7. Retest the original operation.

### Output Redirection

| Operator | Behavior |
|---|---|
| `>` | Redirects standard output, normally truncating an existing destination. |
| `>>` | Redirects standard output in append mode. |
| `\|` | Connects standard output to the next command's standard input. |

Verify destination paths before redirecting output.

A redirection can modify or truncate a file before the associated command executes.

See [Package & File Management](../02-system-administration/package-and-file-management.md).

---

## 17. Scheduled Task Troubleshooting

Scheduled execution depends on the scheduler, task configuration, execution context, command behavior, and required resources.

### Cron Mental Model

```mermaid
flowchart TD
    A["Cron scheduler"] --> B["Read configured crontab"]
    B --> C["Evaluate scheduled execution time"]
    C --> D["Launch command under configured user context"]
    D --> E["Access required files and resources"]
    E --> F["Produce expected output"]
```

Cron executes scheduled commands using the applicable user context and execution environment, which may differ from an interactive shell.

Successful output generation depends on the command completing the required operation.

### Foundational Schedule Example

```cron
* * * * * date >> /home/labadmin/support-lab/cron-test.log
```

The five scheduling fields represent:

| Field | Typical range |
|---|---|
| Minute | 0–59 |
| Hour | 0–23 |
| Day of month | 1–31 |
| Month | 1–12 |
| Day of week | 0–7 |

In common cron implementations, both 0 and 7 represent Sunday.

An asterisk represents every permitted value for the corresponding field.

The example is scheduled to execute once per minute under normal scheduler operation.

### Diagnostic Workflow

```mermaid
flowchart TD
    A["Expected scheduled output missing"] --> B["Inspect scheduler state"]
    B --> C["Inspect intended user's crontab"]
    C --> D["Verify schedule"]
    D --> E["Inspect command and execution environment"]
    E --> F["Inspect paths and permissions"]
    F --> G["Review scheduler logs"]
    G --> H["Implement targeted correction"]
    H --> I["Wait for expected execution"]
    I --> J["Verify generated output"]
```

### Diagnostic Commands

```bash
systemctl status cron
systemctl is-active cron
systemctl is-enabled cron
pgrep -a cron
crontab -l
journalctl -u cron --since "10 minutes ago"
```

### Verification Principles

- An active scheduler does not establish that a particular task exists.
- A configured task does not establish that its schedule is correct.
- An interactive command test does not establish successful automatic execution.
- Scheduler logs may establish an execution attempt without proving successful command completion.
- Output verification should correspond to the expected scheduled execution.

### Independent INC-003 Evidence Qualification

INC-003 documented an inactive and disabled cron service with no running cron process.

After restoring and enabling cron, the source reports that new timestamps appeared in the test log.

However, the original incident record represents the scheduled-task example with a leading comment character:

```cron
# * * * * * date >> /home/labadmin/support-lab/cron-test.log
```

A commented crontab line does not execute.

The source reports successful scheduled timestamp generation, but the exact active crontab entry is not independently established by the retained configuration example.

The active example shown earlier in this section belongs to the foundational scheduled-task exercise.

See:

- [Scheduled Task Administration](../02-system-administration/scheduled-task-administration.md)
- [INC-003 — Scheduled Task Failure](../04-troubleshooting/completed-incidents/INC-003-scheduled-task-failure.md)
- [INC-005 — Scheduled Log Update Failure](../04-troubleshooting/completed-incidents/INC-005-scheduled-log-update-failure.md)

---

## 18. Virtualization & Host-Level Troubleshooting

Virtual machine behavior depends on the guest operating system, hypervisor, host operating system, and underlying hardware virtualization support.

```mermaid
flowchart TD
    A["Guest operating system"] --> B["VirtualBox"]
    B --> C["Windows virtualization environment"]
    C --> D["Physical hardware virtualization"]
```

A guest symptom can originate outside the guest operating system.

### Foundational Multi-vCPU Boot Failure

The documented Ubuntu virtual machine experienced a boot problem when configured with multiple vCPUs.

The investigation included:

- Guest boot behavior.
- VirtualBox configuration.
- Host virtualization relationships.
- Microsoft virtualization configuration.
- Recovery testing after host changes.

Following the documented host-side correction and reboot, the virtual machine successfully operated with two vCPUs.

Guest CPU availability was verified using:

```bash
nproc
```

The documented result was two available processing units.

### Interpretation Notes

- The observed problem was associated with the lab's host virtualization environment.
- Microsoft hypervisor-based VirtualBox execution is not inherently a failure condition.
- The exact host-side command sequence and resulting virtualization backend were not independently retained.
- Host virtualization changes can affect WSL2 and virtualization-based security features.
- A successful guest boot does not establish that every host feature remains unaffected.

The VirtualBox Extension Pack version mismatch was a separate issue and should not be presented as the established cause of the multi-vCPU boot failure.

See [Virtualization Troubleshooting](../01-server-deployment/virtualization-troubleshooting.md).

---

## 19. Multi-Fault Incident Troubleshooting

A single reported symptom can involve multiple contributing faults.

Resolving one abnormal condition does not necessarily restore the entire affected workflow.

### Independent INC-006 Example

```mermaid
flowchart TD
    A["Scheduled application logging failure"] --> B["Inspect affected directory"]
    B --> C["Incorrect directory ownership"]
    C --> D["Correct ownership and retest"]
    D --> E["File creation still reports no space"]
    E --> F["Inspect filesystem capacity"]
    F --> G["Data-block capacity available"]
    G --> H["Inspect inode availability"]
    H --> I["Inode utilization 100 percent"]
    I --> J["Remove authorized disposable files"]
    J --> K["Verify free inodes"]
    K --> L["Scheduled output still absent"]
    L --> M["Inspect cron state and logs"]
    M --> N["Restore inactive scheduler"]
    N --> O["Verify new application log entries"]
    O --> P["Verify startup configuration"]
```

### Identified Faults

| Fault | Corrective approach | Recorded verification |
|---|---|---|
| Incorrect directory ownership | Restore intended user ownership. | Ownership correction reported and verified. |
| Inode exhaustion | Remove disposable excessive files. | Inode utilization reduced from 100% to approximately 5%. |
| Inactive cron service | Restore the scheduler. | Active service and running process confirmed. |

### Inode Cleanup Safeguards

Before removing files to recover inode availability:

- Confirm the affected filesystem and intended directory.
- Identify files that are authorized for removal.
- Inspect wildcard matches before executing deletion commands.
- Preserve required application data and diagnostic evidence.
- Verify inode availability after cleanup.

File removal may not immediately release an inode when additional hard links or open file references remain.

These precautions represent recommended operational practices rather than additional actions independently documented during INC-006.

### Final Recorded Outcome

The source reports restored directory access, available inodes, new application log entries, increasing log size, and enabled cron startup configuration.

The retained record does not include a separate successful repetition of the original file-creation command after inode cleanup.

The observed application output supports recovery of the scheduled logging workflow, but it does not independently establish every possible directory operation or the exact scheduled process responsible for the output.

### Operational Lesson

- Investigate each dependency separately.
- Retest after every correction.
- Do not close an incident after identifying only the first abnormal condition.
- Preserve the distinction between reported recovery and individually retained verification tests.

See [INC-006 — Application Logging Failure](../04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md).

---

## 20. Verification Methodology

Verification should establish whether the corrective action produced the intended operational result.

### Verification Levels

| Verification level | Example |
|---|---|
| Configuration | Confirm the expected ownership, permission, route, or scheduled entry. |
| Runtime state | Confirm interface, process, or service activity. |
| Resource availability | Confirm available filesystem blocks or inodes. |
| Connectivity | Confirm the required network or TCP connection. |
| Functional operation | Repeat the original failed task. |
| Persistence | Verify required behavior after reboot or another relevant lifecycle event. |

Not every incident requires every verification level.

The appropriate tests depend on the reported issue and expected behavior.

### Examples of Verification Boundaries

| Observation | What remains unverified |
|---|---|
| Service reports active | Application functionality. |
| TCP connection succeeds | SSH authentication or application behavior. |
| User belongs to required group | Effective access to the target resource. |
| Filesystem has free blocks | Inode availability and other storage limits. |
| Cron service is enabled | Successful startup and scheduled execution. |
| Manual log append succeeds | Automatic scheduled logging. |
| Runtime route is restored | Persistence after reboot. |

### Functional Verification

Whenever practical, repeat the original failed operation under the relevant execution context.

If a specific verification test was not performed or its output was not retained, document that limitation rather than reconstructing unsupported evidence.

---

## 21. Independent Troubleshooting Ticket Mapping

The six independently completed tickets demonstrate practical application of the troubleshooting methodology.

| Ticket | Primary troubleshooting focus |
|---|---|
| [INC-001 — External Connectivity Failure](../04-troubleshooting/completed-incidents/INC-001-external-connectivity-failure.md) | Interface, addressing, routing, and connectivity isolation. |
| [INC-002 — Shared File Permission Failure](../04-troubleshooting/completed-incidents/INC-002-shared-file-permission-failure.md) | User credentials, group ownership, and targeted permission correction. |
| [INC-003 — Scheduled Task Failure](../04-troubleshooting/completed-incidents/INC-003-scheduled-task-failure.md) | Scheduler state, process verification, startup configuration, and reported scheduled execution. |
| [INC-004 — SSH & Shared File Failure](../04-troubleshooting/completed-incidents/INC-004-ssh-and-shared-file-failure.md) | Multiple affected components, SSH service recovery, and file permissions. |
| [INC-005 — Scheduled Log Update Failure](../04-troubleshooting/completed-incidents/INC-005-scheduled-log-update-failure.md) | Scheduler availability, file ownership, and manual write verification. |
| [INC-006 — Application Logging Failure](../04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md) | Directory ownership, inode exhaustion, scheduler recovery, and application output verification. |

The dedicated ticket reports contain incident-specific diagnostic evidence, corrective actions, verification results, and limitations.

The methodology intentionally avoids duplicating their complete command sequences.

Additional guided procedures are documented in the [Guided Practice Scenarios](../04-troubleshooting/guided-practice/README.md).

---

## 22. Diagnostic Starting Points

| Reported symptom | Initial investigation |
|---|---|
| External connectivity unavailable | Interface, IP addressing, routing, gateway, and external reachability. |
| Hostname resolution failure | IP connectivity and resolver configuration. |
| SSH connection refused | Client endpoint, forwarding configuration, service state, and listener availability. |
| Authentication failure | User identity, authentication configuration, and relevant logs. |
| Slow server performance | CPU, load average, available memory, swap, and processes. |
| Service unavailable | Unit state, process state, logs, configuration, and dependencies. |
| Permission denied | Active credentials, ownership, applicable permissions, and resource context. |
| No space left on device | Filesystem capacity, inode availability, and other applicable storage limits. |
| Scheduled task not executing | Scheduler state, crontab, schedule, execution environment, and output. |
| Missing application log entries | Application state, logging configuration, permissions, storage, and scheduler dependencies where applicable. |
| Package unavailable | Repository metadata, package status, executable availability, and functionality. |
| Virtual machine boot failure | Guest configuration, hypervisor, host virtualization, and hardware dependencies. |

These starting points are intended to guide investigation rather than replace evidence-based diagnostic decisions.

---

## 23. Incident Documentation Standards

Technical documentation should preserve the relationship between the reported symptom, collected evidence, identified cause, corrective action, and verified outcome.

### Recommended Ticket Structure

| Section | Purpose |
|---|---|
| Ticket identification | Identify the incident and affected environment. |
| Reported issue | Describe the symptom and expected behavior. |
| Troubleshooting methodology | Explain the diagnostic reasoning. |
| Evidence collected | Record relevant commands, observations, and output. |
| Root cause or contributing faults | Explain the cause supported by available evidence. |
| Resolution | Document the corrective actions performed. |
| Verification | Establish the resulting system state and functional outcome. |
| Limitations | Identify unavailable evidence or unverified behavior. |
| Key lesson | Summarize the transferable troubleshooting principle. |

### Evidence Integrity

Incident documentation should distinguish:

- Commands documented as executed.
- Commands included as reference examples.
- Supplementary diagnostic recommendations.
- Reconstructed configuration examples.
- Reported outcomes.
- Individually retained verification evidence.

Do not present a reconstructed command, expected result, or illustrative configuration as original captured evidence.

Do not claim a root cause when the available evidence establishes only a possible explanation or contributing condition.

---

## 24. Confidentiality, Integrity & Availability

Infrastructure troubleshooting should consider the operational security implications of diagnostic and corrective activities.

### Confidentiality

Review diagnostic information before publication or external sharing.

Potentially sensitive material includes:

- Authentication information.
- Private keys and credentials.
- User information.
- Internal infrastructure identifiers.
- Application configuration.
- Log contents.
- Unrelated personal information.

The documented environment uses controlled lab identifiers.

Their inclusion provides technical context but does not remove the need to review all evidence before publication.

### Integrity

Preserve the accuracy of technical documentation and system configuration.

- Inspect before modifying.
- Preserve appropriate recovery copies.
- Apply targeted corrections.
- Avoid unnecessarily broad permissions.
- Distinguish original evidence from reconstructed examples.
- Verify resulting configuration and functionality.

### Availability

Consider the effect of corrective operations on system and application availability.

Potentially disruptive operations include:

- Service restarts.
- Network configuration changes.
- Process termination.
- Package upgrades.
- Filesystem modifications.
- Host virtualization changes.
- System reboot and shutdown.

Operational authorization, dependency awareness, and recovery planning are important when applying these techniques outside a controlled lab.

---

## 25. Core Troubleshooting Rules

The foundational lab established seven recurring troubleshooting principles.

| Principle | Practical meaning |
|---|---|
| Verify instead of assuming | Collect evidence before attributing a symptom to a cause. |
| Troubleshoot in layers | Investigate dependencies in a logical order. |
| Inspect before restarting | Preserve useful diagnostic context before changing service state. |
| Retest after every change | Determine whether each correction affected the original problem. |
| Use the least disruptive correction | Modify only what is necessary to restore expected functionality. |
| Understand temporary vs. persistent state | Distinguish runtime recovery from durable configuration. |
| Remember that the host matters | Consider hypervisor and host dependencies when investigating virtual machines. |

These principles apply across networking, remote administration, services, permissions, storage, logging, and scheduled-task troubleshooting.

The central objective is to understand why a problem occurs and establish evidence that the corrective action addressed it.

---

## Technical Competencies Reinforced

The project reinforced seven primary technical competency areas.

| Competency | Practical scope |
|---|---|
| Linux administration | Ubuntu Server deployment, CLI administration, resource inspection, storage recognition, package management, and scheduled tasks. |
| Networking | Interface inspection, addressing, routing, gateway testing, DNS, application connectivity, and NAT forwarding. |
| Process administration | Process identification, PID recognition, resource inspection, job control, and signals. |
| Service administration | systemd inspection, runtime control, startup configuration, controlled outages, and recovery verification. |
| Logging and troubleshooting | Journal analysis, filtering, event correlation, file-based logs, and live log observation. |
| Users and permissions | Account and group administration, ownership, permission troubleshooting, and setgid behavior. |
| Remote administration | OpenSSH, PowerShell SSH access, forwarding, verbose diagnostics, and session verification. |

These competencies represent foundational hands-on lab experience rather than production infrastructure administration.

## Professional Relevance

The troubleshooting methodology supports foundational competencies relevant to:

- Network Operations Center technicians and analysts.
- IT technical support.
- Linux support.
- Infrastructure support.
- Application support.
- Entry-level system administration.

The project emphasizes systematic investigation, technical communication, incident documentation, controlled remediation, and functional verification.

## Documentation & Evidence

This methodology is based on the following original Homelab 1 written records:

- Lab-1 Primary Lab Document.
- Lab-1 Linux Command Reference.
- Lab-1 Linux Concepts, Command Understanding & Extensions.
- Lab-1 Guided Practice Scenarios.
- Lab-1 Troubleshooting Scenarios Portfolio.
- Lab-1 Linux Troubleshooting Quick Reference & Decision Guide.

The Concepts & Extensions document provides the primary conceptual foundation.

The Primary Lab Document establishes the foundational environment, practical exercises, troubleshooting methodology, and technical outcomes.

The guided and independent troubleshooting records provide scenario-specific applications of these concepts.

Supplementary technical explanations are included where necessary to clarify command behavior, diagnostic interpretation, and operational limitations.

## Scope & Limitations

This project establishes foundational Linux administration and troubleshooting experience in a controlled virtualized environment.

It does not establish:

- Production infrastructure administration experience.
- Complete original terminal-output retention.
- Execution of every supplementary diagnostic command.
- Advanced LVM modification experience.
- Comprehensive performance benchmarking.
- Enterprise monitoring platform implementation.
- Enterprise automation platform implementation.
- Successful persistence testing for every independent incident.
- Exhaustive verification of every possible application behavior.

The documented methodology provides a foundation for later work involving advanced networking, multiple Linux servers, storage expansion, web and application infrastructure, Bash, monitoring, incident response, and Ansible.

These future development areas are not presented as completed Homelab 1 implementations.

## Final Status

**Status: Foundational Linux troubleshooting methodology documented and applied through guided exercises and six independently completed troubleshooting tickets.**

The project demonstrates structured diagnostic reasoning, targeted corrective actions, functional verification, and technical documentation across multiple Linux infrastructure components.

---

## Repository Navigation

- [Project Overview](../README.md)
- [Server Deployment](../01-server-deployment/README.md)
- [System Administration](../02-system-administration/README.md)
- [Remote Administration](../03-remote-administration/README.md)
- [Troubleshooting Portfolio](../04-troubleshooting/README.md)
- [Guided Practice Scenarios](../04-troubleshooting/guided-practice/README.md)
- [Linux Command Reference](command-reference.md)
