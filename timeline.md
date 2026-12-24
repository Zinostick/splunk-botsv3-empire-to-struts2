

# Incident Timeline (BOTSv3 — 2018-08-20)

All timestamps reflect the Splunk botsv3 dataset events captured during the investigation.

| Time (UTC/Dataset) | Host | Actor / Process | Event / Activity | Stage |
| :--- | :--- | :--- | :--- | :--- |
| 10:59:48 | BSTOLL-L | browser_broker.exe (BudStoll) | Initial browser-brokered execution observed; repeated later at 12:28:40. | Initial Access / Execution |
| 11:00:54 | ABUNGST-L | browser_broker.exe (AlBungstein) | Follow-on powershell.exe spawns observed through 12:57:15. | Execution |
| 11:01:41 | FYOODOR-L | browser_broker.exe (FyodorMalteskesko) | Launches powershell.exe with encoded stager (SQB...). | Execution |
| 11:07:04 | FYOODOR-L | powershell.exe -> whoami.exe | Enumerates user groups (whoami.exe /groups). | Discovery |
| 11:07:05–11:07:06 | FYOODOR-L | fodhelper.exe -> powershell.exe | UAC bypass; reads encoded payload from HKCU\Software\Microsoft\Windows\Update (Update). | Privilege Escalation / Defense Evasion |
| 11:08:17 | FYOODOR-L | powershell.exe -> net.exe | Creates local backdoor account svsync (Password123!). | Persistence |
| 11:08:35 | FYOODOR-L | powershell.exe -> net.exe | Adds svsync to local Administrators group. | Privilege Escalation / Persistence |
| 11:08:44 | FYOODOR-L | powershell.exe -> schtasks.exe | Creates daily SYSTEM scheduled task Updater (16:45). | Persistence |
| 11:15:27 | FYOODOR-L | WmiPrvSE.exe -> powershell.exe | Executes encoded PowerShell via WMI. | Execution |
| 11:16:39–11:17:36 | FYOODOR-L | powershell.exe / schtasks.exe | Runs whoami.exe and deletes Updater scheduled task. | Defense Evasion / Cleanup |
| 11:41:46–11:43:38 | FYOODOR-L | NETSTAT.EXE, indor.exe | Checks network sockets; scans 192.168.9.1-192.168.9.50. | Discovery |
| 11:46:25 | FYOODOR-L | netsh.exe | Disables Windows Defender Firewall across all profiles. | Defense Evasion |
| 12:05:40–12:08:36 | FYOODOR-L | lsof-master\iexplorer.exe | Sends Apache Struts2 command-injection probes (id, groups, cat /etc/passwd, uname -a, lsb_release, encoded payload) to 192.168.9.30:8080/frothlyinventory/showcase.action. | Lateral Movement / Exploitation |
| 12:26:14 | hoth (192.168.9.30) | stream:http | HTTP 200 retrieval of /ubuntu/pool/universe/n/netcat/netcat-traditional_1.10-41_amd64.deb observed alongside /suitecrm/blargh.tgz activity. | Command and Control / Tooling |
