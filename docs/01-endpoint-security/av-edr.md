# Antivirus, sygnatury, heurystyka i EDR

[← Dział](index.md) · [Spis wiki](../index.md)

## Mechanizmy wykrywania
**Specific detection** identyfikuje znany plik na podstawie ciągu bajtów lub skrótu. Sygnatura string/byte oznacza charakterystyczny fragment zawartości pliku wykonywalnego. Sygnatura hash porównuje wynik funkcji skrótu o ustalonej długości z bazą. Funkcja ma wejście, algorytm i wynik; zmiana wejścia zazwyczaj zmienia hash. Kolizje są możliwe, dlatego starych MD5 i SHA-1 nie należy traktować jako gwarancji integralności kryptograficznej. **Generic detection** rozpoznaje podobieństwo do rodzin malware o wspólnym kodzie. **Heuristic detection** analizuje nietypowe struktury, zachowania i wskaźniki kompromitacji (IOC), np. komunikację z nieznanymi celami. Poziomy czułości low/medium/high zmieniają restrykcyjność i liczbę alertów.

Na stacji nie powinny działać równocześnie konkurujące silniki ochrony w czasie rzeczywistym: zużycie zasobów, konflikty blocklist i trudniejsza konserwacja. Różne silniki stosują różne metody, dlatego wielosilnikowa analiza VirusTotal może służyć jako drugie zdanie. Nie wysyłaj tam poufnych lub własnościowych plików. Wynik bez detekcji nie dowodzi bezpieczeństwa.

## False positive / false negative
FP: legalny plik lub zdarzenie jest błędnie oznaczone jako złośliwe; koszt to m.in. blokada pracy i czas analityków. FN: rzeczywisty atak zostaje przeoczony; może umożliwić naruszenie sieci. Przyczyny FP: heurystyki, zachowanie legalnego oprogramowania podobne do malware (np. szyfrowanie plików vs ransomware WannaCry), błędy i niejednoznaczność danych treningowych machine learning. Zero-day to podatność bez dostępnej poprawki w momencie wykorzystania; nieznane sygnatury utrudniają detekcję.

## Ograniczenia skanowania
Packing/kompresja i szyfrowanie zmieniają widoczną reprezentację pliku. Mutacja kodu tworzy warianty tego samego malware. Techniki stealth ingerują w wywołania funkcji i zachowanie systemu (hooking); wyłączenie aktualizacji powoduje starzenie bazy sygnatur; ataki fileless działają m.in. w RAM, bez typowej instalacji nowego pliku. Obrona: monitorować integralność i aktualizacje AV, analizować zachowanie i pamięć, ograniczać wykonanie niezaufanych plików. Zmiany pliku hosts blokujące domeny aktualizacji są sygnałem do zbadania. Kwarantanna izoluje wykryte pliki zamiast natychmiastowej kasacji; niektóre rozwiązania modyfikują bajty (np. XOR), aby ograniczyć możliwość uruchomienia. Odtwarzanie wymaga odpowiedniego narzędzia/klucza.

## Endpoint Detection & Response (EDR)
EDR, pierwotnie ETDR, zapewnia widoczność hostów przez agentów i reagowanie na podejrzane działania. W przeciwieństwie do samego AV obejmuje telemetrię, analizę behawioralną, agregację zdarzeń wielu endpointów, threat hunting, forensics i incident response. Pozwala wykrywać złożone ataki APT, obserwować aktywność 24/7, przypisać istotność critical/high/medium/low oraz podjąć działania (monitoring lub blokowanie). AV jest częstym komponentem pakietu EDR, choć nie każdy produkt musi go zawierać.

## Ćwiczenia w tym dziale

- [CIT-01-LS1 — Bypassing an Antivirus Application — test EICAR](../labs/cit-01-ls1.md)
- [CIT-01-LS2 — ClamAV Portable Installation](../labs/cit-01-ls2.md)
- [CIT-01-LS3 — Creating YARA Rules](../labs/cit-01-ls3.md)
- [CIT-01-LS4 — Create a Whitelist Database — kontrola FP](../labs/cit-01-ls4.md)
