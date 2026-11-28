# Splunk — architektura, logi i Windows Event ID

[← Dział](index.md) · [Spis wiki](../index.md)

## Splunk
Search Head to interfejs wyszukiwania i dostępu; indexer parsuje i indeksuje logi; agent/Universal Forwarder zbiera i przesyła dane z hosta. Splunk Enterprise obsługuje apps (pełniejsze rozszerzenia często z GUI) oraz add-ons (integracje i rozszerzenia funkcjonalności, nie zawsze z GUI). Linux: pakiet `.deb` lub `.rpm`; Windows: MSI; Forwarder instalowany osobno na hostach Linux/Windows/macOS.

```bash
sudo dpkg -i /path/to/splunk
sudo /opt/splunk/bin/splunk start
sudo nano /opt/splunk/etc/system/default/indexes.conf
```

W labie retencja 72 h = `259200` sekund (`frozenTimePeriodInSecs`). W produkcji nie modyfikuj plików `default`; stosuj konfigurację `local` i ustal retencję zgodnie z polityką. Porty: Splunk Web TCP 8000, management API TCP 8089, receiving TCP 9997; syslog standardowo UDP/TCP 514. Porty w konkretnej instalacji mogą być inne.

## Typy logów
Zdarzenie zawiera datę/czas, hostname, PID, akcję accept/reject, użytkownika, źródłowy IP/port, protokół i inne pola. Źródła: firewall (ACL), WAF, IPS, serwery DB (np. podejrzane wywołania procedur systemowych), OS, pliki, syslog lub baza odpytywana przez SIEM. UNIX zwykle zapisuje logi w `/var/log`, rotowane pliki zachowują poprzednie wpisy; demony mogą mieć własne katalogi. macOS używa Console.app.

| Linux | Rola |
|---|---|
| `/var/log/auth.log` | Autoryzacja, nieudane i udane logowania |
| `/var/log/apache2/` | Dostęp i błędy Apache, środowisko LAMP |
| iptables | Zdarzenia firewalla Linux (zależnie od konfiguracji logowania) |
| syslog | Centralne komunikaty systemowe |
| dpkg | Operacje pakietów Debian |

Windows Event Viewer: Windows Logs → Application, Security, Setup, System. Information to zwykłe wpisy, Warning to potencjalne problemy, Error to błędy, które mogą uniemożliwić dalsze działanie aplikacji.

| Event ID | Znaczenie |
|---|---|
| 4624 | Udane logowanie |
| 4625 | Nieudane logowanie |
| 4672 | Specjalne uprawnienia nadane nowemu logowaniu |
| 4700 | Włączono zaplanowane zadanie |
| 1116 | Microsoft Defender wykrył zagrożenie |
| 5031 | Windows Firewall zablokował aplikację przyjmującą połączenia |

Dodatkowe narzędzia: `schtasks` (harmonogram Windows), cmdlety PowerShell Scheduled Tasks. Logi wymagają włączenia właściwych polityk audytu.

## Ćwiczenia w tym dziale

- [CIT-05-LS1 — Environment Setup — pfSense](../labs/cit-05-ls1.md)
- [CIT-05-LS2 — Snort Installation & Configuration](../labs/cit-05-ls2.md)
- [CIT-05-LS3 — Splunk Deployment](../labs/cit-05-ls3.md)
- [CIT-05-LS4 — Search Events — Snort → Splunk](../labs/cit-05-ls4.md)
