# IoT i IIoT — warstwy, zastosowania i ryzyko

[← Dział](index.md) · [Spis wiki](../index.md)

IoT (Internet of Things) łączy urządzenia z siecią umożliwiając wymianę danych i automatyczne/zdalne zarządzanie. Przykłady: fitness trackery, alarmy, termostaty, smart home; IIoT (Industrial IoT) w przemyśle: światła drogowe, kamery, czujniki silników i maszyn, wirówki. Rolnictwo i meteorologia: pomiary wilgotności gleby i pogody sterują nawadnianiem. Komponenty systemu: czujniki/urządzenia zbierają dane; connectivity (Wi-Fi, cellular, satellite) przesyła je; processing/analysis generuje użyteczną informację; user interface umożliwia kontrolę i alerty. Przykład: pomiar światła lub liczby osób wpływa na oświetlenie i temperaturę.

| Warstwa | Zadanie |
|---|---|
| Perception | Pozyskiwanie danych z czujników i środowiska |
| Transmission | Przesył, w tym technologie radiowe o różnych częstotliwościach |
| Middleware | Integracja usług |
| Application | Platformy usług, np. smart home/city |
| Business | Wykorzystanie i zarządzanie połączonym ekosystemem |

Wektory: hardware, web, komunikacja, firmware. Nieszyfrowana komunikacja naraża na sniffing/on-path; DoS/DDoS przeciąża zasoby, urządzenia IoT mogą wejść do botnetu; replay polega na ponownym wysłaniu przechwyconej wiadomości. W ocenie używaj STRIDE i DREAD. Smart city łączy nowoczesne i starsze technologie; skutki awarii są duże, dlatego szyfrowanie danych w spoczynku i ruchu oraz ciągły monitoring są szczególnie ważne. Shodan indeksuje publiczne bannery i metadane usług internetowych, w tym routery, kamery, drukarki i serwery. W analizie defensywnej sprawdzaj własną ekspozycję; nie łącz się z cudzymi urządzeniami.

## Ćwiczenia w tym dziale

- [CIT-08-LS1 — Searching Shodan](../labs/cit-08-ls1.md)
- [CIT-08-LS2 — Mirai Botnet Research](../labs/cit-08-ls2.md)
- [CIT-08-LS3 — Stuxnet Worm Research](../labs/cit-08-ls3.md)
- [CIT-08-LS4 — Analyzing Firmware](../labs/cit-08-ls4.md)
