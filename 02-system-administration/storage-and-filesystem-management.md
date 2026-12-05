# Linux Storage & Filesystem Management

## Overview

A hands-on Linux system administration exercise focused on
block-device inspection, filesystem capacity verification,
and Logical Volume Manager (LVM) architecture.

Ubuntu Server was deployed using an LVM-based storage
configuration within a 30 GB VirtualBox virtual disk.

The storage configuration was inspected to identify the
relationships between the virtual disk, physical partition,
physical volume, volume group, logical volume, and mounted
root filesystem.

The exercise established important distinctions between
provisioned virtual disk capacity, allocated logical volume
capacity, available filesystem space, and unallocated
volume group capacity.

The resulting storage baseline provides a foundation for
Linux capacity investigation, filesystem troubleshooting,
and future storage expansion.

## Administration Objectives

- Inspect Linux block devices and partitions.
- Identify storage device and mount-point relationships.
- Inspect filesystem capacity and available space.
- Identify LVM physical volumes.
- Inspect volume group capacity and allocation.
- Identify logical volumes and their associated volume groups.
- Interpret allocated and unallocated LVM capacity.
- Distinguish logical volume capacity from filesystem capacity.
- Establish a known-good storage configuration baseline.
- Develop a structured storage troubleshooting methodology.
- Recognize operational risks associated with storage changes.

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
| Storage architecture | LVM |
| LVM partition | `/dev/sda3` |
| Volume group | `ubuntu-vg` |
| Logical volume | `ubuntu-lv` |
| Root mount point | `/` |
| Exercise classification | Guided storage inspection |

## Technologies & Tools

| Technology or Tool | Application |
|---|---|
| Ubuntu Server | Linux system administration |
| Oracle VirtualBox | Virtual disk provisioning |
| Linux block-device subsystem | Storage device representation |
| Logical Volume Manager | Storage allocation and organization |
| `lsblk` | Block-device hierarchy inspection |
| `df` | Mounted filesystem capacity inspection |
| `pvs` | Physical volume inspection |
| `vgs` | Volume group inspection |
| `lvs` | Logical volume inspection |

## Storage Architecture

### Virtual Disk Provisioning

A 30 GB virtual disk was assigned to Ubuntu-Server01
during virtual machine deployment.

This value represents the provisioned virtual disk
capacity presented to the guest operating system.

It does not necessarily represent the amount of physical
storage consumed by the virtual disk on the host.

Actual host storage consumption can depend on the
virtual disk format, allocation method, and stored data.

During Ubuntu Server installation, storage was configured
using LVM.

The resulting storage architecture included a partition
containing an LVM physical volume, a volume group, and
a logical volume containing the root filesystem.

The full virtual disk capacity was not immediately
allocated to the root logical volume.

### Documented Storage Topology

```mermaid
flowchart TD
    A["Virtual Disk - 30 GB"]
    B["/dev/sda3 - Approx. 28 GB"]
    C["LVM Physical Volume"]
    D["ubuntu-vg - Approx. 28 GB"]
    E["ubuntu-lv - Approx. 14 GB"]
    F["Free VG Extents - Approx. 14 GB"]
    G["Root Filesystem /"]

    A --> B
    B --> C
    C --> D
    D --> E
    D --> F
    E --> G
```

The diagram reconstructs the approximate storage
relationships recorded in the original lab documentation.

It represents the LVM portion of the virtual disk
rather than a complete partition-table export.

The physical volume represents the LVM-managed storage
initialized within `/dev/sda3`, not a separate underlying
physical disk.

Other partitions, exact partition boundaries, filesystem
types, and sector allocations are not reproduced because
the relevant source sections do not retain those details.

### Storage Allocation Summary

| Storage Component | Documented Capacity |
|---|---|
| Virtual disk | 30 GB |
| LVM partition `/dev/sda3` | Approximately 28 GB |
| Volume group `ubuntu-vg` | Approximately 28 GB |
| Logical volume `ubuntu-lv` | Approximately 14 GB |
| Unallocated volume group capacity | Approximately 14 GB |

The capacity values are approximate figures retained
from the original written lab records.

They are not exact byte-level measurements.

The original documentation uses GB terminology.

The exact distinction between decimal gigabytes and
binary gibibytes in the original command output is
not established.

## Linux Storage Layers

The documented storage configuration established the
following relationships.

| Storage Layer | Documented Component |
|---|---|
| Virtual disk | VirtualBox virtual disk |
| Partition | `/dev/sda3` |
| Physical volume | LVM physical volume on `/dev/sda3` |
| Volume group | `ubuntu-vg` |
| Logical volume | `ubuntu-lv` |
| Filesystem | Root filesystem |
| Mount point | `/` |

Each storage layer provides different diagnostic
information.

### Block Device & Partition

The virtual disk is presented to Ubuntu Server as
a block device.

Partitions divide the disk address space into
separately identifiable regions.

The documented LVM configuration used:

```text
/dev/sda3
```

This partition contained the LVM physical volume
rather than directly containing the mounted root
filesystem.

### Physical Volume

An LVM physical volume is a block device or partition
initialized for use by LVM.

In this lab, the physical volume was associated
with `/dev/sda3`.

It contributed storage capacity to the documented
volume group.

The physical volume was established through the
installation's storage configuration.

Manual physical volume initialization was not
documented as a separate administration exercise.

### Volume Group

The volume group was identified as:

```text
ubuntu-vg
```

A volume group combines storage capacity from one
or more physical volumes.

LVM organizes this capacity into allocation units
called physical extents.

For conventional LVM allocation, available physical
extents can be assigned to logical volumes.

The documented volume group had approximately 28 GB
of capacity.

Approximately 14 GB was allocated to the documented
root logical volume, with approximately 14 GB
remaining unallocated.

### Logical Volume

The logical volume was identified as:

```text
ubuntu-lv
```

A logical volume provides a virtual block device
allocated from a volume group.

The documented logical volume provided approximately
14 GB of capacity for the root filesystem.

Logical volume capacity and filesystem capacity
are related but distinct.

Increasing the capacity of a logical volume does
not necessarily increase usable filesystem capacity
unless the filesystem is also appropriately expanded.

This distinction applies to the conventional LVM
storage allocation model discussed in this exercise.

Other configurations, including thin-provisioned
logical volumes, can have different allocation
and capacity-management behavior.

No logical volume expansion or filesystem resizing
was performed in the documented primary exercise.

### Filesystem & Mount Point

The root filesystem was associated with:

```text
/
```

The root mount point provides the starting point
of the Linux filesystem hierarchy.

The original documentation establishes the relationship
between `ubuntu-lv` and the root filesystem.

The exact filesystem type, filesystem metadata,
and device-mapper path are not retained in the
relevant source sections.

No unsupported filesystem type or exact device-mapper
path is assumed.

## Block-Device Inspection

### Inspect Storage Device Relationships

The following command was executed:

```bash
lsblk
```

The command was used to inspect the relationships
between block devices, partitions, logical volumes,
and mount points.

The original documentation records that the storage
hierarchy was identified using this command together
with the LVM inspection utilities.

Typical information available through `lsblk` includes:

| Field | Interpretation |
|---|---|
| NAME | Block-device name |
| SIZE | Block-device capacity |
| TYPE | Device classification |
| MOUNTPOINTS | Associated filesystem mount points |

The exact default output columns can vary according
to the installed utility version.

Common device classifications relevant to the
documented environment include:

| Device Type | Interpretation |
|---|---|
| `disk` | Disk block device |
| `part` | Disk partition |
| `lvm` | LVM logical volume |

These classifications provide supplementary
interpretation of the documented storage architecture.

A complete original `lsblk` output is not retained.

### Documented Inspection Results

The storage inspection established the relationships
between:

- The virtual disk assigned to Ubuntu-Server01.
- The partition containing the LVM physical volume.
- The LVM-managed logical volume.
- The mounted root filesystem.

The command provided visibility into the storage
device hierarchy.

It did not independently establish the amount of
filesystem space currently available for file creation.

Filesystem capacity was inspected separately.

## Filesystem Capacity Inspection

### Inspect Mounted Filesystems

The following command was executed:

```bash
df -h
```

The command displays capacity and usage information
for mounted filesystems.

The `-h` option presents values in human-readable
units.

GNU `df -h` uses powers of 1024 when scaling
capacity values.

The original documentation's approximate GB terminology
is preserved without reconstructing exact command output.

Relevant output fields commonly include:

| Field | Interpretation |
|---|---|
| Filesystem | Filesystem source |
| Size | Reported filesystem capacity |
| Used | Reported used filesystem space |
| Avail | Space reported as available to unprivileged users |
| Use% | Reported filesystem utilization |
| Mounted on | Associated mount point |

Available space can differ from total capacity minus
used space because of reserved blocks, filesystem
metadata, and filesystem-specific accounting behavior.

The reported utilization percentage is not necessarily
equivalent to a simple calculation of used space
divided by total capacity.

Available filesystem space does not independently
guarantee successful write operations.

Quotas, permissions, inode availability, read-only
mounts, and other restrictions can affect whether
an application can write successfully.

The original documentation confirms that filesystem
capacity and usage were inspected.

Exact values for used space, available space, and
utilization percentage are not retained in the
relevant written records.

The approximately 14 GB logical volume capacity
must not be interpreted as 14 GB of free filesystem
space.

### Block Devices vs. Filesystem Capacity

| Command | Diagnostic Focus |
|---|---|
| `lsblk` | Block devices and storage hierarchy |
| `df -h` | Mounted filesystem capacity and utilization |

A block device can exist without containing a
mounted filesystem.

A mounted filesystem can report less usable capacity
than the underlying block device.

Unallocated capacity within a conventional LVM volume
group is not automatically available for ordinary
file creation inside an existing filesystem.

Both commands were used to inspect different layers
of the documented storage configuration.

## LVM Configuration Inspection

The LVM configuration was inspected using:

```bash
sudo pvs
sudo vgs
sudo lvs
```

These commands provided complementary views of the
physical volume, volume group, and logical volume
relationships.

They were used for inspection rather than modifying
the storage configuration.

### Physical Volume Inspection

The following command was executed:

```bash
sudo pvs
```

The command displays summary information about LVM
physical volumes.

Common output fields include:

| Field | Interpretation |
|---|---|
| PV | Physical volume device |
| VG | Associated volume group |
| PSize | Physical volume capacity |
| PFree | Unallocated physical volume capacity |

The command was used to identify the physical volume
associated with the documented LVM configuration.

The original lab records identify `/dev/sda3` as
the partition contributing storage capacity to LVM.

Exact physical volume output fields and numerical
allocation values are not retained.

### Volume Group Inspection

The following command was executed:

```bash
sudo vgs
```

The command displays summary information about
available LVM volume groups.

Common output fields include:

| Field | Interpretation |
|---|---|
| VG | Volume group name |
| #PV | Number of physical volumes |
| #LV | Number of logical volumes |
| VSize | Total volume group capacity |
| VFree | Unallocated volume group capacity |

The documented volume group was:

```text
ubuntu-vg
```

Its approximate capacity was 28 GB.

The documented storage relationship indicates that
approximately 14 GB remained unallocated within
the volume group.

This unallocated capacity represents available
physical extents that could potentially be assigned
to logical volumes.

It is not equivalent to available space inside
the root filesystem.

### Logical Volume Inspection

The following command was executed:

```bash
sudo lvs
```

The command displays summary information about
LVM logical volumes.

Common output fields include:

| Field | Interpretation |
|---|---|
| LV | Logical volume name |
| VG | Associated volume group |
| Attr | Logical volume attributes |
| LSize | Logical volume capacity |

The documented logical volume was:

```text
ubuntu-lv
```

The logical volume belonged to:

```text
ubuntu-vg
```

Its approximate capacity was 14 GB.

The logical volume was associated with the mounted
root filesystem.

The complete logical volume attribute string and
other original output fields are not retained.

No snapshot, thin-provisioning, RAID, or encryption
configuration is inferred from the available records.

## Storage Capacity Interpretation

### Allocated vs. Unallocated Capacity

The exercise demonstrated that storage capacity
can exist at different infrastructure layers.

| Capacity Type | Interpretation |
|---|---|
| Virtual disk capacity | Provisioned guest storage capacity |
| Partition capacity | Storage assigned to a disk partition |
| Physical volume capacity | Storage managed by LVM |
| Volume group capacity | Pooled LVM storage capacity |
| Logical volume capacity | Capacity assigned to a logical volume |
| Filesystem capacity | Capacity managed by the filesystem |
| Available filesystem space | Reported available filesystem capacity |
| Unallocated VG capacity | Available LVM physical extents |

These measurements should not be treated as
interchangeable.

### Documented Allocation Relationship

```text
Volume group capacity:       ~28 GB
Allocated logical volume:    ~14 GB
Unallocated VG capacity:     ~14 GB
```

The figures represent the approximate storage
relationship documented during deployment.

They are not a complete or current capacity report.

LVM metadata, allocation units, filesystem overhead,
and display rounding can affect exact capacity values.

### Capacity Investigation Reference

| Diagnostic Question | Relevant Command |
|---|---|
| What capacity does the filesystem report? | `df -h` |
| What capacity remains unallocated in the VG? | `sudo vgs` |
| How large is the logical volume? | `sudo lvs` |
| Which block devices and partitions exist? | `lsblk` |
| Which physical volumes contribute to LVM? | `sudo pvs` |

A filesystem can approach its capacity limit even
when its associated volume group retains unallocated
storage.

For a conventional LVM-backed filesystem, using
that additional capacity generally requires an
appropriate logical volume allocation and filesystem
expansion procedure.

The original lab established this architectural
distinction but did not document an actual
filesystem-capacity exhaustion incident within
the primary storage exercise.

## Supplementary Storage Troubleshooting Methodology

The storage inspection exercise provides a foundation
for investigating capacity-related Linux problems.

The following workflow represents supplementary
troubleshooting methodology derived from the
documented storage architecture.

```mermaid
flowchart TD
    A["Identify Affected Application or Path"]
    B["Identify Filesystem and Mount Point"]
    C["Inspect Capacity and Inode Availability"]
    D["Investigate Storage Consumption"]
    E["Inspect Block-Device Hierarchy"]
    F["Inspect Directory Usage"]
    G["Investigate Deleted-Open Files"]
    H{"LVM Managed?"}
    I["Inspect PV, VG and LV Allocation"]
    J["Assess Non-LVM Storage"]
    K["Identify Cause and Required Action"]
    L["Apply Authorized Targeted Remediation"]
    M["Verify Filesystem, Application and Logs"]

    A --> B
    B --> C
    C --> D
    C --> E
    D --> F
    D --> G
    E --> H
    H -->|Yes| I
    H -->|No| J
    F --> K
    G --> K
    I --> K
    J --> K
    K --> L
    L --> M
```

The workflow emphasizes identifying the affected
filesystem and storage layer before making changes.

The individual diagnostic branches should be selected
according to the reported symptoms.

It does not represent an additional storage incident
completed during the original primary lab.

### Step 1 — Identify the Affected Filesystem

Determine which filesystem contains the affected
application path or directory.

A storage problem affecting one mounted filesystem
does not necessarily indicate that every filesystem
on the server is full.

A supplementary diagnostic command is:

```bash
findmnt --target /var
```

The command identifies the filesystem associated
with the specified path.

The `/var` path is an illustrative example and
should be replaced with the actual affected path
when investigating an incident.

### Step 2 — Inspect Capacity & Inode Availability

```bash
df -h
df -i
```

Inspect reported filesystem capacity, available
space, utilization, and inode availability where
applicable.

The `df -h` command was executed during the
original storage exercise.

The `df -i` command is included as supplementary
diagnostic guidance.

A file-creation failure may result from exhausted
data-block capacity or, on applicable filesystems,
limited inode availability.

Other causes, including permissions, quotas, and
read-only mounts, should also be considered.

### Step 3 — Investigate Storage Consumption

Where filesystem usage indicates a capacity problem,
investigate the directories and processes contributing
to storage consumption.

Supplementary diagnostic examples include:

```bash
sudo du -xhd1 /var
sudo lsof +L1
```

Directory usage inspection can identify areas
consuming substantial filesystem space.

Open-file inspection can help identify unlinked
files that remain referenced by running processes.

Neither command is presented as an executed
storage investigation in the primary lab.

### Step 4 — Inspect the Storage Hierarchy

```bash
lsblk
```

Identify the block device associated with the
affected filesystem.

Determine whether the storage is provided through
a conventional partition, an LVM logical volume,
or another storage configuration.

### Step 5 — Inspect LVM Allocation

For an LVM-managed filesystem, inspect the associated
storage layers:

```bash
sudo pvs
sudo vgs
sudo lvs
```

Determine:

- Which physical volumes contribute capacity.
- Which volume group contains the logical volume.
- How much capacity is allocated to the logical volume.
- Whether the volume group has available physical extents.

Available volume group capacity may provide an
option for future expansion.

It does not independently establish that expansion
is required or appropriate.

### Step 6 — Determine the Appropriate Corrective Action

Possible corrective actions depend on the identified
cause and operational requirements.

Examples include:

- Investigating unexpected storage consumption.
- Reviewing application log retention.
- Removing authorized disposable files.
- Correcting an affected application configuration.
- Planning logical volume and filesystem expansion.
- Investigating filesystem or underlying storage errors.

These are supplementary remediation possibilities.

No such corrective action is presented as an
additional completed primary storage procedure.

### Step 7 — Verify the Result

Following an authorized corrective action, verification
should address the affected storage layer and the
original operational symptom.

Potential verification areas include:

- Filesystem capacity and available space.
- Inode availability, where applicable.
- Logical volume allocation.
- Volume group capacity.
- Mount-point availability.
- Application write operations.
- Relevant system and application logs.

The original exercise established a storage baseline.

It did not include a documented storage remediation
procedure requiring these post-change tests.

## Supplementary Storage Diagnostics

The following commands provide additional diagnostic
options for Linux storage investigations.

They represent supplementary examples rather than
additional procedures confirmed during the primary
lab exercise.

### Filesystem Identification

```bash
lsblk -f
```

The command displays filesystem-related information
associated with block devices.

Depending on the available metadata, output can
include filesystem types, labels, UUIDs, and
mount points.

This can help establish the relationship between
a block device and its filesystem.

Filesystem identifiers and labels should be reviewed
before publishing diagnostic output.

### Filesystem Type & Capacity

```bash
df -hT
```

The `-T` option includes filesystem type information
alongside the capacity report.

Identifying the filesystem type is important before
selecting filesystem-specific administration or
resizing procedures.

Different filesystem types can require different
tools and operational conditions.

The original primary lab document does not establish
the exact root filesystem type.

### Inspect the Root Filesystem

```bash
df -h /
```

The command reports capacity information for the
filesystem containing the specified path.

This provides a focused view of the root filesystem
rather than listing every mounted filesystem.

### Mount Configuration Inspection

```bash
findmnt
findmnt /
findmnt --target /var
```

| Command | Purpose |
|---|---|
| `findmnt` | Inspect mounted filesystem relationships |
| `findmnt /` | Inspect the root mount |
| `findmnt --target /var` | Identify the filesystem containing `/var` |

Mount inspection can help distinguish a missing
or incorrect mount from a filesystem-capacity
problem.

No mount failure was documented during the primary
storage inspection exercise.

### Directory Space Consumption

```bash
sudo du -xhd1 /var
```

The command provides a summarized view of allocated
storage consumption for `/var` and its immediate
subdirectories.

| Option | Purpose |
|---|---|
| `-x` | Avoid descending into other filesystems |
| `-h` | Display human-readable sizes |
| `-d1` | Limit reporting depth to one level |

This can help identify directories contributing
to storage consumption.

The `du` utility measures allocated space associated
with filesystem objects it can inspect.

The `df` utility reports filesystem-level allocation.

Their results may differ because of filesystem
metadata, deleted files still held open by processes,
access restrictions, and other allocation behavior.

No directory consumption investigation using this
command was documented in the primary storage
exercise.

### Deleted Files Held Open by Processes

```bash
sudo lsof +L1
```

Where `lsof` is installed, this command can help
identify open files with a link count below one.

An unlinked file may continue consuming filesystem
space while a process retains an open reference
to it.

Removing the filename does not necessarily release
the associated storage immediately.

Storage reclamation normally occurs after the final
relevant open reference is released, subject to
filesystem behavior.

Any action involving an affected process should
account for its operational role, active users,
and service dependencies.

No deleted-open-file incident was documented during
the primary storage exercise.

### Inode Availability

```bash
df -i
```

The command reports inode usage for mounted
filesystems where inode accounting is supported.

On filesystems with limited available inodes,
new-file creation can fail even when filesystem
data-block capacity remains available.

Inode availability and allocation behavior depend
on the filesystem type.

Some filesystems allocate inodes dynamically,
while others have more constrained inode allocation.

| Diagnostic Condition | Relevant Inspection |
|---|---|
| Filesystem data-block capacity | `df -h` |
| Filesystem inode availability | `df -i` |

The two commands investigate different resource
limitations.

Inode exhaustion is included here as supplementary
technical guidance.

No inode-exhaustion reproduction or remediation is
claimed based on the primary storage documentation.

### Storage-Related Journal Inspection

```bash
journalctl -k -b -p err
```

The command displays accessible current-boot kernel
journal entries at error priority or higher severity.

Kernel journal entries can provide additional
diagnostic context for storage-related problems.

The selected priority filter may omit relevant
warnings or informational messages.

The absence of matching entries does not establish
that the storage subsystem is healthy.

Journal visibility depends on retained records and
the calling user's permissions.

No storage-specific kernel error investigation
is claimed as a completed primary lab activity.

## Future Storage Expansion Considerations

The documented volume group retained approximately
14 GB of unallocated capacity.

This provides a foundation for future LVM expansion
exercises.

Available volume group capacity alone does not
establish that the root logical volume should
be expanded.

An expansion procedure should first establish:

- The affected filesystem and mount point.
- The current logical volume capacity.
- The available volume group capacity.
- The filesystem type.
- Supported filesystem resizing procedures.
- The required additional capacity.
- Application and service dependencies.
- Backup and recovery requirements.

For conventional LVM-backed storage, logical volume
expansion increases the capacity of the logical
block device.

The filesystem must also be appropriately expanded
to make the additional capacity usable through
normal filesystem operations.

Depending on the filesystem and administration
utility, these operations may be performed separately
or through a supported integrated procedure.

The exact procedure must be selected according to
the actual storage configuration and filesystem
requirements.

No execution of `lvextend`, `lvresize`, `resize2fs`,
or `xfs_growfs` is claimed.

The original primary lab document identifies
storage expansion as a future learning area.

## Documented Verification Results

| Verification Area | Documented Outcome |
|---|---|
| Virtual disk provisioning | 30 GB |
| LVM-based storage configuration | Established |
| Block-device inspection | Completed |
| Filesystem capacity inspection | Completed |
| Physical volume inspection | Completed |
| Volume group inspection | Completed |
| Logical volume inspection | Completed |
| LVM partition identification | `/dev/sda3` |
| Volume group identification | `ubuntu-vg` |
| Logical volume identification | `ubuntu-lv` |
| Root filesystem relationship | Identified |
| Approximate logical volume capacity | 14 GB |
| Approximate unallocated VG capacity | 14 GB |
| Storage architecture interpretation | Completed |

The documented results establish successful
inspection and interpretation of the server's
LVM-based storage configuration.

The inspection commands do not independently verify:

- Filesystem structural integrity.
- Physical storage device health.
- Host storage device health.
- Storage performance.
- Application write performance.
- Comprehensive storage reliability.

Exact filesystem utilization, inode availability,
storage performance, and hardware health measurements
are not retained in the primary lab documentation.

## Evidence-Based Troubleshooting

The exercise reinforced several practical
storage administration distinctions:

- Provisioned virtual disk capacity does not necessarily
  equal physical host storage consumption.
- Virtual disk capacity does not necessarily equal
  root filesystem capacity.
- Block-device inspection and filesystem inspection
  provide different diagnostic information.
- Physical volumes, volume groups, and logical volumes
  represent separate LVM storage layers.
- Logical volume capacity is distinct from available
  filesystem space.
- Unallocated volume group capacity is not immediately
  available for ordinary filesystem writes.
- Storage capacity inspection does not establish
  filesystem integrity or physical disk health.
- Filesystem-specific requirements must be established
  before attempting filesystem resizing.

The documented methodology emphasized understanding
the storage architecture before selecting potentially
disruptive corrective actions.

## Supplementary Security Considerations

### Confidentiality

Storage inspection commands can expose information
about internal infrastructure and filesystem
organization.

Potentially sensitive diagnostic information includes:

- Filesystem UUIDs and device identifiers.
- Storage labels.
- Internal mount points.
- Application directory structures.
- User-specific filesystem paths.
- Storage configuration details.
- Process and file information.

Diagnostic output should be reviewed before public
disclosure.

This documentation includes only the storage names,
approximate capacities, and relationships required
to explain the controlled lab environment.

No filesystem UUIDs, disk serial numbers, authentication
secrets, or unrelated host-specific identifiers are
reproduced.

The original exercise does not establish whether
the storage configuration used encryption.

No encryption implementation or verification is
claimed.

### Integrity

Incorrect storage administration can damage
filesystem structures, modify allocation metadata,
or cause data loss.

Storage inspection should precede configuration
changes.

Before modifying storage, administrators should:

- Confirm the intended device and mount point.
- Verify the affected volume group and logical volume.
- Inspect the current storage allocation.
- Identify the filesystem type.
- Confirm that the proposed operation is supported.
- Preserve necessary backups and recovery options.
- Obtain appropriate authorization.
- Verify the resulting storage configuration.

LVM metadata backups can preserve information
about volume group and logical volume configuration.

They do not substitute for backups of filesystem
contents or application data.

Recovery planning should account for both storage
configuration metadata and the data stored within
the affected filesystems.

Commands that modify partitions, initialize
physical volumes, remove logical volumes, create
filesystems, or alter filesystem capacity can have
significant operational consequences.

Such commands should not be executed merely because
a storage problem has been reported.

The documented exercise focused on storage inspection
and capacity interpretation.

No destructive storage operation, logical volume
removal, filesystem formatting, or storage expansion
is presented as a completed administration activity.

### Availability

Storage problems can affect the availability of
applications and operating system services.

Potential consequences include:

- Failed application writes.
- Failed log updates.
- Package installation failures.
- Database operation failures.
- Scheduled-task failures.
- Service startup or runtime problems.
- Inability to create temporary files.

A storage-capacity investigation should identify
the affected filesystem and underlying storage
configuration before selecting remediation.

Removing files without understanding their purpose
can disrupt applications or destroy diagnostic
evidence.

Stopping processes to release open files can also
affect dependent services and active users.

Storage expansion should account for filesystem
requirements, operational dependencies, and
recovery planning.

The original exercise established the storage
architecture and capacity inspection baseline.

These security considerations represent supplementary
operational guidance rather than additional controls
implemented or storage incidents resolved during
the primary lab.

## Technical Skills Demonstrated

### Linux Storage Inspection

- Block-device enumeration
- Partition identification
- Storage hierarchy interpretation
- Mount-point recognition
- Filesystem capacity inspection
- Human-readable capacity interpretation

### LVM Inspection & Capacity Interpretation

- Physical volume identification
- Volume group identification
- Logical volume identification
- LVM storage relationship interpretation
- Volume group capacity inspection
- Logical volume allocation inspection
- Allocated versus unallocated capacity interpretation

### Infrastructure Troubleshooting

- Storage baseline establishment
- Storage-layer differentiation
- Filesystem versus block-device analysis
- Evidence-based capacity assessment
- Storage configuration interpretation

### Security & Operational Awareness

- Sensitive storage information awareness
- Storage metadata integrity considerations
- Device-target verification principles
- Storage availability considerations
- Recognition of destructive administration risks
- Storage expansion planning principles

The demonstrated practical LVM skills consist of
storage inspection, architecture recognition, and
capacity interpretation.

Manual LVM creation, resizing, repair, and other
advanced storage modifications are not claimed as
completed practical activities.

## Professional Relevance

This exercise demonstrates foundational Linux
storage inspection and troubleshooting skills
relevant to:

- Linux Support Technician
- Linux Support Engineer
- Technical Support Engineer
- Application Support Analyst
- Network Operations Center (NOC) Technician
- IT Infrastructure Support
- Junior Linux System Administrator

Storage capacity and filesystem problems can
affect application availability, system logging,
package management, and scheduled operations.

Understanding the relationship between virtual
disks, partitions, LVM allocation, and mounted
filesystems supports more accurate investigation
of capacity-related problems.

The documented exercise provides a foundation
for identifying storage configuration conditions
before performing potentially disruptive
administrative changes.

## Documentation & Evidence

This document is based on the original written
Homelab 1 administration records.

Relevant sections of the primary lab document include:

- Section 2 — Lab environment.
- Section 3 — Ubuntu Server deployment and LVM architecture.
- Section 8 — System baseline and storage inspection.
- Section 56 — Final lab environment.
- Section 57 — Filesystem inspection and LVM recognition.
- Section 60 — Lab result and future storage expansion.

The virtual disk capacity, approximate LVM capacity
relationships, volume group name, logical volume
name, and root filesystem relationship are retained
from the original written records.

The following storage inspection commands are
explicitly documented:

```bash
lsblk
df -h
sudo pvs
sudo vgs
sudo lvs
```

The Mermaid storage architecture diagram reconstructs
the documented approximate storage relationships.

The troubleshooting diagram represents supplementary
methodology rather than an additional completed
procedure.

Supplementary diagnostic commands and security
recommendations are distinguished from confirmed
original lab activities.

## Lab Scope & Limitations

This exercise was completed within a controlled
local virtualization environment.

The activities represent guided practical storage
inspection rather than professional production
experience or an independently completed incident.

The original primary lab document establishes
an LVM-based storage configuration and successful
inspection of its storage relationships.

The recorded capacity values are approximate.

Complete original command outputs, exact byte-level
allocations, partition boundaries, filesystem
metadata, and filesystem utilization percentages
are not retained in the relevant source sections.

The exact root filesystem type is not established
by the primary storage documentation.

The following activities are not presented as
completed procedures in this document:

- Manual physical volume initialization.
- Manual volume group creation.
- Manual logical volume creation.
- Logical volume expansion or reduction.
- Filesystem expansion or reduction.
- Filesystem integrity testing or repair.
- Partition-table modification.
- Physical storage health testing.
- Storage performance benchmarking.
- Storage encryption configuration.
- LVM snapshot configuration.
- Storage redundancy configuration.
- Filesystem-capacity exhaustion remediation.
- Inode-exhaustion remediation.

Additional storage troubleshooting exercises
documented in separate lab sources require
independent source verification.

The original lab records contain inconsistent
Ubuntu point releases of 24.04.4 and 24.04.5.

Ubuntu Server 24.04 LTS is therefore used
throughout this documentation.

Dedicated screenshots and complete raw terminal
output are not included in the relevant written
storage records.

Supplementary commands and security recommendations
are not presented as additional completed
lab activities.

## Final Status

The documented storage inspection and LVM
recognition exercises were successfully completed.

The final documented storage architecture
incorporated:

- A 30 GB VirtualBox virtual disk.
- An LVM physical volume on `/dev/sda3`.
- The `ubuntu-vg` volume group.
- The `ubuntu-lv` logical volume.
- A mounted root filesystem.
- Approximately 14 GB of allocated logical volume capacity.
- Approximately 14 GB of unallocated volume group capacity.

The storage configuration was inspected using
block-device, filesystem, and LVM inspection
utilities.

The completed activities established a practical
foundation for Linux storage troubleshooting,
capacity interpretation, and future logical volume
and filesystem expansion.

---

## Related Documentation

- [Ubuntu Server Virtual Machine Deployment](../01-server-deployment/virtual-machine-deployment.md)
- [Linux System Baseline & Resource Verification](../01-server-deployment/system-baseline.md)
- [Linux Process & Service Management](process-and-service-management.md)
- [Linux Users, Groups & Permissions](users-groups-and-permissions.md)
