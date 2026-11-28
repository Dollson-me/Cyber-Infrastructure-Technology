# CIT-04-LS2 — Practice POP3 Commands

[← Laboratoria](index.md) · [Teoria: Mail Security](../04-mail-security/index.md)

> Ćwiczenie wyłącznie w kontrolowanym środowisku testowym. Wersje oprogramowania i dane logowania są laboratoryjne; nie używaj ich w produkcji.

## Cel (20–30 min)
Połączenie z lokalnym serwerem POP3, odczyt testowych wiadomości, odnalezienie nowego hasła. VirtualBox, Windows 10, `Pop3Zone.zip`/OVA.

## Zadanie
1. Rozpakuj Pop3Zone.zip. Otwórz OVA → wyłącz USB controller → Import. Settings → Network → wybierz sieć umożliwiającą komunikację wyłącznie z własną testową VM (historyczne ustawienie Bridged Adapter; izolowany host-only jest bezpieczniejszy). USB → Enable USB Controller → USB 1.1, jeśli wymagane przez obraz.
2. Włącz Pop3Zone, odczytaj IP z konsoli (przykład 192.168.1.18). W Windows włącz Telnet Client przez Turn Windows features on or off. Uruchom CMD.

```cmd
telnet 192.168.1.18 110
```

```text
USER johnd
PASS scoobydoo2
LIST
RETR 1
RETR 2
QUIT
```

3. `+OK` oznacza powodzenie polecenia; LIST wyświetla numery/rozmiary. Pierwsza wiadomość (584 oktety) zawiera nowe hasło, druga (1280 oktetów) informację o planowanym przyjęciu. Nie używaj DELE, jeżeli zadanie nie wymaga usuwania poczty. Port 110 jest nieszyfrowany; nie wykorzystuj realnych haseł.

## Wynik
Wiadomość 1, temat `URGENT! Security EVENT!`, nadawca `admin@bigCorp.net`, opisuje incydent poprzedniej nocy i zmianę wszystkich haseł. Nowe hasło testowe: `<3 GermanSheperd <3`. Nadawca prosi o jak najszybszą zmianę hasła. Wiadomość 2 dotyczy przyjęcia, nie zmiany hasła. Zwróć uwagę, że przesyłanie haseł otwartym tekstem w poczcie jest niebezpieczne.
