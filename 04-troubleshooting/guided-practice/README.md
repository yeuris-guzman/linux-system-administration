# Guided Linux Troubleshooting Practice

## Overview

This document presents the guided troubleshooting exercises developed during Homelab 1 — Ubuntu Server & Remote Administration.

The exercises reinforce systematic infrastructure troubleshooting through controlled failure conditions, diagnostic investigation, targeted remediation, and functional verification.

| Scenario | Technical area | Exercises |
|---|---|---:|
| 1 | SSH troubleshooting | 3 |
| 2 | Network connectivity | 5 |
| 3 | Services, processes, and systemd | 4 |
| 4 | Users, groups, and permissions | 3 |
| 5 | Storage and filesystems | 3 |
| 6 | Logs and incident investigation | 3 |
| **Total** | | **21** |

## Scenario Navigation

- [Scenario 1 — SSH Troubleshooting](#scenario-1--ssh-troubleshooting)
- [Scenario 2 — Network Connectivity Troubleshooting](#scenario-2--network-connectivity-troubleshooting)
- [Scenario 3 — Services, Processes & systemd Troubleshooting](#scenario-3--services-processes--systemd-troubleshooting)
- [Scenario 4 — Users, Groups & Permissions Troubleshooting](#scenario-4--users-groups--permissions-troubleshooting)
- [Scenario 5 — Storage & Filesystem Troubleshooting](#scenario-5--storage--filesystem-troubleshooting)
- [Scenario 6 — Logs & Incident Investigation](#scenario-6--logs--incident-investigation)
- [Independent Ticket Relationships](#guided-practice--independent-ticket-relationships)

---

## Project Classification

These six guided practice scenarios comprise 21 individual troubleshooting exercises.

They are distinct from:

- The six foundational troubleshooting incidents summarized in the Primary Lab Document.
- The six independently completed troubleshooting tickets.

The guided exercises provide structured troubleshooting procedures and expected verification outcomes.

They are not presented as 21 independently completed incidents or as a collection of separately retained terminal-output captures.

For independent troubleshooting evidence, see the [Troubleshooting Portfolio](../README.md).

## Lab Environment

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 |
| Hypervisor | Oracle VirtualBox 7.2.14 |
| Guest operating system | Ubuntu Server 24.04 LTS |
| Virtual machine | Ubuntu-Server01 |
| Hostname | ubuntu-server01 |
| CPU allocation | 2 vCPUs |
| Memory allocation | 3 GB RAM |
| Virtual disk | 30 GB |
| Network mode | VirtualBox NAT |
| Network interface | enp0s3 |
| Observed DHCP-assigned guest IPv4 address | 10.0.2.15/24 |
| Default gateway | 10.0.2.2 |
| Host SSH endpoint | 127.0.0.1:2222 |
| Guest SSH port | TCP 22 |
| Administration account | labadmin |
| Permission-testing account | junior1 |
| Guided shared-access group | support |
| Guided configuration file | /opt/practice/app.conf |
| Guided storage image | /tmp/storage-lab.img |
| Guided storage mount point | /mnt/storage-lab |

The guided `support` group is distinct from the `linuxsupport` group used during foundational shared-directory administration.

The guided storage environment is also distinct from `/mnt/ticket006`, which was used during independent INC-006.
