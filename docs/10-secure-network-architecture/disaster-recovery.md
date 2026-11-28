# Disaster Recovery, backup, RAID i fault tolerance

[← Dział](index.md) · [Spis wiki](../index.md)

**Disaster Recovery (DR)** to przygotowany proces odtworzenia działania po awarii/katastrofie, ograniczający przestój, utratę klientów, przychodów i reputacji. Backup stanowi kopię danych; DR obejmuje plan przywrócenia ludzi, usług i infrastruktury. Cloud backup ułatwia szybkie wdrożenie i odseparowanie od lokalnej katastrofy, ale odtwarzanie zależy od łącza. On-premises wymaga nakładu na sprzęt, zarządzanie i ochronę przed lokalnymi zdarzeniami, lecz może umożliwić szybki dostęp lokalny. Kopia na oddzielny HDD jest prosta, ale nie zawsze zapewnia szybki recovery. Snapshot replication tworzy kopie punktowe, continuous replication stale przesyła zmiany; obie wymagają testów odtworzeniowych. RPO/RTO (uzupełnienie): dopuszczalna utrata danych w czasie i docelowy czas odtworzenia.

## RAID (Redundant Array of Independent Disks)
Macierz łączy dyski kontrolerem sprzętowym lub programowym. Striping dzieli bloki między dyski; mirroring kopiuje dane; parity pozwala odtworzyć brakujący blok z pozostałych. XOR: 00→0, 01→1, 10→1, 11→0. (Tabela w materiałach ma odwrócone wartości, opisane tutaj jako poprawny XOR, a nie XNOR.)

| RAID | Minimalna liczba dysków | Mechanizm | Odporność |
|---|---:|---|---|
| 0 | 2 | Striping, szybki odczyt/zapis | Brak redundancji |
| 1 | 2 | Mirroring | Awaria jednego z pary |
| 4 | 3 | Striping + dysk dedykowany parity | 1 dysk; bottleneck zapisu na dysku parity |
| 5 | 3 | Rozproszona parity | 1 dysk |
| 6 | 4 | Podwójna rozproszona parity | 2 dyski |
| 10 | 4 | Striping na parach mirror (1+0) | Co najmniej 1, więcej zależnie od par |

RAID nie zastępuje backupu: nie chroni automatycznie przed skasowaniem, ransomware lub katastrofą. Fault tolerance pozwala utrzymać usługę mimo awarii komponentu, np. zapasowy serwer czy generator. Failsafe zakłada możliwość awarii i przewiduje bezpieczny stan; nie oznacza systemu niezawodnego. Plan failsafe obejmuje również lokalizację data center, konstrukcję, zasilanie i środowisko.

## Ćwiczenia w tym dziale

- [CIT-10-LS1 — Get Familiar with diagrams.net](../labs/cit-10-ls1.md)
- [CIT-10-LS2 — Drawing a Secure Topology](../labs/cit-10-ls2.md)
- [CIT-10-LS3 — High-Level Analysis](../labs/cit-10-ls3.md)
