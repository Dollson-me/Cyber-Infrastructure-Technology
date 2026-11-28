# Protokoły, porty, formaty i usługi

[← Spis wiki](../index.md)

| Protokół/usługa | Port / transport | Przeznaczenie |
|---|---|---|
| DNS | UDP/TCP 53 | Rekordy A, AAAA, CNAME, MX, NS, SOA, TXT, PTR; AXFR po TCP |
| SMTP | TCP 25 | Przesyłanie poczty między MTA |
| SMTP submission | TCP 587 (STARTTLS), 465 (implicit TLS) | Uwierzytelnione wysyłanie poczty |
| POP3 / POP3S | TCP 110 / 995 | Pobieranie wiadomości, drugi port z TLS |
| IMAP / IMAPS | TCP 143 / 993 | Dostęp i synchronizacja skrzynki |
| HTTP / HTTPS | TCP 80 / 443 | WWW, HTTPS chroni transmisję TLS |
| SSH/SCP | TCP 22 | Zdalna administracja i transfer |
| FTP / TFTP | TCP 21 (kontrola) / UDP 69 (start) | Transfer plików; nieszyfrowane |
| Telnet | TCP 23 | Nieszyfrowana sesja terminalowa; klient może łączyć się z innym portem w labie |
| SMB | TCP 445 | Udziały i dostęp do danych |
| NTP | UDP 123 | Synchronizacja czasu |
| Syslog | UDP/TCP 514, TLS zwykle 6514 | Transport logów |
| SNMP | UDP 161/162 | Monitoring i traps |
| Splunk Web | TCP 8000, w Final Project 9080 | Interfejs GUI |
| Splunk API | TCP 8089 | Management REST API |
| Splunk receiver | TCP 9997 (typowo) | Dane forwardera |
| XSOAR | TCP 443 (lab) | HTTPS / integracje |
| Modbus TCP | TCP 502 | Przemysłowa komunikacja urządzeń |
| DNP3 | TCP/UDP 20000 | Telemetria i sterowanie przemysłowe |
| ICMP | brak portu TCP/UDP | Diagnostyka IP, np. ping |

Porty to wartości standardowe lub typowe; konfiguracja konkretnej usługi może być inna. TLS, MIME, Base64, SPF/DKIM/DMARC, regex, YARA, SPL, XML, JSON nie są osobnymi usługami nasłuchującymi na własnym porcie.
