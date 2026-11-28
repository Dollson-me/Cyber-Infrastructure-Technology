# Ataki sieciowe, mitigacja i layered security

[← Dział](index.md) · [Spis wiki](../index.md)

Atak aktywny ingeruje w system lub przepływ danych, np. DoS, modyfikacja, kradzież, co może naruszać integralność, dostępność i poufność. Atak pasywny obserwuje dane, narażając głównie poufność i nie musi generować widocznej zmiany. Reconnaissance to zbieranie informacji; pasywne korzysta z publicznych źródeł (WHOIS, DNS, ogłoszenia, LinkedIn, Shodan), aktywne to bezpośrednia interakcja ze środowiskiem, np. autoryzowane skany usług/podatności; może zostać wykryta przez monitoring. Socjotechnika również dostarcza informacji.

DoS (Denial of Service) ogranicza dostępność, DDoS (Distributed Denial of Service) wykorzystuje wiele źródeł, często botnet; obrona: usługi anty-DDoS, monitorowanie natężenia, ograniczanie obciążenia i plan DR. Kradzież danych i data breach ogranicza się przez najmniejsze uprawnienia, segmentację, DLP, szyfrowanie i odpowiedź na incydent. Sniffing może być legalną diagnostyką ruchu lub nieautoryzowanym podsłuchem; szyfrowanie ogranicza odczyt treści i poświadczeń. Phishing: edukacja, filtrowanie i weryfikacja nadawcy, MFA.

Layered security łączy WAF, AV/antiransomware, ochronę poczty, patch management, firewalle/IPS, szyfrowanie, privacy controls, mobile security, segmentację oraz SIEM/SOAR, ponieważ pojedynczy produkt nie pokrywa wszystkich zagrożeń. NGAV (Next-Generation Antivirus) rozszerza sygnatury o mechanizmy behawioralne i ochronę przed złożonymi zagrożeniami. Defense in Depth (DiD) jest szerszą strategią wielowarstwowej obrony, utrudniania i spowalniania ataku, ograniczania skutków; obie koncepcje się uzupełniają. Physical security i cybersecurity łączą się przez IoT, dostęp do sprzętu oraz systemów kontroli budynków.

## Współpraca ochrony fizycznej i cyfrowej
Wzrost liczby urządzeń IoT poszerza powierzchnię ataku. Historyczna prognoza przewidywała 21 mld podłączonych urządzeń w 2025 r. (prognoza, nie pomiar). Zespoły IT i ochrony fizycznej powinny wspólnie projektować kontrole: zamykanie drzwi i okien, blokada sesji po odejściu od komputera, inteligentne karty dostępu oraz rejestrowanie zdarzeń fizycznych. Kontrole muszą się wzajemnie uzupełniać; dostęp fizyczny do niezabezpieczonego komputera może podważyć ochronę sieci.

## Ćwiczenia w tym dziale

- [CIT-10-LS1 — Get Familiar with diagrams.net](../labs/cit-10-ls1.md)
- [CIT-10-LS2 — Drawing a Secure Topology](../labs/cit-10-ls2.md)
- [CIT-10-LS3 — High-Level Analysis](../labs/cit-10-ls3.md)
