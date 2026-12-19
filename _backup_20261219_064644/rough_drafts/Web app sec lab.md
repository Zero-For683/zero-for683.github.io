---
title: GOAD - Lab Build & Environment Setup
categories:
  - homelab
tags:
  - homelab
---
For the lab we need 3 things:
- Setup docker
- burp community
- OWASP juice shop


Docker apps for the lab:
- semgrep scans code
- zap (DAST, OWASPs tool for vuln scanning)


Workflow will be the following:
- Scan using the docker tools
- Triage & prioritize  bugs based on severity in order of importance
- Remediate & retest - Fix the code responsible and retest



