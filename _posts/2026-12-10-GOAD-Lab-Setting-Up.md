---
title: GOAD - Lab Build & Environment Setup
categories:
  - homelab
tags:
  - active-directory
  - red-team
  - blue-team
  - detection-engineering
  - vulnerability-management
  - wazuh
  - goad
  - homelab
  - soc
---

## Overview

This series covers the full lifecycle of an Active Directory environment: attack it, detect it, then fix it. The lab is [GOAD-Light](https://orange-cyberdefense.github.io/GOAD/) from Orange Cyberdefense, with the Wazuh extension for SIEM coverage.

The project runs in four stages:

1. **Attack:** Compromise the domain phase by phase (recon, initial access, lateral movement, privilege escalation, persistence).
2. **Detect:** For each phase, find the evidence in Wazuh and write or tune detections where coverage is missing.
3. **Assess:** Scan the environment with Greenbone/Nessus and map attack paths with BloodHound.
4. **Remediate:** Patch and harden everything found, then verify the attacks no longer work.

This post covers the lab build.

## The Lab

GOAD-Light is a vulnerable AD environment with:

- **3 VMs**
- **1 forest**
- **2 domains** (`sevenkingdoms.local` and its child `north.sevenkingdoms.local`)


![Goad Setup Picture](/assets/images/goad/goad_setup_pic.png)

| Host | Role | Domain | IP |
|---|---|---|---|
| KINGSLANDING | DC01 | sevenkingdoms.local | 192.168.56.10 |
| WINTERFELL | DC02 | north.sevenkingdoms.local | 192.168.56.11 |
| CASTELBLACK | SRV02 (IIS, MSSQL) | north.sevenkingdoms.local | 192.168.56.22 |

The parent/child trust, MSSQL server, and built-in misconfigurations give plenty of attack paths while fitting on a single 32GB host.

## Network

All lab VMs sit on an isolated host-only network (`192.168.56.0/24`). Attack traffic, AD traffic, and Wazuh agent traffic stay inside it, so nothing reaches my home network.

## Provisioning

The GOAD script provisions the VMs over SSH and WinRM, then pushes domain configs, users, GPOs, and trusts. My first run stalled because the NICs came up with broken DHCP and DNS settings, so the VMs could not reach each other or the host.

The fix was setting static IPs on each VM and confirming DNS resolution before rerunning the script. After that it completed cleanly.

> Default credentials for all VMs are `vagrant:vagrant` (local admin), which is useful for manual fixes.

If provisioning fails, check DNS and host-to-VM connectivity first. If you are running a VPN, disable it!

## Wazuh

The GOAD Wazuh extension deploys a Wazuh server and installs agents on every lab VM. All agents are active and reporting.

![Wazuh Setup Completed](/assets/images/goad/wazuh_setup_pic.png)

## Why a Self-Hosted Lab

Platforms like HTB and TryHackMe cover the offensive side well, but you can't see the defender's view or fix the vulnerability. Here I control the logging, detection rules, and patching, so every attack becomes an investigation and a remediation exercise.

## Next

I will writeup my attack on the AD environment, followed by a writeup on detection with wazuh.

> Throughout the attack phases I use Orange Cyberdefense's [AD mindmap](https://orange-cyberdefense.github.io/ocd-mindmaps/) as a reference.