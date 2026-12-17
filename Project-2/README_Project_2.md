# Project 2: Practical Vulnerability Assessment and Network Reconnaissance Using Kali Linux

## Overview
A practical, non-exploitative assessment of a Windows 11 workstation using Kali Linux, Nmap, and Windows PowerShell.

## Environment
- Target: Windows 11 workstation (`192.168.84.38`)
- Testing system: Kali Linux VM (`192.168.84.191`)
- Network: Mobile hotspot, VirtualBox bridged adapter
- Subnet: `192.168.84.0/24`

## Objectives
- Discover active hosts on the authorised local subnet.
- Identify open TCP ports and service banners.
- Correlate a listening port with its Windows process and service.
- Document observations and recommend sensible security controls.

## Commands used
```bash
ping -c 4 192.168.84.38
sudo nmap -sn 192.168.84.0/24
sudo nmap -sV 192.168.84.38
sudo nmap -sV -sC -p 5357 192.168.84.38
sudo nmap -sV -p- 192.168.84.38 -oN windows_full_scan.txt
```

Windows PowerShell checks:
```powershell
Get-NetTCPConnection -LocalPort 7680 -State Listen
Get-Process -Id 18244
Get-CimInstance Win32_Service | Where-Object {$_.ProcessId -eq 18244} | Select-Object Name,DisplayName,State,ProcessId
Get-Service DoSvc | Format-List Name,DisplayName,Status,StartType
```

## Results
- Host discovery: 3 active hosts reported.
- Windows target: `192.168.84.38`
- Kali VM: `192.168.84.191`
- Additional host: `192.168.84.195` (identity not confirmed)
- `5357/tcp`: Open; Microsoft HTTPAPI 2.0; HTTP title reported as "Service Unavailable".
- `7680/tcp`: Open; Nmap service label was uncertain (`pando-pub?`). Windows-side process/service checks identified PID 18244 (`svchost.exe`) and mapped it to `DoSvc` / Delivery Optimization, Running, Automatic.
- 65,533 TCP ports were reported filtered.

## Assessment
No exploitable vulnerability was confirmed from the tests performed. An open port is not automatically a vulnerability. Review whether these services are needed and ensure Windows Defender Firewall restricts access to trusted devices and networks.

## Evidence to add
Place your screenshots and raw scan output in folders such as:
- `evidence/01-lab-setup/`
- `evidence/02-network-discovery/`
- `evidence/03-port-scanning/`
- `evidence/04-powershell-verification/`

Suggested screenshots:
1. Kali and Windows IP addresses
2. Successful ping
3. Nmap host discovery (3 hosts up)
4. Nmap results showing ports 5357 and 7680
5. PowerShell listener output for port 7680
6. Process/service mapping to DoSvc
7. `Get-Service DoSvc` output

## Limitations
This was a limited assessment of one workstation. The identity of `192.168.84.195` was not verified. No authenticated vulnerability scan, exploit validation, full firewall-rule audit, or packet-capture analysis was performed. Add the actual screenshots and raw Nmap output before presenting the repository as a complete evidence-backed submission.

## Responsible use
Only scan systems and networks you own or have explicit permission to assess.
