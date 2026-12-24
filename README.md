# BOTSv3 Incident Investigation: PowerShell Empire Staging to Struts2 Pivot

## Executive Summary
Investigated a multi-host intrusion in Splunk (index=botsv3) originating from encoded PowerShell execution (browser_broker.exe spawns) across BSTOLL-L, ABUNGST-L, and FYOODOR-L, tied to C2 infrastructure at 45.77.53.176 (443/3333). On FYOODOR-L, post-exploitation progressed to UAC bypass (fodhelper.exe), registry staging, local backdoor creation (svsync added to Administrators), scheduled task persistence (Updater), firewall disablement, internal scanning (indor.exe), and Apache Struts2 exploitation attempts against 192.168.9.30:8080 (hoth), with HTTP telemetry indicating netcat-traditional (.deb) and /suitecrm/blargh.tgz retrieval.

## Scope & Confirmed Hosts
- *Workstations:* BSTOLL-L, ABUNGST-L, FYOODOR-L, and JMORTOS-L (web/app touchpoints)
- *Internal Server:* hoth (192.168.9.30:8080, frothlyinventory / suitecrm)
- *Telemetry Note:* Unconfirmed/open items (such as full decoding of every follow-on Base64 blob and exact src/dst IP pairing on every .deb fetch) are separated from confirmed events.

## Key IOCs
| Type | Value | Context |
| :--- | :--- | :--- |
| IP / Port | 45.77.53.176 (443, 3333) | Stager C2 & HTTP stream:http telemetry |
| URI | /admin/get.php, /images/logos.png | Stager retrieval & disguised HTTP GET |
| Account | svsync | Local account created via net.exe & added to Administrators |
| Registry | HKCU\Software\Microsoft\Windows\Update (Update) | Staged/encoded payload storage |
| Scheduled Task | Updater | Daily SYSTEM execution (schtasks.exe) |
| Tooling / Paths | indor.exe, lsof-master\iexplorer.exe, netcat-traditional_*.deb | Subnet scan (192.168.9.1-50), Struts2 exploit wrapper, staging |

## Attack Timeline (2018-08-20)
1. *Initial Execution (~10:59–11:01):* browser_broker.exe -> powershell.exe across BSTOLL-L, ABUNGST-L, and FYOODOR-L.
2. *Privilege Escalation & Persistence (11:07–11:08):* whoami.exe /groups, fodhelper.exe UAC bypass, svsync creation + admin group add, Updater task.
3. *WMI & Recon (11:15–11:43):* WmiPrvSE.exe PowerShell execution, netstat -an, indor.exe scan of 192.168.9.1-50.
4. *Evasion & Pivot (11:46–12:26+):* netsh advfirewall disabled; iexplorer.exe targeted 192.168.9.30:8080/frothlyinventory/showcase.action; hoth HTTP logs showed netcat-traditional .deb and /suitecrm/blargh.tgz activity.

## Decoding the Initial Stager & Hunting Logic

Before running the Splunk pivots, the initial PowerShell stager observed on BSTOLL-L was decoded in *CyberChef* using:
1. *From Base64* (handling the SQB... encoded payload)
2. *Decode text (UTF-16LE)* (standard for Windows PowerShell -EncodedCommand / -enc)
3. *IOC extraction:* Pulled the C2 IP (45.77.53.176), ports (443 / 3333), staging URI (/admin/get.php), and RC4 decryption material.

Pivoting on 45.77.53.176 in Splunk immediately showed that BSTOLL-L was not isolated—telemetry spanned FYOODOR-L, ABUNGST-L, hoth, and splunkhwf.froth.ly. Correlating process trees then separated initial delivery (browser_broker.exe -> powershell.exe across three workstations) from full post-exploitation on FYOODOR-L (fodhelper.exe UAC bypass, svsync local admin persistence, Updater scheduled task, firewall disablement, indor.exe scanning, and Apache Struts2 exploitation against 192.168.9.30:8080).
## Investigation Evidence (Screenshots)

### 1. Initial Base64 Stager & Decoding
![BSTOLL-L user with Base64 payload](BSTOLL-L%20user%20with%20base%2064.jpeg)
![Decoding Base64 payload](Decoding%20Base64%20payload.jpeg)
![Decoding the encoded payload](Decoding%20the%20encoded.jpeg)
![Decoded Base64 payload query](Decoded%20base-64%20payload%20query.jpeg)

### 2. Multi-Host Pivot: FYOODOR-L & ABUNGST-L
![Query on FYOODOR-L and ABUNGST-L 1](Query%20on%20FYOODOR-L%20and%20ABUNGST-L%201.jpeg)
![Query on FYOODOR-L and ABUNGST-L 2](Query%20on%20FYOODOR-L%20and%20ABUNGST-L%202.jpeg)
![Query on FYOODOR-L and ABUNGST-L 3](Query%20on%20FYOODOR-L%20and%20ABUNGST-L%203.jpeg)
![Query on FYOODOR-L and ABUNGST-L 4](Query%20on%20FYOODOR-L%20and%20ABUNGST-L%204.jpeg)
![Query on FYOODOR-L and ABUNGST-L 5](Query%20on%20FYOODOR-L%20and%20ABUNGST-L%205.jpeg)

### 3. Confirming Exploitation
![Query confirming exploitation 1.1](Query%20confirming%20exploitation%201.1.jpeg)
![Query confirming exploitation 1.2](Query%20confirming%20exploitation%201.2.jpeg)

See spl-queries.spl for the full commented hunt sequence.

## Containment, Remediation & Lessons Learned
- *Immediate:* Isolate FYOODOR-L and hoth, disable/remove svsync, remove unauthorized scheduled tasks, block C2 egress (45.77.53.176, port 3333), re-enable firewall profiles.
- *Hardening:* Patch Apache Struts2, restrict HKCU & LOLBin execution via AppLocker/WDAC + AMSI/Script Block logging, alert on net localgroup administrators additions.
- *Analyst takeaway:* Separate stats groupings from HTTP-only fields so encrypted/syslog events aren't silently dropped, and distinguish attempted injection from verified post-exploit staging.
-
