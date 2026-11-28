# CIT-05-LS3 — Splunk Deployment

[← Laboratoria](index.md) · [Teoria: SIEM Introduction](../05-siem-introduction/index.md)

> Ćwiczenie wyłącznie w kontrolowanym środowisku testowym. Wersje oprogramowania i dane logowania są laboratoryjne; nie używaj ich w produkcji.

## Cel i zasoby
Ubuntu 20.04, Windows 10, pfSense, Splunk Enterprise 8.0.6 (`splunk-8.0.6-152fb4b2bb96-linux-2.6-amd64.deb`), Splunk Universal Forwarder 8.0.6 x64 release. Historyczne wersje — używaj tylko w labie.

## Zadanie 1 — Ubuntu
1. Zainstaluj świeżą VM Ubuntu 20.04 Desktop (Ubuntu_20-04_r1 Installation Guide), Guest Additions.
2. Settings → Network → Internal Network `VulnCorp Network`, Allow VMs; uruchom pfSense, następnie Ubuntu.

## Zadanie 2 — Splunk Enterprise
1. Activities → Terminal → `ip a`. Jeśli brak adresu: menu sieci → Wired Connecting / Wired Settings → ikona koła zębatego → IPv4 → Manual. Parametry ćwiczenia: IP 10.0.0.3, netmask 255.0.0.0, gateway i DNS 10.0.0.1; dopasuj maskę do /24 z pfSense. Apply, ponownie połącz interfejs.
2. Przenieś pakiet do Downloads, zainstaluj, uruchom, przeczytaj licencję i zaakceptuj warunki; login admin, hasło przykładowe `Aa123456`.

```bash
sudo dpkg -i ~/Downloads/splunk-8.0.6-152fb4b2bb96-linux-2.6-amd64.deb
sudo /opt/splunk/bin/splunk start
```

3. Ustaw retencję 72 h (259200 sekund) dla indeksu testowego. Historycznie edytowano plik:

```bash
sudo nano /opt/splunk/etc/system/default/indexes.conf
```

Właściwy parametr:

```ini
frozenTimePeriodInSecs = 259200
```

Uściślenie: zamiast `default` zalecany jest plik `local/indexes.conf` z odpowiednią stanzą indeksu, po zmianie restart Splunk. Retencja oznacza, że stare dane mogą zostać usunięte; nie stosuj tego bez polityki organizacji.
4. Firefox → `http://127.0.0.1:8000` lub URL podany w terminalu → admin / Aa123456 → Got It → zamknij komunikat Important changes. Add Data → Monitor → Files & Directories → Browse → `/var/log` → Select. Pozostaw automatyczne określanie sourcetype, właściwy host i index main → Review → Submit.
5. Utwórz konto testowe i sprawdź logi:

```bash
sudo adduser testlog
```

Hasło `password1`, pola dodatkowe pomiń Enterem, potwierdź. Apps → Search & Reporting → `*testlog*`, odczytaj wpisy o tworzeniu użytkownika.

## Zadanie 3 — Universal Forwarder na Windows
1. Uruchom Windows 10; przenieś MSI `splunkforwarder-8.0.6-152fb4b2bb96-x64-release` na pulpit → dwuklik.
2. Accept license → Customize Options → domyślna lokalizacja → Next; konfiguracja certyfikatu Next; Local System → Next; zaznacz Security Log → Next.
3. Konto administratora forwardera `splunk`, hasło `splunk123` (lab). Deployment Server: IP Ubuntu `10.0.0.3`, port `8089`; Receiving Indexer: IP Ubuntu, port `9997` → Next → Install → Finish.
4. Upewnij się, że Windows ma połączenie z Ubuntu i ruch na potrzebnych portach. Historyczna instrukcja przewidywała wyłączenie Windows Firewall; bezpieczniej zachować firewall i dodać ograniczone reguły dla właściwego połączenia.

## Zadanie 4 — Splunk Receiver i Windows logs
1. Splunk Web → Settings → Forwarding and receiving → Configure receiving → Add new → Listen on this port `9997` → Save.
2. Settings/Add Data → Forward → wybierz host Windows i przenieś do Selected hosts; nowa server class `PC1` → Next. Local Event Logs → Add all → Next → wybierz indeks i host → Review → Submit.
3. Apps → Search & Reporting. Wyszukaj dane z hosta Windows, np.:

```spl
source="wineventlog:security"
sourcetype="WinEventLog:Security"
```

Nazwy source/sourcetype zależą od wersji i konfiguracji. Sprawdź `host` oraz `EventCode=4624` lub `4625`, jeśli występuje. Oczekiwany efekt: wpisy Windows 10 i Linux w jednym SIEM. Brak danych: zweryfikuj usługę forwardera, połączenie 9997, server class, input i czas wyszukiwania.
