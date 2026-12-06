
# Virtualization Troubleshooting & Host Compatibility

## Overview

A hands-on infrastructure troubleshooting exercise focused on investigating and resolving a host-side virtualization issue affecting an Ubuntu Server virtual machine deployed in Oracle VirtualBox.

The virtual machine operated successfully with one virtual CPU but experienced boot failures when configured with two virtual CPUs.

The investigation incorporated virtual hardware configuration comparison, VirtualBox diagnostic log inspection, Windows hypervisor investigation, configuration remediation, and post-resolution verification.

A separate VirtualBox Extension Pack version mismatch was also identified and corrected.

This exercise demonstrates structured infrastructure troubleshooting, virtualization dependency analysis, root cause assessment, operational impact evaluation, and functional recovery verification.

## Troubleshooting Objectives

- Investigate configuration-dependent virtual machine boot failures.
- Establish a functional single-vCPU baseline.
- Compare working and failing virtual hardware configurations.
- Inspect VirtualBox diagnostic logs.
- Investigate Windows hypervisor and virtualization-based security dependencies.
- Identify the most likely contributing cause.
- Restore the intended two-vCPU configuration.
- Verify successful guest startup and CPU availability.
- Evaluate operational tradeoffs affecting WSL2.
- Correct VirtualBox Extension Pack version incompatibility.
- Document troubleshooting findings, corrective actions, and verification results.

## 1. Lab Environment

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
| Additional virtualization technology | WSL2 |
| Exercise classification | Foundational guided troubleshooting |
| Source incident reference | Primary Lab Document, Section 55.3 |
| Lab period | August–September 2026 |

The single-vCPU configuration represents the functional fallback used during troubleshooting rather than necessarily the original virtual machine configuration.

Ubuntu Server 24.04 LTS is used because the original lab documentation contains inconsistent point-release references.

## 2. Technologies & Tools

| Technology or Tool | Application |
|---|---|
| Oracle VirtualBox | Virtual machine configuration and administration |
| VirtualBox diagnostic logs | Virtualization execution-path investigation |
| Microsoft hypervisor | Windows host virtualization infrastructure |
| Virtualization-based security (VBS) | Virtualization-dependent Windows security capabilities |
| Native Execution Manager (NEM) | VirtualBox compatibility execution-path analysis |
| Windows Subsystem for Linux 2 (WSL2) | Virtualization dependency identification |
| VirtualBox Extension Pack | Platform extension compatibility |
| Ubuntu Server | Guest operating system verification |
| `nproc` | Guest CPU availability verification |

## 3. Virtualization Architecture

The virtual machine operates within a technology stack consisting of physical host hardware, the Windows operating system, Oracle VirtualBox, and Ubuntu Server.

```mermaid
flowchart TD
    A["Physical Host Hardware"]
    B["Windows 10 Host"]
    C["Oracle VirtualBox"]
    D["Ubuntu-Server01"]
    E["Ubuntu Server 24.04 LTS"]
    F["Virtual CPUs"]
    G["Virtual Memory"]
    H["Virtual Storage"]
    I["Virtual Networking"]

    A --> B --> C --> D
    D --> E
    D --> F
    D --> G
    D --> H
    D --> I
```

The diagram represents the logical relationship between the host, virtualization platform, guest operating system, and virtual resources.

It does not represent a verified internal VirtualBox execution backend.

Virtual machine operation depends on both guest configuration and compatible host virtualization resources.

A failure observed during guest startup can therefore originate from the host operating system or virtualization platform rather than the guest operating system itself.

## 4. Reported Issue

Ubuntu Server repeatedly failed or behaved unreliably during startup when configured with two virtual CPUs.

Reducing the CPU allocation to one virtual CPU allowed the virtual machine to start successfully.

### Observed Behavior

| Virtual CPU Configuration | Observed Result |
|---|---|
| 1 vCPU | Successful startup |
| 2 vCPUs | Boot failure or hang |

The configuration-dependent behavior prevented the server from operating with its intended virtual CPU allocation.

The troubleshooting objective was to identify the contributing issue and restore functional two-vCPU operation.

## 5. Troubleshooting Investigation

### Step 1 — Establish a Functional Baseline

The virtual machine was configured with one virtual CPU.

Ubuntu Server successfully completed startup under this configuration.

This provided a known working state against which the failing configuration could be compared.

Successful single-vCPU operation established that Ubuntu Server could operate within the existing virtual machine.

However, it did not establish that all guest components or host virtualization capabilities were functioning correctly.

### Step 2 — Compare Virtual CPU Configurations

The investigation compared virtual machine behavior under single-vCPU and multi-vCPU configurations.

The failure occurred under the two-vCPU configuration, while reducing the allocation restored functional startup.

This supported further investigation of the virtualization environment rather than immediately attributing the problem to a general Ubuntu Server installation failure.

Relevant fault domains included:

- VirtualBox configuration.
- Host virtualization compatibility.
- Virtual CPU initialization.
- Guest operating system behavior.
- Interactions between virtualization-dependent host components.

These represent possible fault domains, not separately confirmed causes.

### Step 3 — Inspect VirtualBox Diagnostic Logs

VirtualBox diagnostic logs were examined to investigate the virtualization environment used during virtual machine execution.

The original lab investigation identified that VirtualBox was operating through Microsoft's hypervisor compatibility path rather than receiving direct access to hardware virtualization as expected.

The source associates this finding with VirtualBox Native Execution Manager (NEM).

Windows also reported that a hypervisor was present.

#### Native Execution Manager

On supported Windows configurations, VirtualBox can use host-provided virtualization interfaces when the Microsoft hypervisor controls hardware virtualization resources.

Native Execution Manager is associated with VirtualBox execution through such interfaces.

The presence of NEM-related log entries does not independently establish an error.

The significance of these findings depended on their correlation with the observed multi-vCPU boot failure and the Windows host configuration.

Raw VirtualBox diagnostic logs are not retained in the original written lab documentation.

Exact log messages, timestamps, and error codes are therefore not reproduced.

### Step 4 — Investigate Windows Virtualization Dependencies

The Windows virtualization environment was investigated to determine whether host-side dependencies were contributing to the failure.

The investigation involved:

- Microsoft hypervisor functionality.
- Virtualization-based security (VBS).
- VirtualBox access to hardware virtualization.
- VirtualBox compatibility execution paths.
- Windows virtualization functionality associated with WSL2.

These components can interact through the host's virtualization infrastructure.

Their presence does not automatically establish a conflict.

VirtualBox can operate alongside the Microsoft hypervisor in supported configurations, although compatibility and performance may vary depending on software versions, hardware, enabled features, and host configuration.

### Host Virtualization Dependencies

```mermaid
flowchart TD
    A["Physical CPU Virtualization"]
    B["Microsoft Hypervisor"]
    C["VirtualBox"]
    D["VBS Security Capabilities"]
    E["WSL2 Virtualization Environment"]
    F["Ubuntu Server VM"]

    A --> B
    A -.-> C
    B --> D
    B --> E
    B -.-> C
    C --> F
```

The diagram illustrates relevant virtualization dependencies and possible execution relationships.

The dashed connections represent alternative or configuration-dependent virtualization paths rather than simultaneous, independently verified execution modes.

The original source identifies the Microsoft hypervisor compatibility path during the investigation.

The exact post-remediation execution backend was not independently verified.

### Step 5 — Correlate Diagnostic Findings

| Finding | Troubleshooting Significance |
|---|---|
| Successful single-vCPU startup | Established a functional baseline |
| Multi-vCPU startup failure | Identified configuration-dependent behavior |
| VirtualBox diagnostic log findings | Supported virtualization execution-path investigation |
| Microsoft hypervisor presence | Supported host-side investigation |
| VBS-related findings | Identified relevant security dependencies |
| WSL2 virtualization dependency | Identified potential remediation impact |

The combined findings supported a host-side virtualization compatibility assessment.

No individual finding independently established the complete internal failure mechanism.

## 6. Root Cause Assessment

The original lab investigation attributed the multi-vCPU boot failure to interference involving the Microsoft hypervisor/VBS environment and VirtualBox's access to hardware virtualization on the tested Windows host.

The assessment was supported by:

- Different startup behavior under single-vCPU and multi-vCPU configurations.
- VirtualBox diagnostic log findings.
- Windows hypervisor and virtualization configuration investigation.
- Successful recovery following host-side configuration changes.
- Successful guest CPU availability verification.

The subsequent recovery supported the documented root cause assessment.

However, the exact internal failure mechanism was not independently established through retained diagnostic logs.

The findings apply to the tested host configuration and do not establish universal incompatibility between VirtualBox, Hyper-V, VBS, or WSL2.

## 7. Corrective Action

### Host Virtualization Configuration

The relevant Microsoft virtualization configuration was disabled for the current homelab environment.

The Windows host was subsequently rebooted.

The original documentation does not retain the exact Windows commands or complete before-and-after feature configuration.

Specific Windows boot configuration commands and security feature changes are therefore not presented as executed procedures.

### Virtual CPU Configuration

Following the host-side configuration changes and reboot, the virtual machine was restored to its intended configuration:

| Setting | Restored Configuration |
|---|---|
| Virtual CPUs | 2 |

Ubuntu Server was subsequently started and successfully completed startup.

### Troubleshooting & Remediation Workflow

```mermaid
flowchart TD
    A["Two-vCPU Boot Failure"]
    B["Establish Working Single-vCPU Baseline"]
    C["Compare Working and Failing Configurations"]
    D["Inspect VirtualBox Diagnostic Logs"]
    E["Investigate Windows Virtualization Dependencies"]
    F["Identify Likely Host-Side Cause"]
    G["Disable Relevant Microsoft Virtualization Configuration"]
    H["Reboot Windows Host"]
    I["Restore Two-vCPU Configuration"]
    J["Verify Successful Ubuntu Startup"]
    K["Verify Guest CPU Availability"]
    L["Document Operational Tradeoffs"]

    A --> B --> C --> D --> E --> F
    F --> G --> H --> I --> J --> K --> L
```

The workflow reconstructs the documented investigation and recovery sequence.

It is not intended as a universal procedure for resolving VirtualBox startup failures.

## 8. Post-Resolution Verification

### Guest Startup

Ubuntu Server successfully completed startup with two virtual CPUs following the host-side remediation.

This established functional recovery of the intended virtual machine configuration.

### CPU Availability Verification

The following command was executed within Ubuntu Server:

```bash
nproc
```

Documented result:

```text
2
```

The result established that two processing units were available to the calling process, consistent with the restored virtual CPU allocation.

The combination of successful startup and guest-side CPU availability verification supported the conclusion that functional two-vCPU operation had been restored.

### Verification Boundaries

| Verification Area | Result |
|---|---|
| Windows host reboot | Completed |
| Virtual CPU configuration | Restored to 2 vCPUs |
| Ubuntu Server startup | Successful |
| Guest CPU availability | `nproc` returned `2` |
| Subsequent server operation | Functional |
| Exact post-remediation execution backend | Not independently verified |
| CPU stress testing | Not documented |
| Long-term stability testing | Not documented |
| Comprehensive host security verification | Not documented |

Successful startup and CPU availability verification establish functional recovery within the tested environment.

They do not establish comprehensive virtualization performance, long-term stability, or security validation.

## 9. WSL2 Functionality & Operational Tradeoffs

Changing the Windows hypervisor configuration affected WSL2 functionality.

WSL2 uses a virtualization-based architecture that depends on Windows virtualization infrastructure.

The host-side remediation therefore affected functionality beyond the VirtualBox virtual machine.

VirtualBox was prioritized for the current Linux homelab environment.

### Documented Operational Impact

| Component | Outcome |
|---|---|
| VirtualBox | Intended VM configuration restored |
| Ubuntu Server | Successful two-vCPU operation |
| WSL2 | Functionality affected |
| Windows virtualization security | Complete final state not verified |

The observed WSL2 impact demonstrated that multiple applications and operating system capabilities can depend on shared virtualization infrastructure.

Restoring one workload does not necessarily establish that all other dependent workloads remain functional.

### Supplementary Operational Guidance

Similar host-side configuration changes outside a controlled lab should incorporate:

- Identification of virtualization-dependent applications.
- Assessment of operational requirements.
- Evaluation of security implications.
- Preservation of the existing configuration.
- Appropriate change authorization.
- Recovery and rollback planning.
- Post-change verification of affected workloads.

These are recommended operational practices rather than additional procedures confirmed as performed during the original exercise.

## 10. VirtualBox Extension Pack Compatibility

### Identified Issue

A separate version mismatch was identified between Oracle VirtualBox and its installed Extension Pack.

VirtualBox Extension Packs should match the installed VirtualBox release.

Version incompatibility can affect extension-dependent functionality.

### Corrective Action

The documented corrective procedure consisted of:

1. Identifying the Extension Pack version mismatch.
2. Removing the mismatched Extension Pack.
3. Installing an Extension Pack matching the installed VirtualBox release.

### Documented Outcome

| Component | Final Configuration |
|---|---|
| Oracle VirtualBox | Version 7.2.14 |
| VirtualBox Extension Pack | Matching version installed |

The Extension Pack version mismatch was corrected.

The original documentation does not establish that every Extension Pack feature was individually tested following installation.

The mismatch is documented as a separate compatibility issue and was not independently established as the cause of the multi-vCPU boot failure.

## 11. Supplementary Diagnostic Commands

The following commands provide additional diagnostic options for similar virtualization incidents.

They are not presented as commands confirmed to have been executed during the original virtualization recovery procedure.

### Linux Guest Diagnostics

```bash
lscpu
journalctl -b -p err
journalctl -b -1 -p err
```

| Command | Purpose |
|---|---|
| `lscpu` | Inspect guest CPU architecture and topology |
| `journalctl -b -p err` | Inspect current-boot errors and higher-severity entries |
| `journalctl -b -1 -p err` | Inspect previous-boot errors and higher-severity entries |

Previous-boot journal inspection depends on the availability of retained journal records.

Guest operating system logs may provide limited information when a failure occurs before the guest kernel or logging services become operational.

Host-side VirtualBox diagnostics may therefore be necessary for failures occurring during early virtual machine startup.

Although `lscpu` and journal inspection were practiced elsewhere in the foundational lab, their execution during this specific virtualization incident is not established.

### Windows Host Diagnostics

```powershell
systeminfo
bcdedit /enum
```

| Command | Purpose |
|---|---|
| `systeminfo` | Inspect Windows system and hypervisor information |
| `bcdedit /enum` | Inspect Windows boot configuration entries |

Windows System Information can also provide information about relevant hypervisor and virtualization-based security capabilities.

Administrative privileges may be required for applicable diagnostic operations.

These commands are inspection procedures rather than instructions to modify Windows boot or security configuration.

### VirtualBox Configuration Diagnostics

```powershell
VBoxManage --version
VBoxManage list extpacks
VBoxManage showvminfo "Ubuntu-Server01"
```

| Command | Purpose |
|---|---|
| `VBoxManage --version` | Inspect the installed VirtualBox version |
| `VBoxManage list extpacks` | Inspect installed Extension Packs |
| `VBoxManage showvminfo "Ubuntu-Server01"` | Inspect virtual machine configuration |

These commands require access to the VirtualBox command-line utility.

On Windows, the VirtualBox installation directory may need to be included in the command search path, or the executable may need to be invoked using its full path.

These commands provide supplementary verification options for platform version alignment and virtual machine configuration.

Their execution is not claimed as part of the original incident.

## 12. Evidence-Based Troubleshooting Principles

The investigation demonstrates the importance of evaluating symptoms across the complete technology stack.

```mermaid
flowchart TD
    A["Guest Operating System Symptoms"]
    B["Virtual Machine Configuration"]
    C["Virtualization Platform"]
    D["Host Operating System and Hypervisor"]
    E["Physical Hardware Virtualization"]

    A --> B --> C --> D --> E
```

A symptom observed inside a virtual machine does not necessarily originate within the guest operating system.

### Key Diagnostic Distinctions

| Observation | What It Establishes | What It Does Not Establish |
|---|---|---|
| Successful single-vCPU startup | Functional fallback configuration | Functional multi-vCPU operation |
| Microsoft hypervisor presence | Relevant host virtualization state | Automatic incompatibility |
| NEM-related findings | Relevant execution-path information | An error by themselves |
| Recovery after configuration changes | Functional recovery and support for the root cause assessment | Exact internal failure mechanism |
| Successful `nproc` result | Processing units available to the calling process | Comprehensive CPU performance |
| Restored VirtualBox functionality | Recovery of the intended VM configuration | Availability of every dependent workload |
| Matching Extension Pack | Version alignment | Successful operation of every extension feature |

The troubleshooting approach emphasizes establishing a working baseline, comparing configurations, correlating diagnostic evidence, implementing targeted corrective actions, and verifying the resulting behavior.

## 13. Supplementary Security & Operational Considerations

The following considerations represent recommended practices rather than additional security controls verified during the original exercise.

### Confidentiality

VirtualBox logs and Windows diagnostic output may contain environment-specific information, including:

- Host usernames.
- Local filesystem paths.
- Host and virtual machine identifiers.
- Hardware information.
- Installed software details.
- Network configuration.

Diagnostic evidence should be reviewed before public disclosure.

Raw diagnostic logs, credentials, and unnecessary host identifiers are not reproduced in this document.

### Integrity

Windows virtualization configuration changes can affect security capabilities that depend on the Microsoft hypervisor.

Virtualization-based security can provide isolated execution environments for applicable Windows security features.

Disabling relevant virtualization components may affect the availability or effectiveness of those protections.

The exact security impact depends on the enabled features and host configuration.

The final state of every affected security capability was not independently verified during this lab.

VirtualBox and its associated extensions should also be obtained from trusted sources, with software authenticity, integrity, and version compatibility evaluated where appropriate.

### Availability

The original multi-vCPU boot failure prevented the virtual machine from operating under its intended configuration.

The remediation restored functional two-vCPU operation.

However, the observed WSL2 impact demonstrated that host-side configuration changes can affect multiple virtualization-dependent workloads.

Appropriate recovery planning and post-change verification are important when modifying shared virtualization infrastructure.

## 14. Technical Skills Demonstrated

| Technical Area | Demonstrated Skills |
|---|---|
| Virtualization administration | VirtualBox configuration, virtual CPU allocation, Extension Pack compatibility |
| Infrastructure troubleshooting | Working and failing configuration comparison, fault isolation, root cause assessment |
| Diagnostic investigation | VirtualBox log inspection, host virtualization investigation |
| Windows host administration | Microsoft hypervisor and VBS dependency investigation |
| Linux administration | Guest startup verification and CPU availability inspection |
| Operational awareness | WSL2 dependency identification and remediation impact assessment |
| Security awareness | Recognition of virtualization-dependent security implications |
| Technical documentation | Troubleshooting sequence, corrective actions, verification results, and evidence limitations |

These competencies are relevant to Linux support, technical support, NOC, IT infrastructure support, and junior system administration roles.

The exercise demonstrates the importance of investigating failures across multiple infrastructure layers rather than treating guest operating system symptoms in isolation.

## 15. Documentation & Evidence

### Primary Source

`Lab-1 Primary Lab Document.docx`

Relevant sections:

- Section 2 — Lab environment.
- Section 9 — Major virtualization troubleshooting incident.
- Section 55.3 — VirtualBox multi-vCPU boot failure.
- Section 56 — Final lab environment.

### Evidence Classification

| Content Type | Evidence Basis |
|---|---|
| Virtual machine configuration | Original written lab records |
| Single-vCPU and multi-vCPU behavior | Documented observations |
| VirtualBox log findings | Original investigation summary |
| Windows virtualization findings | Original investigation summary |
| Host configuration changes | Documented corrective actions |
| `nproc` result | Documented command and result |
| WSL2 functionality impact | Documented operational observation |
| Extension Pack correction | Documented corrective action |
| Mermaid diagrams | Reconstructed technical representations |
| Supplementary diagnostic commands | Additional technical guidance |
| Security and operational considerations | Recommended practices |

Dedicated screenshots and complete raw VirtualBox diagnostic logs are not available for this exercise.

The recorded findings represent the original written troubleshooting observations rather than independently reproduced diagnostic output.

### Scope & Limitations

- This exercise represents foundational guided troubleshooting within a controlled local homelab.
- It is documented as foundational incident 55.3 in the Primary Lab Document.
- It is separate from the six guided practice scenarios containing 21 individual troubleshooting exercises.
- It is not one of the six independently completed troubleshooting tickets.
- The exact internal failure mechanism was not independently established.
- The complete Windows feature-state changes and exact corrective commands are not retained.
- The exact post-remediation VirtualBox execution backend was not independently verified.
- The WSL2 functionality impact is retained as an operational tradeoff.
- The complete final state of affected Windows security capabilities was not verified.
- The Extension Pack mismatch is treated as a separate compatibility issue.
- Comprehensive CPU stress testing, long-term stability testing, and production-grade availability testing are not claimed.

## 16. Final Status

The multi-vCPU boot failure was resolved within the documented Ubuntu Server virtualization environment.

The final operational configuration included:

- Oracle VirtualBox 7.2.14.
- Ubuntu Server 24.04 LTS.
- Two virtual CPUs.
- 3 GB RAM.
- A 30 GB virtual disk.
- LVM-based storage.
- Functional NAT networking.
- A matching VirtualBox Extension Pack.

Ubuntu Server successfully completed startup under the restored two-vCPU configuration.

Guest CPU availability was verified through the documented `nproc` result of `2`.

The restored virtual machine provided a functional foundation for subsequent Linux system administration, remote administration, service management, and structured troubleshooting exercises.

---

## Related Documentation

- [Server Deployment Overview](README.md)
- [Ubuntu Server Virtual Machine Deployment](virtual-machine-deployment.md)
- [Network Configuration](network-configuration.md)
- [System Baseline](system-baseline.md)
- [Process and Service Management](../02-system-administration/process-and-service-management.md)
- [Troubleshooting Methodology](../documentation/troubleshooting-methodology.md)
- [Troubleshooting Overview](../04-troubleshooting/README.md)
- [Main Repository README](../README.md)
