# OWASP IoT Top 10 i Industrial Control Systems

[← Dział](index.md) · [Spis wiki](../index.md)

## OWASP IoT — problemy i zabezpieczenia
| Problem | Zabezpieczenie |
|---|---|
| Słabe, zgadywalne, hardcoded hasła | Bezpieczne unikalne poświadczenia, vault |
| Niezabezpieczone usługi sieciowe | Szyfrowanie, uwierzytelnienie i integralność (TLS) |
| Niebezpieczne interfejsy ekosystemu | Uwierzytelnianie, autoryzacja, szyfrowanie, walidacja wejścia/wyjścia |
| Brak bezpiecznej aktualizacji | Patch management |
| Nieaktualne komponenty | Usuwanie EOL, wspierane wersje |
| Niewystarczająca prywatność | Ochrona danych, m.in. TLS/IPsec |
| Niebezpieczny transfer i storage | Szyfrowanie w ruchu i spoczynku |
| Brak device management | Centralne i zdalne zarządzanie |
| Niebezpieczne domyślne ustawienia | Zmiana haseł, hardening według polityki |
| Brak physical hardening | Kontrola fizyczna, IDS/IPS, firewalle |

Przeszkody: brak wiedzy, budżetu, priorytetów biznesowych i zdolności remediation. Kupuj urządzenia zaprojektowane z bezpieczeństwem, sprawdzaj wsparcie przed wdrożeniem, izoluj VLAN/ACL, ogranicz dostęp dostawców i stosuj NAC, IPS, vulnerability scanning, firewalle; usuwaj sprzęt i oprogramowanie EOL.

## ICS
Industrial Control Systems monitorują i sterują maszynami infrastruktury krytycznej, integrując hardware, software i sieć. Automatyzacja zmniejsza nakład pracy, pozwala zdalnie monitorować zasoby oraz planować predictive maintenance. Infrastruktura krytyczna obejmuje zasoby fizyczne i cyfrowe niezbędne społeczności, np. media/energię.

| Komponent | Definicja |
|---|---|
| SCADA | Supervisory Control and Data Acquisition — nadzoruje proces, steruje i zbiera dane z obiektu; jest komponentem ICS, nie synonimem całości |
| HMI | Human–Machine Interface — panel/operator dashboard |
| PLC | Programmable Logic Controller — programowalna jednostka sterująca zbierająca dane i wykonująca logikę procesu |
| RTU | Remote Terminal Unit — zdalna jednostka mikroprocesorowa łącząca sprzęt z systemem SCADA |

Protokoły: RS-485 (warstwa elektryczna/interfejs szeregowy), Modbus, DNP3, TASE.2/ICCP, CIP, PROFIBUS, BACnet. Wiele powstało bez założenia dostępu z Internetu, przez co wymaga segmentacji i ścisłej kontroli. MQTT (Message Queuing Telemetry Transport) służy do komunikacji IoT; TCP 8883 to zwykle MQTT over TLS.

## Ćwiczenia w tym dziale

- [CIT-08-LS1 — Searching Shodan](../labs/cit-08-ls1.md)
- [CIT-08-LS2 — Mirai Botnet Research](../labs/cit-08-ls2.md)
- [CIT-08-LS3 — Stuxnet Worm Research](../labs/cit-08-ls3.md)
- [CIT-08-LS4 — Analyzing Firmware](../labs/cit-08-ls4.md)
