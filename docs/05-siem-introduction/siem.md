# SIEM — SIM, SEM, komponenty i przepływ logów

[← Dział](index.md) · [Spis wiki](../index.md)

SIEM (Security Information and Event Management) zbiera dane zdarzeń z aplikacji, systemów operacyjnych i urządzeń sieciowych, przechowuje je, normalizuje, koreluje, analizuje i generuje alerty oraz raporty. Dzięki wspólnej konsoli SOC szybciej zauważa incydent, bada root cause, ogranicza szkody i gromadzi dowody. Konfiguracja retencji, dostępu i raportów powinna uwzględniać wymagania compliance. SIEM może być oprogramowaniem, open-source lub usługą zarządzaną. Przykłady: QRadar, ArcSight, AlienVault, Splunk.

| SIM (Security Information Management) | SEM (Security Event Management) | SIEM |
|---|---|---|
| Automatyczne zbieranie logów i uporządkowanie danych | Zarządzanie zdarzeniami, historycznie enterprise SQL, korelacja bliska czasu rzeczywistego | Łączy SIM i SEM |
| Retencja, log management, raporty | Alertowanie i działania operacyjne | Agregacja wielu źródeł, analiza alertów |

```mermaid
flowchart LR
  A[Endpoint / firewall / WAF / DB] --> B[Collectors / agents]
  B --> C[Parsing / indexing]
  C --> D[Storage]
  C --> E[Correlation engine]
  E --> F[Alert / SOC dashboard]
  F --> G[Ticket / investigation / action]
```

Management center udostępnia wykresy i incydenty; baza przechowuje logi; collectors pobierają dane z wielu stref; correlation engine dopasowuje reguły i zależności; API pozwala integrować systemy oraz akcje, np. wysłanie e-maila lub ograniczenie dostępu. Rozdziel collectors dla LAN/DMZ z uwagi na segmentację, pojemność i redundancję. Zsynchronizuj czas urządzeń, inaczej korelacja kolejności zdarzeń jest zawodna. Kluczowe cele: alerty near-real-time, korelacja, śledztwa, dowody oraz ocena ryzyka zasobów.

## Ćwiczenia w tym dziale

- [CIT-05-LS1 — Environment Setup — pfSense](../labs/cit-05-ls1.md)
- [CIT-05-LS2 — Snort Installation & Configuration](../labs/cit-05-ls2.md)
- [CIT-05-LS3 — Splunk Deployment](../labs/cit-05-ls3.md)
- [CIT-05-LS4 — Search Events — Snort → Splunk](../labs/cit-05-ls4.md)
