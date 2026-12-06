
# Linux System Baseline & Resource Verification

## Overview

A hands-on Linux system administration exercise focused on establishing a functional system baseline for an Ubuntu Server virtual machine operating within Oracle VirtualBox.

Following server deployment and network configuration, system identity, CPU resources, memory utilization, storage allocation, process activity, and system performance were inspected.

The baseline provided a reference for subsequent Linux administration, resource investigation, service management, and troubleshooting activities.

The exercise emphasized collecting and interpreting system information before implementing configuration changes or corrective actions.

The resulting documentation represents a configuration and inspection baseline rather than a quantitative performance benchmark.

## Configuration Objectives

- Verify system identity and operating system information.
- Inspect CPU architecture and available processing units.
- Inspect memory allocation, available memory, and swap utilization.
- Identify block devices, partitions, and mount points.
- Inspect filesystem capacity and utilization.
- Identify LVM physical volumes, volume groups, and logical volumes.
- Distinguish filesystem available space from unallocated LVM capacity.
- Monitor system resource utilization and process activity.
- Interpret CPU idle percentage and system load averages.
- Identify running, sleeping, stopped, and zombie processes.
- Identify processes consuming CPU or memory resources.
- Establish a repeatable performance troubleshooting methodology.

## 1. Lab Environment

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
| Address assignment | DHCP |
| Observed IPv4 address | `10.0.2.15/24` |
| Default gateway | `10.0.2.2` |
| Exercise classification | Foundational guided implementation and administration |
| Lab period | August–September 2026 |

The environment represents the final documented server configuration.

Configured virtual hardware allocations are distinguished from the resources reported as available within the guest operating system.

Ubuntu Server 24.04 LTS is used throughout this documentation because the original lab records contain inconsistent point-release references.

## 2. Technologies & Tools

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

## 3. System Baseline Architecture

The baseline investigation covered several complementary areas of the Linux operating system.

```mermaid
flowchart TD
    A["Ubuntu-Server01"]
    B["System Identity"]
    C["CPU Resources"]
    D["Memory and Swap"]
    E["Storage and Filesystems"]
    F["Performance and Processes"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F

    B --> G["hostnamectl"]
    C --> H["lscpu / nproc"]
    D --> I["free -h"]
    E --> J["lsblk / df / LVM Utilities"]
    F --> K["top / uptime / ps"]
```

Each inspection area provides a different view of system configuration or runtime behavior.

Collecting information across these areas helps establish context before investigating a reported infrastructure problem.

## 4. System Identification

### Hostname and Operating System Verification

The following command was executed to inspect system identity:

```bash
hostnamectl
```

Depending on the operating system and configuration, the command can display:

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

The VirtualBox display name and Linux hostname represent separate configuration values.

System identification helped establish that administrative activities were being performed against the intended server.

### Documented System Identity

| Parameter | Documented Configuration |
|---|---|
| Virtual machine name | Ubuntu-Server01 |
| Linux hostname | `ubuntu-server01` |
| Operating system | Ubuntu Server 24.04 LTS |
| Virtualization platform | Oracle VirtualBox |
| Exact kernel version | Not retained |
| Exact architecture output | Not retained |

The original written documentation records the use of `hostnamectl` but does not reproduce its complete terminal output.

No specific kernel version, machine identifier, boot identifier, or architecture output is presented as captured evidence.

## 5. CPU Resource Verification

### CPU Architecture Inspection

The following command was executed:

```bash
lscpu
```

The command provides information about CPU architecture and processor topology visible to the guest operating system.

Relevant information can include:

- CPU architecture.
- Logical CPU count.
- Online CPU information.
- Socket and core topology.
- Threads per core.
- CPU vendor information.
- Virtualization-related information.

The command was used to inspect the processors visible to Ubuntu and establish a CPU resource baseline.

Virtual CPU topology reported inside a guest operating system does not necessarily represent the physical processor topology of the Windows host.

The complete original `lscpu` output is not retained.

### Available Processing Units

Following remediation of the VirtualBox multi-vCPU boot failure, the following command was executed:

```bash
nproc
```

Documented result:

```text
2
```

The result established that two processing units were available to the calling process, consistent with the intended two-vCPU configuration assigned to Ubuntu-Server01.

This verification occurred during the virtualization recovery procedure documented separately in [Virtualization Troubleshooting](virtualization-troubleshooting.md).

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

The successful `nproc` result establishes processing-unit availability.

It does not independently establish physical core allocation, comprehensive CPU performance, or long-term stability.

## 6. Memory & Swap Inspection

### Memory Utilization

The following command was executed:

```bash
free -h
```

The command displays memory and swap information in human-readable units.

The virtual machine was configured with 3 GB of RAM.

Configured memory allocation is not necessarily identical to the total usable memory reported by the guest operating system.

Kernel reservations and other system requirements can affect reported usable memory capacity.

### Memory Field Interpretation

| Field | Interpretation |
|---|---|
| `total` | Total usable memory reported by the system |
| `used` | Used or unavailable memory |
| `free` | Currently unused memory |
| `shared` | Memory primarily associated with tmpfs and shared memory |
| `buff/cache` | Memory associated with buffers and caches |
| `available` | Estimated memory available for new workloads without additional swapping |

Modern versions of the `free` utility calculate used physical memory as total memory minus available memory.

Displayed fields and calculations can vary between utility versions.

Particular attention was given to available memory rather than interpreting the free-memory column in isolation.

Linux uses memory for caching to improve system performance.

A low free-memory value does not independently establish memory exhaustion because portions of cached memory may be reclaimable.

Available memory provides a more useful starting point when evaluating whether additional workloads can be accommodated without additional swapping.

### Swap Inspection

The `free -h` output also provided visibility into swap utilization.

Relevant swap information includes:

- Total configured swap capacity.
- Currently used swap.
- Remaining unused swap capacity.

Swap utilization was reviewed alongside available memory and overall system activity.

Existing swap usage does not independently establish an active memory-pressure condition.

Previously swapped pages can remain in swap even after memory pressure has decreased.

Evaluating current memory pressure may require additional observations of available memory, swap activity, workload behavior, and system responsiveness.

### Documented Memory Baseline

| Verification Area | Result |
|---|---|
| Configured RAM | 3 GB |
| Memory inspection | Completed |
| Available memory | Reviewed |
| Swap utilization | Reviewed |
| Exact guest-reported usable memory | Not retained |
| Exact available memory | Not retained |
| Exact swap capacity and utilization | Not retained |
| Memory stress testing | Not documented |

The exercise established practical memory inspection and interpretation skills rather than a quantitative memory performance benchmark.

## 7. Storage & Filesystem Inspection

### Block Device Inspection

The following command was executed:

```bash
lsblk
```

The command provides a hierarchical view of block devices and their relationships.

Relevant information can include:

- Virtual disks.
- Disk partitions.
- Logical volumes.
- Device capacities.
- Device types.
- Associated mount points.

The command was used to inspect the relationship between the virtual disk, partitions, LVM storage, and mounted filesystems.

### Filesystem Capacity Inspection

The following command was executed:

```bash
df -h
```

The command displays filesystem capacity and utilization in human-readable units.

| Field | Interpretation |
|---|---|
| `Filesystem` | Filesystem or associated device |
| `Size` | Reported filesystem capacity |
| `Used` | Used filesystem space |
| `Avail` | Space available to unprivileged users |
| `Use%` | Reported filesystem utilization percentage |
| `Mounted on` | Filesystem mount point |

Filesystem metadata, reserved blocks, and rounding can affect the displayed values.

The reported utilization percentage is not necessarily calculated by simply dividing the displayed used capacity by the displayed total capacity.

### Block Devices vs. Filesystems

| Command | Primary Purpose |
|---|---|
| `lsblk` | Inspect block-device topology and storage allocation |
| `df -h` | Inspect mounted filesystem capacity and utilization |

A block device can exist without containing a mounted filesystem.

A logical volume can also have a different capacity from the filesystem residing within it.

The two commands provide complementary rather than interchangeable storage views.

## 8. Logical Volume Manager Inspection

Ubuntu Server was installed using Logical Volume Manager.

LVM provides an abstraction between underlying block devices and logical storage allocations.

### Documented Storage Layout

| Storage Component | Approximate Capacity |
|---|---|
| Virtual disk | 30 GB |
| LVM partition (`/dev/sda3`) | 28 GB |
| Volume group (`ubuntu-vg`) | 28 GB |
| Logical volume (`ubuntu-lv`) | 14 GB |
| Unallocated volume group capacity | 14 GB |
| Root filesystem mount point | `/` |

The capacities are approximate values retained in the original written documentation.

They are not exact measurements reconstructed from complete raw terminal output.

### LVM Storage Architecture

```mermaid
flowchart TD
    A["Virtual Disk - 30 GB"]
    B["/dev/sda3 - Approx. 28 GB"]
    C["LVM Physical Volume"]
    D["ubuntu-vg - Approx. 28 GB"]
    E["ubuntu-lv - Approx. 14 GB"]
    F["Unallocated VG Capacity - Approx. 14 GB"]
    G["Root Filesystem /"]

    A --> B --> C --> D
    D --> E --> G
    D --> F
```

The diagram represents the documented LVM allocation rather than a complete disk partition inventory.

### Physical Volume Inspection

```bash
sudo pvs
```

Used to inspect LVM physical volumes and their associated storage information.

### Volume Group Inspection

```bash
sudo vgs
```

Used to inspect volume groups, allocated capacity, and remaining unallocated capacity.

### Logical Volume Inspection

```bash
sudo lvs
```

Used to inspect logical volumes and their allocated capacity.

### Storage Allocation Distinctions

| Storage Layer | Meaning |
|---|---|
| Virtual disk capacity | Storage capacity presented to the guest |
| Physical volume | Block storage initialized for LVM |
| Volume group | Storage pool assembled from physical volumes |
| Logical volume | Storage allocated from a volume group |
| Filesystem capacity | Capacity managed by the filesystem |
| Filesystem available space | Space available for additional filesystem data |
| Unallocated VG capacity | Storage not currently assigned to logical volumes |

Unallocated volume group capacity is not immediately available as free space inside the root filesystem.

Using that capacity may require extending an appropriate logical volume and growing its filesystem using supported procedures.

No logical volume extension or filesystem resizing was performed as part of the documented baseline exercise.

The virtual disk capacity also does not independently establish the amount of physical storage consumed on the Windows host.

Detailed storage concepts and administration procedures are available in [Storage and Filesystem Management](../02-system-administration/storage-and-filesystem-management.md).

## 9. System Performance Monitoring

The original lab established a performance inspection baseline using:

```bash
top
uptime
```

These commands were used to inspect system activity, resource utilization, and workload behavior.

### Performance Monitoring Areas

| Metric | Investigation Purpose |
|---|---|
| Load averages | Evaluate recent system workload |
| CPU idle percentage | Inspect CPU utilization |
| Available memory | Evaluate memory availability |
| Swap utilization | Identify swap consumption |
| Process states | Inspect running, sleeping, stopped, and zombie processes |
| Process resource utilization | Identify CPU- or memory-consuming processes |

All six monitoring areas were reviewed during the foundational lab.

Exact numerical performance measurements are not retained in the relevant written documentation.

### CPU Utilization

The `top` utility displays CPU activity across several categories.

Common categories include:

| Field | Interpretation |
|---|---|
| `us` | CPU time executing user-space processes |
| `sy` | CPU time executing kernel-space activity |
| `ni` | CPU time executing niced user-space processes |
| `id` | Idle CPU time |
| `wa` | CPU time accounted as waiting for I/O |
| `hi` | CPU time servicing hardware interrupts |
| `si` | CPU time servicing software interrupts |
| `st` | CPU time taken by the hypervisor for other virtual workloads |

CPU idle percentage was specifically reviewed during the original exercise.

The remaining fields are included as supplementary interpretation guidance.

A low CPU idle percentage can indicate substantial CPU activity.

However, CPU utilization should be interpreted alongside workload requirements, load averages, process activity, and system responsiveness.

I/O wait is not a direct measurement of storage-device utilization.

Likewise, steal time can provide virtualization-related diagnostic context but does not independently establish the cause of a performance problem.

### System Load Averages

The following command was executed:

```bash
uptime
```

The command displays information that can include:

- Current system time.
- System uptime.
- Number of logged-in users.
- One-minute load average.
- Five-minute load average.
- Fifteen-minute load average.

Linux load averages represent exponentially averaged counts of tasks that are runnable or in uninterruptible sleep.

Runnable tasks include those executing on a CPU and those waiting for CPU execution.

Tasks in uninterruptible sleep can contribute to load even when CPU utilization is not high.

Load averages are therefore not equivalent to CPU utilization percentages.

### Load Interpretation Example

For a system with two available processing units:

| Example Load | Possible Interpretation |
|---|---|
| 0.50 | Relatively light runnable workload if uninterruptible tasks are negligible |
| 2.00 | Workload potentially approaching available CPU capacity |
| 4.00 | Possible CPU contention or accumulation of uninterruptible tasks |

These values are hypothetical teaching examples, not measurements captured from Ubuntu-Server01.

Comparing load averages with available processing units can provide useful context for CPU-bound workloads.

However, load averages alone do not establish CPU saturation because uninterruptible tasks also contribute.

The one-, five-, and fifteen-minute values can help identify whether workload demand is increasing, decreasing, or remaining relatively stable.

### Memory and Swap Monitoring

The `top` utility was also used to inspect available memory and swap consumption.

These observations complement the information provided by:

```bash
free -h
```

Memory and swap measurements should be interpreted alongside workload behavior rather than treating an isolated value as conclusive evidence of resource exhaustion.

## 10. Process Activity & Resource Investigation

### Process State Inspection

The original lab included inspection of running, sleeping, stopped, and zombie processes.

Common Linux process-state indicators include:

| State | Interpretation |
|---|---|
| `R` | Running or runnable |
| `S` | Interruptible sleep |
| `D` | Uninterruptible sleep |
| `T` | Stopped by a signal |
| `t` | Stopped during tracing |
| `Z` | Zombie process awaiting collection of its exit status |
| `I` | Idle kernel thread |

The table provides technical interpretation of common process-state indicators.

It does not establish that every listed process state was individually observed during the original baseline.

Sleeping processes are normal on a functioning Linux system.

A zombie process has already terminated but retains a process-table entry until its exit status is collected.

Sending a termination signal to a zombie does not resolve the underlying issue because the process has already exited.

Investigation may instead involve the parent process and its handling of child-process termination.

### Process Enumeration

The following command was practiced during the subsequent foundational process administration exercise:

```bash
ps aux
```

The command provides a snapshot of process information.

Relevant fields include:

| Field | Interpretation |
|---|---|
| `USER` | Process user |
| `PID` | Process identifier |
| `%CPU` | CPU utilization measurement |
| `%MEM` | Percentage of physical memory represented by resident memory |
| `VSZ` | Virtual memory size |
| `RSS` | Resident memory size |
| `STAT` | Process state and additional flags |
| `COMMAND` | Associated command information |

### CPU Resource Investigation

The following command was practiced during the performance monitoring exercise:

```bash
ps aux --sort=-%cpu | head
```

The command sorts process information by descending CPU utilization and displays the first lines of the resulting output.

Because the default output includes a header, `head` normally displays the header and up to nine process entries.

The `%CPU` value reported by `ps` generally represents CPU time relative to elapsed process lifetime.

It differs from the interval-based CPU utilization measurements commonly displayed by `top`.

### Memory Resource Investigation

The following command was also practiced:

```bash
ps aux --sort=-%mem | head
```

The command sorts process information by descending memory utilization.

This provides a practical starting point for identifying processes with substantial resident memory consumption.

Resident memory can include shared pages.

Summing RSS values across multiple processes can therefore double-count shared memory.

### Monitoring Tool Comparison

| Tool | Primary Use |
|---|---|
| `top` | Periodically refreshed system and process activity |
| `uptime` | System uptime and load averages |
| `free -h` | Memory and swap inspection |
| `ps aux` | Process information snapshot |
| `ps aux --sort=-%cpu` | CPU-based process sorting |
| `ps aux --sort=-%mem` | Memory-based process sorting |

These commands provide complementary information for performance troubleshooting.

A process consuming substantial CPU or memory is not automatically malfunctioning.

Resource consumption should be evaluated against the process's purpose, expected workload, service dependencies, and observed system impact.

Detailed process identification, shell job control, process termination, and service administration are documented in [Process and Service Management](../02-system-administration/process-and-service-management.md).

## 11. Structured Performance Troubleshooting Methodology

The original Primary Lab Document establishes a diagnostic sequence for investigating a reported slow server.

```mermaid
flowchart TD
    A["Server Reported Slow"]
    B["Inspect top and uptime"]
    C["Evaluate CPU, Load, Memory and Swap"]
    D["Identify Suspicious Resource Consumption"]
    E["Inspect Processes Sorted by CPU or Memory"]
    F["Investigate the Specific Process"]

    A --> B --> C --> D --> E --> F
```

The workflow represents the performance investigation methodology documented during the foundational lab.

It is not presented as a separately completed slow-server troubleshooting incident.

### Supplementary Diagnostic Decision Guide

| Observation | Investigation Focus |
|---|---|
| High CPU utilization | Identify CPU-consuming processes and expected workload |
| High load with low CPU idle | Investigate CPU demand and runnable tasks |
| High load with substantial CPU idle | Investigate uninterruptible tasks, I/O, and other workload conditions |
| Low available memory | Investigate memory-consuming processes and memory pressure |
| Existing swap usage | Evaluate available memory and current swap activity |
| High filesystem utilization | Inspect filesystem capacity and storage consumption |
| Unexpected process states | Investigate affected processes and their dependencies |
| Significant CPU steal time | Investigate virtualization scheduling and host contention |

These observations provide starting points for further investigation rather than definitive root cause determinations.

### Safe Troubleshooting Principles

1. Identify the reported symptom.
2. Inspect system identity and relevant resources.
3. Compare current behavior with the established baseline.
4. Identify the affected resource or process.
5. Investigate the process and associated service dependencies.
6. Determine whether corrective action is necessary.
7. Apply an appropriate and authorized corrective action.
8. Verify system behavior following the change.

The original exercise reinforced that resource consumption should be investigated before terminating processes.

Corrective actions should be based on evidence rather than isolated resource measurements.

Additional diagnostic workflows are documented in [Troubleshooting Methodology](../documentation/troubleshooting-methodology.md).

## 12. Documented Command Reference

The following commands were documented across the system baseline, virtualization recovery, and subsequent performance monitoring exercises.

| Command | Documented Context |
|---|---|
| `hostnamectl` | System identity inspection |
| `lscpu` | CPU architecture inspection |
| `nproc` | CPU availability verification following virtualization recovery |
| `free -h` | Memory and swap inspection |
| `lsblk` | Block-device inspection |
| `df -h` | Filesystem capacity inspection |
| `sudo pvs` | LVM physical volume inspection |
| `sudo vgs` | LVM volume group inspection |
| `sudo lvs` | LVM logical volume inspection |
| `top` | System and process performance monitoring |
| `uptime` | System uptime and load-average inspection |
| `ps aux` | Subsequent process administration exercise |
| `ps aux --sort=-%cpu \| head` | CPU-based process investigation |
| `ps aux --sort=-%mem \| head` | Memory-based process investigation |

The command contexts distinguish the original system baseline from subsequent related foundational activities.

Not every command was necessarily executed during a single baseline collection session.

## 13. Supplementary Diagnostic Commands

The following commands provide additional diagnostic options for similar Linux resource investigations.

Their execution is not claimed as part of the original system baseline exercise.

### System Identity

```bash
uname -r
uname -m
```

| Command | Purpose |
|---|---|
| `uname -r` | Display the running kernel release |
| `uname -m` | Display the machine hardware architecture |

### Memory and Swap Activity

```bash
vmstat 1 5
```

The command provides periodic observations of system activity, including process, memory, swap, I/O, and CPU information.

The first report generally includes activity averaged since system startup for applicable rate-based fields.

Subsequent reports provide observations over the specified sampling interval.

The `si` and `so` fields can assist with investigating current swap-in and swap-out activity.

### Filesystem and Mount Inspection

```bash
df -i
findmnt /
lsblk -f
```

| Command | Purpose |
|---|---|
| `df -i` | Inspect filesystem inode utilization |
| `findmnt /` | Inspect the filesystem mounted at the root mount point |
| `lsblk -f` | Inspect filesystem information associated with block devices |

A filesystem can experience inode exhaustion even when substantial data-block capacity remains available.

The `df -i` command provides a different view from filesystem capacity inspection using `df -h`.

### Process Investigation

```bash
ps -eo pid,ppid,user,stat,%cpu,%mem,comm --sort=-%cpu | head
```

This command provides a selected set of process information sorted by descending CPU utilization.

The additional parent-process identifier can assist with investigating process relationships.

These supplementary commands provide additional diagnostic context and are not presented as newly completed practical activities.

## 14. Relationship to Subsequent Troubleshooting Exercises

The system baseline established foundational knowledge required for later process, storage, and service troubleshooting.

### Guided Practice

Related guided practice exercises include:

| Exercise | Relevant Baseline Skill |
|---|---|
| Process Consuming Excessive CPU | CPU and process utilization inspection |
| Filesystem / Disk Space Full | Filesystem capacity inspection |
| Inode Exhaustion | Distinguishing data-block capacity from inode availability |
| Filesystem Not Mounted | Block-device and mount-point inspection |

These exercises belong to the separate six guided practice scenarios containing 21 individual troubleshooting exercises.

They are documented in [Guided Troubleshooting Practice](../04-troubleshooting/guided-practice/README.md).

### Independent Troubleshooting Ticket — INC-006

The independent application logging failure involved multiple contributing conditions, including filesystem inode exhaustion.

The investigation distinguished available filesystem data-block capacity from unavailable inodes.

This extended the foundational storage inspection concepts into an independently completed troubleshooting ticket.

The ticket is documented in [INC-006 — Application Logging Failure](../04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md).

The foundational baseline, guided practice exercises, and independent troubleshooting ticket represent separate activities.

## 15. Supplementary Security & Operational Considerations

The following considerations represent recommended practices rather than additional security controls verified during the original exercise.

### Confidentiality

System inspection output can contain environment-specific information, including:

- Hostnames.
- Usernames.
- Machine and boot identifiers.
- Filesystem paths.
- Device identifiers.
- Filesystem UUIDs.
- Process command-line arguments.
- Network configuration.

Process command lines can also contain sensitive information when applications are launched with credentials or tokens supplied as arguments.

Diagnostic output should be reviewed before public disclosure.

Machine identifiers, boot identifiers, credentials, and unnecessary host-specific information are not reproduced in this document.

### Integrity

System inspection should precede corrective changes.

Recommended practices include:

- Preserve relevant diagnostic observations.
- Record the context in which measurements were collected.
- Distinguish configured resources from measured utilization.
- Distinguish documented results from hypothetical examples.
- Avoid unnecessary configuration changes.
- Verify the effect of authorized corrective actions.

A useful operational baseline should accurately represent the system configuration and observation conditions.

### Availability

CPU, memory, storage, and process availability directly affect system and service operation.

Recommended practices include:

- Investigate resource pressure before terminating processes.
- Identify service dependencies before corrective actions.
- Avoid disruptive storage operations without appropriate planning.
- Evaluate resource availability alongside application behavior.
- Verify system functionality following changes.

A functional baseline supports troubleshooting but does not independently establish production-grade monitoring, capacity planning, or service availability guarantees.

## 16. Technical Skills Demonstrated

| Technical Area | Demonstrated Skills |
|---|---|
| System identification | Hostname and operating system inspection |
| CPU administration | CPU architecture inspection and processing-unit verification |
| Memory administration | Memory and swap inspection |
| Storage administration | Block-device, filesystem, and LVM inspection |
| Performance monitoring | CPU utilization, load averages, memory, and swap interpretation |
| Process investigation | Process enumeration, state inspection, and resource-based sorting |
| Troubleshooting | Baseline establishment, resource investigation, and diagnostic correlation |
| Operational awareness | Distinguishing configuration, utilization, and actual service behavior |
| Security awareness | Recognition of sensitive diagnostic information |
| Technical documentation | System configuration, command interpretation, and evidence limitations |

These competencies are relevant to Linux support, technical support, NOC, IT infrastructure support, and junior system administration roles.

## 17. Documentation & Evidence

### Primary Source

`Lab-1 Primary Lab Document.docx`

Relevant sections:

- Section 2 — Lab environment.
- Section 8 — System baseline.
- Section 9 — Major virtualization troubleshooting incident.
- Section 10 — Process administration.
- Section 11 — Real-time performance and process monitoring.
- Section 56 — Final lab environment.

### Related Supporting Sources

- `Lab-1 Linux Command Reference.docx`
- `Lab-1 Linux Concepts, Command Understanding & Extensions.docx`
- `Lab-1 Guided Practice Scenarios.docx`
- `(DailyReview)Lab-1 Troubleshooting-Scenarios-Portfolio-REVISED.docx`
- `(DailyReview)Lab-1 Linux Troubleshooting Quick reference & Decision Guide.docx`

The supporting sources provide related command knowledge, troubleshooting exercises, and diagnostic methodology.

### Evidence Classification

| Content Type | Evidence Basis |
|---|---|
| Virtual hardware configuration | Original written lab records |
| System identity inspection | Documented activity |
| CPU architecture inspection | Documented activity |
| `nproc` result | Documented command and result |
| Memory and swap inspection | Documented activity |
| LVM capacities | Approximate documented values |
| Filesystem inspection | Documented activity |
| Performance monitoring areas | Documented observations |
| Process sorting commands | Documented practical activities |
| Slow-server diagnostic workflow | Documented troubleshooting methodology |
| Hypothetical load-average values | Supplementary teaching examples |
| Command field interpretations | Technical explanations |
| Mermaid diagrams | Reconstructed technical representations |
| Supplementary diagnostic commands | Additional technical guidance |
| Security considerations | Recommended practices |

Dedicated screenshots and complete raw terminal-output captures are not available for this baseline exercise.

Verification statements reflect the original written lab observations rather than independently reproduced command output.

### Scope & Limitations

- This exercise represents foundational guided implementation and administration within a controlled local homelab.
- It is separate from the six guided practice scenarios and six independently completed troubleshooting tickets.
- Configured virtual hardware allocations are distinguished from guest-reported usable resources.
- Exact CPU topology, usable memory, swap utilization, filesystem utilization, CPU idle percentage, uptime duration, and load-average values are not retained.
- LVM storage capacities are approximate documented values.
- Hypothetical performance measurements are clearly identified as teaching examples.
- The slow-server diagnostic workflow is not presented as a separately completed incident.
- No CPU or memory stress testing, storage benchmarking, long-term performance monitoring, or automated monitoring deployment is claimed.
- No logical volume extension or filesystem resizing is claimed.
- Supplementary diagnostic commands and security considerations are not presented as additional completed practical activities.

## 18. Final Status

The Ubuntu Server system configuration and inspection baseline was successfully established.

| Verification Area | Documented Outcome |
|---|---|
| Operating system | Ubuntu Server 24.04 LTS |
| Virtualization platform | Oracle VirtualBox 7.2.14 |
| Final virtual CPU allocation | 2 vCPUs |
| Available processing units | `nproc` returned `2` |
| Configured memory | 3 GB RAM |
| Virtual disk capacity | 30 GB |
| LVM storage | Inspected |
| Filesystem capacity | Inspected |
| Memory and swap | Reviewed |
| CPU idle percentage | Reviewed |
| System load averages | Reviewed |
| Process states | Reviewed |
| CPU and memory resource consumers | Investigated |
| Network configuration | Functional persistent DHCP |
| Baseline classification | Configuration and inspection baseline |

The completed baseline provided a foundation for subsequent Linux process administration, service management, storage administration, remote administration, and structured troubleshooting exercises.

---

## Related Documentation

- [Server Deployment Overview](README.md)
- [Ubuntu Server Virtual Machine Deployment](virtual-machine-deployment.md)
- [Virtualization Troubleshooting](virtualization-troubleshooting.md)
- [Linux Network Configuration](network-configuration.md)
- [Process and Service Management](../02-system-administration/process-and-service-management.md)
- [Storage and Filesystem Management](../02-system-administration/storage-and-filesystem-management.md)
- [Guided Troubleshooting Practice](../04-troubleshooting/guided-practice/README.md)
- [INC-006 — Application Logging Failure](../04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md)
- [Linux Command Reference](../documentation/command-reference.md)
- [Troubleshooting Methodology](../documentation/troubleshooting-methodology.md)
- [System Administration Overview](../02-system-administration/README.md)
- [Main Repository README](../README.md)
