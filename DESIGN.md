# Identyfikacja wizualna — założenia

Status: kierunek ustalony, projekt szczegółowy w podetapie 2.1.

## Charakter

Nowoczesne muzeum i archiwum, nie portal turystyczny ani festynowy. Subtelna faktura papieru, naturalne barwy, spokojna typografia i światło wokół materiałów historycznych. Bez dekoracyjnego złota, sztucznego postarzania i nieuzasadnionych ornamentów folklorystycznych.

| Token | Kolor | Zastosowanie proponowane |
| --- | --- | --- |
| papier | #E9E4D8 | główne tło |
| atrament | #292D2B | tekst i kontrast |
| las | #435449 | nawigacja, akcenty |
| morze | #435D6C | biblioteka, atlas |
| drewno | #80604E | akcenty kultury materialnej |

Kontrast tekstu i stanów interaktywnych sprawdzić przed zatwierdzeniem. Kolor nie jest jedynym nośnikiem znaczenia. Nagłówki szeryfowe; tekst i interfejs czytelne, z obsługą polskich, kaszubskich i historycznych znaków. Dobór konkretnych fontów i licencji odłożony do 2.1. Bez obowiązkowego pobierania zewnętrznych fontów.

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
