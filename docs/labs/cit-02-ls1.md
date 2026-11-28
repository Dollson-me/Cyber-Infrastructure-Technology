# CIT-02-LS1 — Honeypot Placement

[← Laboratoria](index.md) · [Teoria: Honeypots & Deception](../02-honeypots/index.md)

> Ćwiczenie wyłącznie w kontrolowanym środowisku testowym. Wersje oprogramowania i dane logowania są laboratoryjne; nie używaj ich w produkcji.

## Cel (10–15 min)
Jako CISO zaprojektuj przynęty w architekturze Internet → DMZ → LAN, bez ograniczenia budżetowego. DMZ ma zewnętrzny domain controller, application server, web server i mail server; LAN zawiera segment stacji i segment serwerów (wewnętrzny DC, baza, Exchange). Przykładowa adresacja 10.0.0.0/24.

## Zadanie i rozwiązanie
1. Oznacz każdy istotny segment i jego prawdziwe usługi. Umieść decoy w DMZ, w segmencie stacji i serwerów, tak aby każde możliwe miejsce wejścia miało własną detekcję.
2. Uzasadnij liczbę przynęt. Heurystyka: ok. 1/3 urządzeń na segment; przy 10 stacjach 3 dodatkowe pułapki. Budżet ogranicza licencje, dlatego 1–2 na VLAN mogą być rozsądnym minimum organizacyjnym.
3. Przynęty powinny wyglądać wiarygodnie, a nie być jawnie oznaczone dla nieuprawnionego użytkownika. Nie używaj rzeczywistych sekretów. Skieruj logi do SOC, ogranicz egress. Nie ma jednej prawidłowej topologii.

```mermaid
flowchart LR
  I[Internet] --> F1[Firewall]
  F1 --> DMZ[DMZ: web / relay / honeypot]
  DMZ --> F2[Firewall]
  F2 --> W[Stacje + honeypoty]
  F2 --> S[Serwery + honeypot]
  DMZ -. logi .-> SOC[SIEM / SOC]
  W -. logi .-> SOC
  S -. logi .-> SOC
```
