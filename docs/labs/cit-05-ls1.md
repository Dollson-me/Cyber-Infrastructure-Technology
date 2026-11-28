# CIT-05-LS1 — Environment Setup — pfSense

[← Laboratoria](index.md) · [Teoria: SIEM Introduction](../05-siem-introduction/index.md)

> Ćwiczenie wyłącznie w kontrolowanym środowisku testowym. Wersje oprogramowania i dane logowania są laboratoryjne; nie używaj ich w produkcji.

## Cel i środowisko (20–30 min)
Utworzenie wirtualnego routera/firewalla dla kolejnych laboratoriów SIEM. VirtualBox, ISO `pfSense-CE-2.5.1-RELEASE-amd64.iso` (w instrukcji pojawia się też 2.5.0-RELEASE-p1), dwie karty sieciowe.

## Zadanie 1 — instalacja
1. VirtualBox → New → nazwa pfSense, typ BSD/FreeBSD 64-bit. RAM 1024 MB, nowy dysk → VDI → Dynamically allocated → 16 GB → Create.
2. Settings → Network: Adapter 1 = Bridged Adapter do WAN (w bezpieczniejszym homelabie NAT lub wydzielona sieć zewnętrzna); Adapter 2 = Internal Network o nazwie `VulnCorp Network`. Advanced → Promiscuous Mode = Allow VMs. Nie mostkuj celowo podatnych hostów bezpośrednio do sieci domowej.
3. Uruchom VM; wybierz ikonę katalogu przy dysku startowym → Add → wskaż ISO → Choose → Start.
4. Welcome to pfSense → Enter, zaakceptuj copyright/distribution notice; Install → Enter → Continue with default keymap → Auto (UFS) → OK. Poczekaj na zakończenie.
5. Wyłącz VM, usuń ISO z napędu wirtualnego i uruchom ponownie. Pozostawienie ISO może rozpocząć ponowną instalację.

## Zadanie 2 — LAN/WAN
1. Odczytaj WAN (em0) i LAN (em1). Jeśli podsieci są takie same lub potrzebujesz ujednolicić adresację do kolejnych labów, wybierz menu konsoli `2) Set interface(s) IP address`, interfejs `2` (LAN).
2. IPv4 = `10.0.0.1`; prefix = `24`; upstream gateway dla LAN pozostaw pusty; IPv6 pozostaw pusty. DHCP server on LAN = `y`; zakres `10.0.0.2`–`10.0.0.20`.
3. Revert webConfigurator protocol to HTTP = `n` (zachowaj HTTPS). Enter, sprawdź LAN `10.0.0.1/24` i adres GUI `https://10.0.0.1`.
4. Weryfikacja: WAN ma adres od swojej sieci, LAN oddzielną podsieć, klient w `VulnCorp Network` otrzymuje DHCP i dociera do routera.

Uwaga: w kolejnych instrukcjach statyczne hosty mają maskę /8, podczas gdy tutaj ustawiono /24. Dla spójnego labu stosuj /24 na wszystkich urządzeniach tej sieci; /8 poniżej oznaczono jako historyczny parametr. Unikaj zajmowania adresu z puli DHCP bez rezerwacji.
