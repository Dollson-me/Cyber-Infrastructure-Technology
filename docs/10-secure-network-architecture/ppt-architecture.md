# People, Processes, Technology — bezpieczna architektura

[← Dział](index.md) · [Spis wiki](../index.md)

Projekt sieci powinien odpowiadać rzeczywistym funkcjom organizacji, zamiast bezrefleksyjnie kopiować topologię innego biura (np. centrala z wszystkimi działami vs oddział call center). TCP/IP używa adresów do routingu i identyfikacji komunikujących się urządzeń; nie zapewnia samodzielnie uwierzytelnienia, co tworzy ryzyko spoofingu. HIP (Host Identity Protocol) oddziela identyfikator hosta od lokalizatora IP za pomocą tożsamości kryptograficznej.

**PPT**: People — właściwe kompetencje, doświadczenie i szkolenie; Processes — jasne instrukcje, procedury, odpowiedzialność i realistyczne terminy; Technology — dobrane, przetestowane rozwiązania, zakup z uwzględnieniem ROI. Połączenie ludzi i procesów wspiera skalowalność, technologii i procesu automatyzację, ludzi i technologii innowacje; wszystkie trzy wspólnie efektywność.

**Low-hanging fruit** oznacza łatwo dostępne słabości przeoczane w rutynowym utrzymaniu. Inwentaryzuj sprzęt, software, dane, użytkowników i uprawnienia; priorytetyzuj według potencjalnych szkód. Przykłady: utracony nieszyfrowany laptop (zgłoszenie do IT, blokada lub wipe), niesegmentowana sieć, EOL i brak patchy, brak świadomości użytkowników. Social engineering wykorzystuje zaufanie i pomyłki, np. wpisanie danych do fałszywej strony, wysłanie plików nieszyfrowanym kanałem lub użycie zakażonego USB.

**Least privilege**: użytkownik, aplikacja i proces mają wyłącznie uprawnienia niezbędne do zadania; konto SOC do monitorowania nie powinno instalować i usuwać aplikacji. Kontroluj kto, do czego, dlaczego i na jaki czas otrzymuje dostęp. **Patch management** to inwentaryzacja, ocena, testowanie i wdrażanie poprawek OS, aplikacji, firmware, przełączników i firewalli; poprawki eliminują konkretne słabości bez czekania na całą nową wersję. Wymagają osób odpowiedzialnych, harmonogramu i weryfikacji.

Ćwiczenie PPT: zaprojektuj ludzi (szkolenie phishing/makra, role), procesy (obsługa zgłoszeń, aktualizacja, akceptacja plików) i technologie (EDR, sandbox, poczta, blokady makr) ograniczające złośliwe pliki, phishing oraz makra Office.

## Ćwiczenia w tym dziale

- [CIT-10-LS1 — Get Familiar with diagrams.net](../labs/cit-10-ls1.md)
- [CIT-10-LS2 — Drawing a Secure Topology](../labs/cit-10-ls2.md)
- [CIT-10-LS3 — High-Level Analysis](../labs/cit-10-ls3.md)
