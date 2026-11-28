# Command Reference

[← Spis wiki](../index.md)

Indeks bloków poleceń, konfiguracji i zapytań. Polecenia zależą od środowiska; szczegółowe warunki, znaczenie i wynik znajdują się w podlinkowanym ćwiczeniu. Nie wykonuj automatycznie całej listy.

### [ClamAV, YARA, bazy sygnatur i allowlist](../01-endpoint-security/clamav-yara.md)

```powershell
.\sigtool.exe --md5 C:\Users\johnd\Downloads\test.exe > test.hdb
.\clamscan.exe -d test.hdb test.exe
```

### [ClamAV, YARA, bazy sygnatur i allowlist](../01-endpoint-security/clamav-yara.md)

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

### [Regex i OpenDLP](../03-data-loss-prevention/regex-opendlp.md)

```regex
\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}
```

### [DNS, SMTP, POP3, IMAP](../04-mail-security/dns-mail-protocols.md)

```cmd
nslookup
server 1.1.1.1
set q=mx
google.com
```

### [Splunk — architektura, logi i Windows Event ID](../05-siem-introduction/splunk-logs.md)

```bash
sudo dpkg -i /path/to/splunk
sudo /opt/splunk/bin/splunk start
sudo nano /opt/splunk/etc/system/default/indexes.conf
```

### [SPL — wyszukiwanie logów, operatory i agregacja](../06-advanced-siem/spl-queries.md)

```spl
source="/var/log/auth.log"
source="/var/log/*"
source="wineventlog"
sourcetype="wineventlog:security"
source="/var/log/apache2/access.log" OR source="/var/log/apache2/error.log"
source="/var/log/apache2/access.log" AND status_code IN (200, 404)
source="/var/log/apache2/access.log" AND (status_code=200 OR status_code=404)
source="/var/log/apache2/access.log" NOT request_url="/random"
source="/var/log/apache2/access.log" | stats count by status_code
source="/var/log/auth.log" "authentication failure" | stats count by user
```

### [Alerty, anomalie, baseline i dashboardy](../07-siem-soar/alerts-dashboards.md)

```spl
host=websrv source="/var/log/apache2/access.log" | bin _time span=5m | where Code=403 OR Code=404 | stats count as Requests by _time | where Requests > 100
```

### [CIT-01-LS2 — ClamAV Portable Installation](../labs/cit-01-ls2.md)

```powershell
cd "$env:USERPROFILE\Downloads\clamav-0.102.1-win-x64-portable"
.\freshclam.exe
.\freshclam.exe
```

### [CIT-01-LS3 — Creating YARA Rules](../labs/cit-01-ls3.md)

```powershell
cd "$env:USERPROFILE\Downloads\clamav-0.102.2-win-x86-portable"
.\clamscan.exe -v "$env:USERPROFILE\Downloads\HiWorld.exe"
```

### [CIT-01-LS3 — Creating YARA Rules](../labs/cit-01-ls3.md)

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

### [CIT-01-LS3 — Creating YARA Rules](../labs/cit-01-ls3.md)

```powershell
.\clamscan.exe -v "$env:USERPROFILE\Downloads\HiWorld.exe"
.\clamscan.exe -v "$env:USERPROFILE\Downloads\HiWorld.exe" --remove
```

### [CIT-01-LS4 — Create a Whitelist Database — kontrola FP](../labs/cit-01-ls4.md)

```powershell
cd "$env:USERPROFILE\Downloads\clamav-0.102.2-win-x86-portable"
.\clamscan.exe -v ..\eicar.com
.\sigtool.exe --md5 ..\eicar.com
```

### [CIT-02-LS2 — Set Up a Modern Honey Network (MHN)](../labs/cit-02-ls2.md)

```bash
wget 'http://127.0.0.1/api/script/?text=true&script_id=2' -O deploy.sh
# Zweryfikuj zawartość skryptu i użyj klucza z własnej konsoli MHN.
sudo bash deploy.sh http://127.0.0.1 <DEPLOYMENT_KEY>
```

### [CIT-02-LS2 — Set Up a Modern Honey Network (MHN)](../labs/cit-02-ls2.md)

```bash
curl -k https://127.0.0.1
# Jeżeli lokalne zdarzenie nie pojawia się:
sudo apt install -y nmap
nmap 127.0.0.1
```

### [CIT-02-LS3 — Valhala Honeypot](../labs/cit-02-ls3.md)

```cmd
telnet 127.0.0.1 110
```

### [CIT-02-LS3 — Valhala Honeypot](../labs/cit-02-ls3.md)

```text
USER user123
PASS password123
QUIT
```

### [CIT-03-LS2 — Regular Expression (Regex) Practice](../labs/cit-03-ls2.md)

```regex
^\d(?:[ -]?\d){15}$
```

### [CIT-03-LS3 — OpenDLP Installation](../labs/cit-03-ls3.md)

```bash
ip addr
sudo nano /etc/network/interfaces
# W pliku dopasuj nazwę do wykrytego interfejsu, np.:
# auto eth1
# iface eth1 inet dhcp
sudo ifdown -a && sudo ifup -a
ip addr
```

### [CIT-03-LS3 — OpenDLP Installation](../labs/cit-03-ls3.md)

```cmd
ping <OPENDLP_IP>
ipconfig
hostname
```

### [CIT-03-LS3 — OpenDLP Installation](../labs/cit-03-ls3.md)

```bash
sudo nano /etc/hosts
# Dodaj wiersz z rzeczywistym IP Windows i nazwą hosta (dużymi literami), np.:
# <WINDOWS_IP> JOHN-PC
```

### [CIT-04-LS1 — nslookup](../labs/cit-04-ls1.md)

```cmd
nslookup
google.com
server 1.1.1.1
set q=mx
google.com
set q=txt
google.com
set q=ns
google.com
set q=soa
google.com
set q=cname
www.akamai.com
exit
```

### [CIT-04-LS1 — nslookup](../labs/cit-04-ls1.md)

```bat
@echo off
set /p domain=enter domain to perform recon: 
nslookup -type=txt %domain% >> result.txt
nslookup -type=mx %domain% >> result.txt
nslookup -type=ns %domain% >> result.txt
```

### [CIT-04-LS1 — nslookup](../labs/cit-04-ls1.md)

```cmd
nslookup
set q=ns
zonetransfer.me
server nsztm1.digi.ninja
set type=any
ls -d zonetransfer.me
exit
```

### [CIT-04-LS2 — Practice POP3 Commands](../labs/cit-04-ls2.md)

```cmd
telnet 192.168.1.18 110
```

### [CIT-04-LS2 — Practice POP3 Commands](../labs/cit-04-ls2.md)

```text
USER johnd
PASS scoobydoo2
LIST
RETR 1
RETR 2
QUIT
```

### [CIT-05-LS2 — Snort Installation & Configuration](../labs/cit-05-ls2.md)

```cmd
ipconfig
ping 8.8.8.8
```

### [CIT-05-LS2 — Snort Installation & Configuration](../labs/cit-05-ls2.md)

```snort
alert icmp any any -> any any (msg:"ICMP Detected"; sid:1000005; rev:1;)
```

### [CIT-05-LS2 — Snort Installation & Configuration](../labs/cit-05-ls2.md)

```cmd
ping 8.8.8.8
```

### [CIT-05-LS3 — Splunk Deployment](../labs/cit-05-ls3.md)

```bash
sudo dpkg -i ~/Downloads/splunk-8.0.6-152fb4b2bb96-linux-2.6-amd64.deb
sudo /opt/splunk/bin/splunk start
```

### [CIT-05-LS3 — Splunk Deployment](../labs/cit-05-ls3.md)

```bash
sudo nano /opt/splunk/etc/system/default/indexes.conf
```

### [CIT-05-LS3 — Splunk Deployment](../labs/cit-05-ls3.md)

```ini
frozenTimePeriodInSecs = 259200
```

### [CIT-05-LS3 — Splunk Deployment](../labs/cit-05-ls3.md)

```bash
sudo adduser testlog
```

### [CIT-05-LS3 — Splunk Deployment](../labs/cit-05-ls3.md)

```spl
source="wineventlog:security"
sourcetype="WinEventLog:Security"
```

### [CIT-05-LS4 — Search Events — Snort → Splunk](../labs/cit-05-ls4.md)

```bash
sudo /opt/splunk/bin/splunk start
```

### [CIT-05-LS4 — Search Events — Snort → Splunk](../labs/cit-05-ls4.md)

```bash
ping -c 5 8.8.8.8
```

### [CIT-05-LS4 — Search Events — Snort → Splunk](../labs/cit-05-ls4.md)

```spl
sourcetype="snort" AND 8.8.8.8
```

### [CIT-06-LS1 — Log Query](../labs/cit-06-ls1.md)

```spl
source="/var/log/auth.log"
source="/var/log/*"
source="/var/log/auth.log" "authentication failure"
```

### [CIT-06-LS1 — Log Query](../labs/cit-06-ls1.md)

```spl
source="/var/log/auth.log" "authentication failure" user=john
```

### [CIT-06-LS2 — Log Parsing](../labs/cit-06-ls2.md)

```bash
sudo /opt/splunk/bin/splunk start
sudo apt update
sudo apt install apache2 -y
sudo systemctl start apache2
sudo systemctl status apache2
```

### [CIT-06-LS2 — Log Parsing](../labs/cit-06-ls2.md)

```spl
source="/var/log/apache2/access.log"
```

### [CIT-06-LS2 — Log Parsing](../labs/cit-06-ls2.md)

```spl
status_code=404
```

### [CIT-06-LS3 — Search Operators](../labs/cit-06-ls3.md)

```spl
host IN ("<WINDOWS_HOST>", "<UBUNTU_HOST>")
source="/var/log/apache2/access.log" AND (status_code=200 OR status_code=404)
source="/var/log/apache2/access.log" AND status_code=200
source="/var/log/apache2/access.log" NOT request_url="/random"
```

### [CIT-06-LS4 — Advanced Queries](../labs/cit-06-ls4.md)

```spl
source="/var/log/auth.log" "authentication failure" | stats count as FailedLoginsCount by user
```

### [CIT-06-LS4 — Advanced Queries](../labs/cit-06-ls4.md)

```spl
source="/var/log/auth.log" "authentication failure" | stats count as FailedLoginsCount by user | search FailedLoginsCount > 3
```

### [CIT-07-L1 — Creating Alerts (ćwiczenie uzupełniające)](../labs/cit-07-l1-alerts.md)

```spl
source="/var/log/apache2/access.log" status_code=404
| stats count as Request
| where Request > 5
```

### [CIT-07-LS2 — Dashboards](../labs/cit-07-ls2.md)

```bash
sudo /opt/splunk/bin/splunk start
service apache2 start
```

### [CIT-07-LS2 — Dashboards](../labs/cit-07-ls2.md)

```xml
<dashboard>
  <label>Apache Access Dashboard</label>
  <row>
    <panel>
      <title>404 Status Code by Hour</title>
      <chart>
        <search>
          <query>source="/var/log/apache2/other_vhosts_access.log" status_code=404 | timechart span=1h count by status_code | fillnull value=0</query>
          <earliest>-24h@h</earliest>
          <latest>now</latest>
        </search>
        <option name="charting.chart">line</option>
        <option name="charting.chart.style">shiny</option>
      </chart>
    </panel>
    <panel>
      <title>404 Status Code by Minute</title>
      <chart>
        <search>
          <query>source="/var/log/apache2/other_vhosts_access.log" status_code=404 | timechart span=1m count by status_code | fillnull value=0</query>
          <earliest>-1h@h</earliest>
          <latest>now</latest>
        </search>
        <option name="charting.chart">line</option>
        <option name="charting.chart.style">shiny</option>
      </chart>
    </panel>
  </row>
  <description>404 Error</description>
</dashboard>
```

### [CIT-07-LS3 — Integrating Demisto in Splunk](../labs/cit-07-ls3.md)

```bash
cd ~/Desktop/
tar -xf Demisto_Suite.tar
chmod +x demistoserver-6.2-1473927.sh
sudo ./demistoserver-6.2-1473927.sh
```

### [CIT-07-LS3 — Integrating Demisto in Splunk](../labs/cit-07-ls3.md)

```bash
sudo apt install curl
```

### [CIT-07-LS3 — Integrating Demisto in Splunk](../labs/cit-07-ls3.md)

```bash
curl -k -u admin 'https://localhost:8089/servicesNS/nobody/TA-Demisto/configs/conf-demistosetup/demistoenv/' -d VALIDATE_SSL=false
```

### [CIT-07-LS3 — Integrating Demisto in Splunk](../labs/cit-07-ls3.md)

```bash
sudo /opt/splunk/bin/splunk start
sudo systemctl start demisto.service
```

### [CIT-07-LS3 — Integrating Demisto in Splunk](../labs/cit-07-ls3.md)

```bash
service apache2 start
```

### [CIT-08-LS4 — Analyzing Firmware](../labs/cit-08-ls4.md)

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

### [CIT-08-LS4 — Analyzing Firmware](../labs/cit-08-ls4.md)

```bash
cd ~/Desktop/Firmware_Forensics/
binwalk openwrt-18.06.1-armvirt-32-zImage-initramfs
binwalk -E openwrt-18.06.1-armvirt-32-zImage-initramfs
binwalk -E /bin/ls
strings -n 10 openwrt-18.06.1-armvirt-32-zImage-initramfs
strings /bin/ls
```

### [CIT-08-LS4 — Analyzing Firmware](../labs/cit-08-ls4.md)

```bash
# W środowisku testowym, z ograniczonymi uprawnieniami:
binwalk -Me openwrt-18.06.1-armvirt-32-zImage-initramfs
cd _openwrt-18.06.1-armvirt-32-zImage-initramfs.extracted/_3D5C.extracted/
ls
```

### [CIT-08-LS4 — Analyzing Firmware](../labs/cit-08-ls4.md)

```bash
cd ~/Desktop/Firmware_Forensics/
qemu-system-arm -M virt-2.9 \
  -kernel openwrt-18.06.1-armvirt-32-zImage-initramfs \
  -no-reboot -nographic \
  -netdev user,id=net1,hostfwd=tcp:127.0.0.1:8080-:80 \
  -device virtio-net-pci,netdev=net1 \
  -append 'root=/dev/vda'
```

### [Final Project — POP3, Splunk i analiza logów honeypota](../projects/cit-final-project.md)

```cmd
ping 192.168.1.5
telnet 192.168.1.5 110
```

### [Final Project — POP3, Splunk i analiza logów honeypota](../projects/cit-final-project.md)

```powershell
dism /online /Enable-Feature /FeatureName:TelnetClient
```

### [Final Project — POP3, Splunk i analiza logów honeypota](../projects/cit-final-project.md)

```text
USER johnd
PASS toor
LIST
RETR 1
RETR 2
RETR 3
RETR 4
RETR 5
QUIT
```

### [Final Project — POP3, Splunk i analiza logów honeypota](../projects/cit-final-project.md)

```spl
url=*
| stats count by url
| sort - count
```

### [Final Project — POP3, Splunk i analiza logów honeypota](../projects/cit-final-project.md)

```bash
base64 --decode sample.txt
```
