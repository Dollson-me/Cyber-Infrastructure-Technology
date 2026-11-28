# CIT-07-L4 — Creating a Playbook (ćwiczenie uzupełniające)

[← Laboratoria](index.md) · [SOAR](../07-siem-soar/soar.md)

## Cel
Utworzenie playbooka uzupełniającego dane incydentu. Pełna instrukcja tego ćwiczenia nie jest dostępna w zestawie. Poniżej przykład oparty na scenariuszu 10 nieudanych logowań.

1. W Cortex XSOAR otwórz Playbooks → + New Playbook. Nazwij proces, określ dane wejściowe: konto, liczbę błędów, historię i czas.
2. Utwórz zadanie warunkowe sprawdzające 10 nieudanych prób logowania. Po przekroczeniu progu wyślij testowy e-mail z pytaniem o reset hasła; analiza odpowiedzi wymaga integracji SMTP i POP3/Exchange.
3. Jeżeli użytkownik potwierdzi reset, proces przewiduje wygaśnięcie hasła w AD; dla powtarzających się incydentów powyżej ustalonego progu — możliwość dezaktywacji konta przez API. Jeżeli pierwszy incydent i brak potwierdzenia, przykład przewiduje dezaktywację i e-mail z prośbą o kontakt z IT.
4. Przekaż raport do kierownika IT przez syslog; przypisz zadania odpowiednim rolom. W realnej organizacji blokady, reset hasła i inne operacje o dużym wpływie wymagają zweryfikowania tożsamości i zatwierdzenia przez uprawnionego analityka.
5. W testowym playbooku użyj atrap akcji AD, przetestuj każdą gałąź bez wpływu na rzeczywiste konta. Sprawdź log wykonania i dane w karcie incydentu. Krytyczne przypadki obsługuje odpowiedni specjalista, nie bezwarunkowa automatyzacja.

```mermaid
flowchart TD
  A[10 nieudanych logowan] --> B[Weryfikacja incydentu i historii]
  B --> C[Powiadomienie uzytkownika i IT]
  C --> D{Potwierdzenie resetu?}
  D -->|Tak| E[Zatwierdzony reset w AD]
  D -->|Nie| F[Ocena ryzyka i eskalacja]
  F --> G[Zatwierdzona izolacja lub blokada]
  E --> H[Raport i zamkniecie]
  G --> H
```
