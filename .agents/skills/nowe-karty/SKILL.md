---
name: nowe-karty
description: Generuj kolejne karty zwykłe do Edi’s Quest Log z ilustracjami fantastycznych slime’ów i opisami muzycznymi dla dziecka. Przygotuj podgląd do zatwierdzenia, iteruj po feedbacku i dodaj zaakceptowane karty do aplikacji. Używaj na hasło $nowe-karty lub prośbę o kolejną paczkę kart.
---

# Nowe karty do Edi’s Quest Log

Domyślnie przygotuj **6 kolejnych kart zwykłych**. Wywołanie skilla uruchamia przygotowanie propozycji. Pokaż ilustracje wraz z opisami i zapytaj o akceptację przed dodaniem ich do aplikacji. Jeśli użytkownik już zatwierdził daną wersję, przejdź do integracji bez ponownego pytania.

## Ustal punkt startowy

- Przeczytaj aktualne `src/cards.ts`, sposób ujawniania kart i `cardUrl` w `src/main.tsx` oraz reguły `.card-art` w `src/style.css`.
- Sprawdź propozycje `discovery/karty-zwykle-*.html` i grafiki `public/art/`. Numerację wyznacz z bieżącej liczby kart zwykłych. Zachowaj istniejące identyfikatory i kolejność.
- Obejrzyj kilka zaakceptowanych ilustracji, zwłaszcza ostatnią paczkę. Aktualny styl odczytaj z repozytorium. Punktem odniesienia są m.in. Tryl, Tenuto, Accelerando i Fermata.
- Jeśli istnieje niedokończona paczka odpowiadająca prośbie, kontynuuj ją. Przy nowej paczce dobierz inne terminy i sceny. Karty specjalne wymagają osobnej prośby i odczytania ich aktualnego modelu danych.

## Dobierz terminy i napisz treść

Wybierz pojęcia przydatne dziecku uczącemu się gry na fortepianie, około 9–10 lat. Unikaj powtórzeń istniejących kart i synonimów uczących dokładnie tego samego. Zachowaj różnorodność dynamiki, tempa, artykulacji, rytmu i zapisu nutowego.

Dla każdej karty przygotuj dane zgodne z aktualnym typem `Card`:

- `id` — stabilny, unikatowy slug ASCII.
- `name` — poprawna nazwa terminu.
- `detail` — krótka kategoria i znaczenie, np. `Tempo · coraz szybciej`.
- `description` — polski opis w drugiej osobie. Najpierw wyjaśnij, co robisz przy instrumencie, następnie dodaj pasującą metaforę zaczynającą się np. od „Wyobraź sobie, że…”. Zwykle wystarczą 2–3 krótkie zdania.
- `wiki` — działający adres artykułu odpowiadającego pojęciu, zgodny ze sposobem użycia tego pola w aplikacji.

Wzorzec tonu: „Gdy widzisz accel., stopniowo przyspieszaj. Wyobraź sobie, że nabierasz rozpędu na rampie, żeby wystrzelić w kosmos.” Dla trylu zachowaj porównanie do przeskakiwania **między dwoma klawiszami**. Metafora ma wyjaśniać prawdziwą zasadę muzyczną i odpowiadać ilustracji.

Zweryfikuj znaczenia w wiarygodnych materiałach dydaktycznych, np. Open Music Theory lub materiałach edukacyjnych Yamaha. Sprawdź docelowe linki do Wikipedii. Zapisz wykorzystane źródła w podglądzie.

## Zaprojektuj i wygeneruj ilustracje

Użyj dostępnego narzędzia generowania obrazów. Jeśli środowisko udostępnia skill `imagegen`, zastosuj jego instrukcje. Jeśli generowanie jest niedostępne, powiedz, czego brakuje; nie przedstawiaj promptów jako gotowych ilustracji.

Kierunek artystyczny:

- Oryginalne fantastyczne stworzenia w duchu slime’ów, Pokémonów i Slime Rancher. Wyraziste sylwetki, emocje, sprężyste lub galaretowate materiały i przyjazny świat gry. Inspiracje służą językowi wizualnemu, bez kopiowania istniejących postaci.
- Korzystaj z zaakceptowanych grafik jako referencji stylu. Każda nowa karta powinna mieć własną sylwetkę, akcję, rekwizyt i otoczenie. Unikaj realistycznych zwierząt oraz odtwarzania poprzednich scen z nowym kolorem.
- Zróżnicuj palety całej paczki. Połącz ciepłe i chłodne kolory, jasne sceny dzienne i inne scenerie stosownie do pojęć. Cała paczka nie może sprowadzać się do fioletu i turkusu.
- Zachowaj czytelność w miniaturze. Bohater i akcja objaśniają termin; otoczenie dopełnia pomysł. Przykładowo zaakceptowana Fermata medytuje na rozświetlonej polance w puszczy, a Arpeggio skacze po fantastycznych technologicznych schodach.
- Kwadratowy kadr wypełniony ilustracją aż do krawędzi, bez pasów i ramek. Twarz, gest i kluczowe rekwizyty mieszczą się w środkowych około 70–75% kadru, aby pozostały widoczne po przycięciu w `.card-art`. Bez napisów, znaków wodnych i logotypów.

Przygotuj osobny artwork dla każdej karty. Obejrzyj wszystkie wyniki i popraw te, które źle tłumaczą termin, powtarzają poprzednią kartę lub gubią istotne elementy przy kadrowaniu.

## Pokaż paczkę do zatwierdzenia

Zapisz propozycje w `discovery/`, zanim zmienisz aktywną talię:

- `karty-zwykle-{od}-{do}.html` — responsywny podgląd wszystkich ilustracji, nazw, kategorii, opisów i linków. Nawiąż do ostatniej zaakceptowanej planszy. Osadź obrazy i potrzebne fonty, aby HTML można było otworzyć samodzielnie.
- `karty-zwykle-{od}-{do}/` — źródłowe grafiki oraz `cards.json` z treściami, ścieżkami grafik i promptami. Dane w manifeście i HTML mają opisywać tę samą wersję.

Kolejne iteracje zapisz z sufiksem `-v2`, `-v3` itd. także dla katalogu z grafikami i manifestem, zachowując poprzednie wersje. Przy feedbacku zmieniaj wskazane elementy, zachowując pozostałe ustalenia i zaakceptowane grafiki.

Otwórz podgląd i sprawdź obrazy, polskie znaki, czytelność tekstu oraz kadry. Pokaż użytkownikowi wszystkie ilustracje z opisami, udostępnij link do HTML i zapytaj, czy dodać tę wersję do aplikacji. Na tym etapie zakończ pracę i poczekaj na odpowiedź.

## Dodaj zaakceptowaną wersję

Po akceptacji:

1. Przenieś zatwierdzone artworki do `public/art/{id}.jpg`, konwertując je do rzeczywistego JPEG, jeśli źródło ma inny format. Zachowaj jakość i kwadratowe proporcje.
2. Dopisz karty na końcu `regularCards` w `src/cards.ts`, używając dokładnie zaakceptowanych opisów i obrazów. Uwzględnij ewentualne zmiany aktualnego schematu. Nie zmieniaj identyfikatorów istniejących kart ani zapisanych postępów graczy.
3. Uruchom `npm run build`. Sprawdź zgodność identyfikatorów ze ścieżkami grafik i obejrzyj nowe karty w rzeczywistym polu `.card-art`, także na wąskim ekranie. Uruchom dodatkowe istniejące testy, jeśli zmiana dotyka logiki odkrywania lub zapisu postępów.
4. Podaj dodane karty i wynik weryfikacji. Commit i push wykonuj, gdy użytkownik o to poprosi.
