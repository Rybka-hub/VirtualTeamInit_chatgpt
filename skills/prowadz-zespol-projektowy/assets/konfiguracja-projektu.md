# 00 — Project Manager — układ jednego dokumentu

Użyj w `docs/00_PROJECT_MANAGER.md` lub istniejącym odpowiedniku po pierwszych spójnych ustaleniach. To jeden plik PM; brief, decyzje, plan, konfiguracja i mapa są jego sekcjami, a nie dodatkowymi plikami. Dobierz potrzebne pola do etapu. Brak uzgodnienia oznacz jawnie; nie wypełniaj go domyślną zgodą ani pustymi rozdziałami.

## Cel i brief

- Projekt, cel, odbiorcy i pierwszy wynik: {przyjęte ustalenia}.
- Granice i najważniejsze ograniczenia: {ustalenia}.
- Uzgodnione wymagania ogólne: {bieżąca treść; szczegóły specjalistyczne przez odsyłacze}.
- Repo i wspólna gałąź: {właściwy adres i gałąź albo brak repo}.
- Zespół: Work Cloud w Projects; wykonanie: Codex Local/Cloud, po sprawdzeniu dostępu.

## Aktualny stan i plan

- Etap, data i status: {w toku / oczekiwanie / odebrany zakres}.
- Najbliższy wynik i następny krok: {konkretne działanie i rola}.
- Blokady lub wybory potrzebne teraz: {rzeczywiste zależności; bez domniemania zgód}.

| Działanie lub zlecenie | Odpowiedzialna rola | Status i zależności | Wynik lub PR |
|---|---|---|---|
| {krótki cel, bez pełnego promptu} | {rola} | {stan} | {faktyczny wynik lub oczekiwanie} |

## Decyzje produktu

| ID | Przyjęty wybór | Źródło akceptacji | Granice i uzasadnienie | Zastępuje / zastąpiona przez |
|---|---|---|---|---|
| {stały identyfikator} | {wyłącznie potwierdzony wybór} | {odpowiedź właściciela i data lub dostępne źródło} | {zakres} | {jeśli dotyczy} |

Odróżniaj propozycje i nierozstrzygnięte kwestie od przyjętych decyzji. Szczegółowe wymagania i analizy linkuj do dokumentu właściwego specjalisty. Nie kopiuj jego opracowania.

## Mapa dokumentów

| Dokument lub obszar | Właściciel | Status i zastosowanie |
|---|---|---|
| {ten dokument; domyślnie `docs/00_PROJECT_MANAGER.md`} | PM | Bieżący brief, stan, plan, decyzje, konfiguracja i mapa |
| {plik powołanej roli} | {rola} | {istnieje / oczekiwana ścieżka; bieżący zakres} |
| Dokumenty główne | Codex | Stan wykonania i obsługa; aktualizacje według potrzeby |
| `implementation/`, jeżeli potrzebne | Codex | Raporty i dowody wykonawcze |

Nie twórz plików dla wszystkich możliwych ról. Mapa nie jest potwierdzeniem istnienia oczekiwanego dokumentu. Pierwsze spójne ustalenia zapisz w dokumentacji PM, gdy repo i potrzebne uprawnienia są dostępne; sam brief w chmurze nie wykonuje tego obowiązku.

## Uprawnienia i integracja

| Operacja | Przyjęty zakres albo status „do uzgodnienia” | Źródło |
|---|---|---|
| Pracownik: własne pliki, gałąź, commit, push i PR | {zakres} | {jawna zgoda} |
| PM: własny dokument, gałąź, commit, push i PR | {zakres} | {zgoda} |
| PM: merge dokumentacji i kodu po przeglądzie | {zakres} | {zgoda} |
| Codex: commit, push i PR | Według konkretnego promptu | Prompt przekazany przez właściciela |
| Usuwanie gałęzi lub plików | {zakres lub brak zgody} | {źródło} |
| Pierwsza publikacja | Zgoda na konkretny wynik | {źródło, gdy udzielona} |
| Kolejne publikacje i faktyczny skutek merge | {ręcznie / automatycznie / jeszcze nie ustalono} | {źródło} |
| Płatne zasoby i publiczny dostęp | {konkretny zakres lub brak zgody} | {źródło} |

Nie zamieniaj propozycji z szablonu w przyjęte decyzje. Niewymagane jeszcze wybory można pozostawić nieustalone; nie wolno wykonywać zależnej operacji, zanim zostaną rozstrzygnięte. Konieczne dla zamknięcia etapu odłożenie uzgodnij z rolą i momentem powrotu.
