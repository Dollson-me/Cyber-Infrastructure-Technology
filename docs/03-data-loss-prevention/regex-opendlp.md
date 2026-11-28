# Regex i OpenDLP

[← Dział](index.md) · [Spis wiki](../index.md)

## Regular expressions
Regex (wyrażenie regularne) to opis wzorca ciągu znaków używany do wyszukiwania, walidacji, zamiany i ekstrakcji danych. Stosowany przez DLP, grep, narzędzia parsujące (np. PowerGrep) i filtry poczty. Wzorce mogą wykrywać e-maile, karty, numery identyfikacyjne i własne słowniki.

| Symbol | Znaczenie |
|---|---|
| `[ ]` | Klasa znaków |
| `-` | Zakres, np. `[0-9]` |
| `+` | Co najmniej jedno wystąpienie |
| `*` | Zero lub więcej |
| `?` | Zero lub jedno |
| `\|` | Alternatywa OR |
| `\` | Escape |
| `\d`, `\D` | Cyfra, znak niebędący cyfrą |
| `.` | Dowolny znak (zależnie od trybu, zwykle poza newline) |
| `^`, `$` | Początek i koniec linii/tekstu |
| `{n,m}` | Od n do m wystąpień |

```regex
\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}
```

Wzorzec wykrywa strukturę IPv4, ale akceptuje np. 826 jako oktet, więc nie waliduje zakresu 0–255. `\.` dopasowuje dosłowną kropkę. Więcej przykładów i objaśnień w [CIT-03-LS2](../labs/cit-03-ls2.md).

## OpenDLP
OpenDLP jest bezpłatnym, open-source, wieloplatformowym narzędziem centralnie zarządzającym wykrywaniem danych w spoczynku. Może skanować wiele hostów równocześnie w trybie agentowym i agentless. Appliance 0.5.1 wykorzystuje stare Ubuntu 11.04; nie wystawiaj go do Internetu. Tryb agentowy instaluje komponent na końcówce, tryb agentless może badać udziały, systemy plików i bazy. Reguły regex i tokeny opisują dane; profile określają cele, uprawnienia, zakres i liczbę równoległych operacji. Kontroluj wynik skanowania i dobierz reguły do rzeczywistej klasyfikacji danych. OpenDLP 0.5.1 nie jest pełnym współczesnym systemem blokowania ruchu w czasie rzeczywistym.

## Funkcje OpenDLP
Panel WWW zarządza profilami, uruchamianiem skanów, wynikami i eksportem XML. Agent Windows może pracować jako usługa z niskim priorytetem, kontynuować skan po restarcie i być wdrażany oraz usuwany zdalnie przez SMB w zarządzanym środowisku. Dostępne są operacje pause, resume, stop, monitorowanie przebiegu, PCRE, skanowanie wielu systemów i walidacja potencjalnych numerów kart. Tryby bezagentowe obejmują udziały, systemy plików i bazy. Historyczny agent napisano w C, bez zależności od .NET; istniała również integracja z Metasploit. To narzędzie historyczne, nie rekomendacja dla produkcji.

## Ćwiczenia w tym dziale

- [CIT-03-LS1 — Data Leak Use Case](../labs/cit-03-ls1.md)
- [CIT-03-LS2 — Regular Expression (Regex) Practice](../labs/cit-03-ls2.md)
- [CIT-03-LS3 — OpenDLP Installation](../labs/cit-03-ls3.md)
- [CIT-03-LS4 — Bypassing DLP — test widoczności kodowania](../labs/cit-03-ls4.md)
