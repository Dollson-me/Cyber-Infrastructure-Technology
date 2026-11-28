# Firmware — analiza statyczna i emulacja

[← Dział](index.md) · [Spis wiki](../index.md)

Firmware to półtrwałe oprogramowanie sprzętowe przechowywane np. w dedykowanej pamięci flash, zawierające instrukcje sterowania komponentami i komunikacji między nimi. Aktualizacja może dodawać funkcje, poprawiać wydajność i bezpieczeństwo; aktualizacje bywają rzadsze niż w aplikacjach.

| Narzędzie | Funkcja |
|---|---|
| `dd` | Kopiowanie i konwersja danych blokowych |
| `hexdump` | Wyświetla zawartość binarną w hex |
| `strings` | Wydobywa czytelne ciągi z pliku binarnego |
| `binwalk` | Identyfikuje struktury, kompresję i osadzone pliki firmware, pozwala badać entropię i rozpakować obraz |
| QEMU | Emulator maszyn i wirtualizator open-source, w tym ARM, MIPS i PPC |

W statycznej analizie firmware identyfikuje się format obrazu, kompresję, architekturę, system plików i konfiguracje. W emulacji testuje się jego zachowanie w kontrolowanej maszynie. Wysoka entropia może oznaczać kompresję lub szyfrowanie; sama nie dowodzi malware. Szczegółowa konfiguracja QEMU dla obrazu OpenWrt znajduje się w [CIT-08-LS4](../labs/cit-08-ls4.md).

## Ćwiczenia w tym dziale

- [CIT-08-LS1 — Searching Shodan](../labs/cit-08-ls1.md)
- [CIT-08-LS2 — Mirai Botnet Research](../labs/cit-08-ls2.md)
- [CIT-08-LS3 — Stuxnet Worm Research](../labs/cit-08-ls3.md)
- [CIT-08-LS4 — Analyzing Firmware](../labs/cit-08-ls4.md)
