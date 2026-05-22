# Lab Setup

[← Back to README](./README.md)

## Environment Setup

- Installed UTM on Apple Silicon Mac Mini
- Created Ubuntu 22.04 ARM64 VM (6GB RAM, 80GB storage)
- Created Windows 11 ARM VM (8GB RAM, 80GB storage)
- Configured Shared Network for inter-VM communication

---

## Wazuh Server Deployment (Linux)

All commands run from Mac Terminal via SSH:

```bash
ssh kaihong@192.168.64.4
```

### Command 1 — Add Wazuh GPG Security Key

> Adds Wazuh's official security key so Ubuntu trusts the Wazuh software repository

```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo gpg \
  --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg \
  --import && sudo chmod 644 /usr/share/keyrings/wazuh.gpg
```

### Command 2 — Add Wazuh Repository

> Tells Ubuntu where to download Wazuh from

```bash
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] \
  https://packages.wazuh.com/4.x/apt/ stable main" | \
  sudo tee /etc/apt/sources.list.d/wazuh.list
```

### Command 3 — Install Wazuh Manager

```bash
sudo apt-get update && sudo apt-get install wazuh-manager -y
```

### Command 4 — Start Wazuh Manager

```bash
sudo systemctl start wazuh-manager && sudo systemctl enable wazuh-manager
```

### Command 5 — Verify service status

```bash
sudo systemctl status wazuh-manager
```

---

## Wazuh Agent Deployment (Windows)

### Command 1 — Download Wazuh Agent MSI

```powershell
Invoke-WebRequest -Uri "https://packages.wazuh.com/4.x/windows/wazuh-agent-4.7.3-1.msi" -OutFile "wazuh-agent.msi"
```

### Command 2 — Install agent pointing to Wazuh Manager IP

```powershell
msiexec.exe /i wazuh-agent.msi /q WAZUH_MANAGER="192.168.64.4"
```

### Command 3 — Start WazuhSvc service

```powershell
NET START WazuhSvc
```

### Verification

```bash
sudo /var/ossec/bin/agent_control -l
# Output:
# ID: 001, Name: WIN-U1VOLQ4TTD6, IP: any, Active
```

---

## Atomic Red Team Installation (Windows VM)

### Command 1 — Disable Windows Defender (lab use only)

> ⚠️ This is a deliberate lab-only decision. In a production environment, disabling Defender would itself be a high-severity security finding (T1562.001 — Impair Defenses). This was done solely to allow Atomic Red Team simulations to execute without interference.

```powershell
Set-MpPreference -DisableRealtimeMonitoring $true
```

### Command 2 — Set execution policy

```powershell
Set-ExecutionPolicy Unrestricted -Scope CurrentUser -Force
```

### Command 3 — Install Invoke-AtomicRedTeam module

```powershell
IEX (IWR 'https://raw.githubusercontent.com/redcanaryco/invoke-atomicredteam/master/install-atomicredteam.ps1' -UseBasicParsing)
```

### Command 4 — Download all MITRE ATT&CK atomic tests

```powershell
Install-AtomicRedTeam -getAtomics -Force
```

---

## Windows Event IDs Reference

| Event ID | What it means | MITRE Technique |
|----------|--------------|-----------------|
| 4720 | User account created | T1136 |
| 4732 | User added to group | T1098 |
| 4688 | New process created | T1082, T1057 |
| 4698 | Scheduled task created | T1053 |
| 4657 | Registry value modified | T1112 |
| 4663 | File accessed | T1083 |
| 4624 | Successful login | T1078 |
| 4625 | Failed login | T1110 |
| **4104** | **PowerShell script block logged** | **T1059.001** |
| **4103** | **PowerShell module logging** | **T1059.001** |

> **Note:** Event IDs 4104 and 4103 were not enabled during the original tests. All three incidents were triggered via PowerShell — enabling these Event IDs in Lab 02 will provide richer detection context.

---

## Alert Noise Management

The default Wazuh alert stream contained significant noise from Splunk background processes. Two approaches were tested:

### Filter OUT approach (less effective)

```bash
sudo tail -f /var/ossec/logs/alerts/alerts.log | grep -v "Splunkd\|splunk-optimize\|splunk-admon\|splunk-MonitorNoHandle\|splunk-powershell\|splunk-winevtlog\|python3\|services.exe\|taskhostw"
```

### Filter IN approach (recommended)

> More effective — shows only fields that matter, ignores noise by design

```bash
sudo tail -f /var/ossec/logs/alerts/alerts.log | grep -E "^\*\* Alert|Rule:|subjectUserName|newProcessName|parentProcessName" | grep -v "Splunkd\|splunkd"
```

When an attack runs, this immediately surfaces the key fields:

```
** Alert 1779122410 Rule: 67027 (level 3) -> 'A process was created.'
win.eventdata.subjectUserName: Kai Hong      <- stands out!
win.eventdata.newProcessName: systeminfo.exe <- suspicious!
win.eventdata.parentProcessName: cmd.exe     <- suspicious chain!
```

---

[Next: Test 1 — T1082 →](./02-tests/test1-T1082.md)
