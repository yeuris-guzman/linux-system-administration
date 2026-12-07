# INC-002 — Shared File Permission Failure

## 1. Incident Overview

| Attribute | Details |
|---|---|
| Ticket ID | INC-002 |
| Incident | Shared File Permission Failure |
| Project | Homelab 1 — Ubuntu Server & Remote Administration |
| Completion date | August 31, 2026 |
| Classification | Independently completed troubleshooting ticket |
| Environment | Controlled Linux homelab |
| Affected system | Ubuntu-Server01 |
| Affected user | junior1 |
| Affected file | /tmp/shared-team.txt |
| Technical category | Linux permissions and access control |
| Root cause | Missing group write permission |
| Resolution | Restore group write permission |
| Status | Resolved — successful file modification verified |

This ticket demonstrates independent Linux access-control troubleshooting through user identity verification, group membership analysis, filesystem permission inspection, least-privilege remediation, and functional verification.

The incident was completed within a controlled homelab environment rather than a production system.

---

## 2. Reported Issue

The user `junior1` could access Ubuntu-Server01 and browse files normally but could not modify the team's shared file:

```text
/tmp/shared-team.txt
```

Other team members had previously been able to modify the file.

The troubleshooting objectives were to:

- Reproduce the reported failure as the affected user.
- Capture the permission-related error.
- Verify the user's identity and group memberships.
- Inspect the affected file's ownership and permissions.
- Determine which permission class applied.
- Restore the required access without granting excessive permissions.
- Verify successful modification as the affected user.

The reported symptom suggested an access-control problem rather than a complete loss of server availability.

---

## 3. Lab Environment

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 |
| Hypervisor | Oracle VirtualBox |
| Guest operating system | Ubuntu Server 24.04 LTS |
| Virtual machine | Ubuntu-Server01 |
| Hostname | ubuntu-server01 |
| Affected user | junior1 |
| File owner | root |
| File group | support |
| Affected file | /tmp/shared-team.txt |
| Initial permissions | 0640 |
| Corrected permissions | 0660 |

The environment details provide context for the incident.

The incident-specific evidence establishes the affected user, file path, group membership, ownership, and permission settings.

The `support` group used in this ticket is distinct from the `linuxsupport` group used during the foundational Linux users, groups, and permissions exercises.

---

## 4. Technologies & Tools

| Technology or tool | Purpose |
|---|---|
| Ubuntu Server | Affected Linux operating system |
| Oracle VirtualBox | Virtualized lab infrastructure |
| Linux CLI | Diagnostic investigation and remediation |
| Linux users and groups | Identity and access-control analysis |
| Linux filesystem permissions | Owner, group, and other permission evaluation |
| su | Switch to the affected user |
| id | Inspect user identity and group memberships |
| ls | Inspect file ownership and permissions |
| chmod | Modify filesystem permissions |
| echo | Generate test content |
| Shell redirection | Append test content to the affected file |
| cat | Verify resulting file content |
| sudo | Execute an authorized administrative correction |

---

## 5. Troubleshooting Methodology

The investigation followed an evidence-based access-control troubleshooting process.

```mermaid
flowchart TD
    A["User cannot modify shared file"] --> B["Switch to affected user"]
    B --> C["Reproduce original write failure"]
    C --> D["Inspect user identity and groups"]
    D --> E["Inspect file ownership and permissions"]
    E --> F["Determine applicable permission class"]
    F --> G["Identify missing permission"]
    G --> H["Apply minimum necessary correction"]
    H --> I["Retest as affected user"]
    I --> J["Verify resulting file content"]
    J --> K["Document findings and resolution"]
```

The investigation focused on determining whether the affected user was evaluated under the file's owner, group, or other permission class.

| Investigation area | Objective |
|---|---|
| User identity | Confirm the affected account. |
| Functional reproduction | Verify the original failure. |
| Group membership | Determine whether the user's active credentials include the file's group. |
| File ownership | Identify the file's owner and assigned group. |
| Permission bits | Determine whether the applicable class permits writing. |
| Remediation | Restore the required access. |
| Functional verification | Confirm successful modification as the affected user. |

---

## 6. Investigation & Evidence

### Step 1 — Switch to the Affected User

The investigation began by switching to the affected user:

```bash
su - junior1
```

The `-` option requests a login shell for the target user.

Testing from the affected user's security context was important because testing as root or through an elevated command could conceal the original permission problem.

---

### Step 2 — Reproduce the File Modification Failure

The original write operation was tested using:

```bash
echo "hello world" >> /tmp/shared-team.txt
```

Documented result:

```text
Permission denied
```

#### Command Interpretation

| Component | Purpose |
|---|---|
| `echo "hello world"` | Generate test content. |
| `>>` | Append output to the destination file. |
| `/tmp/shared-team.txt` | Identify the affected shared file. |

The shell attempts to open the destination file for appending using its applicable security credentials.

The operation requires appropriate access to the file and its path.

The permission-denied error did not independently establish whether the problem involved file permissions, directory permissions, access-control lists, or another access restriction.

The investigation therefore proceeded to identity and permission inspection.

---

### Step 3 — Inspect User Identity and Group Membership

The affected user's identity and group memberships were inspected using:

```bash
id
```

Documented finding:

```text
junior1 is a member of support
```

The original incident record retains the group membership finding rather than the complete numerical UID and GID output.

#### Identity Interpretation

The `id` command can display:

- User ID (UID).
- Primary group ID (GID).
- Primary group name.
- Supplementary group memberships.
- Effective identity information when applicable.

Running `id` without specifying a username provides information about the current process's user and group credentials.

The investigation established that `junior1` already belonged to the `support` group.

Adding the user to the group was therefore unnecessary.

The next step was to determine whether the affected file was assigned to that group and whether its permissions allowed writing.

---

### Step 4 — Inspect File Ownership and Permissions

The affected file was inspected using:

```bash
ls -l /tmp/shared-team.txt
```

Documented result, represented as a summarized metadata excerpt:

```text
-rw-r----- root support /tmp/shared-team.txt
```

This excerpt represents the documented ownership and permission information rather than a complete terminal output line.

#### File Ownership

| Attribute | Documented value |
|---|---|
| File type | Regular file |
| Owner | root |
| Assigned group | support |
| Owner permissions | Read and write |
| Group permissions | Read only |
| Other permissions | None |
| Numeric permissions | 0640 |

The file was assigned to the intended group.

However, the group's permission class did not include write access.

#### Permission Breakdown

```text
- rw- r-- ---
  |   |   |
  |   |   +-- Other permissions
  |   +------ Group permissions
  +---------- Owner permissions
```

| Permission class | Symbolic | Numeric | Basic mode permissions |
|---|---|---:|---|
| Owner | rw- | 6 | Read and write |
| Group | r-- | 4 | Read only |
| Other | --- | 0 | No access |

The numeric representation of the documented permission bits was:

```text
0640
```

---

### Step 5 — Determine the Applicable Permission Class

The file was owned by:

```text
root:support
```

The affected user was:

```text
junior1
```

The investigation established that `junior1` belonged to `support`.

Under the basic Linux discretionary access-control model:

1. The owner class applies when the process's filesystem UID matches the file owner.
2. Otherwise, the group class applies when the process's filesystem GID or a supplementary group matches the file's assigned group.
3. If neither condition applies, the other class is evaluated.

The filesystem UID and GID ordinarily match the process's effective UID and GID.

The basic permission classes are not cumulative. Linux does not simply fall back to the other permission class when an applicable owner or group class denies access.

For the documented incident, the group permission class was applicable.

```mermaid
flowchart TD
    A["Affected user: junior1"] --> B{"Filesystem UID matches file owner?"}
    B -->|No| C{"Applicable group credentials match support?"}
    C -->|Yes| D["Group permission class applies"]
    D --> E["Group permissions: r--"]
    E --> F["Read allowed by basic mode bits"]
    E --> G["Write permission missing"]
    G --> H["Append operation denied"]
    B -->|Yes| I["Evaluate owner permissions"]
    C -->|No| J["Evaluate other permissions"]
```

This diagram illustrates the basic owner, group, and other permission model relevant to the incident.

Additional mechanisms such as POSIX ACLs, filesystem attributes, Linux capabilities, mandatory access controls, and mount restrictions may affect access decisions in other environments.

### Investigation Summary

| Diagnostic action | Documented result | Significance |
|---|---|---|
| `su - junior1` | Affected user context selected | Testing performed as the affected user |
| `echo "hello world" >> /tmp/shared-team.txt` | Permission denied | Original failure reproduced |
| `id` | junior1 belongs to support | Required group membership already present |
| `ls -l /tmp/shared-team.txt` | root:support, 0640 | Group write permission missing |

The investigation isolated the problem to the file's group permission settings.

---

## 7. Root Cause

### Confirmed Immediate Technical Cause

The affected file was owned by `root:support` with permissions of `0640`.

The affected user already belonged to the file's assigned group, but the group permission class provided read access without write access.

As a result, `junior1` could not append content to the file.

### Fault Isolation

| Potential cause | Investigation finding |
|---|---|
| Missing group membership | Not the identified cause |
| Incorrect file group | Not the identified cause |
| Incorrect file owner | No ownership change required |
| Missing group write permission | Confirmed immediate cause |
| Complete server connectivity failure | Inconsistent with the reported access |
| Missing file | File existed and was inspected |

### Underlying Cause

The original incident record does not establish why the group write permission was absent.

Possible investigation areas in a comparable environment include:

- Incorrect initial file permissions.
- Administrative permission changes.
- Application-created file permissions.
- File replacement or restoration.
- File creation settings and umask.

These are supplementary possibilities rather than confirmed causes of INC-002.

---

## 8. Resolution

The required group write permission was restored using:

```bash
sudo chmod g+w /tmp/shared-team.txt
```

### Command Breakdown

| Component | Purpose |
|---|---|
| `sudo` | Execute the authorized administrative operation with elevated privileges. |
| `chmod` | Modify filesystem permission bits. |
| `g` | Select the group permission class. |
| `+` | Add the specified permission. |
| `w` | Specify write permission. |
| `/tmp/shared-team.txt` | Identify the affected file. |

The corrective command requires an appropriately authorized administrative context.

The original incident record does not retain the exact account-switching sequence used to execute the privileged correction.

It establishes the corrective command and subsequent functional verification as `junior1`.

### Permission Transformation

Before resolution:

```text
-rw-r-----
```

```text
0640
```

After resolution:

```text
-rw-rw----
```

```text
0660
```

| Permission class | Before | After |
|---|---|---|
| Owner | rw- | rw- |
| Group | r-- | rw- |
| Other | --- | --- |

```mermaid
flowchart LR
    A["Before: 0640"] --> B["Owner: rw-"]
    A --> C["Group: r--"]
    A --> D["Other: ---"]
    C --> E["chmod g+w"]
    E --> F["Group: rw-"]
    F --> G["After: 0660"]
```

The owner and assigned group remained unchanged.

### Least-Privilege Rationale

The corrective action restored the required write permission through the existing authorized group without expanding the other permission class.

It did not require:

- Changing the file owner.
- Changing the assigned group.
- Adding junior1 to another group.
- Expanding the other permission class.
- Adding execute permission.
- Recursively changing directory permissions.

Eligible members of `support` consequently received group write access under the basic permission model, subject to any additional applicable restrictions.

The change was not exclusive to `junior1`.

This was appropriate for the documented shared-file access requirement.

If access were intended for only one specific user, a different authorized access-control design might be necessary.

### Why Excessive Permissions Were Unnecessary

A permission setting such as:

```text
0777
```

would grant read, write, and execute permission to the owner, group, and other classes.

That would exceed the documented access requirement.

The targeted symbolic permission change preserved the existing owner and other permission bits while adding the required group write permission.

### Extended ACL Considerations

When an extended POSIX ACL exists, the displayed group-class permission bits can represent the ACL mask rather than only the owning group's permissions.

Modifying group-class permission bits may therefore change the ACL mask and affect the effective permissions of named users and group entries.

Applicable ACL entries should be inspected before permission changes in such environments.

No extended ACL configuration or ACL modification was documented during INC-002.

---

## 9. Post-Resolution Verification

The original incident record documents both permission-state verification and functional verification.

### Step 1 — Verify Updated File Permissions

From an authorized account:

```bash
ls -l /tmp/shared-team.txt
```

Documented result, represented as a summarized metadata excerpt:

```text
-rw-rw---- root support /tmp/shared-team.txt
```

The updated permission bits established that:

- The file owner remained root.
- The assigned group remained support.
- The group permission class contained read and write permission.
- Other permission bits remained unchanged.

### Step 2 — Repeat the Original Operation

The original write operation was repeated as `junior1`:

```bash
echo "hello world" >> /tmp/shared-team.txt
```

Documented result:

- The write operation succeeded.

This was the same operation that previously returned a permission-denied error.

Testing as the affected user verified that the correction addressed the original access problem rather than merely allowing a privileged administrator to modify the file.

### Step 3 — Verify Resulting File Content

The file contents were inspected as the affected user:

```bash
cat /tmp/shared-team.txt
```

Documented result:

- The newly appended content appeared in the file.

The complete file contents were not retained in the original incident documentation.

### Before & After Comparison

| Verification area | Before resolution | After resolution |
|---|---|---|
| Affected user | junior1 | junior1 |
| Group membership | support | No change required |
| File owner | root | root |
| Assigned group | support | support |
| Owner permissions | rw- | rw- |
| Group permissions | r-- | rw- |
| Other permissions | --- | --- |
| Numeric permissions | 0640 | 0660 |
| Original append operation | Permission denied | Successful |
| New content verification | Write unsuccessful | New content appeared |

The documented permission change and successful functional retest established that the reported shared-file modification failure was resolved.

---

## 10. File Permissions vs. Directory Permissions

The affected object in this ticket was an existing regular file.

Linux file permissions and directory permissions serve different purposes.

### Regular File Permissions

| Permission | Meaning |
|---|---|
| Read | Read file contents. |
| Write | Modify file contents, subject to applicable restrictions. |
| Execute | Attempt to execute the file as a program or script. |

### Directory Permissions

| Permission | Meaning |
|---|---|
| Read | List directory entry names. |
| Write | Modify directory entries, subject to search permission and other restrictions. |
| Execute | Search or traverse the directory. |

Appending content to an existing file generally requires appropriate write access to that file and search permission through its parent directory path.

Creating, deleting, or renaming directory entries generally requires write and search permissions on the relevant containing directories.

Deletion and renaming may also be affected by the sticky bit and other filesystem restrictions.

The documented INC-002 correction involved file write permission.

It did not require changing the permissions of `/tmp` or another parent directory.

### Shared File vs. Shared Directory Administration

| Administrative objective | Relevant mechanism |
|---|---|
| Modify an existing shared file | Appropriate file write permission |
| Create files in a shared directory | Appropriate directory write and search permissions |
| Inherit the shared directory's group | Directory setgid bit |
| Provide access to a specific user | Appropriate ownership, group design, or ACL |
| Control initial file permission bits | Requested creation mode, umask, and applicable default ACLs |

The foundational Linux permissions exercise involving `/srv/linuxsupport` demonstrated collaborative directory access and group inheritance.

INC-002 involved an existing file assigned to the `support` group.

No setgid configuration or group inheritance modification was required or documented during this ticket.

---

## 11. Temporary Directory Considerations

The affected file was located in:

```text
/tmp/shared-team.txt
```

The `/tmp` directory is commonly configured as a shared temporary directory.

On a typical Linux installation, it may have permissions represented as:

```text
drwxrwxrwt
```

Equivalent numeric permissions:

```text
1777
```

The sticky bit restricts deletion and renaming of directory entries by users who are neither the file owner nor the directory owner, subject to applicable privileges and filesystem behavior.

It does not independently grant or deny permission to modify an existing file's contents.

The exact permissions of `/tmp` were not retained as part of the original INC-002 evidence.

### Supplementary Security Considerations

In a production environment:

- Avoid storing sensitive shared information in an unrestricted temporary location.
- Verify the ownership and type of files before privileged modifications.
- Consider symbolic-link and temporary-file security risks.
- Avoid unsafe privileged operations in attacker-writable directories.
- Use an appropriately controlled shared directory for persistent team data.
- Apply the organization's access-control and retention requirements.

GNU `chmod` normally follows a symbolic link supplied directly as a command-line operand and modifies the permissions of its target.

An unexpected symbolic link in a shared writable directory can therefore introduce security risks during privileged permission changes.

A preliminary metadata inspection alone cannot eliminate race conditions in an attacker-writable directory.

Appropriate administrative procedures should account for the trustworthiness of the path and the identity of the intended file.

These considerations are supplementary guidance.

They do not establish that a symbolic-link attack, race condition, or temporary-file vulnerability occurred during INC-002.

---

## 12. Troubleshooting Decision Tree

```mermaid
flowchart TD
    A["User cannot modify shared file"] --> B["Reproduce as affected user"]
    B --> C{"Permission denied?"}
    C -->|Yes| D["Inspect active user and group credentials"]
    C -->|No| E["Investigate actual reported error"]
    D --> F["Inspect file ownership and permissions"]
    F --> G{"Filesystem UID matches file owner?"}
    G -->|Yes| H["Evaluate owner permissions"]
    G -->|No| I{"Applicable group credentials match file group?"}
    I -->|Yes| J["Evaluate group permissions"]
    I -->|No| K["Evaluate other permissions and authorized access"]
    J --> L{"Required group write permission present?"}
    L -->|No| M["Confirm authorized group write requirement"]
    M --> N["Apply chmod g+w from administrative context"]
    N --> O["Verify file permissions"]
    O --> P["Retest as affected user"]
    P --> Q{"Write succeeds?"}
    Q -->|Yes| R["Verify resulting file content"]
    R --> S["Document resolution"]
    Q -->|No| T["Investigate additional access restrictions"]
    L -->|Yes| T
    H --> U["Determine required authorized correction"]
    K --> U
    U --> P
```

The documented incident followed the group permission branch.

Other branches are supplementary troubleshooting guidance rather than additional faults confirmed during INC-002.

The decision tree illustrates the basic permission model. Extended ACLs and other applicable access-control mechanisms must also be considered when present.

---

## 13. Fast Troubleshooting Reference

### Execution Context

| Operation | Appropriate execution context |
|---|---|
| Reproduce original failure | junior1 |
| Inspect active user and group credentials | junior1 |
| Inspect file metadata | Authorized account |
| Apply privileged permission correction | Authorized administrative account |
| Repeat original append operation | junior1 |
| Verify resulting file content | junior1 |

The original incident record does not retain the complete administrative account-switching sequence.

The following command groups are organized by their required execution context rather than presented as a single uninterrupted shell session.

### Reproduce the Reported Failure

Switch to the affected user:

```bash
su - junior1
```

From the affected user's context:

```bash
echo "hello world" >> /tmp/shared-team.txt
```

### Inspect Identity and Permissions

From the affected user's context:

```bash
id
```

Inspect the file metadata from an authorized account:

```bash
ls -l /tmp/shared-team.txt
```

Determine:

- The affected user's identity.
- The user's active group memberships.
- The file owner.
- The assigned file group.
- The applicable permission class.
- Whether the required permission is missing.

### Apply the Targeted Correction

From an authorized administrative context:

```bash
sudo chmod g+w /tmp/shared-team.txt
```

### Verify the Corrected Permissions

From an authorized account:

```bash
ls -l /tmp/shared-team.txt
```

### Verify Functionality

From the affected user's context:

```bash
echo "hello world" >> /tmp/shared-team.txt
cat /tmp/shared-team.txt
```

The corrective command is specific to the documented access requirement.

Do not grant group write permission to another file without verifying its ownership, group membership, intended access policy, file identity, and authorization requirements.

---

## 14. Supplementary Diagnostic Commands

The following commands provide additional investigation options for comparable Linux permission incidents.

They are supplementary references and are not presented as additional commands confirmed as executed during INC-002.

### Verify Current User Identity

```bash
whoami
id
```

These commands help identify the current user and applicable user and group credentials.

### Inspect Configured Account Identity

```bash
id junior1
getent group support
```

These commands help inspect account and group information through the system's configured identity sources.

Configured account membership and the active group credentials of an existing process or login session may differ after membership changes.

A new login session may be required for newly assigned group membership to become effective.

The member list returned by `getent group` should not be treated as a complete representation of every user's active group credentials or primary group membership.

### Inspect Detailed File Metadata

```bash
stat /tmp/shared-team.txt
```

Displays detailed file metadata, including ownership, permission bits, and timestamps.

A concise metadata inspection example is:

```bash
stat -c '%A %a %U %G %n' /tmp/shared-team.txt
```

| Format | Information |
|---|---|
| `%A` | Symbolic access permissions |
| `%a` | Numeric permission bits |
| `%U` | Owner name |
| `%G` | Group name |
| `%n` | File name |

### Inspect Parent Directory Permissions

```bash
ls -ld /tmp
```

Displays metadata for the directory itself.

To inspect the components of the affected path:

```bash
namei -l /tmp/shared-team.txt
```

This can help identify directory traversal restrictions and symbolic links along the path.

These inspections do not independently eliminate race conditions in an attacker-writable directory.

### Inspect POSIX Access Control Lists

```bash
getfacl /tmp/shared-team.txt
```

Displays access-control information, including basic permissions and applicable extended POSIX ACL entries.

When an extended access ACL exists:

- The ACL mask limits effective permissions for named user entries, the owning group entry, and named group entries.
- The displayed group-class permission bits represent the ACL mask.
- Modifying group-class permission bits with `chmod` may modify that mask.

The owner and other ACL entries are not restricted by the ACL mask.

The basic permission bits alone may therefore be insufficient to explain access in every environment.

The availability of `getfacl` depends on the installed tools.

### Inspect Filesystem Attributes

```bash
lsattr /tmp/shared-team.txt
```

Displays supported filesystem attributes.

Attributes such as immutable or append-only may affect permitted modifications independently of ordinary permission bits.

Filesystem support for these attributes varies.

### Inspect Filesystem Mount Configuration

```bash
findmnt --target /tmp/shared-team.txt
```

Identifies the filesystem containing the specified path and provides relevant mount information.

A read-only filesystem can prevent writes even when ordinary file permission bits appear appropriate.

### Preliminary Write-Access Check

From the affected user's context:

```bash
test -w /tmp/shared-team.txt && echo "Writable"
```

This provides a preliminary write-access check.

It does not replace reproducing the actual application or user operation because additional restrictions, filesystem conditions, or changes in execution context may affect the final result.

---

## 15. Confidentiality, Integrity & Availability

### Confidentiality

The correction preserved the existing other permission class:

```text
---
```

No additional access was granted through that class.

The documented operation did not require exposing credentials or unrelated file contents.

Before publishing additional evidence, review it for:

- Passwords and credentials.
- Sensitive shared-file contents.
- Personal or organizational identifiers.
- Unrelated account information.
- Sensitive filesystem paths.

### Integrity

The incident demonstrates the importance of maintaining appropriate file modification privileges.

The correction restored write access through the intended group rather than granting unrestricted permissions.

The documented remediation preserved:

- Existing file ownership.
- Existing group assignment.
- Owner permission bits.
- Other permission bits.

Because group write access permits eligible group members to modify the file, the correction must align with the intended authorization policy.

The successful append operation and content inspection provided functional verification of the corrected access.

### Availability

The affected user could access the server but could not perform the required file modification.

Restoring the missing group write permission recovered the documented operation.

This demonstrates that a system can remain available at the network and operating-system levels while an authorization problem prevents a particular user operation.

### Supplementary Change & Rollback Considerations

Before modifying permissions in a comparable environment:

- Verify the intended access-control policy.
- Record the original file ownership and permission bits.
- Confirm the identity and trustworthiness of the affected file and path.
- Inspect additional ACLs or filesystem restrictions when applicable.
- Determine which users will receive the modified access.
- Prepare an appropriate rollback procedure.

For the documented basic permission state, an illustrative reversal of the added group write permission would be:

```bash
sudo chmod g-w /tmp/shared-team.txt
```

This would remove group-class write permission.

Such a reversal should only be performed when authorized and after confirming that the current access requirements and file state have not changed.

If extended ACLs exist, restoring the original access-control state may require additional ACL-specific restoration rather than simply reversing one permission bit.

No rollback operation was documented as performed during INC-002.

---

## 16. Technical Skills, Professional Relevance & Certification Connections

### Technical Skills Demonstrated

| Technical area | Demonstrated skill |
|---|---|
| Linux user administration | Switching to the affected user |
| Identity verification | Inspecting active user and group credentials |
| Group administration | Determining whether required membership already exists |
| Filesystem administration | Inspecting file ownership and permission bits |
| Access-control analysis | Identifying the applicable permission class |
| Linux permissions | Interpreting symbolic and numeric permissions |
| Least-privilege remediation | Adding only the required group write permission |
| Functional verification | Repeating the original operation as the affected user |
| Incident documentation | Recording the symptom, evidence, cause, correction, and result |
| Security awareness | Avoiding excessive permissions and unnecessary ownership changes |

### Professional Relevance

This ticket demonstrates practical troubleshooting skills relevant to:

- Technical support engineers.
- Linux support engineers.
- Network Operations Center technicians and analysts.
- Application support analysts.
- Infrastructure support technicians.
- Entry-level system administrators.

The investigation demonstrates how to distinguish an authorization failure from a connectivity failure and resolve the issue without unnecessarily changing unrelated access-control settings.

### CompTIA A+

The investigation applied a structured troubleshooting process:

- Reproduce the reported symptom.
- Collect diagnostic evidence.
- Identify the affected component.
- Determine the immediate technical cause.
- Implement a targeted correction.
- Verify functionality from the affected user's perspective.

### CompTIA Network+

The reported server access helped distinguish the shared-file authorization problem from a complete network connectivity failure.

The incident reinforces the importance of separating network reachability from operating-system and application-level access requirements.

No additional network connectivity test was documented during this ticket.

### CompTIA Security+

This ticket has a strong connection to access control and least privilege.

Relevant concepts include:

- Discretionary access control.
- User and group permissions.
- Authorization.
- Least privilege.
- Appropriate modification privileges.
- Avoidance of excessive permissions.
- Configuration integrity.

The correction restored the required permission through the existing authorized group without expanding the other permission class.

The incident was an access-control configuration problem, not a confirmed cybersecurity attack.

### Linux Administration

Practical Linux administration skills include:

```bash
su
id
ls -l
chmod
echo
cat
```

The investigation also applied knowledge of shell redirection, user security contexts, group membership, and the Linux owner, group, and other permission model.

---

## 17. Interview-Quality Response

I independently investigated a shared-file permission failure on an Ubuntu Server virtual machine.

The affected user, junior1, could access the server but could not modify the team's shared file.

I first switched to the affected user and reproduced the issue, confirming a permission-denied error.

I then used the id command to verify the user's identity and group memberships and inspected the file's ownership and permissions using ls -l.

The file was owned by root:support, and junior1 already belonged to the support group. However, the group permission class provided read access without write access.

That isolated the immediate problem to missing group write permission rather than incorrect ownership or missing group membership.

I restored the required permission using chmod g+w, changing the file permissions from 0640 to 0660 without modifying its ownership or expanding the other permission class.

This restored the required write access through the existing authorized group.

I then repeated the original append operation as junior1 and inspected the file contents to verify that the new entry appeared.

This resolved the original issue while preserving the intended access-control structure and following the principle of least privilege.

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

**Ticket #002 — Shared File Permission Failure**

Completion date:

**August 31, 2026**

### Documented Practical Evidence

The original incident record retains:

- The reported shared-file modification failure.
- The affected user and file path.
- The troubleshooting methodology.
- The affected user's login context.
- The permission-denied error.
- Confirmed support group membership.
- Original root:support ownership.
- Original symbolic permissions of -rw-r-----.
- Identification of missing group write permission.
- The exact corrective command.
- Corrected symbolic permissions of -rw-rw----.
- Successful modification as junior1.
- Verification that the new content appeared.
- A troubleshooting decision tree.
- A fast troubleshooting sequence.
- An interview-quality explanation.
- Certification connections.
- The principal troubleshooting lesson.

### Evidence Attribution

The incident-specific diagnostic commands and results are derived from the original independent troubleshooting ticket documentation.

The numeric permission values of 0640 and 0660 are derived from the documented symbolic permission bits.

The original document records summarized diagnostic results rather than complete terminal transcripts for every command.

Conceptual diagrams, expanded permission explanations, supplementary diagnostic commands, ACL considerations, and operational recommendations provide additional technical context.

They are not presented as separately retained original terminal output or additional actions performed during the incident.

---

## 19. Final Incident Assessment

### Incident Scope & Limitations

The original incident establishes successful independent investigation and resolution of a Linux shared-file permission failure.

The retained evidence does not establish:

- Why the original group write permission was absent.
- Exact numerical UID or GID values for the affected user.
- The complete original id command output.
- The complete original ls -l command output.
- The exact administrative account-switching sequence.
- The complete contents of the affected file.
- Separate functional testing by every member of the support group.
- POSIX ACL inspection or modification.
- File ownership modification.
- Group membership modification.
- Directory permission modification.
- Setgid configuration.
- Production infrastructure administration.
- A confirmed cybersecurity incident.

These limitations preserve the distinction between demonstrated troubleshooting results and supplementary technical knowledge.

### Key Lesson

A user's UID does not need to match the file's GID.

Under the basic Linux permission model, group-class access depends on whether the process's filesystem GID or supplementary group credentials match the file's assigned group, provided the owner class does not apply.

Configured account membership and active process credentials are related but distinct.

The applicable permission class must also contain the required permission.

Group membership alone does not guarantee write access.

In this incident, junior1 already belonged to support, but the file's group permission class lacked write access.

The appropriate correction was therefore to restore the missing permission rather than modify ownership or group membership.

### Final Incident Status

**Status: Resolved — successful shared-file modification verified.**

| Resolution objective | Result |
|---|---|
| Reproduce original permission failure | Completed |
| Verify affected user identity | Completed |
| Verify required group membership | Completed |
| Inspect file ownership and permissions | Completed |
| Identify immediate technical cause | Completed |
| Restore required group write permission | Completed |
| Preserve file ownership | Verified |
| Verify corrected permission bits | Completed |
| Retest original operation as junior1 | Successful |
| Verify newly appended content | Successful |
| Identify underlying event responsible for original permissions | Not established |

This independently completed troubleshooting ticket demonstrates successful Linux access-control fault isolation, targeted least-privilege remediation, and functional verification from the affected user's perspective.

---

## Related Documentation

- [Project Overview](../../README.md)
- [Users, Groups & Permissions](../../02-system-administration/users-groups-and-permissions.md)
- [Package & File Management](../../02-system-administration/package-and-file-management.md)
- [Storage & Filesystem Management](../../02-system-administration/storage-and-filesystem-management.md)
- [SSH Configuration & Troubleshooting](../../03-remote-administration/ssh-configuration-and-troubleshooting.md)
- [Troubleshooting Portfolio](../README.md)
- [Guided Practice Scenarios](../guided-practice/README.md)
- [INC-001 — External Network Connectivity Failure](INC-001-external-connectivity-failure.md)
- [Linux Command Reference](../../documentation/command-reference.md)
- [Linux Troubleshooting Methodology](../../documentation/troubleshooting-methodology.md)
