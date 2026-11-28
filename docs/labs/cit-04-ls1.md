# CIT-04-LS1 — nslookup

[← Laboratoria](index.md) · [Teoria: Mail Security](../04-mail-security/index.md)

> Ćwiczenie wyłącznie w kontrolowanym środowisku testowym. Wersje oprogramowania i dane logowania są laboratoryjne; nie używaj ich w produkcji.

## Cel (20–30 min)
Zapytania DNS, automatyzacja w CMD, transfer strefy na przeznaczonej do nauki domenie.

## Zadanie 1 — zapytania
1. Windows → CMD. Uruchom tryb interaktywny, zapytaj o Google, przełącz resolver na 1.1.1.1 i odczytaj MX:

```cmd
nslookup
google.com
server 1.1.1.1
set q=mx
google.com
set q=txt
google.com
set q=ns
google.com
set q=soa
google.com
set q=cname
www.akamai.com
exit
```

2. Bonus: użyj `nslookup -type=txt google.com`, `-type=ns`, `-type=soa`, `-type=cname`. MX zwraca hosty i preferencje, TXT tekst, NS serwery strefy, SOA parametry administracyjne, CNAME alias. Wyniki DNS zmieniają się w czasie.

## Zadanie 2 — automatyzacja
W Notepad zapisz plik `dns.bat` (Save as type All Files). `@echo off` wyłącza echo poleceń, `set /p` pobiera tekst, `%domain%` rozwija zmienną, `>>` dopisuje wynik. Uruchom plik, wpisz testową domenę, np. google.com, otwórz `result.txt` w katalogu skryptu.

```bat
@echo off
set /p domain=enter domain to perform recon: 
nslookup -type=txt %domain% >> result.txt
nslookup -type=mx %domain% >> result.txt
nslookup -type=ns %domain% >> result.txt
```

Nie przyjmuj niezaufanego wejścia w takim skrypcie — wymaga walidacji domeny, jeśli ma działać poza ćwiczeniem.

## Zadanie 3 — transfer strefy
Na specjalnie przeznaczonej do ćwiczeń domenie `zonetransfer.me` (wyłącznie jeśli nadal udostępnia publiczny test):

```cmd
nslookup
set q=ns
zonetransfer.me
server nsztm1.digi.ninja
set type=any
ls -d zonetransfer.me
exit
```

`ls -d` to historyczna funkcja interaktywnego Windows nslookup. Jeżeli narzędzie/serwer nie obsługuje jej, odpowiedź będzie błędem lub odmową; nie próbuj obchodzić ograniczeń. Oczekiwany efekt w labie: lista rekordów testowej strefy. W rzeczywistej infrastrukturze AXFR powinien być ograniczony do autoryzowanych sekundarnych serwerów.
