# CIT-06-LS4 — Advanced Queries

[← Laboratoria](index.md) · [Teoria: Advanced SIEM](../06-advanced-siem/index.md)

> Ćwiczenie wyłącznie w kontrolowanym środowisku testowym. Wersje oprogramowania i dane logowania są laboratoryjne; nie używaj ich w produkcji.

## Cel (20–40 min)
Agregacja nieudanych logowań, wizualizacja i filtrowanie po progu.

## Zadanie
1. Ubuntu → Terminal → `sudo /opt/splunk/bin/splunk start` → Firefox → 127.0.0.1:8000 → admin / Aa123456 → Search & Reporting. Ustaw All time (dla zbioru szkoleniowego; w SOC dobierz właściwe okno).
2. Wykonaj zapytanie:

```spl
source="/var/log/auth.log" "authentication failure" | stats count as FailedLoginsCount by user
```

`stats count` liczy zdarzenia, `as` nadaje nazwę kolumnie, `by user` grupuje. Zobacz Statistics, następnie Visualization → Column Chart → Pie. Przykład: 7 zdarzeń łącznie, użytkownicy john i root (dokładne liczby zależą od danych).
3. Wyświetl wyłącznie konta z ponad trzema błędami:

```spl
source="/var/log/auth.log" "authentication failure" | stats count as FailedLoginsCount by user | search FailedLoginsCount > 3
```

4. Porównaj wykresy: filtr na zagregowanej kolumnie odrzuca grupy z liczbą 3 lub mniejszą. Brak wyników może być prawidłowy, jeżeli nie wystąpiło wystarczająco dużo błędów.
