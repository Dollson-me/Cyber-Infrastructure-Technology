# CIT-03-LS2 — Regular Expression (Regex) Practice

[← Laboratoria](index.md) · [Teoria: Data Loss Prevention](../03-data-loss-prevention/index.md)

> Ćwiczenie wyłącznie w kontrolowanym środowisku testowym. Wersje oprogramowania i dane logowania są laboratoryjne; nie używaj ich w produkcji.

## Cel (20–30 min)
Ekstrakcja syntetycznych danych z `Deployed_Agents.html`, przeglądarka, Notepad i [Regex101](https://regex101.com/). Nie umieszczaj rzeczywistych danych osobowych/kart w publicznym edytorze.

## Zadanie
1. Kliknij plik prawym → Open with → Choose another app → More apps → Notepad → OK.
2. Ctrl+A, Ctrl+C. W Regex101 wklej do TEST STRING. Ustaw tryb wielowierszowy `m` (i globalny `g`, jeśli potrzebny).
3. Kolejno wpisuj wzorce w REGULAR EXPRESSION i wyjaśnij każdy element:

| Dane | Wzorzec |
|---|---|
| Linie zawierające cyfry i separatory (przykład z ćwiczenia) | `^[\d{16,16} -]+$` |
| Nazwy/kraje/stany rozpoczynające się A, M, H, F | `^[AMHF].*$` |
| Telefony zaczynające się od nawiasu z numerem | `^\(\d+\).*$` |
| AMEX 34/37, 15 cyfr | `^3[47]\d{13}$` |
| Visa, wariant 13 lub 16 cyfr | `^4[0-9]{12}(\d{3})?$` |
| E-mail (uproszczony) | `^[\w._-]+@[\w._-]+\.[\w]{2,}$` |

`^` i `$` kotwiczą granice linii; klasa `[AMHF]` oznacza jeden z wymienionych znaków; `.*` dopasowuje resztę; `\(` i `\)` są literalnymi nawiasami; `\d+` dopasowuje co najmniej jedną cyfrę. AMEX: `3` + `[47]` + 13 cyfr; Visa: `4` + 12 cyfr + opcjonalne 3. E-mail: ciąg znaków słowa, kropki, podkreślenia lub łącznika, `@`, domena, literalna kropka i minimum 2 znaki końcówki. Nie jest to pełna walidacja e-mail.

Pierwszy wzorzec nie gwarantuje dokładnie 16 cyfr, bo `{16,16}` znajduje się wewnątrz klasy. Poprawiona alternatywa dla 16 cyfr z opcjonalnymi separatorami:

```regex
^\d(?:[ -]?\d){15}$
```

Dopasowanie długości/numeru nie potwierdza ważności karty (np. potrzebna kontrola Luhna). Oczekiwany rezultat: każda kategoria zostaje wyodrębniona jako dopasowania, a objaśnienie rozróżnia kotwice, grupy, klasy i kwantyfikatory.
