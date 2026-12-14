---
title: "Projects"
layout: single
permalink: /projects/
author_profile: true
description: Security projects I've built and documented, most significant first.
---

## Active Directory Attack & Detection Lab

<span class="overline">Detection engineering · Active Directory · Incident response</span>

An end-to-end purple-team lab. I built a Windows Server 2022 domain with a joined Windows 10 workstation, ran common Active Directory attacks from Kali, wrote custom Wazuh rules to detect each one, and then investigated the intrusion forensically from the logs.

- Executed Kerberoasting, AS-REP roasting, password spraying, pass-the-hash, and DCSync against a deliberately misconfigured domain
- Wrote and tuned custom Wazuh detection rules for each technique, validated against benign activity to keep false positives down
- Mapped coverage to MITRE ATT&CK and rebuilt the attack timeline with Eric Zimmerman's EvtxECmd and Timeline Explorer

**Technologies:** Wazuh · Sysmon · Windows Server 2022 · Windows 10 · Kali Linux · Impacket · NetExec · Kerbrute · MITRE ATT&CK Navigator

**Repository:** [github.com/Zero-For683/ad_attack_and_detection_lab](https://github.com/Zero-For683/ad_attack_and_detection_lab) · **Writeup series:** [Detection engineering →](/topics/detection-engineering/)

---

## Atlas Industrial SOC

<span class="overline">Security operations · Architecture · Team project</span>

A team project to scope, design, and deploy a Security Operations Center for a fictional manufacturing enterprise, documented step by step from business profile to live monitoring.

- Built the organizational profile, a risk register, and a STRIDE threat model
- Designed the logical and network architecture with per-host firewall rulesets and an access control matrix
- Deployed Wazuh, Tryton ERP, PostgreSQL, and Vaultwarden in Docker, with a security control plan mapped to NIST CSF and SIEM use cases

**Technologies:** Wazuh · Docker · PostgreSQL · Tryton ERP · Vaultwarden · Ubuntu · Windows Server 2025 · NIST CSF · STRIDE

**Repository:** [github.com/Zero-For683/atlas_industrial](https://github.com/Zero-For683/atlas_industrial) · **Writeup series:** [Blue teaming →](/topics/blue-teaming/)

---

## Agent Tesla Malware Triage

<span class="overline">Malware analysis · Threat intelligence</span>

A full triage and threat intelligence report on a fresh Agent Tesla sample pulled from MalwareBazaar, analyzed in an isolated FlareVM and REMnux lab.

- Static analysis of an AutoIt-packed PE with PEStudio, and dynamic analysis with Procmon, Wireshark, and INetSim
- Identified two layers of sandbox evasion and process hollowing into the Microsoft-signed `RegSvcs.exe`
- Confirmed the family through memory forensics on the hollowed process, extracted the SMTP C2 infrastructure, and published IOCs with an ATT&CK mapping

**Technologies:** FlareVM · REMnux · PEStudio · Procmon · Wireshark · INetSim · ProcDump · VirusTotal

**Repository:** [github.com/Zero-For683/malware-triage-agent-tesla](https://github.com/Zero-For683/malware-triage-agent-tesla)

---

## RapidAscent Professional Projects

<span class="overline">Security architecture · Threat hunting · Attribution</span>

Client-style deliverables completed during my RapidAscent cybersecurity apprenticeship, written and presented as they would be to a real organization.

- **Security architecture:** assessments and recommendations for two organizations (Sirius Cybernetics and SkyGuard), delivered as written reports and an executive briefing
- **Threat hunting:** avenues-of-approach analysis and an ATT&CK layer for a drone-technology company (DroneSwarm Technologies)
- **Attack attribution:** a threat report and presentation attributing an intrusion to a threat actor
- **Automation:** a Python tool built on `pyattck` that lists the malware, tools, and ATT&CK techniques for any threat group

**Technologies:** MITRE ATT&CK · Python · pyattck · threat modeling · executive reporting

**Repository:** [github.com/Zero-For683/RapidAscent_Projects](https://github.com/Zero-For683/RapidAscent_Projects)

---

## GOAD Active Directory Lab

<span class="overline">Homelab · Red team · In progress</span>

A multi-domain, multi-forest Active Directory range built on GOAD (Game of Active Directory), monitored by Wazuh. I'm using it to practice full attack paths and the matching detections.

- Built the lab and SIEM integration, and resolved DNS and Kerberos configuration on the attack host
- Enumerated the environment with RustScan, NetExec, and Kerbrute, and mapped findings into a reconnaissance mind map

**Technologies:** GOAD · Vagrant · Wazuh · Kali Linux · NetExec · Kerbrute · RustScan

**Writeup series:** [Homelab →](/topics/homelab/)

---

## Exploit Development

<span class="overline">Offensive security · Windows exploitation</span>

Proof-of-concept exploits and supporting tools for Windows memory-corruption bugs, built while preparing for advanced exploit development.

- Wrote stack-based buffer overflow and SEH overwrite exploits for SyncBreeze, Disk Pulse, and KNet
- Built Python helpers for generating staged reverse-shell shellcode

**Technologies:** Python · WinDbg · msf-pattern · msfvenom · x86 assembly

**Repository:** [github.com/Zero-For683/Exploit-Development](https://github.com/Zero-For683/Exploit-Development) · **Writeups:** [SyncBreeze buffer overflow →]({% post_url 2026-02-05-Developing-Syncbreeze-Exploit-P1 %}) · [SEH overflows →]({% post_url 2026-02-25-Exploiting-SEH-Overflows %})

---

## Web Security Tooling

<span class="overline">Offensive security · Python</span>

Python tools for web application testing, built as a regular practice routine: XSS and SSRF testers, and recon automation that wraps existing scanners.

**Technologies:** Python · Requests · web application security

**Repository:** [github.com/Zero-For683/autopwn-yourself](https://github.com/Zero-For683/autopwn-yourself)
