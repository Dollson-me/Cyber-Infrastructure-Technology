# Data classification, kanały wycieku i DLP

[← Dział](index.md) · [Spis wiki](../index.md)

## Dane i klasyfikacja
Dane to informacje zbierane dla ewidencji i analizy; decyzje organizacji zależą od ich integralności i poufności. Data classification polega na kategoryzacji wrażliwości informacji i przewidywaniu wpływu nieautoryzowanego ujawnienia, zmiany lub zniszczenia. Kategorie: public (niewrażliwe), internal (do użytku wewnętrznego), confidential (tylko uprawnieni). Właściciel danych ustala klasyfikację i dostęp (np. wynagrodzenia dla księgowości, nie marketingu). PII (Personally Identifiable Information), treści prawne, dane compliance, cookies, e-maile i IP mogą wymagać ochrony. Model Bell–LaPadula dotyczy poufności; reguły dostępu opierają się na poziomach klasyfikacji (uzupełnienie: no read up/no write down).

## Kanały wycieku
Nadmierne uprawnienia SMB, brak szyfrowania, niepoprawna konfiguracja proxy, on-path, poczta, prywatna chmura (Dropbox), pendrive, drukarka, komunikatory, ruch DNS/ICMP oraz transfer plików SFTP. Malware, zwłaszcza nieznane, może kraść informacje. Środki ochrony: least privilege, segmentacja, szyfrowanie, monitorowanie kanałów, reguły DLP i kontrola urządzeń. Wyciek może być intencjonalny lub nieumyślny.

## Data Loss Prevention
DLP to zestaw zasad i narzędzi do klasyfikacji, wykrywania i blokowania nieautoryzowanego przesyłania danych w spoczynku, ruchu i użyciu. Ułatwia realizację wymagań prywatności i GDPR/RODO. Inspekcja treści szuka stałych tokenów lub wzorców regex; analiza kontekstowa bierze pod uwagę znaczenie, źródło, cel i historię. Polityka łączy reguły dla wybranych kanałów. Host-based DLP kontroluje np. druk, USB, Skype, Outlook; network-based DLP monitoruje ruch i pocztę do zabronionych destynacji. Należy komunikować zakres kontroli pracownikom i respektować ich prywatność. Próg (np. liczba kart i odbiorców w oknie czasowym) ogranicza FP, zamiast alarmować przy każdym pojedynczym trafieniu.

| Block list | Allow list |
|---|---|
| Zezwala domyślnie, blokuje wybrane wyjątki | Blokuje domyślnie, zezwala tylko na wyjątki |
| Prosta, mniej restrykcyjna | Bardziej złożona i rygorystyczna |
| Większa swoboda, mniej ochrony | Większa kontrola, możliwe blokady legalnych procesów |

Zagrożenia dla DLP: zmieniona reprezentacja danych, zaszyfrowane lub skompresowane archiwa, steganografia (ukrycie informacji w obrazie, pliku, wiadomości, wideo). DLP oparte jedynie na wzorcach może nie widzieć treści; stosuj normalizację, klasyfikację przed szyfrowaniem i kontrolę kanałów. Base64 to kodowanie, nie szyfrowanie.

## Ćwiczenia w tym dziale

- [CIT-03-LS1 — Data Leak Use Case](../labs/cit-03-ls1.md)
- [CIT-03-LS2 — Regular Expression (Regex) Practice](../labs/cit-03-ls2.md)
- [CIT-03-LS3 — OpenDLP Installation](../labs/cit-03-ls3.md)
- [CIT-03-LS4 — Bypassing DLP — test widoczności kodowania](../labs/cit-03-ls4.md)
