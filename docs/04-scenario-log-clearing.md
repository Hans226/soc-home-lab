# Scenario 04: Security log clearing

**Goal:** check whether clearing the Security log is detected, and whether earlier evidence survives.
**ATT&CK:** T1685.005 (ATT&CK v19)
**Times:** Wazuh dashboard time (UTC+1)

## Attack (lab only)
On win-srv01, after the events were already forwarded to Wazuh:
```powershell
wevtutil cl Security
```

## What was logged
- Windows: Event ID 1102 (Microsoft-Windows-Eventlog), cleared by `Administrator`.
- Wazuh: rule 63103, level 5, "The audit log was cleared", at 15:41:37.

![Wazuh alert](images/04-wazuh-log-cleared.png)

## Key takeaway
An export from Wazuh made after the clearing (15:49) still contains the alerts from before it: the logon failures (15:32-15:38), the correlation alert (15:39) and the successful logon (15:40). Events that had already been forwarded survive in the SIEM even though the local log was wiped.

![Old events kept](images/04-wazuh-old-events-kept.png)

## My tooling
Sigma rule: [security_log_cleared](https://github.com/p4ech/sigma-detections/blob/main/rules/windows/security_log_cleared.yml)

## Observations
- Wazuh rated the clearing level 5 only, while my Sigma rule uses `high`. Default views that focus on level 12+ would not show it.
- The Wazuh alert (15:41:37) and the event time in the exported XML (15:42:11 local) differ by 34 s. Wazuh also logged 12 "System time changed" alerts for this VM, so clock drift is the likely cause. Correlating events needs synchronized time.
- If an attacker stopped the agent before clearing the log, the SIEM would receive nothing; this lab does not cover that case.