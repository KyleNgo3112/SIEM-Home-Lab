# SOC Home Lab — SIEM Detection Lab 01

> **Author:** Kyle Ngo | **Date:** May 2026 | **Difficulty:** Intermediate

## Overview

Built a fully functional Security Operations Center (SOC) home lab on Apple Silicon (ARM) using UTM virtualization. Deployed Wazuh SIEM on Ubuntu Server 22.04 ARM64 as the detection engine, with a Windows 11 ARM endpoint running the Wazuh agent for log forwarding. Used Atomic Red Team to simulate real-world adversary techniques mapped to the MITRE ATT&CK framework.

**Key Achievement:** Successfully detected simulated attacks from a Windows endpoint in real time using an open-source SIEM stack, entirely on consumer hardware.

---

## Detection Results

| Technique | Name | Detected | Rule | Alert Level |
|-----------|------|----------|------|-------------|
| T1082 | System Information Discovery | ✅ Yes | 67027 | 3 |
| T1033 | System Owner/User Discovery | ✅ Yes | 67027 | 3 |
| T1136.001 | Create Local Account | ✅ Yes | 60109 | **8** |

**Detection rate: 3/3 (100%) — all classified as True Positives**

---

## Lab Architecture

```
Host Machine
└── Apple Mac M1 (Apple Silicon — ARM64)
    └── UTM Hypervisor (QEMU-based ARM virtualization)
        ├── VM 1: SIEM Server (Ubuntu 22.04.5 LTS ARM64)
        │   IP: 192.168.64.4
        │   RAM: 6GB | Storage: 80GB
        │   Tools: Wazuh Manager v4.14.5, Wazuh Indexer, Wazuh Dashboard
        │
        └── VM 2: Windows Endpoint (Windows 11 ARM)
            IP: 192.168.x.x
            RAM: 8GB | Storage: 80GB
            Tools: Wazuh Agent, Atomic Red Team, Splunk Enterprise
```

**Network:** UTM Shared Network (NAT) — VMs communicate via 192.168.x.0/24 subnet.

---

## Tech Stack

| Tool | Version | Role |
|------|---------|------|
| Wazuh Manager | 4.14.5 | SIEM — log collection, threat detection, alerting |
| Wazuh Agent | 4.7.3 | Endpoint agent — forwards Windows Event Logs |
| Wazuh Indexer | 2.19.5 | OpenSearch-based alert database |
| Wazuh Dashboard | 4.14.5 | Web UI for alert visualisation |
| Splunk Enterprise | 10.2.3 | Secondary log analysis |
| Atomic Red Team | Latest | Adversary emulation — MITRE ATT&CK framework |
| MITRE ATT&CK | v14 | Reference framework for adversary techniques |
| UTM / QEMU | Latest | ARM virtualization on Apple Silicon |
| Ubuntu Server | 22.04.5 LTS | Linux OS for SIEM server |
| Windows 11 | ARM | Monitored endpoint |

---

## Report Sections

| # | Section | Description |
|---|---------|-------------|
| 1 | [Lab Setup](./01-setup.md) | Architecture, installation commands, verification |
| 2 | [Test 1 — T1082](./02-tests/test1-T1082.md) | System Information Discovery |
| 3 | [Test 2 — T1033](./02-tests/test2-T1033.md) | System Owner/User Discovery |
| 4 | [Test 3 — T1136.001](./02-tests/test3-T1136.md) | Create Local Account (Persistence) |
| 5 | [INC-2026-001](./03-incidents/INC-2026-001.md) | Incident report — T1082 |
| 6 | [INC-2026-002](./03-incidents/INC-2026-002.md) | Incident report — T1033 |
| 7 | [INC-2026-003](./03-incidents/INC-2026-003.md) | Incident report — T1136.001 |
| 8 | [Wazuh Dashboard](./04-dashboard/dashboard-evidence.md) | Full stack dashboard evidence |
| 9 | [Lessons Learned](./05-lessons-learned.md) | What worked, gaps, Lab 02 plan |

---

## Incidents Documented

- **INC-2026-001** — Suspicious Process Activity (Medium) — T1082
- **INC-2026-002** — Suspicious User Discovery Activity (Medium) — T1033
- **INC-2026-003** — Suspicious Local Account Creation **(High)** — T1136.001

---

## Full Report

Download the complete lab report: [SIEM_lab01_final.pdf](./SIEM_lab01_final.pdf)

---

## Key Findings

- Wazuh out-of-the-box rules detected all 3 techniques with zero custom rule writing
- Alert noise from Splunk background processes required a **filter-IN grep strategy** — more effective than filtering out known noisy processes
- T1136.001 (account creation) escalated to **rule level 8** vs level 3 for discovery techniques — Wazuh correctly prioritised the persistence technique
- All three incidents showed the **PowerShell → CMD → recon tools** chain pattern — a key behavioural indicator of automated post-exploitation scripts
- Velocity analysis (5 tools in 3 seconds) was used as a primary detection signal — no human types that fast
