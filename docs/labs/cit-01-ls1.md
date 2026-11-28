# CIT-01-LS1 — Bypassing an Antivirus Application — test EICAR

[← Laboratoria](index.md) · [Teoria: Endpoint Security](../01-endpoint-security/index.md)

> Ćwiczenie wyłącznie w kontrolowanym środowisku testowym. Wersje oprogramowania i dane logowania są laboratoryjne; nie używaj ich w produkcji.

## Cel i środowisko (40–60 min)
Porównanie widoczności nieszkodliwego standardowego pliku testowego EICAR w skanerach wielosilnikowych oraz ograniczeń inspekcji archiwów. VirtualBox, Windows 10, ChromeSetup.exe, WinRAR 5.91 (`winrar-x64-591.exe`), `eicar.com`, `eicar_com.zip`, `eicarcom2.zip`.

## Zadanie 1 — przygotowanie Windows
1. Utwórz świeżą VM Windows 10 i zainstaluj Guest Additions.
2. Wykonaj snapshot. Używaj wyłącznie EICAR, nie prawdziwego malware. Nie osłabiaj ochrony hosta ani nie podłączaj niezabezpieczonej maszyny do sieci produkcyjnej. Historyczne środowisko przewidywało wyłączenie automatycznych aktualizacji i ochrony Defendera; nie są one konieczne do poznania ograniczeń skanera. Zamiast tego zachowaj ochronę i zbadaj alerty/kwarantannę.

## Zadanie 2 — identyfikacja pliku
1. Zainstaluj przeglądarkę Chrome z zaufanego instalatora; potwierdź UAC, jeżeli jest wymagane.
2. Otwórz [EICAR](https://www.eicar.org/?page_id=3950). Wybierz standardowy plik testowy `eicar_com.zip`. Jeżeli ochrona zablokuje pobranie, zanotuj to jako pozytywny wynik ochrony.
3. W VirusTotal → File → Choose file sprawdź wyłącznie publiczny plik testowy lub jego istniejący raport. Historyczny wynik: 57 silników oznaczyło plik.

## Zadanie 3 — inspekcja archiwum
Porównaj wynik raportu dla dostępnego do inspekcji pliku EICAR i raportu dla chronionego hasłem archiwum testowego. W doświadczeniu archiwum było tworzone w WinRAR; wynik raportu dla niego wyniósł 0 detekcji. Nie oznacza to nieszkodliwości zawartości — silnik mógł nie mieć możliwości jej odczytu. Wniosek: polityka ochrony powinna przewidywać skanowanie po rozpakowaniu, ograniczenia nieprzejrzystych załączników i analizę behawioralną. Nie stosuj procedury do ukrywania realnego malware. Przywróć snapshot po teście.
