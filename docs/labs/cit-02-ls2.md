# CIT-02-LS2 — Set Up a Modern Honey Network (MHN)

[← Laboratoria](index.md) · [Teoria: Honeypots & Deception](../02-honeypots/index.md)

> Ćwiczenie wyłącznie w kontrolowanym środowisku testowym. Wersje oprogramowania i dane logowania są laboratoryjne; nie używaj ich w produkcji.

## Cel i wymagania (60–70 min)
VirtualBox, Linux, MHN, appliance `CIT-02-L2_MHN_20210730.ova` (w innym miejscu skrócone jako CIT-02-L2_MHN.ova). Wdrożenie Dionaea i test z lokalnego hosta.

## Zadanie 1 — import OVA
1. Pobierz appliance z Extra Files kursu. VirtualBox → File → Import Appliance → Local File System → wybierz plik → Next.
2. Ustaw Generate new MAC addresses for all network adapters; przykładowe parametry Ubuntu 64-bit, 1 CPU, RAM 2048 MB. Import.
3. Uruchom VM, zaloguj się jako `user`, hasło laboratoryjne `Pa$$w0rd` (jeżeli rzeczywisty appliance ma inną wartość, użyj jego dokumentacji).
4. Konfiguracja MHN w obrazie: server base URL `http://127.0.0.1`, superuser `john@local`, hasło `Aa123456!`. Mail server `smtp.gmail.com`, TLS/SSL włączone, default sender `Honeypot_Alert`. Nie używaj przykładowych sekretów SMTP do rzeczywistej poczty; pozostaw alertowanie e-mail wyłączone lub użyj własnego testowego konta.

## Zadanie 2 — Dionaea
1. Firefox → `http://127.0.0.1` → zaloguj się jako `john@local`.
2. Deploy → New script → Ubuntu/Raspberry Pi - Dionaea.
3. Skopiuj wygenerowane polecenie Deploy Command. Ma postać pobrania skryptu i uruchomienia z adresem MHN oraz dynamicznym kluczem deployment:

```bash
wget 'http://127.0.0.1/api/script/?text=true&script_id=2' -O deploy.sh
# Zweryfikuj zawartość skryptu i użyj klucza z własnej konsoli MHN.
sudo bash deploy.sh http://127.0.0.1 <DEPLOYMENT_KEY>
```

4. Użyj hasła lokalnego użytkownika dla sudo, nie hasła superusera web. Poczekaj na zakończenie instalacji.
5. Sensors → View sensors. Powinien pojawić się czujnik Dionaea (np. john-dionaea, IP 127.0.0.1, UUID, liczba ataków).

## Zadanie 3 — test
1. Attacks → sprawdź brak zdarzeń testowych przed generowaniem ruchu.
2. W terminalu własnej VM:

```bash
curl -k https://127.0.0.1
# Jeżeli lokalne zdarzenie nie pojawia się:
sudo apt install -y nmap
nmap 127.0.0.1
```

`-k` pomija weryfikację certyfikatu tylko w tym lokalnym teście. Odpowiedź HTTP może zawierać Directory listing. Attacks → oczekuj wpisu z 127.0.0.1, portem 443, protokołem httpd, honeypotem dionaea. Nie wystawiaj przestarzałego appliance do Internetu.
