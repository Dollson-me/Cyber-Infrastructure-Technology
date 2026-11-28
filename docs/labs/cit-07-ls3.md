# CIT-07-LS3 — Integrating Demisto in Splunk

[← Laboratoria](index.md) · [Teoria: SIEM & SOAR](../07-siem-soar/index.md)

> Ćwiczenie wyłącznie w kontrolowanym środowisku testowym. Wersje oprogramowania i dane logowania są laboratoryjne; nie używaj ich w produkcji.

## Cel i środowisko
Cortex XSOAR (Demisto) Community Edition 6.x, Splunk Enterprise, Ubuntu, pfSense, `Demisto_Suite.tar`, licencja `DemistoLicenseXXXXXXXXX.lic`, instalator `demistoserver-6.2-1473927.sh` (przykładowa wersja). Historyczna instalacja wymaga dostępności licencji i kompatybilnych add-onów; nie zakładaj, że w aktualnym XSOAR interfejs wygląda identycznie.

## Zadanie 1 — pobranie
1. Strona Palo Alto Networks Community Edition → formularz, weryfikacja, potwierdzenie. Z otrzymanego e-maila pobierz licencję oraz Download Installer → przeczytaj licencję → Accept and Download → plik `demistoserver-6.x-xxxxxxxx.sh`.
2. Zachowaj instalator i licencję w bezpiecznym miejscu. Nie umieszczaj licencji/API key w repo.

## Zadanie 2 — instalacja
1. Uruchom pfSense i Ubuntu, przekaż pliki na Desktop. Terminal:

```bash
cd ~/Desktop/
tar -xf Demisto_Suite.tar
chmod +x demistoserver-6.2-1473927.sh
sudo ./demistoserver-6.2-1473927.sh
```

2. EULA: po przeczytaniu naciśnij `q`, wpisz `yes` jeśli akceptujesz. Instalator próbuje zainstalować Docker; w tym ćwiczeniu można kontynuować bez Dockera, jeśli nie jest potrzebny dla wybranej integracji (przy błędzie Enter). HTTPS port 443 (default); Elasticsearch database — domyślna odpowiedź; username admin (default), password `Aa123456`, powtórz. Potwierdź konfigurację `yes`, na pytanie o uruchomienie serwera `yes`. Sprawdź komunikat startu i adres.

## Zadanie 3 — integracja Splunk
1. `sudo /opt/splunk/bin/splunk start`, Firefox → 127.0.0.1:8000 → admin. Ikona koła zębatego obok Apps → Install app from file → Browse → `/home/john/Desktop/Demisto_Suite/` → `demisto-add-on-for-splunk_206` → Upload → restart Splunk. Powtórz dla `demisto-app-for-splunk_102`, ponownie restart.
2. Otwórz `https://127.0.0.1` → sprawdź certyfikat własnej instancji → zaloguj się → Missing License → wgraj plik `.lic`. Jeżeli okno się nie wyświetli, czerwony wykrzyknik → Upload license.
3. Sprawdź curl:

```bash
sudo apt install curl
```

Historyczny add-on w izolowanym labie z certyfikatem self-signed wymagał ustawienia `VALIDATE_SSL=false` poprzez API Splunk. W normalnej instalacji skonfiguruj zaufany certyfikat i nie wyłączaj walidacji TLS. Polecenie ćwiczeniowe, z hasłem wpisywanym interaktywnie zamiast w historii powłoki:

```bash
curl -k -u admin 'https://localhost:8089/servicesNS/nobody/TA-Demisto/configs/conf-demistosetup/demistoenv/' -d VALIDATE_SSL=false
```

4. Po udanej odpowiedzi w ćwiczeniu restart Ubuntu; po restarcie:

```bash
sudo /opt/splunk/bin/splunk start
sudo systemctl start demisto.service
```

5. XSOAR → Settings → API Keys → Get Your Key → nazwa → zapisz klucz w bezpiecznym miejscu. Splunk → Settings → Alert actions → Set up Demisto Add-on for Splunk (wiersz Create Demisto Incident). Wprowadź URL HTTPS Ubuntu (np. `https://10.0.0.3/`), klucz API → Save. Nie kopiuj klucza do Markdown.

## Zadanie 4 — przekazanie incydentu
1. Splunk → Apps → Search & Reporting → Alerts → edytuj istniejący alert 404 (jeżeli nie został utworzony, skonfiguruj alert na podstawie strony o alertach). Trigger Actions → Add Actions → Create Demisto Incident.
2. Incident Settings → wybierz serwer Ubuntu, pozostaw domyślne wartości → Save → Done.
3. Uruchom Apache:

```bash
service apache2 start
```

4. Wejdź na `localhost/random`, odśwież więcej niż pięć razy. Poczekaj na wykonanie alertu.
5. XSOAR `https://127.0.0.1` → menu → Incidents → nowe zdarzenie → kliknij ID. Porównaj czas, opis, dane i status z alertem Splunk. Brak incydentu: sprawdź licencję, kompatybilność add-onu, API URL, uprawnienia klucza, certyfikat oraz harmonogram i próg alertu.
