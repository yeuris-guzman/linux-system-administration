# Linux Storage & Filesystem Management

## Overview

This document covers Linux block-device inspection, filesystem capacity verification, Logical Volume Manager (LVM) architecture, and foundational storage troubleshooting within the Ubuntu Server homelab.

Ubuntu Server was deployed using an LVM-based storage configuration within a 30 GB VirtualBox virtual disk.

I inspected the resulting storage configuration to identify the relationships between the virtual disk, partition, physical volume, volume group, logical volume, and mounted root filesystem.

The exercise established important distinctions between provisioned storage capacity, logical volume allocation, available filesystem space, and unallocated volume group capacity.

**Activity classification:** Foundational guided administration and troubleshooting.

## Objectives

- Inspect Linux block devices and partitions.
- Identify storage device and mount-point relationships.
- Inspect filesystem capacity and utilization.
- Identify LVM physical volumes, volume groups, and logical volumes.
- Interpret allocated and unallocated LVM capacity.
- Distinguish block-device capacity from filesystem capacity.
- Establish a documented storage configuration baseline.
- Develop a structured storage troubleshooting methodology.
- Recognize storage modification and data availability risks.
- Establish foundational knowledge for future storage expansion.

## Lab Environment

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 |
| Hypervisor | Oracle VirtualBox 7.2.14 |
| Virtual machine | Ubuntu-Server01 |
| Linux hostname | ubuntu-server01 |
| Guest operating system | Ubuntu Server 24.04 LTS |
| CPU allocation | 2 vCPUs |
| Memory allocation | 3 GB RAM |
| Virtual disk capacity | 30 GB |
| Storage architecture | LVM |
| LVM partition | /dev/sda3 |
| Volume group | ubuntu-vg |
| Logical volume | ubuntu-lv |
| Root mount point | / |

## Technologies & Tools

- Ubuntu Server
- Oracle VirtualBox
- Linux block-device subsystem
- Logical Volume Manager (LVM)
- lsblk
- df
- pvs
- vgs
- lvs

---

## 1. Virtual Disk Provisioning

A 30 GB virtual disk was assigned to Ubuntu-Server01 during virtual machine deployment.

This value represents the provisioned virtual disk capacity presented to the guest operating system.

It does not necessarily represent the amount of physical storage consumed on the Windows host.

Actual host storage consumption can depend on the virtual disk format, allocation method, and stored data.

During Ubuntu Server installation, the installer configured storage using LVM.

The resulting configuration included a partition containing an LVM physical volume, a volume group, and a logical volume associated with the root filesystem.

The entire virtual disk capacity was not immediately allocated to the root logical volume.

See [Ubuntu Server Virtual Machine Deployment](../01-server-deployment/virtual-machine-deployment.md) for the deployment procedure.

---

## 2. Documented Storage Architecture

The original lab records the following approximate storage relationships.

```mermaid
flowchart TD
    A["Virtual Disk - 30 GB"] --> B["/dev/sda3 - Approx. 28 GB"]
    B --> C["LVM Physical Volume"]
    C --> D["ubuntu-vg - Approx. 28 GB"]
    D --> E["ubuntu-lv - Approx. 14 GB"]
    D --> F["Unallocated VG Capacity - Approx. 14 GB"]
    E --> G["Root Filesystem /"]
```

### Storage Allocation Summary

| Storage component | Documented capacity |
|---|---|
| Virtual disk | 30 GB |
| LVM partition `/dev/sda3` | Approximately 28 GB |
| Volume group `ubuntu-vg` | Approximately 28 GB |
| Logical volume `ubuntu-lv` | Approximately 14 GB |
| Unallocated volume group capacity | Approximately 14 GB |

The capacity values reproduce the approximate figures retained in the original written documentation.

They are not exact byte-level measurements or a current capacity report.

The original source uses GB terminology. The exact distinction between decimal gigabytes and binary gibibytes in the original command output is not established.

The diagram reconstructs the documented LVM storage relationships rather than reproducing a complete partition table.

Other partitions, exact partition boundaries, filesystem metadata, and sector allocations are not reproduced because the relevant source passages do not retain those details.

---

## 3. Linux Storage Layers

Understanding the storage hierarchy is important because different administrative commands inspect different layers.

| Storage layer | Documented component |
|---|---|
| Virtual disk | VirtualBox virtual disk |
| Partition | /dev/sda3 |
| Physical volume | LVM physical volume on /dev/sda3 |
| Volume group | ubuntu-vg |
| Logical volume | ubuntu-lv |
| Filesystem | Root filesystem |
| Mount point | / |

### Block Device & Partition

A block device provides access to storage through block-oriented operations.

Partitions divide a disk's address space into separately identifiable regions.

The documented partition:

```text
/dev/sda3
```

contained the LVM physical volume rather than directly containing the mounted root filesystem.

### Physical Volume (PV)

An LVM physical volume is a block device or partition initialized for use by LVM.

In this lab, the physical volume was associated with `/dev/sda3`.

It contributed storage capacity to the documented volume group.

The physical volume was established through the Ubuntu installer's storage configuration.

Manual physical volume initialization was not documented as a separate practical exercise.

### Volume Group (VG)

A volume group combines storage capacity from one or more physical volumes.

The documented volume group was:

```text
ubuntu-vg
```

LVM organizes physical volume capacity into allocation units called physical extents.

Under conventional LVM allocation, available physical extents can be assigned to logical volumes.

The documented volume group contained approximately 28 GB of capacity, with approximately 14 GB allocated to the root logical volume and approximately 14 GB remaining unallocated.

### Logical Volume (LV)

A logical volume provides a virtual block device managed through LVM.

The documented logical volume was:

```text
ubuntu-lv
```

It belonged to the `ubuntu-vg` volume group and provided approximately 14 GB of block-device capacity for the root filesystem.

Logical volume capacity and filesystem capacity are related but distinct.

Increasing logical volume capacity does not automatically make the additional space usable through normal filesystem operations unless the filesystem is also appropriately expanded.

### Filesystem & Mount Point

The root filesystem was mounted at:

```text
/
```

The root mount point provides the starting point of the Linux filesystem hierarchy.

The original documentation establishes the relationship between `ubuntu-lv` and the root filesystem.

The exact filesystem type, filesystem metadata, and device-mapper path are not retained in the inspected primary storage passages.

No unsupported filesystem type or exact device-mapper path is assumed.

---

## 4. Block-Device Inspection

During the system baseline exercise, I inspected the storage device hierarchy using:

```bash
lsblk
```

This command was used to identify relationships between disks, partitions, LVM logical volumes, and mount points.

### Common Output Fields

| Field | Interpretation |
|---|---|
| NAME | Block-device name |
| SIZE | Block-device capacity |
| TYPE | Device classification |
| MOUNTPOINTS | Associated filesystem mount points |

Default output columns can vary according to the installed utility version.

### Relevant Device Classifications

| Classification | Interpretation |
|---|---|
| disk | Disk block device |
| part | Disk partition |
| lvm | LVM logical volume |

These fields and classifications provide supplementary interpretation of the documented storage architecture.

They are not reproduced as an original terminal capture.

### Documented Result

The inspection established the relationship between:

- The provisioned virtual disk.
- The partition associated with LVM.
- The LVM-managed logical volume.
- The mounted root filesystem.

The command provided visibility into the block-device hierarchy.

It did not independently establish the amount of filesystem space available for ordinary file creation.

Filesystem capacity was inspected separately.

---

## 5. Filesystem Capacity Inspection

I inspected mounted filesystem capacity and usage using:

```bash
df -h
```

The `-h` option displays values in human-readable units.

GNU df uses powers of 1024 when scaling values with this option.

### Common Output Fields

| Field | Interpretation |
|---|---|
| Filesystem | Filesystem source |
| Size | Reported filesystem capacity |
| Used | Reported used filesystem space |
| Avail | Space reported as available to unprivileged users |
| Use% | Reported filesystem utilization |
| Mounted on | Associated mount point |

Available space can differ from total capacity minus used space because of reserved blocks and filesystem-specific accounting behavior.

The reported utilization percentage is not necessarily equivalent to a simple calculation of used space divided by total capacity.

Available filesystem space also does not independently guarantee successful write operations.

Other conditions can affect writes, including:

- File and directory permissions.
- Filesystem quotas.
- Inode availability.
- Read-only mounts.
- Filesystem-specific restrictions.

The original lab confirms that filesystem capacity and usage were inspected.

Exact values for used space, available space, and utilization percentage are not retained in the relevant primary source passages.

The approximately 14 GB logical volume capacity must not be interpreted as 14 GB of available filesystem space.

---

## 6. Block Devices vs. Filesystem Capacity

The original source explicitly distinguishes the two storage inspection perspectives.

| Command | Diagnostic focus |
|---|---|
| `lsblk` | Disk, partition, LVM, and mount-point relationships |
| `df -h` | Mounted filesystem capacity and current usage |

```mermaid
flowchart TD
    A["Linux Storage Investigation"] --> B["lsblk"]
    A --> C["df -h"]
    B --> D["Block-Device Hierarchy"]
    B --> E["Partition and LVM Relationships"]
    C --> F["Filesystem Capacity"]
    C --> G["Used and Available Space"]
```

A block device can exist without containing a mounted filesystem.

A mounted filesystem can report less usable capacity than the underlying block device.

Unallocated LVM volume group capacity is not automatically available for ordinary file creation inside an existing filesystem.

Both commands were used because they inspect different properties of the storage configuration.

---

## 7. LVM Physical Volume Inspection

I inspected the physical volume configuration using:

```bash
sudo pvs
```

This command displays summary information about LVM physical volumes.

### Common Output Fields

| Field | Interpretation |
|---|---|
| PV | Physical volume device |
| VG | Associated volume group |
| PSize | Reported physical volume capacity |
| PFree | Unallocated physical volume capacity |

### Documented Result

The original storage architecture identifies `/dev/sda3` as the partition contributing capacity to LVM.

The physical volume was associated with the documented `ubuntu-vg` volume group.

The complete original command output and exact physical volume allocation values are not retained.

The command was used for inspection rather than physical volume creation or modification.

---

## 8. LVM Volume Group Inspection

I inspected the volume group configuration using:

```bash
sudo vgs
```

This command displays summary information about LVM volume groups.

### Common Output Fields

| Field | Interpretation |
|---|---|
| VG | Volume group name |
| #PV | Number of physical volumes |
| #LV | Number of logical volumes |
| VSize | Total volume group capacity |
| VFree | Unallocated volume group capacity |

### Documented Result

The documented volume group was:

```text
ubuntu-vg
```

Its approximate capacity was 28 GB.

The original storage relationship indicates that approximately 14 GB remained unallocated within the volume group.

This capacity represents LVM allocation space that could potentially be assigned to logical volumes.

It is not equivalent to available space inside the root filesystem.

The original exercise did not establish manual volume group creation, extension, or reduction.

---

## 9. LVM Logical Volume Inspection

I inspected the logical volume configuration using:

```bash
sudo lvs
```

This command displays summary information about LVM logical volumes.

### Common Output Fields

| Field | Interpretation |
|---|---|
| LV | Logical volume name |
| VG | Associated volume group |
| Attr | Logical volume attributes |
| LSize | Logical volume capacity |

### Documented Result

| Property | Recorded configuration |
|---|---|
| Logical volume | ubuntu-lv |
| Associated volume group | ubuntu-vg |
| Approximate capacity | 14 GB |
| Associated filesystem | Root filesystem |

The complete original logical volume attribute string and other output fields are not retained.

No snapshot, thin-provisioning, RAID, or encryption configuration is inferred from the available storage records.

The exercise established logical volume inspection and recognition rather than manual logical volume creation or resizing.

---

## 10. Storage Capacity Interpretation

The exercise demonstrated that storage capacity exists at multiple infrastructure layers.

| Capacity type | Interpretation |
|---|---|
| Virtual disk capacity | Provisioned guest storage capacity |
| Partition capacity | Storage assigned to a disk partition |
| Physical volume capacity | Storage managed by LVM |
| Volume group capacity | Pooled LVM storage capacity |
| Logical volume capacity | Capacity assigned to a logical volume |
| Filesystem capacity | Capacity managed by the filesystem |
| Available filesystem space | Space reported as available for filesystem allocation |
| Unallocated VG capacity | LVM capacity not currently assigned to logical volumes |

These measurements should not be treated as interchangeable.

### Documented Allocation Relationship

```text
Volume group capacity:       ~28 GB
Allocated logical volume:    ~14 GB
Unallocated VG capacity:     ~14 GB
```

These values represent the approximate storage relationship documented during deployment.

LVM metadata, allocation units, filesystem overhead, and display rounding can affect exact capacity measurements.

### Capacity Investigation Reference

| Administrative question | Appropriate inspection |
|---|---|
| What storage devices are visible? | lsblk |
| Which filesystems are mounted and how much space is available? | df -h |
| Which devices contribute storage to LVM? | sudo pvs |
| How much volume group capacity remains unallocated? | sudo vgs |
| How much capacity is assigned to logical volumes? | sudo lvs |

### Conventional LVM Allocation

The storage relationship is explained using the conventional LVM allocation model.

Other configurations, including thin-provisioned logical volumes, can have different allocation and capacity-management behavior.

The original source does not retain sufficient logical volume attributes to establish every advanced LVM configuration property.

---

## 11. Original Storage Inspection Sequence

The original Primary Lab Document explicitly records the following five storage inspection commands.

```bash
lsblk
df -h
sudo pvs
sudo vgs
sudo lvs
```

### Inspection Summary

| Command | Documented purpose |
|---|---|
| lsblk | Identify block-device and mount-point relationships. |
| df -h | Inspect filesystem capacity and current usage. |
| sudo pvs | Identify physical volume information. |
| sudo vgs | Inspect volume group information. |
| sudo lvs | Inspect logical volume information. |

These commands were used to establish and interpret the server's storage configuration.

They did not perform storage allocation changes.

See [Linux System Baseline & Resource Verification](../01-server-deployment/system-baseline.md) for the broader system baseline exercise.

---

## 12. Supplementary Storage Troubleshooting Methodology

The following workflow extends the foundational storage inspection exercise with supplementary troubleshooting guidance.

It does not represent an additional completed storage incident.

### Step 1 — Identify the Affected Resource

Determine:

- Which application or service is affected.
- Which file or directory cannot be accessed or modified.
- Which filesystem contains the affected path.
- Whether the reported problem involves capacity, permissions, availability, or another condition.

### Step 2 — Inspect Filesystem Capacity

```bash
df -h /
df -i /
```

These examples inspect the root filesystem's block capacity and inode availability.

For an incident involving another filesystem, the commands should target the actual affected path.

### Step 3 — Investigate Storage Consumption

Determine whether space is consumed by:

- Application data.
- Logs.
- Temporary files.
- Package caches.
- Deleted files still held open by processes.
- Other application-specific resources.

Do not remove files solely because they consume significant storage.

### Step 4 — Inspect the Storage Hierarchy

```bash
lsblk
```

Identify the relationship between the affected filesystem and its underlying storage device.

### Step 5 — Inspect LVM Allocation

When the affected storage uses LVM:

```bash
sudo pvs
sudo vgs
sudo lvs
```

Determine whether the volume group has available capacity and identify the relevant logical volume.

### Step 6 — Determine an Appropriate Corrective Action

Possible corrective actions depend on the confirmed condition.

Examples include:

- Removing authorized disposable files.
- Correcting a verified permission problem.
- Restoring an expected mount.
- Addressing excessive log growth.
- Correcting an inode exhaustion condition.
- Planning an appropriate storage expansion.

These are possible remediation categories, not actions automatically justified by a storage-related symptom.

### Step 7 — Verify the Original Problem

After an authorized corrective action:

- Repeat the relevant capacity or configuration checks.
- Retest the original failed operation.
- Confirm the intended functional result.
- Document the corrective action and remaining limitations.

### Diagnostic Workflow

```mermaid
flowchart TD
    A["Storage-Related Failure Reported"] --> B["Identify Affected Path and Filesystem"]
    B --> C["Inspect Block and Inode Capacity"]
    C --> D["Inspect Permissions and Mount State"]
    D --> E["Investigate Storage Consumption"]
    E --> F["Inspect Underlying Storage Hierarchy"]
    F --> G["Inspect LVM Allocation if Applicable"]
    G --> H{"Cause Supported by Evidence?"}
    H -->|No| I["Collect Additional Evidence"]
    I --> B
    H -->|Yes| J["Apply Authorized Targeted Correction"]
    J --> K["Retest Original Operation"]
    K --> L["Verify and Document Result"]
```

The appropriate diagnostic sequence depends on the symptoms and available evidence.

Not every step is required during every storage investigation.

---

## 13. Supplementary Storage Diagnostics

The following commands extend the original storage inspection exercise.

They are provided as technical reference rather than additional documented actions from the foundational practical sequence.

### Filesystem Identification

```bash
lsblk -f
```

Displays filesystem-related information associated with block devices.

Depending on the device and available metadata, the output can include filesystem types, labels, UUIDs, and mount points.

This can help identify the filesystem type before selecting a filesystem-specific administrative procedure.

### Explicit Block-Device Columns

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

Requests specific block-device and filesystem-related output columns.

Explicit column selection can improve consistency when interpreting or documenting command output.

### Filesystem Type & Capacity

```bash
df -hT
```

Displays human-readable filesystem capacity information and filesystem types.

### Inspect the Root Filesystem

```bash
df -h /
```

Displays capacity information for the filesystem containing the root directory.

### Identify the Filesystem Containing a Path

```bash
findmnt --target /
```

Identifies the mounted filesystem associated with the specified target path.

For another affected path, substitute the relevant existing path.

### Verify an Exact Mount Point

```bash
findmnt --mountpoint /
```

Checks for a filesystem mounted at the specified mount point.

This differs from identifying the filesystem containing an arbitrary path.

The distinction is important when investigating an expected mount that may be missing.

### Persistent Mount Configuration

```bash
cat /etc/fstab
```

Inspects the filesystem table used for configured mount information.

The presence of an entry does not independently establish that the corresponding filesystem is currently mounted.

Runtime mount state should be inspected separately.

The original foundational storage exercise did not establish an fstab modification.

### Directory Space Consumption

```bash
sudo du -x -h --max-depth=1 /var
```

Displays estimated disk usage for `/var` and its immediate subdirectories without descending into other filesystems.

The command can assist in identifying directories consuming substantial storage.

The `-x` option limits traversal to the starting filesystem.

The reported values can differ from df because the commands measure different properties.

### Deleted Files Held Open by Processes

```bash
sudo lsof +L1
```

When lsof is installed and appropriate privileges are available, this command can identify open files with a link count below one.

A deleted file can continue consuming filesystem space while a process retains an open reference to it.

The space may not be released until the remaining references are closed.

Stopping a process solely to release storage can disrupt applications and dependent services.

The original exercise did not establish a deleted-open-file investigation.

### Inode Availability

```bash
df -i
```

Displays inode usage information for mounted filesystems where meaningful inode statistics are available.

This is useful when investigating file-creation failures despite apparently available data-block capacity.

### Storage-Related Journal Inspection

```bash
journalctl -k -b -p err
```

Displays accessible current-boot kernel journal entries at error priority or higher severity.

Relevant warnings or informational messages may be excluded by the selected severity filter.

The absence of matching entries does not establish that the storage subsystem is healthy.

Journal availability depends on retained records and access permissions.

See [Logging & Log Analysis](logging-and-log-analysis.md) for the foundational journal investigation exercise.

---

## 14. Filesystem Block Capacity vs. Inode Availability

A filesystem may have available data-block capacity while lacking available inodes for creating additional files.

An inode stores filesystem object metadata in filesystems that use inode-based structures.

The available inode capacity and allocation behavior depend on the filesystem implementation.

### Diagnostic Comparison

| Command | Property inspected |
|---|---|
| `df -h` | Filesystem block capacity and usage |
| `df -i` | Filesystem inode capacity and usage |

### Supplementary Example

An administrator investigating a file-creation failure might encounter:

```text
No space left on device
```

This error can result from exhausted data-block capacity or unavailable inodes, among other filesystem-specific allocation conditions.

The message alone does not identify which condition applies.

Both capacity perspectives should be inspected when relevant.

### Diagnostic Interpretation

```mermaid
flowchart TD
    A["File Creation Fails"] --> B["Inspect Affected Filesystem"]
    B --> C["df -h"]
    B --> D["df -i"]
    C --> E["Block Capacity Evidence"]
    D --> F["Inode Availability Evidence"]
    E --> G["Correlate with Error and System State"]
    F --> G
    G --> H["Determine Supported Cause"]
```

An inode exhaustion condition can prevent creation of additional files even when significant data-block capacity remains.

Appending data to an existing file does not normally require allocating a new inode for that file.

However, successful application logging can depend on additional operations, available data blocks, permissions, and application behavior.

### Evidence Classification

The foundational storage exercise established storage hierarchy and capacity inspection.

It did not establish a completed inode exhaustion remediation.

Inode exhaustion was addressed in separate troubleshooting activities, which require their own source-specific evidence.

---

## 15. Understanding df and du Differences

The following explanation is supplementary storage troubleshooting knowledge.

### Filesystem-Level Accounting

```bash
df -h
```

Reports filesystem-level capacity and usage.

### File and Directory Usage

```bash
du -h
```

Estimates storage usage associated with accessible files and directory contents.

The reported values may differ because of:

- Deleted files that remain open.
- Filesystem metadata.
- Reserved storage blocks.
- Sparse files.
- Hard links.
- Filesystem-specific allocation behavior.
- Inaccessible directories.
- Filesystem mount boundaries.

The commands are complementary rather than interchangeable.

A difference between their reported values does not automatically establish a storage fault.

Additional evidence is required to determine the reason for a particular discrepancy.

The original foundational exercise did not establish a separate df-versus-du discrepancy investigation.

---

## 16. Future Storage Expansion Considerations

The documented volume group retained approximately 14 GB of unallocated capacity.

This provides a foundation for future LVM storage expansion exercises.

Available volume group capacity alone does not establish that the root logical volume should be expanded.

Before performing an expansion, an administrator should establish:

- The affected filesystem and mount point.
- The current logical volume capacity.
- The available volume group capacity.
- The filesystem type.
- Supported resizing procedures.
- Required additional capacity.
- Application and service dependencies.
- Backup and recovery requirements.

### Expansion Relationship

```mermaid
flowchart TD
    A["Identify Storage Expansion Requirement"] --> B["Verify Available VG Capacity"]
    B --> C["Verify Target LV and Filesystem Type"]
    C --> D["Confirm Backup and Recovery Requirements"]
    D --> E["Select Supported Expansion Procedure"]
    E --> F["Expand Logical Volume"]
    F --> G["Expand Filesystem as Required"]
    G --> H["Verify LV and Filesystem Capacity"]
    H --> I["Verify Application Functionality"]
```

For conventional LVM-backed storage, logical volume expansion increases the capacity of the logical block device.

The filesystem must also be appropriately expanded before the additional capacity becomes available through normal filesystem operations.

Depending on the filesystem and administration utilities, these operations may be performed separately or through a supported integrated procedure.

### Relevant Administration Utilities

| Utility | General purpose |
|---|---|
| lvextend | Extend logical volume capacity. |
| lvresize | Modify logical volume capacity. |
| resize2fs | Resize supported ext-family filesystems. |
| xfs_growfs | Grow an XFS filesystem. |

The appropriate utility and procedure depend on the actual storage configuration.

Filesystem growth and reduction have different requirements and risks.

Not every filesystem supports shrinking, and reducing a logical volume without appropriately accounting for its filesystem can cause data loss.

### Implementation Boundary

The original Primary Lab Document identifies storage expansion as a future learning area.

No execution of lvextend, lvresize, resize2fs, or xfs_growfs is claimed as part of this foundational exercise.

No storage expansion procedure is presented as a completed practical activity.

---

## 17. Relationship to Guided Practice & Independent Troubleshooting

The foundational storage exercise established the inspection and capacity interpretation techniques used in subsequent troubleshooting activities.

Separate storage-related exercises include investigations involving:

- Filesystem capacity exhaustion.
- Inode exhaustion.
- Missing filesystem mounts.
- File and directory access.
- Application logging failures.
- Scheduled-task output failures.

These activities are documented separately from the original LVM inspection exercise.

### Guided Practice

The guided storage practice scenarios extend foundational storage knowledge through controlled troubleshooting procedures.

See [Guided Practice Scenarios](../04-troubleshooting/guided-practice/README.md).

### Independent Troubleshooting

The independent INC-006 ticket concerns an application logging failure involving multiple contributing conditions.

See [INC-006 — Application Logging Failure](../04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md).

The guided practice environment, independent incident environment, and original root LVM storage configuration must not be treated as the same storage device or filesystem.

Each activity's symptoms, commands, corrective actions, and verification results must be evaluated against its own documentation.

The successful foundational storage inspection is not substituted for missing remediation evidence in another exercise.

---

## 18. Security & Operational Considerations

### Confidentiality

Storage inspection commands can expose information about internal infrastructure and filesystem organization.

Potentially sensitive diagnostic information includes:

- Filesystem UUIDs.
- Device serial numbers.
- Storage labels.
- Internal mount points.
- Application directory structures.
- User-specific filesystem paths.
- Storage configuration details.

Diagnostic output should be reviewed before public disclosure.

This document reproduces only the storage names, approximate capacities, and relationships needed to explain the controlled lab environment.

No filesystem UUIDs, disk serial numbers, authentication secrets, or unrelated host-specific identifiers are reproduced.

The inspected source does not establish an encryption implementation or verification exercise.

### Integrity

Incorrect storage administration can damage filesystem structures, modify allocation metadata, or cause data loss.

Before modifying storage, administrators should:

- Confirm the intended device and mount point.
- Verify the affected volume group and logical volume.
- Inspect the current allocation.
- Identify the filesystem type.
- Confirm that the proposed operation is supported.
- Preserve appropriate backups and recovery options.
- Obtain necessary authorization.
- Verify the resulting configuration.

LVM metadata backups can preserve information about volume group and logical volume configuration.

They do not substitute for backups of filesystem contents or application data.

Recovery planning should account for both storage configuration metadata and the data stored within the affected filesystems.

Commands that initialize physical volumes, modify partitions, remove logical volumes, create filesystems, or alter filesystem capacity can have significant operational consequences.

Such commands should not be executed merely because a storage problem has been reported.

### Availability

Storage problems can affect operating system and application availability.

Potential consequences include:

- Failed application writes.
- Failed log updates.
- Package installation failures.
- Database operation failures.
- Scheduled-task failures.
- Service startup or runtime problems.
- Inability to create temporary files.

Removing files without understanding their purpose can disrupt applications or destroy diagnostic evidence.

Stopping processes to release open files can also affect dependent services and active users.

Storage expansion should account for filesystem requirements, operational dependencies, and recovery planning.

These considerations represent supplementary operational guidance rather than additional security controls implemented during the foundational storage exercise.

---

## 19. Documented Verification Results

| Verification activity | Recorded outcome |
|---|---|
| Virtual disk provisioning | 30 GB |
| Installer-configured LVM | Established |
| Block-device inspection | Completed |
| Filesystem capacity inspection | Completed |
| Physical volume inspection | Completed |
| Volume group inspection | Completed |
| Logical volume inspection | Completed |
| LVM partition identification | /dev/sda3 |
| Volume group identification | ubuntu-vg |
| Logical volume identification | ubuntu-lv |
| Root filesystem relationship | Identified |
| Approximate volume group capacity | 28 GB |
| Approximate logical volume capacity | 14 GB |
| Approximate unallocated VG capacity | 14 GB |
| Storage architecture interpretation | Completed |

The documented results establish successful inspection and interpretation of the server's LVM-based storage configuration.

The inspection commands do not independently establish:

- Filesystem structural integrity.
- Physical storage device health.
- Host storage device health.
- Storage performance.
- Application write performance.
- Comprehensive storage reliability.

Exact filesystem utilization, inode availability, storage performance, and hardware health measurements are not retained in the inspected primary storage passages.

---

## 20. Technical Skills Demonstrated

### Linux Storage Inspection

- Block-device enumeration.
- Partition identification.
- Storage hierarchy interpretation.
- Mount-point recognition.
- Filesystem capacity inspection.
- Human-readable capacity interpretation.

### LVM Inspection & Capacity Interpretation

- Physical volume identification.
- Volume group identification.
- Logical volume identification.
- LVM storage relationship interpretation.
- Volume group capacity inspection.
- Logical volume allocation inspection.
- Allocated versus unallocated capacity interpretation.

### Infrastructure Troubleshooting

- Establishing a storage configuration baseline.
- Distinguishing storage infrastructure layers.
- Selecting appropriate capacity inspection commands.
- Interpreting block-device and filesystem information.
- Recognizing the need for evidence before modifying storage.

### Supplementary Operational Knowledge

- Filesystem block capacity versus inode availability.
- Storage consumption investigation.
- Mount-point verification.
- Storage metadata and data backup distinctions.
- Storage expansion planning.
- Recognition of destructive administration risks.

The demonstrated practical LVM skills consist of inspection, architecture recognition, and capacity interpretation.

Supplementary knowledge is not presented as independently completed advanced storage administration.

---

## 21. Professional Relevance

The documented activities are relevant to entry-level Linux administration, Network Operations Center support, infrastructure operations, technical support, and application support.

Examples of related responsibilities include:

- Investigating storage-capacity alerts.
- Inspecting filesystem utilization.
- Identifying affected storage devices.
- Investigating failed application writes.
- Troubleshooting scheduled-task output failures.
- Recognizing filesystem and LVM capacity relationships.
- Collecting diagnostic evidence before storage changes.
- Escalating storage expansion requirements with supporting information.

Understanding the relationship between virtual disks, partitions, LVM allocation, and mounted filesystems supports more accurate investigation of infrastructure problems.

The exercise demonstrates foundational storage administration knowledge supported by practical inspection.

---

## 22. Documentation & Evidence

This document is based on the original Homelab 1 written records.

### Primary Source

- Lab-1 Primary Lab Document
  - Section 2: Lab environment.
  - Section 3: Ubuntu Server deployment and LVM architecture.
  - Section 8: System baseline and storage inspection.
  - Section 56: Final lab environment.
  - Section 57: Filesystem inspection and LVM recognition.
  - Section 60: Lab result and future storage expansion.

### Documented Evidence

The original written records establish:

- The provisioned virtual disk capacity.
- The approximate LVM capacity relationships.
- The LVM partition.
- The volume group name.
- The logical volume name.
- The root filesystem relationship.
- The five original storage inspection commands.

The storage architecture diagram reconstructs the documented approximate storage relationships.

The troubleshooting and expansion diagrams represent supplementary methodology rather than additional completed practical procedures.

Supplementary diagnostic commands and operational recommendations are identified separately from the original practical activities.

---

## 23. Lab Scope & Limitations

The documented exercise established foundational storage inspection within a controlled virtualization environment.

The inspected primary source passages do not retain:

- Complete original storage command output.
- Exact byte-level storage allocations.
- Complete partition-table information.
- Exact root filesystem type.
- Exact filesystem utilization percentages.
- Exact available filesystem capacity.
- Complete LVM attribute information.
- Original inode availability measurements.
- Physical storage health measurements.
- Storage performance benchmarks.

The following activities are not presented as completed procedures within this foundational storage exercise:

- Manual physical volume initialization.
- Manual volume group creation or extension.
- Manual logical volume creation.
- Logical volume expansion or reduction.
- Filesystem expansion or reduction.
- Filesystem integrity testing or repair.
- Partition-table modification.
- Physical storage health testing.
- Storage encryption configuration.
- LVM snapshot configuration.
- Storage redundancy configuration.
- Filesystem-capacity exhaustion remediation.
- Inode-exhaustion remediation.

Additional guided and independent storage troubleshooting activities are documented separately.

The original lab records contain inconsistent Ubuntu point releases of 24.04.4 and 24.04.5.

Ubuntu Server 24.04 LTS is therefore used throughout this documentation.

Dedicated screenshots and complete raw terminal output are not included in the relevant written storage records.

---

## 24. Final Status

**Status: Foundational practical exercises completed.**

The documented storage configuration incorporated:

- A 30 GB VirtualBox virtual disk.
- An LVM physical volume on `/dev/sda3`.
- The `ubuntu-vg` volume group.
- The `ubuntu-lv` logical volume.
- A mounted root filesystem.
- Approximately 14 GB of allocated logical volume capacity.
- Approximately 14 GB of unallocated volume group capacity.

The storage configuration was inspected using block-device, filesystem, and LVM inspection utilities.

The completed activities established a practical foundation for Linux storage troubleshooting, capacity interpretation, and future storage expansion.

---

## Related Documentation

- [System Administration Overview](README.md)
- [Ubuntu Server Virtual Machine Deployment](../01-server-deployment/virtual-machine-deployment.md)
- [Linux System Baseline & Resource Verification](../01-server-deployment/system-baseline.md)
- [Process & Service Management](process-and-service-management.md)
- [Users, Groups & Permissions](users-groups-and-permissions.md)
- [Package & File Management](package-and-file-management.md)
- [Logging & Log Analysis](logging-and-log-analysis.md)
- [Scheduled Task Administration](scheduled-task-administration.md)
- [Guided Practice Scenarios](../04-troubleshooting/guided-practice/README.md)
- [INC-006 — Application Logging Failure](../04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md)
- [Command Reference](../documentation/command-reference.md)
- [Troubleshooting Methodology](../documentation/troubleshooting-methodology.md)
