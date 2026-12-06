# Linux Users, Groups & Permissions

## Overview

This document covers Linux user administration, group membership, filesystem permissions, shared-directory configuration, and structured permission troubleshooting within the Ubuntu Server homelab.

After establishing remote SSH administration, I practiced managing Linux identities and configuring group-based access to a shared directory.

The exercise included a controlled permission-denied incident that required two separate corrections, followed by setgid configuration to preserve shared group ownership for newly created files.

**Activity classification:** Foundational guided administration and troubleshooting.

## Objectives

- Inspect Linux user and group identities.
- Create and inspect user accounts and groups.
- Understand primary and supplementary group membership.
- Interpret traditional Linux filesystem permissions.
- Configure a shared directory using group-based access.
- Investigate and resolve permission-denied errors.
- Apply targeted ownership and permission changes.
- Verify file ownership and group inheritance.
- Configure setgid for shared-directory administration.
- Distinguish successful access restoration from additional collaboration requirements.

## Lab Environment

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 |
| Hypervisor | Oracle VirtualBox |
| Guest operating system | Ubuntu Server 24.04 LTS |
| Virtual machine | Ubuntu-Server01 |
| Administrative account | labadmin |
| Additional user | junior1 |
| Support group | linuxsupport |
| Shared directory | /srv/linuxsupport |
| Initial verification file | test.txt |
| Group inheritance verification file | ticket2.txt |

## Technologies & Tools

- Ubuntu Server
- Linux user and group administration utilities
- Linux filesystem permissions
- OpenSSH
- Linux shell
- sudo
- chmod
- chgrp
- setgid

---

## 1. Existing Administrative Account

I inspected the existing administrative account using:

```bash
id
```

The original lab documented the following identity information:

| Property | Recorded value |
|---|---|
| Username | labadmin |
| UID | 1000 |
| Primary GID | 1000 |

### UID and GID

Linux uses numerical identifiers when representing users and groups.

- UID identifies a user.
- GID identifies a group.

Administrators normally work with readable usernames and group names, while Linux uses the associated numerical identifiers when evaluating ownership and process credentials.

The complete original output of the identity command was not retained.

## 2. Support Group Creation

I created a group intended to represent a Linux support team.

### Documented Command

```bash
sudo groupadd linuxsupport
```

The new group received the following identifier:

```text
GID: 1001
```

This established the foundation for assigning access to a shared resource through group membership rather than granting ownership to individual users.

## 3. Additional User Account

A second user named `junior1` was created for the lab.

The original documentation records:

| Property | Recorded value |
|---|---|
| Username | junior1 |
| UID | 1002 |
| Primary group | junior1 |
| Primary GID | 1002 |
| Supplementary support group | linuxsupport |

The account was subsequently added to the `linuxsupport` group.

### Reconstructed Account Configuration

The following commands represent standard Ubuntu syntax for performing the documented operations:

```bash
sudo adduser junior1
sudo usermod -aG linuxsupport junior1
```

The original primary source confirms the account creation and group assignment but does not retain the exact commands used for those operations.

These commands are therefore presented as reconstructed implementation examples.

### Command Interpretation

| Command component | Purpose |
|---|---|
| `adduser junior1` | Create the additional user account. |
| `usermod` | Modify an existing user account. |
| `-a` | Append supplementary group membership. |
| `-G linuxsupport` | Specify the supplementary group. |

The `-a` option is important when adding supplementary groups because using `-G` without `-a` can replace the existing supplementary group list.

---

## 4. User and Group Verification

### Account Identity Inspection

```bash
id junior1
```

This command displays identity and group information associated with the specified account.

The original lab confirmed that `junior1` belonged to the intended support group.

### Group Database Inspection

```bash
getent group linuxsupport
```

This command retrieves the group entry through the configured name service databases.

The original documentation confirms that `junior1` appeared in the group information after membership was assigned.

### Recorded Identity Relationships

| Account or group | UID | GID |
|---|---|---|
| labadmin | 1000 | 1000 |
| linuxsupport | Not applicable | 1001 |
| junior1 | 1002 | 1002 |

These identifiers represent the documented lab environment and are not universal Linux defaults for these account names.

### Configured Membership vs. Active Session Credentials

Inspecting a named account is different from inspecting the credentials of the current process.

```bash
id junior1
```

This inspects identity and group information for the specified account.

```bash
id
```

When executed within the affected user's session, this inspects the identity and group credentials associated with the calling process.

Existing sessions may retain their previous supplementary group credentials after an administrator modifies account membership.

A new login session may therefore be necessary before newly assigned membership becomes effective.

The original primary source does not retain the exact session-refresh procedure used during this exercise.

---

## 5. Primary vs. Supplementary Groups

The exercise established the distinction between a user's primary group and supplementary groups.

For the `junior1` account:

```mermaid
flowchart TD
    A["junior1 - UID 1002"] --> B["Primary Group"]
    A --> C["Supplementary Group"]
    B --> D["junior1 - GID 1002"]
    C --> E["linuxsupport - GID 1001"]
    E --> F["Potential Group-Based Resource Access"]
```

### Primary Group

The primary group represents the user's default group identity.

Under ordinary file-creation conditions, a newly created file commonly receives the effective group identity of the creating process unless directory inheritance or filesystem behavior determines another group.

### Supplementary Groups

Supplementary groups provide additional group-based access without replacing the user's primary group.

Membership alone does not automatically grant access to every resource.

The resource's ownership, permissions, and applicable access-control mechanisms must also permit the requested operation.

This distinction became important during the shared-directory troubleshooting exercise.

---

## 6. Traditional Linux Filesystem Permissions

Linux filesystem permissions are commonly represented using three permission classes:

- Owner.
- Group.
- Others.

The traditional permission bits are:

| Permission | Symbol | Numerical value |
|---|---|---|
| Read | r | 4 |
| Write | w | 2 |
| Execute | x | 1 |

For example:

```text
drwxr-xr-x
```

The representation can be divided into:

```text
d | rwx | r-x | r-x
    owner group others
```

The initial `d` identifies the object as a directory.

The corresponding ordinary numerical permission mode is:

```text
0755
```

### File vs. Directory Permissions

| Permission | Regular file | Directory |
|---|---|---|
| Read | Read file contents. | List directory entry names. |
| Write | Modify file contents. | Modify directory entries. |
| Execute | Permit execution, subject to other requirements. | Search or traverse the directory. |

Creating a file within a directory normally requires write and execute permissions on the containing directory.

Deleting or renaming a directory entry also depends primarily on permissions associated with the relevant containing directories, subject to additional restrictions such as the sticky bit.

Permission to modify an existing file's contents is a separate consideration.

### Permission Class Selection

Traditional Linux discretionary access control generally evaluates the applicable permission class rather than combining owner, group, and other permissions to obtain the most permissive result.

For ordinary access checks without extended ACLs:

1. If the process matches the file owner, owner permissions apply.
2. Otherwise, if an applicable process group matches the file's group, group permissions apply.
3. Otherwise, other permissions apply.

Additional factors can affect the final access decision, including:

- Access control lists.
- Ancestor-directory traversal permissions.
- Process capabilities.
- Filesystem restrictions.
- Mandatory access-control policies.
- Special permission bits.

The foundational exercise focused on traditional ownership and permission bits.

---

## 7. Shared Directory Configuration

I created a shared directory intended for members of the Linux support group.

```text
/srv/linuxsupport
```

### Representative Directory Creation Command

```bash
sudo mkdir -p /srv/linuxsupport
```

The original primary source confirms that the directory was created but does not retain the exact creation command.

### Documented Directory Inspection

```bash
ls -ld /srv/linuxsupport
```

The original lab describes the initial directory permissions and ownership approximately as:

```text
drwxr-xr-x
root root
```

### Initial Configuration

| Property | Documented or derived value |
|---|---|
| Directory | /srv/linuxsupport |
| Owner | root |
| Group | root |
| Owner permissions | rwx |
| Group permissions | r-x |
| Other permissions | r-x |
| Derived numerical mode | 0755 |

Although `junior1` belonged to `linuxsupport`, the directory belonged to group `root`.

The intended support group therefore did not receive access through the directory's group ownership.

Additionally, the directory did not grant write permission to its group or to others.

---

## 8. Controlled Permission-Denied Incident

### Reported Issue

The `junior1` account attempted to create a file within:

```text
/srv/linuxsupport
```

The operation failed with:

```text
Permission denied
```

Instead of immediately applying broad permissions, I investigated the user identity, group membership, directory ownership, and permission bits.

### Investigation Stage 1 — Verify User Identity

The investigation confirmed the following account relationships:

```text
junior1
├── Primary group: junior1
└── Supplementary group: linuxsupport
```

The intended supplementary group membership was present.

Missing configured group membership was therefore not the identified cause of the failure.

### Investigation Stage 2 — Inspect Directory Ownership

```bash
ls -ld /srv/linuxsupport
```

The directory belonged to:

```text
Owner: root
Group: root
```

This exposed a mismatch between the intended support group and the directory's actual group ownership.

```mermaid
flowchart TD
    A["junior1"] --> B["Member of linuxsupport"]
    B --> C["Access /srv/linuxsupport"]
    C --> D["Directory Group: root"]
    D --> E["Intended Group Access Not Established"]
    E --> F["File Creation Denied"]
```

The group membership itself was not sufficient to grant the intended write access.

---

## 9. First Correction — Group Ownership

I changed the directory's group ownership from `root` to `linuxsupport`.

### Reconstructed Correction Command

```bash
sudo chgrp linuxsupport /srv/linuxsupport
```

The ownership change is documented, but the exact original command syntax is not retained in the primary exercise narrative.

The command above represents standard syntax for implementing the documented change.

### Ownership Verification

The original documentation reports the resulting ownership as:

```text
root linuxsupport
```

| Property | Before correction | After correction |
|---|---|---|
| Owner | root | root |
| Group | root | linuxsupport |
| Derived mode | 0755 | 0755 |

The directory remained owned by `root`.

Only its group ownership was changed.

This was a targeted correction rather than transferring directory ownership to `junior1`.

### First Retest

After correcting the group ownership, I repeated the file-creation test as `junior1`.

The operation still failed.

```text
Permission denied
```

This demonstrated that correcting ownership alone did not establish all the permissions required for the requested operation.

---

## 10. Second Investigation — Missing Group Write Permission

I reinspected the directory permissions after the group ownership correction.

The directory still had:

```text
drwxr-xr-x
```

The relevant group permissions were:

```text
r-x
```

The intended support group had read and traversal permissions but lacked write permission.

Consequently, members of `linuxsupport` could not create new directory entries through the group's traditional permissions.

### Root Cause Assessment

The documented access failure involved two contributing configuration conditions:

| Condition | Effect |
|---|---|
| Incorrect directory group ownership | Prevented the intended support group from receiving group-based access through ownership. |
| Missing group write permission | Prevented file creation even after the correct group ownership was established. |

The investigation confirmed that both conditions needed to be addressed to establish the intended group-based write access.

The subsequent setgid configuration was not a third cause of the original permission-denied incident.

---

## 11. Second Correction — Group Write Permission

Rather than granting write access to everyone, I added the required write permission to the directory's owning group.

### Reconstructed Correction Command

```bash
sudo chmod g+w /srv/linuxsupport
```

This represents standard syntax for the documented group write permission change.

### Expected Permission Transition

```text
Before: drwxr-xr-x
After:  drwxrwxr-x
```

| Property | Before correction | After correction |
|---|---|---|
| Owner | root | root |
| Group | linuxsupport | linuxsupport |
| Group permissions | r-x | rwx |
| Derived numerical mode | 0755 | 0775 |

The resulting numerical mode is derived from the documented initial permissions and targeted change.

It is not presented as independently retained terminal output.

### Second Retest

I repeated the file-creation test as `junior1`.

This time, the file was successfully created:

```text
test.txt
```

A representative command for this test is:

```bash
touch /srv/linuxsupport/test.txt
```

This command must be executed using the affected user's credentials when validating that user's access.

The original primary source confirms successful file creation but does not retain the exact command used.

The successful retest established that the original file-creation failure had been resolved.

---

## 12. Permission Troubleshooting Workflow

The foundational incident followed an evidence-based troubleshooting sequence.

```mermaid
flowchart TD
    A["File Creation Denied"] --> B["Verify User Identity and Groups"]
    B --> C["linuxsupport Membership Confirmed"]
    C --> D["Inspect Directory Ownership"]
    D --> E["Incorrect Group: root"]
    E --> F["Change Group to linuxsupport"]
    F --> G["Retest File Creation"]
    G --> H["Still Denied"]
    H --> I["Inspect Group Permissions"]
    I --> J["Missing Group Write"]
    J --> K["Add Group Write Permission"]
    K --> L["Retest as junior1"]
    L --> M["test.txt Successfully Created"]
```

### Incident Verification Summary

| Stage | Result |
|---|---|
| Initial file-creation attempt | Permission denied |
| Account membership inspection | Intended group membership confirmed |
| Initial directory inspection | Incorrect group ownership identified |
| Group ownership correction | root:linuxsupport |
| Intermediate retest | Permission denied |
| Permission inspection | Missing group write identified |
| Group write correction | Applied |
| Final retest | test.txt successfully created |

The exercise demonstrated why administrators should retest after each targeted change rather than modifying multiple settings simultaneously.

It also demonstrated that a successful intermediate configuration change does not necessarily establish complete incident resolution.

The consolidated Permission Denied incident in the Primary Lab Document describes this same foundational exercise and is not counted as a separate independent troubleshooting ticket.

---

## 13. File Ownership and Group Inheritance

After successfully creating `test.txt`, I inspected its ownership.

The original documentation records:

| Property | Recorded value |
|---|---|
| File | test.txt |
| Owner | junior1 |
| Group | junior1 |

Although the containing directory belonged to `linuxsupport`, the newly created file belonged to the user's normal group.

This established an additional administrative consideration.

If multiple support team members were expected to collaborate within the directory, it would be useful for newly created files to remain associated with the shared support group.

The original file-creation incident had already been resolved at this stage.

The following setgid configuration addressed group inheritance rather than the original access failure.

## 14. setgid Configuration

I configured the shared directory so that newly created files would inherit the directory's group.

This used the set-group-ID permission bit, commonly referred to as setgid.

### Reconstructed Configuration Command

```bash
sudo chmod g+s /srv/linuxsupport
```

The original primary source confirms that setgid was configured but does not retain the exact command used.

### Expected Directory Permission Representation

```text
Before setgid: drwxrwxr-x
After setgid:  drwxrwsr-x
```

The lowercase `s` in the group execute position indicates that both setgid and group execute permission are present.

An uppercase `S` indicates that setgid is present while the corresponding execute permission is absent.

### Numerical Permission Representation

The special permission bit for setgid has a numerical value of `2` in the leading permission digit.

The derived transition was:

```text
0775 -> 2775
```

| Property | Derived final configuration |
|---|---|
| Owner | root |
| Group | linuxsupport |
| Owner permissions | rwx |
| Group permissions | rwx |
| Other permissions | r-x |
| setgid | Enabled |
| Numerical mode | 2775 |

These numerical and symbolic modes are derived from the documented configuration changes rather than reproduced from a retained terminal capture.

---

## 15. setgid Verification

After setgid was configured, a new file was created by `junior1`.

The Primary Lab Document confirms that the new file retained `junior1` as its owner while inheriting `linuxsupport` as its group.

The supporting Linux Concepts document identifies the verification file as:

```text
ticket2.txt
```

The Linux Troubleshooting Quick Reference & Decision Guide also confirms the comparison between `test.txt` and `ticket2.txt`.

### Before and After Comparison

| Property | Before setgid | After setgid |
|---|---|---|
| File | test.txt | ticket2.txt |
| Creating user | junior1 | junior1 |
| File owner | junior1 | junior1 |
| File group | junior1 | linuxsupport |

This comparison established successful directory-based group inheritance.

```mermaid
flowchart TD
    A["junior1 Creates a File"] --> B{"Directory setgid Configured?"}
    B -->|Before| C["test.txt"]
    C --> D["Owner: junior1"]
    C --> E["Group: junior1"]
    B -->|After| F["ticket2.txt"]
    F --> G["Owner: junior1"]
    F --> H["Group: linuxsupport"]
```

### Representative Verification Commands

The following commands illustrate how the documented configuration can be inspected and reproduced.

Inspect the directory:

```bash
ls -ld /srv/linuxsupport
```

Create a new verification file as the affected user:

```bash
touch /srv/linuxsupport/ticket2.txt
```

Inspect the resulting file ownership:

```bash
ls -l /srv/linuxsupport/test.txt
ls -l /srv/linuxsupport/ticket2.txt
```

The exact original file-creation and ownership-inspection commands for the setgid verification were not retained in the primary exercise narrative.

The commands above are representative verification syntax, not reconstructed terminal history.

The complete permission modes of the two verification files were not established by the inspected source passages.

---

## 16. setgid and Collaborative Access Considerations

The setgid configuration established group inheritance for newly created files within the shared directory.

However, group inheritance and collaborative write access are separate properties.

For example, a file may have:

```text
Owner: junior1
Group: linuxsupport
Mode: 0644
```

In this hypothetical example, ordinary members of `linuxsupport` would have read permission but not write permission through the file's group bits.

A different hypothetical file configuration could be:

```text
Owner: junior1
Group: linuxsupport
Mode: 0664
```

This would provide group read and write permission under traditional permission evaluation, subject to other applicable access controls.

These modes are explanatory examples and are not recorded permission modes for `test.txt` or `ticket2.txt`.

### Additional Collaboration Considerations

Administrators may need to evaluate:

- File creation modes requested by applications.
- The creating process's umask.
- Default access control lists.
- Existing file ownership and permissions.
- Directory traversal permissions.
- Requirements for modifying or deleting shared resources.

Setting setgid on a directory does not automatically modify the ownership or permissions of every existing file.

Newly created subdirectories normally inherit the directory's group and setgid behavior on Linux, subject to filesystem and configuration details.

The documented exercise verified new-file group inheritance.

It did not independently establish multi-user collaborative editing, default ACL implementation, or a modified umask policy.

---

## 17. Shared Directory Configuration Summary

The documented exercise progressed through four configuration stages.

| Stage | Owner | Group | Derived mode | Result |
|---|---|---|---|---|
| Initial directory | root | root | 0755 | File creation denied |
| Group ownership corrected | root | linuxsupport | 0755 | File creation still denied |
| Group write added | root | linuxsupport | 0775 | test.txt created |
| setgid configured | root | linuxsupport | 2775 | ticket2.txt inherited linuxsupport |

The numerical modes represent derived configuration values.

### Administrative Outcome

The original incident was resolved through targeted group ownership and permission changes.

The subsequent setgid configuration established the intended group inheritance behavior for newly created files.

These outcomes were verified separately.

---

## 18. Supplementary Diagnostic Commands

The following commands extend the documented user, group, and permission troubleshooting workflow.

Their inclusion does not establish that every command was executed during the original exercise.

### Account and Group Inspection

```bash
getent passwd junior1
getent group linuxsupport
id junior1
groups junior1
```

| Command | Purpose |
|---|---|
| `getent passwd junior1` | Retrieve the configured account database entry. |
| `getent group linuxsupport` | Retrieve the configured group database entry. |
| `id junior1` | Inspect account identity and group information. |
| `groups junior1` | Display group memberships associated with the named account. |

### Effective Session Identity

```bash
whoami
id
groups
```

These commands assist with verifying the identity and group credentials of the current execution context.

When investigating newly assigned group membership, the affected user's actual session should be inspected rather than relying exclusively on account database information.

A supplementary method of opening a login-style shell for the affected account is:

```bash
sudo -iu junior1
```

This requires appropriate administrative authorization.

The resulting identity should be verified before performing an access test.

### Detailed Ownership and Permission Inspection

```bash
ls -ld /srv/linuxsupport
ls -l /srv/linuxsupport
stat /srv/linuxsupport
```

To display selected ownership and permission properties:

```bash
stat -c '%A %a %U %G %n' /srv/linuxsupport
```

| Format specifier | Purpose |
|---|---|
| `%A` | Human-readable permission representation. |
| `%a` | Numerical permission mode. |
| `%U` | Owner username. |
| `%G` | Owning group name. |
| `%n` | File or directory name. |

### Parent Directory Inspection

```bash
namei -l /srv/linuxsupport
```

This can assist with inspecting permissions and ownership across path components.

Access to a target resource can fail because an ancestor directory does not permit traversal, even when the target resource's own permissions appear appropriate.

### Access Control List Inspection

```bash
getfacl /srv/linuxsupport
```

If the required utility is installed and the filesystem supports ACLs, this command can assist with inspecting additional access-control entries.

The original exercise does not establish that ACLs were configured.

### umask Inspection

```bash
umask
```

The umask can influence the permission bits assigned to newly created files and directories.

The final creation mode also depends on the mode requested by the creating application and applicable filesystem or default ACL behavior.

The original exercise does not establish a modified umask configuration.

---

## 19. Supplementary Least-Privilege Configuration

The documented final directory configuration corresponds to a derived mode of `2775`.

This provides group-based write access while retaining read and traversal permissions for others.

If a separate administrative requirement specified that ordinary access should be restricted to the owner and owning group, a possible configuration would be:

```bash
sudo chmod 2770 /srv/linuxsupport
```

### Permission Comparison

| Permission class | Derived lab mode: 2775 | Supplementary example: 2770 |
|---|---|---|
| Owner | rwx | rwx |
| Group | rwx | rwx |
| Others | r-x | --- |
| setgid | Enabled | Enabled |

The supplementary `2770` configuration was not established as an implemented change during the original exercise.

It is provided to illustrate how a different access requirement could affect the appropriate permission mode.

Administrators should inspect existing ownership, ACLs, application requirements, and authorized access before applying such changes.

A restrictive mode should not be applied solely because it appears more secure without considering the operational requirements of the resource.

---

## 20. General Permission Troubleshooting Methodology

The following workflow combines the documented incident with supplementary diagnostic techniques.

Not every step was required or executed during the original foundational exercise.

### Step 1 — Identify the Failed Operation

Determine whether the affected user is attempting to:

- Read a file.
- Modify a file.
- Execute a file.
- Traverse a directory.
- Create a directory entry.
- Delete or rename a directory entry.

Different operations require different permissions.

### Step 2 — Verify the Affected Identity

Inspect the affected user's identity and configured group membership.

Where possible, inspect the actual process or session credentials associated with the failed operation.

### Step 3 — Inspect the Resource

Determine:

- Resource type.
- Owner.
- Owning group.
- Permission bits.
- Applicable special permission bits.

### Step 4 — Inspect the Access Path

Review relevant ancestor-directory permissions and additional access-control mechanisms when the initial inspection does not explain the failure.

### Step 5 — Identify the Required Access

Determine which permission class applies and which permission is missing.

Do not assume that group membership alone establishes access.

### Step 6 — Apply a Targeted Correction

Modify only the ownership, group membership, permission bits, or other configuration necessary to satisfy the intended access requirement.

Avoid broad recursive changes or unrestricted permissions without a documented requirement.

### Step 7 — Retest as the Affected User

Repeat the original operation using the affected user's credentials.

An administrative account's successful access does not independently prove that the affected user can perform the same operation.

### Step 8 — Document and Verify

Record:

- Original symptom.
- Affected user and resource.
- Diagnostic commands.
- Identified contributing conditions.
- Actual corrective actions.
- Intermediate and final retest results.
- Remaining limitations.

```mermaid
flowchart TD
    A["Identify Failed Operation"] --> B["Verify User and Session Credentials"]
    B --> C["Inspect Resource Ownership and Permissions"]
    C --> D["Inspect Access Path if Required"]
    D --> E["Identify Missing Access Requirement"]
    E --> F["Apply Targeted Correction"]
    F --> G["Retest as Affected User"]
    G --> H{"Operation Successful?"}
    H -->|No| C
    H -->|Yes| I["Document Verified Outcome"]
```

---

## 21. Security and Operational Considerations

### Confidentiality

Group-based access can help limit resource access to authorized users.

However, the documented final directory mode retained read and traversal permissions for others.

The exercise therefore did not establish an exclusively group-accessible directory.

The confidentiality of individual file contents also depends on the files' own permissions and other applicable access controls.

### Integrity

Targeted ownership and permission changes reduce unnecessary modification of access-control settings.

The documented exercise preserved `root` as the directory owner while assigning the intended support group.

Adding group write permission authorized eligible group members to modify directory entries, subject to applicable restrictions.

This should be evaluated carefully in shared environments because directory write access can affect file creation, deletion, and renaming.

The setgid configuration helped preserve consistent group ownership for newly created files.

It did not independently establish complete protection against unauthorized file modification.

### Availability

Incorrect ownership and permissions can prevent authorized users from performing required operations.

The documented incident demonstrated how permission failures can be resolved through targeted corrections and verification.

Broad changes such as unrestricted recursive permissions or unnecessary ownership replacement can introduce security and operational problems.

Administrators should preserve existing access requirements and validate the intended operation after each change.

### Least-Privilege Approach

The original exercise demonstrated a targeted remediation approach:

- Preserve administrative directory ownership.
- Assign the intended support group.
- Add the required group write permission.
- Retest using the affected account.
- Configure group inheritance separately.

This was a practical demonstration of least-privilege-oriented troubleshooting, not a comprehensive production access-control audit.

---

## 22. Documented Verification Results

| Verification activity | Recorded outcome |
|---|---|
| Administrative identity inspection | UID/GID 1000 |
| Support group creation | linuxsupport, GID 1001 |
| Additional account creation | junior1, UID/GID 1002 |
| Supplementary group assignment | linuxsupport membership confirmed |
| Initial directory inspection | root:root with approximately 0755 permissions |
| Initial file-creation attempt | Permission denied |
| Group ownership correction | root:linuxsupport |
| Intermediate file-creation retest | Permission denied |
| Missing permission identification | Group write absent |
| Group write correction | Applied |
| Final incident retest | test.txt successfully created |
| Initial verification file ownership | junior1:junior1 |
| setgid configuration | Applied |
| Subsequent verification file | ticket2.txt |
| Subsequent file ownership | junior1:linuxsupport |
| Group inheritance verification | Successful |

The original incident and subsequent administrative configuration were both successfully verified within the documented lab scope.

---

## 23. Technical Skills Demonstrated

### User and Group Administration

- Inspecting Linux user identities.
- Understanding UID and GID relationships.
- Creating a support group.
- Creating an additional user account.
- Assigning supplementary group membership.
- Verifying account and group information.

### Filesystem Access Administration

- Interpreting symbolic filesystem permissions.
- Understanding numerical permission representations.
- Inspecting directory ownership.
- Distinguishing file and directory access requirements.
- Configuring group-based directory access.

### Permission Troubleshooting

- Investigating permission-denied errors.
- Verifying affected user identity and membership.
- Identifying incorrect group ownership.
- Identifying missing group write permission.
- Applying targeted corrections.
- Retesting after individual configuration changes.
- Verifying successful file creation.

### Shared Directory Administration

- Preserving administrative ownership.
- Assigning shared group ownership.
- Configuring setgid.
- Comparing file ownership before and after configuration.
- Verifying new-file group inheritance.

### Security and Operational Awareness

- Avoiding unnecessary broad permission changes.
- Distinguishing authorized access from unrestricted access.
- Recognizing the limitations of traditional permission bits.
- Separating incident resolution from additional configuration improvements.
- Maintaining evidence-based troubleshooting documentation.

## 24. Professional Relevance

The documented activities are relevant to entry-level Linux administration, infrastructure support, and technical support responsibilities.

Examples include:

- Investigating user access failures.
- Supporting shared application or team directories.
- Verifying account and group configuration.
- Resolving ownership and permission-related incidents.
- Supporting Linux-based application environments.
- Documenting targeted corrective actions and verification results.

The two-stage troubleshooting exercise demonstrates why administrators should investigate contributing conditions individually and verify the original operation after each change.

It also demonstrates the importance of distinguishing resource access, ownership, and collaborative configuration requirements.

---

## 25. Documentation & Evidence

This document is based on the original Homelab 1 written records.

### Primary Source

- Lab-1 Primary Lab Document
  - Sections 26–29: User and group administration.
  - Sections 30–34: Shared directory configuration and permission troubleshooting.
  - Sections 35–36: File ownership and setgid configuration.
  - Section 55.6: Consolidated permission-denied incident.

### Supporting Sources

- Lab-1 Linux Concepts, Command Understanding & Extensions.
- Lab-1 Linux Troubleshooting Quick Reference & Decision Guide.

The supporting documents retain the filename `ticket2.txt` and confirm the comparison between the files created before and after setgid configuration.

### Evidence Classification

The original written records establish the practical operations, account identifiers, ownership relationships, permission changes, and verification outcomes.

Where exact original command syntax was not retained, representative or reconstructed commands are identified accordingly.

Numerical permission modes derived from the documented changes are distinguished from directly retained terminal output.

The diagrams and explanatory tables are documentation aids based on the original lab records.

They are not original screenshots or independently captured terminal evidence.

## 26. Lab Scope & Limitations

The foundational exercise established user and group administration, targeted permission troubleshooting, and shared-directory group inheritance.

The inspected original source passages do not establish:

- Complete original account creation command history.
- The exact procedure used to refresh supplementary group credentials.
- Complete original terminal output for every permission inspection.
- Exact original command syntax for every ownership and permission change.
- Complete permission modes for test.txt and ticket2.txt.
- Implementation of default ACLs.
- Implementation of a modified umask policy.
- Verified collaborative editing by multiple support users.
- Implementation of the supplementary 2770 configuration.
- Comprehensive production filesystem hardening.

The foundational `linuxsupport` group and `/srv/linuxsupport` directory are distinct from the `support` group and shared-file resources used in subsequent guided and independent troubleshooting exercises.

The original lab does not include retained screenshots or raw terminal captures for this foundational exercise.

## 27. Final Status

**Status: Foundational practical exercise completed.**

The original permission-denied incident was successfully resolved through two targeted corrections:

1. Correcting the directory's group ownership.
2. Adding the required group write permission.

Successful creation of `test.txt` verified incident resolution.

The subsequent setgid configuration established group inheritance, verified through the creation of `ticket2.txt` with the `linuxsupport` group.

The exercise demonstrated practical Linux identity management, filesystem access administration, structured troubleshooting, targeted remediation, and evidence-based verification.

---

## Related Documentation

- [System Administration Overview](README.md)
- [System Baseline](../01-server-deployment/system-baseline.md)
- [Process & Service Management](process-and-service-management.md)
- [Storage & Filesystem Management](storage-and-filesystem-management.md)
- [Package & File Management](package-and-file-management.md)
- [SSH Configuration & Troubleshooting](../03-remote-administration/ssh-configuration-and-troubleshooting.md)
- [Guided Practice Scenarios](../04-troubleshooting/guided-practice/README.md)
- [INC-002 — Shared File Permission Failure](../04-troubleshooting/completed-incidents/INC-002-shared-file-permission-failure.md)
- [INC-004 — SSH and Shared File Failure](../04-troubleshooting/completed-incidents/INC-004-ssh-and-shared-file-failure.md)
- [INC-005 — Scheduled Log Update Failure](../04-troubleshooting/completed-incidents/INC-005-scheduled-log-update-failure.md)
- [INC-006 — Application Logging Failure](../04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md)
- [Command Reference](../documentation/command-reference.md)
- [Troubleshooting Methodology](../documentation/troubleshooting-methodology.md)
