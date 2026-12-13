# 01 - Lab setup

## Goal
Collect Windows Security events from one endpoint in a Wazuh SIEM, run small controlled attacks against it, and compare what Wazuh and my own tools detect.

## Hardware and software
| Component | Details |
|---|---|
| Host | Windows, 16 GB RAM, 6 threads |
| Hypervisor | Oracle VirtualBox 7.2.22 |
| SIEM | Wazuh 4.14.11 (OVA), 8 GB RAM, 4 vCPU |
| Endpoint | Windows Server 2022 Standard Evaluation (build 10.0.20348.587), Wazuh agent 4.14.11|

![VM list](images/01-vm-list.png)

## Network
Host-only network 192.168.56.0/24. The host adapter is 192.168.56.1, and the VirtualBox DHCP server hands out 192.168.56.101-254.

| Machine | Address |
|---|---|
| Host | 192.168.56.1 |
| Wazuh server | 192.168.56.101 |
| win-srv01 | 192.168.56.102 |

The Wazuh OVA shipped with a bridged adapter. I switched it to host-only so a SIEM with default credentials is not exposed to my home network.

![Host-only adapter](images/01-host-only-adapter.png)
![DHCP server](images/01-host-only-dhcp.png)

## Wazuh server
Imported the OVA and opened the dashboard at `https://192.168.56.101` (self-signed certificate).

![Wazuh dashboard](images/01-wazuh-dashboard.png)

## Windows Server endpoint
Installed Windows Server 2022 Standard Evaluation as the monitored endpoint. A VirtualBox shared folder (`D:\lab-share` on the host) is used to move exported event files to the host.

## Audit policy
Windows does not log every event I want by default, so I enabled auditing for logons, account management and group management:
```powershell
auditpol /set /subcategory:"Logon" /success:enable /failure:enable
auditpol /set /subcategory:"User Account Management" /success:enable /failure:enable
auditpol /set /subcategory:"Security Group Management" /success:enable /failure:enable
```
All three subcategories report "Success and Failure":

![Audit policy](images/01-audit-policy.png)

## Wazuh agent
Deployed from the dashboard (Agents, Deploy new agent), named `win-srv01`. The agent connects to the server and reports as active:

![Agent active](images/01-agent-active.png)

## Security notes
- The lab runs only in a host-only network with no route to my home LAN.
- The dashboard `admin` account still uses the default password; the dashboard is reachable only from the host-only network.
- win-srv01 is deliberately weakened (file and printer sharing rule enabled for all network profiles) so the host can reach it over SMB.
- Windows Server is an evaluation copy (90 days).
- No passwords are stored in this repository.

## Problems I ran into
| Problem | Cause | Fix |
|---|---|---|
| Wazuh VM would have been exposed to my home network | OVA shipped with a bridged adapter | Switched to host-only before the first start |
| Host-only network was not selectable | The network did not exist yet | Created it in VirtualBox (Tools, Network) and enabled the DHCP server |
| Exported event file was empty | I exported after clearing the Security log, so the events were already gone | Regenerated the events and exported before clearing |
| Times did not match between systems | Server clock, UTC in the XML and the browser use different time zones | Documented times in UTC or dashboard time (UTC+1) per scenario |