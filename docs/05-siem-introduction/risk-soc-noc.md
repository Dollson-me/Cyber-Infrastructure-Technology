# Threat, Asset, Vulnerability, Risk — SOC i NOC

[← Dział](index.md) · [Spis wiki](../index.md)

Ocena ryzyka identyfikuje, analizuje i ocenia podatności i potencjalne szkody, aby dobrać środki kontroli. **Threat** to potencjalna przyczyna szkody (co może się stać); **asset** to zasób, np. sprzęt, oprogramowanie, dane i komunikacja; **vulnerability** to słabość zasobu; **risk** opisuje możliwość wystąpienia szkody w konkretnym scenariuszu wykorzystania słabości. Przykład: nieaktualny serwer SQL narażony na SQL injection i wyciek danych klientów. Ocena łączy zagrożenia, prawdopodobieństwo i skutki. STRIDE porządkuje zagrożenia: Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege. DREAD to metoda oceny ryzyka: Damage, Reproducibility, Exploitability, Affected users, Discoverability (rozwinięcie skrótu).

## Środki ochrony
NAC (Network Access Control) audytuje i egzekwuje dostęp endpointów; NBA (Network Behavior Analysis) rozpoznaje anomalie; firewall stosuje ACL dla źródła i celu; Identity Management obsługuje uwierzytelnianie oraz SSO; WAF monitoruje i blokuje niepożądane żądania aplikacji web; VPN tworzy chronione połączenie przez sieć publiczną; IDS/IPS monitorują i/lub blokują zagrożenia; EDR/EPP chronią końcówki; Mail Relay w DMZ filtruje pocztę i wspiera SPF, DKIM, DMARC. Architekt bezpieczeństwa dobiera kontrolę do luk w ramach oceny ryzyka, hardeningu i ciągłego monitorowania.

| SOC | NOC |
|---|---|
| Security Operations Center | Network Operations Center |
| Zarządzanie incydentami bezpieczeństwa | Zarządzanie działaniem sieci |
| Analiza logów, korelacja, reakcja | Centralny monitoring komponentów, konfiguracja IT |
| SIEM, ticket management, playbooki | Systemy kontroli, jakości i śledzenia |

Oba zespoły mogą pracować 24/7, ale mają inne cele operacyjne. Playbook opisuje działania, zależności i reguły obsługi incydentu.

## Ćwiczenia w tym dziale

- [CIT-05-LS1 — Environment Setup — pfSense](../labs/cit-05-ls1.md)
- [CIT-05-LS2 — Snort Installation & Configuration](../labs/cit-05-ls2.md)
- [CIT-05-LS3 — Splunk Deployment](../labs/cit-05-ls3.md)
- [CIT-05-LS4 — Search Events — Snort → Splunk](../labs/cit-05-ls4.md)
