# Mail relay, MUA, MSA, MTA, MDA, sandbox i CDR

[← Dział](index.md) · [Spis wiki](../index.md)

Mail relay to pośredniczący serwer przekazujący pocztę do celu; może działać lokalnie, w DMZ lub chmurze. Obsługuje aliasy kierujące wiele adresów do jednej skrzynki, filtrację MIME, antyspam, reputację adresów IP/domen, SPF/DKIM/DMARC i analizę załączników. Otwarty relay (open relay) pozwalający dowolnemu użytkownikowi przekazywać dowolne wiadomości może stać się źródłem spamu.

```mermaid
flowchart LR
  A[MUA nadawcy] --> B[MSA]
  B --> C[MTA / mail relay]
  C --> D[MTA odbiorcy]
  D --> E[MDA / LDA]
  E --> F[Skrzynka]
  F --> G[MUA odbiorcy]
```

MUA (Mail User Agent) to klient, np. Outlook lub Thunderbird. MSA (Mail Submission Agent) przyjmuje pocztę od klienta. MTA (Mail Transfer Agent) przekazuje pocztę między systemami, np. Sendmail, Postfix lub Exchange. MDA/LDA (Mail Delivery Agent/Local Delivery Agent) sortuje i dostarcza wiadomość do lokalnej skrzynki.

Sandbox uruchamia załącznik w izolacji i wykrywa zachowanie zamiast jedynie sygnatur. Blocklist rozszerzeń jest statyczna i sama nie wystarcza do wykrycia malware. AV może skanować każdą część MIME poczty przychodzącej i wychodzącej, usuwać załącznik i rekonstruować MIME lub generować alert. CDR (Content Disarm & Reconstruction) usuwa niezatwierdzone aktywne elementy pliku i odtwarza dozwoloną zawartość; nie jest to to samo co detekcja funkcjonalności malware.

## Ćwiczenia w tym dziale

- [CIT-04-LS1 — nslookup](../labs/cit-04-ls1.md)
- [CIT-04-LS2 — Practice POP3 Commands](../labs/cit-04-ls2.md)
- [CIT-04-LS3 — Email Spoofing & Email Headers](../labs/cit-04-ls3.md)
