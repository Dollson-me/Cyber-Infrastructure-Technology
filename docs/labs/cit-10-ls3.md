# CIT-10-LS3 — High-Level Analysis

[← Laboratoria](index.md) · [Teoria: Secure Network Architecture](../10-secure-network-architecture/index.md)

> Ćwiczenie wyłącznie w kontrolowanym środowisku testowym. Wersje oprogramowania i dane logowania są laboratoryjne; nie używaj ich w produkcji.

## Cel (25–30 min)
Wyjaśnij, jak zaprojektowana bezpieczna architektura ogranicza siedem kategorii ataków.

| Atak | Rozwiązanie i uzasadnienie |
|---|---|
| DDoS | Anty-DDoS sprzętowy/chmurowy, firewalle na granicach stref, redundancja i monitoring ruchu; playbook SOC. Sam firewall za przeciążonym łączem nie przywróci dostępności. ACL na routerach i przełącznikach uzupełniają kontrolę. |
| Phishing | Awareness training, mail relay w DMZ/chmurze, AV, spam lists, allowlist rozszerzeń, CDR i sandbox. MFA ogranicza skutki kradzieży haseł. |
| Malware | EDR/AV, kontrola egress przez proxy, wykrywanie komunikacji C2, najmniejsze uprawnienia, brak zbędnego local admin. |
| Insider threats | Host DLP, job rotation, mandatory vacations z audytem, kontrola dostępu, monitoring i odpowiednie procedury. |
| MITM/on-path | Silne szyfrowanie z weryfikacją tożsamości, MFA, edukacja o hasłach i otwartych Wi-Fi. |
| Worms | Patch management, segmentacja, EDR, device control (np. USB), awareness. Robak to malware zdolne do samoczynnej propagacji; nie każdy inny typ malware wymaga interakcji. |
| Brute-force | Menedżer haseł generujący unikalne losowe hasła, password policy, MFA/2FA, rate limit, lockout adekwatny do ryzyka, CAPTCHA jako dodatkowy środek. |

Każdą kontrolę przypisz do warstwy sieci, endpointu lub procesu oraz wskaż sposób detekcji/reakcji SOC.
