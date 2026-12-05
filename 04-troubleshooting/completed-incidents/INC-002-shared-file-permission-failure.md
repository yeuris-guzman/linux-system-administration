# INC-002 — Shared File Permission Failure

## Incident Overview

| Incident Attribute | Details |
|---|---|
| Incident ID | INC-002 |
| Incident category | File access and authorization |
| Affected system | Ubuntu-Server01 |
| Affected user | `junior1` |
| Affected resource | `/tmp/shared-team.txt` |
| Associated group | `support` |
| Recorded completion date | August 31, 2026 |
| Incident classification | Independent Homelab Troubleshooting |
| Completion method | Independently completed |
| Immediate technical cause | Missing group write permission |
| Resolution | Targeted group permission modification |
| Final status | Resolved |

## Reported Issue

The user `junior1` could access Ubuntu-Server01 but could not append content to the team's shared file located at:

```text
/tmp/shared-team.txt
```

The objective was to independently reproduce the reported failure, investigate the affected user's identity and group memberships, inspect the file's ownership and permissions, restore the required access, and verify successful modification as the affected user.

This incident represents an independently completed infrastructure support ticket within a controlled Linux homelab environment.

The reported incident was simulated, while the investigation, diagnosis, corrective action, and functional verification were performed independently on the lab system.

It is distinct from the guided practice exercises and is not presented as an actual customer or production incident.

## Lab Environment

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 Pro |
| Guest operating system | Ubuntu Server 24.04 LTS |
| Virtualization platform | Oracle VirtualBox |
| Virtual machine | Ubuntu-Server01 |
| Guest hostname | `ubuntu-server01` |
| Affected user | `junior1` |
| Shared access group | `support` |
| Affected file | `/tmp/shared-team.txt` |
| File owner | `root` |
| File group | `support` |
| Initial file permissions | `0640` |
| Required operation | Append content to the existing file |

The numeric permission modes are derived from the symbolic permissions described in the incident record.

The `support` group and `/tmp/shared-team.txt` resource belong to this specific independently completed troubleshooting ticket.

They are distinct from the `linuxsupport` group and `/srv/linuxsupport` shared directory used in the separate guided user and group administration exercise.

## Technologies & Tools

| Technology or Tool | Application |
|---|---|
| Ubuntu Server | Affected Linux system |
| Linux discretionary access control | File access evaluation |
| Linux users and groups | Identity and authorization |
| `su` | Switch to the affected user |
| `id` | Inspect user and group identity |
| `ls -l` | Inspect file ownership and permissions |
| `chmod` | Modify file permission bits |
| `sudo` | Perform authorized administrative changes |
| `echo` | Generate test content |
| Shell output redirection | Attempt file modification |
| `cat` | Inspect file content |

## Observed Symptoms

The reported incident conditions included:

- Ubuntu-Server01 remained accessible.
- The affected user could access the Linux environment.
- The shared file existed.
- The affected user could not append content to the file.
- The attempted write returned `Permission denied`.
- The affected user belonged to the file's associated group.
- The file's group permission class lacked write permission.

These findings indicated that the failure concerned access to a specific filesystem resource rather than a complete server availability or network connectivity failure.

## Troubleshooting Methodology

The investigation was conducted independently using a structured access-control troubleshooting methodology.

The diagnostic sequence consisted of:

1. Reproduce the failure as the affected user.
2. Identify the reported error.
3. Inspect the user's identity and active group memberships.
4. Inspect the affected file's ownership and permissions.
5. Determine the applicable permission class.
6. Identify the missing permission.
7. Apply the minimum required authorized correction.
8. Repeat the original operation as the affected user.
9. Verify the resulting file content.

The objective was to restore the required access without unnecessarily changing ownership, group membership, or permissions for unrelated users.

The diagnostic decisions, corrective action, and verification procedures were independently completed within the documented homelab environment.

## Investigation & Evidence

### Step 1 — Switch to the Affected User

The affected user's environment was accessed using:

```bash
su - junior1
```

The `su` command switches to another user account when the applicable authentication and authorization requirements are satisfied.

The hyphen requests a login-style shell environment for the target user.

Authentication requirements depend on the invoking account, target account, and system security configuration.

Testing from the affected user's context was important because an administrative account might possess permissions or privileges unavailable to that user.

A successful operation performed as root would not establish that `junior1` had the required access.

### Step 2 — Reproduce the File Modification Failure

The affected user attempted to append content to the shared file:

```bash
echo "hello world" >> /tmp/shared-team.txt
```

The reported error was:

```text
Permission denied
```

This represents the relevant error described in the written incident record rather than a complete terminal transcript.

#### Command Interpretation

| Component | Purpose |
|---|---|
| `echo "hello world"` | Generate test text |
| `>>` | Redirect standard output in append mode |
| `/tmp/shared-team.txt` | Specify the destination file |

The append operation required the shell to open the destination file for writing.

Because the destination was an existing file, the operation normally required write access to that file and sufficient directory traversal permissions along its path.

If the destination did not exist, append redirection could create it when the applicable directory permissions and other security requirements allowed file creation.

The shell normally establishes output redirection before executing the associated command.

If opening the destination fails, the command may not execute.

The permission-denied error established that the requested operation could not be completed in the affected user's context.

However, the error alone did not establish which access-control condition caused the failure.

### Step 3 — Inspect User Identity and Group Membership

The affected user's identity was inspected using:

```bash
id
```

The reported result established that `junior1` belonged to the `support` group.

The complete original UID, GID, and supplementary group output is not reproduced.

#### Identity Interpretation

Linux represents users and groups internally through numeric identifiers.

| Identifier | Purpose |
|---|---|
| UID | Identifies a user |
| GID | Identifies a group |
| Supplementary GIDs | Identify additional groups associated with a process |

Linux filesystem access checks normally use the process's filesystem UID, filesystem GID, and supplementary group credentials.

The filesystem UID and GID generally correspond to the effective UID and GID during ordinary user operations.

Running `id` without an account argument provides relevant information about the current execution context.

An account's configured group membership does not necessarily establish the active supplementary groups of an already-running session.

Under traditional permission-bit evaluation, group-based access does not require the user's UID to match the file's GID.

Instead, the applicable group credentials must match the file's group identifier when the process is not evaluated under the owner class.

The affected user's reported group membership was consistent with the intended shared-file access model.

The investigation therefore continued toward file ownership and permission inspection rather than unnecessarily modifying group membership.

### Step 4 — Inspect File Ownership and Permissions

The affected file was inspected using:

```bash
ls -l /tmp/shared-team.txt
```

The relevant ownership and permission information was described as:

```text
-rw-r----- root support /tmp/shared-team.txt
```

This is an abbreviated representation of the reported file information rather than complete verbatim `ls -l` output.

#### File Ownership

| Attribute | Reported Value |
|---|---|
| File type | Regular file |
| Owner | `root` |
| Group | `support` |
| Symbolic permissions | `-rw-r-----` |
| Derived numeric mode | `0640` |

The file was owned by `root` and associated with the `support` group.

Because `junior1` was not the file owner but belonged to the associated group, the group permission class was relevant to the reported access failure.

### Step 5 — Interpret the Applicable Permission Class

The initial symbolic permissions were:

```text
-rw-r-----
```

The permission structure can be separated into the file type and three traditional permission classes:

```text
- | rw- | r-- | ---
    Owner Group Other
```

| Permission Class | Symbolic Permissions | Numeric Value | Access |
|---|---|---:|---|
| Owner | `rw-` | 6 | Read and write |
| Group | `r--` | 4 | Read only |
| Other | `---` | 0 | No ordinary permission-bit access |

Under traditional Linux discretionary access-control evaluation:

- The owner class applies when the process's filesystem UID matches the file owner.
- Otherwise, the group class applies when the file's GID matches an applicable process group credential.
- Otherwise, the other class applies.

These traditional permission classes are not cumulative.

The system does not automatically fall back to another permission class simply because the applicable class lacks the requested permission.

For the reported incident, the applicable group permission class provided read access but did not provide write access.

This was insufficient for the requested append operation.

#### Permission Evaluation Diagram

```mermaid
flowchart TD
    A["Process Requests File Access"]
    B{"Filesystem UID Matches File Owner?"}
    C["Evaluate Owner Permission Bits"]
    D{"Applicable Group Credentials Match File GID?"}
    E["Evaluate Group Permission Bits"]
    F["Evaluate Other Permission Bits"]
    G{"Requested Permission Present?"}
    H["Traditional Permission Check Passes"]
    I["Traditional Permission Check Fails"]

    A --> B
    B -->|Yes| C
    B -->|No| D
    D -->|Yes| E
    D -->|No| F
    C --> G
    E --> G
    F --> G
    G -->|Yes| H
    G -->|No| I
```

The diagram represents simplified traditional permission-bit evaluation.

It does not represent the complete Linux access-control decision process.

Extended POSIX ACLs, process capabilities, mandatory access controls, filesystem attributes, mount restrictions, and other security mechanisms may affect actual access decisions.

In this incident, the reported group permission class was `r--`, which did not include the write permission required by the attempted operation.

## Investigation Summary & Root Cause

| Diagnostic Area | Reported Finding | Interpretation |
|---|---|---|
| Affected user | `junior1` | Intended user context investigated |
| Attempted operation | Append content | File write access required |
| Reported error | `Permission denied` | Requested operation blocked |
| Group membership | Member of `support` | Expected group relationship present |
| File owner | `root` | Affected user was not the owner |
| File group | `support` | Matches affected user's group membership |
| Owner permissions | `rw-` | Owner read and write bits present |
| Group permissions | `r--` | Group write bit missing |
| Other permissions | `---` | No ordinary permission-bit access |
| Identified fault | Missing group write permission | Targeted correction required |

### Immediate Technical Cause

The file `/tmp/shared-team.txt` was owned by `root:support`.

The affected user, `junior1`, already belonged to the `support` group.

However, the file's group permission class lacked the write permission required by the attempted append operation.

The reported identity, ownership, permission, and functional test results supported missing group write permission as the immediate technical cause.

The failure was not attributed to missing group membership or incorrect file group ownership.

### Underlying Cause

The underlying reason the file was originally configured without group write permission was not established.

The immediate permission fault can be identified without attributing it to an unsupported administrative mistake, application behavior, or configuration change.

## Resolution

The missing group write permission was restored using:

```bash
sudo chmod g+w /tmp/shared-team.txt
```

This was the independently selected corrective action described in the incident record.

The command requires an execution context authorized to modify the affected file's permission bits.

The exact account-switching sequence used to return to an authorized administrative context before performing the correction is not established in this Markdown.

No assumption is made that `junior1` possessed sudo privileges.

### Command Breakdown

| Component | Purpose |
|---|---|
| `sudo` | Execute with authorized elevated privileges |
| `chmod` | Modify file permission bits |
| `g` | Select the group permission class |
| `+` | Add the specified permission |
| `w` | Specify write permission |
| `/tmp/shared-team.txt` | Identify the affected file |

### Permission Transformation

Before the correction:

```text
-rw-r-----
```

After the correction:

```text
-rw-rw----
```

The corresponding numeric permission modes were:

```text
0640 → 0660
```

| Permission Class | Before | After | Change |
|---|---|---|---|
| Owner | `rw-` | `rw-` | Unchanged |
| Group | `r--` | `rw-` | Write bit added |
| Other | `---` | `---` | Unchanged |

The reported file ownership remained:

```text
root:support
```

The symbolic permission modification targeted the group write bit without replacing the ordinary owner and other permission bits shown in the incident record.

When an extended POSIX ACL is present, changes to group-class permission bits may modify the ACL mask and affect the effective permissions of additional ACL entries.

No extended ACL inspection or modification is established as part of this incident.

### Corrective Action Rationale

The independent investigation established that the affected user already belonged to the intended group and that the file was already associated with that group.

The missing permission was group write access.

Adding the group write bit directly addressed the identified fault.

The correction did not require:

- Changing the file owner.
- Changing the file's associated group.
- Creating another user account.
- Adding the user to an unrelated group.
- Granting permissions to all users.
- Modifying unrelated filesystem resources.

The corrective action restored the requested operation through the existing group-based authorization model.

### Least-Privilege Consideration

A broad permission modification such as `chmod 777` would grant read, write, and execute permission bits to all three traditional permission classes.

That would exceed the requirements of the reported incident.

The targeted `g+w` modification added the missing permission without introducing unnecessary ordinary permission bits.

However, group write permission is not restricted exclusively to `junior1`.

It can affect other eligible group members and, when extended ACLs are present, additional effective permissions through the ACL mask.

The appropriateness of the correction therefore depends on the authorized shared-access requirements.

## Post-Resolution Verification

### Step 1 — Verify the Updated File Permissions

The affected file was inspected again:

```bash
ls -l /tmp/shared-team.txt
```

The reported updated permission configuration was:

```text
-rw-rw---- root support /tmp/shared-team.txt
```

This is an abbreviated representation of the relevant reported file information rather than complete terminal output.

The result indicated that:

- The file owner remained `root`.
- The associated group remained `support`.
- The group permission class now included write permission.
- The ordinary owner and other permission bits remained unchanged.

The resulting numeric permission mode was `0660`.

### Step 2 — Repeat the Original Operation

The original append operation was repeated as `junior1`:

```bash
echo "hello world" >> /tmp/shared-team.txt
```

The operation was reported as successful following the permission correction.

Repeating the original operation in the affected user's context was essential.

A successful administrative write would not have verified restoration of the affected user's required access.

### Step 3 — Verify the Resulting File Content

The file contents were inspected using:

```bash
cat /tmp/shared-team.txt
```

The relevant test content was:

```text
hello world
```

The incident record describes successful modification and subsequent content verification.

The complete original file contents, pre-change content, and exact file size measurements are not reproduced.

Finding matching text alone would not independently prove that a new append occurred if identical content was already present.

The reported successful append and subsequent content inspection together support the documented functional recovery.

### Before & After Comparison

| Verification Area | Before Resolution | After Resolution |
|---|---|---|
| File owner | `root` | `root` |
| File group | `support` | `support` |
| Owner permissions | `rw-` | `rw-` |
| Group permissions | `r--` | `rw-` |
| Other permissions | `---` | `---` |
| Numeric permission mode | `0640` | `0660` |
| Affected user's append operation | Permission denied | Reported successful |
| File content verification | Failed append | Reported successful |
| Incident status | Unresolved | Resolved |

### Verification Boundaries

The reported verification established recovery of the affected user's requested append operation.

It did not independently establish:

- Access behavior for every other group member.
- Access behavior for unrelated user accounts.
- Comprehensive POSIX ACL configuration.
- Comprehensive mandatory access-control configuration.
- Permission behavior for newly created files.
- The ability to rename or delete the affected file.
- The ability to create additional files in the parent directory.
- Long-term retention of the file under `/tmp`.

These conditions require separate verification when relevant to the intended access-control requirements.

### Supplementary Verification Considerations

For stronger verification of a file append operation, an administrator could record the relevant pre-change file state, use an identifiable test marker, inspect the operation's exit status, and confirm the expected new content.

The following commands can support that process:

```bash
stat /tmp/shared-team.txt
tail -n 5 /tmp/shared-team.txt
```

The first command displays file metadata, while the second displays up to the final five lines of the file.

These are supplementary verification techniques rather than additional procedures claimed as completed during INC-002.

## File Permissions vs. Directory Permissions

The affected resource was an existing regular file.

The requested operation involved appending content to that file rather than creating a new file in its parent directory.

Regular-file permissions and directory permissions control different operations.

| Permission | Regular File | Directory |
|---|---|---|
| Read (`r`) | Read file contents | List directory entry names |
| Write (`w`) | Modify file contents | Modify directory entries, subject to additional requirements |
| Execute (`x`) | Permit execution when other requirements are satisfied | Traverse or search the directory |

Appending to an existing file normally requires write permission on the file and sufficient traversal access along its path.

Creating a new file normally requires write and execute permissions on the parent directory, together with sufficient traversal access along the path.

Deleting or renaming a file depends primarily on the relevant parent-directory permissions and additional restrictions rather than simply on the file's own write permission.

The documented incident concerned modification of an existing file.

No parent-directory permission change was required by the reported correction.

## Shared File vs. Shared Directory Administration

This independently completed ticket is distinct from the separate guided shared-directory administration exercise.

| Attribute | INC-002 | Guided Shared-Directory Exercise |
|---|---|---|
| Completion method | Independent troubleshooting | Guided practice |
| Resource | `/tmp/shared-team.txt` | `/srv/linuxsupport` |
| Resource type | Regular file | Directory |
| Associated group | `support` | `linuxsupport` |
| Requested operation | Append to existing file | Create files |
| Primary fault | Missing group write permission | Ownership and directory permission issues |
| Corrective approach | File permission modification | Group ownership and directory permission corrections |
| Setgid configuration | Not part of this ticket | Demonstrated separately |

Setgid on a directory can influence the group ownership of newly created objects.

It does not independently grant group write permission to an existing file.

The setgid directory configuration demonstrated elsewhere in Homelab 1 is not presented as a completed activity within INC-002.

The guided exercise developed foundational user, group, ownership, and shared-directory administration skills.

INC-002 demonstrates the independent application of Linux access-control troubleshooting techniques to a separate reported incident.

Additional user, group, ownership, and shared-directory concepts are documented in the Users, Groups & Permissions technical file.

## Temporary Directory Considerations

The affected file was located under `/tmp`.

This location was used for the controlled troubleshooting ticket rather than a permanent organizational shared-storage implementation.

Depending on system configuration, files under `/tmp` may be removed during:

- System reboot.
- Scheduled temporary-file cleanup.
- Administrative maintenance.
- Other configured cleanup operations.

The `/tmp` directory commonly permits file creation by multiple users and uses the sticky bit to restrict deletion and renaming of entries.

In a sticky-bit directory, removal or renaming is generally restricted to the file owner, directory owner, or an appropriately privileged process, subject to other applicable permissions and restrictions.

The sticky bit does not independently prevent modification of an existing file when its applicable access permissions allow writing.

The exact permission configuration of the lab's `/tmp` directory is not established in this incident report.

### Temporary-File Security

Predictable filenames in shared temporary directories can introduce risks involving:

- Unexpected pre-existing files.
- Symbolic links.
- Unauthorized resource substitution.
- Race conditions between inspection and modification.
- Unintended privileged changes to another resource.

Before performing privileged operations on temporary resources, administrators should verify the intended target, ownership, file type, and relevant path components.

Inspection alone does not eliminate race conditions in a directory that other users can modify.

An appropriately controlled directory or securely created temporary resource is preferable when performing sensitive administrative operations.

A persistent shared resource would normally require an appropriately managed location, ownership configuration, access-control policy, and retention strategy.

These considerations represent supplementary operational guidance.

No temporary-file vulnerability, symbolic-link attack, race condition, or temporary-directory configuration change is claimed as part of this incident.

## Troubleshooting Decision Tree

The following workflow provides supplementary troubleshooting methodology derived from the independently completed incident.

```mermaid
flowchart TD
    A["User Cannot Modify Shared File"]
    B["Reproduce Operation as Affected User"]
    C{"Permission Error Reproduced?"}
    D["Investigate User Context and Reported Conditions"]
    E["Inspect Active Identity and Group Credentials"]
    F["Inspect File Ownership, Permissions and Path"]
    G{"Expected Ownership and Group Relationship Present?"}
    H["Investigate Ownership, Membership and Access Requirements"]
    I{"Applicable Traditional Write Permission Present?"}
    J["Investigate Missing Write Permission"]
    K["Investigate ACLs, Path Access and Other Restrictions"]
    L{"Fault and Authorized Correction Established?"}
    M["Collect Additional Evidence or Escalate"]
    N["Apply Targeted Authorized Correction"]
    O["Verify Resulting Configuration"]
    P["Repeat Original Operation as Affected User"]
    Q{"Operation Successful?"}
    R["Verify Expected Content and Document Resolution"]

    A --> B
    B --> C
    C -->|No| D
    D --> B
    C -->|Yes| E
    E --> F
    F --> G
    G -->|No| H
    H --> L
    G -->|Yes| I
    I -->|No| J
    J --> L
    I -->|Yes| K
    K --> L
    L -->|No| M
    M --> F
    L -->|Yes| N
    N --> O
    O --> P
    P --> Q
    Q -->|No| E
    Q -->|Yes| R
```

The independently completed incident followed the path involving correct group membership, correct group ownership, and missing group write permission.

Other branches represent supplementary diagnostic possibilities rather than additional failures reproduced during this ticket.

An investigation should not proceed directly to a permission modification unless the relevant fault and authorized access requirements have been established.

## Supplementary Diagnostic Commands

The following commands extend the access-control troubleshooting techniques demonstrated during the incident.

They are provided as operational reference and are not presented as additional executed procedures during INC-002.

### Inspect Current User Identity

```bash
whoami
id
```

`whoami` displays the effective username.

`id` displays user and group identity information relevant to the current execution context.

These commands can help establish whether troubleshooting is being performed under the intended account.

### Inspect Configured Account Identity

```bash
id junior1
getent group support
```

`id junior1` displays identity and group information obtained for the specified account.

`getent group support` queries the configured group database through the system's name-service configuration.

The listed group members do not necessarily include every account that uses the group as its primary group.

Configured account membership should not be confused with the active credentials of an already-running user session.

### Inspect Detailed File Metadata

```bash
stat /tmp/shared-team.txt
```

Displays file metadata, including available ownership, permission, size, and timestamp information.

A concise ownership and permission representation can be requested using:

```bash
stat -c '%A %a %U:%G %n' /tmp/shared-team.txt
```

This displays symbolic permissions, numeric permissions, owner, group, and filename.

### Inspect Parent Directory and Path Permissions

```bash
ls -ld /tmp
namei -l /tmp/shared-team.txt
```

`ls -ld` displays metadata for the directory itself.

`namei -l` displays information about the components of the specified path, including ownership, permissions, and symbolic-link information where applicable.

These commands can assist with identifying traversal restrictions or unexpected path components.

### Inspect POSIX Access Control Lists

When the applicable utility is installed:

```bash
getfacl /tmp/shared-team.txt
```

Displays POSIX ACL information associated with the file.

Relevant findings may include:

- Named user entries.
- Named group entries.
- Owning-group permissions.
- ACL mask restrictions.
- Effective permissions.

When an extended ACL is present, the ACL mask can limit the effective permissions of named users, named groups, and the owning-group entry.

Changes to group-class permission bits through `chmod` may modify that mask.

Consequently, the traditional permission bits alone may not fully describe the effective access granted to individual users or groups.

### Inspect Filesystem Attributes

When supported by the filesystem:

```bash
lsattr /tmp/shared-team.txt
```

Displays supported filesystem attributes associated with the file.

An immutable attribute can prevent file modification despite apparently sufficient traditional permission bits.

An append-only attribute can restrict the permitted types of file modification.

No filesystem attribute modification is established as part of INC-002.

### Inspect Filesystem Mount Configuration

```bash
findmnt --target /tmp/shared-team.txt
```

Identifies the mounted filesystem associated with the specified path.

This can assist with investigating mount-related restrictions, including read-only filesystem configurations.

Apparently sufficient file permission bits do not override every filesystem or mount restriction.

### Perform a Preliminary Write-Access Check

From the affected user's context:

```bash
test -w /tmp/shared-team.txt
echo $?
```

The first command evaluates whether the file is considered writable under the applicable execution context.

The second command displays the exit status of the preceding test.

An exit status of zero indicates that the test evaluated successfully.

This does not actually append content to the file or guarantee that a subsequent write will succeed under every condition.

Repeating the original authorized operation remains the stronger functional verification method.

## Confidentiality, Integrity & Availability

### Confidentiality

Linux file permissions influence which users can access stored information.

The initial ordinary permission bits provided read access to the owner and applicable group class while granting no permissions to the other class.

The reported correction added the group write bit without changing the ordinary owner and other permission bits.

The ordinary group read bit also remained present.

However, this does not establish that all effective read permissions remained unchanged in an environment using extended ACLs or other access-control mechanisms.

Diagnostic information should be reviewed before external publication.

Potentially sensitive information includes:

- User account identifiers.
- Group membership information.
- Internal file paths.
- Ownership and permission configurations.
- ACL entries.
- Shared file contents.
- Authentication-related information.

Commands that display file contents should only be used when authorized and appropriate for the sensitivity of the resource.

The username, group name, file path, and test content included in this report represent the controlled homelab environment.

No passwords, private keys, authentication tokens, or sensitive production file contents are included in this Markdown.

### Integrity

The primary security consideration was controlled modification of a shared resource.

The original permission configuration prevented the intended group-based write operation.

The independently selected correction restored the required write permission without adding ordinary permissions to the other class.

Relevant operational practices include:

- Confirm the intended access requirements.
- Reproduce the issue from the affected user's context.
- Verify active user and group credentials.
- Inspect the existing ownership and permission configuration.
- Review ACLs and effective permissions when applicable.
- Verify the intended target before privileged changes.
- Preserve relevant pre-change metadata.
- Apply the minimum authorized correction.
- Verify the resulting configuration.
- Repeat the original affected operation.

Group write permission is not equivalent to append-only access.

Depending on the applicable filesystem and security configuration, write access may also permit eligible users to overwrite or truncate existing content.

The intended group membership and modification requirements should therefore be evaluated before granting shared write access.

Predictable paths in shared temporary directories should receive additional scrutiny before privileged operations.

These practices represent supplementary security guidance rather than evidence of additional implemented controls.

### Availability

The permission failure prevented the affected user from performing the required file modification.

The targeted correction restored access to the requested operation.

Unnecessary permission changes can also create availability problems by removing access required by other authorized users or services.

Appropriate operational precautions include:

- Avoid unnecessary ownership changes.
- Avoid broad recursive permission modifications.
- Preserve required access for existing users and services.
- Verify the affected resource after the change.
- Repeat the original operation from the affected user's context.
- Maintain an appropriate recovery procedure.
- Consider the retention requirements of temporary resources.

The incident involved a single regular file.

No recursive permission modification or service restart was required by the reported resolution.

### Supplementary Rollback Considerations

The original ordinary permission configuration was recorded as `0640`.

If an authorized rollback were required and the original configuration remained appropriate, the group write bit could be removed using:

```bash
sudo chmod g-w /tmp/shared-team.txt
```

This example reverses the ordinary group write-bit addition described in the incident.

Before rollback, the administrator should review:

- The current file identity and ownership.
- The current permission configuration.
- Any intervening authorized changes.
- Extended ACLs and effective permissions, when applicable.
- The operational impact of removing group write access.

If extended ACLs are present, removing the group write bit may also modify the ACL mask.

Restoring the previous ordinary mode does not necessarily establish restoration of the complete previous access-control configuration.

Removing group write permission could recreate the original access failure for users who depend on that permission.

Rollback should therefore only be performed when justified by the authorized operational requirements.

No rollback operation is claimed as completed during this incident.

## Key Findings

- Permission-related failures should be reproduced from the affected user's context.
- Successful administrative access does not establish ordinary user access.
- Configured group membership and active process credentials are distinct considerations.
- Correct group membership does not guarantee sufficient file permissions.
- Traditional owner, group, and other permission classes are not cumulative.
- Group read permission does not grant group write permission.
- Extended ACLs may affect effective permissions beyond the traditional permission bits.
- Symbolic permission modifications can target a specific permission class.
- Group write permission is not restricted to append-only operations.
- File-content modification and directory-entry modification require different access considerations.
- Privileged operations on predictable temporary paths require appropriate precautions.
- Functional verification should repeat the original affected operation.
- Successful access to a temporary file does not establish a persistent shared-resource implementation.

## Technical Skills Demonstrated

### Linux User & Group Administration

- User-context switching
- User identity inspection
- Group membership interpretation
- Active user and group credential awareness
- File ownership interpretation
- Group-based authorization analysis

### Filesystem Administration

- Symbolic permission interpretation
- Numeric permission mode interpretation
- File ownership and group inspection
- Targeted permission modification
- Shell append redirection
- File content inspection

### Troubleshooting & Incident Handling

- Independent incident investigation
- Independent technical decision-making
- Reproduction of permission-related failures
- Diagnostic error interpretation
- Access-control fault isolation
- Structured diagnostic sequencing
- User and file metadata correlation
- Identification of the applicable permission class
- Root cause analysis
- Independent corrective action selection
- Targeted corrective action
- Functional verification as the affected user
- Documentation of recovery boundaries
- Structured incident documentation

### Security & Operational Awareness

- Least-privilege principles
- Controlled shared-resource modification
- Avoidance of excessive permission grants
- Preservation of existing ownership
- Authorization-aware troubleshooting
- Recognition of verification limitations

## Professional Relevance

This independently completed ticket demonstrates troubleshooting techniques relevant to Linux administration, technical support, application support, and infrastructure operations.

Permission-related failures can prevent users, applications, and automated tasks from accessing or modifying required resources even when the underlying system remains operational.

The investigation emphasizes distinguishing authentication, active group membership, ownership, and permission-related failures before implementing corrective changes.

It also demonstrates the importance of restoring the required access without applying excessive permissions as a general troubleshooting shortcut.

INC-002 demonstrates the ability to independently reproduce a reported access-control failure, correlate user identity with filesystem metadata, identify the applicable permission fault, select a targeted corrective action, and verify recovery from the affected user's context.

These techniques are applicable to responsibilities commonly associated with:

- Linux Support Technician
- Linux Support Engineer
- Technical Support Engineer
- Application Support Analyst
- Network Operations Center (NOC) Technician
- Linux Web Hosting Support
- IT Infrastructure Support
- Junior Linux System Administrator

## Documentation & Evidence

This incident report is based on the written Homelab 1 troubleshooting portfolio record.

### Primary Incident Reference

| Reference Attribute | Details |
|---|---|
| Source document | `(DailyReview)Lab-1 Troubleshooting-Scenarios-Portfolio-REVISED.docx` |
| Incident reference | Ticket #002 |
| Incident subject | Shared File Permission Failure |
| Recorded completion date | August 31, 2026 |
| Completion method | Independent practical troubleshooting |
| Evidence type | Written troubleshooting record |

This incident belongs to the independently completed Homelab 1 troubleshooting ticket collection.

It is separate from the guided practice exercises documented elsewhere in the repository.

### Reported Practical Evidence

The incident documentation describes:

- Switching to the affected user's environment.
- Reproduction of the file modification failure.
- Observation of the `Permission denied` error.
- Inspection of the affected user's identity and group membership.
- Confirmation of membership in the `support` group.
- Inspection of the affected file's ownership and permissions.
- Identification of the missing group write permission.
- Execution of the targeted `chmod g+w` corrective action.
- Verification of the updated file permission configuration.
- Successful repetition of the original append operation as `junior1`.
- Verification of the resulting file content.

### Evidence Attribution

The incident report distinguishes between:

- Independently completed practical troubleshooting activities.
- Reported diagnostic findings.
- The documented corrective action.
- Reported functional verification.
- Derived numeric permission modes.
- Abbreviated file metadata examples.
- Conceptual Mermaid diagrams.
- Supplementary diagnostic commands.
- Supplementary operational recommendations.

The abbreviated ownership and permission examples are not presented as complete verbatim terminal output.

The Mermaid diagrams represent conceptual permission evaluation and troubleshooting methodology rather than captured system execution traces.

Complete raw terminal transcripts and dedicated screenshots are not reproduced in this Markdown.

The original incident record remains the supporting reference for exact command variants, dates, and reported results.

## Incident Scope & Limitations

This ticket was completed independently within a controlled Linux homelab environment.

The independently completed practical scope included:

- User-context switching.
- Reproduction of a file modification failure.
- User identity and group membership inspection.
- File ownership and permission inspection.
- Missing group write permission identification.
- Targeted permission restoration.
- Post-resolution permission verification.
- Functional verification as the affected user.

The following activities are not claimed as completed within this incident:

- User account creation.
- Group creation.
- Group membership modification.
- File ownership modification.
- Shared-directory deployment.
- Setgid directory configuration.
- POSIX ACL inspection or implementation.
- Mandatory access-control policy modification.
- Filesystem attribute modification.
- Recursive permission remediation.
- Comprehensive access testing across multiple accounts.
- Temporary-file vulnerability testing.
- Temporary-file retention configuration.
- Production shared-storage deployment.
- Permission rollback testing.
- Identification of the underlying event that caused the original permission configuration.

The exact fault-injection procedure is not established in the incident record.

The investigation, diagnosis, corrective action, and documented verification activities were completed independently within a controlled homelab environment.

The incident is distinct from the guided practice scenarios and does not represent a customer or production incident.

Independent completion does not change the documented technical verification boundaries.

## Final Incident Status

| Resolution Attribute | Final Result |
|---|---|
| Completion classification | Independent practical troubleshooting |
| Immediate technical cause | Missing group write permission |
| Affected file | `/tmp/shared-team.txt` |
| Affected user | `junior1` |
| File ownership | `root:support` |
| Initial permission mode | `0640` |
| Final permission mode | `0660` |
| Corrective action | `chmod g+w` |
| Original append operation | Reported successful after correction |
| File content verification | Reported successful |
| Underlying cause | Undetermined |
| Final incident status | Resolved |

The independently conducted investigation identified missing group write permission as the immediate technical cause of the reported file modification failure.

The missing permission was restored through a targeted modification of the existing group permission class.

The original file modification operation was reported as successful when repeated under the affected user's context.

The correction preserved the reported file ownership and unrelated ordinary permission bits while restoring the required group-based write access.

The independently completed ticket demonstrates structured access-control troubleshooting, technical decision-making, least-privilege remediation, and functional verification.

**Completion classification: Independently completed homelab troubleshooting ticket.**

**Final status: Resolved.**

The resolution applies to the tested file modification operation rather than a comprehensive shared-storage security assessment.

---

## Related Documentation

- [Users, Groups & Permissions](../../02-system-administration/users-groups-and-permissions.md)
- [Package & File Management](../../02-system-administration/package-and-file-management.md)
- [Storage & Filesystem Management](../../02-system-administration/storage-and-filesystem-management.md)
- [SSH Configuration & Troubleshooting](../../03-remote-administration/ssh-configuration-and-troubleshooting.md)
- [INC-001 — External Network Connectivity Failure](INC-001-external-connectivity-failure.md)
