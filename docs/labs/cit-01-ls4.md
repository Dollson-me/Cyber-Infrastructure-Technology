# CIT-01-LS4 — Create a Whitelist Database — kontrola FP

[← Laboratoria](index.md) · [Teoria: Endpoint Security](../01-endpoint-security/index.md)

> Ćwiczenie wyłącznie w kontrolowanym środowisku testowym. Wersje oprogramowania i dane logowania są laboratoryjne; nie używaj ich w produkcji.

## Cel i wymagania (20–30 min)
Sprawdzenie, jak kontrolowany wyjątek od sygnatury wpływa na raportowanie nieszkodliwego EICAR. ClamAV, Notepad++, Windows 10. Użyj wyłącznie pliku testowego i lokalnej bazy laboratoryjnej.

## Zadanie
1. Sprawdź, czy `eicar.com` znajduje się w Downloads, używając tylko legalnego standardowego pliku testowego EICAR.
2. Uruchom PowerShell jako administrator i przejdź do katalogu ClamAV. Przeskanuj plik i zanotuj początkowy wynik `FOUND`.
3. Oblicz sygnaturę MD5, porównaj format rekordu hash:rozmiar:nazwa.

```powershell
cd "$env:USERPROFILE\Downloads\clamav-0.102.2-win-x86-portable"
.\clamscan.exe -v ..\eicar.com
.\sigtool.exe --md5 ..\eicar.com
```

4. W ćwiczeniu rekord testowego EICAR został zapisany jako `eicar.fp` w `database`, a ponowny skan wykazał brak trafienia. To demonstracja skutku wyjątku, nie sposób uznawania realnego malware za zaufane. Własne wyjątki powinny być ograniczone, zatwierdzone i audytowane; usuń testowy wyjątek po ćwiczeniu i potwierdź ponowne wykrycie EICAR. Rozszerzenia `.fp`, `.sfp`, `.ign2` opisano w teorii.
