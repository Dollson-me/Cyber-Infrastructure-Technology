# DNS, SMTP, POP3, IMAP

[← Dział](index.md) · [Spis wiki](../index.md)

## Domain Name System
DNS to hierarchiczny, rozproszony system odwzorowania nazw na informacje, m.in. adresy IP. Root servers delegują TLD (com, gov, net, ca), serwery TLD delegują autorytatywne serwery stref. Registrar obsługuje rejestrację, registry zarządza rejestrem danej strefy; domeny są rejestrowane na określony okres. Klient wysyła DNS query; odpowiedzi mogą być cache'owane.

| Rekord | Znaczenie |
|---|---|
| A | 32-bitowy IPv4 |
| AAAA | IPv6 (uzupełnienie) |
| MX | Serwer wymiany poczty dla domeny |
| NS | Autorytatywne serwery nazw |
| TXT | Tekst, np. SPF |
| CNAME | Alias nazwy domenowej |
| SOA | Informacje administracyjne o strefie |
| PTR | Odwrotne odwzorowanie IP na nazwę |

```cmd
nslookup
server 1.1.1.1
set q=mx
google.com
```

`nslookup -type=txt example.com` działa bez trybu interaktywnego. Rekordy nie powinny zdradzać zbędnych informacji; transfer AXFR powinien być ograniczony do autoryzowanych serwerów.

## Protokoły pocztowe
SMTP (Simple Mail Transfer Protocol) przesyła pocztę między serwerami i przyjmuje wiadomości do wysyłki; standardowy port TCP 25. POP3 (Post Office Protocol v3) pobiera wiadomości na klienta (TCP 110, POP3S 995). IMAP (Internet Message Access Protocol, TCP 143) pozostawia wiadomości na serwerze i synchronizuje stan; warianty TLS są preferowane. Telnet/netcat pozwalają obserwować tekstowe protokoły wyłącznie w izolowanym labie; zwykły POP3 przesyła dane uwierzytelniające bez szyfrowania.

| SMTP | Funkcja |
|---|---|
| HELO | Rozpoczyna sesję i identyfikuje klienta |
| AUTH | Uwierzytelnienie klienta |
| MAIL FROM | Nadawca koperty |
| RCPT TO | Odbiorca koperty |
| DATA | Treść wiadomości |
| VRFY | Weryfikacja adresu, jeśli obsługiwana |
| QUIT | Zamknięcie sesji |

| POP3 | Funkcja |
|---|---|
| USER | Login |
| PASS | Hasło |
| LIST | Lista wiadomości i rozmiar |
| RETR n | Pobranie wiadomości nr n |
| DELE n | Oznaczenie wiadomości do usunięcia |
| QUIT | Zakończenie sesji |

## Ćwiczenia w tym dziale

- [CIT-04-LS1 — nslookup](../labs/cit-04-ls1.md)
- [CIT-04-LS2 — Practice POP3 Commands](../labs/cit-04-ls2.md)
- [CIT-04-LS3 — Email Spoofing & Email Headers](../labs/cit-04-ls3.md)
