# Identyfikacja wizualna — założenia

Status: projekt 2.1 zapisany do przeglądu.

## Charakter

Nowoczesne muzeum i archiwum, nie portal turystyczny ani festynowy. Subtelna faktura papieru, naturalne barwy, spokojna typografia i światło wokół materiałów historycznych. Bez dekoracyjnego złota, sztucznego postarzania i nieuzasadnionych ornamentów folklorystycznych.

| Token | Kolor | Zastosowanie proponowane |
| --- | --- | --- |
| papier | #E9E4D8 | główne tło |
| atrament | #292D2B | tekst i kontrast |
| las | #435449 | nawigacja, akcenty |
| morze | #435D6C | biblioteka, atlas |
| drewno | #80604E | akcenty kultury materialnej |

Kontrast tekstu i stanów interaktywnych sprawdzić przed zatwierdzeniem. Kolor nie jest jedynym nośnikiem znaczenia. Nagłówki szeryfowe; tekst i interfejs czytelne, z obsługą polskich, kaszubskich i historycznych znaków. Wybrano systemowe stosy Georgia / Times New Roman oraz system-ui / Segoe UI. Brak dystrybucji fontów i zewnętrznych żądań. Obsługę znaków historycznych należy sprawdzać dla konkretnych cytatów.

## Strona główna

Nazwa i hasło projektu, klarowne wprowadzenie, nawigacja po tematach, wyróżnione źródło, zaproszenie do biblioteki i opis metody. Materiał główny tylko po ustaleniu pochodzenia i praw; bez niego stosujemy kompozycję typograficzną zamiast fikcyjnej fotografii. Nie obiecujemy dostępności niegotowych działów.

## Podstrony

Artykuł — czytelna kolumna tekstu, przypisy i kontekst regionalny.
Biblioteka — metadane, filtr, odnośniki do legalnie dostępnych egzemplarzy.
Galeria — obiekt, podpis, sygnatura i prawa.
Atlas — mapa, czas, legenda, źródła i granice niepewne.
Język — zapis historyczny, warianty, lokalizacja, odniesienie do źródła.

Spójny nagłówek i stopka, ale indywidualne układy działów. Powrót na górę dłuższych stron, obsługa klawiaturą, widoczne skupienie, tekst alternatywny, semantyczne nagłówki, poszanowanie preferencji ograniczenia animacji. Brak automatycznie odtwarzanych mediów. Projekt mobilny bez przewijania poziomego; mapy i skany z dostępnymi opisami tekstowymi.

## Technika — decyzja wstępna

Lekki statyczny HTML/CSS/JS na GitHub Pages, bez obowiązkowego frameworka i backendu. Adresy względne do katalogu projektu. Wersjonowanie w Git; zoptymalizowane media, ładowanie leniwe poza pierwszym ekranem, metadane SEO, czytelne trwałe adresy. Rozbudowę o generator statyczny rozważymy przy większej liczbie artykułów. Wdrożenie i testy pozostają do wykonania.

## Projekt 2.1 — makieta i znak

- [Makieta HTML](design/makieta-2-1.html): typograficzny hero, kontrastowa plansza bibliograficzna, sześć obszarów badań, osobna sekcja biblioteki i metody. Działy są zapowiedziami, nie fikcyjnymi artykułami.
- [Znak SVG](design/znak.svg): otwarta księga w ramie; współczesny znak projektu, nie historyczny symbol kaszubski. Logotyp tekstowy obok znaku.
- Dodatkowe tokeny: jasny papier #F7F4EC, linia #B8B8AC. Kontrast podstawowych par obliczono: #292D2B / #E9E4D8: 11.00:1; #435449 / #E9E4D8: 6.36:1; #F7F4EC / #435449: 7.34:1; #F7F4EC / #435D6C: 6.32:1; #80604E / #F7F4EC: 5.16:1. To nie jest pełny audyt dostępności.
- Na razie świadomie zrezygnowano z fotografii. Plansza bibliograficzna jest oznaczoną autorską kompozycją, nie reprodukcją okładki. Weryfikacja praw i wybór autentycznych ilustracji pozostają otwarte.
- Makieta ma breakpointy 760 i 430 px, nawigację kotwicową, link pomijający nagłówek, widoczny focus i ograniczenie ruchu. Testy renderowania i docelowa nawigacja pozostają do wykonania. Nie jest to wdrożenie Pages.

## Architektura 2.2

Prototyp nawigacji znajduje się w docs/, z osobnym CSS i znakiem. Zachowano makietę 2.1 jako punkt odniesienia dla docelowej strony głównej. Dwie grupy nawigacyjne: Dziedzictwo i Archiwum. Szczegóły w ARCHITECTURE.md.

## Etap 2.3 — strona główna

Makieta 2.1 stała się podstawą strony głównej w docs/index.html. Dodano powiązania z istniejącymi działami, biblioteką i archiwum. Plansza tytułowa jest kompozycją typograficzną, nie skanem okładki. Dodano odnośnik do katalogu RCIN; nie publikujemy reprodukcji bez kontroli pochodzenia i praw. Aktywacja Pages oraz testy przeglądarkowe pozostają otwarte.

## Wzorzec karty publikacji 2.4.1

Dwukolumnowe otwarcie, pas metadanych, boczny spis sekcji, numerowane części i przypisy z odnośnikami; na telefonie jedna kolumna. Osobny CSS publication.css. Plansza typograficzna jawnie nie jest reprodukcją; lokalne skany pozostają otwarte.

## Wzorzec biografii 2.4.2

Układ redakcyjny z pasem faktów, chronologicznym wykazem prac, boczną nawigacją i osobnym porównaniem sprzecznych świadectw. CSS biography.css. Cytat typograficzny jest oznaczony jako cytat, a nie reprodukcja portretu. Dostosowanie do telefonu przez jedną kolumnę; testy wizualne pozostają otwarte.

## Wzorzec artykułu o odzieży 2.4.3

Kompozycja redakcyjna z osobnym CSS clothing.css, zestawieniem regionów, umownymi próbkami barw, bocznym spisem treści i aparatem dowodowym. Geometryczna dekoracja nie przedstawia historycznego haftu. Nie publikujemy niezweryfikowanej ikonografii. Na telefonie układ jednokolumnowy.

## Wzorzec karty zabytku 2.4.4

Ciemna kompozycja muzealna, tablica metrykalna, pas kluczowych faktów, wymiary, schemat składników, wyniki badań i odnośniki do dokumentacji. Osobny CSS object.css; jednokolumnowa wersja mobilna. Bez imitacji zdjęcia; po pozyskaniu uprawnionych fotografii dodać sekcję oglądania detali.

## Wzorzec karty mapy 2.4.5

Morski nagłówek, rozróżnienie daty danych i wydania, pełnoszeroki panel rastra z przyciskami powiększania, przewijaniem oraz linkiem awaryjnym. Oryginalny raster zewnętrzny, bez georeferencji. CSS historical-map.css, JS historical-map.js. Tekstowy opis ograniczeń i źródeł; testy wizualne otwarte.
