# Wazuh Dashboard Evidence

[← Back to README](../README.md)

> **Note — Dashboard timestamp discrepancy explained**
>
> The original three Atomic Red Team tests (T1082, T1033, T1136.001) were conducted on 2026-05-19 and 2026-05-21 using only the Wazuh Manager and terminal-based alert monitoring. The Wazuh Indexer and Dashboard components were not installed at that time — alerts were captured directly in `/var/ossec/logs/alerts/alerts.log` and documented via terminal output screenshots.
>
> The dashboard was installed and configured on 2026-05-22 as an additional lab exercise to demonstrate full-stack SIEM capability. To generate fresh indexed alerts, the three Atomic Red Team tests were re-run on 2026-05-22 — which is why the dashboard timestamps show 14:49 and 15:01 UTC on May 22 rather than the original May 19-21 test dates.
>
> Both sets of evidence (terminal logs from the original tests + dashboard screenshots from the re-run) document the same attack techniques and the same detection outcomes. The detection results are consistent — Wazuh correctly identified all three techniques in both runs.

---

## Overall Threat Hunting Dashboard — re-run 2026-05-22

Full dashboard view showing **5,343 total alerts** across all test runs. The MITRE ATT&CK donut chart shows multiple technique categories detected including Create Account, Account Manipulation, and Valid Accounts. WIN-U1VOLQ4TTD6 is the primary alert source confirming the Windows endpoint was actively monitored.

![Wazuh Threat Hunting overall dashboard showing 5343 total alerts](../images/dashboard-overall.png)

---

## T1136.001 — Account Creation Dashboard (Rule 60109) — re-run 2026-05-22

Filtered dashboard view for Rule 60109 showing exactly **4 alerts** from the May 22 re-run of T1136.001. Alert level 8 is shown on the evolution chart. WIN-U1VOLQ4TTD6 is the only affected agent. MITRE ATT&CK shows Account Manipulation as the mapped technique.

![Wazuh dashboard filtered to rule 60109 showing 4 account creation alerts at level 8](../images/dashboard-60109.png)

---

## T1082 / T1033 — Process Creation Events (Rule 67027) — re-run 2026-05-22

Events table filtered to Rule 67027 showing **4,649 hits** of "A process was created" from WIN-U1VOLQ4TTD6. This covers all process creation events generated during T1082 and T1033 simulations. The spike visible at 15:00 on the chart corresponds to the Atomic Red Team test execution window.

![Wazuh events table for rule 67027 showing 4649 process creation hits](../images/dashboard-67027-events.png)

---

## T1136.001 — Account Creation Events (Rule 60109) — re-run 2026-05-22

Events table filtered to Rule 60109 showing exactly **4 "User account enabled or created" alerts at level 8** from WIN-U1VOLQ4TTD6. Two events at 15:01 and two at 14:49 correspond to the two T1136.001 test runs. Level 8 confirms Wazuh correctly escalated this as a high-priority persistence technique.

![Wazuh events table for rule 60109 showing 4 account creation alerts at level 8](../images/dashboard-60109-events.png)

---

## Detection Coverage Summary

| Technique | Name | Wazuh Detected | Rule | Level | Alert Time |
|-----------|------|----------------|------|-------|------------|
| T1082 | System info discovery | ✅ Yes | 67027 | 3 | 2026-05-19 07:26 |
| T1033 | User/owner discovery | ✅ Yes | 67027 | 3 | 2026-05-21 07:26 |
| T1136.001 | Create local account | ✅ Yes | 60109 | **8** | 2026-05-21 06:00 |

### Coverage Statistics

| Metric | Result |
|--------|--------|
| Detection rate | **3 / 3 tested (100%)** |
| True positives | 3 |
| False negatives | 0 |
| Alert noise | High — Splunk process noise (mitigated with filter-IN grep) |
| Highest severity | Level 8 (T1136.001 account creation) |
| Log source | Windows Security Event Log via Wazuh Agent |

---

[← Back to README](../README.md)
