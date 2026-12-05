# Linux Package & File Management

## Overview

A hands-on Linux system administration exercise focused on
Ubuntu package management, filesystem navigation, file and
directory operations, and configuration backup practices.

The package-management exercise used the `tree` utility
to demonstrate a basic software installation and removal
lifecycle, including package discovery, metadata inspection,
installation, functional verification, removal, and
dependency cleanup assessment.

A dedicated practice directory was established to support
file administration, configuration backup, log analysis,
and scheduled-task exercises.

The completed activities emphasized controlled administrative
changes and verification of the resulting system state.

## Administration Objectives

- Determine whether a software package is installed.
- Search available APT package information.
- Inspect package metadata before installation.
- Install and verify software packages.
- Perform functional testing of installed utilities.
- Remove software and verify executable availability.
- Preview automatic dependency cleanup.
- Distinguish package removal, purging, and autoremove.
- Navigate absolute and relative filesystem paths.
- Create and organize files and directories.
- Create and organize configuration backup copies.
- Perform recursive directory copying.
- Perform controlled file and directory removal.
- Recognize package-management and file-operation risks.

## Lab Environment

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 |
| Virtualization platform | Oracle VirtualBox 7.2.14 |
| Virtual machine name | Ubuntu-Server01 |
| Linux hostname | `ubuntu-server01` |
| Guest operating system | Ubuntu Server 24.04 LTS |
| Administrative account | `labadmin` |
| Package-management system | APT and dpkg |
| Test package | `tree` |
| Shared directory | `/srv/linuxsupport` |
| Practice directory | `/home/labadmin/support-lab` |
| Exercise classification | Guided system administration |

## Technologies & Tools

| Technology or Tool | Application |
|---|---|
| Ubuntu Server | Linux administration |
| APT | Package discovery and management |
| dpkg | Local package database inspection |
| `tree` | Hierarchical directory visualization |
| `mkdir` | Directory creation |
| `touch` | File creation and timestamp updates |
| `cd` | Working directory navigation |
| `pwd` | Working directory identification |
| `cp` | File and directory copying |
| `mv` | File renaming and relocation |
| `rm` | File removal |
| `rmdir` | Empty directory removal |

## Ubuntu Package Management

### APT & dpkg

Ubuntu uses Debian-based package-management tools
to install, maintain, and remove software.

APT provides higher-level package-management
functionality, including package discovery,
dependency resolution, and installation from
configured package sources.

The `dpkg` utility provides lower-level Debian
package-management functionality and access to
local package database information.

| Utility | Role in This Exercise |
|---|---|
| APT | Search, inspect, install, remove and preview cleanup |
| dpkg | Inspect recorded package installation state |
| `tree` executable | Verify executable availability and functionality |

Available package information does not independently
establish that a package is installed.

An installed package database entry does not
independently establish that the associated executable
functions correctly or that every package-managed
file retains its expected integrity.

The exercise therefore incorporated package database
inspection, executable verification, and functional
testing.

## Package Management Lifecycle

```mermaid
flowchart TD
    A["Check Existing Package State"]
    B["Search Available Package Information"]
    C["Inspect Package Metadata"]
    D["Install Package"]
    E["Verify Package State and Executable"]
    F["Perform Functional Test"]
    G["Remove Package"]
    H["Verify Executable Removal"]
    I["Preview Dependency Cleanup"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
```

The diagram reconstructs the documented package
installation and removal sequence.

The final dependency cleanup stage was a simulation,
not an actual dependency-removal operation.

## Package Discovery & Inspection

### Step 1 — Check Existing Package State

The following commands were executed:

```bash
dpkg -l tree
tree --version
```

The first command inspected local package database
information for `tree`.

The second attempted to invoke the utility and
display its version.

The original documentation records that the utility
was not initially available.

The complete initial package database output and
executable error message are not retained.

| Command | Diagnostic Purpose |
|---|---|
| `dpkg -l tree` | Inspect recorded package state |
| `tree --version` | Test executable invocation |

A package can have a database entry without being
fully installed.

An executable can also exist outside the package
manager's control, such as through a manual
installation.

These commands provide complementary evidence
rather than interchangeable verification results.

### Step 2 — Search Available Package Information

The following command was executed:

```bash
apt search '^tree$'
```

The command searched locally available APT package
information using an anchored regular expression.

| Expression | Meaning |
|---|---|
| `^` | Beginning of the matching text |
| `tree` | Required matching text |
| `$` | End of the matching text |

The anchors restrict the expression to matching
the text `tree` in its entirety.

APT search can search package names and descriptions.
The expression narrows the search but should not
be interpreted as an exclusively package-name-based
lookup mechanism.

The original documentation confirms that the
intended package was found.

The complete search output is not retained.

### Step 3 — Inspect Package Metadata

The following command was executed:

```bash
apt show tree
```

The command displays available metadata for the
specified package.

Depending on the available package information,
output can include:

- Package name and version.
- Package description.
- Architecture.
- Dependencies.
- Installed size.
- Download size.
- Package source information.

The package metadata was inspected before installation.

The exact package version, dependency list, download
size, and complete metadata output are not retained.

This established the importance of inspecting
software before modifying the system.

## Package Installation & Verification

### Step 4 — Install the Package

The following command was executed:

```bash
sudo apt install tree
```

APT was used to install the `tree` package.

The `sudo` command provided the elevated privileges
required for the package-management operation.

APT evaluates package dependencies and determines
the actions required for the requested installation.

Depending on the system state, an installation
can involve:

- Downloading package files.
- Installing required dependencies.
- Unpacking package contents.
- Executing package configuration procedures.
- Processing package-related triggers.

Proposed installations, upgrades, removals, and
dependency changes should be reviewed before
confirming a package transaction.

The original documentation confirms successful
installation of `tree`.

The complete transaction output and any additional
dependencies installed are not retained.

No specific dependency installation is assumed.

### Step 5 — Verify Package Installation

Following installation, the following commands
were executed again:

```bash
dpkg -l tree
tree --version
```

The package database displayed the documented
status indicator:

```text
ii
```

The indicator represents the first two package
status columns.

| Position | Value | Meaning |
|---|---|---|
| First | `i` | Desired action: Install |
| Second | `i` | Current status: Installed |

The third status column represents an error flag
when applicable.

The `ii` indicator establishes the recorded
installation state.

It does not independently verify the integrity
of every package-managed file or establish
successful application functionality.

The `tree --version` command verified that the
resolved executable could run and report version
information.

Executable invocation does not independently prove
that the executable belongs to the expected
installed package.

The exact installed version and complete package
database entry are not retained.

### Step 6 — Perform Functional Testing

The following command was executed:

```bash
tree /srv/linuxsupport
```

The utility was tested against the shared directory
established during the user and permissions
administration exercise.

The `tree` utility displays accessible file and
directory relationships in a hierarchical format.

The original documentation records that the
directory hierarchy was displayed successfully.

The complete directory listing is not retained.

No reconstructed listing is presented as original
terminal output.

### Installation Verification Layers

| Verification Layer | Command | Documented Result |
|---|---|---|
| Package database | `dpkg -l tree` | Installed status `ii` |
| Executable invocation | `tree --version` | Successful |
| Functional testing | `tree /srv/linuxsupport` | Successful |

The exercise established three complementary
verification layers.

The package database confirmed recorded installation
state, the version command confirmed executable
invocation, and the directory test confirmed
the utility's intended functionality within the
tested environment.

This approach provides stronger evidence than
relying solely on the installation command.

## Package Removal & Cleanup

### Step 7 — Remove the Package

The following command was executed:

```bash
sudo apt remove tree
```

APT was used to remove the installed utility.

Package removal generally removes installed
package files while retaining package-managed
configuration files where applicable.

APT can also propose removal of additional
packages whose dependency requirements would
no longer be satisfied.

The proposed transaction should therefore be
reviewed before confirmation.

The exact files removed and any remaining
configuration files are not retained.

The exercise does not establish that `tree`
had package-managed configuration files
remaining after removal.

### Step 8 — Verify Package Removal

Following removal, the original documentation
records that the executable was no longer
available.

The exact post-removal verification command
and complete terminal output are not retained.

The documented result establishes that executable
availability was checked following removal.

It does not independently establish that every
package-related file, configuration file, or
dependency was removed.

No post-removal package database status code
is reconstructed.

### Step 9 — Preview Dependency Cleanup

The following command was executed:

```bash
sudo apt autoremove --dry-run
```

The command simulated removal of automatically
installed packages that APT considered no longer
required.

The `--dry-run` option requested a simulation
rather than execution of the proposed package
transaction.

This allowed the proposed cleanup to be reviewed
without carrying out package removal.

Simulation results reflect the package information,
configuration, and system state available at
the time of execution.

They do not guarantee that a later transaction
will produce identical results if the system
state changes.

Simulations performed without sufficient privileges
can also have limited access to relevant
configuration or package-management information.

The original exercise used `sudo` for the
cleanup simulation.

The exact list of proposed removals is not
retained.

No actual dependency removal is claimed.

## Package Removal vs. Purging vs. Autoremove

| Operation | Purpose | Lab Classification |
|---|---|---|
| `apt remove` | Remove installed packages | Executed |
| `apt purge` | Remove packages and package-managed configuration | Studied |
| `apt autoremove` | Remove automatically installed packages no longer required | Studied |
| `apt autoremove --dry-run` | Preview automatic package removal | Executed |

### Package Removal

Package removal generally removes installed
software files while retaining package-managed
configuration files where applicable.

The package database may retain information
about residual configuration.

### Package Purging

Package purging removes the package and its
package-managed configuration files.

Package-specific maintainer scripts can also
perform additional cleanup during purging.

However, purging does not necessarily remove
every file generated by the software.

User-generated files, application data, home
directory configuration, and other files outside
package-management control can remain.

Package purging was studied but not executed
during the documented exercise.

### Automatic Dependency Cleanup

APT tracks packages marked as automatically
installed.

Automatically installed packages that are no
longer required according to APT's dependency
tracking can become candidates for automatic
removal.

Such packages may still be useful to administrators
or applications outside the tracked dependency
relationships.

Proposed automatic removals should therefore
be reviewed before execution.

Purging and automatic dependency cleanup address
different aspects of software removal.

Neither operation independently guarantees that
every application-related file or unnecessary
package has been removed.

## File & Directory Administration

### Practice Environment Creation

A dedicated practice environment was established
for file operations, configuration backup,
log investigation, and scheduled-task exercises.

The following command was executed:

```bash
mkdir -p ~/support-lab/logs
```

The `mkdir` utility creates directories.

The `-p` option creates missing parent directories
as required and allows existing directories in
the specified path without treating their
existence as an error.

The following commands were then executed:

```bash
cd ~/support-lab
pwd
```

The `cd` command changed the current shell's
working directory.

The `pwd` command displayed the working directory.

The documented resulting location was:

```text
/home/labadmin/support-lab
```

This established the working directory used
for subsequent relative-path file operations.

### File Creation

The following commands were executed:

```bash
touch server.conf
touch notes.txt
touch logs/application.log
```

The `touch` utility creates an empty file when
the specified file does not exist and the
operation is permitted.

For an existing file, `touch` normally updates
its access and modification timestamps without
truncating or otherwise changing its contents.

Timestamp changes depend on the supplied options,
filesystem behavior, and applicable permissions.

| File | Intended Role |
|---|---|
| `server.conf` | Simulated configuration file |
| `notes.txt` | Practice notes file |
| `logs/application.log` | Simulated application log |

The original documentation records recursive
inspection of the resulting directory structure.

The exact recursive inspection command is not
retained in this section.

Because `tree` had previously been removed,
its use is not assumed for this inspection.

### Initial Practice Directory Structure

```text
support-lab/
├── server.conf
├── notes.txt
└── logs/
    └── application.log
```

The structure reconstructs the relevant documented
file relationships rather than presenting
verbatim terminal output.

The practice environment provided a dedicated
location for subsequent exercises without
requiring modification of active system or
application configuration files.

## Linux Path Recognition

The exercise reinforced the distinction between
absolute paths, relative paths, and commonly
used shell path expressions.

| Expression | Meaning |
|---|---|
| `/` | Filesystem root |
| `~` | Home directory through shell expansion |
| `.` | Current directory |
| `..` | Parent directory |

An absolute path begins at the filesystem root
and does not depend on the current working
directory for its starting point.

A relative path is interpreted from the relevant
working directory.

For the documented `labadmin` account, the
following expressions identify the same practice
directory in the appropriate shell context:

```text
~/support-lab
/home/labadmin/support-lab
```

The tilde expression is expanded by compatible
shells under appropriate conditions.

It is not a literal directory name or a universal
expansion performed by every application.

While operating within `/home/labadmin/support-lab`,
the following relative path:

```text
logs/application.log
```

identifies:

```text
/home/labadmin/support-lab/logs/application.log
```

Path interpretation is particularly important
when commands are executed through scripts,
scheduled tasks, or service environments.

Later cron exercises used explicit paths to
avoid unnecessary dependence on the interactive
shell's working directory.

## Configuration Backup & File Operations

### Exercise Purpose

The configuration backup exercise introduced
basic file-copying and organization practices
before potentially disruptive configuration
changes.

The exercise used `server.conf`, a simulated
configuration file located within the dedicated
practice directory.

It was not an active operating system or
application configuration file.

The documented activities established backup
creation and organization rather than a complete
backup and recovery procedure.

### Step 1 — Create a Configuration Backup

The following command was executed:

```bash
cp server.conf server.conf.bak
```

The `cp` utility copies files or directories.

The command created a separate copy of the
simulated configuration file using the filename
`server.conf.bak`.

The source file was not targeted for removal.

This demonstrated basic configuration backup
creation before a potential modification.

No checksum comparison, complete metadata
comparison, or restoration test is documented.

### Step 2 — Rename the Backup

The following command was executed:

```bash
mv server.conf.bak server.conf.backup
```

The `mv` utility can rename files or move them
to another filesystem location.

In this operation, the backup file was renamed
within the same directory.

The resulting filename was `server.conf.backup`.

### Step 3 — Create a Configuration Directory

The following command was executed:

```bash
mkdir configs
```

The command created a directory named `configs`
within the practice environment.

The directory was intended to organize the
configuration backup copy.

### Step 4 — Relocate the Backup

The following command was executed:

```bash
mv server.conf.backup configs/
```

The command moved the renamed backup into
the configuration directory.

The resulting backup path was:

```text
configs/server.conf.backup
```

The original `server.conf` was not targeted
by the rename or relocation operations.

### File Copying & Relocation Considerations

| Command | General Behavior |
|---|---|
| `cp` | Creates or updates a destination copy |
| `mv` | Renames or relocates a filesystem object |

Both commands can overwrite existing destination
files under applicable conditions.

The resulting behavior depends on the source,
destination, existing filesystem objects,
permissions, and supplied options.

Within the same filesystem, `mv` can generally
perform a rename operation.

Across filesystem boundaries, `mv` can require
copying the source and subsequently removing
it after successful copying.

Administrators should verify the intended source,
destination, and existing files before executing
important file operations.

## Recursive Directory Copying

### Step 5 — Copy the Configuration Directory

The following command was executed:

```bash
cp -r configs configs-backup
```

The `-r` option requests recursive copying of
the source directory and its contents.

The documented operation created a separate
copy of the configuration directory.

The copied backup file was located at:

```text
configs-backup/server.conf.backup
```

The exact behavior of recursive copying depends
in part on whether the destination already
exists and on its type.

For example, copying a directory into an
existing directory can produce a different
resulting hierarchy than copying it to a
previously nonexistent destination.

The documented exercise established a separate
copied configuration directory.

### Reconstructed Directory Structure

```text
support-lab/
├── server.conf
├── notes.txt
├── logs/
│   └── application.log
├── configs/
│   └── server.conf.backup
└── configs-backup/
    └── server.conf.backup
```

The structure reconstructs the relevant documented
file relationships following the backup organization
and recursive copying operations.

It is not a complete filesystem listing.

Additional files associated with other exercises
are not represented.

### Recursive Copy vs. Backup Preservation

Recursive copying does not automatically establish
complete preservation of filesystem metadata.

Depending on the command options and filesystem
capabilities, copied files may differ in:

- Ownership.
- Permission attributes.
- Timestamps.
- Access control lists.
- Extended attributes.
- Hard-link relationships.

The documented exercise used `cp -r` to
demonstrate directory copying.

It did not establish a complete metadata-preserving
backup procedure.

## Controlled File & Directory Removal

### Step 6 — Remove the Copied File

The following command was executed:

```bash
rm configs-backup/server.conf.backup
```

The command removed the backup file contained
within the copied configuration directory.

The operation targeted the copied file rather
than the original configuration file or the
backup retained within `configs/`.

For ordinary file removal, `rm` unlinks the
specified directory entry.

The underlying data can remain accessible
through other hard links or open references.

Storage reclamation depends on the remaining
links, references, and filesystem behavior.

Ordinary file removal does not provide a
guaranteed secure-erasure mechanism.

### Step 7 — Remove the Empty Directory

The following command was executed:

```bash
rmdir configs-backup
```

The `rmdir` utility removes empty directories.

The documented command removed the copied
configuration directory after its contained
file had been removed.

Unlike recursive removal, `rmdir` normally
fails when the specified directory is not empty.

This provides a useful safeguard when the
intended target should contain no remaining
files.

### Expected Resulting Directory Structure

```text
support-lab/
├── server.conf
├── notes.txt
├── logs/
│   └── application.log
└── configs/
    └── server.conf.backup
```

The original configuration file and the backup
within `configs/` were not targeted by the
documented removal commands.

The diagram represents the expected relevant
directory structure following successful
completion of the documented operations.

A complete post-cleanup directory listing
and independent content-integrity verification
are not retained.

The expected preservation of the original
configuration and retained backup should not
be interpreted as a separately documented
final integrity test.

### File Removal Command Comparison

| Command | Purpose | Lab Classification |
|---|---|---|
| `rm file` | Remove a specified file | Executed |
| `rmdir directory` | Remove an empty directory | Executed |
| `rm -r directory` | Recursively remove a directory and its contents | Studied |
| `rm -i file` | Prompt before removal | Studied |

The original exercise discussed recursive
and interactive removal.

Neither `rm -r` nor `rm -i` is documented
as an executed operation within this exercise.

The completed cleanup procedure used targeted
file removal followed by empty directory
removal.

## Configuration Change & Recovery Methodology

The original documentation emphasized creating
a backup before making potentially disruptive
configuration changes.

The following diagram represents supplementary
configuration change and recovery methodology.

```mermaid
flowchart TD
    A["Identify Required Configuration Change"]
    B["Inspect Current Configuration"]
    C["Create and Verify Backup"]
    D["Apply Authorized Change"]
    E["Validate Configuration and Functionality"]
    F{"Change Successful?"}
    G["Verify Final Operational State"]
    H["Restore Known-Good Configuration"]
    I["Verify Recovery"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F -->|Yes| G
    F -->|No| H
    H --> I
```

A backup should be created and appropriately
verified before modifying important configuration
files.

Following a change, configuration validity and
application functionality should be evaluated.

If the change fails, an appropriate rollback
procedure may be required.

Restoring a configuration file does not
automatically establish successful recovery.

The affected application or service must also
be evaluated following restoration.

A local configuration copy can provide a useful
rollback option for certain administrative
changes.

However, a copy stored on the same filesystem
does not provide protection against loss or
failure of that filesystem.

The documented exercise demonstrated basic
backup creation, renaming, relocation, and
recursive copying.

No actual service configuration modification,
rollback execution, or service recovery is
claimed.

## Supplementary Package Diagnostics

The following commands provide additional
package administration and troubleshooting
options.

They are supplementary examples rather than
additional procedures confirmed during the
primary package-management exercise.

### Refresh Available Package Information

```bash
sudo apt update
```

The command refreshes locally available package
indexes from configured package sources.

Refreshing package indexes does not itself
upgrade installed software.

The command can help investigate outdated
package information or package discovery
problems.

Its successful execution depends on factors
including repository availability, network
connectivity, and repository authentication.

The original package-management section does
not document this command as part of the
`tree` installation sequence.

### Inspect Installed & Candidate Versions

```bash
apt-cache policy tree
```

The command displays package version and
selection information.

Depending on the available package information,
output can include:

- Installed version.
- Candidate version.
- Available package versions.
- Package source priorities.

The candidate version represents the version
APT would normally select according to its
current package policy.

This can help distinguish available package
versions from the installed version.

### Inspect Detailed Package Status

```bash
dpkg -s tree
```

The command displays detailed local package
status information when an applicable package
database entry exists.

Relevant information can include package status,
version, architecture, and description.

It provides additional context beyond the
abbreviated status displayed by `dpkg -l`.

### Inspect Package-Managed Files

```bash
dpkg -L tree
```

The command lists files recorded in the local
package database for the specified package.

It can help identify package-managed executable
paths and other recorded package files.

The listing does not independently establish
that every recorded file still exists or
retains its expected contents.

It also does not necessarily include every
file generated by the application after
installation.

### Identify Executable Resolution

```bash
command -v tree
```

The command identifies how the current shell
resolves the specified command.

For an ordinary external executable, it can
display the resolved executable path.

Resolution depends on the current shell
environment.

The command does not independently establish
package ownership, file integrity, or successful
application functionality.

### Inspect Package Transaction History

```bash
sudo less /var/log/apt/history.log
sudo less /var/log/dpkg.log
```

APT transaction history can provide information
about package installation, upgrade, and
removal operations.

The dpkg log can provide additional package
state-transition information.

Log availability depends on system configuration,
retention, rotation, and access permissions.

Older records may exist in rotated or compressed
log files.

Package transaction logs should be reviewed
before public disclosure because they can
contain software inventory, version information,
command-line arguments, or other internal
administrative details.

No package transaction log investigation is
claimed as an executed activity in the
primary package-management exercise.

### Preview a Package Installation

```bash
apt install --dry-run tree
```

The command simulates the proposed installation
operation.

A simulation can help identify anticipated
package installations, removals, upgrades,
or dependency changes before execution.

The result reflects the system state and
configuration visible to the simulation.

A non-root simulation may have limited access
to relevant configuration information.

Simulation results do not guarantee that a
later transaction will produce identical
results.

The original exercise performed a dependency
cleanup simulation rather than an installation
simulation.

## Supplementary File Diagnostics

The following commands provide additional
verification options for file administration.

They are not presented as additional completed
procedures in the original file-operation
exercise.

The examples assume that the shell is operating
within the documented practice directory and
that the referenced files still exist.

### Inspect File & Directory Details

```bash
ls -la
ls -ld configs
ls -l configs/server.conf.backup
```

These commands can help inspect directory
contents, ownership, permissions, file types,
and other basic file information.

| Option | Purpose |
|---|---|
| `-l` | Display detailed listing information |
| `-a` | Include hidden directory entries |
| `-d` | Inspect the directory itself |

These checks can help verify the intended
source and destination before file operations.

### Inspect File Metadata

```bash
stat server.conf
stat configs/server.conf.backup
```

The `stat` utility displays detailed filesystem
metadata.

Depending on the filesystem and output format,
information can include:

- File size.
- Ownership.
- Permission mode.
- Inode number.
- Hard-link count.
- Access timestamp.
- Modification timestamp.
- Metadata change timestamp.

Metadata inspection can help identify differences
between an original file and a copied file.

Matching file sizes alone do not establish
identical file contents.

### Verify File Content Equality

```bash
cmp server.conf configs/server.conf.backup
```

The `cmp` utility compares files byte by byte.

GNU `cmp` normally uses the following exit
statuses:

| Exit Status | Meaning |
|---|---|
| `0` | No differences found |
| `1` | Files differ |
| `2` | An operational problem occurred |

When files are identical, the default command
normally produces no output.

The command's exit status should also be
evaluated rather than relying solely on the
absence of displayed output.

The comparison establishes file-content equality
at the time of inspection rather than complete
metadata equality.

No such comparison is documented in the
original backup exercise.

### Compare Configuration Text

```bash
diff -u server.conf configs/server.conf.backup
```

The command compares the two files and
displays differences using unified diff format.

GNU `diff` normally uses the following exit
statuses:

| Exit Status | Meaning |
|---|---|
| `0` | No differences found |
| `1` | Differences found |
| `2` | An operational problem occurred |

This can help identify configuration changes
between an original file and a backup copy.

The absence of displayed differences should
be interpreted alongside the command's exit
status.

Matching file contents do not establish that
ownership, permissions, or other metadata
are identical.

Configuration comparison output may expose
sensitive file contents and should be reviewed
before publication.

### Verify File Content with Hashes

```bash
sha256sum server.conf configs/server.conf.backup
```

The command calculates SHA-256 digests for
the specified files.

Matching digests provide strong evidence that
the file contents are identical at the time
of inspection.

Matching hashes do not independently establish:

- Authenticity of the original file.
- Ownership or permission equality.
- Timestamp or metadata preservation.
- Application configuration validity.
- Backup recoverability.

Authenticity verification requires an appropriate
trusted reference or authentication mechanism.

No checksum verification was documented
during the original file-copying exercise.

### Metadata-Preserving Copy Considerations

```bash
cp -a server.conf server.conf.archive
```

The GNU `cp -a` option requests archive-mode
copying.

Archive mode includes recursive copying where
applicable, preservation of symbolic links as
links, and preservation of supported file
attributes and relationships.

Successful preservation depends on filesystem
capabilities, permissions, and the source
and destination environments.

Archive-mode copying can provide stronger
metadata preservation than ordinary copying.

It does not independently establish a complete
backup, recovery, or disaster recovery solution.

The original exercise used `cp` and `cp -r`.

Archive-mode copying is included only as
supplementary administration guidance.

## Supplementary Troubleshooting Methodology

The completed package-management and file-operation
exercises provide a foundation for investigating
software availability, package state, filesystem
paths, and configuration-related problems.

The following diagnostic references represent
supplementary troubleshooting methodology rather
than additional completed incidents.

### Package Troubleshooting

| Reported Condition | Relevant Inspection |
|---|---|
| Command unavailable | `command -v` |
| Package installation uncertain | `dpkg -l` or `dpkg -s` |
| Package cannot be located | `apt search` |
| Available version uncertain | `apt-cache policy` |
| Package details required | `apt show` |
| Package-managed files required | `dpkg -L` |
| Recent package changes suspected | APT and dpkg logs |
| Proposed cleanup requires review | `apt autoremove --dry-run` |

Package-related problems can have multiple causes,
including:

- Software not installed.
- Incorrect command name.
- Executable path configuration.
- Stale package information.
- Unavailable package sources.
- Repository authentication failures.
- Dependency conflicts.
- Interrupted package transactions.
- Insufficient filesystem capacity.
- Insufficient administrative privileges.

A command-not-found condition does not
independently establish that package
reinstallation is required.

The investigation should distinguish package
availability, recorded installation state,
executable resolution, and application
functionality before selecting remediation.

### File Troubleshooting

| Reported Condition | Relevant Inspection |
|---|---|
| Unexpected working directory | `pwd` |
| File or directory cannot be located | `ls -la` |
| Directory permissions uncertain | `ls -ld` |
| File metadata uncertain | `stat` |
| File contents may differ | `cmp` or `diff` |
| File-content integrity requires comparison | `sha256sum` |
| Filesystem capacity suspected | `df -h` |
| Inode availability suspected | `df -i` |
| Filesystem mount state uncertain | `findmnt` |

File-operation errors can result from incorrect
paths, insufficient permissions, unexpected
filesystem objects, capacity limitations,
read-only mounts, or other filesystem conditions.

Such errors should not automatically be addressed
through broad permission changes, recursive
deletion, or unnecessary administrative
privileges.

### Structured Investigation Sequence

A supplementary investigation should establish:

1. The reported symptom and affected resource.
2. The relevant package, executable, or file path.
3. The current package or filesystem state.
4. The applicable configuration and permissions.
5. Relevant dependencies and diagnostic evidence.
6. The specific cause of the reported problem.
7. The appropriate authorized corrective action.
8. Verification of the resulting operational state.

This methodology emphasizes evidence collection
before corrective action.

It is consistent with the structured troubleshooting
approach used throughout Homelab 1.

## Documented Verification Results

### Package Management

| Verification Area | Documented Outcome |
|---|---|
| Initial utility availability | Not available |
| Package discovery | Successful |
| Package metadata inspection | Completed |
| Package installation | Successful |
| Package database verification | Installed status `ii` |
| Executable invocation | Successful |
| Functional directory test | Successful |
| Package removal | Completed |
| Post-removal executable verification | No longer available |
| Dependency cleanup preview | Completed |
| Actual dependency removal | Not performed |
| Package purging | Studied only |

### File & Directory Management

| Verification Area | Documented Outcome |
|---|---|
| Practice directory creation | Completed |
| Working directory verification | Completed |
| Configuration file creation | Completed |
| Notes file creation | Completed |
| Simulated log file creation | Completed |
| Recursive directory inspection | Documented |
| Configuration backup copying | Completed |
| Backup renaming | Completed |
| Backup relocation | Completed |
| Recursive directory copying | Completed |
| Copied file removal | Completed |
| Empty directory removal | Completed |
| Final independent directory listing | Not retained |
| Backup content comparison | Not documented |
| Backup restoration | Not documented |

The documented results establish successful
completion of the guided package-management
and file-operation exercises.

Complete package transaction output, original
directory listings, file contents, and
independent backup-integrity verification
are not retained.

## Evidence-Based Administration

The completed exercises reinforced several
important administration principles:

- Package availability is distinct from
  recorded package installation state.
- Package installation state is distinct
  from executable and application functionality.
- Package changes should be verified after
  execution.
- Package removal does not necessarily remove
  retained configuration or application data.
- Dependency cleanup should be reviewed
  before execution.
- Relative paths depend on the relevant
  working directory.
- File copying and file relocation are
  different operations.
- Recursive copying does not automatically
  establish complete metadata preservation.
- Backup creation does not independently
  establish successful recovery.
- Targeted removal reduces unnecessary
  exposure to destructive file operations.

These principles support controlled administration
and evidence-based troubleshooting.

## Supplementary Security Considerations

### Confidentiality

Package-management and file-administration
operations can expose information about
installed software, system configuration,
application data, and filesystem organization.

Potentially sensitive information includes:

- Installed software versions.
- Private package repository information.
- Repository authentication credentials.
- Configuration file contents.
- Application secrets.
- Internal directory structures.
- User-specific filesystem paths.
- Backup copies containing sensitive data.

Configuration backups can contain the same
sensitive information as the original files.

A backup filename or extension does not
provide confidentiality protection.

Backup files should receive appropriate access
restrictions based on their contents and
operational requirements.

Configuration backups should not be placed in
publicly accessible locations without review.

Package transaction logs, configuration comparison
output, and file listings should also be
reviewed before publication.

The documented `server.conf` was a simulated
practice file.

No actual configuration secrets, repository
credentials, authentication tokens, passwords,
or private keys are reproduced.

### Integrity

Package installation and file operations can
modify important system and application resources.

Package sources should be evaluated before
installing software.

Under normal authenticated repository operation,
APT verifies repository metadata and package
integrity through the repository's authenticated
metadata chain.

This assumes that applicable authentication
and integrity checks have not been disabled
or overridden.

Successful repository authentication does not
independently establish that software is free
from vulnerabilities or appropriate for a
particular environment.

Repository authentication failures should be
investigated rather than bypassing security
checks merely to complete an installation.

Administrators should review:

- The intended package and package source.
- Proposed installations and removals.
- Proposed dependency changes.
- Package installation and removal results.
- Source and destination file paths.
- Existing destination files.
- File ownership and permissions.
- Backup content and metadata requirements.
- Configuration validation requirements.

File-copying and relocation commands can
overwrite existing destination files.

Recursive copying and removal can affect
more files than initially intended.

The current working directory, source path,
destination path, and existing filesystem
objects should therefore be established before
potentially destructive operations.

Backup creation should be followed by appropriate
content and metadata verification.

A local package database status, matching
file-content hash, or successful copy command
does not independently establish comprehensive
system integrity.

The documented exercise demonstrated basic
configuration copying and organization.

It did not implement a comprehensive backup
integrity or recovery validation procedure.

### Availability

Package-management operations can affect
application and operating system availability.

Removing a package can disrupt software that
depends on its executable, libraries, or
other resources.

Automatic dependency cleanup can remove packages
that are no longer required according to
APT's tracked dependency relationships but
remain operationally useful.

Reviewing proposed package changes before
execution can reduce unnecessary disruption.

File operations can also affect availability
through:

- Accidental configuration removal.
- Overwriting required files.
- Incorrect file relocation.
- Inappropriate permission changes.
- Uncontrolled recursive removal.
- Loss of required backup copies.
- Excessive storage consumption from backups.

A local configuration backup can support
rollback from certain administrative changes.

However, a copy stored on the same filesystem
does not provide protection against loss,
corruption, or failure of that filesystem.

Resilient backup and recovery planning can
require separate storage, appropriate retention,
access restrictions, and tested restoration
procedures.

Configuration changes should account for
service dependencies and recovery requirements.

Where rollback is necessary, administrators
should verify both the restored configuration
and the affected application functionality.

The documented exercise used a controlled
practice directory and a test utility.

These security considerations represent
supplementary operational guidance rather
than additional implemented security controls
or completed recovery exercises.

## Technical Skills Demonstrated

### Linux Package Management

- Package installation-state inspection
- APT package discovery
- Package metadata inspection
- Software installation
- Package database verification
- Executable verification
- Functional software testing
- Software removal
- Post-removal executable verification
- Dependency cleanup simulation

### File & Directory Administration

- Working directory navigation
- Absolute and relative path interpretation
- Parent directory creation
- File creation
- Directory organization
- File copying
- File renaming
- File relocation
- Recursive directory copying
- Targeted file removal
- Empty directory removal

### Configuration Backup Practices

- Basic configuration backup creation
- Backup filename organization
- Backup directory organization
- Separation of original and copied files
- Controlled removal of disposable copies

### Supplementary Administrative & Security Knowledge

- Package removal versus purge distinction
- Automatic dependency cleanup principles
- Package source trust considerations
- File-operation integrity considerations
- Backup content and metadata verification principles
- Configuration recovery planning principles
- Recognition of destructive command risks

Package purging, actual dependency removal,
complete backup-integrity validation, and
configuration restoration are not claimed
as completed practical activities.

## Professional Relevance

This exercise demonstrates foundational Linux
administration skills relevant to:

- Linux Support Technician
- Linux Support Engineer
- Technical Support Engineer
- Application Support Analyst
- Network Operations Center (NOC) Technician
- IT Infrastructure Support
- Junior Linux System Administrator

Package availability, software dependencies,
configuration files, and filesystem organization
are common considerations in Linux technical
support.

Understanding package state and executable
availability supports more accurate investigation
of software-related problems.

File navigation, controlled copying, and
configuration backup practices provide a
foundation for safe administrative changes
and structured troubleshooting.

The dedicated practice environment also
supported subsequent application log analysis
and scheduled-task administration.

## Documentation & Evidence

This document is based on the original
written Homelab 1 administration records.

Relevant sections of the primary lab document
include:

- Section 37 — Package management.
- Section 38 — Package removal and cleanup.
- Section 39 — File and directory administration.
- Section 40 — Linux path recognition.
- Section 48 — Configuration backup and file operations.
- Section 49 — Recursive copying and removal.
- Section 56 — Final lab environment.
- Section 57 — Demonstrated skills.

The package-management commands, package status
indicator, practice directory, filenames,
backup locations, and documented file operations
are retained from the original written records.

The package lifecycle diagram reconstructs
the documented administrative sequence.

Directory structure examples reconstruct
relevant documented file relationships and
expected operation results rather than
presenting verbatim terminal output.

The configuration recovery diagram and
supplementary troubleshooting references
represent additional administrative methodology.

Supplementary diagnostic commands and security
recommendations are distinguished from
confirmed original lab activities.

## Lab Scope & Limitations

The exercises were completed within a
controlled local virtualization environment.

The activities represent guided practical
Linux administration rather than professional
production experience or independently
completed troubleshooting incidents.

The original documentation establishes
successful installation, verification,
functional testing, and removal of the
`tree` utility.

It also establishes practice directory creation,
file creation, configuration backup copying,
renaming, relocation, recursive copying,
and controlled removal.

The following details are not retained in
the relevant written records:

- Exact installed package version.
- Complete package transaction output.
- Exact dependency list.
- Post-removal package database status.
- Exact recursive directory inspection command.
- Complete original directory listings.
- Complete configuration file contents.
- Complete file metadata.
- Independent backup-integrity verification.

The following activities are not presented
as completed procedures:

- Package purging.
- Actual automatic dependency removal.
- Package repository configuration.
- Package signing-key administration.
- Package dependency failure remediation.
- Interrupted package transaction recovery.
- Production software deployment.
- Metadata-preserving archive backup creation.
- Backup checksum verification.
- Configuration restoration testing.
- Production configuration modification.
- Recursive directory deletion.
- Interactive file removal.
- Secure file erasure.
- Comprehensive backup and disaster recovery.

The original lab records contain inconsistent
Ubuntu point releases of 24.04.4 and 24.04.5.

Ubuntu Server 24.04 LTS is therefore used
throughout this documentation.

Dedicated screenshots and complete raw terminal
output are not included in the relevant
written records.

Supplementary commands, workflows, and security
recommendations are not presented as additional
completed lab activities.

## Final Status

The documented package-management and
file-administration exercises were successfully
completed.

The package-management exercise established
practical experience with package discovery,
metadata inspection, installation, package
database verification, executable verification,
functional testing, software removal, and
simulated dependency cleanup.

The file-administration exercise established
practical experience with directory creation,
file creation, path recognition, configuration
backup copying, file renaming, relocation,
recursive copying, targeted file removal,
and empty directory removal.

The completed activities established a
foundation for Linux software administration,
filesystem organization, configuration backup
practices, log investigation, and scheduled-task
administration.

---

## Related Documentation

- [Linux System Baseline & Resource Verification](../01-server-deployment/system-baseline.md)
- [Linux Process & Service Management](process-and-service-management.md)
- [Linux Users, Groups & Permissions](users-groups-and-permissions.md)
- [Linux Storage & Filesystem Management](storage-and-filesystem-management.md)
- [Linux Logging & Log Analysis](logging-and-log-analysis.md)
- [Linux Scheduled Task Administration](scheduled-task-administration.md)
