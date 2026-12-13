# Scenario 02: Windows logon brute force

**Goal:** check whether Wazuh and my own tools detect repeated failed logons followed by a successful one.
**ATT&CK:** T1110 (Brute Force)
**Times:** Wazuh dashboard time (UTC+1)

## Attack (lab only)
From the host to win-srv01 (192.168.56.102), SMB logons with wrong passwords:
```powershell
net use * /delete /y
1..8 | ForEach-Object { net use \\192.168.56.102\IPC$ /user:administrator "BadPass$_" 2>$null; Start-Sleep -Seconds 1 }
```
Then one successful logon, with the password typed interactively (not stored here):
```powershell
net use \\192.168.56.102\IPC$ /user:administrator *
```
Although the loop sleeps 1 s, the failure alerts arrived about 22 s apart, so the 8 attempts took about 2.5 minutes (15:36-15:39).

## What Wazuh showed
| rule.id | rule.level | rule.description | Alerts |
|---|---|---|---|
| 60122 | 5 | Logon Failure - Unknown user or bad password | 7 from the loop |
| 60204 | 10 | Multiple Windows Logon Failures | 1 (15:39:02, at the 8th attempt) |
| 92657 | 6 | Successful Remote Logon Detected, NTLM | 1 (15:40:42) |
| 67028 | 3 | Special privileges assigned to new logon | 1 (15:40:42) |

![Wazuh alerts](images/02-wazuh-alerts.png)

## My tooling
Events exported from win-srv01 after repeating the attack (the first export was taken after the log had been cleared in scenario 04). Times from the analyzer are UTC.

`python analyzer.py my_events.xml` (default 60 s window) reports no brute force, only the account changes from scenario 03. With a wider window:

`python analyzer.py my_events.xml -w 180`
```
=== Windows Security log analysis ===
Events parsed: 16 (4625: 8, 4624: 5, 4732: 2, 4720: 1)

Findings (4):
  20:01:51  MEDIUM User account created: labuser by Administrator
  20:01:57  HIGH   Member S-1-5-21-659542250-4099308996-597724944-1001 added to Administrators by Administrator
  20:03:32  MEDIUM Brute force: 8 failed logons from 192.168.56.1 within 180s (users tried: administrator)
  20:06:49  HIGH   Successful logon (type 3) for 'Administrator' from 192.168.56.1 after failed attempts - possible compromise
```
Sigma: no brute-force rule in sigma-detections yet (a correlation rule is planned).

## Observations
- Single failures alert at level 5; the correlation rule fires at level 10. The dashboard counter for level 12+ stayed at 0, so a high-severity-only view would hide the attack.
- Rule 60204 is a frequency rule (`rule.frequency: 8`) and Wazuh maps it to T1110 (Credential Access), which matches the ATT&CK mapping of this scenario.
- The alert for the successful logon says "possible pass-the-hash" and "Possible RDP connection", but the logon was an SMB logon with a typed password. The text looks like a generic label for NTLM network logons, so analysts should verify before escalating.
- The failed logons were about 22 s apart (20:03:32 to 20:06:07 UTC in the repeat run). My analyzer missed them with the default 60 s window and found all 8 with `-w 180`. A detection window has to match how fast the attack really is.
- Every failure had sub-status `0xC000006A`: the account name exists but the password was wrong (a non-existent account would show `0xC0000064`). Useful for an analyst, because it means the attacker guessed a valid username. The source was `data.win.eventdata.ipAddress` = 192.168.56.1, logon type 3, NTLM.
- The alert data includes the workstation name of the attacking machine; it is not published here.

## How a SOC analyst would respond
1. Check the source IP: is it internal and expected?
2. Check whether a successful logon followed the failures, and for which account.
3. If the account is privileged or the source unknown: disable the account, reset credentials, review activity after the logon.