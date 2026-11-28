# CIT-07-L1 — Creating Alerts (ćwiczenie uzupełniające)

[← Laboratoria](index.md) · [Teoria](../07-siem-soar/alerts-dashboards.md)

## Cel
Utworzenie własnego alertu Splunk na podstawie zagregowanych wyników wyszukiwania. Pełna instrukcja tego ćwiczenia nie jest dostępna w zestawie; poniższa konfiguracja jest przykładową procedurą uzupełniającą, zgodną z celem i ćwiczeniami dashboardów oraz SOAR.

1. Uruchom Apache2 i Splunk; monitoruj `/var/log/apache2/access.log`, skonfiguruj pole `status_code` (patrz [parsing](cit-06-ls2.md)).
2. Search & Reporting → Search. Ustaw zakres np. ostatnie 5 minut. Wpisz:

```spl
source="/var/log/apache2/access.log" status_code=404
| stats count as Request
| where Request > 5
```

3. Save As → Alert, nazwij np. `Apache 404 threshold`. Typ Scheduled; w przykładzie co pięć minut; Trigger alert when Number of Results > 0. Ustaw akcję rejestracji alertu. Opcjonalnie throttle zapobiegający powtarzaniu powiadomień.
4. W izolowanym labie otwórz nieistniejącą stronę lokalnego serwera więcej niż pięć razy. Sprawdź Triggered Alerts i wyniki zapytania. Pozytywny test: alert przy przekroczeniu progu. Negatywny: pięć lub mniej żądań w oknie. Porównaj FP i wyreguluj próg.
