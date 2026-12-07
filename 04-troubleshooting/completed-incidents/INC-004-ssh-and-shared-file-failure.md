# INC-004 — SSH & Shared File Failure

## 1. Incident Overview

| Attribute | Details |
|---|---|
| Ticket ID | INC-004 |
| Incident | Multi-Fault SSH & Shared File Failure |
| Project | Homelab 1 — Ubuntu Server & Remote Administration |
| Completion date | September 1, 2026 |
| Classification | Independently completed troubleshooting ticket |
| Environment | Controlled Linux homelab |
| Affected system | Ubuntu-Server01 |
| Reporting user | junior1 |
| Affected components | OpenSSH and shared-file permissions |
| Technical categories | Remote administration, service management, and access control |
| SSH root cause | Inactive SSH service and socket |
| Shared-file root cause | Missing group write permission |
| Additional permission finding | Missing group read permission |
| Resolution | Restore SSH availability and required group permissions |
| Status | Resolved within tested scope — SSH access restored as labadmin and shared-file modification restored as junior1 |

This ticket demonstrates independent troubleshooting of multiple simultaneous Linux faults through structured investigation, service and socket management, network-layer fault isolation, access-control analysis, targeted remediation, and separate functional verification.

The incident was completed within a controlled homelab environment rather than a production system.

---

## 2. Reported Issue

The user `junior1` reported two problems on Ubuntu-Server01:

1. Remote SSH access was no longer working.
2. When accessing the server locally, the user could not modify the team's shared file.

The affected shared file was:

```text
/tmp/shared-team.txt
```

Both functions had previously worked.

Although the symptoms were reported together, the investigation treated them as separate problems until evidence established whether they were related.

### Troubleshooting Objectives

- Investigate the remote SSH failure.
- Distinguish network transport from SSH application availability.
- Inspect the SSH service, socket, listener, process, configuration, and logs.
- Restore remote administrative access.
- Investigate the shared-file modification failure.
- Verify the affected user's identity and group membership.
- Inspect file ownership and permission bits.
- Restore the required access without granting excessive permissions.
- Verify both repairs independently.

The objective was to restore the affected functionality without assuming that both symptoms shared a common root cause.

---

## 3. Lab Environment

### Infrastructure

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 |
| Hypervisor | Oracle VirtualBox |
| Guest operating system | Ubuntu Server 24.04 LTS |
| Virtual machine | Ubuntu-Server01 |
| Hostname | ubuntu-server01 |
| Virtual networking | VirtualBox NAT |
| Guest network interface | enp0s3 |
| Documented guest IPv4 address | 10.0.2.15/24 |
| Documented NAT gateway | 10.0.2.2 |
| Service manager | systemd |

The network configuration provides context from the foundational homelab environment.

A separate inspection of every network configuration value was not retained during INC-004.

### SSH Environment

| Component | Configuration |
|---|---|
| Remote client | Windows OpenSSH client |
| SSH server | OpenSSH Server |
| Service unit | ssh.service |
| Socket unit | ssh.socket |
| Guest SSH port | TCP 22 |
| Host forwarding address | 127.0.0.1 |
| Host forwarding port | TCP 2222 |
| Successful remote login account | labadmin |

### Shared-File Environment

| Component | Configuration |
|---|---|
| Reporting and affected user | junior1 |
| Affected file | /tmp/shared-team.txt |
| File owner | root |
| File group | support |
| Initial permissions | 0600 |
| Derived corrected permissions | 0660 |

The `support` group used in this ticket is distinct from the `linuxsupport` group used during the foundational Linux users, groups, and permissions exercises.

The final numeric file mode is derived from the documented initial permissions and corrective commands.

---

## 4. Technologies & Tools

| Technology or tool | Purpose |
|---|---|
| Ubuntu Server | Affected Linux operating system |
| Oracle VirtualBox | Virtualized lab infrastructure |
| VirtualBox NAT | Host-to-guest network connectivity |
| OpenSSH | Remote administrative access |
| Windows OpenSSH client | Remote SSH connectivity testing |
| systemd | Service and socket management |
| systemctl | Inspect and manage systemd units |
| ss | Inspect TCP listening sockets |
| sshd | SSH server and configuration validation |
| pgrep | Inspect matching SSH processes |
| Linux journal | Investigate service termination and activity |
| Linux users and groups | Identity and authorization analysis |
| Linux filesystem permissions | Inspect and correct file access |
| chmod | Modify filesystem permission bits |
| echo | Generate test content |
| Shell redirection | Append test content to the shared file |
| cat | Verify resulting file contents |
| sudo | Execute authorized administrative operations |

---

## 5. Troubleshooting Methodology

The investigation separated the reported symptoms into two independent troubleshooting paths.

```mermaid
flowchart TD
    A["Two reported problems"] --> B["Separate symptoms and evidence"]
    B --> C["Issue 1: SSH remote access"]
    B --> D["Issue 2: Shared-file access"]
    C --> E["Investigate client and transport"]
    E --> F["Inspect service, socket, listener and process"]
    F --> G["Restore SSH availability"]
    G --> H["Verify actual remote login"]
    D --> I["Reproduce write failure"]
    I --> J["Inspect identity, groups and file permissions"]
    J --> K["Restore required group access"]
    K --> L["Verify modification as junior1"]
    H --> M["Evaluate both results"]
    L --> M
    M --> N["Document both resolutions"]
```

### Investigation Separation

| Investigation area | SSH failure | Shared-file failure |
|---|---|---|
| Primary symptom | Remote login unavailable | File modification denied |
| Initial investigation | Client and transport reachability | Affected-user write operation |
| Affected subsystem | SSH service and socket | Filesystem access control |
| Immediate cause | Inactive SSH components | Missing group write permission |
| Additional finding | Clean service deactivation | Missing group read permission |
| Corrective action | Start SSH socket and service | Restore group read and write |
| Functional verification | Actual remote SSH login | Successful append as junior1 |

The original incident methodology emphasizes that troubleshooting one issue should not contaminate the evidence for the other.

The two reported symptoms were investigated and addressed independently.

---

## 6. Issue 1 — SSH Investigation & Evidence

### Step 1 — Investigate the Remote Access Failure

The original incident narrative records that the SSH failure was reproduced from Windows and transport reachability was confirmed.

However, the original record does not retain:

- The exact initial Windows SSH command.
- The complete initial SSH error message.
- The exact TCP reachability test command.
- The precise destination and timing of the transport test.
- The complete TCP test output.

The reported transport finding is preserved as documented.

It does not independently establish that a successful TCP connection to the guest's SSH listener occurred before remediation.

The server-side investigation subsequently identified inactive SSH components and no TCP/22 listener.

This distinction preserves the original incident narrative without assigning unsupported details to the transport test.

### Step 2 — Inspect SSH Service and Socket State

The original investigation established that both SSH units were inactive:

```text
ssh.service — inactive
ssh.socket  — inactive
```

These are summarized documented findings rather than complete terminal transcripts.

#### Service and Socket Roles

| Component | Purpose |
|---|---|
| ssh.service | Manages the OpenSSH server process through systemd. |
| ssh.socket | Provides systemd-managed socket activation when configured. |
| sshd | OpenSSH server daemon. |
| TCP 22 | Documented guest SSH listening port. |

OpenSSH can operate through different service activation models.

With conventional service-managed activation, the SSH daemon manages its listening sockets.

With systemd socket activation, systemd manages the configured listening socket and can activate the associated SSH service when required.

An inactive `ssh.service` alone therefore does not necessarily establish that SSH is unavailable.

The service, socket, listener, process, and functional connection results must be considered together.

### Step 3 — Inspect Listener and Process State

The original investigation established:

- No TCP/22 listening socket was identified.
- No sshd process was identified.

Combined with the inactive service and socket, these findings supported the conclusion that the expected SSH service was unavailable at the server application layer.

The exact initial listener and process command outputs were not retained.

### Step 4 — Investigate Service Logs

The original incident record describes clean SSH termination and deactivation.

The documented interpretation was that the findings supported an administrative shutdown rather than a crash.

However, clean termination does not independently establish:

- Who stopped the service.
- Whether the shutdown was intentional.
- Which administrative operation caused it.
- Whether an automated process was involved.
- Why both SSH units became inactive.

No unauthorized administrative activity or cybersecurity attack was established.

### SSH Investigation Summary

| Investigation area | Documented finding |
|---|---|
| Remote SSH connection | Unsuccessful before remediation |
| Transport reachability | Reported as confirmed; exact test details unavailable |
| ssh.service | Inactive |
| ssh.socket | Inactive |
| TCP/22 listener | Absent |
| sshd process | Absent |
| Journal evidence | Clean termination/deactivation |

### Confirmed Immediate Technical Cause

The SSH service and socket were inactive, with no identified SSH daemon or TCP/22 listener.

The combined evidence isolated the immediate server-side fault to unavailable SSH components.

The underlying event responsible for the inactive state was not established.

---

## 7. SSH Resolution

The original incident record documents the following corrective commands in this order:

```bash
sudo systemctl start ssh.socket
sudo systemctl start ssh
```

### Step 1 — Start the SSH Socket

```bash
sudo systemctl start ssh.socket
```

This requests activation of the SSH socket unit.

When socket activation is configured, the socket unit manages the relevant listening socket and can participate in activating the associated service.

### Step 2 — Start the SSH Service

```bash
sudo systemctl start ssh
```

This requests activation of the SSH service.

The documented corrective sequence restored SSH functionality.

### Corrective Action Summary

| Corrective command | Objective |
|---|---|
| `sudo systemctl start ssh.socket` | Restore SSH socket activity. |
| `sudo systemctl start ssh` | Restore SSH service activity. |

```mermaid
flowchart LR
    A["SSH service and socket inactive"] --> B["Start ssh.socket"]
    B --> C["Start ssh.service"]
    C --> D["Verify service and socket"]
    D --> E["Verify listener and process"]
    E --> F["Validate SSH configuration"]
    F --> G["Test actual remote login"]
```

### Activation Model Considerations

Starting both units represents the documented corrective sequence for this specific incident.

It is not a universal requirement for restoring OpenSSH.

Depending on the installed configuration:

- An active socket may activate the SSH service when a connection arrives.
- A conventionally managed SSH service may provide its own listening sockets.
- An inactive service may be expected before socket-triggered activation.
- Unit dependencies and configuration may affect the appropriate recovery sequence.

The installed activation model should be inspected before applying administrative changes.

### Remediation Scope

The documented resolution did not require:

- Reinstalling OpenSSH.
- Changing the SSH listening port.
- Changing the VirtualBox forwarding rule.
- Modifying firewall rules.
- Disabling authentication controls.
- Rebooting the server.

Starting a systemd unit restores runtime activity when activation succeeds.

It does not independently change the unit's startup enablement configuration.

No separate SSH enablement correction was retained in the original incident record.

---

## 8. SSH Post-Resolution Verification

The original incident record retains seven server-side verification commands and one Windows SSH login command.

### Step 1 — Verify SSH Service Activity

```bash
systemctl is-active ssh
```

This checks the SSH service's current runtime activity state.

### Step 2 — Verify SSH Socket Activity

```bash
systemctl is-active ssh.socket
```

This checks the SSH socket unit's current runtime activity state.

The expected state of each unit depends on the installed activation model.

### Step 3 — Verify the TCP Listener

```bash
sudo ss -tlnp | grep ':22'
```

#### Command Breakdown

| Component | Purpose |
|---|---|
| `ss` | Inspect socket information. |
| `-t` | Display TCP sockets. |
| `-l` | Display listening sockets. |
| `-n` | Display numeric addresses and ports. |
| `-p` | Display associated process information when available. |
| `grep ':22'` | Filter output for the specified text pattern. |

The original command is preserved exactly as documented.

The text filter can also match port numbers beginning with 22, such as 2222.

The actual local port field must therefore be inspected to confirm an exact TCP/22 match.

A more specific supplementary command is:

```bash
sudo ss -tlnp 'sport = :22'
```

This filters listening TCP sockets by local port 22.

The more specific command is a supplementary diagnostic reference rather than an additional command confirmed as executed during INC-004.

### Step 4 — Validate SSH Configuration

```bash
sudo sshd -t
```

This tests the SSH daemon configuration and performs applicable host-key sanity checks.

Successful configuration validation does not independently establish:

- That SSH is currently listening.
- That the intended port is reachable.
- That a specific user's authentication succeeds.
- That the VirtualBox forwarding rule is working.

The configuration check is one component of the broader verification process.

### Step 5 — Verify SSH Process State

```bash
pgrep -a sshd
```

This searches for matching process names and displays matching process IDs and full command lines.

Depending on the SSH activation model and connection state, the number and type of SSH processes may vary.

The `-a` option changes the displayed output rather than the matching criteria.

The complete original process output was not retained.

### Step 6 — Inspect Startup Enablement

```bash
systemctl is-enabled ssh
systemctl is-enabled ssh.socket
```

These commands inspect the enablement states of the SSH service and socket units.

Runtime activity and startup enablement represent separate conditions.

| Verification area | What it establishes |
|---|---|
| Service activity | Current runtime service state |
| Socket activity | Current runtime socket-unit state |
| Listener inspection | Local TCP listening state |
| Configuration validation | SSH configuration and applicable host-key sanity |
| Process inspection | Matching process availability |
| Enablement inspection | Unit-file enablement state |
| Actual SSH login | Functional remote access for the tested account |

The original incident record confirms that startup configuration was inspected.

The exact enablement results were not retained.

### Step 7 — Verify Actual Remote SSH Login

From Windows:

```powershell
ssh -p 2222 labadmin@127.0.0.1
```

#### Command Breakdown

| Component | Purpose |
|---|---|
| `ssh` | Start the OpenSSH client. |
| `-p 2222` | Connect to TCP port 2222 on the destination. |
| `labadmin` | Specify the remote login account. |
| `127.0.0.1` | Specify the Windows host's loopback address. |

Documented result:

**Remote login succeeded.**

### Host-to-Guest Connection Architecture

```mermaid
flowchart LR
    A["Windows SSH client"] --> B["127.0.0.1:2222"]
    B --> C["VirtualBox NAT port forwarding"]
    C --> D["Ubuntu guest TCP 22"]
    D --> E["OpenSSH authentication"]
    E --> F["Successful labadmin session"]
```

The documented connection used the host-side forwarding port rather than directly connecting to guest TCP port 22.

The successful login demonstrated that the relevant forwarding path and SSH authentication worked for the tested account.

### Account-Specific Verification

The reporting user was:

```text
junior1
```

The successful remote SSH login used:

```text
labadmin
```

The successful login establishes restored SSH functionality for `labadmin`.

It does not independently establish successful SSH authentication for `junior1`.

A separate login test as `junior1` would be required to verify complete recovery of that user's remote access.

### SSH Verification Summary

| Verification objective | Result |
|---|---|
| Start SSH socket | Documented |
| Start SSH service | Documented |
| Inspect service activity | Completed |
| Inspect socket activity | Completed |
| Inspect TCP listener | Completed |
| Validate SSH configuration | Completed |
| Inspect SSH process | Completed |
| Inspect startup enablement | Completed |
| Actual remote login as labadmin | Successful |
| Separate remote login as junior1 | Not established |

The original incident narrative documents successful SSH recovery and actual remote login.

The complete server-side verification outputs were not retained for every command.

---

## 9. Issue 2 — Shared-File Investigation & Evidence

### Step 1 — Investigate the Reported File Modification Failure

The user `junior1` reported being unable to modify:

```text
/tmp/shared-team.txt
```

The original incident methodology describes reproducing the failure as the affected user and investigating the relevant access-control settings.

The complete initial write command and error output were not retained.

The investigation focused on the user's authorization to modify the existing shared file.

### Step 2 — Inspect User Identity and Group Membership

The original incident record establishes that:

```text
junior1 belongs to support
```

The affected user already belonged to the intended shared-file group.

Adding the user to the group was therefore unnecessary for the documented correction.

Configured account membership and active process group credentials can differ following membership changes.

### Step 3 — Inspect File Ownership

The affected file was owned by:

```text
root:support
```

| Attribute | Documented value |
|---|---|
| Owner | root |
| Assigned group | support |
| Affected user | junior1 |
| Relevant group membership | support |

The file was assigned to the intended group.

No ownership change was required.

### Step 4 — Inspect File Permissions

The original documented permission string was:

```text
-rw-------
```

Equivalent numeric permission bits:

```text
0600
```

#### Permission Breakdown

| Permission class | Symbolic | Numeric | Basic mode permissions |
|---|---|---:|---|
| Owner | rw- | 6 | Read and write |
| Group | --- | 0 | No access |
| Other | --- | 0 | No access |

The group permission class did not provide read or write access.

Although `junior1` belonged to `support`, the applicable group permission class lacked write permission.

This directly explained the failed append operation under the documented basic permission model.

Missing group read permission was an additional access restriction.

Read permission is not ordinarily required simply to append to an existing file.

### Step 5 — Determine the Applicable Permission Class

Under the basic Linux discretionary access-control model:

1. The owner class applies when the process's filesystem UID matches the file owner.
2. Otherwise, the group class applies when the process's filesystem GID or a supplementary group matches the file's assigned group.
3. If neither condition applies, the other class is evaluated.

The filesystem UID and GID ordinarily match the process's effective UID and GID.

The basic permission classes are not cumulative.

For the documented incident, the group permission class was applicable.

```mermaid
flowchart TD
    A["Affected user: junior1"] --> B{"Filesystem UID matches file owner?"}
    B -->|No| C{"Applicable group credentials match support?"}
    C -->|Yes| D["Group permission class applies"]
    D --> E["Group permissions: ---"]
    E --> F["Group write permission missing"]
    E --> G["Group read permission also missing"]
    F --> H["Append operation denied"]
    G --> I["Read access restricted"]
    B -->|Yes| J["Evaluate owner permissions"]
    C -->|No| K["Evaluate other permissions"]
```

This diagram illustrates the basic permission model relevant to the incident.

Extended POSIX ACLs, filesystem attributes, capabilities, mandatory access controls, and mount restrictions may also affect access decisions in other environments.

### Shared-File Investigation Summary

| Investigation area | Documented finding |
|---|---|
| Affected user | junior1 |
| Affected file | /tmp/shared-team.txt |
| Required group | support |
| Group membership | Present |
| File owner | root |
| Assigned group | support |
| Initial permissions | 0600 |
| Group write permission | Missing — direct cause of failed modification |
| Group read permission | Missing — additional access restriction |

### Confirmed Immediate Technical Cause

The applicable group permission class lacked write permission.

The affected user already belonged to the intended group.

The documented correction restored both group read and write access without changing ownership or group membership.

The original incident record does not establish why the permissions were initially absent.

---

## 10. Shared-File Resolution

The original incident record documents two separate permission corrections.

### Step 1 — Restore Group Read Permission

```bash
sudo chmod g+r /tmp/shared-team.txt
```

#### Command Breakdown

| Component | Purpose |
|---|---|
| `sudo` | Execute the authorized administrative correction. |
| `chmod` | Modify filesystem permission bits. |
| `g` | Select the group permission class. |
| `+` | Add the specified permission. |
| `r` | Specify read permission. |

This command adds group read permission.

It restores read access under the applicable basic permission model but does not independently restore write access.

### Step 2 — Restore Group Write Permission

```bash
sudo chmod g+w /tmp/shared-team.txt
```

This command adds group write permission.

The write permission addresses the reported append failure.

The original two-command sequence is preserved rather than replaced with an equivalent combined command.

### Permission Transformation

Initial documented permissions:

```text
-rw-------
0600
```

Derived permissions after adding group read:

```text
-rw-r-----
0640
```

Derived permissions after adding group write:

```text
-rw-rw----
0660
```

| Permission class | Initial | After g+r | After g+w |
|---|---|---|---|
| Owner | rw- | rw- | rw- |
| Group | --- | r-- | rw- |
| Other | --- | --- | --- |
| Numeric mode | 0600 | 0640 | 0660 |

```mermaid
flowchart LR
    A["Initial mode: 0600"] --> B["chmod g+r"]
    B --> C["Derived mode: 0640"]
    C --> D["chmod g+w"]
    D --> E["Derived final mode: 0660"]
    E --> F["Verify access as junior1"]
```

The intermediate and final modes are derived from the original documented permission string and corrective commands.

Separate intermediate and final metadata outputs were not retained.

No separate functional retest between the two permission changes was documented.

### Least-Privilege Rationale

The correction restored the documented intended shared-file read and write access through the existing authorized group.

It did not require:

- Changing the file owner.
- Changing the assigned group.
- Adding junior1 to another group.
- Granting execute permission.
- Expanding the other permission class.
- Recursively changing directory permissions.

Group write permission addressed the reported modification failure.

Group read permission restored the intended ability to inspect shared-file contents.

If the intended access policy required append-only functionality without read access, the appropriate permission correction could differ.

The documented correction provided ordinary group read and write access rather than enforcing append-only behavior.

Eligible members of `support` received the applicable group access under the basic permission model, subject to additional access-control restrictions.

The correction was not exclusive to `junior1`.

### Administrative Execution Context

The corrective commands require an appropriately authorized administrative context.

The original incident record does not retain the exact account-switching sequence used to perform the privileged corrections.

The subsequent successful append operation was explicitly attributed to `junior1`.

### Extended ACL Considerations

When an extended POSIX ACL exists, the displayed group-class permission bits can represent the ACL mask rather than only the owning group's permissions.

Changing group-class permissions may therefore affect the effective permissions of named users and group entries.

Applicable ACL entries should be inspected before modifying permissions in such environments.

No extended ACL inspection or modification was documented during INC-004.

---

## 11. Shared-File Post-Resolution Verification

### Step 1 — Repeat the File Modification Operation

The original incident record documents:

```bash
echo "hello world" >> /tmp/shared-team.txt
```

Documented result:

**The write succeeded as junior1.**

The `>>` operator directs standard output to the specified file in append mode.

The shell attempts to open the destination using its applicable security credentials.

Testing from the affected user's context was important because a privileged administrative test could conceal the original authorization problem.

### Step 2 — Verify Resulting File Content

The original incident record documents:

```bash
cat /tmp/shared-team.txt
```

Documented result:

- The newly appended content appeared in the file.

The original source explicitly attributes the successful write operation to `junior1`.

It does not separately identify the account that executed the content inspection command.

The successful append establishes restored modification access for the affected user.

The content inspection confirms that the intended data appeared in the file.

The complete file contents were not retained.

### Permission-State Verification Boundary

The final basic permission mode is derived as:

```text
0660
```

A supplementary command that could independently inspect the resulting metadata is:

```bash
ls -l /tmp/shared-team.txt
```

Another supplementary option is:

```bash
stat -c '%A %a %U %G %n' /tmp/shared-team.txt
```

These commands are provided as additional verification references rather than separately documented post-resolution actions.

### File Permissions vs. Directory Permissions

The affected object was an existing regular file.

| Permission | Regular file | Directory |
|---|---|---|
| Read | Read file contents | List directory entry names |
| Write | Modify file contents | Modify directory entries, subject to search permission and other restrictions |
| Execute | Attempt to execute the file | Search or traverse the directory |

Appending to an existing file generally requires appropriate file write access and search permission through its parent directory path.

Read permission on the file is not ordinarily required for an append operation.

Creating, deleting, or renaming directory entries generally requires write and search permissions on the relevant containing directories.

Additional restrictions, including sticky-bit rules, ACLs, filesystem attributes, and mandatory access controls, may affect these operations.

The documented correction involved the existing file's permission bits.

No parent-directory permission change or setgid configuration was documented.

### Shared-File Verification Summary

| Verification objective | Result |
|---|---|
| Identify affected user | Completed |
| Verify intended group membership | Completed |
| Inspect file ownership | Completed |
| Identify missing group permissions | Completed |
| Restore group read permission | Completed |
| Restore group write permission | Completed |
| Repeat append operation as junior1 | Successful |
| Verify newly appended content | Successful |
| Separately establish content inspection account | Not retained |
| Retain separate final permission output | Not established |

The documented functional test establishes successful shared-file modification by the affected user.

---

## 12. Combined Root Cause Analysis & Before/After Comparison

The investigation identified two separate immediate technical causes.

### Root Cause Analysis

| Issue | Immediate technical cause | Underlying event |
|---|---|---|
| SSH remote access failure | Inactive SSH service and socket, with no identified listener or daemon | Not established |
| Shared-file modification failure | Missing group write permission | Not established |

Missing group read permission was an additional shared-file access restriction that was also corrected.

No evidence established that one fault caused the other.

The successful correction of both immediate faults required separate administrative actions.

### SSH Before & After

| Investigation area | Before resolution | After resolution |
|---|---|---|
| SSH service | Inactive | Recovery documented |
| SSH socket | Inactive | Recovery documented |
| TCP/22 listener | Absent | Inspected during verification |
| SSH daemon | Absent | Inspected during verification |
| SSH configuration | Exact initial validation output not retained | Validation command executed |
| Startup enablement | Exact state not retained | Inspected; exact results not retained |
| Remote SSH login | Unsuccessful | Successful as labadmin |
| Remote login as junior1 | Reported access problem | Separate successful retest not retained |

The original narrative reports transport reachability before remediation, but the precise scope of that test cannot be established from the retained evidence.

### Shared-File Before & After

| Investigation area | Before resolution | After resolution |
|---|---|---|
| Affected user | junior1 | junior1 |
| Group membership | support | No change required |
| File owner | root | No ownership change documented |
| Assigned group | support | No group change documented |
| Owner permissions | rw- | rw- derived |
| Group permissions | --- | rw- derived |
| Other permissions | --- | --- derived |
| Numeric permissions | 0600 | 0660 derived |
| File modification | Unsuccessful | Successful as junior1 |
| New content inspection | Not established before correction | Successful |

The original incident documents successful remote SSH login and successful shared-file modification.

### Relationship to Previous Tickets

INC-001 demonstrated network connectivity fault isolation.

INC-002 demonstrated shared-file permission troubleshooting.

INC-003 demonstrated service activity, startup enablement, and functional verification.

INC-004 combines related troubleshooting skills within one multi-fault incident while preserving separate investigations and verification objectives.

---

## 13. Troubleshooting Decision Tree & Fast Reference

### Troubleshooting Decision Tree

```mermaid
flowchart TD
    A["Two reported symptoms"] --> B["Separate investigations"]
    B --> C["SSH unavailable"]
    B --> D["Shared-file modification unavailable"]

    C --> E["Reproduce remote connection failure"]
    E --> F{"TCP connection established?"}
    F -->|No| G["Inspect network path, filtering, forwarding and destination listener"]
    G --> H["Inspect SSH service, socket, listener and process"]
    F -->|Yes| I["Inspect SSH protocol negotiation and authentication"]
    I --> H
    H --> J{"SSH components unavailable?"}
    J -->|Yes| K["Review logs and restore required components"]
    J -->|No| L["Investigate configuration, forwarding or authentication"]
    K --> M["Verify server-side SSH state"]
    L --> M
    M --> N{"Actual remote login succeeds?"}
    N -->|No| E
    N -->|Yes| O["Record SSH recovery and tested account"]

    D --> P["Reproduce failure as affected user"]
    P --> Q["Inspect identity and group membership"]
    Q --> R["Inspect ownership and permission bits"]
    R --> S{"Required authorized permissions missing?"}
    S -->|Yes| T["Restore minimum required access"]
    S -->|No| U["Investigate other access restrictions"]
    T --> V["Retest as affected user"]
    U --> V
    V --> W{"Modification succeeds?"}
    W -->|No| Q
    W -->|Yes| X["Verify resulting file content"]

    O --> Y["Document separate results"]
    X --> Y
```

The decision tree provides an expanded conceptual representation of the original troubleshooting methodology.

The additional branches are supplementary guidance rather than additional faults confirmed during INC-004.

### SSH Connection Failure Interpretation

| Observation | Investigation direction |
|---|---|
| Connection timeout | Routing, filtering, forwarding, and destination availability |
| Connection refused | Listening socket, active rejection, and forwarding configuration |
| TCP connection established | SSH protocol negotiation and authentication |
| Authentication failure | Credentials, account restrictions, and authentication configuration |
| Successful remote shell | Functional verification for the tested account |

These observations provide diagnostic starting points rather than definitive root-cause conclusions.

A failed TCP connection can result from an unavailable destination listener as well as a network or forwarding problem.

### Fast SSH Troubleshooting Sequence

The original methodology follows this general sequence:

```text
Client test
TCP reachability
Service and socket inspection
Listener and process inspection
Log analysis
Targeted correction
Actual remote login
```

#### Supplementary Initial Inspection

The following commands illustrate a comparable initial SSH investigation:

```bash
systemctl is-active ssh
systemctl is-active ssh.socket
systemctl status ssh
systemctl status ssh.socket
sudo ss -tlnp 'sport = :22'
pgrep -a sshd
sudo journalctl -u ssh -u ssh.socket -b
```

The original incident retains the diagnostic findings, but not this complete exact pre-resolution command sequence.

#### Documented SSH Correction

```bash
sudo systemctl start ssh.socket
sudo systemctl start ssh
```

#### Documented Server-Side Verification

```bash
systemctl is-active ssh
systemctl is-active ssh.socket
sudo ss -tlnp | grep ':22'
sudo sshd -t
pgrep -a sshd
systemctl is-enabled ssh
systemctl is-enabled ssh.socket
```

#### Documented Windows Functional Verification

```powershell
ssh -p 2222 labadmin@127.0.0.1
```

### Fast Shared-File Troubleshooting Sequence

The original methodology follows this general sequence:

```text
Affected-user test
Identity and group inspection
Owner and group inspection
Permission-bit analysis
Minimum required correction
Affected-user verification
```

#### Supplementary Initial Inspection

From the affected user's context:

```bash
id
```

Inspect the affected file from an authorized account:

```bash
ls -l /tmp/shared-team.txt
```

These commands illustrate the original investigation's documented objectives.

The exact initial command transcript was not retained.

#### Documented Permission Correction

From an authorized administrative context:

```bash
sudo chmod g+r /tmp/shared-team.txt
sudo chmod g+w /tmp/shared-team.txt
```

#### Documented Functional Verification

The append operation succeeded as `junior1`:

```bash
echo "hello world" >> /tmp/shared-team.txt
```

The resulting content was inspected using:

```bash
cat /tmp/shared-team.txt
```

The original corrective commands are specific to the documented incident.

Do not apply them to unrelated systems or files without verifying the intended configuration and authorization requirements.

---

## 14. Supplementary Diagnostic Commands

The following commands provide additional investigation options for comparable incidents.

They are supplementary references rather than additional commands confirmed as executed during INC-004.

### Test Host-Side TCP Reachability

From Windows PowerShell:

```powershell
Test-NetConnection 127.0.0.1 -Port 2222
```

This tests TCP connectivity to the host-side forwarding endpoint.

A successful TCP connection does not independently establish successful SSH protocol negotiation, authentication, or a usable remote shell.

Depending on the forwarding implementation, additional verification may be necessary to establish connectivity to the guest application.

The exact original transport test command was not retained during INC-004.

### Inspect Verbose SSH Client Output

```powershell
ssh -v -p 2222 labadmin@127.0.0.1
```

Verbose output can help investigate:

- Connection establishment.
- SSH protocol negotiation.
- Host-key verification.
- Authentication methods.
- Authentication failures.
- Session establishment.

Verbose output may contain operational information that should be reviewed before publication.

### Inspect Detailed SSH Unit State

```bash
systemctl status ssh
systemctl status ssh.socket
```

These commands provide detailed service and socket information.

For selected service properties:

```bash
systemctl show ssh -p ActiveState -p SubState -p UnitFileState -p MainPID -p Result
```

For selected socket properties:

```bash
systemctl show ssh.socket -p ActiveState -p SubState -p UnitFileState -p Listen
```

These properties provide additional diagnostic context but do not independently prove successful remote login.

### Inspect Systemd Socket Units

```bash
systemctl list-sockets --all
```

This can help identify socket units, listening addresses, and associated activation relationships.

### Inspect Unit Configuration

```bash
systemctl cat ssh
systemctl cat ssh.socket
```

These commands display the unit configuration and applicable drop-in files.

They can help investigate differences between service-managed and socket-managed SSH activation.

### Inspect SSH Configuration

```bash
sudo sshd -t
```

For effective SSH daemon configuration:

```bash
sudo sshd -T
```

The effective configuration output can assist with investigating daemon settings.

Connection-specific `Match` conditions may require additional context when evaluating configuration.

When socket activation is configured, the daemon's reported port setting alone may not establish the actual listening socket configuration.

The active socket and listener should also be inspected.

### Inspect Exact TCP Listening Port

```bash
sudo ss -tlnp 'sport = :22'
```

This filters listening TCP sockets by the specified local port.

### Inspect Established TCP Connections

```bash
sudo ss -tnp state established
```

This displays established TCP connections with process information when available.

The presence of an established TCP connection does not independently establish successful SSH authentication.

### Inspect SSH Processes

```bash
pgrep -ax sshd
```

The `-x` option requires an exact process-name match.

The `-a` option displays matching process IDs and full command lines.

### Inspect SSH Journal Entries

```bash
sudo journalctl -u ssh -u ssh.socket -b
```

This inspects journal entries associated with both SSH units during the current boot.

For recent entries:

```bash
sudo journalctl -u ssh -u ssh.socket -b --since "15 minutes ago"
```

Logs can assist with investigating:

- Service activation.
- Service deactivation.
- Configuration failures.
- Authentication activity.
- Socket-related failures.

The absence of a particular log entry does not independently prove that an event did not occur.

Logging configuration, permissions, retention, and available boot history affect the available evidence.

### Verify Active User Credentials

From the affected user's context:

```bash
whoami
id
```

These commands help identify the current user and applicable user and group credentials.

### Inspect Configured Account Membership

```bash
id junior1
getent group support
```

Configured membership and the active group credentials of an existing process may differ following account changes.

The group member list returned by `getent group` should not be treated as a complete representation of every user's primary group or active process credentials.

### Inspect File Metadata

```bash
ls -l /tmp/shared-team.txt
stat /tmp/shared-team.txt
```

For a concise permission and ownership summary:

```bash
stat -c '%A %a %U %G %n' /tmp/shared-team.txt
```

### Inspect Parent Directory Permissions

```bash
ls -ld /tmp
namei -l /tmp/shared-team.txt
```

These commands can help investigate directory traversal restrictions and symbolic links along the path.

Preliminary path inspection does not eliminate race conditions when another user can replace a path component.

### Inspect POSIX ACLs

```bash
getfacl /tmp/shared-team.txt
```

This displays access-control information, including basic permissions and applicable extended ACL entries.

When an extended access ACL exists, the ACL mask limits effective permissions for named user entries, the owning group entry, and named group entries.

The owner and other ACL entries are not restricted by the ACL mask.

The availability of `getfacl` depends on the installed tools.

### Inspect Filesystem Attributes

```bash
lsattr /tmp/shared-team.txt
```

Attributes such as immutable or append-only may affect permitted modifications independently of ordinary permission bits.

Filesystem support for these attributes varies.

### Inspect Filesystem Mount Configuration

```bash
findmnt --target /tmp/shared-team.txt
```

This identifies the filesystem containing the specified path and provides relevant mount information.

A read-only filesystem can prevent ordinary file modifications even when permission bits appear appropriate.

### Preliminary Write-Access Check

From the affected user's context:

```bash
test -w /tmp/shared-team.txt && echo "Writable"
```

This provides a preliminary write-access check.

It does not replace repeating the actual authorized operation because additional restrictions or changes in filesystem conditions may affect the final result.

---

## 15. Confidentiality, Integrity & Availability

### Confidentiality

SSH provides encrypted remote communication when correctly configured and used.

The documented remediation restored the existing SSH service rather than disabling authentication or changing access-control requirements.

Before publishing additional SSH evidence, review it for:

- Passwords and authentication credentials.
- Private keys.
- Sensitive host or account information.
- Unrelated remote connection details.
- Sensitive configuration values.
- Private application information.

The shared-file correction restored read and write access through the intended group.

The other permission class remained unchanged under the documented basic permission transformation.

Group read access must align with the intended confidentiality requirements.

### Integrity

The incident demonstrates the importance of maintaining appropriate file modification privileges.

The corrective actions targeted:

- The affected SSH socket.
- The affected SSH service.
- The required shared-file group permissions.

The shared-file correction did not require changing ownership or granting unrestricted access.

Group write permission permits eligible group members to modify the file, subject to additional access restrictions.

It does not restrict modifications exclusively to appending data.

The change must therefore align with the intended authorization policy.

Successful affected-user modification and subsequent content inspection provided functional verification.

### Availability

Two separate functions were affected:

- Remote SSH access.
- Shared-file modification.

Restoring SSH recovered remote administrative functionality for the tested account.

Restoring the required group permissions recovered the documented shared-file operation for `junior1`.

The incident demonstrates that multiple service and access-control failures can exist simultaneously on an otherwise accessible system.

### Supplementary Remote Administration Safeguards

Before modifying SSH in a comparable environment:

- Confirm the intended service and socket activation model.
- Verify the current listening port and access requirements.
- Preserve an alternative administrative access path.
- Validate configuration before applying configuration changes.
- Consider the effect on existing remote sessions.
- Verify a new remote connection before closing the existing administrative session.
- Retest the original affected account when authorized and possible.

Stopping or restarting remote-access components can interrupt administrative connectivity.

The documented INC-004 correction involved starting inactive components rather than intentionally stopping an operational remote-access service.

### Supplementary Shared-File Safeguards

Before modifying file permissions:

- Verify the intended access-control policy.
- Confirm the file's identity, ownership, and type.
- Record the existing permission bits.
- Inspect applicable ACLs and filesystem restrictions.
- Determine which users will receive the modified access.
- Prepare an appropriate rollback procedure.

The affected file was located under `/tmp`, which is commonly a shared writable directory.

Privileged file operations in such locations require particular attention to symbolic links, file replacement, and race conditions.

GNU `chmod` normally follows a symbolic link supplied directly as a command-line operand and modifies its target.

Preliminary metadata inspection alone cannot eliminate race conditions involving attacker-writable paths.

A sticky bit can restrict certain directory-entry deletion and renaming operations, but it does not make every privileged operation on a shared writable path safe.

An appropriately controlled shared directory is generally preferable for persistent or sensitive team data.

No symbolic-link attack, race condition, or temporary-file vulnerability was established during INC-004.

### Supplementary Rollback Considerations

The documented basic permission transformation was:

```text
0600 → 0640 → 0660
```

Conceptually, reversing that transformation would remove the added group read and write permissions.

For a verified regular file at an appropriately controlled path, an illustrative symbolic permission reversal is:

```bash
sudo chmod g-rw /path/to/verified-shared-file
```

The path is a placeholder rather than an instruction to modify the original file under `/tmp`.

Do not execute privileged permission changes against an untrusted or replaceable path.

The safer general approach is to preserve the original access-control state and restore it through an appropriately controlled administrative procedure.

If extended ACLs exist, restoring the original access-control state may require additional ACL-specific restoration.

Stopping the restored SSH units would not be an appropriate routine rollback without evaluating remote-access requirements and alternative administrative access.

No rollback operation was documented during INC-004.

---

## 16. Technical Skills, Professional Relevance & Certification Connections

### Technical Skills Demonstrated

| Technical area | Demonstrated skill |
|---|---|
| Multi-fault troubleshooting | Separating simultaneous symptoms into independent investigations |
| Network troubleshooting | Distinguishing transport reachability from SSH availability |
| Remote administration | Restoring and testing SSH access |
| Service management | Inspecting and starting systemd services |
| Socket management | Investigating SSH socket activity |
| Listener analysis | Inspecting TCP listening sockets |
| Process management | Investigating SSH daemon availability |
| Configuration validation | Testing SSH daemon configuration |
| Log analysis | Interpreting clean service termination |
| Startup configuration | Inspecting systemd unit enablement |
| Linux identity management | Investigating user and group membership |
| Filesystem administration | Inspecting ownership and permission bits |
| Access control | Restoring required group read and write permissions |
| Least privilege | Avoiding unnecessary ownership and permission changes |
| Functional verification | Testing actual remote login and affected-user file modification |
| Incident documentation | Recording separate causes, corrections, results, and limitations |

### Professional Relevance

This ticket demonstrates practical troubleshooting skills relevant to:

- Network Operations Center technicians and analysts.
- Technical support engineers.
- Linux support engineers.
- Application support analysts.
- Infrastructure support technicians.
- Entry-level system administrators.

Multi-fault incidents are particularly important because a single support ticket can contain several symptoms that originate from different technical layers.

The investigation demonstrates how to maintain separate diagnostic paths, avoid premature assumptions, and verify each affected function independently.

### CompTIA A+

The investigation applied structured troubleshooting principles:

- Identify the reported problems.
- Separate symptoms.
- Reproduce the failures.
- Gather relevant diagnostic evidence.
- Determine the immediate technical causes.
- Implement targeted corrections.
- Verify the affected functionality.
- Document the results.

### CompTIA Network+

The SSH investigation reinforced the distinction between network transport and application-layer availability.

Relevant concepts include:

- TCP connectivity.
- Listening ports.
- Client-server communication.
- VirtualBox NAT port forwarding.
- Application-layer service availability.
- Remote connectivity verification.

The documented remote login demonstrated successful operation through the configured host-to-guest forwarding path.

### CompTIA Security+

The shared-file investigation reinforced:

- Discretionary access control.
- User and group authorization.
- Least privilege.
- File permission analysis.
- Configuration integrity.
- Secure remote administration.
- Confidentiality, integrity, and availability.

The incident involved service availability and access-control configuration problems rather than a confirmed cybersecurity attack.

### Linux Administration

The investigation combined several Linux administrative skills:

```bash
systemctl
ss
sshd
pgrep
chmod
echo
cat
```

Additional relevant concepts include:

- Systemd service and socket management.
- SSH configuration validation.
- Service-specific log analysis.
- User and group permissions.
- Shell output redirection.
- Functional verification from the appropriate user context.

---

## 17. Interview-Quality Response

I independently investigated a multi-fault incident on an Ubuntu Server virtual machine involving failed remote SSH access and a shared-file permission problem.

Because both symptoms were reported together, I avoided assuming they shared a common root cause.

I investigated the SSH issue first by reproducing the remote failure from Windows, evaluating transport reachability, and inspecting the server-side SSH components.

I found that the SSH service and socket were inactive, with no identified SSH daemon or TCP port 22 listener. The service logs showed clean termination and deactivation, supporting an administrative shutdown rather than a confirmed crash.

I restored the SSH socket and service, then performed service, socket, listener, configuration, process, and startup-state verification.

I successfully established a remote SSH session from Windows using the labadmin account through the configured VirtualBox forwarding port.

I investigated the shared-file issue separately.

The affected user, junior1, already belonged to the support group, but the shared file was owned by root:support with permissions of 0600.

The group permission class lacked write permission, which explained the failed modification. Group read permission was also missing.

I restored the intended group read and write access using chmod g+r and chmod g+w without changing ownership or granting unrestricted access.

I then repeated the append operation as junior1 and confirmed that the new content appeared in the file.

Both immediate technical faults were corrected through separate, targeted remediation and functional verification.

The successful SSH test used labadmin, while the successful shared-file modification used junior1. In a production environment, I would also retest SSH access using the original affected account whenever authorized and possible.

The main lesson was that multiple symptoms within one ticket do not automatically indicate a shared root cause. Each affected function must be investigated and verified independently.

---

## 18. Documentation & Evidence

### Primary Incident Reference

Original document title:

**Lab 1 — Troubleshooting Scenarios & Incident Reports**

Original source filename:

```text
(DailyReview)Lab-1 Troubleshooting-Scenarios-Portfolio-REVISED.docx
```

Original incident:

**Ticket #004 — Multi-Fault SSH + Shared File Incident**

Completion date:

**September 1, 2026**

### Documented SSH Evidence

The original incident record retains:

- The reported remote SSH failure.
- The independent troubleshooting methodology.
- Reproduction of the remote failure from Windows.
- Reported transport reachability.
- Inactive SSH service and socket.
- Absence of an identified sshd process.
- Absence of a TCP/22 listener.
- Clean termination and deactivation findings.
- The exact SSH socket-start command.
- The exact SSH service-start command.
- Service activity verification.
- Socket activity verification.
- TCP listener inspection.
- SSH configuration validation.
- SSH process inspection.
- Startup enablement inspection.
- The exact Windows SSH login command.
- Successful remote login as labadmin.

### Documented Shared-File Evidence

The original incident record retains:

- The affected user and shared-file path.
- Confirmed support group membership.
- Original root:support ownership.
- Original symbolic permissions of -rw-------.
- Identification of missing group read and write permissions.
- The exact group read permission correction.
- The exact group write permission correction.
- The original append verification command.
- The original content inspection command.
- Successful file modification as junior1.
- Confirmation that the newly appended content appeared.

### Additional Original Documentation

The original source also retains:

- A multi-fault troubleshooting decision tree.
- A fast troubleshooting sequence.
- An interview-quality explanation.
- Certification connections.
- The principal troubleshooting lesson.

### Evidence Attribution

The incident-specific corrective commands, verification commands, and documented findings are derived from the original independent troubleshooting ticket.

The numeric initial permission mode of 0600 is derived from the documented symbolic permission string.

The intermediate and final permission modes of 0640 and 0660 are derived from the documented initial mode and corrective commands.

The original document records summarized findings rather than complete terminal transcripts for every diagnostic operation.

Conceptual diagrams, expanded command explanations, supplementary diagnostic commands, security safeguards, and rollback considerations provide additional technical context.

They are not presented as separately retained original terminal output or additional actions performed during the incident.

---

## 19. Final Incident Assessment

### Incident Scope & Limitations

The original incident establishes successful independent investigation and correction of two separate Linux faults.

The retained evidence does not establish:

#### SSH Evidence Limitations

- The exact initial Windows SSH error.
- The exact initial TCP reachability command, destination, timing, and output.
- Complete initial SSH service, socket, listener, and process outputs.
- Complete original journal output.
- The underlying event responsible for stopping SSH.
- Exact post-resolution SSH enablement results.
- A separate SSH startup enablement correction.
- Successful SSH startup verification after reboot.
- A separate successful remote SSH login as junior1.

#### Shared-File Evidence Limitations

- The exact initial shared-file write command and error output.
- Complete numerical UID and GID information.
- The exact administrative account-switching sequence.
- Separate intermediate and final file permission outputs.
- A separate functional test between the two permission corrections.
- The underlying event responsible for the missing group permissions.
- The precise account that executed the content inspection command.
- Complete shared-file contents.
- Extended ACL inspection or modification.
- Functional testing by every member of the support group.

#### General Scope Limitations

- Production infrastructure administration.
- A confirmed cybersecurity incident.
- A documented relationship between the two immediate faults.

These limitations preserve the distinction between demonstrated troubleshooting results and supplementary technical knowledge.

### Key Lesson

Multiple symptoms within one support ticket do not automatically share a common root cause.

Each symptom should be investigated independently until evidence establishes a relationship.

For SSH troubleshooting, transport reachability, service activity, socket activity, listener availability, process state, configuration validity, startup enablement, and successful authentication represent different verification objectives.

For Linux permission troubleshooting, group membership alone does not guarantee access.

The applicable permission class must also provide the permissions required by the intended operation.

Read and write permissions authorize different operations and should be evaluated independently.

Each affected function should be verified from the appropriate execution context.

### Final Incident Status

**Status: Resolved within tested scope — SSH access restored as labadmin and shared-file modification restored as junior1.**

| Resolution objective | Result |
|---|---|
| Separate the two reported problems | Completed |
| Investigate SSH transport and application availability | Completed |
| Identify inactive SSH components | Completed |
| Restore SSH socket | Completed |
| Restore SSH service | Completed |
| Perform server-side SSH verification | Completed |
| Inspect SSH startup enablement | Completed |
| Verify actual remote login as labadmin | Successful |
| Verify remote login as junior1 | Not separately established |
| Investigate shared-file access | Completed |
| Verify affected user's group membership | Completed |
| Identify missing group write permission | Completed |
| Identify additional missing group read permission | Completed |
| Restore group read permission | Completed |
| Restore group write permission | Completed |
| Verify file modification as junior1 | Successful |
| Verify newly appended content | Successful |
| Identify underlying events responsible for both faults | Not established |
| Correct both immediate technical faults | Completed |

Both immediate technical faults were corrected, and the documented functional tests succeeded.

A separate successful SSH login as junior1 would be required to establish complete recovery of that user's reported remote-access problem.

This independently completed troubleshooting ticket demonstrates multi-fault investigation, layered diagnostic reasoning, targeted Linux service and permission remediation, and separate functional verification.

---

## Related Documentation

- [Project Overview](../../README.md)
- [SSH Configuration & Troubleshooting](../../03-remote-administration/ssh-configuration-and-troubleshooting.md)
- [Process & Service Management](../../02-system-administration/process-and-service-management.md)
- [Users, Groups & Permissions](../../02-system-administration/users-groups-and-permissions.md)
- [Logging & Log Analysis](../../02-system-administration/logging-and-log-analysis.md)
- [Network Configuration](../../01-server-deployment/network-configuration.md)
- [Troubleshooting Portfolio](../README.md)
- [Guided Practice Scenarios](../guided-practice/README.md)
- [INC-001 — External Network Connectivity Failure](INC-001-external-connectivity-failure.md)
- [INC-002 — Shared File Permission Failure](INC-002-shared-file-permission-failure.md)
- [INC-003 — Scheduled Task Failure](INC-003-scheduled-task-failure.md)
- [Linux Command Reference](../../documentation/command-reference.md)
- [Linux Troubleshooting Methodology](../../documentation/troubleshooting-methodology.md)
