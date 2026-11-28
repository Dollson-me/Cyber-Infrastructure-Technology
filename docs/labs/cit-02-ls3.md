# CIT-02-LS3 — Valhala Honeypot

[← Laboratoria](index.md) · [Teoria: Honeypots & Deception](../02-honeypots/index.md)

> Ćwiczenie wyłącznie w kontrolowanym środowisku testowym. Wersje oprogramowania i dane logowania są laboratoryjne; nie używaj ich w produkcji.

## Cel i środowisko
Windows 10, Valhala 1.8 (`valhala180-english.zip`), Telnet Client. Konfiguracja lokalnego POP3 i obserwowanie logów.

## Zadanie
1. Skopiuj archiwum do VM, Extract Here. Uruchom aplikację Valhala (w instrukcji pojawia się błędna nazwa `honeypot.txt`, okno firewall wskazuje `honeypot.exe`).
2. Server Config → Options przy POP3 Server → Enable POP3 Service. Ustaw testowy użytkownik `user123`, hasło `password123`; zamknij opcje i Server Config. W opisie kroku hasło ma dodatkowe P, lecz późniejszy test używa `password123` — użyj tej samej wartości po obu stronach.
3. Monitoring → zezwól aplikacji w Windows Firewall jedynie w izolowanej sieci prywatnej testowej, nie publicznej.
4. Programs and Features → Turn Windows features on or off → Telnet Client → OK → poczekaj na instalację → Close. CMD:

```cmd
telnet 127.0.0.1 110
```

```text
USER user123
PASS password123
QUIT
```

5. Porównaj dziennik Valhala: połączenie POP3 z 127.0.0.1, rozłączenie, `USER user123`, `PASSWORD password123`, `User authenticated on POP3 Server`. Zapisz log jako dowód. Testuj tylko własny lokalny honeypot, a po ćwiczeniu zatrzymaj usługę.
