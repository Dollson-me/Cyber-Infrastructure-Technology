# SOAR — Cortex XSOAR (Demisto), triage i playbook

[← Dział](index.md) · [Spis wiki](../index.md)

SOAR (Security Orchestration, Automation and Response) to klasa systemów integrujących dane o incydentach z różnych źródeł i automatyzujących działania reakcji. Uzupełnia SIEM, nie zastępuje jego zbierania i korelacji logów. API pozwala łączyć SIEM, EDR, pocztę, AD, systemy zgłoszeń i inne narzędzia. Dashboard zapewnia wizualizację przebiegu, dowodów, root cause i metryk. Incident case management wspiera automatyczne otwieranie/zamykanie ticketów (np. Jira), pola, etykiety, typy incydentów i wskaźników.

**Triage** identyfikuje i priorytetyzuje alerty na podstawie istotności low/medium/high/critical oraz wrażliwości danych/funkcji. Automatyzacja powtarzalnych operacji daje analitykom więcej czasu na trudne przypadki, ale może powiększyć skutki FP. SOAR centralizuje kontekst i pozwala izolować endpointy przez API. Ważne decyzje mogą wymagać człowieka i uzgodnienia z właścicielem systemu.

**Playbook** to przepływ warunkowych działań automatycznych lub półautomatycznych. Cortex XSOAR (wcześniej Demisto): Playbooks → + New Playbook. Integracje używane w przykładowym scenariuszu: SMTP do wysyłania, POP3/Exchange do analizy odpowiedzi, AD do wygaszenia hasła lub wyłączenia konta, syslog do powiadomienia IT.

```mermaid
flowchart TD
  A[10 nieudanych logowań] --> B[Powiadom użytkownika]
  B --> C{Potwierdził reset?}
  C -->|Tak| D[Wymuś zmianę hasła zgodnie z polityką]
  C -->|Nie| E[Weryfikacja SOC / IT]
  E --> F{Kolejny incydent lub ryzyko wysokie?}
  F -->|Tak| G[Kontrolowana blokada konta]
  F -->|Nie| H[Zgłoszenie i dalsza analiza]
```

Przykład koncepcyjny obejmuje 10 nieudanych logowań, mail z prośbą o reset, zgłoszenie IT, sprawdzenie wcześniejszych incydentów i ewentualne wyłączenie konta. Przed akcjami krytycznymi określ warunki akceptacji i rollback. Microsoft Sentinel i playbooki do automatyzacji threat response to dodatkowe rozwiązanie; KQL (Kusto Query Language) służy do analiz logów w ekosystemie Microsoft.

## Ćwiczenia w tym dziale

- [CIT-07-LS2 — Dashboards](../labs/cit-07-ls2.md)
- [CIT-07-LS3 — Integrating Demisto in Splunk](../labs/cit-07-ls3.md)
