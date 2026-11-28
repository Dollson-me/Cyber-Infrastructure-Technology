# CIT-04-LS3 — Email Spoofing & Email Headers

[← Laboratoria](index.md) · [Teoria: Mail Security](../04-mail-security/index.md)

> Ćwiczenie wyłącznie w kontrolowanym środowisku testowym. Wersje oprogramowania i dane logowania są laboratoryjne; nie używaj ich w produkcji.

## Cel
Porównanie mechanizmów SPF i wyników analizy nagłówków. Dwie części — zapytania DNS i analiza dwóch wiadomości testowych — obejmują również zadanie Mail Headers.

## Zadanie 1 — DNS
1. Windows 10 → CMD → `nslookup` → `set q=txt` → `seriouseats.com` → `clutchburger.com`. Historyczny wynik: pierwsza domena ma SPF, druga nie.
2. Wejdź w [MXToolbox SuperTool](https://mxtoolbox.com/SuperTool.aspx), wpisz każdą domenę i wybierz SPF Record Lookup. Porównaj wyniki; są zależne od aktualnej konfiguracji DNS.

## Zadanie 2 — środowisko poczty
Użyj własnej skrzynki testowej lub lokalnego serwera SMTP, ewentualnie utwórz konto przez Gmail → Create an account → podaj wymagane dane, potwierdź kod i zaakceptuj warunki. Nie publikuj danych konta ani kodów SMS.

## Zadanie 3 — porównanie wiadomości
Ćwiczenie historyczne porównywało wiadomości z zadeklarowanym nadawcą dwóch domen, jedną z SPF i jedną bez SPF, i klasyfikację w Spam. Odtwórz ten test wyłącznie na własnych domenach testowych lub lokalnym symulatorze SMTP, nie podszywając się pod istniejące firmy. Zapisz dwa nagłówki i statusy SPF/DKIM/DMARC. Oczekiwany efekt: dostawca może oznaczyć wiadomość jako spam lub odrzucić, ale SPF nie jest jedynym czynnikiem.

## Zadanie 4 — analiza nagłówka
1. Gmail → More → Spam → otwórz testowy e-mail → menu trzech kropek → Show original.
2. Zidentyfikuj `Authentication-Results`, wynik SPF i informację o niedozwolonym nadawcy, jeśli występuje. Porównaj `From` i `Return-Path`, a z zaufanej linii `Received` odczytaj IP serwera nadawczego.
3. MXToolbox → SuperTool → IP → Reverse Lookup → Lookup. Porównaj PTR z nazwą hosta. PTR nie jest dowodem tożsamości osoby.
4. Odpowiedź: wynik SPF FAIL/SoftFail i niespójny łańcuch nadawcy stanowią przesłankę do dalszej analizy, a nie automatyczny dowód phishingu.
