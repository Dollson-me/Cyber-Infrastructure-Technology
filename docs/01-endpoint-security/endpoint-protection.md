# Endpoint Security — architektura i komponenty

[← Dział](index.md) · [Spis wiki](../index.md)

## Granica ochrony
Tradycyjna sieć przedsiębiorstwa ma router brzegowy lub firewall oddzielający Internet od przełączników i hostów. Chmura, urządzenia mobilne i BYOD (Bring Your Own Device) rozszerzają tę granicę poza lokalną infrastrukturę. Endpoint Security to zestaw mechanizmów chroniących stacje robocze, laptopy i urządzenia mobilne korzystające z zasobów organizacji. Zewnętrzny dostęp powinien wykorzystywać szyfrowane połączenia, np. VPN IPsec, a polityka kontroli urządzeń musi obejmować nośniki przenośne, także należące do pracowników.

## Endpoint Security Suite
| Komponent | Funkcja |
|---|---|
| AV/antimalware | Wykrywa i usuwa wirusy, trojany, robaki oraz inne złośliwe pliki; porównuje sygnatury z bazą. |
| DLP | Klasyfikuje dane i ogranicza utratę, nadużycie i nieautoryzowany dostęp; reguły token-based, regex-based, custom signature. |
| Application Control / Allow Listing | Inwentaryzuje aplikacje oraz zezwala, blokuje lub ogranicza konkretne procesy/usługi. |
| HIDS/HIPS | Monitoruje wewnętrzne działania hosta, pliki, logi, integralność obiektów i anomalie; HIPS może zapobiegać. |
| Communications Encryption | Szyfruje komunikację z oddziałami i użytkownikami zdalnymi (VPN/IPsec). |
| Email & Phishing Protection | Kontroluje nagłówki, treść i załączniki poczty przychodzącej i wychodzącej. |
| Logging & Monitoring | Zbiera naruszenia dostępu, nieudane logowania i inne zdarzenia do analizy na żywo lub później. |
| Device Control | Steruje dostępem do USB, nośników i urządzeń; wymusza politykę. |

HIDS/HIPS może przechowywać bezpieczną bazę obiektów i atrybutów wraz z sumami MD5, SHA-1 lub silniejszymi. Zmiana sumy może oznaczać modyfikację pliku, ale nie zawsze malware: zwykła zmiana ustawień również wywołuje zdarzenie. Silnik analizuje wzorce, słowa kluczowe, hashe, regex i sygnatury niestandardowe. WannaCry wykorzystywał podatności SMB w Windows; wzorce ataku mogą być użyte do detekcji. Host firewall filtruje ruch przychodzący/wychodzący pojedynczego hosta, a firewall sieciowy egzekwuje reguły na granicy segmentów. Sandbox jest izolowanym, odtwarzalnym środowiskiem do badania plików i kodu, w tym nieznanych zagrożeń oraz APT (Advanced Persistent Threat) o długim dwell time — okresie od naruszenia do wykrycia. Nie należy traktować sandboxa jako zamiennika pozostałych zabezpieczeń.

BYOD umożliwia wniesienie malware na USB lub utratę laptopa z poufnymi dokumentami. Policy enforcement pozwala blokować nieautoryzowane nośniki, wymuszać mocne hasła i ochronę danych. Przykładowe pakiety: Symantec Endpoint Protection, Check Point Endpoint Security, Kaspersky Endpoint Security, McAfee Endpoint Protection. Typowe funkcje: real-time protection, host firewall, application/device control, web protection, pełne szyfrowanie dysku, USB protection, EDR, sandbox, antispam/phishing, zero-day protection, antiransomware i scentralizowane zarządzanie.

## Ćwiczenia w tym dziale

- [CIT-01-LS1 — Bypassing an Antivirus Application — test EICAR](../labs/cit-01-ls1.md)
- [CIT-01-LS2 — ClamAV Portable Installation](../labs/cit-01-ls2.md)
- [CIT-01-LS3 — Creating YARA Rules](../labs/cit-01-ls3.md)
- [CIT-01-LS4 — Create a Whitelist Database — kontrola FP](../labs/cit-01-ls4.md)
