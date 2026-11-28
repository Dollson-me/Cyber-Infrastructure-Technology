# CIT-10-LS2 — Drawing a Secure Topology

[← Laboratoria](index.md) · [Teoria: Secure Network Architecture](../10-secure-network-architecture/index.md)

> Ćwiczenie wyłącznie w kontrolowanym środowisku testowym. Wersje oprogramowania i dane logowania są laboratoryjne; nie używaj ich w produkcji.

## Cel
Zaprojektuj topologię przedsiębiorstwa w diagrams.net, z wydzielonym DMZ i LAN.

## Wymagania
- Dwa firewalle (DMZ), trzy routery, dwa switche.
- 20 stacji w czterech działach (po 5), publiczny web application server, mail relay server.
- WAF, SIEM, baza web server, honeypot, VIP (Virtual IP).

## Rozwiązanie przykładowe
1. Internet → R1 → FW1. W DMZ: WAF przed publicznym web serverem, mail relay, przynęta; nie wystawiaj bezpośrednio bazy danych.
2. FW2 separuje DMZ i LAN; R2/R3 realizują routing między strefami. Switche zapewniają porty dla hostów i serwerów, a VLAN/ACL kontrolują przepływ.
3. W LAN wydziel cztery działy (przykładowo Finance, Marketing, IT, Sales) i serwerowy subnet z SIEM oraz bazą. Honeypot umieść również w LAN, a logi z poszczególnych stref przekazuj do SIEM.
4. VIP można umieścić przed usługą wymagającą wysokiej dostępności; sam VIP nie gwarantuje HA, potrzebne są mechanizm failover i zapasowe komponenty.
5. Zaprojektuj dozwolone przepływy: WAN → WAF/relay, web → DB na niezbędnym porcie, urządzenia → SIEM tylko na portach logowania. Pozostałe połączenia ogranicz. Porównaj diagram z innymi rozwiązaniami i uzasadnij decyzje.

```mermaid
flowchart TD
  I[Internet] --> R1[Router 1]
  R1 --> FW1[Firewall 1]
  FW1 --> R2[Router 2 / DMZ]
  R2 --> WAF[WAF / VIP]
  WAF --> WEB[Public web]
  R2 --> MAIL[Mail relay]
  R2 --> H1[Honeypot DMZ]
  R2 --> FW2[Firewall 2]
  FW2 --> R3[Router 3 / LAN]
  R3 --> SW1[Switch 1]
  R3 --> SW2[Switch 2]
  SW1 --> A[Finance: 5]
  SW1 --> B[Marketing: 5]
  SW1 --> C[IT: 5]
  SW1 --> D[Sales: 5]
  SW2 --> DB[Web DB]
  SW2 --> SIEM[SIEM]
  SW2 --> H2[Honeypot LAN]
  FW1 -. logs .-> SIEM
  FW2 -. logs .-> SIEM
```

Jest to autorski diagram realizujący wymagania; nazwy działów i lokalizacja VIP to przykładowe wybory, nie jedyna poprawna topologia.
