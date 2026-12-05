# Linux System Baseline & Resource Verification

## Overview

A hands-on Linux system administration exercise focused on establishing
a functional system baseline for an Ubuntu Server virtual machine
operating within Oracle VirtualBox.

Following successful server deployment and network configuration,
system identification, CPU resources, memory utilization, storage
allocation, process activity, and system performance were inspected.

The baseline provided a reference for subsequent Linux administration
and troubleshooting activities.

The exercise emphasized collecting and interpreting system information
before making configuration changes or implementing corrective actions.

The resulting documentation represents a configuration and inspection
baseline rather than a quantitative performance benchmark.

## Configuration Objectives

- Verify system identity and operating system information.
- Inspect the guest operating system architecture.
- Verify CPU architecture and available processing units.
- Inspect memory allocation and utilization.
- Evaluate available memory and swap usage.
- Identify block devices, partitions, and mount points.
- Inspect filesystem capacity and utilization.
- Identify LVM physical volumes, volume groups, and logical volumes.
- Distinguish filesystem free space from unallocated LVM capacity.
- Monitor system resource utilization and process activity.
- Interpret CPU idle percentage and system load averages.
- Identify processes consuming CPU or memory resources.
- Establish a reference for subsequent troubleshooting activities.

## Lab Environment

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 |
| Virtualization platform | Oracle VirtualBox 7.2.14 |
| Virtual machine name | Ubuntu-Server01 |
| Linux hostname | `ubuntu-server01` |
| Guest operating system | Ubuntu Server 24.04 LTS |
| Final CPU allocation | 2 vCPUs |
| Configured memory allocation | 3 GB RAM |
| Virtual disk capacity | 30 GB |
| Storage management | LVM |
| Network adapter mode | NAT |
| Primary network interface | `enp0s3` |
| IPv4 address | `10.0.2.15/24` |
| Default gateway | `10.0.2.2` |
| Exercise classification | Guided implementation and administration |

The environment represents the final documented server configuration.

Configured virtual hardware allocations are distinguished from the
resources reported as available within the guest operating system.

## Technologies & Tools

| Technology or Tool | Application |
|---|---|
| Ubuntu Server | Linux system administration |
| Oracle VirtualBox | Virtual infrastructure management |
| systemd | System identification and administration |
| `hostnamectl` | System identity inspection |
| `lscpu` | CPU architecture and topology inspection |
| `nproc` | Available processing-unit verification |
| `free` | Memory and swap inspection |
| `lsblk` | Block-device and storage topology inspection |
| `df` | Filesystem capacity and utilization |
| LVM utilities | Logical storage inspection |
| `top` | Periodically refreshed system and process monitoring |
| `uptime` | System uptime and load-average inspection |
| `ps` | Process enumeration and resource-based sorting |

## System Identification

### Hostname and Operating System Verification

The following command was executed to inspect system identity:

```bash
hostnamectl
```

The command provides system identification information that can include:

- Static hostname.
- Operating system and release information.
- Kernel version.
- System architecture.
- Virtualization environment.
- Machine and boot identifiers.

The documented Linux hostname was:

```text
ubuntu-server01
```

The virtual machine name configured in VirtualBox was:

```text
Ubuntu-Server01
```

The VirtualBox display name and Linux hostname represent separate
configuration values.

System identification helped confirm that administrative activities
were being performed against the intended server.

### Documented System Identity

| Parameter | Documented Configuration |
|---|---|
| Virtual machine name | Ubuntu-Server01 |
| Linux hostname | `ubuntu-server01` |
| Operating system | Ubuntu Server 24.04 LTS |
| Virtualization platform | Oracle VirtualBox |
| Exact kernel version | Not retained |
| Exact architecture output | Not retained |

The original written documentation records the use of `hostnamectl`
but does not reproduce its complete terminal output.

No specific kernel version, machine identifier, boot identifier,
or architecture output is presented as captured evidence.

## CPU Resource Verification

### CPU Architecture Inspection

The following command was executed:

```bash
lscpu
```

The command provides information about CPU architecture and the
processor topology visible to the guest operating system.

Relevant information can include:

- CPU architecture.
- Logical CPU count.
- Online CPU information.
- Socket and core topology.
- Threads per core.
- CPU vendor information.
- Virtualization-related information.

The command was used to inspect the processors visible to Ubuntu
and establish a CPU resource baseline.

Virtual CPU topology reported inside a guest operating system does
not necessarily represent the physical processor topology of the
Windows host.

The complete original `lscpu` output is not retained in the relevant
written documentation.

### Available Processing Units

Following remediation of the VirtualBox multi-vCPU boot failure,
the following command was executed:

```bash
nproc
```

Documented result:

```text
2
```

The result established that two processing units were available
to the calling process.

This was consistent with the intended two-vCPU configuration
assigned to Ubuntu-Server01.

The verification occurred following the virtualization recovery
procedure documented separately in this repository.

### CPU Configuration Summary

| Verification Area | Documented Outcome |
|---|---|
| Functional fallback configuration | 1 vCPU |
| Intended configuration | 2 vCPUs |
| Final operational configuration | 2 vCPUs |
| CPU architecture inspection | Completed using `lscpu` |
| Available processing units | `nproc` returned `2` |
| Successful guest startup | Confirmed |
| CPU stress testing | Not documented |

The successful `nproc` result verifies processing-unit availability.

It does not independently establish physical core allocation,
comprehensive CPU performance, or long-term stability.

## Memory & Swap Inspection

### Memory Utilization

The following command was executed:

```bash
free -h
```

The command displays memory and swap information in human-readable
units.

The virtual machine was configured with 3 GB of RAM.

The configured memory allocation is not necessarily identical to
the total usable memory reported by the guest operating system.

Kernel reservations and other system requirements can affect
the reported usable memory capacity.

### Memory Field Interpretation

| Field | Interpretation |
|---|---|
| `total` | Total usable memory reported by the system |
| `used` | Used or unavailable memory |
| `free` | Currently unused memory |
| `shared` | Memory primarily associated with tmpfs and shared memory |
| `buff/cache` | Memory associated with buffers and caches |
| `available` | Estimated memory available without additional swapping |

Modern versions of the `free` utility calculate used physical
memory as total memory minus available memory.

The exact calculation and displayed fields can vary between
utility versions.

Particular attention was given to available memory rather than
interpreting the free column in isolation.

Linux uses otherwise available memory for caching to improve
system performance.

A low free-memory value does not independently establish memory
exhaustion because portions of cached memory may be reclaimable.

The available-memory estimate provides a more useful starting
point when evaluating whether additional workloads can be
accommodated without additional swapping.

### Swap Inspection

The `free -h` output also provided visibility into swap utilization.

Relevant swap information includes:

- Total configured swap capacity.
- Currently used swap.
- Remaining unused swap capacity.

Swap usage was reviewed alongside available memory and overall
system activity.

Existing swap usage does not independently establish an active
memory-pressure condition.

Memory pages can remain in swap even after the conditions that
initially caused swapping have subsided.

Additional investigation may be required to determine whether
the system is actively moving memory pages between RAM and swap.

### Documented Memory Baseline

| Verification Area | Documented Outcome |
|---|---|
| Configured RAM allocation | 3 GB |
| Memory utilization inspection | Completed |
| Available memory inspection | Completed |
| Swap utilization inspection | Completed |
| Exact guest-reported memory total | Not retained |
| Exact available-memory value | Not retained |
| Exact swap capacity and usage | Not retained |

The original documentation establishes that memory and swap were
inspected but does not retain the numerical utilization measurements.

No specific memory-pressure condition or swap-related performance
problem is claimed as part of this baseline exercise.

## Storage & Filesystem Inspection

### Block-Device Inspection

The following command was executed:

```bash
lsblk
```

The command provides a hierarchical view of block devices and
their relationships.

The inspection was used to identify:

- Virtual disk devices.
- Disk partitions.
- Logical storage devices.
- Device sizes.
- Filesystem mount-point relationships.

The virtual machine was configured with a 30 GB virtual disk.

Ubuntu Server used Logical Volume Manager (LVM) for storage
allocation.

### Documented Storage Architecture

The original lab documentation records the following approximate
storage relationship:

```mermaid
flowchart TD
    A["30 GB Virtual Disk"]
    B["/dev/sda3 - Approx. 28 GB"]
    C["LVM Physical Volume"]
    D["ubuntu-vg - Approx. 28 GB"]
    E["ubuntu-lv - Approx. 14 GB"]
    F["Unallocated VG Capacity - Approx. 14 GB"]
    G["Root Filesystem /"]

    A --> B
    B --> C
    C --> D
    D --> E
    D --> F
    E --> G
```

The diagram represents the documented LVM storage relationship.

It does not reproduce the complete partition table or every
filesystem and mount point created during installation.

Storage capacities preserve the approximate GB terminology
used in the original written documentation.

They are not presented as exact byte counts or independently
verified GiB measurements.

### Filesystem Capacity Inspection

The following command was executed:

```bash
df -h
```

The command displays capacity and utilization information for
mounted filesystems in human-readable units.

Relevant information includes:

- Filesystem identifier.
- Filesystem capacity.
- Used filesystem space.
- Available filesystem space.
- Utilization percentage.
- Mount point.

The command was used to inspect filesystem capacity independently
of the underlying block-device structure.

### Block Devices vs. Filesystems

| Command | Inspection Scope |
|---|---|
| `lsblk` | Block devices and logical storage relationships |
| `df -h` | Capacity and utilization of mounted filesystems |

A virtual disk can contain multiple partitions, logical volumes,
and filesystems.

The total virtual disk capacity therefore does not necessarily
equal the capacity available within the root filesystem.

Likewise, the size of a logical volume does not necessarily
equal the usable filesystem capacity reported by `df -h`.

Filesystem metadata, reserved space, and other filesystem-specific
conditions can affect reported capacity and availability.

## Logical Volume Manager Inspection

The LVM configuration was investigated using the following commands:

```bash
sudo pvs
sudo vgs
sudo lvs
```

These commands were used to identify the relationships between
physical volumes, volume groups, and logical volumes.

| Command | Inspection Scope |
|---|---|
| `sudo pvs` | LVM physical volumes and associated volume groups |
| `sudo vgs` | Volume group capacity and unallocated space |
| `sudo lvs` | Logical volume configuration and capacity |

### Physical Volume Inspection

The `pvs` command provides information about LVM physical volumes.

Relevant information can include:

- Physical volume device.
- Associated volume group.
- Physical volume capacity.
- Unallocated physical volume space.

The documented LVM backing partition was:

```text
/dev/sda3
```

The partition was approximately 28 GB and formed the basis
of the documented LVM storage configuration.

### Volume Group Inspection

The `vgs` command provides information about LVM volume groups.

Relevant information can include:

- Volume group name.
- Number of physical volumes.
- Number of logical volumes.
- Total volume group capacity.
- Unallocated volume group capacity.

The documented volume group was:

```text
ubuntu-vg
```

Its approximate capacity was 28 GB.

Approximately 14 GB remained unallocated within the volume group
according to the original written storage description.

### Logical Volume Inspection

The `lvs` command provides information about LVM logical volumes.

Relevant information can include:

- Logical volume name.
- Associated volume group.
- Logical volume attributes.
- Logical volume capacity.

The documented logical volume was:

```text
ubuntu-lv
```

The logical volume was approximately 14 GB and supported the
root filesystem.

### Documented LVM Configuration

| Storage Component | Documented Configuration |
|---|---|
| Virtual disk | 30 GB |
| LVM backing partition | `/dev/sda3` |
| Approximate backing partition capacity | 28 GB |
| Volume group | `ubuntu-vg` |
| Approximate volume group capacity | 28 GB |
| Logical volume | `ubuntu-lv` |
| Approximate logical volume capacity | 14 GB |
| Approximate unallocated VG capacity | 14 GB |
| Root filesystem mount point | `/` |

### Storage Capacity Interpretation

The documented storage configuration demonstrates that storage
capacity exists at multiple infrastructure layers.

| Capacity Type | Interpretation |
|---|---|
| Virtual disk capacity | Capacity assigned to the virtual disk |
| Partition capacity | Space assigned to a disk partition |
| Volume group capacity | Storage managed by an LVM volume group |
| Logical volume capacity | Storage allocated to a logical volume |
| Unallocated VG capacity | Space not assigned to logical volumes |
| Filesystem available space | Available space within a mounted filesystem |

Unallocated volume group capacity is not automatically available
for ordinary file creation within the root filesystem.

Making additional LVM capacity available to an existing filesystem
can require logical volume extension and filesystem resizing.

No logical volume extension or filesystem resizing is documented
as part of this system baseline exercise.

The storage configuration was inspected rather than expanded.

## System Performance Monitoring

### System Activity Inspection

The following command was executed:

```bash
top
```

The command provides a periodically refreshed view of system
resource utilization and process activity.

It is commonly used for interactive performance monitoring,
but its displayed values are based on sampled or calculated
measurements rather than continuous instantaneous observation.

The documented inspection incorporated:

- CPU idle percentage.
- Available memory.
- Swap utilization.
- System load averages.
- Running and sleeping process categories.
- Stopped and zombie process categories.
- Processes consuming CPU or memory resources.

The purpose was to establish familiarity with normal system
activity before investigating potential performance problems.

Inspection of a process-state category does not establish
that processes in that category were present.

### CPU Utilization Interpretation

The CPU summary displayed by `top` can include:

| Field | Interpretation |
|---|---|
| `us` | CPU time executing non-niced user-space workloads |
| `sy` | CPU time executing kernel workloads |
| `ni` | CPU time executing niced user-space workloads |
| `id` | CPU idle time |
| `wa` | CPU time accounted as waiting for I/O |
| `hi` | Hardware interrupt processing |
| `si` | Software interrupt processing |
| `st` | Virtual CPU time unavailable while the hypervisor services other work |

CPU idle percentage was specifically reviewed during the
documented performance inspection.

A low idle percentage can indicate substantial non-idle CPU
activity, but it does not independently establish the cause
of a performance problem.

I/O wait represents CPU accounting information associated
with outstanding I/O conditions.

It is not a direct measurement of disk utilization, disk
throughput, or storage latency.

Steal time represents time during which a virtual CPU is
waiting for execution while the hypervisor services other work.

Elevated steal time can provide a starting point for investigating
host-side CPU resource contention in virtualized environments.

These additional CPU fields are included as supplementary
interpretation guidance rather than separately documented
measurements from the original exercise.

### Process-State Inspection

The `top` interface also provided visibility into process states.

Common Linux process states include:

| State | Interpretation |
|---|---|
| `R` | Running or runnable |
| `S` | Interruptible sleep |
| `D` | Uninterruptible sleep |
| `T` | Stopped |
| `Z` | Zombie |

A process in a sleeping state is not necessarily experiencing
a fault.

Sleeping processes commonly wait for events or resources before
continuing execution.

A zombie process has terminated but retains a process-table
entry until its termination status is collected.

Process states must be interpreted alongside workload behavior,
resource utilization, and the affected service.

The original documentation records process-state inspection
but does not establish that abnormal process states were
encountered during baseline creation.

Process signals, termination, job control, and service
management are separate administration activities.

## System Uptime & Load Average

### Uptime Inspection

The following command was executed:

```bash
uptime
```

The command provides a concise view of information that can include:

- Current system time.
- Time elapsed since system startup.
- Number of recorded user login sessions.
- System load averages.

The reported user count reflects recorded login sessions
rather than necessarily representing unique individual users.

Multiple sessions associated with the same user can affect
the displayed count.

The command was used alongside `top` to establish a system
performance reference.

### Load Average Interpretation

Linux load averages represent exponentially weighted averages
of tasks that are runnable or in uninterruptible sleep.

The reported values correspond to three conventional time
periods.

| Time Period | Interpretation |
|---|---|
| 1 minute | Recent workload trend |
| 5 minutes | Intermediate workload trend |
| 15 minutes | Longer-term workload trend |

These values are exponentially weighted measurements rather
than simple arithmetic averages over fixed time windows.

Load average is not a direct CPU utilization percentage.

Runnable tasks and tasks in uninterruptible sleep can both
contribute to Linux load averages.

Consequently, elevated load averages can reflect CPU demand,
resource contention, or tasks waiting in uninterruptible states.

### Load Average Relative to CPU Capacity

The final documented virtual machine configuration contained
two operational virtual CPUs.

Available CPU capacity provides useful context when interpreting
system load averages.

For a sustained, primarily CPU-bound workload, a load average
near `2.00` on a two-vCPU system can indicate demand approaching
the available CPU capacity.

A sustained load above that level may indicate additional
runnable work waiting for CPU resources.

These interpretations depend on workload characteristics,
CPU scheduling, and the availability of processing resources.

Tasks in uninterruptible sleep can increase load averages
without producing equivalent CPU utilization.

Load averages should therefore be evaluated alongside CPU
activity, I/O conditions, memory availability, and process states.

The numerical examples are supplementary interpretation guidance.

They do not represent measured load-average values from the
original lab.

### Workload Trend Interpretation

| Load Pattern | Possible Interpretation |
|---|---|
| Recent load higher than longer-term load | Increasing workload |
| Recent load lower than longer-term load | Decreasing workload |
| Similar values across all periods | Relatively consistent workload |

These patterns provide investigation context rather than
definitive conclusions about system health.

The exact original uptime duration and load-average values
are not retained in the written lab documentation.

## Process Resource Inspection

The broader performance-monitoring exercise included identifying
processes consuming CPU and memory resources.

### CPU-Based Process Sorting

The following command was executed:

```bash
ps aux --sort=-%cpu | head
```

The command displays process information sorted by descending
reported CPU utilization.

The `head` utility displays the first ten lines by default.

With the normal process-list header present, this produces
the header and up to nine process entries.

The resulting view helps identify processes with relatively
high reported CPU utilization.

The `%CPU` value reported by `ps` is generally calculated
using accumulated CPU time relative to the process lifetime.

It should not be treated as identical to the interval-based
CPU activity displayed by `top`.

### Memory-Based Process Sorting

The following command was executed:

```bash
ps aux --sort=-%mem | head
```

The command displays process information sorted by descending
reported memory utilization.

The `%MEM` field represents resident memory usage relative
to physical memory as reported by the utility.

The resulting view helps identify processes with relatively
high resident memory consumption.

Shared memory can affect interpretation when comparing
memory utilization across multiple processes.

Summing resident memory values across processes can count
shared memory more than once.

The process list was used for investigation rather than
automatically treating high resource consumption as a fault.

### Process Inspection Summary

| Command | Diagnostic Purpose |
|---|---|
| `top` | Inspect periodically refreshed system and process activity |
| `uptime` | Inspect system uptime and load averages |
| `ps aux --sort=-%cpu` | Sort processes by reported CPU utilization |
| `ps aux --sort=-%mem` | Sort processes by reported memory utilization |

The exercise reinforced that resource-consuming processes
should be identified and investigated before corrective
actions are considered.

No process was identified as malicious or defective solely
because of its resource consumption during this exercise.

## Performance Troubleshooting Methodology

The baseline inspection activities provide a foundation
for structured performance troubleshooting.

```mermaid
flowchart TD
    A["Reported Performance Problem"]
    B["Inspect top and uptime"]
    C["Evaluate CPU and Load"]
    D["Evaluate Memory and Swap"]
    E["Identify Resource-Consuming Processes"]
    F["Inspect Specific Processes"]
    G["Determine Appropriate Next Action"]

    A --> B
    B --> C
    B --> D
    C --> E
    D --> E
    E --> F
    F --> G
```

The diagram represents a consolidated diagnostic methodology
derived from the documented system inspection activities.

It does not represent a separately completed performance
incident or an exact timestamped command sequence.

### Diagnostic Interpretation

| Observed Condition | Investigation Focus |
|---|---|
| Low CPU idle percentage | CPU activity and other non-idle CPU states |
| Elevated load average | Runnable tasks and uninterruptible waits |
| Low available memory | Memory pressure and process consumption |
| Significant swap usage | Memory history and active paging behavior |
| High I/O wait | Storage and other I/O-related conditions |
| Elevated steal time | Potential host-side CPU contention |
| High filesystem utilization | Filesystem capacity and storage consumption |
| High process CPU usage | Process purpose and workload behavior |
| High process memory usage | Application memory requirements |

These relationships provide investigation starting points.

No individual resource measurement independently establishes
the complete root cause of a performance problem.

## Supplementary Diagnostic Commands

The following commands provide additional inspection options
for similar Linux system baseline investigations.

Unless explicitly identified elsewhere, these commands are
supplementary examples rather than additional procedures
confirmed as executed during the original baseline exercise.

### System Information

```bash
uname -r
cat /etc/os-release
```

| Command | Purpose |
|---|---|
| `uname -r` | Display the running kernel release |
| `cat /etc/os-release` | Inspect operating system identification |

These commands can supplement `hostnamectl` when collecting
specific operating system and kernel information.

### CPU Topology

```bash
lscpu -e
nproc --all
```

| Command | Purpose |
|---|---|
| `lscpu -e` | Display detailed logical CPU topology |
| `nproc --all` | Report installed processing units |

The results may differ from the processing units available
to a particular process because of resource restrictions
or CPU availability conditions.

### Memory and Paging Activity

```bash
swapon --show
vmstat 1 5
```

| Command | Purpose |
|---|---|
| `swapon --show` | Inspect active swap devices and files |
| `vmstat 1 5` | Produce five reports with a one-second interval |

The `vmstat` command can provide additional visibility into:

- Runnable and blocked processes.
- Memory availability.
- Swap activity.
- Block-device I/O.
- CPU activity.

In the first `vmstat` report, applicable activity statistics
are averaged over the time since the system was started.

Process and memory fields represent current observations
rather than averages since boot.

Subsequent reports provide interval-based activity statistics
for applicable fields.

This distinction is important when investigating current
resource pressure rather than historical system activity.

### Filesystem and Inode Inspection

```bash
lsblk -f
df -hT
df -i
```

| Command | Purpose |
|---|---|
| `lsblk -f` | Inspect filesystem information associated with block devices |
| `df -hT` | Inspect filesystem capacity and filesystem types |
| `df -i` | Inspect filesystem inode utilization |

Filesystem capacity and inode availability represent different
resource conditions.

On filesystems with limited available inodes, inode exhaustion
can prevent the creation of new files even when unused
data-block capacity remains.

These commands are included as supplementary diagnostic options.

No inode-exhaustion incident is claimed as part of this
system baseline exercise.

Detailed storage-related fault investigation and remediation
are separate administration activities.

## Documented Verification Results

| Verification Area | Documented Outcome |
|---|---|
| System identity inspection | Completed |
| Operating system identification | Ubuntu Server 24.04 LTS |
| Linux hostname | `ubuntu-server01` |
| CPU architecture inspection | Completed |
| Available processing units | 2 |
| Configured RAM allocation | 3 GB |
| Memory utilization inspection | Completed |
| Available memory inspection | Completed |
| Swap utilization inspection | Completed |
| Virtual disk capacity | 30 GB |
| Block-device inspection | Completed |
| Filesystem utilization inspection | Completed |
| Physical volume inspection | Completed |
| Volume group inspection | Completed |
| Logical volume inspection | Completed |
| Approximate VG capacity | 28 GB |
| Approximate logical volume capacity | 14 GB |
| Approximate unallocated VG capacity | 14 GB |
| Interactive system monitoring | Completed |
| Uptime inspection | Completed |
| Load-average inspection | Completed |
| Process-state inspection | Completed |
| CPU-based process sorting | Completed |
| Memory-based process sorting | Completed |

The documented results establish that system resources and
configuration were inspected across multiple infrastructure
layers.

Exact memory utilization, filesystem utilization, CPU idle
percentage, uptime duration, and load-average measurements
are not retained in the relevant written documentation.

The baseline therefore provides a documented configuration
and inspection reference rather than a complete numerical
performance benchmark.

## Evidence-Based Administration

The system baseline exercise emphasizes collecting and
interpreting system information before making changes.

Important technical distinctions include:

- Configured virtual hardware is distinct from guest-reported
  resource availability.
- Available memory is more informative than free memory alone
  when evaluating potential memory pressure.
- Existing swap usage does not independently establish active
  paging or memory exhaustion.
- Virtual disk capacity is distinct from filesystem capacity.
- Unallocated LVM capacity is distinct from filesystem free space.
- Load average is not a CPU utilization percentage.
- High resource consumption does not independently establish
  defective or malicious process behavior.
- Successful system inspection does not establish comprehensive
  performance or security validation.

The documented inspection activities established a reference
for subsequent troubleshooting without requiring unnecessary
configuration changes.

## Supplementary Security Considerations

### Confidentiality

System inspection commands can expose environment-specific
information that may not be appropriate for public disclosure.

Potentially sensitive information includes:

- Machine and boot identifiers.
- Hostnames and infrastructure identifiers.
- Hardware identification information.
- Filesystem UUIDs.
- Local filesystem paths.
- Usernames and process command lines.
- Installed software and kernel information.

Process command lines can contain sensitive arguments,
including authentication tokens or credentials.

Diagnostic output should therefore be reviewed before being
included in public documentation.

This document includes only the lab configuration information
necessary to explain the system baseline activities.

Raw machine identifiers, credentials, private keys, and
unnecessary host-specific information are not reproduced.

### Integrity

A reliable configuration baseline supports identification of
unexpected changes to system configuration and resource allocation.

System identity should be verified before performing
administrative operations.

Storage inspection is particularly important before modifying
partitions, logical volumes, or filesystems.

Incorrect storage modifications can affect filesystem integrity
or result in data loss.

The LVM commands used during this exercise were inspection
procedures rather than storage modification procedures.

No partition changes, logical volume extensions, or filesystem
resizing are claimed as part of baseline creation.

The documented baseline does not represent an automated
configuration integrity monitoring or file integrity monitoring
implementation.

### Availability

CPU, memory, storage, and process conditions can affect
server availability.

Potential operational impacts include:

- CPU resource contention.
- Memory exhaustion.
- Excessive paging activity.
- Filesystem capacity exhaustion.
- Inode exhaustion.
- Storage-related performance degradation.
- Application or service instability.

Establishing a system baseline provides context for identifying
resource-related conditions during subsequent troubleshooting.

Corrective actions should be based on observed evidence rather
than isolated resource measurements.

Terminating processes, modifying storage, or changing resource
allocations without sufficient investigation can introduce
additional availability problems.

These considerations represent supplementary operational
guidance rather than additional incidents or controls
implemented during the original exercise.

## Key Administrative Findings

- System identity and guest resource availability should be
  verified before administrative changes.
- Memory, swap, CPU activity, and load averages require
  correlated interpretation.
- Block-device structure, LVM allocation, and filesystem
  utilization require different inspection tools.
- Process resource consumption should be investigated before
  termination or service-control actions.
- A configuration and inspection baseline provides context
  for subsequent infrastructure troubleshooting.
- Diagnostic evidence should be collected and interpreted
  before implementing corrective actions.

## Technical Skills Demonstrated

### Linux System Administration

- System identification
- Operating system inspection
- CPU architecture inspection
- Guest CPU availability verification
- Memory and swap inspection
- Linux command-line administration

### Storage Administration

- Block-device inspection
- Partition and mount-point identification
- Filesystem utilization inspection
- LVM physical volume inspection
- LVM volume group inspection
- LVM logical volume inspection
- Storage capacity interpretation

### Performance Monitoring

- Interactive system monitoring
- CPU utilization interpretation
- Available-memory interpretation
- Swap utilization inspection
- System uptime inspection
- Load-average interpretation
- Process-state inspection
- CPU-based process sorting
- Memory-based process sorting

### Infrastructure Troubleshooting

- System baseline establishment
- Resource availability verification
- Performance investigation methodology
- Resource-related diagnostic interpretation
- Evidence-based administrative decision-making

### Security & Operational Awareness

- Diagnostic information confidentiality
- System identity verification
- Storage configuration integrity awareness
- Resource availability assessment
- Operational impact awareness

## Professional Relevance

This exercise demonstrates practical Linux administration and
system-monitoring skills relevant to:

- Network Operations Center (NOC) Technician
- Linux Support Technician
- Linux Support Engineer
- Technical Support Engineer
- IT Infrastructure Support
- Junior Linux System Administrator

The exercise emphasizes collecting system information,
interpreting resource utilization, and identifying potential
performance-related conditions before implementing changes.

These skills are applicable to server health checks,
infrastructure monitoring, technical support investigations,
and initial performance troubleshooting.

## Documentation & Evidence

This document is based on the original written Homelab 1
implementation and administration records.

Relevant sections of the primary lab document include:

- Section 2 — Lab environment.
- Section 3 — Ubuntu Server deployment and LVM storage.
- Section 8 — System baseline.
- Section 9 — Virtualization troubleshooting and CPU verification.
- Section 10 — Process administration.
- Section 11 — System performance and process monitoring.
- Section 56 — Final lab environment.

The documented commands represent activities recorded during
the guided lab.

The `nproc` result of `2` is retained as a documented observation.

The storage architecture and performance investigation diagrams
are reconstructed technical representations rather than captured
screenshots or raw command-output exports.

Supplementary command examples and technical interpretation
guidance are distinguished from documented lab execution.

Dedicated screenshots and complete numerical performance
measurements are not included in the relevant written
lab documentation.

## Lab Scope & Limitations

This exercise was completed within a controlled local
virtualization environment.

The activities represent guided practical implementation
and administration rather than professional production
experience or an independently completed investigation.

The original lab records contain inconsistent Ubuntu point
releases of 24.04.4 and 24.04.5.

Ubuntu Server 24.04 LTS is therefore used throughout this
documentation.

The recorded virtual hardware allocations represent the
documented final environment.

Exact guest-reported CPU topology, usable memory capacity,
swap utilization, filesystem utilization, CPU idle percentage,
uptime duration, and load-average values are not retained
in the relevant written documentation.

LVM storage capacities are approximate documented values
rather than newly captured command output.

The exercise establishes a configuration and inspection
baseline rather than a quantitative performance benchmark.

No CPU stress testing, memory stress testing, storage
benchmarking, long-term performance monitoring, or automated
monitoring deployment is claimed.

No logical volume extension, filesystem resizing, or actual
performance-related incident remediation is presented as part
of the completed baseline activities.

Supplementary diagnostic commands and security considerations
are not presented as additional completed lab activities.

## Final Status

The Ubuntu Server system configuration and inspection baseline
was successfully established.

The final documented environment incorporated:

- Ubuntu Server 24.04 LTS.
- Oracle VirtualBox 7.2.14.
- Two operational virtual CPUs.
- 3 GB configured RAM.
- A 30 GB virtual disk.
- LVM-based storage.
- Functional NAT networking.
- Persistent DHCP-based network configuration.

System identity, CPU resources, memory, swap, block devices,
filesystems, LVM storage, process activity, and system
performance were inspected.

The completed baseline provided a foundation for subsequent
Linux process administration, service management, storage
administration, remote administration, and structured
troubleshooting exercises.

---

## Related Documentation

- [Ubuntu Server Virtual Machine Deployment](virtual-machine-deployment.md)
- [Virtualization Troubleshooting & Host Compatibility](virtualization-troubleshooting.md)
- [Linux Network Configuration & Connectivity Verification](network-configuration.md)
