# Cyber Infrastructure & Technology

Cyber Infrastructure & Technology — baza wiedzy Blue Team: ochrona endpointów, deception, DLP, mail security, SIEM/SOAR, IoT/ICS, bezpieczeństwo fizyczne oraz architektura sieci. Definicje, konfiguracje, procedury laboratoryjne i analiza wyników.

## Start

- [Learning Path](learning-path.md)
- [Laboratoria](labs/index.md)
- [Final Project](projects/cit-final-project.md)

## Działy

- [Endpoint Security](01-endpoint-security/index.md)
- [Honeypots & Deception](02-honeypots/index.md)
- [Data Loss Prevention](03-data-loss-prevention/index.md)
- [Mail Security](04-mail-security/index.md)
- [SIEM Introduction](05-siem-introduction/index.md)
- [Advanced SIEM](06-advanced-siem/index.md)
- [SIEM & SOAR](07-siem-soar/index.md)
- [IIoT & ICS](08-iiot-ics/index.md)
- [Physical Security](09-physical-security/index.md)
- [Secure Network Architecture](10-secure-network-architecture/index.md)

## Reference

- [Command Reference](reference/commands.md)
- [Protokoły i porty](reference/protocols-ports.md)
- [Narzędzia](reference/tools.md)
- [Słownik](reference/glossary.md)
- [Linki](reference/resources.md)

## Programy i linki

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
