# Physical Security — warstwy, kontrola dostępu i nadzór

[← Dział](index.md) · [Spis wiki](../index.md)

Bezpieczeństwo fizyczne chroni ludzi, sprzęt, dane i infrastrukturę przed dostępem nieuprawnionym, uszkodzeniem i katastrofami. Nawet najlepszy firewall nie zapobiega kradzieży dysku z niezabezpieczonej serwerowni. Obrona warstwowa wykorzystuje różnorodne kontrole, z własnymi mechanizmami uwierzytelniania: perymetr, teren, wejścia, pomieszczenia, szafy i zasoby. Projekt uwzględnia lokalizację, topografię, klimat, grunt, bliskość dróg, kolei i lotnisk, służby ratunkowe, konstrukcję, zasilanie i komunikację.

Kontrola dostępu: strefy z różnymi przeznaczeniami, wejścia zewnętrzne/główne/drugorzędne, karty, PIN, biometria, transpondery, zamki, klucze i ślad audytowy prób udanych i nieudanych. Master key ułatwia administrację, lecz zwiększa konsekwencje utraty; potrzebne są procedury dystrybucji i inwentaryzacji kluczy. Zamki opóźniają intruza, nie są nieprzekraczalne. Zagrożenia obejmują manipulację zamkiem i siłowe naruszenie drzwi; dobieraj certyfikowane zabezpieczenia, osłony i alarmy.

Ogrodzenia są barierą fizyczną i psychologiczną, smart fences mają czujniki. Bollards (słupki antynajazdowe) chronią wejścia przed pojazdami. Oświetlenie z nakładającymi się strefami, szczególnie przy wejściach, z redundancją zasilania; nie oślepiać straży. Natural access control wykorzystuje roślinność, ścieżki, bramy, oświetlenie i oznaczenia do kierowania ruchem do właściwych wejść. Okna: standardowe szkło, akryl, warstwa laminowana/wzmacniająca; dobór do ryzyka.

## Surveillance / CCTV
CCTV (Closed-Circuit Television) przekazuje obraz do ograniczonego grona odbiorników, a nie publicznie. Komponenty: kamera, nadajnik, odbiornik, rejestrator i monitor; działa wewnątrz i na zewnątrz. Kamery potrzebują światła i uzupełnienia innymi środkami. Monitoring wymaga procedur reakcji, zasad retencji i ochrony prywatności.

## Fizyczne IDS
| Czujnik | Zasada |
|---|---|
| Elektromechaniczny | Zmiana/przerwanie obwodu, kontaktron, płyta naciskowa |
| Fotoelektryczny | Przerwanie wiązki światła |
| PIR | Zmiana promieniowania podczerwonego związana z ruchem |
| Akustyczny | Dźwięki wskazujące na naruszenie |
| Detektor falowy | Zmiana wzorca sygnału powrotnego |
| Proximity/capacitance | Naruszenie pola w pobliżu czujnika |

Patrole i ochroniarze wykrywają tailgating, szybko reagują i odstraszają, ale wymagają szkolenia, kosztują i mogą ulec socjotechnice. Psy mają wyczulony węch/słuch i można je szkolić, lecz wymagają przewodnika i nie zastąpią samodzielnych kontroli. Access logs (czas, ID, sukces/porażka) pomagają w śledztwie i forensics; wymagają okresowego przeglądu, nie zapobiegają samodzielnie wejściu.

## Ćwiczenia w tym dziale

- [CIT-09-LS1 — Securing a Home](../labs/cit-09-ls1.md)
- [CIT-09-LS2 — Securing an Office Building](../labs/cit-09-ls2.md)
- [CIT-09-LS3 — Securing a Military Facility](../labs/cit-09-ls3.md)
