# CIT-06-LS3 — Search Operators

[← Laboratoria](index.md) · [Teoria: Advanced SIEM](../06-advanced-siem/index.md)

> Ćwiczenie wyłącznie w kontrolowanym środowisku testowym. Wersje oprogramowania i dane logowania są laboratoryjne; nie używaj ich w produkcji.

## Cel (15–20 min)
Wykorzystanie IN, AND, OR, NOT i nazw hostów.

## Zadanie 1 — nazwy hostów
Ubuntu → Terminal → `hostname`; Windows 10 → CMD → `hostname`. Zapisz obie wartości. Ubuntu → `sudo /opt/splunk/bin/splunk start` → Firefox → 127.0.0.1:8000 → admin / Aa123456 → Search & Reporting.

## Zadanie 2 — zapytania i oczekiwany wynik

```spl
host IN ("<WINDOWS_HOST>", "<UBUNTU_HOST>")
source="/var/log/apache2/access.log" AND (status_code=200 OR status_code=404)
source="/var/log/apache2/access.log" AND status_code=200
source="/var/log/apache2/access.log" NOT request_url="/random"
```

1. Pierwsze zapytanie ma zwrócić oba hosty (podstaw rzeczywiste nazwy).
2. Drugie: tylko access.log z kodami 200 lub 404.
3. Trzecie: wyłącznie kod 200.
4. Czwarte: access.log z wykluczeniem `/random`. Uważaj na brak pola — `NOT` może uwzględnić zdarzenia bez `request_url`.
5. Porównaj liczności i pola każdego zestawu, sprawdź ekstrakcję z CIT-06-LS2.
