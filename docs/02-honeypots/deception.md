# Honeypots — strategia, architektura, honeytokens

[← Dział](index.md) · [Spis wiki](../index.md)

## Honeypot
Honeypot to kontrolowana przynęta: usługa lub system naśladujący prawdziwy zasób, której celem jest wykrywanie nieautoryzowanej aktywności, rejestrowanie działań oraz zbieranie danych do analizy i poprawy zabezpieczeń. Przynęta może zawierać fikcyjne IP, użytkowników, hasła i dane oraz symulować podatności lub niepotrzebnie włączone usługi. Dotknięcie pułapki generuje alert dla SOC. Pułapki mogą być rozmieszczone na stacjach, serwerach, bazach, pamięci masowej i sprzęcie sieciowym; także w DMZ i VLAN-ach. Ich wiarygodność ma znaczenie: zbyt wiele oczywistych podatności lub nierealistyczny banner zdradza symulację. Ochrona bazuje na założeniu, że nie wszystkie próby dostępu da się powstrzymać na granicy. Honeypot wspiera wykrywanie lateral movement i APT, nie jest zamiennikiem kontroli prewencyjnych.

| Typ | Charakterystyka |
|---|---|
| Production honeypot | W sieci produkcyjnej, łatwiejszy w utrzymaniu, często low-interaction; mniej informacji, ale mało FP, symuluje realne usługi. |
| Research honeypot | Badanie metod i potencjalnych przyszłych zagrożeń; złożony i kosztowny, spotykany m.in. w instytucjach badawczych/rządowych. |
| Low-interaction | Emuluje wybrane protokoły i porty, małe zużycie zasobów, ograniczona obserwacja zaawansowanych działań. |
| High-interaction | Pełny system i wiele usług, dokładny rejestr działań, większy koszt i ryzyko przejęcia; VM ułatwia przywrócenie. |

Plan rozmieszczenia: w każdym istotnym segmencie umieścić co najmniej jedną przynętę; przykładowa heurystyka to około 1/3 liczby realnych hostów (10 stacji → 3 pułapki), przy małym budżecie 1–2 na VLAN. Nie jest to obowiązkowa norma. Izoluj pułapki, ogranicz ich możliwość inicjowania połączeń, przechowuj logi poza nimi.

## Honeytokens i canary traps
Honeytoken to sztuczny rekord lub zasób IT, np. fałszywy login, adres e-mail, rekord w bazie, strona, cookie, plik wykonywalny, osadzony link phone-home, web beacon. Użycie tokena jest sygnałem do analizy źródła i działań. Canary trap identyfikuje wyciek przez unikalne, nieznacznie różniące się kopie dokumentu wysyłane do uprawnionych osób; oznaczenie może być ukryte w pikselach lub metadanych. Nie zatrzymuje automatycznie wycieku, ale ułatwia ustalenie jego pochodzenia. Używaj syntetycznych danych i polityki prywatności.

## Ryzyko rozpoznania
Niewiarygodne bannery, identyczne nazwy, wersje, charakterystyczny uptime lub artefakty (np. nazwa `kippo.cfg`) mogą wskazywać na przynętę. Projekt powinien zachować spójność z rzeczywistym środowiskiem. Nie umieszczaj realnych sekretów w pułapce.

## Ćwiczenia w tym dziale

- [CIT-02-LS1 — Honeypot Placement](../labs/cit-02-ls1.md)
- [CIT-02-LS2 — Set Up a Modern Honey Network (MHN)](../labs/cit-02-ls2.md)
- [CIT-02-LS3 — Valhala Honeypot](../labs/cit-02-ls3.md)
