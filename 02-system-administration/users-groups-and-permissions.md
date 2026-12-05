# Linux Users, Groups & Permissions

## Overview

A hands-on Linux system administration exercise focused on user
and group administration, filesystem ownership, discretionary
access permissions, and shared-directory configuration.

The exercise incorporated the creation of a support group,
administration of an additional user account, and configuration
of a shared directory intended for group-based collaboration.

A controlled permission-denied incident was investigated through
user identity verification, group membership inspection, directory
ownership inspection, and permission analysis.

Two targeted configuration corrections were required before
successful file creation was established.

The shared directory was subsequently configured with setgid
to preserve group ownership across newly created files.

## Administration Objectives

- Inspect Linux user and group identities.
- Interpret user identifiers and group identifiers.
- Create a dedicated support group.
- Create and inspect an additional user account.
- Configure supplementary group membership.
- Distinguish primary groups from supplementary groups.
- Inspect filesystem ownership and permissions.
- Interpret symbolic and numerical permission representations.
- Configure group-based access to a shared directory.
- Investigate a controlled permission-denied condition.
- Identify multiple contributing access-control conditions.
- Apply targeted ownership and permission corrections.
- Retest access following individual configuration changes.
- Inspect newly created file ownership.
- Configure and verify setgid-based group inheritance.
- Apply least-privilege principles when selecting corrective actions.

## Lab Environment

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 |
| Virtualization platform | Oracle VirtualBox 7.2.14 |
| Virtual machine name | Ubuntu-Server01 |
| Linux hostname | `ubuntu-server01` |
| Guest operating system | Ubuntu Server 24.04 LTS |
| CPU allocation | 2 vCPUs |
| Memory allocation | 3 GB RAM |
| Virtual disk capacity | 30 GB |
| Administrative account | `labadmin` |
| Additional user account | `junior1` |
| Shared support group | `linuxsupport` |
| Shared directory | `/srv/linuxsupport` |
| Final directory ownership | `root:linuxsupport` |
| Group inheritance | setgid enabled |
| Exercise classification | Guided administration and troubleshooting |

## Technologies & Tools

| Technology or Tool | Application |
|---|---|
| Ubuntu Server | Linux system administration |
| Linux discretionary access control | Ownership and permission enforcement |
| `id` | User and group identity inspection |
| `groupadd` | Group creation |
| `getent` | Account and group database inspection |
| `ls` | Ownership and permission inspection |
| User administration utilities | Account and group membership management |
| Ownership management utilities | Shared-directory group configuration |
| Permission management utilities | Access permission configuration |
| setgid | Shared-directory group inheritance |

## User & Group Administration

### Existing Administrative Account

The existing administrative account was inspected using:

```bash
id
```

When executed without a username, the command reports user
and group identity information associated with the calling
process.

It can display real and effective identities where they
differ, together with supplementary group memberships.

The documented administrative account was:

```text
labadmin
```

The following numerical identifiers were recorded:

| Identity Parameter | Documented Value |
|---|---|
| Username | `labadmin` |
| UID | 1000 |
| Primary GID | 1000 |

Linux represents filesystem ownership using numerical user
and group identifiers.

Filesystem permission checks generally use the process's
filesystem UID, filesystem GID, and supplementary groups.

The filesystem UID and GID normally correspond to the
process's effective UID and GID.

Human-readable usernames and group names provide administrative
representations of these numerical identities.

Numerical identifiers are specific to the applicable system
and account configuration.

### Support Group Creation

A dedicated group was created to represent a Linux support team.

The following command was executed:

```bash
sudo groupadd linuxsupport
```

The newly created group received the documented identifier:

| Group Parameter | Documented Value |
|---|---|
| Group name | `linuxsupport` |
| GID | 1001 |

The group provided a mechanism for assigning shared access
without transferring resource ownership to each individual
support user.

The assigned GID was specific to the documented lab environment.

Executing the same command on another system may result in
a different numerical GID.

### Additional User Account

An additional account named `junior1` was created for the
user administration and permission exercises.

The documented account information was:

| Identity Parameter | Documented Value |
|---|---|
| Username | `junior1` |
| UID | 1002 |
| Primary group | `junior1` |
| Primary GID | 1002 |
| Supplementary group | `linuxsupport` |

The account was used to test shared-directory access from
the intended user context rather than the directory owner's
context.

The original documentation confirms that the account was
created and assigned to the support group.

The complete administrative privileges and sudo authorization
of `junior1` were not established by the relevant exercise.

The exact account-creation and group-assignment commands are
not reproduced in the relevant source sections.

### Reconstructed Account Configuration

The following commands illustrate a standard Ubuntu
implementation of the documented account configuration:

```bash
sudo adduser junior1
sudo usermod -aG linuxsupport junior1
```

These commands are reconstructed implementation examples
rather than verbatim records of the original execution.

The `adduser` utility provides an interactive account-creation
workflow on Ubuntu.

The `usermod` utility modifies an existing account.

| Option | Purpose |
|---|---|
| `-a` | Append supplementary group membership |
| `-G` | Specify supplementary groups |

Combining `-a` with `-G` adds the specified supplementary
group while preserving existing supplementary memberships.

Using `-G` without `-a` can replace the existing
supplementary group list.

The account-creation example assumes that `junior1` does
not already exist.

No account password, password hash, or authentication
secret is included in this documentation.

## User & Group Verification

### Account Identity Inspection

The following command was executed:

```bash
id junior1
```

The command was used to inspect the account's numerical
identity, primary group, and supplementary group memberships.

The documented account relationships included:

```text
User: junior1
UID: 1002
Primary GID: 1002
Primary group: junior1
Supplementary group: linuxsupport
```

This is a reconstructed summary of the documented identity
information rather than verbatim terminal output.

### Group Database Inspection

The following command was executed:

```bash
getent group linuxsupport
```

The command retrieves the matching group record through
the system's configured name-service databases.

Following the group assignment, the original documentation
records that `junior1` appeared in the relevant group and
identity inspection results.

The commands provided complementary verification:

| Command | Verification Scope |
|---|---|
| `id junior1` | Account identity and group relationships |
| `getent group linuxsupport` | Support group database record |

A group database record does not necessarily enumerate every
account whose primary GID corresponds to that group.

The account's primary group relationship can be stored
separately in the account database.

The complete original command outputs are not reproduced.

### Account Membership vs. Active Session Membership

Configured account membership and the group credentials of
an already-running process are related but distinct.

Running:

```bash
id junior1
```

queries identity information associated with the specified
account.

Running:

```bash
id
```

from an existing `junior1` session reports the credentials
associated with the calling process.

An existing login session may not automatically acquire
newly assigned supplementary group memberships.

A new login session is commonly required for updated
membership to take effect.

The original documentation confirms the configured group
membership and subsequent successful file creation.

The exact session-refresh procedure is not retained in
the relevant written records.

## Primary vs. Supplementary Groups

The documented account configuration established the
following group relationships:

```mermaid
flowchart TD
    A["junior1 - UID 1002"]
    B["Primary Group"]
    C["Supplementary Group"]
    D["junior1 - GID 1002"]
    E["linuxsupport - GID 1001"]
    F["Group-Based Resource Access"]

    A --> B
    A --> C
    B --> D
    C --> E
    E --> F
```

| Account | Group Type | Group |
|---|---|---|
| `junior1` | Primary | `junior1` |
| `junior1` | Supplementary | `linuxsupport` |

The primary group provides the account's default group
relationship.

Supplementary groups provide additional group identities
that can be considered during access-control decisions.

Membership in `linuxsupport` did not replace the account's
primary group.

Under ordinary Linux file-creation conditions, a new file
commonly receives the creating process's filesystem GID.

This normally corresponds to its effective group identity.

Directory inheritance settings and filesystem behavior
can alter the default group assignment.

The subsequent setgid exercise demonstrated one such
inheritance mechanism.

## Linux Filesystem Permissions

### Traditional Permission Structure

Traditional Linux permission bits are organized into
three access classes:

- Owner.
- Group.
- Others.

Each class can contain read, write, and execute permissions.

| Permission | Symbol | Numerical Value |
|---|---|---|
| Read | `r` | 4 |
| Write | `w` | 2 |
| Execute | `x` | 1 |
| No permission | `-` | 0 |

The numerical values can be combined to represent the
permissions assigned to each access class.

| Numerical Value | Symbolic Representation |
|---|---|
| 7 | `rwx` |
| 6 | `rw-` |
| 5 | `r-x` |
| 4 | `r--` |
| 0 | `---` |

These representations were relevant to interpreting the
shared-directory configuration and subsequent permission
corrections.

### File vs. Directory Permissions

Read, write, and execute permissions have different
operational meanings for files and directories.

| Permission | Regular File | Directory |
|---|---|---|
| Read | Read file contents | List directory entry names |
| Write | Modify file contents | Modify directory entries |
| Execute | Permit execution | Search or traverse directory |

Creating, deleting, or renaming directory entries normally
requires both write and execute permissions on the
applicable containing directory.

Directory read permission allows entry names to be listed
but does not independently guarantee access to entry
metadata or file contents.

Directory execute permission permits search or traversal
but does not independently authorize modification of
directory entries.

Other conditions, including ancestor-directory permissions,
ACLs, filesystem state, sticky-bit restrictions, and
security policies, can affect the final access decision.

### Permission Class Selection

For traditional permission checks without extended ACL
complications, Linux evaluates the applicable owner,
group, or other permission class.

- A matching owner identity normally causes the owner
  permission class to be evaluated.
- If the owner identity does not match, an applicable
  group identity can cause the group class to be evaluated.
- Otherwise, the other permission class applies.

The permission classes are not simply combined to provide
the most permissive result.

Extended ACLs, privileged processes, capabilities, and
additional security mechanisms can affect this simplified
access-control model.

The practical exercise focused on traditional ownership
and permission bits.

## Shared Directory Configuration

### Shared Directory Creation

A dedicated directory was created for the support group:

```text
/srv/linuxsupport
```

The directory provided a controlled resource for
investigating group-based access and collaborative
file ownership.

The original documentation confirms directory creation
but does not reproduce its exact creation command.

A representative implementation is:

```bash
sudo mkdir -p /srv/linuxsupport
```

This is a reconstructed implementation example.

### Initial Directory Inspection

The following command was executed:

```bash
ls -ld /srv/linuxsupport
```

| Option | Purpose |
|---|---|
| `-l` | Display long-format information |
| `-d` | Inspect the directory itself |

The command displays the directory's metadata rather
than listing its contents.

The original documentation describes an approximate
initial directory state containing:

```text
drwxr-xr-x
root root
```

These fields represent the documented ownership and
permission observations rather than complete raw output.

### Initial Ownership & Permissions

| Parameter | Documented Configuration |
|---|---|
| Directory | `/srv/linuxsupport` |
| Owner | `root` |
| Group | `root` |
| Approximate symbolic permissions | `drwxr-xr-x` |
| Derived numerical mode | `0755` |

The permission string indicates:

| Component | Meaning |
|---|---|
| `d` | Directory |
| `rwx` | Owner permissions |
| `r-x` | Group permissions |
| `r-x` | Other permissions |

The numerical mode of `0755` is derived from the
approximate symbolic permission listing.

It is not independently captured numerical output.

The directory owner had read, write, and execute
permissions.

The group and other permission classes had read and
execute permissions but lacked write permission.

Membership in `linuxsupport` did not establish the
intended group-based access relationship because the
directory belonged to group `root`.

## Controlled Permission-Denied Incident

### Incident Overview

| Parameter | Description |
|---|---|
| Exercise type | Controlled permission troubleshooting |
| Affected account | `junior1` |
| Intended access group | `linuxsupport` |
| Affected directory | `/srv/linuxsupport` |
| Reported symptom | Permission denied |
| Failed operation | File creation |
| Investigation scope | Identity, groups, ownership, permissions |
| Final result | Successful file creation |
| Classification | Guided troubleshooting |

### Reported Issue

The `junior1` account was unable to create a file inside:

```text
/srv/linuxsupport
```

The documented error was:

```text
Permission denied
```

The account had been assigned to the intended support
group, but the required write access was unavailable.

The investigation focused on identifying the specific
access-control conditions preventing file creation.

The exercise used targeted ownership and permission
changes rather than granting unrestricted write access.

## Troubleshooting Investigation — Stage 1

### Step 1 — Verify User Identity & Group Membership

The investigation established whether the affected account
belonged to the intended support group.

The relevant account inspection commands documented
during the administration exercise were:

```bash
id junior1
getent group linuxsupport
```

The documented account relationships included:

```text
User: junior1
Primary group: junior1
Supplementary group: linuxsupport
```

The original troubleshooting record confirms that user
identity and group membership were investigated.

It does not retain a separate timestamped command
transcript for every incident step.

The configured account membership was consistent with
the intended support group.

Missing configured group membership was therefore not
identified as the cause of the documented incident.

### Step 2 — Inspect Directory Ownership

The affected directory was inspected using:

```bash
ls -ld /srv/linuxsupport
```

The directory ownership was:

```text
root:root
```

The account belonged to `linuxsupport`, but the directory's
owning group was `root`.

The intended support group was not associated with the
shared resource.

The initial permission listing also indicated that the
group and other permission classes lacked write permission.

The ownership mismatch represented the first configuration
condition identified during the investigation.

Correcting ownership alone would not necessarily authorize
file creation because the applicable permission class
would still need sufficient access.

## First Correction — Group Ownership

The directory's group ownership was changed from `root`
to `linuxsupport`.

The directory owner remained `root`.

### Reconstructed Ownership Correction

The following command represents a standard implementation
of the documented ownership change:

```bash
sudo chgrp linuxsupport /srv/linuxsupport
```

The original source confirms the group ownership correction
but does not retain the exact command used.

The command is therefore presented as a reconstructed
implementation.

The `chgrp` utility changes the group ownership of the
specified filesystem object while preserving its user
owner.

### Ownership Verification

The documented ownership following the correction was:

```text
root:linuxsupport
```

| Ownership Parameter | Before | After |
|---|---|---|
| Directory owner | `root` | `root` |
| Directory group | `root` | `linuxsupport` |

The correction established the intended relationship
between the support group and the shared directory.

### First Retest

File creation was attempted again using `junior1`.

The operation continued to fail with a permission-denied
condition.

The unsuccessful retest established that correcting group
ownership alone was insufficient.

The investigation continued without assuming that the
first configuration change had resolved the issue.

## Troubleshooting Investigation — Stage 2

### Step 1 — Reinspect Directory Permissions

Following the unsuccessful retest, the directory permissions
were inspected again.

The directory ownership was now:

```text
root:linuxsupport
```

The documented permission observations remained consistent
with the approximate initial permission string:

```text
drwxr-xr-x
```

The group relationship had been corrected, but the group
permission class remained:

```text
r-x
```

### Step 2 — Identify the Missing Permission

| Group Permission | Status |
|---|---|
| Read | Present |
| Write | Missing |
| Execute | Present |

The group had permission to list directory entry names
and traverse the directory under the applicable access
conditions.

However, the group lacked write permission.

Creating a new directory entry normally requires both
write and execute permissions on the containing directory.

Because group execute permission was already present,
the missing group write permission represented the
remaining documented access-control condition.

The ownership correction had associated the resource
with the intended group, but the permission bits did
not yet authorize the required operation.

## Root Cause Assessment

The permission-denied incident involved two related
configuration conditions.

| Configuration Condition | Operational Effect |
|---|---|
| Incorrect group ownership | Prevented the intended support-group access relationship |
| Missing group write permission | Prevented ordinary file creation under the applicable permission class |

The initial ownership of `root:root` did not associate
the directory with `linuxsupport`.

Correcting the directory group established that
relationship but did not add write permission.

The missing write permission directly prevented the
required file-creation operation under the applicable
traditional permission class.

Both configuration conditions required correction to
establish the intended group-based access.

These were two contributing conditions within the same
permission troubleshooting incident, not two separate
incidents.

## Second Correction — Group Write Permission

The required group write permission was added without
granting write permission to the other permission class.

### Reconstructed Permission Correction

The following command represents a standard implementation
of the documented permission change:

```bash
sudo chmod g+w /srv/linuxsupport
```

The original source confirms that group write permission
was added but does not reproduce the exact command used.

The command is therefore presented as a reconstructed
implementation.

The symbolic permission expression `g+w` adds write
permission to the group permission class.

It does not independently change the directory owner,
group ownership, or other permission classes.

### Expected Permission Transition

Based on the approximate initial permission listing and
the documented addition of group write permission, the
expected transition is:

| Parameter | Before | After |
|---|---|---|
| Owner permissions | `rwx` | `rwx` |
| Group permissions | `r-x` | `rwx` |
| Other permissions | `r-x` | `r-x` |
| Derived numerical mode | `0755` | `0775` |

The expected resulting symbolic permission string is:

```text
drwxrwxr-x
```

The resulting mode of `0775` is reconstructed from the
documented configuration changes.

It is not presented as a verbatim captured post-change
permission listing.

The remediation targeted the missing permission rather
than granting unrestricted write access.

## Post-Resolution Verification

### Step 1 — Retest File Creation

Following the group write permission correction, the
file-creation operation was repeated using `junior1`.

The documented result was successful creation of:

```text
test.txt
```

The original source confirms successful file creation
but does not reproduce the exact command used.

A representative file-creation test is:

```bash
touch /srv/linuxsupport/test.txt
```

This example must be performed from the intended
`junior1` user context when verifying that account's
permissions.

Executing the test as root would not provide equivalent
evidence of ordinary group-based access.

The `touch` utility can create a new empty file or
update timestamps on an existing file.

A previously nonexistent filename is therefore necessary
when using this command to verify new-file creation.

### Step 2 — Inspect File Ownership

The newly created file was inspected.

The documented ownership was:

```text
junior1:junior1
```

Successful file creation established that the affected
account could create a file inside the shared directory
after the ownership and permission corrections.

The ownership result also demonstrated that group-based
directory access did not automatically cause the new
file to inherit the directory's group.

### Recovery Verification Summary

| Verification Area | Documented Outcome |
|---|---|
| Configured support group membership | Confirmed |
| Directory group correction | Successful |
| First retest | Permission denied |
| Missing group write permission | Identified |
| Group write permission correction | Successful |
| Second retest | Successful |
| File creation | `test.txt` created |
| New file owner | `junior1` |
| Initial new file group | `junior1` |

The original permission-denied condition was resolved
before the subsequent setgid improvement was implemented.

## Permission Troubleshooting Workflow

```mermaid
flowchart TD
    A["Permission Denied"]
    B["Verify User Identity"]
    C["Verify Group Membership"]
    D["Inspect Directory Ownership"]
    E["Directory Group: root"]
    F["Change Group to linuxsupport"]
    G["Retest File Creation"]
    H["Permission Denied"]
    I["Inspect Group Permissions"]
    J["Group Permissions: r-x"]
    K["Add Group Write Permission"]
    L["Retest File Creation"]
    M["File Creation Successful"]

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
    K --> L
    L --> M
```

The diagram reconstructs the documented two-stage
permission troubleshooting sequence.

The investigation emphasized applying individual
configuration corrections and retesting after each
change.

This approach distinguished the incorrect group
relationship from the missing permission bit.

## File Ownership & Group Inheritance

### Initial File Ownership Behavior

Following successful file creation, the original
documentation records the following relationship:

| Filesystem Object | Owner | Group |
|---|---|---|
| Shared directory | `root` | `linuxsupport` |
| Newly created file | `junior1` | `junior1` |

The file was owned by its creating user.

Its group matched the user's normal primary group
rather than the shared directory's group.

This behavior was consistent with the documented
file-creation conditions before setgid was configured.

Although members of the support group could be granted
permission to create files in the directory, newly
created files did not automatically receive the
intended shared group ownership.

### Collaboration Requirement

The intended shared-directory design was to preserve:

```text
Directory owner: root
Directory group: linuxsupport
```

New files created by support users were intended to
retain their individual user ownership while receiving
the shared group identity.

The required improvement was group inheritance rather
than transferring every file to a single user owner.

## setgid Configuration

### Directory Group Inheritance

The setgid permission bit was configured on:

```text
/srv/linuxsupport
```

When setgid is applied to a directory on a supporting
Linux filesystem, newly created files normally inherit
the directory's group ownership.

Newly created subdirectories also normally inherit the
directory's group and the setgid bit.

This supports consistent group ownership within shared
directory structures.

The inheritance behavior applies to newly created
filesystem objects.

It does not automatically change existing file ownership
or necessarily change the group of an existing file
moved into the directory.

### Reconstructed setgid Configuration

The following command represents a standard implementation
of the documented configuration:

```bash
sudo chmod g+s /srv/linuxsupport
```

The original source confirms that setgid was enabled
but does not reproduce the exact command used.

The command is therefore presented as a reconstructed
implementation.

The symbolic expression `g+s` sets the setgid bit.

It does not independently grant group write permission.

The group write permission had already been corrected
during the preceding troubleshooting procedure.

### Expected Permission Representation

Based on the reconstructed `0775` mode and the
documented addition of setgid, the expected permission
representation is:

```text
drwxrwsr-x
```

The corresponding derived numerical mode is:

```text
2775
```

The leading `2` represents the setgid special
permission bit.

The lowercase `s` in the group execute position
indicates that both setgid and group execute permission
are set.

An uppercase `S` in that position would indicate
setgid without group execute permission.

These expected permission representations are derived
from the documented configuration changes.

They are not independently captured terminal output.

### setgid Verification

After setgid was configured, a new file was created
using `junior1`.

The documented ownership was:

```text
junior1:linuxsupport
```

The original source does not retain the exact filename
of this subsequent test file.

No filename is invented as original execution evidence.

The recorded result established that newly created
files could inherit the shared directory's group.

### Group Inheritance Comparison

| Verification Parameter | Before setgid | After setgid |
|---|---|---|
| Directory owner | `root` | `root` |
| Directory group | `linuxsupport` | `linuxsupport` |
| Creating user | `junior1` | `junior1` |
| New file owner | `junior1` | `junior1` |
| New file group | `junior1` | `linuxsupport` |

The group-inheritance configuration did not replace
the creating user's ownership.

It changed the documented group assignment behavior
for newly created files.

### Group Inheritance Architecture

```mermaid
flowchart TD
    A["/srv/linuxsupport"]
    B["Owner: root"]
    C["Group: linuxsupport"]
    D["setgid Enabled"]
    E["junior1 Creates New File"]
    F["File Owner: junior1"]
    G["File Group: linuxsupport"]

    A --> B
    A --> C
    A --> D
    C --> G
    D --> E
    E --> F
    E --> G
```

The diagram represents the documented successful
group-inheritance relationship.

## setgid & Collaborative Access Considerations

The setgid bit establishes group inheritance behavior.

It does not independently guarantee that every member
of the inherited group can modify newly created files.

New file permissions can also depend on:

- The mode requested by the creating application.
- The creating process's umask.
- Applicable default access control lists.
- Filesystem behavior.
- Additional security policies.

A newly created file can inherit `linuxsupport` while
still lacking group write permission.

The original documentation confirms successful group
inheritance but does not retain the complete permission
mode of the subsequent test file.

Group ownership inheritance is therefore distinguished
from verified collaborative editing permissions.

No umask modification, default ACL implementation,
or multiple-user collaborative editing test is claimed.

## Shared Directory Configuration Summary

The documented configuration changes can be represented
as follows:

| Configuration Stage | Ownership | Derived Mode |
|---|---|---|
| Initial directory | `root:root` | `0755` |
| Group ownership corrected | `root:linuxsupport` | `0755` |
| Group write permission added | `root:linuxsupport` | `0775` |
| setgid configured | `root:linuxsupport` | `2775` |

The initial mode is derived from the approximate
symbolic permission listing.

The subsequent modes are reconstructed from the
documented configuration changes.

The original written records confirm the ownership
correction, group write permission correction, successful
file creation, setgid implementation, and successful
group inheritance.

Complete numerical permission listings for every
configuration stage are not retained.

## Supplementary Diagnostic Commands

The following commands provide additional diagnostic
options for similar user, group, and permission
investigations.

Unless explicitly identified otherwise, they represent
supplementary examples rather than additional procedures
confirmed during the original exercise.

### Account Database Inspection

```bash
getent passwd junior1
getent group linuxsupport
```

| Command | Purpose |
|---|---|
| `getent passwd junior1` | Inspect the account database record |
| `getent group linuxsupport` | Inspect the support group record |

The group database inspection command was documented
during the original exercise.

The account database inspection command is supplementary.

Account database records can provide information about
account identity, primary group identifiers, home-directory
configuration, and login-shell settings.

### Effective Session Identity

```bash
whoami
id
groups
```

| Command | Purpose |
|---|---|
| `whoami` | Display the effective username |
| `id` | Inspect user and group credentials |
| `groups` | Display group memberships |

Running these commands from the affected user's session
can help distinguish configured account membership from
credentials available to already-running processes.

The `id` command was used during the original account
inspection exercise.

The grouped session-verification procedure shown here
represents supplementary troubleshooting guidance.

### Detailed Ownership & Permission Inspection

```bash
stat /srv/linuxsupport
stat -c '%A %a %U:%G %n' /srv/linuxsupport
```

The `stat` utility displays filesystem metadata.

The formatted command provides a focused representation
of symbolic permissions, numerical permissions, ownership,
and the filesystem object name.

| Format Specifier | Purpose |
|---|---|
| `%A` | Symbolic permission representation |
| `%a` | Numerical permission representation |
| `%U` | User owner name |
| `%G` | Group owner name |
| `%n` | Filesystem object name |

These commands can help compare ownership and permission
settings before and after configuration changes.

### Parent Directory Inspection

```bash
namei -l /srv/linuxsupport
```

The command displays the components of the specified
filesystem path with associated ownership and permission
information.

An account may have appropriate permissions on the target
directory but still be unable to reach it because of
restrictions on an ancestor directory.

Path-component inspection can help identify these
conditions.

No ancestor-directory permission fault was documented
during the original incident.

### Access Control List Inspection

```bash
getfacl /srv/linuxsupport
```

Where the ACL utility is installed and the filesystem
supports the applicable ACL functionality, this command
can display access control list information.

ACL inspection can help investigate access conditions
that are not fully explained by traditional ownership
and permission bits.

An ACL mask can restrict effective permissions available
through applicable named-user and group-class ACL entries.

No ACL-related fault or ACL configuration change was
documented during the original exercise.

### umask Inspection

```bash
umask
umask -S
```

These commands inspect the current shell's file-creation
mask using numerical and symbolic representations.

The umask normally removes permission bits from the
mode requested when a filesystem object is created.

Applicable default ACLs can alter the normal
file-creation permission calculation.

The umask does not independently change the permissions
of existing files or determine setgid-based group
inheritance.

No umask modification is claimed as part of the
documented configuration.

## Supplementary Least-Privilege Configuration

The approximate initial directory permissions allowed
read and execute access through the other permission
class.

The documented corrections added group write permission
and setgid.

They did not establish that access through the other
permission class was subsequently removed.

Consequently, the reconstructed final mode of `2775`
should not be described as restricting ordinary directory
access exclusively to the support group and owner.

### Restricted Group Directory Example

If the operational requirement were to restrict ordinary
directory access to the owner and authorized group
members, a possible configuration would be:

```bash
sudo chmod 2770 /srv/linuxsupport
```

The expected permission representation would be:

```text
drwxrws---
```

### Permission Comparison

| Permission Class | Reconstructed `2775` | Supplementary `2770` |
|---|---|---|
| Owner | `rwx` | `rwx` |
| Group | `rwx` | `rwx` |
| Others | `r-x` | `---` |
| setgid | Enabled | Enabled |

The `2770` configuration is a supplementary example.

It was not implemented or verified during the
documented exercise.

Changing the directory's permissions does not recursively
change the permissions of existing files or subdirectories.

It also does not necessarily revoke access through
already-open file descriptors.

Privileged processes and other authorized access mechanisms
may affect the resulting access-control behavior.

Such a configuration change should only be made after
confirming the intended access policy, applicable ACLs,
service dependencies, and operational requirements.

The original remediation demonstrated targeted permission
changes rather than implementation of a comprehensive
least-privilege access policy.

## Documented Verification Results

| Verification Area | Documented Outcome |
|---|---|
| Administrative account inspection | Completed |
| Administrative UID/GID | 1000/1000 |
| Support group creation | Successful |
| Support group GID | 1001 |
| Additional account creation | Successful |
| Additional account UID/GID | 1002/1002 |
| Supplementary group assignment | Successful |
| Account identity inspection | Completed |
| Group database inspection | Completed |
| Shared directory creation | Successful |
| Initial directory ownership | `root:root` |
| Approximate initial permissions | `drwxr-xr-x` |
| Initial file creation | Permission denied |
| Directory group correction | Successful |
| First post-change retest | Permission denied |
| Missing group write permission | Identified |
| Group write correction | Successful |
| Second post-change retest | Successful |
| Test file creation | `test.txt` |
| Initial file ownership | `junior1:junior1` |
| setgid configuration | Successful |
| Subsequent file ownership | `junior1:linuxsupport` |

The documented results establish successful user and
group administration, targeted permission troubleshooting,
and shared-directory group inheritance.

They do not establish comprehensive validation of every
possible user, permission class, ACL, or security policy.

## Evidence-Based Troubleshooting

The exercise reinforced several practical distinctions:

- Configured group membership does not independently
  guarantee access to a filesystem resource.
- Existing sessions may not immediately acquire newly
  assigned supplementary groups.
- Group ownership and permission bits represent
  separate access-control conditions.
- Correct group ownership does not independently
  authorize file creation.
- Retesting after individual changes helps identify
  remaining configuration conditions.
- Successful file creation verifies the tested operation
  under the applicable user context.
- setgid controls group inheritance rather than
  independently granting group write permission.
- Inherited group ownership does not establish
  collaborative editing permissions.

The documented methodology emphasized identifying the
affected access-control relationship, implementing
targeted corrections, and verifying the required
operation after each change.

## Supplementary Security Considerations

### Confidentiality

User and group administration can affect access to
sensitive files and directories.

The approximate initial directory permissions allowed
read and execute access through the other permission
class.

The documented remediation added group write permission
without establishing that other-user access had been
removed.

Under the reconstructed final mode of `2775`, ordinary
users outside the owning group may be able to list
directory entry names and traverse the directory.

Actual access depends on applicable ancestor-directory
permissions, individual file permissions, ACLs, and
additional access controls.

The final documented configuration should not be
described as providing exclusive support-group access.

Potentially sensitive information associated with
account and permission diagnostics includes:

- Usernames and account identifiers.
- Group membership relationships.
- Internal directory structures.
- Application configuration paths.
- Authentication-related information.
- Sensitive file ownership and access settings.

Account passwords, password hashes, authentication
tokens, private keys, and unrelated host-specific
information are not reproduced.

The included account names and numerical identifiers
belong to the documented controlled lab environment.

### Integrity

Incorrect ownership or permission changes can expose
files to unauthorized modification.

The documented remediation preserved `root` as the
directory owner while assigning the intended support
group.

The missing group write permission was added without
granting write permission to the other permission class.

The subsequent setgid configuration established group
inheritance for newly created files.

Additional operational considerations include:

- Verify the intended account and group before changing
  membership.
- Preserve existing supplementary memberships when
  appending a new group.
- Inspect ownership and permissions before making changes.
- Avoid unnecessary recursive ownership changes.
- Avoid unnecessary recursive permission changes.
- Avoid granting unrestricted write access.
- Verify the affected resource after each modification.
- Test access using the intended user context.

Group write and execute access to a directory can permit
authorized group members to modify directory entries.

Depending on the applicable access controls, this can
include renaming or deleting files created by other users,
even when those users cannot modify the file contents.

The setgid bit does not independently prevent such
operations.

The sticky bit, ACLs, and other access-control mechanisms
may be relevant where collaboration requirements include
restrictions on deletion or modification.

No sticky-bit or ACL implementation is claimed as part
of the original exercise.

### Availability

Incorrect permission settings can prevent legitimate
users and applications from accessing required resources.

Potential operational impacts include:

- Failed file creation.
- Failed application writes.
- Inaccessible configuration files.
- Inaccessible shared directories.
- Interrupted logging operations.
- Failed scheduled tasks.
- Service startup or runtime failures.

The documented permission-denied incident demonstrated
a controlled availability problem caused by access-control
configuration.

The investigation restored the required file-creation
operation through targeted changes.

Testing after each correction reduced the need for
unnecessary configuration modifications.

In operational environments, ownership and permission
changes should also account for service dependencies,
application requirements, and recovery procedures.

These security considerations represent supplementary
operational guidance rather than additional controls
implemented during the original lab.

## Technical Skills Demonstrated

### User & Group Administration

- Linux user identity inspection
- UID and GID interpretation
- Group creation
- User account creation
- Supplementary group administration
- Primary group interpretation
- Account and group database inspection
- Group membership verification

### Filesystem Access Administration

- Directory ownership inspection
- File ownership inspection
- Symbolic permission interpretation
- Numerical permission interpretation
- Owner, group, and other permission analysis
- Group ownership configuration
- Targeted group permission configuration
- Shared-directory administration

### Permission Troubleshooting

- Permission-denied investigation
- User identity verification
- Group membership verification
- Ownership mismatch identification
- Missing permission identification
- Multi-condition root cause assessment
- Targeted remediation
- Sequential configuration changes
- Post-change access verification

### Group Collaboration Configuration

- Shared group ownership
- setgid directory configuration
- New-file group inheritance
- File ownership comparison
- Group inheritance verification

### Security & Operational Awareness

- Least-privilege principles
- Access-control interpretation
- Ownership and permission integrity
- Sensitive diagnostic information awareness
- Authorized resource availability
- Evidence-based remediation

## Professional Relevance

This exercise demonstrates practical Linux administration
and access-control troubleshooting skills relevant to:

- Linux Support Technician
- Linux Support Engineer
- Technical Support Engineer
- Application Support Analyst
- Network Operations Center (NOC) Technician
- IT Infrastructure Support
- Junior Linux System Administrator

User, group, ownership, and permission problems can
affect application access, shared resources, scheduled
tasks, logging, and service availability.

The documented two-stage permission incident demonstrates
the ability to investigate multiple configuration
conditions rather than relying on broad permission
changes.

The shared-directory configuration also demonstrates
practical familiarity with group-based access and
filesystem ownership inheritance.

These skills are applicable to Linux server support,
application troubleshooting, shared-resource
administration, and infrastructure operations.

## Documentation & Evidence

This document is based on the original written
Homelab 1 administration and troubleshooting records.

Relevant sections of the primary lab document include:

- Section 26 — User and group administration.
- Section 27 — Creating a support group.
- Section 28 — Creating and inspecting a new user.
- Section 29 — Primary versus supplementary groups.
- Section 30 — Shared directory creation.
- Section 31 — Permission-denied troubleshooting.
- Section 32 — Correcting group ownership.
- Section 33 — Second permission failure.
- Section 34 — Applying the required permission.
- Section 35 — File ownership and group inheritance.
- Section 36 — Configuring setgid on the shared directory.
- Section 55.6 — Consolidated permission troubleshooting.
- Section 56 — Final lab environment.

The account names, numerical identifiers, ownership
relationships, approximate initial permission string,
permission failure, remediation outcomes, and group
inheritance results are supported by the original
written records.

Commands explicitly reproduced in the original
documentation are distinguished from reconstructed
implementation examples.

Derived numerical permission modes and reconstructed
symbolic permission strings are not presented as
verbatim captured command output.

The Mermaid diagrams represent reconstructed technical
relationships and troubleshooting workflows.

The consolidated permission incident summary describes
the same practical troubleshooting exercise and is
not counted as an additional completed incident.

## Lab Scope & Limitations

This exercise was completed within a controlled local
virtualization environment.

The activities represent guided practical administration
and troubleshooting rather than professional production
experience or an independently completed incident.

The exact commands used for several configuration
changes are not retained in the relevant source
sections.

Representative implementation commands are therefore
explicitly identified as reconstructed examples.

The initial permission listing is approximate.

Subsequent numerical modes are derived from the
documented configuration changes rather than independently
captured numerical output.

The exact procedure used to refresh the affected user's
session following group assignment is not retained.

The complete administrative privileges of the test
account were not established.

Successful file creation and group inheritance were
verified using the documented test account.

Comprehensive testing of unrelated users, every
permission class, inherited subdirectory behavior,
existing-file migration, or collaborative editing
permissions is not claimed.

No ACL configuration, umask modification, sticky-bit
configuration, or exclusive group-access configuration
is presented as a completed activity.

The original lab records contain inconsistent Ubuntu
point releases of 24.04.4 and 24.04.5.

Ubuntu Server 24.04 LTS is therefore used throughout
this documentation.

Dedicated screenshots and complete raw terminal-output
records are not included in the relevant written
lab documentation.

Supplementary commands and security recommendations
are distinguished from confirmed original lab activities.

## Final Status

The documented user, group, and permission administration
exercises were successfully completed.

The final documented configuration incorporated:

- Administrative account `labadmin`.
- Additional account `junior1`.
- Shared support group `linuxsupport`.
- Supplementary group membership for `junior1`.
- Shared directory `/srv/linuxsupport`.
- Directory ownership of `root:linuxsupport`.
- Group write permission.
- setgid-based group inheritance.

The controlled permission-denied incident was resolved
through two targeted configuration corrections:

1. Correcting the shared directory's group ownership.
2. Adding the missing group write permission.

Successful creation of `test.txt` established recovery
of the affected file-creation operation.

The subsequent setgid configuration was verified through
the documented new-file ownership relationship:

```text
junior1:linuxsupport
```

The completed activities provided a foundation for
subsequent Linux file administration, application
support, scheduled-task administration, remote
administration, and structured permission troubleshooting.

---

## Related Documentation

- [Linux System Baseline & Resource Verification](../01-server-deployment/system-baseline.md)
- [Linux Process & Service Management](process-and-service-management.md)
