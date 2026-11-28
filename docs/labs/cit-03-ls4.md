# CIT-03-LS4 — Bypassing DLP — test widoczności kodowania

[← Laboratoria](index.md) · [Teoria: Data Loss Prevention](../03-data-loss-prevention/index.md)

> Ćwiczenie wyłącznie w kontrolowanym środowisku testowym. Wersje oprogramowania i dane logowania są laboratoryjne; nie używaj ich w produkcji.

## Cel
Zweryfikuj ograniczenia wykrywania wzorców na sztucznym zbiorze `Deployed_Agents.html` w środowisku OpenDLP z poprzedniego laba.

## Zadanie
1. Uruchom OpenDLP i Windows 7. Wykonaj skan kontrolny oryginalnego zbioru laboratoryjnego profilem Win7_share i zachowaj liczbę trafień.
2. Porównaj wyniki dla reprezentacji tekstowej i zakodowanej Base64 sztucznego zbioru. W ćwiczeniu wykorzystano narzędzie Base64 Encode, Notepad oraz ten sam profil OpenDLP. Na kopii sztucznych danych otwórz HTML w przeglądarce, zaznacz jego wyświetlaną treść (Ctrl+A, Ctrl+C), porównaj ją z reprezentacją Base64 w lokalnym narzędziu, zapisz testową reprezentację do kopii pliku w Notepad (Ctrl+S). W konsoli OpenDLP zaloguj się kontem `dlpuser` / `OpenDLP` (dane wyłącznie appliance szkoleniowego). Nie używaj realnych danych ani tego testu do obchodzenia polityki organizacji.
3. W konsoli OpenDLP → Scans → Start New Scan → nazwa `Bypass`, profil `Win7`, ten sam laboratoryjny udział → Start. Po ukończeniu View Scans/Results → Bypass → View Scan Details.
4. Oczekiwany wynik demonstracyjny: 0 findings dla zakodowanej reprezentacji; nie jest to dowód braku danych wrażliwych. Przywróć plik kontrolny, porównaj trafienia. Wniosek defensywny: normalizacja i dekodowanie obsługiwanych formatów, kontrola kanałów, ograniczenia nieprzejrzystych treści oraz analiza kontekstu.
