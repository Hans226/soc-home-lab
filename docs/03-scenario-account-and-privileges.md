# Scenario 03: New account and privilege escalation

**Goal:** check detection of a new local account added to Administrators.
**ATT&CK:** T1136.001 (Create Account: Local Account), T1098 (Account Manipulation)
**Times:** analyzer output in UTC, Wazuh in dashboard time (UTC+1)

## Attack (lab only)
On win-srv01 (the password is typed interactively and is not stored here):
```powershell
net user labuser * /add
Add-LocalGroupMember -SID S-1-5-32-544 -Member labuser
```
The SID is used instead of the group name because the name is localized.

State after the attack:

![Attack result](images/03-attack-commands.png)

## Events produced
| Time (UTC) | Event ID | Meaning |
|---|---|---|
| 20:01:51 | 4720 | Account `labuser` created by `Administrator` |
| 20:01:52 | 4732 | `labuser` added to `Users` (S-1-5-32-545), done automatically by Windows |
| 20:01:57 | 4732 | `labuser` added to `Administrators` (S-1-5-32-544) |

## My tooling
windows-event-analyzer flags both changes:
```
  20:01:51  MEDIUM User account created: labuser by Administrator
  20:01:57  HIGH   Member S-1-5-21-659542250-4099308996-597724944-1001 added to Administrators by Administrator
```
Sigma rules: [user_account_created](https://github.com/p4ech/sigma-detections/blob/main/rules/windows/user_account_created.yml) and [user_added_to_admin_group](https://github.com/p4ech/sigma-detections/blob/main/rules/windows/user_added_to_admin_group.yml)

## Observations
- Creating a local account also logs a 4732 for the built-in `Users` group. A rule that alerts on every 4732 would be noisy. My analyzer and Sigma rule match the Administrators SID (S-1-5-32-544), so only the privilege change is flagged.
- The 4732 event carries the group SID in `TargetSid`, which is why the SID-based match works regardless of the Windows language.

## Cleanup
```powershell
net user labuser /delete
```