# CIT-07-LS2 — Dashboards

[← Laboratoria](index.md) · [Teoria: SIEM & SOAR](../07-siem-soar/index.md)

> Ćwiczenie wyłącznie w kontrolowanym środowisku testowym. Wersje oprogramowania i dane logowania są laboratoryjne; nie używaj ich w produkcji.

## Cel (25–30 min)
Stworzenie klasycznego dashboardu Splunk z dwoma panelami 404, przy użyciu XML oraz SPL. pfSense, Ubuntu, Apache2, Splunk, `Dashboard.xml`.

## Zadanie
1. Uruchom pfSense, Ubuntu, Terminal:

```bash
sudo /opt/splunk/bin/splunk start
service apache2 start
```

2. Firefox → 127.0.0.1:8000 → admin / Aa123456 → Search & Reporting → Dashboards → Create New Dashboard. Title `Apache Access Dashboard`, automatyczne ID → Create Dashboard (Classic/Simple XML w wersji obsługującej Source).
3. Source → zobacz domyślny XML. Otwórz dostarczony Dashboard.xml i zastąp treść dashboardu. Historyczny przykład używa access.log, `status_code=404`, `timechart`, `fillnull` i dodatkowej konwersji czasu `eval` (wariant uproszczony poniżej). UI → sprawdź pierwszy panel godzinowy.
4. Nowa karta → `http://localhost/random` → pięć razy Refresh. Wróć do UI dashboardu, sprawdź zmianę wykresu.
5. Source → skopiuj cały element `<panel>...</panel>` i wklej po zamknięciu pierwszego panelu w tym samym `<row>`. Zmień Title na `404 Status Code by Minutes`, `timechart span=1m`, `earliest` na `-1h@h` (lub `-1h` dla ostatnich 60 minut), Save. Powinny być dwa panele obok siebie.

## Gotowy dashboard
Poniższy XML zachowuje przykład z zajęć z `other_vhosts_access.log`; jeśli logi powstają w `access.log`, zmień oba `source`. Pole `status_code` musi być zdefiniowane. W ćwiczeniu używano też wariantu z `eval _time=strptime(strftime(_time,"%H:%M %p"),"%H:%M %p")`; nie jest on niezbędny i może zmienić prawidłową oś czasu.

```xml
<dashboard>
  <label>Apache Access Dashboard</label>
  <row>
    <panel>
      <title>404 Status Code by Hour</title>
      <chart>
        <search>
          <query>source="/var/log/apache2/other_vhosts_access.log" status_code=404 | timechart span=1h count by status_code | fillnull value=0</query>
          <earliest>-24h@h</earliest>
          <latest>now</latest>
        </search>
        <option name="charting.chart">line</option>
        <option name="charting.chart.style">shiny</option>
      </chart>
    </panel>
    <panel>
      <title>404 Status Code by Minute</title>
      <chart>
        <search>
          <query>source="/var/log/apache2/other_vhosts_access.log" status_code=404 | timechart span=1m count by status_code | fillnull value=0</query>
          <earliest>-1h@h</earliest>
          <latest>now</latest>
        </search>
        <option name="charting.chart">line</option>
        <option name="charting.chart.style">shiny</option>
      </chart>
    </panel>
  </row>
  <description>404 Error</description>
</dashboard>
```

Wynik: dwa wykresy liniowe pokazujące liczbę 404 w różnej granularności. Więcej logów nie oznacza automatycznie ataku; potrzebne są kontekst i baseline.
