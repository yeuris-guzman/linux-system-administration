# Virtualization Troubleshooting & Host Compatibility

## Overview

A hands-on virtualization troubleshooting exercise focused on identifying
and resolving a host-side compatibility issue affecting an Ubuntu Server
virtual machine deployed in Oracle VirtualBox.

The virtual machine operated successfully with one virtual CPU but
experienced boot failures when configured with two virtual CPUs.

The investigation incorporated virtual hardware configuration comparison,
VirtualBox diagnostic log inspection, Windows hypervisor investigation,
configuration remediation, and post-resolution verification.

A separate VirtualBox Extension Pack version mismatch was also identified
and corrected.

The exercise demonstrates structured infrastructure troubleshooting,
virtualization dependency analysis, root cause assessment, configuration
remediation, and operational recovery verification.

## Troubleshooting Objectives

- Investigate configuration-dependent virtual machine boot failures.
- Establish a functional single-vCPU baseline.
- Compare single-vCPU and multi-vCPU startup behavior.
- Inspect VirtualBox diagnostic logs.
- Investigate Windows host virtualization dependencies.
- Evaluate Microsoft hypervisor and VBS interactions.
- Identify the most likely contributing cause.
- Restore the intended two-vCPU configuration.
- Verify successful guest startup and CPU availability.
- Identify operational tradeoffs affecting WSL2.
- Correct VirtualBox Extension Pack version incompatibility.
- Document corrective actions, verification results, and limitations.

## Lab Environment

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 |
| Virtualization platform | Oracle VirtualBox 7.2.14 |
| Virtual machine name | Ubuntu-Server01 |
| Linux hostname | `ubuntu-server01` |
| Guest operating system | Ubuntu Server 24.04 LTS |
| Functional fallback CPU allocation | 1 vCPU |
| Intended CPU allocation | 2 vCPUs |
| Final operational CPU allocation | 2 vCPUs |
| Memory allocation | 3 GB RAM |
| Virtual disk capacity | 30 GB |
| Storage management | LVM |
| Network adapter mode | NAT |
| Additional virtualization platform | WSL2 |
| Exercise classification | Guided troubleshooting |

The single-vCPU configuration represents the functional fallback
configuration used during troubleshooting rather than necessarily
the original virtual machine configuration.

## Technologies & Tools

| Technology or Tool | Application |
|---|---|
| Oracle VirtualBox | Virtual machine configuration and administration |
| VirtualBox diagnostic logs | Virtualization execution-path investigation |
| Microsoft hypervisor | Host virtualization infrastructure |
| Virtualization-based security | Windows virtualization-dependent security |
| Native Execution Manager | VirtualBox execution-path analysis |
| WSL2 | Virtualization dependency identification |
| VirtualBox Extension Pack | Platform extension compatibility |
| Ubuntu Server | Guest operating system verification |
| `nproc` | Guest CPU availability verification |

## Virtualization Architecture

The virtual machine operates within a virtualization stack consisting
of physical host hardware, the Windows operating system, Oracle
VirtualBox, and Ubuntu Server.

```mermaid
flowchart TD
    A["Physical Host Hardware"]
    B["Windows 10"]
    C["Oracle VirtualBox"]
    D["Ubuntu-Server01"]
    E["Ubuntu Server 24.04 LTS"]
    F["Virtual CPU Allocation"]
    G["Virtual Memory"]
    H["Virtual Storage"]
    I["Virtual Networking"]

    A --> B
    B --> C
    C --> D
    D --> E
    D --> F
    D --> G
    D --> H
    D --> I
```

The diagram represents the logical relationship between the host,
virtualization platform, and guest operating system.

It does not represent a verified internal VirtualBox execution backend.

Virtual machine operation depends on guest configuration and compatible
host virtualization resources.

A failure observed during guest startup can therefore originate from
the host operating system or virtualization platform rather than the
guest operating system itself.

## Reported Issue

Ubuntu Server experienced boot failures when the virtual machine was
configured with two virtual CPUs.

Reducing the CPU allocation to one virtual CPU allowed the virtual
machine to start successfully.

The configuration-dependent behavior prevented the server from
operating with its intended virtual CPU allocation.

The troubleshooting objective was to identify the contributing
virtualization issue and restore functional two-vCPU operation.

## Initial Symptoms

The documented symptoms included:

- Successful Ubuntu Server startup with one virtual CPU.
- Boot hangs or unreliable startup with two virtual CPUs.
- Repeated startup difficulties under the intended configuration.
- Functional operation when CPU allocation was reduced.
- Inability to establish the intended two-vCPU server baseline.

The difference between single-vCPU and multi-vCPU behavior provided
an initial direction for fault isolation.

## Troubleshooting Investigation

### Step 1 — Establish a Functional Baseline

The virtual machine was configured with one virtual CPU.

Ubuntu Server successfully completed startup under this configuration.

The functional configuration provided a known working state against
which the failing configuration could be compared.

| Configuration | Observed Behavior |
|---|---|
| 1 vCPU | Successful startup |
| 2 vCPUs | Boot failure or unreliable startup |

Successful single-vCPU operation established that Ubuntu Server could
operate within the existing virtual machine.

However, it did not establish that all guest components or host
virtualization capabilities were functioning correctly.

### Step 2 — Compare Virtual CPU Configurations

The investigation compared virtual machine behavior under different
CPU allocations.

The failure was associated with the two-vCPU configuration, while
reducing the allocation restored functional startup.

This comparison supported investigation of the virtualization
environment rather than immediately attributing the problem to a
general Ubuntu Server installation failure.

Potential fault domains included:

- VirtualBox configuration.
- Host virtualization compatibility.
- Virtual CPU initialization.
- Guest operating system behavior.
- Interaction between virtualization-dependent host components.

These represent relevant fault domains rather than separately
confirmed causes.

Additional investigation was required to identify the most likely
contributing issue.

### Step 3 — Inspect VirtualBox Diagnostic Logs

VirtualBox diagnostic logs were examined to investigate the
virtualization environment used during virtual machine execution.

The documented investigation identified references associated with
Native Execution Manager (NEM) and the Microsoft hypervisor execution
path.

These findings established that the Windows virtualization environment
was relevant to the investigation.

On supported Windows configurations, Native Execution Manager can
allow VirtualBox to operate through host-provided virtualization
interfaces when the Microsoft hypervisor controls hardware
virtualization resources.

The presence of NEM-related log entries does not independently
establish an error or failed virtualization configuration.

The log findings were evaluated alongside the configuration-dependent
startup behavior.

Raw VirtualBox diagnostic logs are not included in the reviewed
written lab documentation.

Exact log messages, error codes, and timestamps are therefore
not reproduced.

### Step 4 — Investigate Windows Virtualization Dependencies

The Windows host virtualization configuration was investigated to
determine whether virtualization-dependent components were contributing
to the boot failure.

The investigation incorporated:

- Microsoft hypervisor functionality.
- Virtualization-based security (VBS).
- VirtualBox hardware virtualization access.
- VirtualBox compatibility execution paths.
- Windows Subsystem for Linux 2 (WSL2).

These technologies can interact with the host's hardware virtualization
infrastructure.

Their presence does not automatically establish a conflict.

VirtualBox can operate alongside the Microsoft hypervisor in supported
configurations, although compatibility and performance can vary
according to software versions, host configuration, and enabled
features.

The investigation focused on the behavior observed within the specific
lab environment.

### Host Virtualization Dependencies

```mermaid
flowchart TD
    A["Windows Host Virtualization Environment"]
    B["Microsoft Hypervisor"]
    C["VirtualBox"]
    D["VBS Security Capabilities"]
    E["WSL2"]
    F["Ubuntu Server VM"]

    A --> B
    A --> C
    B --> D
    B --> E
    C --> F
    B -.-> C
```

The diagram illustrates relevant virtualization dependencies and
potential interactions.

The dashed connection represents a possible compatibility execution
relationship between the Microsoft hypervisor environment and
VirtualBox.

The diagram does not establish the exact execution backend used by
VirtualBox before or after remediation.

### Step 5 — Correlate Diagnostic Findings

The observed startup behavior was evaluated alongside the VirtualBox
log findings and Windows virtualization configuration.

| Finding | Troubleshooting Significance |
|---|---|
| Successful single-vCPU startup | Established a functional baseline |
| Multi-vCPU startup failure | Identified configuration-dependent behavior |
| NEM-related log references | Identified a relevant execution path |
| Microsoft hypervisor involvement | Supported host-side investigation |
| VBS-related configuration | Identified security dependencies |
| WSL2 dependency | Identified potential remediation impact |

The combined findings supported investigation of a host-side
virtualization compatibility issue.

No individual finding independently established the complete
internal failure mechanism.

## Root Cause Assessment

The documented investigation attributed the multi-vCPU boot failure
to interference involving the Microsoft hypervisor/VBS environment
and VirtualBox's virtualization execution path on the tested Windows
host.

The subsequent recovery following changes to the host virtualization
configuration supported this assessment.

The root cause assessment is based on:

- Configuration-dependent virtual machine startup behavior.
- VirtualBox diagnostic log findings.
- Windows virtualization configuration investigation.
- Successful recovery following host-side remediation.
- Successful guest CPU availability verification.

The exact internal mechanism responsible for the multi-vCPU boot
failure was not independently established through retained diagnostic
evidence.

The findings apply to the tested host configuration and do not
establish universal incompatibility between VirtualBox, Hyper-V,
VBS, or WSL2.

## Resolution

### Host Virtualization Configuration Remediation

The relevant Microsoft virtualization configuration was disabled to
address the documented compatibility issue.

The Windows host was subsequently rebooted to allow the configuration
changes to take effect.

The remediation was performed within a controlled local homelab
environment.

The exact Windows commands and complete feature-state changes are
not reproduced because they are not established by the reviewed
written documentation.

No additional host configuration changes are presented as executed
remediation.

### Virtual CPU Configuration Restoration

Following the host-side remediation, the virtual machine was restored
to its intended two-vCPU configuration.

The virtual machine was subsequently started.

Ubuntu Server successfully completed startup under the restored
configuration.

### Remediation Workflow

```mermaid
flowchart TD
    A["Multi-vCPU Boot Failure"]
    B["Establish Single-vCPU Baseline"]
    C["Inspect VirtualBox Logs"]
    D["Investigate Host Virtualization"]
    E["Modify Relevant Host Configuration"]
    F["Reboot Windows Host"]
    G["Restore Two-vCPU Configuration"]
    H["Start Ubuntu Server"]
    I["Verify Guest CPU Availability"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
```

The workflow represents the consolidated troubleshooting and
remediation sequence documented during the lab.

## Post-Resolution Verification

### Virtual Machine Startup

Ubuntu Server successfully completed startup following restoration
of the two-vCPU configuration.

The successful startup established that the previously failing
configuration was operational following remediation.

Startup verification was followed by guest-side CPU inspection.

### Guest CPU Availability

The following command was executed within Ubuntu Server:

```bash
nproc
```

Documented result:

```text
2
```

The command reported two processing units available to the calling
process.

This result was consistent with the intended two-vCPU virtual
machine configuration.

Successful startup combined with guest-side CPU verification
established functional recovery of the intended configuration.

The `nproc` result verifies processing-unit availability rather
than comprehensive CPU performance or long-term stability.

### Supplementary CPU Verification

The following commands provide additional diagnostic options for
similar virtualization investigations:

```bash
lscpu
lscpu -e
nproc --all
```

| Command | Purpose |
|---|---|
| `lscpu` | Inspect CPU architecture and topology |
| `lscpu -e` | Display detailed logical CPU information |
| `nproc --all` | Report installed processing units |

The `lscpu` command was used during the broader Ubuntu Server
system baseline inspection.

The remaining commands are supplementary diagnostic options rather
than additional commands confirmed as executed during this specific
virtualization recovery procedure.

The documented recovery verification is based on successful startup
and the recorded `nproc` result.

### Virtualization Backend Verification

The successful recovery established that Ubuntu Server could operate
under the restored two-vCPU configuration.

The exact VirtualBox execution backend used following remediation
was not independently verified through retained post-remediation
diagnostic logs.

Functional recovery is therefore distinguished from definitive
verification of the internal virtualization execution path.

### Subsequent Server Operation

The final Ubuntu Server environment supported subsequent networking,
system administration, and remote administration exercises documented
throughout Homelab 1.

The final environment included functional NAT networking and persistent
DHCP configuration.

These results establish subsequent operational functionality.

They are not presented as a dedicated immediate network regression
test performed directly after the host virtualization changes.

## Host Functionality Tradeoff

Changing the Windows hypervisor configuration affected WSL2
functionality.

WSL2 depends on Windows virtualization infrastructure to operate
its Linux kernel environment.

The host configuration changes therefore affected functionality
beyond the VirtualBox virtual machine.

VirtualBox was prioritized for the current Linux homelab.

| Component | Documented Outcome |
|---|---|
| VirtualBox | Intended VM configuration restored |
| Ubuntu Server | Successful two-vCPU operation |
| WSL2 | Functionality affected |
| Windows virtualization security | Complete final state not verified |

The WSL2 impact demonstrated that restoring one virtualization
workload can affect other applications and platform capabilities
that depend on shared host infrastructure.

Similar changes in production environments require dependency
assessment, security evaluation, change authorization, and
rollback planning.

These production-oriented considerations represent supplementary
guidance rather than additional procedures performed during the lab.

## VirtualBox Extension Pack Compatibility

### Identified Issue

A separate compatibility issue was identified involving a version
mismatch between Oracle VirtualBox and its installed Extension Pack.

VirtualBox Extension Packs should match the installed VirtualBox
release.

A version mismatch can affect extension-dependent functionality
and platform compatibility.

### Corrective Action

The mismatched Extension Pack was removed.

An Extension Pack matching the installed VirtualBox version was
subsequently installed.

| Component | Final Configuration |
|---|---|
| Oracle VirtualBox | Version 7.2.14 |
| VirtualBox Extension Pack | Matching version installed |

### Documented Result

The Extension Pack version mismatch was corrected.

The correction established version alignment between the
virtualization platform and its installed Extension Pack.

The available documentation does not establish that every
Extension Pack feature was individually tested following
installation.

The mismatch is documented as a separate compatibility issue
and was not independently established as the cause of the
multi-vCPU boot failure.

## Verification Summary

| Verification Area | Documented Outcome |
|---|---|
| Single-vCPU baseline | Successful startup |
| Initial two-vCPU configuration | Boot failure |
| VirtualBox log inspection | Completed |
| NEM-related references | Identified |
| Windows virtualization investigation | Completed |
| Host configuration remediation | Completed |
| Windows host reboot | Completed |
| Two-vCPU configuration restoration | Completed |
| Ubuntu Server startup after remediation | Successful |
| Guest CPU availability | `nproc` returned `2` |
| WSL2 functionality impact | Identified |
| Extension Pack mismatch | Corrected |
| Subsequent server operation | Functional |
| Post-remediation execution backend | Not independently verified |
| Complete host security-state verification | Not established |

The documented verification establishes recovery of the intended
virtual machine configuration within the tested environment.

It does not establish comprehensive virtualization platform
compatibility, security, or performance testing.

## Alternative Diagnostic Approaches

Additional diagnostic procedures may be appropriate when
investigating similar virtualization failures.

The following commands are supplementary diagnostic options
unless otherwise identified.

They are not presented as commands confirmed to have been
executed during the original virtualization recovery procedure.

### Guest Operating System Diagnostics

```bash
lscpu
journalctl -b -p err
journalctl -b -1 -p err
```

| Command | Purpose |
|---|---|
| `lscpu` | Inspect guest CPU architecture |
| `journalctl -b -p err` | Inspect current-boot errors and higher priorities |
| `journalctl -b -1 -p err` | Inspect previous-boot errors and higher priorities |

Previous-boot journal inspection depends on the availability
of retained journal records.

Guest operating system logs may provide limited information
when a failure occurs before the guest kernel or logging
services become operational.

Host-side VirtualBox diagnostics may therefore be necessary
for failures occurring during early virtual machine startup.

### Windows Host Diagnostics

```powershell
systeminfo
bcdedit /enum
```

| Command | Purpose |
|---|---|
| `systeminfo` | Inspect host system and hypervisor information |
| `bcdedit /enum` | Inspect Windows boot configuration entries |

Windows System Information can also be used to inspect relevant
virtualization-based security and hypervisor information.

Administrative privileges may be required for applicable
diagnostic operations.

The listed commands are inspection procedures rather than
instructions to modify Windows boot or security configuration.

### VirtualBox Configuration Diagnostics

The following VirtualBox command-line utilities provide additional
configuration inspection options:

```powershell
VBoxManage --version
VBoxManage list extpacks
VBoxManage showvminfo "Ubuntu-Server01"
```

| Command | Purpose |
|---|---|
| `VBoxManage --version` | Inspect the installed VirtualBox version |
| `VBoxManage list extpacks` | Inspect installed Extension Packs |
| `VBoxManage showvminfo` | Inspect virtual machine configuration |

The commands require access to the VirtualBox command-line utility.

On Windows, the VirtualBox installation directory may need to be
included in the command search path, or the executable may need
to be invoked using its full path.

These commands provide supplementary verification options for
platform version alignment and virtual machine configuration.

Their execution is not claimed as part of the original incident.

## Evidence-Based Troubleshooting

The investigation emphasizes correlating configuration-dependent
behavior, diagnostic evidence, corrective actions, and functional
verification.

Important technical distinctions include:

- Successful single-vCPU operation does not establish functional
  multi-vCPU operation.
- Configured virtual hardware does not establish successful
  guest operation.
- NEM-related log entries do not independently establish a
  virtualization error.
- Microsoft hypervisor presence does not independently establish
  VirtualBox incompatibility.
- Successful remediation supports a root cause assessment without
  necessarily establishing the exact internal failure mechanism.
- Successful guest startup does not establish the internal
  virtualization execution backend.
- A successful `nproc` result does not establish comprehensive
  CPU performance or stability.
- Restored VirtualBox functionality does not establish that every
  dependent host workload remains functional.
- Extension Pack version alignment does not establish successful
  operation of every extension-dependent feature.

These distinctions support accurate fault isolation, root cause
assessment, and evidence-based remediation verification.

## Supplementary Security Considerations

### Confidentiality

VirtualBox logs and Windows diagnostic output may contain
environment-specific information.

Potentially sensitive information can include:

- Host usernames.
- Local filesystem paths.
- Host and virtual machine identifiers.
- Hardware identification information.
- Installed software details.
- Host network configuration.

Diagnostic evidence should be reviewed before public disclosure.

Only configuration information necessary to explain the
troubleshooting activities is included in this document.

Raw diagnostic logs, credentials, and unnecessary host identifiers
are not reproduced.

### Integrity

Windows virtualization configuration changes can affect security
capabilities that depend on the Microsoft hypervisor.

Virtualization-based security can provide isolated execution
environments for applicable Windows security features.

Disabling relevant virtualization components may affect the
availability or effectiveness of those protections.

The exact security impact depends on the enabled features and
host configuration.

The final state of every affected security capability was not
independently verified during this lab.

VirtualBox and its associated extensions should also be obtained
from trusted sources.

Software authenticity, integrity, and version compatibility should
be evaluated before installing or replacing virtualization
components.

These considerations do not establish that additional host
security controls were implemented during remediation.

### Availability

The original multi-vCPU boot failure affected the availability
of the intended Ubuntu Server configuration.

The remediation restored functional operation of the virtual
machine.

However, the observed WSL2 functionality impact demonstrated
that host-side configuration changes can affect multiple
virtualization-dependent workloads.

Similar changes outside a controlled lab should incorporate:

- Identification of dependent applications and services.
- Assessment of operational and security requirements.
- Preservation of the existing configuration.
- Appropriate change authorization.
- Recovery and rollback planning.
- Controlled implementation.
- Post-change functional verification.
- Verification of affected security capabilities.

These procedures represent supplementary operational guidance
rather than additional activities confirmed as performed
during the lab.

## Key Troubleshooting Findings

- A functional baseline supports configuration-dependent
  fault isolation.
- Virtual machine failures can originate from host-side
  virtualization dependencies.
- Comparing working and failing configurations helps narrow
  the investigation scope.
- Diagnostic logs must be interpreted alongside observed
  system behavior.
- Host configuration changes require consideration of security
  capabilities and dependent workloads.
- Guest-side CPU inspection supports virtual resource
  configuration verification.
- Extension Pack compatibility should be evaluated separately
  from unrelated virtualization failures.
- Functional recovery should be distinguished from comprehensive
  infrastructure validation.

## Technical Skills Demonstrated

### Virtualization Administration

- Oracle VirtualBox administration
- Virtual machine configuration
- Virtual CPU allocation
- Virtualization component compatibility assessment
- Extension Pack version management
- Guest operating system startup verification

### Infrastructure Troubleshooting

- Configuration-dependent fault isolation
- Functional baseline establishment
- Working and failing configuration comparison
- VirtualBox diagnostic log inspection
- Host-side fault investigation
- Virtualization execution-path interpretation
- Root cause assessment
- Configuration remediation
- Post-resolution verification

### Windows Host Administration

- Microsoft hypervisor dependency investigation
- Virtualization-based security awareness
- WSL2 dependency identification
- Host configuration troubleshooting
- Operational impact assessment

### Linux System Administration

- Ubuntu Server operational verification
- Guest CPU availability inspection
- Virtual hardware configuration verification
- System resource baseline interpretation

### Security & Operational Awareness

- Confidentiality considerations for diagnostic evidence
- Security implications of host configuration changes
- Availability impact assessment
- Virtualization dependency awareness
- Change-control considerations
- Evidence-based technical documentation

## Professional Relevance

This exercise demonstrates practical infrastructure troubleshooting
skills relevant to:

- Linux Support Technician
- Linux Support Engineer
- Technical Support Engineer
- Network Operations Center (NOC) Technician
- IT Infrastructure Support
- Junior Linux System Administrator

The troubleshooting process emphasizes identifying failures across
multiple infrastructure layers rather than treating guest operating
system symptoms in isolation.

The investigation also demonstrates the importance of evaluating
operational dependencies and security implications when implementing
host-side corrective actions.

## Documentation & Evidence

This document is based on the original written Homelab 1
implementation and troubleshooting records.

Relevant sections of the primary lab document include:

- Section 2 — Lab environment.
- Section 9 — Virtualization troubleshooting.
- Section 55.3 — Consolidated virtualization incident.
- Section 56 — Final lab environment.

The documented findings represent the recorded troubleshooting
activities, corrective actions, and verification results.

The Mermaid diagrams are reconstructed conceptual representations
rather than captured virtualization architecture diagrams.

Dedicated screenshots and raw VirtualBox diagnostic logs are not
included in the reviewed written lab documentation.

The recorded `nproc` result represents a documented lab observation
rather than a newly reproduced terminal capture.

Supplementary diagnostic commands and operational considerations
are distinguished from procedures performed during the original
guided exercise.

## Lab Scope & Limitations

This exercise was completed within a controlled local virtualization
environment.

The troubleshooting activities represent guided practical experience
rather than a professional production incident or an independently
completed investigation.

The original lab records contain inconsistent Ubuntu point releases
of 24.04.4 and 24.04.5.

Ubuntu Server 24.04 LTS is therefore used throughout this document.

The successful remediation supports the documented host-side
virtualization compatibility assessment.

The exact internal failure mechanism, complete Windows feature-state
changes, and post-remediation VirtualBox execution backend were not
independently established.

The observed WSL2 functionality impact is documented as an operational
tradeoff.

Comprehensive verification of affected Windows security capabilities
is not claimed.

The Extension Pack version mismatch is documented separately from
the multi-vCPU boot failure.

Successful startup and guest CPU availability verification do not
establish comprehensive CPU stress testing, long-term stability
testing, or production-grade availability.

The exercise demonstrates documented troubleshooting, configuration
remediation, and functional recovery within the tested lab
environment.

## Final Status

The multi-vCPU boot failure was resolved within the documented
Ubuntu Server virtualization environment.

The final configuration incorporated:

- Oracle VirtualBox 7.2.14.
- Ubuntu Server 24.04 LTS.
- Two operational virtual CPUs.
- 3 GB RAM.
- A 30 GB virtual disk.
- LVM-based storage.
- Functional NAT networking.
- A matching VirtualBox Extension Pack.

Ubuntu Server successfully completed startup under the restored
two-vCPU configuration.

Guest CPU availability was verified through the documented `nproc`
result of `2`.

The restored virtual machine provided a functional foundation for
subsequent Linux system administration, remote administration, and
structured troubleshooting exercises.

---

## Related Documentation

- [Ubuntu Server Virtual Machine Deployment](virtual-machine-deployment.md)
