# Final Project — POP3, Splunk i analiza logów honeypota

[← Spis wiki](../index.md) · [POP3](../04-mail-security/dns-mail-protocols.md) · [SPL](../06-advanced-siem/spl-queries.md)

## Środowisko i cel
Ubuntu CIT_Final w VirtualBox, klient Windows, POP3 (Dovecot), Postfix, Splunk Web, logi honeypota i dekodowanie Base64. Celem jest odczyt poczty laboratoryjnej, znalezienie danych dostępowych do SIEM, analiza podejrzanych pobrań i rozpoznanie komunikatu końcowego. Używaj tylko własnej VM i danych testowych.

## Zadanie 1 — Connect to the Mail Server
1. Uruchom Ubuntu CIT_Final. Konsola pokazuje działający POP3, adres `192.168.1.5`, testowego użytkownika `johnd` i hasło `toor`. Adres może być inny w Twoim środowisku.
2. POP3 standardowo używa TCP 110, POP3S (TLS) TCP 995. Sprawdź łączność w Windows CMD:

```cmd
ping 192.168.1.5
telnet 192.168.1.5 110
```

Przykładowy ping: 4 wysłane, 4 odebrane, 0% strat, TTL=64. Jeżeli `telnet` nie jest rozpoznawany, włącz Telnet Client w Turn Windows features on or off lub uruchom administrator PowerShell:

```powershell
dism /online /Enable-Feature /FeatureName:TelnetClient
```

3. Ponownie połącz się na port 110. Dovecot odpowiada `+OK Dovecot (Ubuntu) ready.`. Wpisz komendy POP3:

```text
USER johnd
PASS toor
LIST
RETR 1
RETR 2
RETR 3
RETR 4
RETR 5
QUIT
```

`USER` wskazuje konto, `PASS` uwierzytelnia, `LIST` zwraca numery i rozmiary, `RETR n` zwraca pełną wiadomość z nagłówkami i treścią. `QUIT` zamyka sesję. Nie wpisuj rzeczywistych sekretów w nieszyfrowanym połączeniu. Błędna komenda zwraca `-ERR`, należy ją poprawić.

| Nr | Oktety | Temat / treść |
|---|---:|---|
| 1 | 874 | John, anything I can help with? — administrator proponuje rozmowę o usługach |
| 2 | 1050 | Truly a pleasure meeting you — Jane Doe, dalsza współpraca |
| 3 | 837 | Let's schedule a call — Jane Doe proponuje rozmowę |
| 4 | 855 | We launched Splunk! — administrator podaje URL i dane konta SIEM |
| 5 | 1027 | You’ve been a great help — how can I help you? — Mike Hannigan, współpraca |

Nagłówki obejmują `Return-Path`, `X-Original-To`, `Delivered-To`, `Received`, `To`, `Subject`, `X-Mailer` (GNU Mailutils 3.6), `Message-Id`, `Date`, `From`. Wiadomości pochodzą z testowej domeny `corporate.com`, 17.02.2020. Nadawcą wiadomości 4 jest `admin@mail.corporate.com`.

4. Otwórz `http://192.168.1.5:9080/` (schemat adresu `http://[SERVER-IP]:9080/`). Zaloguj się do Splunk: `admin` / `CIT_Final!` (dane szkoleniowe, nie produkcyjne).

## Zadanie 2 — Search for Suspicious Activity
1. W Splunk Search & Reporting otwórz widok `Honeypot - File Download`. Ustaw zakres obejmujący historyczne zdarzenia (All time). W wynikach odszukaj zdarzenia pobierania plików i pole `url`. W logach występuje JSON, m.in. `eventid`, `message`, `src_ip`, `timestamp`, `url`. Host to `mail.corporate.com`. Dokładny filtr zapisanej kwerendy nie jest w całości czytelny, dlatego poniższy SPL jest równoważnym przykładem analizy po wybraniu odpowiedniego zbioru danych:

```spl
url=*
| stats count by url
| sort - count
```

2. Kliknij pole `url` w liście pól. Top values wskazuje 5 wartości i 100% zdarzeń, łącznie 28. Oto historyczne wskaźniki (nie otwieraj odnośników bezpośrednio; to dane dochodzeniowe, które mogły się zmienić):

| URL (defanged) | Count | Udział |
|---|---:|---:|
| `hxxps://pastebin[.]com/raw/0cs1NHvh` | 8 | 28,571% |
| `hxxps://pastebin[.]com/raw/ZTWf2ZmP` | 8 | 28,571% |
| `hxxps://pastebin[.]com/raw/2QAuwmHe` | 4 | 14,286% |
| `hxxps://pastebin[.]com/raw/C4B5ZK8K` | 4 | 14,286% |
| `hxxps://pastebin[.]com/raw/jpSBiHjC` | 4 | 14,286% |

3. Analizuj treść z zachowanych lokalnych próbek jako tekst. Jedna próba zwracała informację o pobieraniu `script.bat`, inna `No, It's not it.`, kolejna odmowę połączenia. Nie wykonuj pobranych skryptów. Dwie wartości są zakodowane Base64. Historycznie użyto `base64decode.org` z UTF-8 i opcją Decode each line separately. Dla dowodu cyfrowego lepiej użyć lokalnego dekodera, np.:

```bash
base64 --decode sample.txt
```

Oczekiwane odczytane teksty: `Yes, this is BASE64 encode` i `Congrats, you have finished CIT_FINAL successfully`.

## Wnioski
Poczta umożliwiła uzyskanie dostępu do testowej konsoli SIEM; logi honeypota pozwoliły odtworzyć adresy i częstotliwość pobrań. Base64 to kodowanie, nie szyfrowanie ani dowód złośliwości. W raporcie analitycznym oddziel obserwowane zdarzenia, IOC, interpretację i decyzję reakcji. Zabezpieczaj skrzynki MFA i TLS; nie przekazuj haseł e-mailem, ogranicz dostęp do SIEM i stosuj analizę plików w izolacji.
