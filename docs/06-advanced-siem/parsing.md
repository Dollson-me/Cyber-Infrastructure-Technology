# Log parsing i field extraction

[← Dział](index.md) · [Spis wiki](../index.md)

Parsing przekształca tekst zdarzenia w pola klucz-wartość, np. `host=Johnd-PC`, umożliwiając filtrowanie z dużą granularnością. Regex extraction wyszukuje zmienne wzorce; delimited parsing dzieli po stałych separatorach. Niestandardowe logi mogą nie mieć automatycznie rozpoznanych nazw użytkownika, IP czy kodów HTTP. W Splunk: rozwiń reprezentatywne zdarzenie → Event Actions → Extract Fields → Regular Expression → zaznacz fragmenty, nazwij pola i sprawdź wygenerowany regex → wybierz dodatkowe przykłady, Preview, Save. Nazwy pól powinny być spójne między regułami i dashboardami. Przykładowe pola Apache: `ip_addr`, `date_time`, `request_method`, `request_url`, `status_code`, user agent i rozmiar odpowiedzi. Wynik ekstrakcji sprawdza się na wielu przykładach, w tym 200 i 404. Szczegóły: [laboratorium log parsing](../labs/cit-06-ls2.md).

## Ćwiczenia w tym dziale

- [CIT-06-LS1 — Log Query](../labs/cit-06-ls1.md)
- [CIT-06-LS2 — Log Parsing](../labs/cit-06-ls2.md)
- [CIT-06-LS3 — Search Operators](../labs/cit-06-ls3.md)
- [CIT-06-LS4 — Advanced Queries](../labs/cit-06-ls4.md)
