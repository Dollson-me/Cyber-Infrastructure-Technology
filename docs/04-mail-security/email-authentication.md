# SPF, DKIM, DMARC, spoofing i nagłówki

[← Dział](index.md) · [Spis wiki](../index.md)

## Spoofing i phishing
Spoofing polega na sfałszowaniu tożsamości źródła, np. nadawcy e-mail, SMS, połączenia, witryny, IP, DNS czy ARP. Phishing nakłania użytkownika do ujawnienia danych lub uruchomienia niebezpiecznej treści. Łudząco podobne domeny mogą zastępować literę o cyfrą 0 lub l wielką I. Analizuj domenę, nagłówki, linki, załączniki, reputację, a nie sam display name.

- **SPF (Sender Policy Framework)**: rekord TXT określa dozwolone źródła wysyłki dla domeny koperty. Odbiorca porównuje IP serwera nadawczego z polityką; wynik może skutkować odrzuceniem, oznaczeniem albo przekazaniem do spamu. RFC 7208.
- **DKIM (DomainKeys Identified Mail)**: nadawca podpisuje wybrane nagłówki i treść kluczem prywatnym; odbiorca pobiera klucz publiczny z DNS i weryfikuje podpis. Wspiera integralność oraz autentyczność domeny podpisującej.
- **DMARC (Domain-based Message Authentication, Reporting and Conformance)**: sprawdza zgodność (alignment) domeny widocznej w `From` z domeną uwierzytelnioną przez SPF i/lub DKIM. Polityki `none`, `quarantine`, `reject`; raportowanie pomaga rozróżniać legalną i fałszywą wysyłkę. Uściślenie: poprawny DMARC wymaga co najmniej jednego zaliczonego mechanizmu z alignment, nie obu naraz.

## Nagłówek, koperta i ciało wiadomości
Koperta SMTP służy do routingu; nagłówek opisuje metadane; body przechowuje treść. `From`, `To`, `CC`, `Subject`, `Message-ID`, `MIME-Version`, `Content-Type`, `Return-Path`, `Received`, `DKIM-Signature`, `Authentication-Results` pomagają śledzić nadawcę, transfer, format, czas i uwierzytelnienie. MIME (Multipurpose Internet Mail Extensions) umożliwia wieloczęściową zawartość i kodowanie danych binarnych (np. Base64) do transportu przez SMTP. Każdy MTA może dodać własne Received; analizuj łańcuch od zaufanego serwera, bo wcześniejsze wpisy również mogą być sfałszowane.

Gmail: otwórz wiadomość → menu trzech kropek → Show original. Outlook: File → Properties → Internet Headers. Nagłówek można analizować w MXToolbox Email Headers, ale nie przesyłaj danych poufnych do publicznego narzędzia. `Reverse Lookup` bada PTR, nie dowodzi tożsamości osoby.

## Ćwiczenia w tym dziale

- [CIT-04-LS1 — nslookup](../labs/cit-04-ls1.md)
- [CIT-04-LS2 — Practice POP3 Commands](../labs/cit-04-ls2.md)
- [CIT-04-LS3 — Email Spoofing & Email Headers](../labs/cit-04-ls3.md)
