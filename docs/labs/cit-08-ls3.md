# CIT-08-LS3 — Stuxnet Worm Research

[← Laboratoria](index.md) · [Teoria: IIoT & ICS](../08-iiot-ics/index.md)

> Ćwiczenie wyłącznie w kontrolowanym środowisku testowym. Wersje oprogramowania i dane logowania są laboratoryjne; nie używaj ich w produkcji.

## Cel
Analiza historycznego przypadku cyberataku na ICS i obrony warstwowej.

1. Typ malware: zaawansowany robak (worm).
2. Zamierzony cel: obiekt wzbogacania uranu Natanz w Iranie.
3. Urządzenia: sterowniki PLC Siemens używane w procesie przemysłowym.
4. Przebieg i cel: robak dotarł do odizolowanego środowiska, rozprzestrzeniał się w Windows, korzystając z kilku podatności zero-day, i ingerował w działanie sterowników. Ukrywanie zmian w telemetrii utrudniało wykrycie. Celem było uszkodzenie wirówek i opóźnienie programu wzbogacania uranu. Przeniesienie przez USB to opisywany scenariusz, nie pewność co do pierwszego wejścia.
5. Czy infekcja wykraczała poza cel? Tak; szacunki użyte podczas ćwiczenia: około 200 tys. komputerów zainfekowanych, około tysiąca urządzeń ze znaczącymi skutkami (liczby historyczne, nie zweryfikowane niezależnie). Robak rozprzestrzenił się poza zakład.
6. Komponenty: część wykonująca payload, komponent propagacji i rootkit maskujący aktywność. Wnioski obronne: kontrola USB, aktualizacje, segmentacja OT/IT, weryfikacja zmian PLC, niezależne monitorowanie procesu oraz kontrola dostępu fizycznego.

Lektury: [Stuxnet](https://en.wikipedia.org/wiki/Stuxnet), [IEEE Spectrum](https://spectrum.ieee.org/telecom/security/the-real-story-of-stuxnet).
