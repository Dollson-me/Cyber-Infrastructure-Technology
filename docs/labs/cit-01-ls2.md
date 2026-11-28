# CIT-01-LS2 — ClamAV Portable Installation

[← Laboratoria](index.md) · [Teoria: Endpoint Security](../01-endpoint-security/index.md)

> Ćwiczenie wyłącznie w kontrolowanym środowisku testowym. Wersje oprogramowania i dane logowania są laboratoryjne; nie używaj ich w produkcji.

## Cel i środowisko (20–30 min)
Windows 10 w VirtualBox, ClamAV Portable (`clamav-<version>-win-x64-portable.zip`), Notepad++ (`npp.7.8.4.Installer.exe`). W ćwiczeniu użyto 0.102.1/0.102.2, a 0.104.0 było stabilne w 2021 r. Wybierz wspieraną wersję zgodną z bieżącą bazą sygnatur.

## Zadanie — aktualizacja bazy sygnatur
1. Pobierz pakiet ClamAV z [downloads](https://www.clamav.net/downloads#otherversions). Skopiuj ZIP do `Downloads`, kliknij prawym → Extract files → OK. Otwórz wyodrębniony katalog.
2. W `conf_examples` znajdź `clamd.conf.sample` i `freshclam.conf.sample`, skopiuj/przenieś je do głównego katalogu ClamAV. Usuń rozszerzenie `.sample`, aby powstały `clamd.conf` oraz `freshclam.conf` (włącz widoczność rozszerzeń w Explorerze).
3. W Notepad++ otwórz oba pliki. Zakomentuj dyrektywę `Example` znakiem `#` (`#Example`), zapisz. To pozwala zastosować przykładową konfigurację jako rzeczywistą.
4. Wyszukaj PowerShell → Run as administrator, potwierdź UAC. Przejdź do katalogu i uruchom aktualizację:

```powershell
cd "$env:USERPROFILE\Downloads\clamav-0.102.1-win-x64-portable"
.\freshclam.exe
.\freshclam.exe
```

Dostosuj nazwę katalogu do pobranej wersji. Drugi przebieg potwierdza aktualność `daily.cvd`, `main.cvd`, `bytecode.cvd` (lub odpowiadających im plików CLD). Ostrzeżenie o starej wersji wymaga aktualizacji silnika, nie ignorowania. `clamconf` pozwala wyświetlić ustawienia. Wynik zaliczenia: obie konfiguracje istnieją, FreshClam kończy się powodzeniem, bazy są aktualne.
