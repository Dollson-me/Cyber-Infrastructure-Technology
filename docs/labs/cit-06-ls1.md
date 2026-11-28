# CIT-06-LS1 — Log Query

[← Laboratoria](index.md) · [Teoria: Advanced SIEM](../06-advanced-siem/index.md)

> Ćwiczenie wyłącznie w kontrolowanym środowisku testowym. Wersje oprogramowania i dane logowania są laboratoryjne; nie używaj ich w produkcji.

## Cel (15–25 min)
Zapytania SPL na logach Linux oraz filtrowanie zdarzeń konkretnego użytkownika.

## Zadanie
1. Uruchom Ubuntu i pięć razy wpisz błędne hasło własnego konta testowego na ekranie logowania. Za szóstym razem wpisz poprawne. Nie rób tego na kontach produkcyjnych.
2. Terminal → `sudo /opt/splunk/bin/splunk start` (to polecenie też pozostawia wpis audytowy). Firefox → 127.0.0.1:8000 → admin / Aa123456 → Search & Reporting.
3. Wyszukaj plik auth.log, znajdź zdarzenie komendy z sudo, potem wszystkie logi w /var/log, a następnie błędy uwierzytelnienia:

```spl
source="/var/log/auth.log"
source="/var/log/*"
source="/var/log/auth.log" "authentication failure"
```

4. Oczekuj wpisów `authentication failure` powiązanych z użytkownikiem `john`. Rozwiń zdarzenie, kliknij wartość pola użytkownika → Add to search. Przykład docelowy:

```spl
source="/var/log/auth.log" "authentication failure" user=john
```

5. Dobierz przedział czasu obejmujący próby. Zapisz liczbę zdarzeń, wartości host/user i czas. W zależności od wersji systemu informacje mogą znajdować się w journald zamiast auth.log; upewnij się, że dane są indeksowane.
