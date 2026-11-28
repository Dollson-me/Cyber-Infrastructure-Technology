# ClamAV, YARA, bazy sygnatur i allowlist

[← Dział](index.md) · [Spis wiki](../index.md)

## ClamAV
ClamAV jest wieloplatformowym, otwartym silnikiem antywirusowym, używanym głównie przez CLI. Ma prosty GUI, obsługuje zaplanowane skany, aktualizacje sygnatur i niestandardowe reguły. Ograniczenia omawiane przy starszych wersjach: prędkość, brak wbudowanego host firewalla i ochrony przeglądania, ograniczony GUI; nie zapewnia 100% detekcji.

| Element | Funkcja |
|---|---|
| `clamd.conf` | Konfiguracja demona skanowania |
| `freshclam.conf` | Konfiguracja aktualizacji bazy |
| `clamconf` | Wyświetla konfigurację |
| `freshclam` | Pobiera aktualne bazy sygnatur |
| `clamscan` | Skanuje pliki na żądanie |
| `sigtool` | Tworzy i bada sygnatury |
| `.cvd` | Baza ClamAV (main, daily, bytecode) |
| `.ldb`, `.ldu`, `.idb` | Sygnatury logiczne |
| `.hdb`, `.hsb`, `.hdu`, `.hsu` | Sygnatury hash |
| `.yar`, `.yara` | Reguły YARA |
| `.pdb`, `.gdb`, `.wdb` | PhishSigs: podejrzane URL, skróty URL, zaufane URL |
| `.fp`, `.sfp`, `.ign2` | Wyjątki: MD5, SHA-1/SHA-256, nazwa konkretnej sygnatury |

Tworzenie własnej sygnatury dla kontrolowanego pliku `test.exe`:

```powershell
.\sigtool.exe --md5 C:\Users\johnd\Downloads\test.exe > test.hdb
.\clamscan.exe -d test.hdb test.exe
```

`--md5` tworzy rekord hash/rozmiar/nazwa; `>` przekierowuje wynik do pliku; `-d` wskazuje bazę sygnatur. Body-based signature dopasowuje ciąg bajtów, hash-based signature — skrót; logiczna sygnatura łączy wzorce operatorami AND/OR, dzięki czemu rozpoznaje rodzinę plików przy mniejszej liczbie reguł i FP.

## YARA
YARA opisuje wzorce plików i rodzin malware przy pomocy nazwanych reguł, sekcji `strings` (tekst, hex, regex) i `condition` (warunki logiczne). Przykładowa reguła dla nieszkodliwego pliku szkoleniowego:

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

Hex oznacza system szesnastkowy; oba wzorce przedstawiają ten sam ciąg ASCII. ClamAV w omawianej wersji akceptuje maksymalnie 64 ciągi na regułę, a nie wszystkie funkcje natywnej YARA. Reguła bez nazwy jest niepoprawna. Allowlisting jawnie definiuje zaufane sygnatury; może korygować FP, ale nadużycie wyjątku lub skradziony certyfikat podpisujący może zwiększyć ryzyko. Nie zastępuje kompletnego pakietu ochrony.

## Ćwiczenia w tym dziale

- [CIT-01-LS1 — Bypassing an Antivirus Application — test EICAR](../labs/cit-01-ls1.md)
- [CIT-01-LS2 — ClamAV Portable Installation](../labs/cit-01-ls2.md)
- [CIT-01-LS3 — Creating YARA Rules](../labs/cit-01-ls3.md)
- [CIT-01-LS4 — Create a Whitelist Database — kontrola FP](../labs/cit-01-ls4.md)
