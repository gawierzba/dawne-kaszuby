# Architektura serwisu — etap 2.2

## Organizacja

Dwa obszary nawigacji: sześć działów tematycznych (dziedzictwo) oraz cztery narzędzia przekrojowe (archiwum). O projekcie pozostaje oddzielną sekcją informacyjną. Strona główna jest wspólnym wejściem. Nie tworzymy powielonych artykułów w różnych działach: pojedynczy rekord może być przywołany w kilku kontekstach przez ID i odnośnik.

| Adres względny | Dział | Etap | Stan |
| --- | --- | --- | --- |
| / | Dawne Kaszuby | 2 | gotowa do wdrożenia |
| /ludnosc-i-terytorium/ | Ludność i terytorium | 4 | planowany |
| /dawny-ubior/ | Dawny ubiór | 5 | planowany |
| /kultura-materialna/ | Kultura materialna | 6 | planowany |
| /kultura-spoleczna/ | Kultura społeczna | 7 | planowany |
| /kultura-duchowa/ | Kultura duchowa | 8 | planowany |
| /jezyk/ | Dawna kaszubszczyzna | 9 | planowany |
| /biblioteka/ | Biblioteka | 3 | prototyp |
| /atlas/ | Atlas historyczny | 10 | planowany |
| /galeria/ | Galeria historyczna | 11 | planowany |
| /encyklopedia/ | Encyklopedia | 12 | planowany |
| /o-projekcie/ | O projekcie | 2 | prototyp |

Adresy są względem katalogu witryny, nie domeny (np. GitHub Pages może używać prefiksu /dawne-kaszuby/). Nazwy adresów ASCII, małe litery, łączniki; katalog + index.html. Zmiana tytułu nie zmienia automatycznie adresu; przy zmianie adresu zachować przekierowanie lub stronę odsyłającą. Identyfikatory są niezmienne.

## Układ repozytorium i wdrożenie

- docs/ — wyłącznie publiczna część przyszłej witryny (na razie prototyp); planowana publikacja Pages z main /docs.
- docs/assets/css/ — wspólna warstwa stylu; dodatkowe style działów później.
- docs/assets/img/ — tylko materiały dopuszczone do publikacji.
- docs/data/ — publiczne metadane; nigdy nie umieszczać tam prywatnych notatek ani niezweryfikowanych reprodukcji.
- design/ — zachowane wcześniejsze makiety, poza katalogiem wdrożenia.
- dokumenty Markdown w korzeniu — dokumentacja projektu.

W etapie 2.2 strony są statyczne, dostępne bez JS i oznaczone noindex. Wszystkie 12 adresów mają realne pliki, 9 sekcji planowanych jest jawnie opisanych jako zapowiedzi. Etap 2.3 zastąpił prototyp strony głównej projektem docelowym. Aktywacja Pages pozostaje otwarta. Strona główna ma metadane do indeksowania, a pozostałe strony zachowują noindex do chwili opracowania. Nie publikować pustych działów jako gotowych; noindex dla zapowiedzi pozostaje do czasu opracowania. Nie wymaga to serwera aplikacji.

Manifest docs/data/routes.json jest rejestrem adresów i statusów. Nawigacja jest obecnie zapisana w HTML (bez JS); przy zmianie manifestu uaktualnić wszystkie strony. Generator statyczny będzie uzasadniony wraz ze wzrostem liczby stron. Nie ma jeszcze automatycznej synchronizacji. Docelowe ścieżki szczegółowe: biblioteka/<slug>/, <dzial>/<slug>/, atlas/<slug>/, galeria/<slug>/, encyklopedia/<slug>/ — nie są jeszcze utworzonymi adresami. Wyszukiwarkę uruchamiamy dopiero po zbudowaniu indeksu treści, nie dodajemy niedziałającego pola.

## Model danych

Rejestr docs/data/registry.json ma wersję 1, jeden rekord bibliograficzny i puste kolekcje pozostałych typów. Brak danych oznacza brak rekordu, nie fikcyjną wartość. Każdy wpis ma unikalny id. Dodatkowe typy PER (osoba), LEX (hasło językowe), MAP (mapa) rozszerzają wcześniejszy schemat. Numery nigdy nie są przydzielane ponownie.

| Kolekcja | Wzorzec ID (regex) | Pola przewidziane poza id |
| --- | --- | --- |
| sources | DK-SRC-[0-9]{4,} | title, authors, publicationPlace, publicationYear, language, verification, access, publicUrl, rights |
| evidence | DK-EVD-[0-9]{6,} | sourceId, claim, witnessType, printedPage, digitalPage, observationPlace, observationDate, originalText, translation, verification, note |
| articles | DK-ART-[0-9]{6,} | title, slug, section, evidenceIds, sourceIds, updated, publicationStatus |
| objects | DK-OBJ-[0-9]{6,} | title, sourceIds, rights, provenance, date, placeIds |
| places | DK-LOC-[0-9]{6,} | name, historicalNames, sourceIds, dateRange, geometry, geometryUncertainty |
| people | DK-PER-[0-9]{6,} | name, sourceIds, dateRange |
| terms | DK-LEX-[0-9]{6,} | originalForm, meaning, placeIds, sourceIds, evidenceIds, verification |
| maps | DK-MAP-[0-9]{6,} | title, sourceIds, dateRange, rights, geometryUncertainty |

Relacje: evidence.sourceId -> sources; articles.evidenceIds -> evidence; sourceIds -> sources; placeIds -> places; terms.evidenceIds -> evidence. Pola wielowartościowe są tablicami ID; brak wiedzy w polu skalarnym to null, nie domysł. Pole verification (status odczytu) nie jest oceną prawdziwości świadectwa; typ przekazu i niepewność zapisujemy oddzielnie. Prawa do ilustracji i źródła są oddzielne od statusu dostępu. Data publikacji i data obserwacji nie są zamienne. Geometria historyczna wymaga źródła, okresu i zakresu niepewności. Nie wstawiamy współczesnych granic jako historycznych.

Rejestr publiczny nie może zawierać ścieżek prywatnych, pełnych roboczych transkrypcji ani materiałów bez ustalonego prawa do publikacji. Rekord bibliograficzny DK-SRC-0001 zawiera odnośnik do publicznego opisu RCIN (publicUrl); nie udostępniamy własnej kopii roboczej. Rozbudowa i pełna walidacja rekordów merytorycznych w etapach 2.5 i 3.

## Nawigacja i dostępność

Stały nagłówek z oboma grupami odnośników, ścieżka nawigacyjna na podstronie, stopka i powrót na górę, semantyczne nagłówki, link pomijający menu, widoczny focus, układ mobilny bez obowiązkowego JS. Status planowany jest opisany tekstowo. Kontrola odnośników i unikalności ID na tym etapie jest statyczna; testy przeglądarkowe, dostępność i SEO przy wdrożeniu.
