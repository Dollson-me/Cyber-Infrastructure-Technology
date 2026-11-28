# SPL — wyszukiwanie logów, operatory i agregacja

[← Dział](index.md) · [Spis wiki](../index.md)

## Search Processing Language (SPL)
Zapytanie wybiera dane z indeksów lub źródeł i pozwala je filtrować, agregować oraz przedstawiać na wykresach i dashboardach. Pola domyślne: `host`, `source`, `sourcetype`, `_time`; pola niestandardowe są wydobywane z logów. Dobór czasu i źródła ogranicza zbiór do badanego przypadku.

```spl
source="/var/log/auth.log"
source="/var/log/*"
source="wineventlog"
sourcetype="wineventlog:security"
source="/var/log/apache2/access.log" OR source="/var/log/apache2/error.log"
source="/var/log/apache2/access.log" AND status_code IN (200, 404)
source="/var/log/apache2/access.log" AND (status_code=200 OR status_code=404)
source="/var/log/apache2/access.log" NOT request_url="/random"
source="/var/log/apache2/access.log" | stats count by status_code
source="/var/log/auth.log" "authentication failure" | stats count by user
```

`*` jest wildcardem. Operatory logiczne pisz wielkimi literami: AND (oba warunki), OR (co najmniej jeden), NOT (wykluczenie); `IN` dopasowuje wartość do listy, nawiasy grupują warunki. Pipe `|` przekazuje wynik do kolejnego polecenia, `search` filtruje, `AS` nadaje nazwę kolumnie, `BY` grupuje, `count(X)` liczy wystąpienia niepustej wartości, `dc(X)` liczy wartości unikalne, `stats count by X` tworzy tabelę liczności per grupa. Visualization przedstawia wynik jako wykres. Przykładowy wynik analizy nieudanych logowań: johnd — 4, testLog — 3 (zależy od zbioru).

## Ćwiczenia w tym dziale

- [CIT-06-LS1 — Log Query](../labs/cit-06-ls1.md)
- [CIT-06-LS2 — Log Parsing](../labs/cit-06-ls2.md)
- [CIT-06-LS3 — Search Operators](../labs/cit-06-ls3.md)
- [CIT-06-LS4 — Advanced Queries](../labs/cit-06-ls4.md)
