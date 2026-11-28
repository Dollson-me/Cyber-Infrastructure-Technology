# CIT-08-LS2 — Mirai Botnet Research

[← Laboratoria](index.md) · [Teoria: IIoT & ICS](../08-iiot-ics/index.md)

> Ćwiczenie wyłącznie w kontrolowanym środowisku testowym. Wersje oprogramowania i dane logowania są laboratoryjne; nie używaj ich w produkcji.

## Cel
Badanie historycznego botnetu Mirai, odpowiedzi na osiem pytań.

1. Czym jest Mirai? Malware atakujące urządzenia Linux, m.in. routery domowe i kamery IP, przekształcające je w boty.
2. Kto je zidentyfikował? Grupa badaczy MalwareMustDie.
3. Typ ataku? Wieloźródłowe DDoS.
4. Kiedy? Głośny atak na Dyn 21 października 2016 r.
5. Cel? Dyn, dostawca DNS dla m.in. Netflix, Reddit, GitHub, Twitter i Airbnb.
6. Działanie? Automatyczne wyszukiwanie urządzeń z niezmienionymi domyślnymi poświadczeniami, infekcja i rozbudowa botnetu; urządzenie może pozornie działać normalnie poza zwiększonym zużyciem przepustowości.
7. Mitigacja? Unikalne hasła, wyłączenie niepotrzebnych interfejsów zarządzania, patch management, segmentacja, monitoring i ograniczenie ruchu wychodzącego.
8. Warianty? Satori (routery Huawei, wykorzystanie podatności), Okiru (procesory ARC), Masuta/PureMasuta (urządzenia D-Link, wykonanie kodu), OMG (przekształcanie urządzeń w proxy), Wicked (routery Netgear i DVR kamer). Celem jest rozpoznanie rodzin i zabezpieczeń, nie reprodukcja botnetu.

Materiał do lektury: [Mirai](https://en.wikipedia.org/wiki/Mirai_(malware)#Malware).
