# Segmentacja, Zero Trust, szyfrowanie i air gap

[← Dział](index.md) · [Spis wiki](../index.md)

Network segmentation (segregation/isolation/partitioning) dzieli sieć na mniejsze logiczne części z odrębnymi adresami i kontrolami; zmniejsza możliwości lateral movement. Przykład: trzy działy, DMZ dla serwera web oraz wydzielone backupy, każdy z własną podsiecią i polityką. VLAN i routing/ACL warstwy 2–3 ograniczają przepływ, ale nie rozpoznają całej treści aplikacyjnej. NGFW (Next-Generation Firewall) z DPI bada więcej niż nagłówek IP. Zero Trust zakłada brak domyślnego zaufania, jawne sprawdzanie tożsamości i kontekstu, najmniejszy dostęp i ciągłą ocenę; NGFW jest jednym z możliwych komponentów, nie pełnym Zero Trust.

Szyfrowanie chroni dane przesyłane i w spoczynku; organizacja wybiera mechanizmy adekwatne do ryzyka, kosztu i możliwości obliczeniowych. Połączenia między lokalizacjami mogą korzystać z VPN, pełne szyfrowanie dysków ogranicza ryzyko odczytu po kradzieży HDD. Dane mają wartość m.in. w analizie rynkowej, reklamie i działalności państwowej.

Air gap to fizyczna/logiczna izolacja systemu bez aktywnego połączenia z innymi sieciami, np. w wojsku, energetyce jądrowej lub placówkach medycznych. Utrudnia zdalny atak, lecz nie gwarantuje bezpieczeństwa (nośniki, błędy ludzkie, kanały boczne). Backup, zarządzanie i diagnostyka wymagają lokalnych procedur. Transfer danych przez kontrolowane nośniki musi być audytowany.

## Ćwiczenia w tym dziale

- [CIT-10-LS1 — Get Familiar with diagrams.net](../labs/cit-10-ls1.md)
- [CIT-10-LS2 — Drawing a Secure Topology](../labs/cit-10-ls2.md)
- [CIT-10-LS3 — High-Level Analysis](../labs/cit-10-ls3.md)
