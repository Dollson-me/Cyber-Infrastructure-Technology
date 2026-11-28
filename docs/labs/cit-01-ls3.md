# CIT-01-LS3 — Creating YARA Rules

[← Laboratoria](index.md) · [Teoria: Endpoint Security](../01-endpoint-security/index.md)

> Ćwiczenie wyłącznie w kontrolowanym środowisku testowym. Wersje oprogramowania i dane logowania są laboratoryjne; nie używaj ich w produkcji.

## Cel i wymagania (40–60 min)
Własna sygnatura dla nieszkodliwego programu `HiWorld.exe`; Windows 10, ClamAV, Notepad++, WinRAR, `HiWorld.zip`, `HxDSetup.zip`.

## Zadanie 1 — skan początkowy
1. Skopiuj `HiWorld.zip` do Downloads i wybierz Extract Here.
2. Uruchom PowerShell jako administrator; potwierdź UAC.
3. Przejdź do katalogu ClamAV (wersja demonstracyjna x86) i przeskanuj plik:

```powershell
cd "$env:USERPROFILE\Downloads\clamav-0.102.2-win-x86-portable"
.\clamscan.exe -v "$env:USERPROFILE\Downloads\HiWorld.exe"
```

Wynik: plik nie jest oznaczony jako zainfekowany (0 infected files). `-v` daje verbose output.

## Zadanie 2 — instalacja HxD
1. Skopiuj `HxDSetup.zip` do Downloads, Extract Here.
2. Uruchom HxDSetup, UAC Yes, wybierz English → OK.
3. Next → I accept the agreement → Next; pozostaw katalog docelowy i folder Start Menu, Next.
4. Zaznacz Create a desktop shortcut → Next → Install. W końcowym oknie odznacz View readme i Launch HxD → Finish.

## Zadanie 3 — reguła
1. Uruchom zaufany plik szkoleniowy HiWorld w izolacji. Wyświetla m.in. `Hello Class!` i `Create a YARA rule`. Oba są możliwymi fragmentami sygnatury.
2. Otwórz HxD → File → Open → Downloads → HiWorld.exe. Ctrl+F, wpisz `Create a YARA rule`, Search direction All → OK. Zaznacz odpowiadające bajty hex i skopiuj.
3. Otwórz Notepad++, utwórz regułę:

```yara
rule HiWorld
{
    strings:
        $text_string = "Create a YARA rule"
        $hex_string = { 43 72 65 61 74 65 20 61 20 59 41 52 41 20 72 75 6C 65 }
    condition:
        $text_string or $hex_string
}
```

4. File → Save As, wybierz `Downloads\clamav-0.102.2-win-x86-portable\database\hiworld.yar`. Typ All types, sprawdź, że nie dopisano `.txt`.
5. Powtórz skan. Oczekuj `FOUND` i 1 infected file, ponieważ własna reguła wymusza trafienie. Nie jest to dowód, że program szkoleniowy jest rzeczywistym malware.
6. Na kopii pliku wykonaj skan z `--remove`, który usuwa znaleziony plik. Sprawdź Downloads — kopia powinna zniknąć. W produkcji preferuj kwarantannę i zachowanie dowodu.

```powershell
.\clamscan.exe -v "$env:USERPROFILE\Downloads\HiWorld.exe"
.\clamscan.exe -v "$env:USERPROFILE\Downloads\HiWorld.exe" --remove
```
