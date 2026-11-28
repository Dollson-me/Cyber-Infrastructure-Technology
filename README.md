# Cyber Infrastructure & Technology

![Blue Team](https://img.shields.io/badge/Blue_Team-2563EB?style=flat-square) ![Knowledge Base](https://img.shields.io/badge/Knowledge_Base-Markdown-64748b?style=flat-square)

Cyber Infrastructure & Technology — baza wiedzy Blue Team: ochrona endpointów, deception, DLP, mail security, SIEM/SOAR, IoT/ICS, bezpieczeństwo fizyczne oraz architektura sieci. Definicje, konfiguracje, procedury laboratoryjne i analiza wyników.

## Nawigacja

- [Learning Path](LEARNING-PATH.md)
- [Pełny indeks wiki](docs/index.md)
- [Laboratoria](docs/labs/index.md)
- [Final Project](docs/projects/cit-final-project.md)

## Działy

- [Endpoint Security](docs/01-endpoint-security/index.md)
- [Honeypots & Deception](docs/02-honeypots/index.md)
- [Data Loss Prevention](docs/03-data-loss-prevention/index.md)
- [Mail Security](docs/04-mail-security/index.md)
- [SIEM Introduction](docs/05-siem-introduction/index.md)
- [Advanced SIEM](docs/06-advanced-siem/index.md)
- [SIEM & SOAR](docs/07-siem-soar/index.md)
- [IIoT & ICS](docs/08-iiot-ics/index.md)
- [Physical Security](docs/09-physical-security/index.md)
- [Secure Network Architecture](docs/10-secure-network-architecture/index.md)

## Laboratoria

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

## Reference

- [Command Reference](docs/reference/commands.md)
- [Protokoły i porty](docs/reference/protocols-ports.md)
- [Narzędzia](docs/reference/tools.md)
- [Słownik](docs/reference/glossary.md)
- [Linki](docs/reference/resources.md)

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

## Linki i materiały dodatkowe

Odnośniki historyczne mogą być nieaktywne; nie były testowane online. Trzy odnośniki do prywatnych paczek Sync.com nie są publikowane w wiki; pliki ćwiczeniowe należy pozyskać z własnego, uprawnionego dostępu. Adresy IOC projektu są zapisane bez aktywnych linków. Usunięto parametry śledzące z linku Amazon. Wskazane narzędzia do demonstracji spoofingu i sprzęt fizyczny omawiamy w kontekście legalnych testów.

- <https://www.politykabezpieczenstwa.pl/pl/a/co-to-jest-system-edr>
- <https://github.com/paralax/awesome-honeypots>
- <https://pauljerimy.com/security-certification-roadmap/>
- <https://www.amazon.pl/PortaPow-Bloker-danych-generacji-sztuki/dp/B00T0DW3F8>
- <https://shop.flipperzero.one/>
- <https://www.tindie.com/products/tehrabbitt/flipper-zero-ir-blaster/>
- <https://sapsan-sklep.pl/collections/flipper-zero>
- <https://sekurak.pl/wyciek-wrazliwych-danych-medycznych-oraz-osobowych-z-alab-laboratoria-mozna-sprawdzic-czy-twoje-dane-wyciekly/>
- <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/schtasks>
- <https://eyal-segal.medium.com/the-powershell-windows-scheduled-task-cheat-sheet-f67cde58b799>
- <https://mxtoolbox.com/SuperTool.aspx>
- <https://www.snort.org/users/sign_up>
- <https://temp-mail.org/en>
- <https://learn.microsoft.com/en-us/azure/sentinel/>
- <https://learn.microsoft.com/en-us/azure/sentinel/tutorial-respond-threats-playbook?tabs=LAC%2Cincidents>
- <https://techcommunity.microsoft.com/t5/microsoft-sentinel-blog/bg-p/MicrosoftSentinelBlog>
- <https://rodtrent.substack.com/p/must-learn-kql-part-1-tools-and-resources>
- <https://www.youtube.com/watch?v=k-oVuQpjG3s>
- <https://www.filmweb.pl/film/Inside-2023-10024515>
- <https://www.ckcsolution.pl/czy-dozwolone-jest-montowanie-atrap-kamer/>
- <https://www.youtube.com/watch?v=uqgyDsDvq_Y&t=128s>
- <https://www.youtube.com/watch?v=6DiKUpAXBJ0>
- <https://www.amazon.pl/Wytrych%C3%B3w-Wytrychy-Przezroczyste-Pocz%C4%85tkuj%C4%85cych-Profesjonalist%C3%B3w/dp/B07S3SXW2V>
- <https://www.drawio.com/>
- <https://nuclearducks.com/> — domena przykładowa do zapytań DNS
- <https://zonetransfer.me/> — domena szkoleniowa do AXFR
- <https://en.wikipedia.org/wiki/Bell%E2%80%93LaPadula_model>
- <https://kc.mcafee.com/corporate/index?page=content&id=KB72755>
- <https://regex101.com/>
- <https://emkei.cz/>
- <https://tools.ietf.org/pdf/rfc7208.pdf>
- <https://mxtoolbox.com/EmailHeaders.aspx>
- <https://www.eicar.org/?page_id=3950>
- <https://www.virustotal.com/gui/home/upload>
- <https://www.virustotal.com/gui/home>
- <https://www.virustotal.com/gui/>
- <https://www.clamav.net/downloads#otherversions>
- <https://notepad-plus-plus.org/downloads>
- <https://www.clamav.net/documents/upgrading-clamav>
- <https://www.thebalance.com/the-10-biggest-data-breaches-that-affected-u-s-consumers-4570940>
- <http://opendlp.googlecode.com>
- <https://help.ubuntu.com>
- <https://landscape.canonical.com>
- <https://www.base64encode.org/>
- <https://www.base64decode.org/>
- <https://www.google.com/gmail/about/>
- <https://www.snort.org/#get-started>
- <http://docs.splunk.com>
- <https://httpd.apache.org/docs/2.4/>
- <https://start.paloaltonetworks.com/sign-up-for-community-edition.html>
- <https://www.paloaltonetworks.com/legal/eula>
- <https://shodan.io>
- <https://en.wikipedia.org/wiki/Mirai_(malware)#Malware>
- <https://en.wikipedia.org/wiki/Stuxnet>
- <https://spectrum.ieee.org/telecom/security/the-real-story-of-stuxnet>
- <https://diagrams.net>
- <https://www.diagrams.net/>
- <http://diagrams.net>

## Uruchomienie dokumentacji lokalnie (opcjonalne)

Wiki działa bezpośrednio na GitHubie. Dodatkowo można uruchomić MkDocs w katalogu repozytorium:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install mkdocs
mkdocs serve
```

Nie publikuj rzeczywistych danych logowania, licencji, API keys, prywatnych paczek ani danych z własnego SOC. Dane dostępowe opisane w labach są przykładowe.
