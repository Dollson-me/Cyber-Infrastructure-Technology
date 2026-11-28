# CIT-05-LS4 — Search Events — Snort → Splunk

[← Laboratoria](index.md) · [Teoria: SIEM Introduction](../05-siem-introduction/index.md)

> Ćwiczenie wyłącznie w kontrolowanym środowisku testowym. Wersje oprogramowania i dane logowania są laboratoryjne; nie używaj ich w produkcji.

## Cel
Przekazywanie alertów Snort przez syslog z pfSense do Splunk oraz wyszukiwanie zdarzeń ICMP.

## Zadanie
1. Uruchom pfSense i Ubuntu, zaloguj się na normalne konto (nie testlog). Activities → Terminal. Sprawdź IP Ubuntu (`ip a`), uruchom Splunk:

```bash
sudo /opt/splunk/bin/splunk start
```

2. W Firefox otwórz pfSense `https://10.0.0.1`, zaloguj się. Status → System Logs → Settings → przewiń do Remote Logging Options → Enable Remote Logging. Remote log server = `<UBUNTU_IP>:514`, Remote Syslog Contents = Everything → Save. Upewnij się, że w Snort włączono Send Alerts to System Log.
3. Nowa karta → `http://<UBUNTU_IP>:8000` → Add Data → Monitor → TCP/UDP → UDP → port 514 → Next. Select Source Type → `snort` → Review → Submit.
4. Uwaga: port 514 może wymagać odpowiedniego uprawnienia procesu lub osobnego kolektora syslog, a UDP nie gwarantuje dostarczenia. Ogranicz ruch do pfSense; w produkcji korzystaj z bezpieczniejszego transportu i oddzielnych sourcetype.
5. W terminalu wygeneruj ruch testowy:

```bash
ping -c 5 8.8.8.8
```

`-c 5` kończy po pięciu pakietach; oczekiwano 5 sent/5 received/0% packet loss przy działającym WAN.
6. Splunk → Apps → Search & Reporting:

```spl
sourcetype="snort" AND 8.8.8.8
```

Oczekuj logów ze źródła `udp:514` i komunikatem z własnej reguły Snort. Jeżeli brak zdarzeń, sprawdź interfejs LAN, regułę ICMP, syslog, nasłuch UDP, adres serwera i filtr czasu.
