# MITRE ATT&CK Mapping

| Tactic | Technique | Observed Evidence |
| :--- | :--- | :--- |
| Execution | T1059.001 — Command and Scripting Interpreter: PowerShell | Encoded PowerShell stagers and follow-on hidden -enc commands on BSTOLL-L, ABUNGST-L, and FYOODOR-L. |
| Defense Evasion | T1548.002 — Abuse Elevation Control Mechanism: Bypass User Account Control | fodhelper.exe auto-elevation on FYOODOR-L prior to privileged actions. |
| Defense Evasion | T1112 — Modify Registry | Payload staging under HKCU\Software\Microsoft\Windows\Update (Update). |
| Defense Evasion | T1036 — Masquerading | lsof-master\iexplorer.exe used to dispatch HTTP exploit requests. |
| Defense Evasion | T1562.004 — Impair Defenses: Disable or Modify System Firewall | netsh.exe advfirewall set allprofiles state off on FYOODOR-L. |
| Persistence | T1136.001 — Create Account: Local Account | net.exe user /add svsync Password123! on FYOODOR-L. |
| Persistence | T1053.005 — Scheduled Task/Job: Scheduled Task | schtasks.exe creating daily SYSTEM task Updater. |
| Privilege Escalation | T1078.003 — Valid Accounts: Local Accounts | Adding svsync to the local Administrators group. |
| Discovery | T1046 — Network Service Discovery | indor.exe scanning 192.168.9.1-192.168.9.50 and NETSTAT.EXE -an. |
| Lateral Movement / Exploitation | T1190 — Exploit Public-Facing Application (internal pivot) | Struts2 command-injection requests against 192.168.9.30:8080/frothlyinventory/showcase.action. |
| Command and Control | T1071.001 — Application Layer Protocol: Web Protocols | C2 communication with 45.77.53.176 (443/3333) and HTTP 200 staging of netcat-traditional .deb on hoth. |
