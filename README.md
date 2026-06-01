# wazuh-soc-lab
Built and documented a production-grade SOC using Wazuh SIEM/XDR — implemented FIM, VirusTotal threat intelligence pipeline, and automated firewall active response via iptables

# Wazuh SOC Lab — Open-Source SIEM, XDR & Automated Incident Response

![Wazuh](https://img.shields.io/badge/Wazuh-4.x-blue?style=flat-square) ![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20Windows-lightgrey?style=flat-square) ![License](https://img.shields.io/badge/License-MIT-green?style=flat-square) ![MITRE ATT&CK](https://img.shields.io/badge/MITRE%20ATT%26CK-T1110.001-red?style=flat-square)

> A production-grade, open-source Security Operations Center built on Wazuh SIEM/XDR — featuring File Integrity Monitoring, VirusTotal cloud threat intelligence, multi-VM attack simulation, and automated iptables firewall containment. Attacker isolated in under 9 seconds with zero human intervention.

---

## What this project demonstrates

| Capability | Implementation |
|---|---|
| SIEM / log aggregation | Wazuh Manager + OpenSearch indexer |
| File Integrity Monitoring | syscheck daemon — real-time + scheduled baseline |
| Cloud threat intelligence | VirusTotal API pipeline — Rule 87105 Level 12 |
| Automated active response | firewall-drop.sh — iptables INPUT + FORWARD chains |
| Cross-platform agent resilience | PowerShell dynamic IP reconciliation script |
| Infrastructure hardening | JVM heap tuning: 97% → 74.5% RAM utilization |
| Attack simulation | Hydra SSH + Apache brute-force from Kali attacker VM |

---

## Lab architecture

```
┌─────────────────────────────────────────────────────┐
│                 Bridged LAN (DHCP)                  │
│                                                     │
│  ┌──────────────────┐      ┌──────────────────────┐ │
│  │  VM #1 — Kali    │      │  VM #2 — Kali        │ │
│  │  Wazuh Manager   │◄─────│  Attacker            │ │
│  │  OpenSearch      │      │  Hydra / Gobuster    │ │
│  │  Dashboard       │      │  192.168.1.112       │ │
│  │  Target host     │      └──────────────────────┘ │
│  └────────┬─────────┘                               │
│           │ agent comms                             │
│  ┌────────▼─────────┐                               │
│  │  Windows 10      │                               │
│  │  Wazuh Agent     │                               │
│  │  FIM monitored   │                               │
│  └──────────────────┘                               │
└─────────────────────────────────────────────────────┘
```

---

## Key results

- **97% → 74.5% RAM** reduction via JVM heap bounding + 2.1 GB swap provisioning
- **Rule 87105 (Level 12 Critical)** — EICAR malware hash matched by VirusTotal pipeline
- **< 9 seconds** from first brute-force detection to attacker IP blocked at kernel firewall
- **Zero manual intervention** — fully automated detection → response chain
- **0 service crashes** in 24-hour post-tuning validation window
- **MITRE ATT&CK T1110.001** — Brute Force: Password Guessing (SSH + HTTP)

---

## Setup overview

1. Deploy Wazuh Manager on Kali Linux (single-node: manager + indexer + dashboard)
2. Tune JVM heap — edit `/etc/wazuh-indexer/jvm.options` (Xms2g / Xmx4g)
3. Provision swap — run `scripts/swap-setup.sh`
4. Install Wazuh Agent on Windows 10 — point to manager IP
5. Deploy `scripts/wazuh-ip-sync.ps1` via Windows Task Scheduler (every 10 min)
6. Apply configs from `configs/` directory to manager and agent
7. Add VirusTotal API key to `ossec.conf` integration block
8. Enable active response rules (31152 + 5712) with 600s timeout
9. Launch attack simulation from VM #2 — validate iptables block

Full step-by-step walkthrough in `docs/SOC_SIEM_Implementation_Report.docx`

---

## MITRE ATT&CK coverage

| Technique | ID | Detection method |
|---|---|---|
| Brute Force: Password Guessing (SSH) | T1110.001 | Rule 5712 → active response |
| Brute Force: Password Guessing (HTTP) | T1110.001 | Rule 31152 → active response |
| Indicator Removal / Masquerading | T1036 | FIM syscheck + VirusTotal Rule 87105 |

---

## Tools & versions

| Tool | Version | Role |
|---|---|---|
| Wazuh Manager | 4.x | SIEM / XDR core |
| OpenSearch | 2.x | Log indexing + search |
| Wazuh Dashboard | 4.x | Alert visualization |
| Kali Linux | Rolling | Manager host + Attacker VM |
| Windows 10 | 22H2 | Monitored endpoint |
| Hydra | Latest | Brute-force simulation |
| VirusTotal API | v3 | Cloud threat intelligence |
