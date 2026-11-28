# CIT-06-LS2 — Log Parsing

[← Laboratoria](index.md) · [Teoria: Advanced SIEM](../06-advanced-siem/index.md)

> Ćwiczenie wyłącznie w kontrolowanym środowisku testowym. Wersje oprogramowania i dane logowania są laboratoryjne; nie używaj ich w produkcji.

## Cel (20–30 min)
Wyodrębnienie pól z logu Apache za pomocą kreatora regex. Ubuntu, Splunk Enterprise, Apache2.

## Zadanie — instalacja i generowanie logów
1. Ubuntu → Activities → Terminal. Uruchom Splunk, zaktualizuj indeks pakietów, zainstaluj Apache2 i uruchom usługę:

```bash
sudo /opt/splunk/bin/splunk start
sudo apt update
sudo apt install apache2 -y
sudo systemctl start apache2
sudo systemctl status apache2
```

2. Firefox → `http://localhost/`: domyślna strona Apache2 Ubuntu (HTTP 200). Następnie `http://localhost/random`: nieistniejący zasób, 404 Not Found. Odśwież w razie potrzeby.
3. Otwórz Splunk Web (`127.0.0.1:8000`) → Search & Reporting:

```spl
source="/var/log/apache2/access.log"
```

## Zadanie — ekstrakcja
1. Rozwiń wpis 404 (trójkąt z lewej), Event Actions → Extract Fields → Regular Expression → Next. Wybierz reprezentatywny sample event.
2. Zaznacz IP `127.0.0.1`, Field Name `ip_addr` → Add Extraction.
3. W analogiczny sposób zaznacz kolejne fragmenty: datę/czas w nawiasach `date_time`; `GET` → `method`; `/random` → `request_url`; `HTTP/1.1` → `protocol`; `404` → `status_code`; rozmiar odpowiedzi i ostatni fragment (Mozilla/5.0 … Firefox/81.0) → `user_agent`. Sprawdź podgląd wygenerowanego regex. Nazwa pola rozmiaru zależy od ekstrakcji; stosuj konsekwentnie wybraną nazwę.
4. Wybierz inne zdarzenie do walidacji, sprawdź podświetlenia i wartości (np. kod 200 również powinien zostać wydobyty). Next → Validate → Next → Save; nazwa extraction np. `EXTRACT-ip_addr`, scope aplikacji search, prawa zgodne z potrzebą → Finish.
5. Ponownie odwiedź `localhost/random`, wróć do Splunk i wyszukaj:

```spl
status_code=404
```

6. Rozwiń pierwszy wynik, potwierdź nowe pola i odpowiednie wartości. Przykładowy wpis: `127.0.0.1 - - [19/Oct/2020:00:43:04 -0700] "GET /random HTTP/1.1" 404 488 "-" "Mozilla/5.0 ..."`. Zwróć uwagę, że `-` oznacza brak pola, 488 to wielkość odpowiedzi, a nie status. Dostosuj regex do wariantu log format.
