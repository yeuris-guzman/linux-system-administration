# Linux Command Reference

## Overview

This document provides a practical command-reference toolkit for Linux system administration, infrastructure diagnostics, remote administration, and structured troubleshooting.

It is based on the original Homelab 1 command reference and supporting practical exercises conducted within an Ubuntu Server environment.

Commands are organized by technical area to explain:

- What each command does.
- Which administrative or troubleshooting task it supports.
- How its output contributes to diagnostic decisions.
- Which operational precautions should be considered.

For detailed diagnostic reasoning and troubleshooting workflows, see [Troubleshooting Methodology](troubleshooting-methodology.md).

## Lab Environment

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 |
| Hypervisor | Oracle VirtualBox |
| Guest operating system | Ubuntu Server 24.04 LTS |
| Virtual machine | Ubuntu-Server01 |
| Hostname | ubuntu-server01 |
| CPU allocation | 2 vCPUs |
| Memory allocation | 3 GB RAM |
| Virtual disk | 30 GB |
| Storage architecture | LVM |
| Network interface | enp0s3 |
| Network configuration | VirtualBox NAT |
| Guest IPv4 address | 10.0.2.15/24 |
| Default gateway | 10.0.2.2 |
| Host SSH forwarding port | TCP 2222 |
| Guest SSH port | TCP 22 |

The configuration represents the documented lab environment rather than a current infrastructure inventory.

## Command Usage Conventions

- Values enclosed in angle brackets are placeholders and must be replaced before execution.
- Commands containing `sudo` require appropriate administrative authorization.
- Examples use the documented lab accounts, interfaces, addresses, and paths where applicable.
- Commands included in the original reference are not necessarily independently verified as executed during every associated exercise.
- Supplementary diagnostic commands are identified separately.
- Command blocks containing multiple examples are not necessarily intended to be executed sequentially as scripts.
- Configuration-changing commands should be preceded by appropriate inspection and followed by verification.

---

## 1. System Identification & Resource Information

| Command | Purpose | Troubleshooting application |
|---|---|---|
| `hostname` | Displays the current hostname. | Confirm server identity. |
| `hostnamectl` | Displays hostname and available system information. | Verify operating system, architecture, kernel, and virtualization environment. |
| `uname -r` | Displays the running kernel release. | Verify the active kernel after updates or reboot. |
| `nproc` | Reports processing units available to the current process. | Verify expected CPU availability. |
| `lscpu` | Displays CPU architecture and processor information. | Investigate CPU and vCPU recognition. |
| `free -h` | Displays memory and swap statistics. | Investigate memory availability and potential memory pressure. |
| `uptime` | Displays uptime, user count, and load averages. | Assess recent workload and system runtime. |
| `top` | Provides an updating view of processes and resource utilization. | Investigate CPU, memory, load, and process states. |

### Interpretation Notes

- Available memory is generally more useful than free memory alone when assessing Linux memory availability.
- Swap usage alone does not establish current memory pressure.
- Load averages are not CPU utilization percentages.
- CPU availability can be affected by process restrictions and virtualization configuration.

See [System Baseline & Resource Verification](../01-server-deployment/system-baseline.md).

---

## 2. Storage & Filesystems

| Command | Purpose | Troubleshooting application |
|---|---|---|
| `lsblk` | Displays block devices and their relationships. | Identify disks, partitions, LVM devices, and mount points. |
| `df -h` | Displays filesystem capacity and usage in human-readable units. | Investigate filesystem capacity exhaustion. |
| `df -i` | Displays inode usage where supported. | Investigate file-creation failures despite available data-block capacity. |
| `ls -ld <directory>` | Displays information about the directory itself. | Inspect directory ownership and permissions. |
| `sudo pvs` | Displays LVM physical volume information. | Identify storage contributing to LVM. |
| `sudo vgs` | Displays LVM volume group information. | Inspect total and unallocated volume group capacity. |
| `sudo lvs` | Displays LVM logical volume information. | Identify logical volumes and allocated capacity. |

### Supplementary Diagnostics

| Command | Purpose |
|---|---|
| `lsblk -f` | Inspect filesystem types and associated block devices. |
| `df -h /` | Inspect the filesystem containing the root directory. |
| `findmnt --target /` | Identify the mounted filesystem containing the specified path. |
| `findmnt --mountpoint /` | Verify an exact mount point. |
| `sudo du -x -h --max-depth=1 /var` | Estimate directory storage consumption within the starting filesystem. |

### Interpretation Notes

- Block-device capacity and filesystem capacity are different measurements.
- Unallocated LVM volume group capacity is not automatically available inside an existing filesystem.
- A filesystem can have available data blocks but insufficient inodes.
- Storage inspection does not independently establish filesystem integrity or hardware health.

See [Storage & Filesystem Management](../02-system-administration/storage-and-filesystem-management.md).

---

## 3. Network Interfaces, Addressing & Routing

| Command | Purpose | Troubleshooting application |
|---|---|---|
| `ip link` | Displays network interfaces and link information. | Identify interface existence and state. |
| `ip link show <interface>` | Displays information for a specific interface. | Investigate an individual network adapter. |
| `sudo ip link set <interface> up` | Administratively enables an interface. | Test runtime interface recovery. |
| `ip addr` | Displays interface addresses and prefixes. | Verify IPv4 and IPv6 configuration. |
| `ip route` | Normally displays routes from the main IPv4 routing table. | Investigate routing and default gateway configuration. |
| `ping -c 4 <host>` | Sends four ICMP echo requests under normal operation. | Test reachability and isolate connectivity problems. |

### Documented Lab Examples

```bash
ip link show enp0s3
sudo ip link set enp0s3 up
ip addr
ip route
ping -c 4 10.0.2.2
ping -c 4 8.8.8.8
ping -c 4 google.com
```

### Supplementary Diagnostics

```bash
ip -br link
ip -4 addr show enp0s3
ip route get 8.8.8.8
ip neigh
```

### Interpretation Notes

- Administrative interface state and operational link state are distinct.
- An interface can be administratively UP without working connectivity.
- A failed ping does not independently prove that a destination is unavailable.
- Runtime interface or route changes do not necessarily survive reboot.

See [Network Configuration & Connectivity Verification](../01-server-deployment/network-configuration.md).

---

## 4. DNS & Application Connectivity

| Command | Purpose | Troubleshooting application |
|---|---|---|
| `resolvectl status` | Displays systemd-resolved configuration and resolver information. | Inspect configured DNS servers and interface-specific settings. |
| `resolvectl query <hostname>` | Performs a name-resolution query through systemd-resolved. | Investigate hostname resolution independently of ICMP reachability. |
| `curl -I <URL>` | Requests HTTP response headers using HEAD for HTTP/HTTPS URLs. | Test application-layer connectivity and endpoint response. |

### Documented Reference Examples

```bash
resolvectl query google.com
curl -I https://changelogs.ubuntu.com/meta-release-lts
```

The HTTPS command and endpoint appear explicitly in the original Command Reference.

The exact response status and original terminal output are not retained. Its inclusion does not independently establish the exact HTTPS test performed during the initial network recovery.

### Interpretation Notes

- Successful external IP connectivity does not establish working DNS.
- Successful DNS resolution does not establish application availability.
- An HTTP response establishes communication with the responding endpoint, but its status and other details require interpretation.
- Some endpoints do not support HTTP HEAD even when other HTTP methods work.

---

## 5. Netplan & Persistent Network Configuration

| Command | Purpose | Troubleshooting application |
|---|---|---|
| `sudo netplan generate` | Generates backend network configuration and detects applicable configuration errors. | Inspect configuration validity before applying changes. |
| `sudo netplan apply` | Applies Netplan configuration. | Activate configured addressing, routing, and other network settings. |

### Supplementary Diagnostics

```bash
ls -l /etc/netplan/
sudo netplan get
sudo netplan try
```

The availability and behavior of supplementary Netplan commands depend on the installed version and configuration.

### Operational Considerations

- Configuration generation does not independently establish working connectivity.
- Applying network changes can interrupt remote SSH access.
- Runtime connectivity and persistence after reboot require separate verification.
- Preserve appropriate recovery access before modifying network configuration.

See [Network Configuration & Connectivity Verification](../01-server-deployment/network-configuration.md).

---

## 6. Process Inspection & Performance

| Command | Purpose | Troubleshooting application |
|---|---|---|
| `ps aux` | Displays a process snapshot with resource and ownership information. | Inspect process owners, PIDs, states, CPU, and memory usage. |
| `ps aux \| head` | Displays the beginning of the process listing. | Quickly inspect process-table headings and initial entries. |
| `ps aux \| grep <name>` | Filters process-listing text. | Search for potentially relevant processes. |
| `ps aux --sort=-%cpu \| head` | Sorts processes by reported CPU utilization. | Identify potential CPU-intensive processes. |
| `ps aux --sort=-%mem \| head` | Sorts processes by reported memory utilization. | Identify potential memory-intensive processes. |
| `pgrep <process>` | Searches process names using a pattern. | Locate matching process IDs. |
| `pgrep -a <process>` | Displays matching PIDs and command lines. | Obtain additional process context. |

### Documented Reference Examples

```bash
ps aux | grep ssh
pgrep sshd
pgrep -a sshd
```

### Supplementary Diagnostics

```bash
pgrep -x sshd
pgrep -af sshd
```

### Interpretation Notes

- `ps` provides a snapshot rather than continuous monitoring.
- The CPU percentage reported by `ps` is not necessarily instantaneous CPU utilization.
- `grep` can match unrelated processes or its own command line.
- `pgrep` normally matches process-name patterns; `-x` requests an exact name match.
- A matching process does not independently establish service availability.

See [Process & Service Management](../02-system-administration/process-and-service-management.md).

---

## 7. Shell Job Control

| Command or shortcut | Purpose | Troubleshooting application |
|---|---|---|
| `jobs` | Displays jobs associated with the current shell. | Identify running or stopped shell jobs. |
| `jobs -l` | Displays shell jobs with associated PIDs. | Relate shell job identifiers to processes. |
| `bg %<job>` | Resumes a stopped job in the background. | Continue a suspended command without occupying the foreground. |
| `fg %<job>` | Moves a job into the foreground. | Restore interactive control of a job. |
| `<command> &` | Starts a command asynchronously in the background. | Keep the shell available for additional operations. |
| `Ctrl+C` | Normally sends SIGINT to the foreground process group. | Interrupt an interactive command. |
| `Ctrl+Z` | Normally sends SIGTSTP to the foreground process group. | Suspend an interactive command. |

### Documented Reference Examples

```bash
sleep 1000 &
jobs
jobs -l
bg %1
fg %1
```

The `bg` and `fg` examples require a corresponding shell job to exist.

The commands are individual reference examples rather than a single executable script.

### Interpretation Notes

- A shell job ID is not the same as a Linux PID.
- Shell job listings are specific to the current shell's job table.
- Background execution does not automatically make a process persistent after logout.
- `Ctrl+Z` suspends a process rather than terminating it.

---

## 8. Process Termination

| Command | Purpose | Troubleshooting application |
|---|---|---|
| `kill <PID>` | Sends SIGTERM by default. | Request orderly process termination. |
| `kill -9 <PID>` | Sends SIGKILL. | Escalate when an authorized process cannot be terminated normally. |

### Operational Considerations

- Confirm the target PID and process identity before sending a signal.
- Prefer SIGTERM when appropriate.
- SIGKILL cannot be caught, blocked, or ignored by the target process.
- SIGKILL prevents normal application-level cleanup.
- Termination may not be immediately observable in every process state.
- Verify the resulting process state after the operation.

For systemd-managed services, consider the service-management interface before directly terminating associated processes.

See [Process & Service Management](../02-system-administration/process-and-service-management.md).

---

## 9. systemd Service Management

| Command | Purpose | Troubleshooting application |
|---|---|---|
| `systemctl status <service>` | Displays service state and available diagnostic information. | Inspect service health and recent activity. |
| `systemctl is-active <service>` | Reports current unit activity state. | Determine whether a service is currently active. |
| `systemctl is-enabled <service>` | Reports unit-file enablement state. | Inspect configured startup behavior. |
| `sudo systemctl start <service>` | Requests service activation. | Restore an inactive service. |
| `sudo systemctl stop <service>` | Requests service deactivation. | Perform authorized maintenance or controlled troubleshooting. |
| `sudo systemctl restart <service>` | Requests a service restart. | Restart a service when justified by evidence. |
| `sudo systemctl enable <service>` | Configures unit enablement where supported. | Establish configured startup behavior. |

### Documented Reference Example

```bash
systemctl status ssh
```

### Supplementary Diagnostics

```bash
systemctl --failed
systemctl status ssh.socket
systemctl cat ssh.service
systemctl show ssh.service -p ActiveState -p SubState -p MainPID
```

### Interpretation Notes

- Active and enabled describe different properties.
- Enabling a service does not necessarily start it immediately.
- An enabled service is not guaranteed to start successfully during boot.
- An active service is not necessarily accessible or functioning correctly.
- Socket activation can affect service and listener behavior.
- Restarting a service can interrupt active users and dependent applications.

See [Process & Service Management](../02-system-administration/process-and-service-management.md).

---

## 10. Journal & System Logging

| Command | Purpose | Troubleshooting application |
|---|---|---|
| `journalctl -u <service>` | Displays accessible journal entries associated with a unit. | Investigate service history. |
| `journalctl -u <service> -n <number>` | Limits output to recent matching entries. | Inspect recent service events. |
| `journalctl -u <service> --since "<time>"` | Filters matching entries by time. | Correlate service events with an incident. |
| `journalctl -p err -n <number>` | Displays recent entries at error priority or higher severity. | Investigate significant logged errors. |
| `journalctl -b -p err` | Displays matching errors from the current boot. | Investigate current-boot failures. |
| `journalctl -b -1 -p err` | Displays matching errors from the previous retained boot. | Investigate earlier boot-related failures. |

### Documented Reference Examples

```bash
journalctl -u ssh
journalctl -u ssh -n 10
journalctl -u ssh --since "30 minutes ago"
journalctl -p err -n 20
```

### Supplementary Diagnostics

```bash
journalctl --list-boots
journalctl -k -b
journalctl -u ssh -b
```

### Interpretation Notes

- Error-priority filtering includes priorities 0 through 3.
- Journal availability depends on permissions, configuration, and retention.
- Historical errors are not automatically the cause of a current incident.
- Correlate timestamps, affected components, symptoms, and current system state.
- An exit status of 0 generally indicates successful command or process completion, not necessarily successful application functionality.

See [Logging & Log Analysis](../02-system-administration/logging-and-log-analysis.md).

---

## 11. SSH & TCP Connection Troubleshooting

| Command | Purpose | Troubleshooting application |
|---|---|---|
| `ssh -p <port> <user>@<host>` | Initiates an SSH connection using a specified port. | Test remote administration access. |
| `ssh -v -p <port> <user>@<host>` | Initiates SSH with verbose diagnostic output. | Investigate connection and authentication stages. |
| `sudo ss -tlnp` | Displays listening TCP sockets, numeric endpoints, and available process information. | Identify expected service listeners. |
| `ss -tn` | Displays non-listening TCP sockets using numeric endpoints. | Inspect TCP connection states. |
| `whoami` | Displays the effective username. | Verify the current account identity. |
| `who` | Displays recorded logged-in sessions. | Inspect local and remote session information. |
| `echo $SSH_CONNECTION` | Displays SSH connection information when the variable is set. | Identify client and server addresses and ports. |
| `echo $SSH_CLIENT` | Displays SSH client information when the variable is set. | Inspect client connection details. |

### Documented Linux and SSH Examples

```bash
ssh -p 2222 labadmin@127.0.0.1
ssh -v -p 2222 labadmin@127.0.0.1
sudo ss -tlnp | grep :22
```

The SSH connection examples target the VirtualBox NAT forwarding endpoint from the Windows host.

### Windows PowerShell

```powershell
Test-NetConnection <host> -Port <port>
```

Documented lab example:

```powershell
Test-NetConnection 127.0.0.1 -Port 2222
```

This tests TCP connectivity to the specified endpoint. A successful result does not independently establish successful SSH authentication.

### Supplementary Diagnostics

```bash
sudo ss -ltnp 'sport = :22'
ss -tn state established
sudo sshd -t
systemctl status ssh.socket
```

### Interpretation Notes

- `ss -tn` is not restricted to established TCP connections.
- A listener does not independently establish successful authentication.
- Host-side TCP connectivity and guest-side service availability are separate diagnostic layers.
- A successful remote login provides stronger functional evidence than a service-state check alone.

See [SSH Configuration & Troubleshooting](../03-remote-administration/ssh-configuration-and-troubleshooting.md).

---

## 12. Users & Groups

| Command | Purpose | Troubleshooting application |
|---|---|---|
| `id` | Displays current process identity and group information. | Inspect active user and group credentials. |
| `id <user>` | Displays identity and group information for a named account. | Verify configured account membership. |
| `getent passwd <user>` | Queries the configured account database. | Verify account information. |
| `getent group <group>` | Queries the configured group database. | Verify group information and listed membership. |
| `sudo groupadd <group>` | Creates a group. | Establish group-based administration. |
| `sudo adduser <user>` | Creates a user through the distribution's adduser utility. | Provision an authorized user account. |
| `sudo usermod -aG <group> <user>` | Appends supplementary group membership. | Grant required group membership without replacing existing supplementary groups. |
| `su - <user>` | Starts a login-style shell as another user when authorized. | Test account-specific access and permissions. |

### Documented Reference Examples

```bash
sudo groupadd linuxsupport
sudo adduser junior1
sudo usermod -aG linuxsupport junior1
id junior1
getent passwd labadmin
getent group linuxsupport
su - junior1
```

### Interpretation Notes

- Configured group membership and active session credentials can differ.
- A new login session may be required after group membership changes.
- Omitting `-a` when using `usermod -G` can replace existing supplementary group memberships.
- Group membership alone does not establish access to a particular resource.

See [Users, Groups & Permissions](../02-system-administration/users-groups-and-permissions.md).

---

## 13. Ownership & Permissions

| Command | Purpose | Troubleshooting application |
|---|---|---|
| `ls -ld <directory>` | Displays ownership and permissions of the directory itself. | Investigate directory access. |
| `ls -l <file/path>` | Displays long-format information for files or directory contents. | Inspect ownership and permission bits. |
| `sudo chown :<group> <path>` | Changes group ownership without specifying a new user owner. | Correct resource group ownership. |
| `sudo chmod g+w <path>` | Adds group write permission. | Correct a verified group write-access problem. |
| `sudo chmod g+s <directory>` | Sets the directory setgid bit. | Establish group inheritance for newly created objects. |
| `sudo chmod 600 <file>` | Assigns owner read/write permissions and removes ordinary group/other access. | Restrict access to an appropriate sensitive file. |

### Documented Reference Examples

```bash
ls -ld /srv/linuxsupport
sudo chown :linuxsupport /srv/linuxsupport
sudo chmod g+w /srv/linuxsupport
sudo chmod g+s /srv/linuxsupport
sudo chmod 600 /etc/netplan/01-netcfg.yaml
```

The Netplan filename appears in the original Command Reference. Its inclusion does not independently establish that this was the exact configuration filename deployed during the initial network recovery.

### Supplementary Alternatives

```bash
sudo chgrp linuxsupport /srv/linuxsupport
```

The `chgrp` example provides an alternative method of changing group ownership.

### Interpretation Notes

- Directory write and execute permissions are important when creating or removing directory entries.
- File permissions and directory permissions serve different purposes.
- Conventional owner, group, and other permission classes are not simply added together.
- ACLs and privileged access can affect effective permissions.
- Changing group ownership does not automatically grant the owning group additional permissions.
- setgid supports group inheritance but does not automatically grant group write permission to every new file.
- Verify access using the affected user's credentials and the original operation.

See [Users, Groups & Permissions](../02-system-administration/users-groups-and-permissions.md).

---

## 14. Package Management

| Command | Purpose | Troubleshooting application |
|---|---|---|
| `sudo apt update` | Refreshes available package metadata. | Investigate stale repository information. |
| `sudo apt upgrade -y` | Upgrades eligible installed packages and automatically confirms prompts where applicable. | Perform authorized package maintenance. |
| `dpkg -l <package>` | Queries local package database information. | Inspect package installation and status. |
| `apt search <package>` | Searches available package metadata. | Identify available software. |
| `apt show <package>` | Displays package metadata. | Inspect software versions, dependencies, and descriptions. |
| `sudo apt install <package>` | Installs software and required dependencies. | Deploy required packages. |
| `sudo apt remove <package>` | Removes installed software while generally retaining package-managed configuration. | Uninstall software. |
| `sudo apt purge <package>` | Removes software and applicable package-managed configuration. | Perform more extensive package removal. |
| `sudo apt autoremove --dry-run` | Simulates removal of automatically installed packages considered unnecessary. | Preview dependency cleanup without performing removal. |

### Foundational Package Exercise Examples

```bash
dpkg -l tree
apt search '^tree$'
apt show tree
sudo apt install tree
tree --version
tree /srv/linuxsupport
sudo apt remove tree
sudo apt autoremove --dry-run
```

### Operational Considerations

- Review proposed package changes before automatically confirming upgrades.
- Use `sudo apt upgrade` without `-y` when reviewing proposed changes before confirmation is appropriate.
- Package database status does not independently establish functional software operation.
- Package removal and purging do not necessarily remove every associated user-generated file.
- Dry-run operations preview changes rather than performing the proposed removal.
- Verify package status and functionality as appropriate after changes.

See [Package & File Management](../02-system-administration/package-and-file-management.md).

---

## 15. Filesystem Navigation & Creation

| Command | Purpose | Troubleshooting application |
|---|---|---|
| `pwd` | Displays the current working directory. | Verify location before path-sensitive operations. |
| `cd <path>` | Changes the current working directory. | Navigate to relevant files and directories. |
| `mkdir <directory>` | Creates a directory. | Establish required directory structures. |
| `mkdir -p <path>` | Creates directories and missing parent directories as required. | Establish nested directory structures. |
| `touch <file>` | Creates a missing file or updates timestamps on an existing file. | Test file creation using a new filename. |
| `ls -R` | Recursively lists directory contents. | Inspect directory hierarchy and file placement. |

### Documented Reference Examples

```bash
cd ~/support-lab
mkdir -p ~/support-lab/logs
```

### Interpretation Notes

- Relative paths depend on the current working directory.
- The tilde normally expands to a user's home directory in supported shell contexts.
- Successfully touching an existing file does not independently prove permission to create a new file.
- Verify the intended directory and filename before making changes.

---

## 16. File Contents, Searching & Log Investigation

| Command | Purpose | Troubleshooting application |
|---|---|---|
| `cat <file>` | Displays file contents. | Inspect smaller files and logs. |
| `less <file>` | Opens an interactive text viewer. | Navigate and search larger files. |
| `head` | Displays the beginning of input. | Inspect initial output or headers. |
| `head -n <number>` | Displays a specified number of initial lines. | Limit diagnostic output. |
| `tail -n <number> <file>` | Displays a specified number of final lines. | Inspect the end of a log or output file. |
| `tail -f <file>` | Follows a file and displays appended data. | Observe live log updates. |
| `grep <pattern> <file>` | Displays lines matching a pattern. | Search logs and configuration files. |
| `grep -i <pattern> <file>` | Performs case-insensitive matching. | Locate matches regardless of capitalization. |
| `grep -n <pattern> <file>` | Includes line numbers with matching lines. | Identify exact match locations. |
| `grep -in <pattern> <file>` | Combines case-insensitive matching and line numbers. | Locate relevant events with line references. |
| `find <path> -name "<pattern>"` | Searches filesystem entries by name. | Locate files and directories. |

### Documented Reference Examples

```bash
find . -name "server.conf"
find . -name "*.txt"
```

### Supplementary Example

```bash
tail -F logs/application.log
```

The `-F` option can help follow a named log file across replacement or rotation events.

### Interpretation Notes

- `find` locates filesystem entries; `grep` searches text.
- Quote wildcard patterns when they should be interpreted by `find` rather than expanded by the shell.
- The end of a log file does not necessarily contain the latest events by timestamp.
- Missing `grep` matches do not establish that an event never occurred.
- Stop interactive log following with `Ctrl+C` when appropriate.

See [Logging & Log Analysis](../02-system-administration/logging-and-log-analysis.md).

---

## 17. Shell Output & Pipeline Operators

| Syntax | Purpose | Troubleshooting application |
|---|---|---|
| `command1 \| command2` | Passes standard output from one command to another command's standard input. | Combine diagnostic tools and filter output. |
| `command > file` | Redirects standard output, normally truncating an existing destination. | Save output when replacement is intentional. |
| `command >> file` | Redirects standard output in append mode. | Preserve existing contents while adding output. |

### Documented Reference Examples

```bash
tail -n 4 logs/application.log | grep "ERROR"
echo "ERROR Web service health check failed" >> logs/application.log
```

The application error message was generated as simulated log data during a controlled exercise.

### Supplementary Shell Features

```bash
command 2> errors.log
command >> output.log 2>&1
set -o pipefail
```

The `pipefail` example applies to shells that support that option, including Bash.

### Operational Considerations

- Standard output and standard error are separate streams.
- A redirection can truncate a file before the associated command executes.
- Appending output does not independently establish reliable or durable application logging.
- Without `pipefail`, a Bash pipeline normally returns the exit status of its final command.
- Verify destination paths before redirecting output.

---

## 18. File Copy, Move & Removal

| Command | Purpose | Troubleshooting application |
|---|---|---|
| `cp <source> <destination>` | Copies a file. | Preserve a configuration copy before modification. |
| `cp -r <source-directory> <destination-directory>` | Recursively copies directory contents. | Duplicate a directory hierarchy. |
| `mv <source> <destination>` | Moves or renames a filesystem entry. | Reorganize files or configurations. |
| `rm <file>` | Removes a file entry. | Remove authorized disposable files. |
| `rm -i <file>` | Requests interactive confirmation before removal. | Add a confirmation step. |
| `rmdir <directory>` | Removes an empty directory. | Clean up empty directory structures. |
| `rm -r <directory>` | Recursively removes directory contents. | Remove an authorized directory hierarchy. |

### Documented Reference Example

```bash
cp server.conf server.conf.bak
```

### Operational Considerations

- Copying a configuration file does not independently establish a verified recovery procedure.
- `cp` and `mv` can overwrite existing destination files.
- Recursive deletion can remove significant amounts of data.
- Inspect the intended target and any wildcard expansion before deletion.
- Preserve necessary diagnostic evidence and recovery copies.
- Removing a file does not necessarily release its storage immediately if references remain open.

See [Package & File Management](../02-system-administration/package-and-file-management.md).

---

## 19. Cron & Scheduled Tasks

| Command | Purpose | Troubleshooting application |
|---|---|---|
| `systemctl status cron` | Displays cron service state and available diagnostic information. | Investigate scheduler availability. |
| `systemctl is-enabled cron` | Reports cron unit-file enablement state. | Inspect configured startup behavior. |
| `crontab -l` | Lists the current user's crontab. | Verify scheduled entries and configuration. |
| `crontab -e` | Opens the current user's crontab for editing. | Create, modify, or remove scheduled tasks. |
| `journalctl -u cron --since "<time>"` | Displays matching cron journal entries within a specified time range. | Investigate scheduler activity around an expected execution time. |

### Documented Reference Example

```bash
journalctl -u cron --since "10 minutes ago"
```

### Foundational Scheduled Task Example

```cron
* * * * * date >> /home/labadmin/support-lab/cron-test.log
```

This active configuration belongs to the foundational scheduled-task exercise.

It is not presented as an exact transcription of the independent INC-003 ticket configuration.

### Cron Schedule Fields

| Field | Typical range |
|---|---|
| Minute | 0–59 |
| Hour | 0–23 |
| Day of month | 1–31 |
| Month | 1–12 |
| Day of week | 0–7, with 0 and 7 representing Sunday in common implementations |

An asterisk (`*`) represents every permitted value for the corresponding scheduling field.

The documented example runs once per minute under normal scheduler operation.

### Supplementary Diagnostics

```bash
systemctl is-active cron
pgrep -a cron
journalctl -u cron -b
```

### Interpretation Notes

- A leading `#` makes a crontab line a comment rather than an active entry.
- An active scheduler does not independently establish successful task execution.
- Verify the intended user's crontab, schedule, command, environment, and output permissions.
- Cron jobs can run with a different environment from an interactive shell.
- Journal evidence of attempted execution does not necessarily establish successful command completion.
- Verify the expected generated output when testing scheduled functionality.

See [Scheduled Task Administration](../02-system-administration/scheduled-task-administration.md).

---

## 20. System Control

| Command | Purpose | Troubleshooting application |
|---|---|---|
| `sudo reboot` | Requests a system reboot. | Perform authorized restart or persistence verification. |
| `sudo shutdown -h now` | Requests immediate shutdown, normally power-off on systemd systems. | Perform authorized system shutdown. |
| `sudo poweroff` | Requests system power-off. | Stop the system for maintenance or other authorized purposes. |

### Operational Considerations

- Verify that the operation targets the intended system.
- Account for active users and dependent services.
- Preserve necessary data and configuration.
- Obtain appropriate authorization before interrupting system availability.
- After a reboot, verify required services, connectivity, and application functionality.

---

## Troubleshooting Command Selection

The following table provides a compact starting point for common infrastructure investigations.

| Reported symptom | Initial diagnostic commands | Additional investigation |
|---|---|---|
| Server identity uncertain | `hostname`, `hostnamectl` | Verify the intended environment. |
| Slow system performance | `top`, `uptime`, `free -h` | Inspect resource-consuming processes. |
| Missing IP connectivity | `ip link`, `ip addr`, `ip route` | Inspect gateway and external connectivity. |
| Hostname resolution failure | `resolvectl status`, `resolvectl query` | Compare IP connectivity with DNS behavior. |
| SSH connection failure | `systemctl status ssh`, `ss`, `ssh -v` | Inspect forwarding, listeners, and authentication. |
| Service unavailable | `systemctl status`, `pgrep`, `journalctl` | Inspect listeners and functional behavior. |
| Permission denied | `id`, `ls -l`, `ls -ld` | Inspect effective credentials and resource permissions. |
| Storage capacity warning | `df -h`, `lsblk` | Investigate filesystem consumption and storage allocation. |
| File creation reports no space | `df -h`, `df -i` | Distinguish block exhaustion from inode exhaustion. |
| Scheduled task failure | `systemctl status cron`, `crontab -l` | Inspect scheduler logs and generated output. |
| Application log failure | `tail`, `grep`, `journalctl` | Inspect permissions, storage, and application state. |
| Package-related problem | `dpkg -l`, `apt show` | Inspect executable availability and package functionality. |

These are diagnostic starting points rather than mandatory sequences.

Select commands according to the reported symptom, available evidence, and affected infrastructure component.

---

## Independent Troubleshooting Ticket Index

The following completed independent tickets demonstrate practical applications of the command families covered in this reference.

| Ticket | Primary command families |
|---|---|
| [INC-001 — External Connectivity Failure](../04-troubleshooting/completed-incidents/INC-001-external-connectivity-failure.md) | ip link, ip addr, ip route, ping |
| [INC-002 — Shared File Permission Failure](../04-troubleshooting/completed-incidents/INC-002-shared-file-permission-failure.md) | id, ls, chmod |
| [INC-003 — Scheduled Task Failure](../04-troubleshooting/completed-incidents/INC-003-scheduled-task-failure.md) | systemctl, pgrep, journalctl, crontab |
| [INC-004 — SSH & Shared File Failure](../04-troubleshooting/completed-incidents/INC-004-ssh-and-shared-file-failure.md) | systemctl, ss, sshd, ssh, chmod |
| [INC-005 — Scheduled Log Update Failure](../04-troubleshooting/completed-incidents/INC-005-scheduled-log-update-failure.md) | systemctl, ls, chown, chmod |
| [INC-006 — Application Logging Failure](../04-troubleshooting/completed-incidents/INC-006-application-logging-failure.md) | ls, chown, df, rm, systemctl, pgrep, journalctl |

The dedicated incident reports contain the source-specific symptoms, diagnostic findings, corrective actions, verification results, and evidence limitations.

This index intentionally avoids duplicating complete incident command sequences.

For additional guided troubleshooting procedures, see [Guided Practice Scenarios](../04-troubleshooting/guided-practice/README.md).

---

## Diagnostic Commands vs. Corrective Operations

| Operation category | Examples |
|---|---|
| System inspection | hostnamectl, lscpu, free, top |
| Storage inspection | lsblk, df, pvs, vgs, lvs |
| Network inspection | ip link, ip addr, ip route |
| Service inspection | systemctl status, systemctl is-active |
| Log inspection | journalctl, grep, less, tail |
| Account inspection | id, getent |
| Network modification | ip link set, netplan apply |
| Service modification | systemctl start, stop, restart, enable |
| Access modification | chown, chmod, usermod |
| Package modification | apt install, remove, purge, upgrade |
| File modification | touch, cp, mv, rm |
| Scheduled-task modification | crontab -e |
| System availability modification | reboot, shutdown, poweroff |

Command behavior depends on the selected arguments and execution context.

Inspection should generally precede corrective action. Verification should follow each authorized change.

---

## Security & Operational Considerations

### Confidentiality

Review diagnostic output before sharing it publicly.

Potentially sensitive information includes:

- Usernames and internal hostnames.
- Network addresses and infrastructure details.
- Authentication information.
- Application configuration and log contents.
- Filesystem identifiers and internal directory structures.

The lab examples use documented controlled-environment identifiers.

Authentication secrets, private keys, and unrelated personal information should not be included in published diagnostic evidence.

### Integrity

Configuration-changing operations should be based on verified evidence.

Confirm the intended target, preserve appropriate recovery copies, and avoid unnecessary or excessively broad modifications.

A successful command exit status does not independently establish that the intended operational result was achieved.

### Availability

Service restarts, network changes, package upgrades, process termination, storage operations, and system shutdown can interrupt availability.

Consider operational dependencies and recovery requirements before executing disruptive commands.

---

## Documentation & Evidence

This reference is based on the following original Homelab 1 written records:

- Lab-1 Linux Command Reference.
- Lab-1 Primary Lab Document.
- Lab-1 Linux Concepts, Command Understanding & Extensions.
- Lab-1 Guided Practice Scenarios.
- Lab-1 Troubleshooting Scenarios Portfolio.

The original Command Reference provides the primary technical organization and documented command examples.

Supporting documents provide practical context, diagnostic relationships, and incident-specific evidence.

Supplementary commands and modern technical qualifications are included to improve reference accuracy and operational usefulness.

Their inclusion does not establish that every command was independently executed during the original lab.

## Scope & Limitations

This document is a practical reference rather than a complete Linux administration manual.

It does not establish:

- Execution of every listed command.
- Production infrastructure administration experience.
- Complete original terminal output.
- Advanced LVM modification experience.
- Comprehensive performance benchmarking.
- Enterprise monitoring or automation platform implementation.
- Independent verification of every possible command outcome.

Exact command availability and behavior can depend on the Linux distribution, utility version, installed packages, configuration, privileges, and execution environment.

## Final Status

**Status: Foundational Linux command reference documented.**

The reference organizes Linux command families into 20 technical categories and connects them to the associated administration exercises and troubleshooting tickets.

---

## Related Documentation

- [Project Overview](../README.md)
- [Server Deployment](../01-server-deployment/README.md)
- [System Administration](../02-system-administration/README.md)
- [Remote Administration](../03-remote-administration/README.md)
- [Troubleshooting Portfolio](../04-troubleshooting/README.md)
- [Troubleshooting Methodology](troubleshooting-methodology.md)
