# SOC Home Lab — SIEM Detection Lab 01

## Overview
Built a fully functional SOC home lab on Apple Silicon (ARM) using UTM 
virtualization. Deployed Wazuh SIEM on Ubuntu Server 22.04 ARM64, with a 
Windows 11 ARM endpoint running the Wazuh agent.

Used Atomic Red Team to simulate real-world adversary techniques mapped to 
MITRE ATT&CK and validated detection coverage.

**Detection rate: 3/3 techniques detected (100%)**

## Tech Stack
- Wazuh Manager 4.14.5 (SIEM)
- Ubuntu Server 22.04.5 LTS ARM64
- Windows 11 ARM (monitored endpoint)
- Atomic Red Team (adversary emulation)
- MITRE ATT&CK v14

## Techniques Tested
| Technique | Name | Detected | Rule | Level |
|-----------|------|----------|------|-------|
| T1082 | System Information Discovery | Yes | 67027 | 3 |
| T1033 | System Owner/User Discovery | Yes | 67027 | 3 |
| T1136.001 | Create Local Account | Yes | 60109 | 8 |

## Lab Architecture
- Host: Apple Mac M1 (ARM64)
- Hypervisor: UTM (QEMU-based)
- SIEM VM: Ubuntu 22.04 — 6GB RAM, 80GB storage
- Endpoint VM: Windows 11 ARM — 8GB RAM, 80GB storage
- Network: UTM Shared Network (NAT) — 192.168.x.0/24

## Quick summary
- **3/3 techniques detected (100%)**
- Full Wazuh stack deployed (Manager + Indexer + Dashboard)
- 3 incident reports documented with MITRE ATT&CK mapping

## What's in the report
| Section | Content |
|---------|---------|
| Lab Architecture | VM setup, tools, network config |
| Setup Steps | Wazuh + Atomic Red Team installation |
| Test 1 — T1082 | System Information Discovery |
| Test 2 — T1033 | User/Owner Discovery |
| Test 3 — T1136.001 | Create Local Account (Persistence) |
| Incident Reports | INC-2026-001, 002, 003 |
| Wazuh Dashboard | Full stack evidence screenshots |
| Detection Coverage | 3/3 matrix + lessons learned |

## Incidents Documented
- INC-2026-001 — Suspicious Process Activity (T1082)
- INC-2026-002 — Suspicious User Discovery Activity (T1033)
- INC-2026-003 — Suspicious Local Account Creation (T1136.001)

## Report
Full lab report with SOC investigation, incident reports, and Wazuh 
dashboard evidence: [SIEM_lab01_final.pdf](./SIEM_lab01_final.pdf)
