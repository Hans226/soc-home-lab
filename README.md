# soc-home-lab

Home SOC lab on VirtualBox: a Wazuh SIEM collects Windows Security events from a Windows Server 2022 endpoint while I run small, controlled attacks and check what gets detected, both by Wazuh and by my own tools.

## Architecture

```mermaid
flowchart LR
  subgraph LAB["Host-only network 192.168.56.0/24"]
    H["Host (Windows)<br/>attacker + analyst"]
    S["win-srv01<br/>Windows Server 2022"]
    W["Wazuh server<br/>192.168.56.101"]
  end
  H -- "SMB logon attempts" --> S
  S -- "Wazuh agent (events)" --> W
  H -- "HTTPS: dashboard" --> W
```

## Environment

| Component | Details |
|---|---|
| Host | Windows, 16 GB RAM, 6 threads |
| Hypervisor | Oracle VirtualBox 7.2.22 |
| SIEM | Wazuh 4.14.11 (OVA, 8 GB RAM, 4 vCPU) |
| Endpoint | Windows Server 2022 Standard Evaluation with Wazuh agent |
| Network | Host-only 192.168.56.0/24, no route to my home LAN |

Setup details: [docs/01-setup.md](docs/01-setup.md)

## Scenarios

| # | Scenario | Windows events | ATT&CK | Wazuh | My tools |
|---|---|---|---|---|---|
| 02 | [Logon brute force](docs/02-scenario-brute-force.md) | 4625, 4624 | T1110 | detected: 60122 (level 5), correlation 60204 (level 10) | analyzer: found with a 180 s window, missed with the default 60 s |
| 03 | [New account + privilege escalation](docs/03-scenario-account-and-privileges.md) | 4720, 4732 | T1136.001, T1098 | --- | analyzer and Sigma rules flag both changes |
| 04 | [Security log clearing](docs/04-scenario-log-clearing.md) | 1102 | T1685.005 | detected: 63103 (level 5) | Sigma rule exists |

## Tooling used

- [windows-event-analyzer](https://github.com/p4ech/windows-event-analyzer): rebuilds an incident timeline from exported Windows events
- [sigma-detections](https://github.com/p4ech/sigma-detections): Sigma rules for the same behaviors, validated in CI

## Lessons learned

- Events forwarded to a SIEM survive even when the attacker clears the local log, which is why central logging matters.
- A detection window must match the real speed of the attack: failed SMB logons arrived about 22 s apart, so a 60 s window missed them and a 180 s window caught all 8.
- Matching the Administrators group by SID matters: creating a local account also logs a group change for the built-in Users group, which would be noise for a rule that alerts on every group change.
- Default severity is not enough: Wazuh rated the log clearing level 5 and the dashboard's "level 12+" counter stayed at 0.
- Time synchronization matters: Wazuh logged 12 "System time changed" alerts for the VM, and the same event differed by 34 s between the SIEM and the exported log.

## Limitations

- Single endpoint, evaluation Windows (90 days), no domain controller
- Attacks are simple and run from the host, not from a dedicated attacker VM
- The server is deliberately weakened (SMB reachable) and the Wazuh dashboard keeps its default admin password, which is acceptable only because the lab is isolated
- The analyzer export comes from a repeat of the attack, because the first export was taken after the log had been cleared

## Ideas for next steps

- Add a Kali VM as a dedicated attacker
- Write a Sigma correlation rule for brute force (many 4625 from one IP)
- Harden the server and re-run the CIS benchmark: Wazuh scored the fresh server 26% against the CIS Windows Server 2022 benchmark

## Safety

All attacks target only my own VMs in an isolated host-only network. No passwords are stored in this repository.