# CIT-03-LS3 — OpenDLP Installation

[← Laboratoria](index.md) · [Teoria: Data Loss Prevention](../03-data-loss-prevention/index.md)

> Ćwiczenie wyłącznie w kontrolowanym środowisku testowym. Wersje oprogramowania i dane logowania są laboratoryjne; nie używaj ich w produkcji.

## Cel i wymagania (50–70 min)
VirtualBox, Windows 7 x64, OpenDLP 0.5.1 VM, `OpenDLP.rar`, `Deployed_Agents.html`, `sc.exe`, `WinSCP-5.17.5-Setup.exe`, `client.p12`. Stare systemy uruchamiaj w odizolowanym laboratorium, bez Internetu.

## Zadanie 1 — Guest Additions
1. Uruchom VM Windows 7, Devices → Insert Guest Additions CD image. File Explorer → Computer → CD Drive (D:) VirtualBox Guest Additions.
2. Uruchom VBoxWindowsAdditions, potwierdź UAC, Next, pozostaw domyślną lokalizację → Next → Install; zaakceptuj instalację sterowników urządzeń.
3. Reboot now → Finish. Po restarcie Devices → Drag and Drop → Bidirectional (wyłącznie na czas kontrolowanego przenoszenia plików). Jeżeli nie działa, sprawdź Shared Clipboard/Guest Additions.

## Zadanie 2 — OpenDLP i sieć
1. Na hoście rozpakuj `OpenDLP.rar` → OpenDLP → Files → otwórz `OpenDLP-0.5.1-VM.ova`. Wyłącz USB controller w kreatorze, Import.
2. VirtualBox → Tools → Preferences → Network → utwórz NAT Network. Przypisz ją w Settings → Network obu VM (Windows 7 i OpenDLP). Izoluj ją od sieci rzeczywistych.
3. Uruchom OpenDLP, login/hasło `opendlp`/`opendlp`. Sprawdź nazwę interfejsu; w przykładzie po imporcie `eth1` nie ma adresu.

```bash
ip addr
sudo nano /etc/network/interfaces
# W pliku dopasuj nazwę do wykrytego interfejsu, np.:
# auto eth1
# iface eth1 inet dhcp
sudo ifdown -a && sudo ifup -a
ip addr
```

W nano zapisz Ctrl+O → Enter → Ctrl+X. Uruchom Windows 7, CMD:

```cmd
ping <OPENDLP_IP>
ipconfig
hostname
```

Przykładowy OpenDLP IP 10.0.2.4, host Windows `JOHN-PC`. Na OpenDLP:

```bash
sudo nano /etc/hosts
# Dodaj wiersz z rzeczywistym IP Windows i nazwą hosta (dużymi literami), np.:
# <WINDOWS_IP> JOHN-PC
```

4. Przenieś `WinSCP-5.17.5-Setup.exe` i `sc.exe` na Windows 7. Instalator → Install for all users → Yes → Accept → Typical installation → Commander → Next → Install → Launch WinSCP → Finish.
5. WinSCP → New Site: SCP, host = IP OpenDLP, port 22, login/hasło opendlp. Zweryfikuj klucz serwera i zaakceptuj tylko własną VM. W prawym panelu przejdź do `/var/www/OpenDLP/bin/`; prześlij dostarczony `sc.exe` → OK.

## Zadanie 3 — certyfikat, profil, skan
1. Przenieś `client.p12` na Windows, dwuklik → Certificate Import Wizard → Next → File to Import Next → pozostaw hasło puste → Automatically select certificate store → Next → Finish → OK.
2. Internet Explorer → `https://<OPENDLP_IP>/OpenDLP/index.html`. W izolowanej VM potwierdź certyfikat laboratoryjny (sprawdź fingerprint); nie ignoruj błędów TLS na prawdziwych stronach. Użyj danych uwierzytelnienia appliance.
3. Profiles → Create New Profile. Nazwa `Win7`, scan type `Windows Share` (`win_share`), użytkownik i hasło własnego konta Windows, Domain/Workgroup `WORKGROUP`. Przykładowe Memory Limit 10%, Mask Sensitive Data Yes, Scan directories everything, ignorowane rozszerzenia według domyślnej listy. Zaznacz AMEX, Credit_Card_Track_1, Credit_Card_Track_2, Credit_Card_Track_Data, Mastercard i Visa; Concurrent deployments = 2, Log Verbosity = 1 → Submit.
4. Umieść `Deployed_Agents.html` w Downloads Windows. Folder Downloads → Properties → Sharing → Share. Użytkownik laboratoryjny musi mieć Owner permissions → Share → Done. Zanotuj UNC, np. `\\JOHN-PC\Users\john\Downloads`.
5. OpenDLP → Scans → Start New Scan; Scan name `Win7_share`, Profile `Win7 (Win_Share)`, Systems to scan = UNC → Start. Nie zamykaj okna podczas uruchamiania skanerów.
6. Po zakończeniu View Scans/Results → wybierz Win7_share → View Scan Details → wybierz host → View Results. Raport pokazuje znalezione wzorce kart (AMEX, Mastercard, Visa itd.), ścieżkę pliku i offset. Przykładowo 3 pliki, 21 206 bajtów, 92 findings/valid findings i 0 FP; wynik może się różnić z zawartością folderu.
7. Sprawdź trafienia i usuń udostępnienie po wykonaniu testu.
