# CIT-08-LS4 — Analyzing Firmware

[← Laboratoria](index.md) · [Teoria: IIoT & ICS](../08-iiot-ics/index.md)

> Ćwiczenie wyłącznie w kontrolowanym środowisku testowym. Wersje oprogramowania i dane logowania są laboratoryjne; nie używaj ich w produkcji.

## Cel i środowisko
Ubuntu, pfSense, QEMU, Binwalk, obraz `openwrt-18.06.1-armvirt-32-zImage-initramfs`. Analiza statyczna i emulacja ARM w izolowanej VM. Nie uruchamiaj niezaufanych obrazów na hoście.

## Zadanie 1 — środowisko
1. Uruchom pfSense i Ubuntu. Na pulpicie utwórz `Firmware_Forensics`, skopiuj obraz firmware.
2. Activities → Terminal. Pakiety z ćwiczenia (w nowszym systemie niektóre nazwy mogą być zastąpione innymi):

```bash
sudo apt install qemu -y
sudo apt install qemu-system -y
sudo apt install qemu-system-arm -y
sudo apt install qemu-system-common -y
sudo apt install qemu-system-mips -y
sudo apt install qemu-system-ppc -y
sudo apt install qemu-user -y
sudo apt install qemu-user-static -y
sudo apt install qemu-utils -y
sudo apt install binwalk -y
```

`qemu-system-*` emuluje całe maszyny poszczególnych architektur; `qemu-user` emuluje procesy użytkownika; `qemu-user-static` zawiera statyczne binaria; `qemu-utils` narzędzia obrazów dyskowych.

## Zadanie 2 — analiza

```bash
cd ~/Desktop/Firmware_Forensics/
binwalk openwrt-18.06.1-armvirt-32-zImage-initramfs
binwalk -E openwrt-18.06.1-armvirt-32-zImage-initramfs
binwalk -E /bin/ls
strings -n 10 openwrt-18.06.1-armvirt-32-zImage-initramfs
strings /bin/ls
```

1. Binwalk wskazuje obraz jądra Linux oraz osadzone struktury; entropia (`-E`) rośnie w obszarach skompresowanych, m.in. około offsetu 0x4000 (0,988647), w porównaniu z `ls`. W `strings` obrazu widać komunikaty `Uncompressing Linux`, `done, booting the kernel`, błędy XZ oraz ciągi losowo wyglądających znaków. W `ls` widoczne m.in. ścieżka dynamicznego linkera i nazwy funkcji. `-n 10` ustala minimalną długość ciągu.
2. Odpowiedź na pytanie o kompresję: wysokie wartości entropii i wyniki strings sugerują kompresję/szyfrowanie; komunikaty XZ wspierają wniosek o kompresji, nie dowodzą szyfrowania.
3. Rozpakuj kontrolowany obraz i obejrzyj system plików. W starszym Binwalk `-M` oznacza rekursję (w opisie mylnie `-m`), `-e` ekstrakcję:

```bash
# W środowisku testowym, z ograniczonymi uprawnieniami:
binwalk -Me openwrt-18.06.1-armvirt-32-zImage-initramfs
cd _openwrt-18.06.1-armvirt-32-zImage-initramfs.extracted/_3D5C.extracted/
ls
```

W ćwiczeniu użyto `sudo binwalk -Me`; nie uruchamiaj ekstraktorów obcych danych jako root, jeśli nie jest to konieczne. Ścieżka `_3D5C.extracted` wynika z offsetu w tym konkretnym obrazie.

## Zadanie 3 — emulacja i zabezpieczenie urządzenia
1. Wróć do katalogu i uruchom QEMU. W przykładzie nazwano obraz `arm_image` — podstaw jego rzeczywistą nazwę. Ogranicz port forward do loopback zamiast wszystkich interfejsów.

```bash
cd ~/Desktop/Firmware_Forensics/
qemu-system-arm -M virt-2.9 \
  -kernel openwrt-18.06.1-armvirt-32-zImage-initramfs \
  -no-reboot -nographic \
  -netdev user,id=net1,hostfwd=tcp:127.0.0.1:8080-:80 \
  -device virtio-net-pci,netdev=net1 \
  -append 'root=/dev/vda'
```

`-M` wybiera model maszyny, `-kernel` plik jądra, `-no-reboot` nie restartuje go po reboocie, `-nographic` konsola tekstowa, `-netdev user` emulowany NAT, `hostfwd` przekierowuje 8080 hosta na 80 gościa, `-device` definiuje wirtualny NIC, `-append` parametry jądra. Pierwotne polecenie miało dodatkowy `-device virtio-net-pci` bez przypisania backendu; uproszczono do jednego NIC.

2. Poczekaj około minuty, Enter. Sprawdź sieć (`ip a`), adres gościa przykładowo 10.0.2.15/24. Sprawdź `/etc/shadow` w kontrolowanej emulacji; pusty hash root oznacza brak hasła. Nie publikuj prawdziwych hashy.

3. Otwórz `http://localhost:8080` — firewall może blokować dostęp. W ćwiczeniu czasowo zatrzymano firewall w emulatorze poleceniem `/etc/init.d/firewall stop`. Jeżeli odtwarzasz historyczny lab, wykonuj to wyłącznie przy izolacji i przekierowaniu na loopback; bezpieczniej dopuścić tylko ruch zarządzający z hosta.

4. LuCI → Login → root, hasło puste w świeżym obrazie → Go to password configuration. Ustaw nowe mocne hasło, potwierdź, pozostaw SSH według ustawień labu → Save & Apply, poczekaj do 30 sekund. W konsoli można też użyć `passwd`.

5. `cat /etc/shadow` — sprawdź, że hash dla root nie jest pusty. Ponownie włącz firewall, usuń przekierowanie i zatrzymaj emulator po teście. Cel: wykrycie niezabezpieczonego domyślnego obrazu i hardening, nie uzyskanie dostępu do realnego urządzenia.
