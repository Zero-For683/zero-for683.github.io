---
title: "Projects"
layout: single
permalink: /projects/
author_profile: true
description: Seven security projects, ordered from most to least significant.
---

These projects show how I build, attack, and defend systems end to end. The first three are my strongest work: a detection lab, a team-built Security Operations Center (SOC), and a malware analysis report.

1. **[Active Directory attack and detection lab](#active-directory-attack-and-detection-lab):** detected five Active Directory attacks with custom rules
2. **[Atlas Industrial SOC](#atlas-industrial-soc):** designed and deployed a SOC as part of a six-person team
3. **[Agent Tesla malware triage](#agent-tesla-malware-triage):** analyzed a fresh infostealer sample and published its indicators
4. **[RapidAscent apprenticeship projects](#rapidascent-apprenticeship-projects):** delivered architecture, threat-hunting, and attribution reports
5. **[GOAD Active Directory lab](#goad-active-directory-lab):** building a multi-domain attack range with monitoring
6. **[Exploit development](#exploit-development):** wrote exploits for Windows memory-corruption bugs
7. **[Web security tooling](#web-security-tooling):** building Python tools for web application testing

## Active Directory attack and detection lab

<span class="overline">Detection engineering · Active Directory · Incident response</span>

I detected five common Active Directory (AD) attacks with custom rules, then investigated the intrusion from the logs. The lab ran a Windows Server 2022 domain controller, a domain-joined Windows 10 workstation, a Kali Linux attacker, and the Wazuh security information and event management (SIEM) platform.

- **Attacked the domain** with Kerberoasting, AS-REP roasting, password spraying, pass-the-hash, and DCSync
- **Wrote detection rules** in Wazuh for each attack and tested them against normal activity to limit false positives
- **Mapped coverage** to MITRE ATT&CK, a public knowledge base of attacker techniques
- **Rebuilt the attack timeline** from Windows event logs with EvtxECmd and Timeline Explorer

**Tools:** Wazuh, Sysmon, Impacket, NetExec, Kerbrute, EvtxECmd, Timeline Explorer, ATT&CK Navigator

**Links:** [Repository](https://github.com/Zero-For683/ad_attack_and_detection_lab) · [Writeup series](/topics/detection-engineering/)

## Atlas Industrial SOC

<span class="overline">Security operations · Architecture · Team project</span>

Our six-person team designed and deployed a SOC for Atlas Industrial, a fictional manufacturing company. We documented every stage, from business profile to live monitoring.

- **Assessed risk** with a risk register and a STRIDE threat model
- **Designed the network** with a logical architecture, per-host firewall rules, and an access control matrix
- **Deployed the services:** Wazuh, Tryton enterprise resource planning (ERP) with PostgreSQL, and Vaultwarden, with Docker Compose for the application stack
- **Wrote the security program:** a control plan, SIEM use cases, a patching policy, and a compliance map to the NIST Cybersecurity Framework (CSF)

**Tools:** Wazuh, Docker, PostgreSQL, Tryton, Vaultwarden, Ubuntu, Windows Server 2025

**Links:** [Repository](https://github.com/Zero-For683/atlas_industrial) · [Writeup series](/topics/blue-teaming/)

## Agent Tesla malware triage

<span class="overline">Malware analysis · Threat intelligence</span>

I identified a recent Agent Tesla infostealer sample, traced how it evades sandboxes and hides inside a trusted process, and published its indicators of compromise (IOCs). The sample had been on VirusTotal for about 17 hours, and 36 of 67 antivirus engines flagged it.

- **Analyzed the file statically** with PEStudio and found a high-entropy, AutoIt-compiled executable that hides a packed payload
- **Ran the sample** in an isolated FlareVM and REMnux lab, monitored by Procmon, Wireshark, and INetSim
- **Uncovered two evasion layers:** virtual machine artifact checks and a hosting check against `ip-api.com`
- **Confirmed process hollowing** into the Microsoft-signed `RegSvcs.exe` with a memory dump of the injected process
- **Extracted the command-and-control (C2) channel,** which exfiltrates stolen data over SMTP, and mapped the behavior to MITRE ATT&CK

**Tools:** FlareVM, REMnux, PEStudio, Procmon, Wireshark, INetSim, ProcDump, VirusTotal

**Links:** [Repository and full report](https://github.com/Zero-For683/malware-triage-agent-tesla)

## RapidAscent apprenticeship projects

<span class="overline">Security architecture · Threat hunting · Attribution</span>

During my RapidAscent apprenticeship, I wrote client-style reports and briefings for realistic business scenarios.

- **Security architecture:** assessed two organizations, Sirius Cybernetics and SkyGuard, and delivered written reports and an executive briefing
- **Threat hunting:** mapped likely attack paths and built an ATT&CK layer for DroneSwarm Technologies
- **Attack attribution:** attributed espionage campaigns against U.S. defense contractors to APT10, APT29, and Lazarus Group in a written report and presentation
- **Automation:** wrote a Python script with `pyattck` that lists each threat group's malware, tools, and ATT&CK techniques

**Tools:** MITRE ATT&CK, Python, `pyattck`

**Links:** [Repository](https://github.com/Zero-For683/RapidAscent_Projects)

## GOAD Active Directory lab

<span class="overline">Homelab · Red team · In progress</span>

I'm building a multi-domain, multi-forest AD range with GOAD (Game of Active Directory) to practice full attack paths and the detections for each step. Wazuh monitors every host.

- **Built the range** with Vagrant and connected each host to Wazuh
- **Configured the attack host** with `/etc/hosts` entries and Kerberos realms in `/etc/krb5.conf`
- **Enumerated the domains** with RustScan, NetExec, and Kerbrute, and mapped the findings for the next phase

**Tools:** GOAD, Vagrant, Wazuh, Kali Linux, RustScan, NetExec, Kerbrute

**Links:** [Writeup series](/topics/homelab/)

## Exploit development

<span class="overline">Offensive security · Windows exploitation</span>

I wrote proof-of-concept exploits for Windows memory-corruption bugs and built tools to speed up the process.

- **Stack buffer overflow:** SyncBreeze 10.0.28
- **Structured exception handler (SEH) overwrites:** Disk Pulse 10.0.12 and KNet 1.04b
- **Shellcode tooling:** Python helpers that generate staged reverse-shell shellcode

**Tools:** Python, WinDbg, `msf-pattern`, `msfvenom`

**Links:** [Repository](https://github.com/Zero-For683/Exploit-Development) · [SyncBreeze writeup]({% post_url 2026-02-05-Developing-Syncbreeze-Exploit-P1 %}) · [SEH writeup]({% post_url 2026-02-25-Exploiting-SEH-Overflows %})

## Web security tooling

<span class="overline">Offensive security · Python · In progress</span>

I'm building Python tools for web application testing as a regular practice routine. So far, the repository includes testers for cross-site scripting (XSS) and server-side request forgery (SSRF).

**Tools:** Python

**Links:** [Repository](https://github.com/Zero-For683/autopwn-yourself)
