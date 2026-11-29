# Weryfikacja

Data: 2026-11-11.

## Wykonane sprawdzenia

Przed pierwszą instalacją wykonano oficjalny quick_validate.py, sprawdzenie odsyłaczy, metadanych i braku niedokończonych TODO oraz potwierdzono zapis całej paczki w koncie ChatGPT. Repo RybCode wykorzystano wyłącznie do odczytu.

W kopii GitHub zachowano instrukcje i szablony, a z metadanych pominięto automatyczną ikonę platformy. Sprawdzono kompletność plików i cele odsyłaczy.

## Przegląd reguł według scenariuszy

Tabela dokumentuje analizę instrukcji, nie niezależny test zachowania modelu.

| Scenariusz | Reguła |
|---|---|
| Mały eksperyment bez repo | PM i potrzebny etap, bez wymuszania pełnego zespołu |
| Gra edukacyjna | Role dobrane do gry; brak odziedziczonej specyfikacji witryny i zgody na kontakt z marką |
| Niepodane repo | Zebranie brakującego repo/materiałów i ustalenie praw przed zapisem |
| Odpowiedź „A” | Akceptacja przedstawionego wyboru w jego granicach |
| Wznowienie specjalisty | Celowany odczyt i własny istniejący dokument |
| Zadanie Codexa | Jeden prompt, krótki status w PM, brak TASK |
| Częściowe dowody lub nowy head PR | Odbiór dokładnej wersji z jawnymi ograniczeniami |
| Merge uruchamia pierwszą publikację | Zgoda na wynik i sprawdzenie skutku przed merge |
| Zmiana kierunku | Tylko dotknięty zakres; docs/ aktualizuje zespół, dokumenty główne Codex |
| Local → Cloud | Weryfikacja zachowania bajtów i dostępności materiałów |
| Równoległość | Podział plików, baza i kolejność integracji, bez podagentów |
| Błąd GitHub | Zatrzymanie operacji i dokładny komunikat bez sekretów |
| Diagnoza bez nowych informacji | Fakty, sprawdzenia i opcje zamiast zapętlenia |
| Odrzucona propozycja | Brak powrotu jako zadanie lub zastępcza kampania testów |

## Ograniczenia

Nie wykonano niezależnego testu w nowych rozmowach modelu, pełnego projektu z tym skillem ani testu na drugim komputerze i telefonie. Pierwsze użycie pozwoli ocenić potrzebne korekty.

## Aktualizacja 2026-11-29 — jeden dokument PM w repo

Zgłoszenie z rzeczywistego użycia: PM prowadził jedynie brief w chmurze mimo dostępnego repo. Właściciel wybrał jeden plik PM zamiast osobnych plików briefu, decyzji i konfiguracji. Doprecyzowano `docs/00_PROJECT_MANAGER.md`, moment pierwszego zapisu, późniejsze aktualizacje i przeniesienie potwierdzonych ustaleń z briefu. Start kieruje również do instrukcji PM; szablon obejmuje cel, brief, decyzje, plan i zadania, status, konfigurację, uprawnienia oraz mapę dokumentów. Zaktualizowano odsyłacze dla specjalistów i Codexa.

Sprawdzenia: oficjalny `quick_validate.py` zakończył się wynikiem `Skill is valid!`; `git diff --check` nie wykazał problemów; wszystkie 9 lokalnych odsyłaczy Markdown prowadziło do istniejących plików. Metadane i nazwa wywołania pozostały zgodne z zakresem skilla.

Poniżej ręczny przegląd reguł, nie test zachowania nowej rozmowy modelu:

| Scenariusz | Wymagane zachowanie po zmianie |
|---|---|
| Repo i przyznana zgoda na zapis | Pierwszy spójny zestaw ustaleń trafia do jednego dokumentu PM przez gałąź i PR, bez czekania na pełną specyfikację |
| Podział dokumentacji PM | Brief, decyzje, plan, stan, konfiguracja i mapa są sekcjami jednego pliku; brak nowych docs/DECISIONS.md i docs/README.md |
| Projekt bez repo | Tymczasowy brief i dalsza rozmowa; bez samowolnego tworzenia repo |
| Dostęp tylko do odczytu | Wyjaśnienie brakującej zgody lub możliwości; bez domniemania uprawnień |
| Zgoda już udzielona | Wykonanie zapisu bez powtarzania pytania |
| Starszy projekt z inną strukturą | Odczyt właściwych źródeł; konsolidacja tylko w uzgodnionym zakresie, bez samowolnego usuwania i zmiany ID |
| Dotychczas tylko brief w chmurze | Porównanie ze stanem repo, przeniesienie potwierdzonych ustaleń do pliku PM i zachowanie pytań otwartych |
| Brak zgody na merge | Autoryzowany PR pozostaje do scalenia; brak twierdzenia, że dokument jest już na main |
| Dalsze decyzje i zlecenia | Aktualizacje sekcji spójnymi partiami, najpóźniej przed przekazaniem pracy lub zamknięciem etapu |
| Częściowo ustalony produkt | Zapis uzgodnionej części bez pozornej akceptacji reszty i bez zamykania etapu |
| Specjaliści i Codex | Każdy specjalista utrzymuje własne opracowanie, dokumenty wykonawcze pozostają u Codexa; pełny prompt pozostaje w rozmowie |

Nie zmieniano dokumentacji żadnego projektu korzystającego ze skilla. Nie przeprowadzono niezależnego testu modelu ani automatycznego uruchamiania innych rozmów.
