# Cyber Infrastructure & Technology

![Blue Team](https://img.shields.io/badge/Blue_Team-2563EB?style=flat-square) ![Knowledge Base](https://img.shields.io/badge/Knowledge_Base-Markdown-64748b?style=flat-square)

Cyber Infrastructure & Technology — baza wiedzy Blue Team: ochrona endpointów, deception, DLP, mail security, SIEM/SOAR, IoT/ICS, bezpieczeństwo fizyczne oraz architektura sieci. Definicje, konfiguracje, procedury laboratoryjne i analiza wyników.

## Nawigacja

- [Learning Path](LEARNING-PATH.md)
  
## Knowledge Base 

1. [Endpoint Security](docs/01-endpoint-security/index.md)
2. [Honeypots & Deception](docs/02-honeypots/index.md)
3. [Data Loss Prevention](docs/03-data-loss-prevention/index.md)
4. [Mail Security](docs/04-mail-security/index.md)
5. [SIEM Introduction](docs/05-siem-introduction/index.md)
6. [Advanced SIEM](docs/06-advanced-siem/index.md)
7. [SIEM & SOAR](docs/07-siem-soar/index.md)
8. [IIoT & ICS](docs/08-iiot-ics/index.md)
9. [Physical Security](docs/09-physical-security/index.md)
10. [Secure Network Architecture](docs/10-secure-network-architecture/index.md)

## [Laboratoria](docs/labs/index.md)

- [CIT-01-LS1 — Bypassing an Antivirus Application — test EICAR](docs/labs/cit-01-ls1.md)
- [CIT-01-LS2 — ClamAV Portable Installation](docs/labs/cit-01-ls2.md)
- [CIT-01-LS3 — Creating YARA Rules](docs/labs/cit-01-ls3.md)
- [CIT-01-LS4 — Create a Whitelist Database — kontrola FP](docs/labs/cit-01-ls4.md)
- [CIT-02-LS1 — Honeypot Placement](docs/labs/cit-02-ls1.md)
- [CIT-02-LS2 — Set Up a Modern Honey Network (MHN)](docs/labs/cit-02-ls2.md)
- [CIT-02-LS3 — Valhala Honeypot](docs/labs/cit-02-ls3.md)
- [CIT-03-LS1 — Data Leak Use Case](docs/labs/cit-03-ls1.md)
- [CIT-03-LS2 — Regular Expression (Regex) Practice](docs/labs/cit-03-ls2.md)
- [CIT-03-LS3 — OpenDLP Installation](docs/labs/cit-03-ls3.md)
- [CIT-03-LS4 — Bypassing DLP — test widoczności kodowania](docs/labs/cit-03-ls4.md)
- [CIT-04-LS1 — nslookup](docs/labs/cit-04-ls1.md)
- [CIT-04-LS2 — Practice POP3 Commands](docs/labs/cit-04-ls2.md)
- [CIT-04-LS3 — Email Spoofing & Email Headers](docs/labs/cit-04-ls3.md)
- [CIT-05-LS1 — Environment Setup — pfSense](docs/labs/cit-05-ls1.md)
- [CIT-05-LS2 — Snort Installation & Configuration](docs/labs/cit-05-ls2.md)
- [CIT-05-LS3 — Splunk Deployment](docs/labs/cit-05-ls3.md)
- [CIT-05-LS4 — Search Events — Snort → Splunk](docs/labs/cit-05-ls4.md)
- [CIT-06-LS1 — Log Query](docs/labs/cit-06-ls1.md)
- [CIT-06-LS2 — Log Parsing](docs/labs/cit-06-ls2.md)
- [CIT-06-LS3 — Search Operators](docs/labs/cit-06-ls3.md)
- [CIT-06-LS4 — Advanced Queries](docs/labs/cit-06-ls4.md)
- [CIT-07-LS2 — Dashboards](docs/labs/cit-07-ls2.md)
- [CIT-07-LS3 — Integrating Demisto in Splunk](docs/labs/cit-07-ls3.md)
- [CIT-08-LS1 — Searching Shodan](docs/labs/cit-08-ls1.md)
- [CIT-08-LS2 — Mirai Botnet Research](docs/labs/cit-08-ls2.md)
- [CIT-08-LS3 — Stuxnet Worm Research](docs/labs/cit-08-ls3.md)
- [CIT-08-LS4 — Analyzing Firmware](docs/labs/cit-08-ls4.md)
- [CIT-09-LS1 — Securing a Home](docs/labs/cit-09-ls1.md)
- [CIT-09-LS2 — Securing an Office Building](docs/labs/cit-09-ls2.md)
- [CIT-09-LS3 — Securing a Military Facility](docs/labs/cit-09-ls3.md)
- [CIT-10-LS1 — Get Familiar with diagrams.net](docs/labs/cit-10-ls1.md)
- [CIT-10-LS2 — Drawing a Secure Topology](docs/labs/cit-10-ls2.md)
- [CIT-10-LS3 — High-Level Analysis](docs/labs/cit-10-ls3.md)

### Ćwiczenia uzupełniające

- [CIT-07-L1 — Creating Alerts (uzupełnienie)](docs/labs/cit-07-l1-alerts.md)
- [CIT-07-L4 — Creating a Playbook (uzupełnienie)](docs/labs/cit-07-l4-playbook.md)
CIT-04-L4 (Email Headers) jest częścią CIT-04-LS3.

## Final Project

[Final Project](docs/projects/cit-final-project.md)

## Reference

- [Command Reference](docs/reference/commands.md)
- [Glossary](docs/reference/glossary.md)
- [Protocols & Ports](docs/reference/protocols-ports.md)
- [Tools & Software](docs/reference/tools.md)
- [Resources](docs/reference/resources.md)

## Programy, narzędzia i platformy

| Obszar | Programy, platformy i narzędzia |
|---|---|
| Endpoint Security | Windows 7/10, Windows Defender, Group Policy Editor (gpedit.msc), PowerShell, CMD, Task Scheduler (schtasks), Chrome, WinRAR, Notepad++, HxD, ClamAV (clamscan, clamd, clamdscan, freshclam, sigtool, clamconf), YARA, EICAR, VirusTotal, Symantec Endpoint Protection, Check Point Endpoint Security, Kaspersky Endpoint Security, McAfee Endpoint Protection, ESET |
| Deception | Modern Honey Network (MHN), Dionaea, HoneyDrive, Valhala Honeypot, Kippo, Attivo Network, TrapX, Acalvio, curl, wget, Nmap |
| DLP | OpenDLP, WinSCP, Notepad, Regex101, PowerGREP, grep, Base64 Encode/Decode, Internet Explorer, Ubuntu |
| Mail / DNS | nslookup, Telnet Client, netcat, Gmail, Outlook, Mozilla Thunderbird, Sendmail, Microsoft Exchange, Dovecot, Postfix, MXToolbox, emkei.cz (historyczne narzędzie demonstracyjne) |
| SIEM / monitoring | pfSense, Snort, Emerging Threats, Splunk Enterprise, Splunk Universal Forwarder, IBM QRadar, ArcSight, AlienVault, Windows Event Viewer, macOS Console, Apache2, SPL, syslog, NTP, Firefox, TDX Arena |
| SOAR | Cortex XSOAR (Demisto), Demisto Add-on for Splunk, Demisto App for Splunk, Docker, Elasticsearch, Jira, Microsoft Sentinel, KQL, Active Directory |
| IoT / ICS | Shodan, QEMU, qemu-system-arm, qemu-system-mips, qemu-system-ppc, qemu-user, qemu-user-static, qemu-utils, Binwalk, dd, hexdump, strings, OpenWrt, PLC, RTU, HMI, SCADA, DCS |
| Projekt i infrastruktura | Oracle VM VirtualBox, Guest Additions, diagrams.net / Draw.io, Ubuntu, Windows, Chrome, Firefox |
| Dodatkowe narzędzia i sprzęt | Flipper Zero, Flipper Zero IR blaster, PortaPow USB data blocker, kamery CCTV, RFID, kontrola biometryczna, zamki, wytrychy (temat ochrony fizycznej), Zoom, Hackcampus, CYWAR |

