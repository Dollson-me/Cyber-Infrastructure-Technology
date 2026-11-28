# Alerty, anomalie, baseline i dashboardy

[← Dział](index.md) · [Spis wiki](../index.md)

**Event** jest pojedynczym zdarzeniem w logu, np. nieudanym logowaniem; nie każde zdarzenie oznacza incydent. **Alert** informuje o potencjalnym zagrożeniu lub anomalii po spełnieniu kryteriów; może być przesłany e-mailem, SNMP, syslogiem, skryptem lub do SIEM. Reguła może być oparta o jedno zdarzenie, agregację lub korelację, także o wykrywanie odstępstw przez ML. Przykłady: ataki wewnętrzne/zewnętrzne, przejęte konta/stacje, nadużycie uprawnień, fraud, port scanning, przejęta strona. Wykrywanie podejrzanych wywołań `xp_cmdshell` jest przykładem korelacji symptomów SQL injection i wykonywania komend systemowych.

## Cykl reguły
Log inspection → Define a rule → Test rule → Fine-tune (ograniczenie FP) → Production. Aggregation alerts grupują zdarzenia o wspólnych polach w oknie czasowym i alarmują po przekroczeniu progu (np. brute force, skan portów). Correlation alerts łączą różne zdarzenia, np. dodanie użytkownika do domain admins, po którym następuje zmiana wielu haseł. Korelacja nie jest dowodem incydentu, wymaga walidacji. Baseline to typowy obraz ruchu/zachowania w czasie; odstępstwo może być anomalią.

```spl
host=websrv source="/var/log/apache2/access.log" | bin _time span=5m | where Code=403 OR Code=404 | stats count as Requests by _time | where Requests > 100
```

Reguła liczy odpowiedzi 403/404 w oknach pięciominutowych i zwraca przekroczenia 100. `Code` musi być rzeczywiście zdefiniowanym polem; przy ekstrakcji `status_code` użyj tej nazwy. W zapisie ćwiczeniowym brakowało `=` po pierwszym `Code`, co zostało tu jawnie poprawione. Oryginalny zapis (niepoprawny składniowo): `host=websrv source="/var/log/apache2/access.log" | bin _time span=5m | where Code 403 or Code=404 | stats count as Request by _time | where Request > 100`. Dashboard to widok graficzny alertów i statystyk; może mieć niestandardowe panele i wykresy oraz być definiowany przez SPL i XML (Extensible Markup Language). `timechart span=1h count by status_code` grupuje czasowo; `fillnull value=0` uzupełnia brakujące wartości. Pełny XML na stronie [CIT-07-LS2](../labs/cit-07-ls2.md).

## Ćwiczenia w tym dziale

- [CIT-07-LS2 — Dashboards](../labs/cit-07-ls2.md)
- [CIT-07-LS3 — Integrating Demisto in Splunk](../labs/cit-07-ls3.md)
