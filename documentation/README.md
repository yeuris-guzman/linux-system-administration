# Linux Technical Documentation & Troubleshooting References

## Overview

This directory contains supporting technical documentation developed for Homelab 1 — Ubuntu Server & Remote Administration.

The documentation provides structured Linux command references, diagnostic workflows, troubleshooting decision maps, technical explanations, and operational safety considerations.

These resources support the foundational administration activities, six guided troubleshooting scenarios containing 21 exercises, and six independently completed troubleshooting tickets documented throughout this repository.

The primary objective is to reinforce understanding of system behavior, appropriate command selection, evidence-driven troubleshooting, targeted remediation, and functional verification.

---

## Documentation Index

| Document | Technical Coverage |
|---|---|
| [Linux Command Reference](command-reference.md) | 20 numbered technical sections |
| [Linux Troubleshooting Methodology](troubleshooting-methodology.md) | 25 numbered technical sections |

Both documents also contain supporting technical explanations, evidence classifications, operational considerations, and repository navigation.

---

## 1. Linux Command Reference

The Linux Command Reference provides organized technical guidance for administering and troubleshooting Ubuntu Server environments.

The reference explains command functionality, appropriate usage, diagnostic applications, output interpretation, and relevant operational precautions.

### Technical Coverage

| Section | Technical Area |
|---|---|
| 1 | System identification and resource information |
| 2 | Storage and filesystems |
| 3 | Network interfaces, addressing, and routing |
| 4 | DNS and application connectivity |
| 5 | Netplan and persistent network configuration |
| 6 | Process inspection and performance |
| 7 | Shell job control |
| 8 | Process termination |
| 9 | systemd service management |
| 10 | Journal and system logging |
| 11 | SSH and TCP connection troubleshooting |
| 12 | Users and groups |
| 13 | Ownership and permissions |
| 14 | Package management |
| 15 | Filesystem navigation and creation |
| 16 | File contents, searching, and log investigation |
| 17 | Shell output and pipeline operators |
| 18 | File copying, moving, and removal |
| 19 | Cron and scheduled tasks |
| 20 | System control |

### Representative Diagnostic Commands

| Command | Purpose |
|---|---|
| `ip addr` | Inspect network interface addressing |
| `ip route` | Inspect routing information |
| `ping` | Test applicable IP reachability |
| `resolvectl status` | Inspect DNS resolver configuration |
| `netplan get` | Inspect merged Netplan configuration |
| `systemctl status` | Inspect systemd unit state |
| `systemctl is-active` | Check current unit activity |
| `systemctl is-enabled` | Check unit enablement state |
| `journalctl` | Investigate system and service journals |
| `ss` | Inspect sockets and network listeners |
| `ps` | Inspect processes |
| `pgrep` | Identify matching processes |
| `id` | Inspect user and group identities |
| `ls -l` | Inspect file ownership and permissions |
| `df -h` | Inspect filesystem data-block capacity |
| `df -i` | Inspect inode utilization |
| `findmnt` | Inspect filesystem mount information |
| `crontab -l` | Inspect user crontab entries |
| `tail -f` | Observe newly appended file contents |

### Command Reference Objectives

- Understand command functionality rather than memorize syntax alone.
- Select diagnostic commands based on the reported symptom.
- Interpret command output within the applicable technical context.
- Distinguish diagnostic commands from corrective operations.
- Understand the potential consequences of administrative changes.
- Apply appropriate functional verification following remediation.

### Command Usage Conventions

- Replace documented placeholders before executing commands.
- Obtain appropriate authorization before performing administrative operations.
- Verify the intended system, interface, account, file, or storage target.
- Inspect relevant system state before applying corrective changes.
- Treat grouped command examples as reference material rather than automatically executable scripts.
- Verify the resulting system state following configuration changes.

The reference contains documented practical commands and supplementary technical guidance.

Not every command example represents a separately verified practical execution.

[View Complete Linux Command Reference](command-reference.md)

---

## 2. Linux Troubleshooting Methodology

The Linux Troubleshooting Methodology provides a structured framework for investigating infrastructure, operating system, service, connectivity, permission, storage, and scheduled task failures.

It expands the original Homelab 1 Linux Troubleshooting Quick Reference & Decision Guide into a detailed technical resource.

The methodology emphasizes evidence collection, logical fault isolation, targeted corrective actions, and functional verification.

### Technical Coverage

| Section | Technical Area |
|---|---|
| 1 | General troubleshooting methodology |
| 2 | Master troubleshooting decision map |
| 3 | Network connectivity troubleshooting |
| 4 | Missing IP configuration and network persistence |
| 5 | System performance troubleshooting |
| 6 | Process identification and controlled termination |
| 7 | Shell job control |
| 8 | Service and application availability troubleshooting |
| 9 | Service runtime state and startup configuration |
| 10 | Log and journal investigation |
| 11 | SSH and remote connectivity troubleshooting |
| 12 | Ownership and permission troubleshooting |
| 13 | Shared directory group inheritance |
| 14 | Storage capacity and inode troubleshooting |
| 15 | Package management troubleshooting |
| 16 | Filesystem searching and configuration change safety |
| 17 | Scheduled task troubleshooting |
| 18 | Virtualization and host-level troubleshooting |
| 19 | Multi-fault incident troubleshooting |
| 20 | Verification methodology |
| 21 | Independent troubleshooting ticket mapping |
| 22 | Diagnostic starting points |
| 23 | Incident documentation standards |
| 24 | Confidentiality, integrity, and availability |
| 25 | Core troubleshooting rules |

### Methodology Objectives

- Develop a repeatable troubleshooting process.
- Identify affected infrastructure components and dependencies.
- Interpret relevant Linux diagnostic evidence.
- Distinguish symptoms from underlying technical causes.
- Identify multiple contributing fault conditions.
- Apply targeted and authorized corrective actions.
- Verify restored functionality.
- Distinguish runtime recovery from persistent configuration.
- Document technical findings and verification limitations.

[View Complete Linux Troubleshooting Methodology](troubleshooting-methodology.md)

---

## 3. Structured Troubleshooting Framework

The documentation reinforces the following operational approach:

**Inspect → Understand → Act → Verify**

### General Troubleshooting Workflow

```mermaid
flowchart TD
    A["Identify Reported Issue"]
    B["Establish Expected Behavior"]
    C["Collect Diagnostic Evidence"]
    D["Isolate Affected Component"]
    E["Identify Fault Conditions"]
    F["Apply Targeted Correction"]
    G["Retest Affected Operation"]
    H{"Functionality Restored?"}
    I["Investigate Remaining Faults"]
    J["Verify Resulting State"]
    K["Evaluate Persistence Requirements"]
    L["Document Findings and Limitations"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H -->|No| I
    I --> C
    H -->|Yes| J
    J --> K
    K --> L
```

### Core Troubleshooting Principles

1. Identify the reported symptom and affected operation.
2. Determine expected system behavior.
3. Reproduce the failure when safe and appropriate.
4. Inspect relevant configuration and operating state.
5. Collect diagnostic evidence before making changes.
6. Identify affected components and contributing fault conditions.
7. Apply the minimum justified corrective action.
8. Retest the original affected operation.
9. Continue investigating if additional symptoms remain.
10. Evaluate applicable persistence requirements.
11. Document findings, corrective actions, and verification limitations.

The workflow represents general troubleshooting guidance rather than a verbatim execution record for every practical activity.

---

## 4. Application to Independent Troubleshooting Tickets

The supporting documentation reinforces the technical knowledge applied throughout the six independently completed troubleshooting tickets.

| Ticket | Supporting Documentation Topics |
|---|---|
| [INC-001](../04-troubleshooting/completed-incidents/INC-001-external-connectivity-failure.md) | Network addressing, routing, and external connectivity |
| [INC-002](../04-troubleshooting/completed-incidents/INC-002-shared-file-permission-failure.md) | User identity, group membership, and file permissions |
| [INC-003](../04-troubleshooting/completed-incidents/INC-003-scheduled-task-failure.md) | Systemd, cron, and scheduled task verification |
| [INC-004](../04-troubleshooting/completed-incidents/INC-004-ssh-and-shared-file-failure.md) | SSH services, sockets, listeners, and permissions |
| [INC-005](../04-troubleshooting/completed-incidents/INC-005-scheduled-log-update-failure.md) | Scheduler availability, file ownership, and log output |
| [INC-006](../04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md) | Directory ownership, inode exhaustion, cron, and application logging |

All six tickets were independently completed within a controlled Linux homelab.

They are separate from the foundational troubleshooting incidents and guided troubleshooting exercises.

The individual tickets contain the documented investigations, corrective actions, verification results, and applicable evidence limitations.

The supporting references do not replace the original ticket documentation.

[View Independent Troubleshooting Portfolio](../04-troubleshooting/completed-incidents/README.md)

---

## 5. Diagnostic Commands vs. Corrective Operations

The documentation distinguishes between commands used to inspect system behavior and commands used to modify system state.

### Diagnostic Operations

| Operation | Representative Commands |
|---|---|
| Inspect network configuration | `ip addr`, `ip route` |
| Inspect service state | `systemctl status` |
| Inspect processes | `ps`, `pgrep` |
| Inspect logs | `journalctl`, `tail` |
| Inspect permissions | `id`, `ls -l` |
| Inspect storage | `df -h`, `df -i` |
| Inspect scheduled tasks | `crontab -l` |

### Corrective Operations

| Operation | Representative Commands |
|---|---|
| Modify network configuration | `ip route add`, `netplan apply` |
| Modify service state | `systemctl start`, `systemctl stop` |
| Modify startup enablement | `systemctl enable`, `systemctl disable` |
| Modify permissions | `chmod` |
| Modify ownership | `chown`, `chgrp` |
| Modify scheduled tasks | `crontab -e` |

Diagnostic inspection should generally precede corrective operations.

Corrective commands require appropriate authorization, verification of the intended target, and consideration of their operational impact.

These commands are representative reference examples rather than a sequential execution procedure.

---

## 6. Functional Verification Principles

The documentation emphasizes the distinction between inspecting component state and verifying the intended operation.

| Component State | Functional Verification |
|---|---|
| Network interface operational | Required destination is reachable |
| Default route present | External connectivity succeeds |
| SSH service active | Intended remote SSH connection succeeds |
| Correct group membership | Intended file operation succeeds |
| Cron service active | Expected automatic scheduled output occurs |
| Log destination writable | Intended application or scheduled output is generated |
| Available filesystem blocks | Required storage operation succeeds |
| Available inodes | Intended new-file creation succeeds |

Available filesystem blocks and inodes are resource indicators. Neither measurement alone guarantees successful file creation.

Other requirements, including applicable permissions, mount state, quotas, and available resources, must also be considered.

### Important Technical Distinctions

- Runtime recovery does not independently establish persistent recovery.
- An enabled service is not necessarily currently active.
- An active service does not independently establish application functionality.
- Correct group membership does not guarantee sufficient filesystem permissions.
- Manual log writing does not independently establish automatic scheduled execution.
- Available data-block capacity does not guarantee available inodes.
- Restoring one component does not necessarily resolve every contributing fault.

These principles are particularly relevant to the multi-fault investigations documented in INC-004, INC-005, and INC-006.

---

## 7. Troubleshooting Documentation Standards

The supporting methodology establishes a structured approach to documenting technical investigations.

### Recommended Ticket Documentation

1. Reported issue and affected operation.
2. Relevant infrastructure and system configuration.
3. Diagnostic investigation.
4. Observed symptoms and supporting evidence.
5. Identified fault conditions.
6. Corrective actions.
7. Functional verification.
8. Applicable persistence verification.
9. Technical lessons and evidence limitations.

The documentation distinguishes between confirmed findings, reported observations, derived technical conclusions, and supplementary diagnostic recommendations.

Unsupported historical causes or verification results should not be introduced.

The individual troubleshooting tickets remain the primary repository documents for their respective investigations.

---

## 8. Security & Operational Considerations

The supporting documentation incorporates confidentiality, integrity, and availability considerations relevant to Linux infrastructure administration.

### Confidentiality

- Protect administrative credentials.
- Restrict access to authorized users and groups.
- Avoid unnecessary exposure of sensitive diagnostic information.
- Review configuration files and logs before public disclosure.
- Use encrypted remote administration protocols.

### Integrity

- Inspect configuration before applying changes.
- Verify intended administrative targets.
- Preserve appropriate ownership and permissions.
- Apply targeted corrective actions.
- Validate applicable configuration changes.
- Maintain appropriate configuration backups.

### Availability

- Investigate service and infrastructure dependencies.
- Maintain alternative administrative access where practical.
- Evaluate the impact of service interruptions.
- Monitor applicable storage and resource availability.
- Verify restored functionality.
- Evaluate persistence and recovery requirements.

### Operational Safety

Potentially disruptive operations require particular care, including:

- Process termination.
- Service interruption.
- Network configuration changes.
- Permission and ownership modifications.
- File removal.
- Filesystem formatting.
- Controlled storage exhaustion.
- System shutdown and reboot.

Controlled fault-injection procedures are intended for authorized, isolated homelab environments.

These considerations represent technical guidance and operational principles rather than a claim that every recommended safeguard was implemented.

---

## 9. Technical Competencies Reinforced

### Linux System Administration

- Linux command-line administration.
- Process and service management.
- User and group administration.
- Filesystem ownership and permissions.
- Package and file management.
- Storage and filesystem diagnostics.

### Networking & Remote Administration

- IPv4 addressing and routing.
- DHCP and DNS diagnostics.
- Persistent network configuration.
- Network connectivity investigation.
- TCP listener inspection.
- SSH service and socket troubleshooting.

### IT Operations & Troubleshooting

- System and application log investigation.
- Scheduled task administration.
- Diagnostic command selection.
- Structured fault isolation.
- Multi-fault investigation.
- Targeted remediation.
- Functional verification.
- Technical documentation.

---

## 10. Professional Relevance

The supporting technical references reinforce practical competencies relevant to:

| Professional Role | Relevant Documentation |
|---|---|
| NOC Technician or Analyst | Connectivity, service availability, and diagnostic workflows |
| Technical Support Engineer | Structured troubleshooting and fault isolation |
| Linux Support Engineer | Linux services, permissions, storage, and processes |
| Application Support Analyst | Application dependencies, scheduled tasks, and logs |
| Linux Web Hosting Support | SSH, filesystem permissions, and service diagnostics |
| IT Infrastructure Support | System configuration and operational troubleshooting |
| Junior Linux System Administrator | Linux administration and diagnostic command usage |

The documentation demonstrates the organization of technical knowledge into structured, reusable administrative and troubleshooting references.

---

## Documentation Status

| Component | Status |
|---|---|
| Linux Command Reference | Completed |
| Command Reference numbered sections | 20 |
| Linux Troubleshooting Methodology | Completed |
| Troubleshooting Methodology numbered sections | 25 |
| Supporting documentation index | Completed |
| Independent ticket navigation | Included |
| Diagnostic and corrective command distinctions | Documented |
| Functional verification principles | Documented |
| Security and operational considerations | Documented |

---

## Scope & Limitations

The supporting documentation was developed within the context of a controlled Ubuntu Server homelab.

It does not represent production infrastructure operating procedures, enterprise incident response policies, or professional production administration experience.

The command reference and troubleshooting methodology are supporting technical resources rather than complete raw execution transcripts.

Some command examples and troubleshooting procedures provide supplementary technical guidance rather than separately verified practical implementations.

The documentation does not claim that every referenced command, diagnostic workflow, or recommended security control was independently executed.

Actual practical findings, corrective actions, and verification results are documented within the corresponding technical documents and troubleshooting tickets.

---

## Related Documentation

### Infrastructure Administration

- [Server Deployment & Configuration](../01-server-deployment/README.md)
- [System Administration](../02-system-administration/README.md)
- [Remote Administration](../03-remote-administration/README.md)

### Troubleshooting Portfolio

- [Troubleshooting Portfolio Overview](../04-troubleshooting/README.md)
- [Guided Troubleshooting Practice](../04-troubleshooting/guided-practice/README.md)
- [Independently Completed Troubleshooting Tickets](../04-troubleshooting/completed-incidents/README.md)

### Repository Overview

- [Main Repository README](../README.md)
