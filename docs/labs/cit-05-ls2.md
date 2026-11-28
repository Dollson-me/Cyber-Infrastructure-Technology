# CIT-05-LS2 — Snort Installation & Configuration

[← Laboratoria](index.md) · [Teoria: SIEM Introduction](../05-siem-introduction/index.md)

> Ćwiczenie wyłącznie w kontrolowanym środowisku testowym. Wersje oprogramowania i dane logowania są laboratoryjne; nie używaj ich w produkcji.

## Cel
Konfiguracja pfSense i Snort IDS, utworzenie własnej reguły ICMP, weryfikacja zdarzeń. Windows 10, przeglądarka, pfSense z poprzedniego laba, konto Snort.

## Zadanie 1 — konfiguracja pfSense
1. Uruchom pfSense. Windows 10 → Settings → Network → Internal Network `VulnCorp Network`, Advanced → Allow VMs.
2. CMD:

```cmd
ipconfig
ping 8.8.8.8
```

Jeżeli DHCP nie działa, zweryfikuj konfigurację LAN w CIT-05-LS1. W przeglądarce otwórz `https://10.0.0.1`. Potwierdź wyłącznie znany certyfikat labu. Zaloguj się standardowym kontem pierwszego uruchomienia pfSense (admin/pfsense, jeśli obraz używa domyślnego hasła).
3. Setup Wizard → Welcome Next → Netgate Support Next → General Information: hostname pfSense, domain localdomain, Primary DNS 8.8.8.8 → Next. Ustaw strefę czasową i NTP → Next; WAN Interface Configuration → Next; LAN Interface Configuration → Next. Nowe hasło admin `Aa123456!` (tylko lab) → Next → Reload → Finish. Zaakceptuj copyright, zamknij dodatkowe okna.

## Zadanie 2 — instalacja Snort
1. System → Package Manager → Available Packages → wyszukaj `snort` → Install → Confirm.
2. Poczekaj na `pfSense-pkg-snort installation successfully completed`. Uwaga konfiguracji: LRO może wpływać na reassembly, sprawdź ustawienia offload w przypadku problemów.

## Zadanie 3 — reguły i alerty
1. [Snort sign up](https://www.snort.org/users/sign_up) → wypełnij formularz, potwierdź konto przez e-mail → Sign in → konto użytkownika → skopiuj OinkCode (klucz pobierania reguł; nie publikuj go).
2. pfSense → Services → Snort → Interfaces → Add. Enable interface, Interface LAN (em1), Description LAN Interface. Alert Settings → Send Alerts to System Log → Save.
3. Global Settings: Enable Snort VRT, wklej OinkCode; Enable Snort GPLv2, Enable ET Open → Save. Updates → Update Rules, poczekaj na Success.
4. Interfaces → edytuj LAN (ołówek) → LAN Categories: włącz wymagane kategorie reguł (m.in. web-misc i web-php w przykładzie), Save. Nie włączaj wszystkich bez oceny wpływu. Wróć do Snort Interfaces → Start (monitoring); sprawdź stan. Blocking mode jest wyłączony w przykładzie IDS.
5. LAN Rules → Category Selection `custom.rules`. Dodaj regułę:

```snort
alert icmp any any -> any any (msg:"ICMP Detected"; sid:1000005; rev:1;)
```

Uzupełniono końcowe średniki i `rev`, aby zapis był poprawną regułą. `alert` tworzy zdarzenie, `icmp` wybiera protokół, `any any` oznacza dowolne adresy/porty (ICMP nie używa portów transportowych), `->` kierunek, `msg` tekst, `sid` identyfikator reguły. Save/Apply, w razie potrzeby restart Snort na LAN.
6. Windows CMD:

```cmd
ping 8.8.8.8
```

7. Services → Snort → Alerts. Oczekuj `ICMP Detected` z SID 1000005 i IP hosta/odpowiedzi.

## Zadanie 4 — troubleshooting sieci
Jeżeli Windows nie otrzymał adresu, Network and Sharing Center → Change adapter settings → prawy przycisk Ethernet → Properties → Internet Protocol Version 4 → Properties. Ręczna konfiguracja z ćwiczenia: IP 10.0.0.2, maska 255.0.0.0, gateway 10.0.0.1, DNS 10.0.0.1. Dla spójności z CIT-05-LS1 użyj maski 255.255.255.0 i adresu zarezerwowanego poza konfliktem DHCP. Powtórz ping routera i test DNS/Internetu.
