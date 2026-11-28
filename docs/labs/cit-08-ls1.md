# CIT-08-LS1 — Searching Shodan

[← Laboratoria](index.md) · [Teoria: IIoT & ICS](../08-iiot-ics/index.md)

> Ćwiczenie wyłącznie w kontrolowanym środowisku testowym. Wersje oprogramowania i dane logowania są laboratoryjne; nie używaj ich w produkcji.

## Cel (10–15 min)
Poznanie wyników wyszukiwarki urządzeń i ocena ryzyka ekspozycji IoT/ICS. Analizuj wyłącznie publicznie indeksowane metadane; nie próbuj logowania ani łączenia się z cudzymi urządzeniami.

## Zadanie
1. Otwórz [Shodan](https://shodan.io) → Sign Up Now → Register → wypełnij formularz → Create → potwierdź konto w e-mailu → Home.
2. Przećwicz przeglądanie wyników w kontekście własnej organizacji: filtr `org:"<OWN_ORG>"` lub `net:<OWN_PUBLIC_CIDR>`. W ćwiczeniu omawiano wyniki wyszukiwania PLC w Szanghaju, RTU w Niemczech i MQTT na TCP 8883; nie należy traktować przypadkowych publicznych hostów jako celów testu.
3. W rekordzie własnego urządzenia sprawdź otwarte porty, protokół, wersje, moduł, usługi, CVE, organizację, ASN i datę skanu. Informacja z bannera może być nieaktualna.
4. Pytanie: skutki kompromitacji PLC? Odpowiedź: nieprawidłowe sterowanie maszynami, uszkodzenia fizyczne, przestoje. Przykłady historyczne: Stuxnet i incydent w niemieckiej hucie (raport z 2014 r.; na zajęciach podano 2015).
5. Pytanie: skutki kompromitacji RTU? Odpowiedź: utrata kontroli i telemetrii z odległego obiektu, możliwe szkody i opóźnienie reakcji ze względu na dostęp do lokalizacji.
6. MQTT 8883 służy do szyfrowanej komunikacji IoT; samo otwarcie portu nie dowodzi podatności. Udokumentuj ekspozycję i rekomenduj ograniczenie publicznego dostępu, TLS, uwierzytelnianie i segmentację.
