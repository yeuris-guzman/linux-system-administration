# INC-004 — Multi-Fault SSH & Shared File Incident

## Incident Overview

| Incident Attribute | Details |
|---|---|
| Incident ID | INC-004 |
| Incident category | Multi-fault infrastructure troubleshooting |
| Affected system | Ubuntu-Server01 |
| Reported issues | SSH remote access and shared file modification |
| Reporting user | `junior1` |
| SSH verification account | `labadmin` |
| Affected file | `/tmp/shared-team.txt` |
| Recorded completion date | September 1, 2026 |
| Incident classification | Independent Homelab Troubleshooting |
| Completion method | Independently completed |
| SSH fault | Inactive SSH service and socket |
| File access fault | Missing group read and write permissions |
| Final status | Resolved within tested scope |

## Reported Issue

The user `junior1` reported two problems affecting Ubuntu-Server01:

- Remote SSH access was no longer functioning.
- The user could access the server locally but could not modify the shared file at `/tmp/shared-team.txt`.

The simulated incident description indicated that both functions had previously worked.

The objective was to independently investigate each reported problem, identify the respective technical faults, implement targeted corrective actions, and verify the affected functionality.

This incident represents an independently completed infrastructure support ticket within a controlled Linux homelab environment.

The reported incident was simulated, while the investigation, diagnosis, corrective actions, and functional verification were performed independently on the lab system.

It is distinct from the guided practice exercises and is not presented as an actual customer or production incident.

## Lab Environment

### System Configuration

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 Pro |
| Guest operating system | Ubuntu Server 24.04 LTS |
| Virtualization platform | Oracle VirtualBox |
| Virtual machine | Ubuntu-Server01 |
| Guest hostname | `ubuntu-server01` |
| Service manager | systemd |
| Network configuration | VirtualBox NAT |

### SSH Configuration

| Component | Configuration |
|---|---|
| Remote access protocol | SSH |
| SSH implementation | OpenSSH |
| Service unit | `ssh.service` |
| Socket unit | `ssh.socket` |
| Expected guest SSH port | TCP 22 |
| Host forwarding address | `127.0.0.1` |
| Host forwarding port | TCP 2222 |
| Guest network interface | `enp0s3` |
| Baseline guest IPv4 address | `10.0.2.15/24` |
| Verification account | `labadmin` |

The guest addressing and NAT forwarding configuration reflect the broader Homelab 1 environment.

The guest IPv4 address was assigned through DHCP and should not be interpreted as a permanently reserved address or an address independently reverified during this incident.

### Shared File Configuration

| Component | Configuration |
|---|---|
| Affected user | `junior1` |
| Associated group | `support` |
| Affected file | `/tmp/shared-team.txt` |
| File owner | `root` |
| File group | `support` |
| Initial symbolic permissions | `-rw-------` |
| Initial numeric mode | `0600` |
| Intended group access | Read and write |

The numeric permission mode is derived from the symbolic permissions recorded in the incident documentation.

## Technologies & Tools

| Technology or Tool | Application |
|---|---|
| Ubuntu Server | Affected Linux system |
| Oracle VirtualBox | Virtualized infrastructure |
| VirtualBox NAT | Host-to-guest SSH connectivity |
| OpenSSH | Remote administration |
| systemd | Service and socket management |
| `systemctl` | Unit activity and enablement inspection |
| `ss` | TCP listener inspection |
| `sshd -t` | SSH configuration validation |
| `pgrep` | Process inspection |
| `journalctl` | Supplementary service log investigation |
| `ssh` | Remote login verification |
| Linux users and groups | Authorization analysis |
| `chmod` | Targeted permission modification |
| Shell output redirection | File modification testing |
| `cat` | File content verification |

## Troubleshooting Methodology

The investigation was conducted independently using a structured, multi-fault troubleshooting methodology.

The reported symptoms were separated into two troubleshooting paths.

The SSH failure concerned remote connectivity and application availability.

The shared file failure concerned authorization to modify a local filesystem resource.

Although both symptoms affected the same server, their simultaneous occurrence did not establish a shared root cause.

Each fault was independently investigated, diagnosed, corrected, and tested within the documented verification scope.

### Multi-Fault Investigation Strategy

```mermaid
flowchart TD
    A["Two Reported Problems"]
    B["Investigate SSH Failure"]
    C["Investigate Shared File Failure"]
    D["Inactive SSH Service and Socket"]
    E["Missing Group Read and Write Permissions"]
    F["Restore SSH Components"]
    G["Restore Authorized Group Permissions"]
    H["Test Remote Login"]
    I["Test File Modification as Affected User"]
    J["Evaluate Both Verification Results"]
    K{"Both Scoped Tests Successful?"}
    L["Document Verified Recovery and Limitations"]
    M["Continue Investigation or Escalate"]

    A --> B
    A --> C
    B --> D
    C --> E
    D --> F
    E --> G
    F --> H
    G --> I
    H --> J
    I --> J
    J --> K
    K -->|Yes| L
    K -->|No or Incomplete| M
```

The diagram summarizes the two separately investigated faults and their respective corrective actions.

Overall recovery within the tested scope requires successful verification of both functions.

Successful verification using one account does not establish successful access using every other account.

The diagram represents conceptual troubleshooting methodology rather than a captured system execution trace.

---

## Issue 1 — SSH Remote Access Failure

### Reported Symptoms

Remote SSH access to Ubuntu-Server01 was no longer functioning.

The incident narrative describes reproducing the remote failure from Windows and performing transport-related connectivity testing.

The exact initial Windows connectivity-test command, destination, and complete output are not retained in the incident record.

Consequently, comprehensive end-to-end guest transport reachability before remediation is not established.

The investigation subsequently identified abnormal server-side SSH service, socket, process, and listener conditions.

### SSH Connectivity Architecture

The Homelab 1 environment used VirtualBox NAT port forwarding to support SSH administration from the Windows host.

```mermaid
flowchart TD
    A["Windows SSH Client"]
    B["Host Loopback TCP 2222"]
    C["VirtualBox NAT Port Forwarding"]
    D["Expected Guest TCP 22 Endpoint"]
    E{"Configured SSH Activation Model"}
    F["Service-Managed SSH Listener"]
    G["systemd-Managed Listening Socket"]
    H["Activate Associated SSH Service"]
    I["OpenSSH Connection Handling"]
    J["SSH Protocol Negotiation and Authentication"]
    K["Remote Linux Session"]

    A --> B
    B --> C
    C --> D
    D --> E
    E -->|Service Managed| F
    E -->|Socket Activated| G
    F --> I
    G --> H
    H --> I
    I --> J
    J --> K
```

The diagram illustrates two conceptual OpenSSH activation models.

It does not establish that both models were independently configured or tested during the incident.

The exact listener ownership and activation sequence are not retained in the original verification output.

The host-side forwarding endpoint is distinct from the guest-side listening endpoint.

A successful TCP connection to the host forwarding endpoint does not independently establish that the complete guest connection path, SSH protocol negotiation, authentication, or remote session is functional.

### Investigation & Evidence

The incident record identifies the following initial server-side findings:

| Diagnostic Area | Recorded Finding |
|---|---|
| SSH service | Inactive |
| SSH socket | Inactive |
| SSH daemon process | No matching `sshd` process reported |
| Expected guest TCP 22 listener | No listener reported |
| Service logs | Clean termination or deactivation |

These findings directed the investigation toward the SSH application and its associated systemd components.

The incident documentation summarizes the initial findings without retaining every initial diagnostic command and complete terminal output.

The explicitly documented post-resolution commands are presented in the verification section.

### Service and Socket Relationship

Ubuntu Server can use systemd socket activation for OpenSSH.

The two relevant units were:

| Unit | Purpose |
|---|---|
| `ssh.service` | Manages the SSH server service |
| `ssh.socket` | Manages socket-based listening and activation when configured |

Under socket activation, systemd may establish and maintain the listening socket and activate the associated SSH service when required.

Under a service-managed configuration, the SSH daemon may establish its own listening sockets.

An inactive SSH service does not always establish that SSH is unavailable because an active socket unit may still accept connections and activate the service.

Similarly, an inactive socket unit does not independently establish SSH unavailability if a separately operating SSH service maintains the required listener.

### Service and Socket State Interpretation

| Service State | Socket State | Possible Interpretation |
|---|---|---|
| Active | Inactive | Service-managed SSH may be available |
| Inactive | Active | Socket activation may provide SSH access |
| Active | Active | Both units active under the configured model |
| Inactive | Inactive | Expected units unavailable; listener state requires confirmation |

These combinations represent conceptual interpretations rather than separately reproduced configurations.

The active state of a service or socket does not independently establish successful remote authentication.

In this incident, the reported combination of inactive service, inactive socket, absent daemon process, and absent TCP 22 listener supported the conclusion that the expected SSH server functionality was unavailable.

### Log Interpretation

The incident record describes clean SSH termination and deactivation messages.

These findings were consistent with orderly service deactivation.

The original record interprets the findings as supporting an administrative shutdown.

However, clean termination messages do not independently establish:

- Which account initiated the shutdown.
- Whether the shutdown was intentional.
- Which administrative command was used.
- Whether another event triggered the shutdown.
- Why both SSH units became inactive.

The precise initiating event remains undetermined.

### SSH Root Cause

The immediate technical fault was the unavailability of the expected SSH server components.

Both `ssh.service` and `ssh.socket` were reported inactive.

No matching SSH daemon process or expected TCP 22 listener was reported.

The combined findings supported the conclusion that the expected guest SSH endpoint was unavailable.

The investigation did not establish a specific SSH configuration syntax error, authentication failure, firewall rule, or NAT forwarding misconfiguration as the cause.

The underlying event that caused the SSH components to become inactive was not established.

## SSH Resolution

The affected SSH components were started using:

```bash
sudo systemctl start ssh.socket
sudo systemctl start ssh
```

These are the corrective commands retained in the incident documentation.

### Corrective Action Breakdown

| Command | Purpose |
|---|---|
| `sudo systemctl start ssh.socket` | Request activation of the SSH socket unit |
| `sudo systemctl start ssh` | Request activation of the SSH service unit |

Starting one systemd unit may activate other related units according to their dependencies and activation configuration.

Under socket activation, an incoming connection may also activate the associated SSH service.

Starting both units was the documented corrective procedure for this specific incident.

It should not be interpreted as a universal requirement for every OpenSSH installation.

### Corrective Action Rationale

The investigation identified unavailable SSH components rather than a confirmed configuration syntax or authentication problem.

The corrective action addressed the identified service and socket conditions without introducing unrelated configuration changes.

No SSH package reinstallation, server reboot, authentication policy modification, firewall modification, or NAT forwarding change is documented as part of this repair.

Successful activation and restored functionality required subsequent verification.

## SSH Post-Resolution Verification

### Step 1 — Inspect Service and Socket State

The SSH service and socket were inspected using:

```bash
systemctl is-active ssh
systemctl is-active ssh.socket
```

These commands query the current active states of the respective systemd units.

The results must be interpreted according to the intended OpenSSH activation model.

The incident record retains both commands but does not reproduce their individual literal outputs.

### Step 2 — Inspect the Expected TCP Listener

The guest TCP listener was inspected using:

```bash
sudo ss -tlnp | grep ':22'
```

#### Command Breakdown

| Component | Purpose |
|---|---|
| `ss` | Inspect socket information |
| `-t` | Select TCP sockets |
| `-l` | Select listening sockets |
| `-n` | Display numeric addresses and ports |
| `-p` | Display associated process information when available |
| `grep ':22'` | Filter output containing the specified text |

The command was used to investigate the expected SSH listening port.

The `grep` expression is a text filter rather than an exact numeric port selector.

It may also match other port numbers or fields containing the same character sequence.

Under socket activation, the associated listening socket may be maintained by systemd rather than exclusively by a continuously running SSH daemon.

The complete listener output, exact listening addresses, and listener ownership are not retained.

A more specific numeric port-filtering command is provided in the supplementary diagnostic section.

### Step 3 — Validate SSH Configuration

The SSH server configuration was tested using:

```bash
sudo sshd -t
```

This command checks the SSH daemon configuration for validity and performs relevant host-key sanity checks.

Successful execution normally produces no output.

A successful configuration test does not independently establish:

- Successful service activation.
- Availability of the expected listener.
- Correct network reachability.
- Successful user authentication.
- Secure configuration.
- Successful remote session establishment.

The command is retained as part of the post-resolution verification sequence.

It is not presented as a documented pre-change validation procedure.

The exact output and exit status are not reproduced.

### Step 4 — Inspect the SSH Process

The SSH process was inspected using:

```bash
pgrep -a sshd
```

By default, `pgrep` matches process names against the supplied regular-expression pattern.

The `-a` option displays matching process identifiers and full command lines.

It does not change the matching behavior to full command-line matching.

The command can provide supporting evidence of matching SSH daemon processes.

Process-name matching is subject to process visibility and naming limitations.

A matching process does not independently establish listener availability or successful remote access.

The exact process identifiers and command-line output are not retained.

### Step 5 — Inspect Startup Configuration

The enablement configuration of both SSH units was inspected using:

```bash
systemctl is-enabled ssh
systemctl is-enabled ssh.socket
```

These commands inspect unit-file enablement states.

Enablement and current activity are separate systemd conditions.

A unit may be active without being enabled, and an enabled unit may not currently be active.

The intended enablement configuration depends on the installed OpenSSH package and configured activation model.

Enablement does not guarantee successful activation during a future boot.

The incident record includes both inspection commands but does not retain their individual literal results.

No `systemctl enable` operation is documented during this ticket.

Consequently, no startup configuration modification or successful post-reboot SSH verification is claimed.

### Step 6 — Verify Actual Remote SSH Login

The SSH connection was tested from Windows using:

```powershell
ssh -p 2222 labadmin@127.0.0.1
```

#### Command Breakdown

| Component | Purpose |
|---|---|
| `ssh` | Initiate an SSH client connection |
| `-p 2222` | Select the host forwarding port |
| `labadmin` | Specify the remote login account |
| `127.0.0.1` | Connect to the host loopback endpoint |

The incident record explicitly states that the remote login succeeded.

This provided functional evidence that the tested SSH connection path was operational.

Successful login required the relevant forwarding, guest SSH endpoint, protocol negotiation, and authentication components to support the connection.

The exact authentication method, session output, and host-key verification details are not retained.

### SSH Verification Summary

| Verification Area | Evidence |
|---|---|
| Service activity | Inspection commands documented |
| Socket activity | Inspection commands documented |
| TCP 22 listener | Inspection command documented |
| Listener ownership | Not established |
| SSH configuration validity | Test command documented |
| SSH daemon process | Inspection command documented |
| Unit enablement | Inspection commands documented |
| Actual remote login | Reported successful |
| Login account tested | `labadmin` |
| Login as `junior1` | Not established |
| Post-reboot startup | Not established |

The successful remote login was the strongest documented functional evidence of SSH recovery.

However, the reporting user was `junior1`, while the successful SSH verification used `labadmin`.

The incident therefore establishes restoration of the tested SSH connection and authentication path for `labadmin`.

It does not independently establish successful remote authentication as `junior1`.

---

## Issue 2 — Shared File Permission Failure

### Reported Symptoms

The user `junior1` could access Ubuntu-Server01 locally but could not modify the shared file:

```text
/tmp/shared-team.txt
```

The file access failure was investigated separately from the SSH failure.

Successful local server access did not establish that the affected user had sufficient authorization to modify the shared resource.

### Investigation & Evidence

The incident record identifies the following findings:

| Diagnostic Area | Recorded Finding |
|---|---|
| Affected user | `junior1` |
| User group membership | Member of `support` |
| Affected file | `/tmp/shared-team.txt` |
| File owner | `root` |
| File group | `support` |
| Initial permissions | `-rw-------` |
| Derived numeric mode | `0600` |
| Group permissions | No ordinary read or write permission |

The incident narrative describes reproducing the file modification failure as the affected user and inspecting identity, group membership, ownership, and permissions.

The exact initial diagnostic command sequence and complete terminal output are not retained for this part of Ticket #004.

The initial ownership and symbolic permission findings are explicitly documented.

### Initial Permission Interpretation

The recorded symbolic permissions were:

```text
-rw-------
```

The leading `-` identifies a regular file.

The corresponding numeric permission mode was:

```text
0600
```

| Permission Class | Symbolic Permissions | Numeric Value |
|---|---|---:|
| Owner | `rw-` | 6 |
| Group | `---` | 0 |
| Other | `---` | 0 |

The file was owned by `root:support`.

The affected user belonged to the `support` group but was not the file owner.

Under traditional Unix permission-bit evaluation, the applicable group class provided no ordinary read, write, or execute permissions.

Traditional owner, group, and other permission classes are not cumulative.

The owner class takes precedence when the relevant process credentials match the file owner.

Otherwise, the group class applies when the relevant group credentials match the file group.

The other class applies when neither the owner nor group class matches.

A process does not ordinarily fall back to another traditional permission class merely because its applicable class lacks the requested permission.

### Account Membership vs. Active Process Credentials

Configured account membership and active process credentials are distinct.

Linux filesystem permission checks normally use the process's filesystem user and group credentials, including applicable supplementary groups.

These credentials generally correspond to the effective user and group identities in ordinary interactive sessions.

A group membership change in the account database does not necessarily update the credentials of an already-running session.

The incident record identifies `junior1` as a member of `support`.

The complete initial process credential output is not reproduced.

The reported successful append after the group permission correction supports the documented group-access diagnosis.

### Additional Access-Control Considerations

Traditional permission bits are not the only mechanisms that may influence filesystem access.

Additional considerations include:

- Extended POSIX ACLs.
- Process capabilities.
- Mandatory access controls.
- Filesystem attributes.
- Read-only filesystem configuration.
- Path traversal restrictions.
- Filesystem-specific behavior.

No additional access-control mechanism was established as a contributing fault during this incident.

### Shared File Root Cause

The affected file was associated with the intended group, and `junior1` was reported to belong to that group.

However, the group permission class lacked the read and write permissions required by the documented shared-access model.

The missing write permission explained the reported inability to append content under the documented access model.

The missing read permission was an additional access restriction addressed by the repair.

Read permission is not ordinarily required merely to append data to an existing regular file.

The investigation did not identify incorrect file ownership or missing group membership as the immediate cause.

The underlying event that removed or failed to establish the required group permissions was not determined.

## Shared File Resolution

The group permissions were restored using:

```bash
sudo chmod g+r /tmp/shared-team.txt
sudo chmod g+w /tmp/shared-team.txt
```

These are the corrective commands explicitly retained in the incident record.

### Corrective Action Breakdown

| Command | Purpose |
|---|---|
| `sudo chmod g+r /tmp/shared-team.txt` | Add group-class read permission |
| `sudo chmod g+w /tmp/shared-team.txt` | Add group-class write permission |

The commands require an execution context authorized to modify the file's permissions.

The incident record does not establish the exact account-switching sequence used before performing the administrative changes.

No assumption is made that `junior1` possessed sudo privileges.

### Permission Transformation

The expected ordinary permission transformation was:

| Stage | Symbolic Permissions | Numeric Mode |
|---|---|---|
| Initial configuration | `-rw-------` | `0600` |
| After adding group read | `-rw-r-----` | `0640` |
| After adding group write | `-rw-rw----` | `0660` |

The intermediate and final modes are derived from the recorded initial permissions and corrective commands.

They assume successful execution of the commands against the intended file without intervening permission changes.

They are not presented as separately captured terminal outputs.

The incident record does not retain a final `ls -l` or `stat` result for this file.

### Conceptual Permission Comparison

| Permission Class | Before | Expected After |
|---|---|---|
| Owner | `rw-` | `rw-` |
| Group | `---` | `rw-` |
| Other | `---` | `---` |

The corrective commands targeted the ordinary group-class permission bits without requesting an ownership change or granting ordinary permissions to the other class.

When extended POSIX ACLs are present, modifying group-class permission bits can modify the ACL mask and affect the effective permissions of applicable named users and group entries.

No extended ACL inspection or separate ACL configuration procedure is documented during INC-004.

### Corrective Action Rationale

The file already had the intended group ownership, and the affected user was reported to belong to that group.

The documented repair restored the missing group permissions instead of modifying unrelated account or ownership configuration.

Write permission addressed the original append failure.

Read permission supported the intended shared-file access model and subsequent content inspection.

The authorization requirements should be established before granting either permission in an operational environment.

Group write access is not restricted exclusively to `junior1`.

It may permit other eligible group members to modify, overwrite, or truncate the file, subject to applicable security restrictions.

Group-wide permission changes should therefore be evaluated against the intended access requirements rather than assumed to represent least privilege in every environment.

## Shared File Post-Resolution Verification

### Step 1 — Repeat the File Modification Operation

The incident record retains the following verification command:

```bash
echo "hello world" >> /tmp/shared-team.txt
```

The append operation was performed as `junior1`.

The shell normally establishes append redirection before executing the associated command.

For an existing regular file, the operation normally requires sufficient file write permission and traversal access along the relevant path.

The append operator may also create the destination if it does not exist and file creation is permitted.

If the destination cannot be opened, the associated command may not execute.

The incident record explicitly states that the write succeeded as `junior1`.

This provided functional evidence that the affected user's required modification operation had been restored.

### Step 2 — Inspect the File Content

The file contents were inspected using:

```bash
cat /tmp/shared-team.txt
```

The incident record states that the new content appeared.

The relevant test content was:

```text
hello world
```

The complete original file contents are not reproduced.

Finding matching text alone would not independently establish a new append if identical content already existed.

The documented successful write and observation of new content together support the reported functional recovery.

The exact account context of the separate `cat` invocation is not explicitly retained.

Consequently, successful read access specifically as `junior1` is not independently established beyond the reported verification sequence.

### Shared File Verification Summary

| Verification Area | Result |
|---|---|
| Initial ownership | `root:support` |
| Initial permission mode | `0600` |
| Group read correction | Documented |
| Group write correction | Documented |
| Expected final permission mode | `0660` |
| Final mode captured separately | Not established |
| File append as `junior1` | Reported successful |
| New file content | Reported present |
| Read access as `junior1` | Exact context not retained |
| Access by other group members | Not established |

The reported functional verification established restoration of the affected user's append operation.

It did not independently establish the complete effective access configuration for every user or group.

## File Permissions vs. Directory Permissions

File access and directory access involve different authorization requirements.

| Operation | Ordinary Permission Requirements |
|---|---|
| Read an existing file | File read permission and path traversal |
| Append to an existing file | File write permission and path traversal |
| Overwrite an existing file | File write permission and path traversal |
| Create a new file | Parent-directory write and execute permissions, with required path traversal |
| Delete a file | Parent-directory write and execute permissions, subject to additional restrictions |
| Rename a file | Applicable source and destination directory permissions, subject to additional restrictions |

These requirements describe ordinary discretionary access-control behavior.

Extended ACLs, capabilities, mandatory access controls, filesystem attributes, and other restrictions may affect the actual authorization decision.

### Temporary Directory Considerations

The affected file was located under `/tmp`.

Linux systems commonly configure `/tmp` as a shared writable directory with the sticky bit enabled.

The sticky bit restricts removal and renaming of directory entries by users who are not otherwise authorized.

It does not inherently prevent an authorized user from modifying the contents of an existing file.

Linux may also impose additional restrictions on opening existing regular files with creation flags in shared sticky directories.

For example, applicable `fs.protected_regular` settings can affect certain file-opening operations.

Such restrictions depend on the system configuration, directory permissions, file ownership, and operation performed.

The reported successful append establishes that the tested operation succeeded under the observed conditions.

The exact `/tmp` permission configuration and protected-file settings were not independently established during INC-004.

These considerations represent supplementary technical context rather than additional identified faults.

---

## Investigation Summary & Root Cause Analysis

The independent investigation identified two distinct technical faults.

| Diagnostic Area | SSH Failure | Shared File Failure |
|---|---|---|
| Affected functionality | Remote administration | Shared file modification |
| Immediate fault | Inactive SSH components | Missing group write permission |
| Additional finding | Expected listener unavailable | Missing group read permission |
| Supporting evidence | Inactive units and absent daemon/listener | `root:support` with mode `0600` |
| Corrective action | Start affected SSH units | Add group read and write |
| Functional test | Remote SSH login | Append as affected user |
| Underlying cause | Undetermined | Undetermined |

The two failures affected the same Linux server but involved different infrastructure components.

No causal relationship between the SSH shutdown and the file permission configuration was established.

The investigation therefore treated the failures as separate faults within a single incident.

## Before & After Comparison

### SSH Recovery

| Verification Area | Before Resolution | After Resolution |
|---|---|---|
| SSH service | Inactive | Start and inspection documented |
| SSH socket | Inactive | Start and inspection documented |
| SSH daemon process | No matching process reported | Inspection documented |
| Expected TCP 22 listener | No listener reported | Inspection documented |
| Remote SSH access | Reported unavailable | Login as `labadmin` successful |

The individual post-resolution service, socket, listener, and process outputs are not reproduced.

The successful remote login establishes functional recovery of the tested connection path.

### Shared File Recovery

| Verification Area | Before Resolution | After Resolution |
|---|---|---|
| File ownership | `root:support` | No ownership change documented |
| Group permissions | `---` | Expected `rw-` |
| Numeric mode | `0600` | Expected `0660` |
| Append as `junior1` | Reported unsuccessful | Reported successful |
| New test content | Failed append reported | New content reported present |

The expected final permission mode is derived rather than independently captured.

## Troubleshooting Decision Tree

The following workflow extends the independent multi-fault troubleshooting methodology demonstrated during the incident.

```mermaid
flowchart TD
    A["Multiple Reported Symptoms"]
    B["Separate and Reproduce Each Symptom"]
    C["Investigate SSH Failure"]
    D["Investigate File Access Failure"]
    E["Inspect Client, Transport and SSH Components"]
    F["Inspect User Context, Ownership and Permissions"]
    G{"SSH Fault and Authorized Correction Established?"}
    H{"File Fault and Authorized Correction Established?"}
    I["Apply Targeted SSH Correction"]
    J["Apply Targeted Permission Correction"]
    K["Test Remote Login Using Identified Account"]
    L["Repeat Required File Operation as Affected User"]
    M{"SSH Test Successful?"}
    N{"File Test Successful?"}
    O["Record SSH Result and Account Tested"]
    P["Record File Result and User Context"]
    Q["Continue SSH Investigation or Escalate"]
    R["Continue File Investigation or Escalate"]
    S["Record Unresolved or Unverified SSH Status"]
    T["Record Unresolved or Unverified File Status"]
    U["Evaluate Both Component Statuses"]
    V{"Both Required Scoped Tests Successful?"}
    W{"All Original User-Specific Requirements Verified?"}
    X["Document Complete Verified Recovery"]
    Y["Document Scoped Recovery and Remaining Limitations"]
    Z["Keep Unresolved Components Open or Escalated"]

    A --> B
    B --> C
    B --> D
    C --> E
    D --> F
    E --> G
    F --> H
    G -->|Yes| I
    G -->|No| Q
    H -->|Yes| J
    H -->|No| R
    I --> K
    J --> L
    K --> M
    L --> N
    M -->|Yes| O
    M -->|No or Unavailable| Q
    N -->|Yes| P
    N -->|No or Unavailable| R
    Q --> S
    R --> T
    O --> U
    P --> U
    S --> U
    T --> U
    U --> V
    V -->|Yes| W
    V -->|No or Incomplete| Z
    W -->|Yes| X
    W -->|No| Y
```

The workflow distinguishes individual component recovery from complete incident closure.

Each investigation requires its own supporting evidence, authorized corrective action, and functional verification.

Failed or unavailable tests must remain documented as unresolved or unverified rather than being treated as successful.

The final decision also distinguishes successful scoped testing from complete recovery of the original user's requirements.

INC-004 supports scoped recovery because SSH login succeeded as `labadmin` and file modification succeeded as `junior1`.

Successful SSH login as `junior1` was not independently established.

The workflow is supplementary and does not represent additional failures reproduced during the incident.

## Relationship to Previous Troubleshooting Tickets

INC-004 incorporates concepts demonstrated separately in earlier Homelab 1 activities.

However, the incident introduces a distinct, independently completed multi-fault troubleshooting requirement.

### Comparison with INC-002

| Attribute | INC-002 | INC-004 |
|---|---|---|
| Completion method | Independent | Independent |
| Affected file | `/tmp/shared-team.txt` | `/tmp/shared-team.txt` |
| Affected user | `junior1` | `junior1` |
| Initial ownership | `root:support` | `root:support` |
| Initial permission mode | `0640` | `0600` |
| Missing group permissions | Write | Read and write |
| Corrective action | `chmod g+w` | `chmod g+r` and `chmod g+w` |
| Final or expected mode | `0660` | `0660` |
| Additional simultaneous fault | None documented | SSH components unavailable |

Although both tickets involved the same file and user, their recorded initial permission configurations differed.

INC-002 focused on restoring missing group write permission.

INC-004 addressed missing group read and write permissions alongside a separate SSH availability failure.

Both troubleshooting tickets were completed independently.

The exact fault-injection procedures used to establish these separate initial conditions are not retained.

### Relationship to SSH Administration

The foundational SSH administration exercise demonstrated:

- Remote SSH connectivity through VirtualBox NAT.
- Service and process inspection.
- Listener inspection.
- SSH session verification.
- Controlled service management.

INC-004 independently applies related concepts within a multi-fault troubleshooting scenario.

It specifically includes investigation and restoration of both the SSH service and socket.

### Relationship to Shared Directory Administration

The foundational shared-directory exercise used:

```text
/srv/linuxsupport
```

That exercise demonstrated group-based directory access and setgid inheritance.

INC-004 instead addressed permissions on an existing shared file:

```text
/tmp/shared-team.txt
```

The `support` group used in INC-004 is distinct from the `linuxsupport` group used in the foundational shared-directory exercise.

No setgid configuration, group inheritance modification, or file relocation is documented during INC-004.

The exercises demonstrate related but distinct filesystem authorization concepts.

## Supplementary Diagnostic Commands

The following commands extend the troubleshooting techniques demonstrated during the incident.

They are provided as operational reference and are not presented as additional executed procedures during INC-004.

### SSH — Verify Host-Side TCP Reachability

From Windows PowerShell:

```powershell
Test-NetConnection 127.0.0.1 -Port 2222
```

Tests TCP connectivity to the host forwarding endpoint.

A successful result does not independently establish end-to-end guest transport connectivity, SSH application availability, or successful authentication.

The incident narrative describes transport-related testing, but this exact command variant is not retained for INC-004.

### SSH — Inspect Service and Socket Details

```bash
systemctl status ssh.service
systemctl status ssh.socket
```

Displays detailed unit information, including available activity, substate, process information, listening configuration, and recent journal information where applicable.

### SSH — Inspect Socket Activation

```bash
systemctl list-sockets --all
systemctl cat ssh.service
systemctl cat ssh.socket
```

These commands assist with identifying socket activation relationships and backing unit configuration.

The backing configuration files should be interpreted alongside the service manager's currently loaded configuration.

### SSH — Inspect Exact TCP Port

```bash
sudo ss -ltnp 'sport = :22'
```

Selects listening TCP sockets with local source port 22.

This is more specific than filtering the textual output for `:22`.

Listener addresses and associated processes should be interpreted according to the intended SSH activation model.

### SSH — Inspect Matching Processes

```bash
pgrep -a -x sshd
```

Searches for processes whose process names exactly match `sshd` and displays their process identifiers and command lines.

This does not comprehensively identify every SSH-related process.

An active socket-based listener may exist without a currently running SSH daemon process.

### SSH — Review Current-Boot Logs

```bash
sudo journalctl -u ssh.service -u ssh.socket -b --no-pager
```

Displays available current-boot journal entries associated with both SSH units.

Journal evidence may assist with investigating activation, termination, configuration, and service failures.

Log availability depends on access permissions, logging configuration, and retention.

### SSH — Inspect Effective Configuration

```bash
sudo sshd -T
```

Displays the effective SSH daemon configuration calculated for the invocation.

Connection-specific `Match` conditions may require additional connection context to evaluate accurately.

The calculated configuration does not independently establish that an already-running service is using the same configuration.

The output may include sensitive operational details and should be reviewed before publication.

### SSH — Perform Verbose Client Diagnostics

From Windows:

```powershell
ssh -v -p 2222 labadmin@127.0.0.1
```

Provides additional client-side diagnostic information during connection establishment, protocol negotiation, and authentication.

Verbose output should be reviewed before external publication.

### SSH — Verify Remote Session Identity

After a successful remote login:

```bash
hostname
whoami
id
```

These commands help establish the remote hostname, effective user identity, and relevant user and group credentials.

The hostname alone is not cryptographic proof of server identity.

SSH host-key verification remains a separate security requirement.

### File Access — Inspect Affected User Context

```bash
whoami
id
```

Run from the affected user's context to inspect the effective username and relevant active user and group credentials.

Configured account membership should not be confused with the credentials of an already-running session.

### File Access — Inspect Configured Group Membership

```bash
id junior1
getent group support
```

Displays configured identity and group information.

The group database membership list does not necessarily include every user whose primary group is `support`.

### File Access — Inspect Ownership and Permissions

```bash
ls -l /tmp/shared-team.txt
stat -c '%A %a %U:%G %n' /tmp/shared-team.txt
```

Displays relevant file metadata, including symbolic permissions, numeric mode, owner, and group.

These commands could provide stronger evidence of the final permission configuration.

When the supplied path is a symbolic link, ordinary `ls -l` and GNU `stat` without dereferencing options normally describe the link itself.

The intended object should therefore be established before interpreting the metadata or performing privileged modifications.

### File Access — Inspect Directory and Path Components

```bash
ls -ld /tmp
namei -l /tmp/shared-team.txt
```

These commands assist with inspecting directory permissions, ownership, path components, and symbolic links where applicable.

They may help identify unexpected path conditions before administrative changes.

Path inspection alone does not eliminate race conditions in a directory that other users can modify.

### File Access — Inspect Extended ACLs

When the applicable utility is installed:

```bash
getfacl /tmp/shared-team.txt
```

Displays applicable access ACL information that may affect effective permissions.

### File Access — Inspect Newly Generated Content

```bash
stat /tmp/shared-team.txt
tail -n 5 /tmp/shared-team.txt
```

The first command displays available file metadata.

The second displays up to the final five lines of the file.

Comparing the relevant file state before and after an authorized test can strengthen evidence of successful modification.

Metadata changes alone do not identify the process or user responsible for the modification.

## Confidentiality, Integrity & Availability

### Confidentiality

The incident involved remote administration and shared-file access.

Both areas can expose sensitive operational information if diagnostic evidence is published without appropriate review.

Potentially sensitive information includes:

- User account identifiers.
- Internal hostnames and network addressing.
- SSH forwarding configuration.
- Authentication logs.
- SSH configuration details.
- Group membership information.
- Internal file paths.
- Shared file contents.

The identifiers and addressing included in this report represent the controlled homelab environment.

Real operational identifiers and file contents should be reviewed for sensitivity before publication.

No passwords, private keys, authentication tokens, or sensitive production file contents are included in this Markdown.

#### SSH Confidentiality Considerations

SSH protects session data in transit when appropriately configured and when the remote endpoint is correctly authenticated.

SSH encryption does not independently protect stored files, private keys, local diagnostic logs, or other data at rest.

The host forwarding endpoint used the loopback address `127.0.0.1`.

A loopback-bound forwarding endpoint limits direct access through non-loopback host interfaces under normal conditions.

It does not independently establish comprehensive isolation from local processes, proxies, tunnels, or other forwarding mechanisms.

VirtualBox NAT should not be treated as a substitute for host and guest security controls.

#### Shared File Confidentiality Considerations

The initial ordinary file permission mode granted read and write permissions only to the owner class.

The documented correction added group-class read permission.

Under the traditional permission model, this expands ordinary read access to eligible members of the associated group.

Such a change should be based on established authorization requirements.

Extended ACLs, process capabilities, and other security mechanisms may affect the complete access configuration.

### Integrity

The investigation used targeted changes to restore two separate functions.

The SSH repair addressed the inactive service and socket.

The shared-file repair addressed the missing group permissions.

Relevant operational practices include:

- Establish the intended service and access requirements.
- Collect relevant pre-change evidence.
- Verify the intended administrative target.
- Avoid assuming simultaneous symptoms share one cause.
- Apply authorized and appropriately scoped corrective actions.
- Preserve unrelated configuration.
- Verify each affected function independently.
- Document remaining limitations.

#### SSH Integrity Considerations

Before restoring a previously inactive SSH service or socket, an administrator should determine whether the shutdown was intentional.

SSH may have been stopped temporarily for maintenance, security containment, or another authorized operational reason.

Restoring the service without reviewing that context could reintroduce an unwanted access path.

SSH configuration validation does not independently establish that the configuration meets organizational security requirements.

Host-key verification, authentication policies, authorized accounts, and network exposure should be evaluated separately when relevant.

An unexpected SSH host-key change should be investigated and verified through a trusted source rather than automatically accepted.

No SSH authentication policy or host-key configuration change was documented during this incident.

#### Shared File Integrity Considerations

Group write permission may allow eligible users to overwrite, truncate, or otherwise modify the shared file.

It is not equivalent to append-only authorization.

The intended group membership and modification requirements should therefore be established before restoring group write access.

The file was located under `/tmp`, which is commonly writable by multiple users.

Predictable paths in shared temporary directories may introduce risks involving symbolic links, unexpected existing files, resource substitution, and race conditions.

GNU `chmod` normally follows a symbolic link supplied directly as a command-line operand and modifies the referenced file's permissions.

Privileged permission changes against predictable paths therefore require careful target verification.

Administrators should verify the intended file identity and use an appropriately controlled location when possible.

Inspection alone does not eliminate race conditions if another party can subsequently change the path.

For persistent shared resources, an appropriately controlled directory under `/srv` may be preferable to a shared temporary directory.

Such a directory should have ownership and permissions appropriate to the intended users and workload.

No file relocation, temporary-file vulnerability, or attack was identified or reproduced during INC-004.

### Availability

The SSH failure affected the tested remote administration path.

The file permission failure affected the user's ability to modify a specific shared resource.

Neither symptom independently established complete server unavailability.

The targeted corrective actions restored the tested functions without requiring a documented server reboot or broad configuration changes.

Relevant availability practices include:

- Maintain an alternative administrative access path.
- Avoid unnecessary SSH restarts or configuration changes.
- Verify a new remote session before closing an existing administrative session.
- Preserve unrelated service and socket configuration.
- Avoid broad or recursive permission changes.
- Verify the affected file operation as the intended user.
- Consider retention requirements for temporary resources.
- Document unresolved account-specific verification requirements.

Stopping an SSH socket and stopping an SSH service can have different effects on new connections and existing sessions.

The actual behavior depends on the activation model, unit dependencies, process management, and service configuration.

Administrative access should not be assumed to remain available during such changes.

The successful SSH login as `labadmin` did not independently verify remote access as `junior1`.

The successful file append as `junior1` did not independently verify every authorized user's access.

### Supplementary Change & Recovery Considerations

A recovery procedure should account for the two separate corrective actions.

Reversing the SSH activation could interrupt remote administration.

Removing the restored group permissions could recreate the shared-file access failure.

Any rollback should consider:

- The current service and socket configuration.
- Existing remote sessions.
- Alternative administrative access.
- Current file identity, ownership, and permissions.
- Extended ACLs when applicable.
- Intervening authorized changes.
- Dependencies on the restored functionality.

No rollback operation is documented during INC-004.

These considerations represent supplementary operational guidance rather than additional implemented controls.

## Key Findings

- Multiple simultaneous symptoms do not automatically establish a shared root cause.
- Host-side TCP reachability and end-to-end SSH functionality are distinct conditions.
- SSH service and socket activity must be interpreted according to the configured activation model.
- systemd may maintain the listening socket under socket activation.
- Clean service deactivation does not independently identify the initiating event.
- SSH configuration validation does not establish successful authentication or remote access.
- Actual remote login provides stronger functional evidence than service-state inspection alone.
- Successful login as one account does not establish successful authentication as another account.
- Configured group membership and active process credentials are distinct.
- Correct group membership does not guarantee sufficient file permissions.
- Group read and write permissions represent separate authorization requirements.
- File content modification and directory entry modification require different permissions.
- Privileged permission changes in shared temporary directories require careful target verification.
- Derived permission modes should not be presented as captured terminal output.
- Each reported symptom requires separate functional verification.
- Overall incident closure must reflect the actual verification scope.

## Technical Skills Demonstrated

### Linux Service Administration

- systemd service and socket inspection
- SSH service and socket restoration
- Service activation awareness
- Unit-file enablement inspection

### Networking & Remote Administration

- SSH remote connectivity troubleshooting
- Host-to-guest NAT forwarding interpretation
- TCP listener inspection
- Transport versus application-layer fault isolation
- Remote SSH login verification

### Process & Configuration Analysis

- SSH daemon process inspection
- Service log interpretation
- SSH configuration validation
- Correlation of service, socket, listener, and process findings

### Linux Access Control

- User and group membership interpretation
- File ownership analysis
- Symbolic and numeric permission interpretation
- Targeted group permission modification
- Affected-user file modification verification

### Troubleshooting & Incident Handling

- Independent incident investigation
- Independent technical decision-making
- Multi-fault symptom separation
- Structured diagnostic sequencing
- Technical fault isolation
- Root cause analysis
- Evidence correlation
- Independent corrective action selection
- Targeted remediation
- Functional verification
- Identification of verification boundaries
- Structured incident documentation

### Security & Operational Awareness

- Least-privilege principles
- Authorization-aware troubleshooting
- Remote administration security awareness
- Controlled service restoration
- Shared-resource access control
- Recognition of change-management requirements

## Professional Relevance

This independently completed ticket demonstrates troubleshooting techniques relevant to Linux administration, technical support, application support, and infrastructure operations.

Infrastructure support tickets may contain multiple symptoms that affect the same system without sharing a single technical cause.

Treating every symptom as part of one failure can lead to unnecessary configuration changes, incorrect root cause conclusions, and premature incident closure.

INC-004 demonstrates the ability to independently investigate multiple infrastructure failures, isolate separate technical faults, select appropriate corrective actions, and verify restored functionality within the documented testing scope.

The investigation demonstrates the importance of separating remote connectivity, service availability, authentication, and filesystem authorization.

It also demonstrates that each corrective action requires its own verification evidence.

These techniques are applicable to responsibilities commonly associated with:

- Network Operations Center (NOC) Technician
- Linux Support Engineer
- Technical Support Engineer
- Application Support Analyst
- Linux Web Hosting Support
- IT Infrastructure Support
- Junior Linux System Administrator

## Documentation & Evidence

### Primary Incident Reference

| Reference Attribute | Details |
|---|---|
| Source document | `(DailyReview)Lab-1 Troubleshooting-Scenarios-Portfolio-REVISED.docx` |
| Incident reference | Ticket #004 |
| Original incident title | Multi-Fault SSH + Shared File Incident |
| Recorded completion date | September 1, 2026 |
| Completion method | Independent practical troubleshooting |
| Evidence type | Written troubleshooting record |

This incident belongs to the independently completed Homelab 1 troubleshooting ticket collection.

It is separate from the guided practice exercises documented elsewhere in the repository.

### Documented SSH Evidence

The incident record describes:

- Inactive SSH service and socket findings.
- Absence of a matching SSH daemon process.
- Absence of the expected TCP 22 listener.
- Clean termination or deactivation findings.
- SSH socket and service start commands.
- Service and socket activity inspection commands.
- TCP listener inspection command.
- SSH configuration validation command.
- SSH process inspection command.
- Service and socket enablement inspection commands.
- Successful remote SSH login as `labadmin`.

### Documented Shared File Evidence

The incident record describes:

- File ownership of `root:support`.
- Initial symbolic permissions of `-rw-------`.
- Membership of `junior1` in the `support` group.
- Missing group read and write permissions.
- Group read permission correction.
- Group write permission correction.
- Successful append operation as `junior1`.
- Observation of new file content.

### Evidence Attribution

The incident report distinguishes between:

- Independently completed practical troubleshooting activities.
- Recorded diagnostic findings.
- Documented corrective commands.
- Reported functional verification.
- Derived permission modes.
- Broader Homelab 1 environment information.
- Conceptual Mermaid diagrams.
- Supplementary diagnostic commands.
- Supplementary operational recommendations.

The incident document does not retain every initial diagnostic command or complete terminal output.

The exact post-resolution SSH unit states, process identifiers, listener addresses, listener ownership, configuration-test output, and enablement results are not reproduced.

The final ordinary file permission mode is derived from the recorded initial permissions and corrective commands.

The Mermaid diagrams represent conceptual architecture and troubleshooting methodology rather than captured system execution traces.

Complete raw terminal transcripts and dedicated screenshots are not reproduced in this Markdown.

## Incident Scope & Limitations

This ticket was completed independently within a controlled Linux homelab environment.

The independently completed practical scope included:

- Investigation of two simultaneous infrastructure failures.
- SSH service and socket troubleshooting.
- SSH daemon and listener investigation.
- SSH service log interpretation.
- SSH service and socket restoration.
- SSH configuration-test execution.
- SSH enablement inspection.
- Successful remote login as `labadmin`.
- Shared-file authorization troubleshooting.
- Group membership and permission interpretation.
- Targeted group read and write restoration.
- Successful file modification as `junior1`.

The following activities or outcomes are not claimed as completed or established within this incident:

- Comprehensive pre-resolution end-to-end transport verification.
- SSH package reinstallation.
- SSH configuration file modification.
- SSH authentication policy modification.
- SSH key-based authentication deployment.
- SSH host-key replacement.
- Firewall rule modification.
- NAT forwarding configuration modification.
- SSH unit enablement modification.
- Post-reboot SSH verification.
- Successful remote login as `junior1`.
- User account creation.
- Group creation or membership modification.
- File ownership modification.
- Separate extended ACL implementation.
- Recursive permission remediation.
- Setgid configuration.
- Shared file relocation.
- Comprehensive access testing across multiple accounts.
- Independent final file permission metadata capture.
- Independent confirmation of the read-test account.
- Temporary-file vulnerability testing.
- Permission or service rollback testing.
- Identification of the initiating events behind either fault.

The exact fault-injection procedures are not established in the incident record.

The investigation, diagnosis, corrective actions, and documented verification activities were completed independently within a controlled homelab environment.

The incident is distinct from the guided practice scenarios and does not represent a customer or production incident.

Independent completion does not change the documented technical verification boundaries.

## Final Incident Status

### SSH Remote Access

| Resolution Attribute | Final Result |
|---|---|
| Immediate technical fault | Inactive SSH service and socket |
| Corrective action | Start both SSH units |
| Service and socket inspection | Documented |
| Listener and process inspection | Documented |
| Configuration validation | Command documented |
| Enablement inspection | Documented |
| Actual remote login | Reported successful |
| Verified login account | `labadmin` |
| Remote login as `junior1` | Not established |
| Post-reboot startup | Not established |
| Underlying cause | Undetermined |
| Final status | Tested SSH access restored |

### Shared File Access

| Resolution Attribute | Final Result |
|---|---|
| Immediate technical fault | Missing group write permission |
| Additional access restriction | Missing group read permission |
| Affected user | `junior1` |
| Initial ownership | `root:support` |
| Initial permission mode | `0600` |
| Expected final permission mode | `0660` |
| Corrective action | Add group read and write |
| Original append operation | Reported successful as `junior1` |
| New file content | Reported present |
| Read access as `junior1` | Exact context not retained |
| Underlying cause | Undetermined |
| Final status | Tested file modification restored |

### Overall Resolution

The independently conducted investigation identified and addressed two distinct infrastructure faults affecting remote administration and shared-file modification.

Both investigated technical faults received targeted corrective actions.

The affected SSH components were started, followed by successful remote login as `labadmin`.

The shared file's group read and write permissions were corrected, followed by successful modification as `junior1`.

The independently completed ticket demonstrates separate troubleshooting, technical decision-making, targeted remediation, and functional verification of multiple simultaneous failures.

**Completion classification: Independently completed homelab troubleshooting ticket.**

**Final status: Resolved within tested scope — SSH login as `labadmin` and file modification as `junior1` restored.**

Complete user-specific recovery would require additional verification of SSH access as `junior1` and any remaining authorization requirements.

---

## Related Documentation

- [SSH Configuration & Troubleshooting](../../03-remote-administration/ssh-configuration-and-troubleshooting.md)
- [Process & Service Management](../../02-system-administration/process-and-service-management.md)
- [Users, Groups & Permissions](../../02-system-administration/users-groups-and-permissions.md)
- [Logging & Log Analysis](../../02-system-administration/logging-and-log-analysis.md)
- [Network Configuration](../../01-server-deployment/network-configuration.md)
- [INC-001 — External Network Connectivity Failure](INC-001-external-connectivity-failure.md)
- [INC-002 — Shared File Permission Failure](INC-002-shared-file-permission-failure.md)
- [INC-003 — Scheduled Task Failure](INC-003-scheduled-task-failure.md)
