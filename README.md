# Sagas of Midgard — Kronika Graczy

Publiczna kronika RPG z siecią postaci, wspólnym **Atlasem świata** (mapy i lokacje), Runami, Bestiariuszem, Przedmiotami oraz **Kroniką wydarzeń** na końcu menu.

## Publikacja strony (jednorazowo)

1. Wejdź w **Settings → Pages** tego repozytorium.
2. W **Build and deployment** ustaw **Deploy from a branch**, `main`, folder `/ (root)`.
3. Kliknij **Save** i poczekaj na pierwszy deployment.
4. Publiczny adres: https://looterius.github.io/Sagas-of-Midgard/

## Gdzie edytować kronikę?

- `index.html` — interfejs strony.
- `styles.css` — wygląd.
- `data.js` — NPC, lokacje, **jawne** relacje i publiczne rozdziały w tablicy `chronicle`.
- Zakładka **Kronika wydarzeń** — filtrowanie historii według lokacji, rozwijanie opowieści oraz odnośniki do miejsc i postaci.
- `app.js` — nawigacja i interaktywna sieć postaci.
- `maps.js` — interaktywna mapa we wspólnym Atlasie świata, klikalne krainy, linki do kart miejsc i zoom.

Nazwy postaci pochodzą z tablicy FigJam. Obecnie część kart ma inicjały zamiast portretów, a relacje osobiste zostaną dodane dopiero po potwierdzeniu kanonu.

## Bezpieczeństwo sekretów MG

To **publiczne repozytorium i publiczna strona**: każdy może odczytać zawartość wszystkich plików. Nigdy nie wpisuj tu informacji tajnych dla graczy, nawet jako ukrytych pól, danych JSON, komentarzy czy niewidocznych zakładek. Notatki wyłącznie dla Skalda trzymaj w prywatnym Notion lub osobnym prywatnym repozytorium.

## Koszty

Wersja statyczna, bez bazy, logowania, płatnego API i frameworków. W podstawowym użyciu GitHub Pages w publicznym repozytorium może działać bezpłatnie, z zastrzeżeniem limitów GitHub.

## Dane i obrazy

Do NPC przypisz `image: "assets/nazwa.webp"`, gdy obraz zostanie umieszczony w folderze `assets`. Na start używane są eleganckie zastępcze awatary. Bezpieczniej wrzucać jedynie ilustracje, które wolno publicznie udostępniać.

## Uprawnienia odwiedzających
- W publicznej kronice **karty i relacje są do odczytu**: gracze mogą przybliżać, przesuwać płótno prawym przyciskiem myszy (także nad kartami), przesuwać tło lewym, a lewym przyciskiem przeciągać pojedyncze karty **wyłącznie lokalnie w bieżącej stronie**. Nie mogą zapisać tych zmian do repozytorium.
- Oficjalne pozycje kart zapisane są w `data.js` i aktualizowane przez właściciela repozytorium / asystenta z dostępem do GitHub. Ruchy odwiedzających nie zmieniają tych danych; odświeżenie strony przywraca je automatycznie. Przycisk **Przywróć układ** zeruje lokalne przesunięcia w aktualnym filtrowanym widoku.
- Kronikę wydarzeń można rozszerzać o rozdziały po kolejnych sesjach, aktualizując tablicę `chronicle` w `data.js`.

## Atlas lokacji — aktualny model

Atlas ma hierarchię **świat → obszar → kraina → lista miejsc**. Lokacje są klikalnymi nazwami oddzielonymi przecinkami, nie wielopoziomowym menu. Kliknięcie otwiera pełną kartę z ilustracją, historią, powiązanymi postaciami i rozegranymi wydarzeniami.

- `data.js → atlasRegions` — **wyłącznie znane** graczom krainy. `parentId` wskazuje region nadrzędny.
- `data.js → places` — **wyłącznie znane** graczom lokacje. `parentRegionId` przypisuje do krainy; `null` oznacza, że położenie nie zostało potwierdzone.
- `withinSiteId` — opcjonalna relacja geograficzna (np. świątynia jest w mieście), **bez** dodatkowego poziomu na liście krainy.
- `personIds` — tylko powiązania NPC-ów poznane i zatwierdzone przez MG.
- `history` — krótka, jawna historia lokacji, niezależna od głównej chronologii wydarzeń.
- `image` — ilustracja lokalna, np. `assets/locations/hrafnvik.svg`. Cztery ilustracje SVG są obecnie ilustracjami stylizowanymi, które można zastąpić portretami/fotografiami lokacji.
- `atlas.js` — przeglądanie hierarchii, karta lokacji, łącza do NPC-ów i kroniki.

**Zasada publikacji:** nie trzymaj nieodkrytych lokacji lub światów w publicznym `data.js` (nawet z `visible: false`, zakomentowanych czy ukrytych za CSS). Pełen podręcznikowy katalog Skalda przechowuj **poza publicznym repozytorium**. Publiczne dane powinny zawierać wyłącznie informacje jawne po rozegranych sesjach.

Hrafnvik i Skjǫrvik celowo nie mają przypisanego królestwa — na razie nie potwierdziliśmy ich geograficznego położenia.

## Kontrola danych przed publikacją

W katalogu repozytorium uruchom `node scripts/check-public-atlas.mjs`, aby sprawdzić referencje, statusy widoczności oraz obecność lokalnych grafik. Zwykła publikacja GitHub Pages nadal działa bez Node i bez serwera.

## Ekran Ziem Drengrów — układ królestw

Atlas otwiera od razu **Ziemie Drengrów** (Midgard pozostaje dostępny przez nawigację okruszkową) i pokazuje sześć klocków: **Agder, Hordalands, Vestmar, Fjordane** (cztery królestwa), **Eylenda** (niezależna wyspa bez króla) oraz **Osada bohaterów** (Hrafnvik, bez przypisania do królestwa). Skjǫrvik pozostaje osobnym, znanym miejscem w spisie Ziem Drengrów, bez przypisania do konkretnego królestwa. Przyszłe, poznane miejscowości przypinamy do właściwych regionów jako listy nazw oddzielonych przecinkami; kliknięcie otwiera kartę lokacji.

Nazwa rodzinnej wioski w kampanii wymaga ostatecznego potwierdzenia przez Skalda (w dotychczasowej kronice jest to **Hrafnvik**, wcześniej pojawiało się również **Kjordvik**). Do czasu potwierdzenia nie zastępuj automatycznie nazw w istniejących rozdziałach.

## Mapy świata — bez ekranu pośredniego, naprawione kliknięcia (19.11.2026)

Zakładka **Mapy świata** pokazuje **bezpośrednio oryginalną mapę Ziem Drengrów** (`assets/maps/Drengrlands.png`). Dekoracyjny plik `assets/maps/midgard.svg` pozostawiono w repozytorium, ale nie jest już używany w interfejsie. Stare linki `?view=maps&map=midgard` też otwierają poprawną mapę. Atlas lokacji pokazuje od razu znane regiony, bez obowiązkowego klikania Midgard → Ziemie Drengrów.

**Dlaczego kliknięcia nie działały?** Warstwa mapy miała `pointer-events:none` i odziedziczyły je również niewielkie regionowe hotspoty. Dodano `pointer-events:auto` wyłącznie na interaktywnych przyciskach mapy. Użytkownik może kliknąć obszar podpisu **Agder, Hordalands, Vestmar, Fjordane, Eylenda** bezpośrednio na oryginalnym obrazie. Dodatkowo **nad mapą** widocznych jest sześć czytelnych przycisków krain: cztery królestwa, niezależna Eylenda i oddzielna **Osada bohaterów**. Każdy prowadzi do odpowiadającej strony/karty Atlasu.

**Niepewne lokacje:** zrezygnowano z siedmiu ręcznie naniesionych pinezek, których położenia nie miały pola `confirmed:true` w kanonicznych danych. Zwłaszcza **Hrafnvik, Skjordvik** nie otrzymują przez to przypisania do królestwa, a **Jaskinia Fafnira** nie udaje potwierdzonego wejścia. Wszystkie jawne lokacje wciąż są klikalne w spisie pod mapą. Pinezkę dodajemy wyłącznie z `places[].mapPosition: {mapId:"drengrlands",x:...,y:...,confirmed:true}` po zatwierdzeniu przez Skalda. Uwaga: prostokąty krain oznaczają drukowane **nazwy** na ilustracji, nie polityczne granice.

Kliknięcie lokacji z mapy albo spisu otwiera jej kartę **w tej samej zakładce Atlas świata**, ustawia znany region i aktualizuje udostępnialny link. Poprawia to spójność `Wstecz`, `Kopiuj link` i zachowanie na urządzeniach mobilnych. Eylenda pokazuje w karcie wydarzenia wszystkich znanych bezpośrednich lokacji na wyspie, nie tylko Ejkjaviku.

Testy: `node scripts/check-public-maps.mjs`, `node scripts/check-map-interactions.mjs`, `node scripts/check-public-atlas.mjs` oraz `node scripts/check-navigation-history.mjs`, również w CI.

## Sieć postaci — grupowanie i potwierdzona wiedza

Nowy panel pod wyszukiwarką pozwala wyświetlić tylko wybrane postacie, bez ingerencji w oficjalne pozycje kart. Zakładki: **Wszyscy, Bohaterowie, NPC, Zmarli, Władcy i jarlowie, Jeńcy**. Drugi poziom: **Królestwa i krainy, Osady, Rody i rodziny, Frakcje**. Wybrane kryteria można łączyć (logiczne AND), a wyszukiwarka przeszukuje wyłącznie pasujące karty. Filtry ukrywają inne karty i ich linie relacji; widoczna grupa układa się automatycznie. Powrót do „Wszyscy” przywraca oryginalne współrzędne. Goście mogą tymczasowo przesuwać karty; zmiany nie są zapisywane ani współdzielone.

- `character-groups.js` — wyłącznie reguły filtrowania i tymczasowego układu, nie zapisuje do repozytorium danych graczy.
- `data.js → people[].grouping` — **opcjonalne, jawnie potwierdzone** informacje: `role: "hero" | "npc"`, `lifeStatus: "deceased"`, `titles: ["jarl", "ruler"]`, `statuses: ["captive"]`, listy `kingdomIds`, `settlementIds`, `familyIds`, `factionIds`.
- `data.js → places[].personIds` — znane powiązania postaci z osadą, nie dowód miejsca pochodzenia ani aktualnego zamieszkania.
- `data.js → characterGroupCatalog` — jawne etykiety rodów i frakcji (puste, dopóki ich przynależności nie zostały zatwierdzone).
- Pierwsze potwierdzone metadane przypisano Hroaldowi (NPC, dawny jarl), Aslakowi (NPC, jeniec), Runie i bratu Anslemowi (NPC). **Sześcioro bohaterów graczy** jest jawnie zatwierdzonych w sieci: Sianita Gunnarsdóttir, Halvard „Snake-Eye”, Haroks Magnusson, Ylva, Floki oraz Asgrim. Pięć pierwszych postaci pochodzi z Hrafnviku; Asgrim jest synem władcy Agder i dołączył później do drużyny. **Tylko Floki z tej szóstki jest zmarły**; pozostaje w grupie Bohaterowie. Nie dopisuj innych niepotwierdzonych śmierci, rodów ani frakcji.
- Kategorie bez przypisań pozostają dostępne, ale pokazują komunikat o braku potwierdzonych danych; nie dorabiaj fabuły, żeby zapełnić widok.

Kontrola: `node scripts/check-character-groups.mjs` (również w CI). Test obejmuje filtry, połączenia kategorii i powtarzalność układu 110 kart.

## Bohaterowie graczy — portrety i historie

W `data.js → people` znajduje się sześć zatwierdzonych postaci graczy. Publiczne portrety zostały obejrzane i przypisane na podstawie wyglądu (Asgrim ma własny podpisany plik). Nie zmieniaj istniejących identyfikatorów postaci. Ich historie zawierają jedynie znane graczom wydarzenia, bez przyszłych scen i notatek Skalda. Jeden dodatkowy, niejednoznaczny portret `ChatGPT Image 17 wrz 2026, 11_37_54.png` pozostawiono bez przypisania.

- `sianita` — **Sianita Gunnarsdóttir**, jarlowa, żyje, Hrafnvik.
- `halvard` — **Halvard „Snake-Eye”**, dawniej roboczo nazywany Styr (wycofane imię nie pojawia się na stronie), żyje, Hrafnvik. Ma jedną potwierdzoną więź rodzeństwa z Sianitą.
- `haroks` — **Haroks Magnusson**, berserker, żyje, Hrafnvik.
- `ylva` — **Ylva**, łuczniczka, żyje, Hrafnvik.
- `floki` — **Floki**, budowniczy statków, poległ w wyprawie na Eylendę; **Bohaterowie i Zmarli** jednocześnie, Hrafnvik. Jego portret jest wyszarzany przez CSS w obu widokach.
- `asgrim` — **Asgrim**, syn Halfdana Czarnego, przybył z tarczownikami, zaręczył się z Sianitą. Ma związek z Agder oraz drużyną Hrafnviku; nie utożsamiaj tego z pochodzeniem z osady.

Wszyscy figurują w `places.hrafnvik.personIds`, więc mogą być otwierani również z karty osady. Nowe karty rozłożono na wolnych pozycjach sieci; w `app.js` „Dopasuj widok” obejmuje teraz wszystkie widoczne karty bez zmiany ich współrzędnych.

### Portrety — przypisania z wizualnej weryfikacji

- Sianita: `841056920_1454607076732851_414940541375700284_n.jpg` — kobieta w zbroi
- Halvard: `836508976_2515877412221096_575784062671443810_n.jpg` — ciemnowłosy wojownik w czarnym stroju
- Haroks: `819106917_1403096258558492_2259915694493588498_n.jpg` — muskularny wojownik w futrze z toporem
- Ylva: `836713553_1631673708686109_4202120061548436723_n.png` — łuczniczka z sową
- Floki: `843041093_29439569015649515_6290487889105704541_n.jpg` — szkutnik pracujący przy statku
- Asgrim: `Asgrim.jpeg` — podpisany plik

**Efekt żałobny:** `app.js` nadaje klasę `is-deceased` kartom osób z `grouping.lifeStatus === "deceased"`. `styles.css` wyszarza ich zdjęcia w sieci i w oknie szczegółów. Nie modyfikujemy oryginalnych obrazów na dysku. Pliki numerowane nie zostały przemianowane, tylko podpięte do właściwych identyfikatorów postaci.

## Sieć postaci — obsługa myszy i więzi Hrafnviku

- **Prawy przycisk + przeciągnięcie**: przesuwanie całego widoku, również po rozpoczęciu na portrecie. Domyślne menu kontekstowe jest wyłączone wyłącznie nad płótnem Sieci postaci.
- **Lewy przycisk na pustym tle + przeciągnięcie**: przesuwanie całej mapy.
- **Lewy przycisk na portrecie + przeciągnięcie**: przestawienie tylko tej karty, z aktualizacją linii relacji w trakcie ruchu; prędkość niezależna od przybliżenia.
- **Zwykłe kliknięcie portretu / Enter / spacja**: otwarcie biografii. Drobny ruch wskaźnika nie powinien uruchamiać przeciągania; po faktycznym przeciągnięciu nie otwiera się przypadkowo biografia.
- **Przywróć układ**: odtwarza oficjalne współrzędne w „Wszyscy” lub domyślny układ bieżącego filtra. Zmiana filtra także zeruje przesunięcia. Po odświeżeniu strony układ zawsze wraca do oryginału.

### Ujawnione więzi rodzinne

W publicznej kronice brat Sigurda, **Hroald**, został pozbawiony władzy i wzroku. **Sianita i Halvard** są rodzeństwem i dziećmi Sigurda, a więc Hroald jest ich **wujem** (Sianita — jego bratanica; Halvard — bratanek). W `data.js → relationships` są dwa osobne łuki rodzinne do Hroalda oraz wcześniejszy łuk rodzeństwa Sianita–Halvard. Zaręczyny Sianita–Asgrim pozostają niezmienione.

Relacje są jawne i widoczne na mapie **Wszyscy**; gdy filtr ukryje jedną z postaci, nie rysujemy krawędzi do ukrytej karty.

## Korekta Sieci postaci: zgodność płótna, ramki i połączeń

Wcześniejsze style odziedziczone po starej siatce deklarowały `map-scene: 1130×870`, podczas gdy po dodaniu bohaterów pozycje kart i `svg#connections` działały na `1600×1000`. Powodowało to przesunięcie końców linii, a także obcinanie kart przy dopasowaniu widoku. Teraz wszystkie trzy warstwy korzystają z tych samych wymiarów **1600×1000**, a funkcja `fit()` bierze pod uwagę rzeczywiste pozycje widocznych kart i margines bezpieczeństwa. Usunięto dekoracyjną wewnętrzną ramkę, którą można było błędnie uznać za granicę mapy.

`graph-geometry.js` wyprowadza połączenia **od ramki do ramki**. Dla zasłoniętego połączenia wyznacza trasę przez wolny korytarz, omijając pośrednie portrety, jeśli istnieje przejście. Zawiera tytuł relacji dostępny po najechaniu na linię, punkty zakotwiczenia i podświetlanie połączonych kart. Działa po przeciągnięciu postaci oraz przełączeniu filtrów, bo rysowanie używa aktualnych współrzędnych.

Test `node scripts/check-character-graph.mjs` kontroluje miejsca zaczepienia, przeszkody, wszystkie ujawnione relacje i filtry oraz zgodność SVG i CSS. **Przy ręcznym zoomowaniu lub przesuwaniu treść może celowo znaleźć się poza widokiem i zostać przycięta**; przycisk `Dopasuj widok` przywraca wszystkie widoczne karty na ekran.

## RWD i mobilna Sieć postaci (listopad 2026)

- Na telefonie **przeciągnięcie jednym palcem** przesuwa całe płótno, a **rozsunięcie lub zsunięcie dwóch palców** przybliża i oddala mapę wokół ich środka. Zakres skali 6–300%; przyciski ± i Dopasuj widok wciąż działają. Tap na portret otwiera kartę; po ruchu gestem nie powinien otwierać jej przypadkowo.
- Na komputerze dotychczasowe sterowanie pozostaje bez zmian: prawy przycisk przesuwa sieć, lewy na karcie — kartę, lewy na tle — sieć.
- **Mobilna karta postaci** to jeden przewijany ekran o szerokości urządzenia: krótszy portret, czytelna typografia, opis i relacje bez poziomego przewijania. Zamknięcie pozostaje widoczne.
- **Znane powiązania** są teraz przyciskami prowadzącymi do kart innych postaci. Potwierdzone powiązania z osadami (jawne `people[].grouping.settlementIds` lub `places[].personIds`) otwierają kartę danego miejsca w Atlasie; `kingdomIds` otwiera jawny region Atlasu. Powiązanie z osadą oznacza znaną więź, nie koniecznie miejsce urodzenia.
- Po przejściu do kolejnej karty postaci czytanie zaczyna się od góry. Tab/Shift+Tab przemieszczają się po interaktywnych kontrolkach w karcie; Escape ją zamyka.
- **Sekrety MG pozostają poza danymi strony**. Nie dodano nowych niepotwierdzonych przynależności.
- W CI: `node scripts/check-mobile-rwd.mjs` wraz z dotychczasowymi testami Atlasu, map i grafu.

## Wydajność portretów — WebP + loading on demand

**Nie usuwaj i nie nadpisuj oryginalnych obrazów w `assets/portraits/`.** Oryginały służą do ponownej kompresji i stanowią fallback.

Z pliku `data.js → people[].image` generator tworzy w katalogu `assets/portraits/optimized/`:
- `<person-id>-thumb.webp` (do 480×640 px, WebP quality 73) dla małych kart w Sieci postaci i NPC-ów Atlasu;
- `<person-id>-full.webp` (do 1200×1600 px, WebP quality 78), o ile jest co najmniej 6% mniejszy od oryginału; w przeciwnym wypadku w szczegółach pozostaje oryginalny plik;
- `portrait-assets.js` — jawny manifest mapujący aktualne oryginalne ścieżki na wersje WebP i oznaczający nieistniejące pliki (bez zbędnych 404).

**Zachowanie:** `app.js` odracza pobieranie niewidocznych miniatur w Sieci postaci przez `IntersectionObserver` z zakresem 150 px od ekranu mapy. Wersja pełna jest pobierana dopiero przy otwarciu biografii. `atlas.js` używa miniatur WebP dla NPC oraz natywnego `loading="lazy"` dla obrazów poza widokiem. Jeżeli wariant WebP nie jest dostępny, aplikacja próbuje załadować oryginał, a następnie zdalny adres źródła.

Wynik optymalizacji z 18 listopada 2026: **16 plików** skompresowano z **25,24 MiB oryginałów** do **0,50 MiB łącznych miniaturek** oraz **2,03 MiB łącznych wersji do szczegółów** (część już małych JPEG pozostaje oryginałem w widoku pełnym). To zmniejsza transfer wszystkich 16 miniaturek o **około 98%**. `Svala Ketilsdóttir i synowie` nadal nie ma dostarczonego portretu, dlatego używa placeholdera, bez niepotrzebnego żądania.

**Po dodaniu lub podmianie obrazów:** `node scripts/export-public-portrait-references.mjs > /tmp/som-portrait-refs.json`, następnie `python -m pip install Pillow` i `python scripts/optimize-portraits.py /tmp/som-portrait-refs.json`. Zacommituj wygenerowane pliki WebP i `portrait-assets.js` razem ze zmianą w `data.js`. Walidacja CI: `node scripts/check-portrait-assets.mjs`. Nie dodawać ręcznie nazw/sekretów Skalda — manifest budujemy tylko z publicznych `people[]`.

## Mobilna nawigacja Wstecz (History API)

Strona zachowuje się jak aplikacja z wewnętrznymi ekranami, ale **nie blokuje systemowego przycisku Wstecz**. `navigation.js` zapisuje w historii przeglądarki wyłącznie jawny stan UI (zakładka, aktualny poziom mapy, region Atlasu, ewentualnie karta postaci/miejsca, filtry postaci i otwarte rozdziały Kroniki).

Przykładowe drogi:
- Sieć postaci → Sianita → Halvard → **Wstecz = Sianita** → **Wstecz = Sieć postaci**.
- Sieć postaci → Sianita → Hrafnvik w Atlasie → **Wstecz = Sianita** → **Wstecz = Sieć postaci**.
- Atlas świata otwiera od razu Ziemie Drengrów → kliknięcie krainy pokazuje jej opis na tej samej stronie, a **Wstecz** zachowuje poprzednie stany.
- Atlas Midgardu → Ziemie Drengrów → Agder → miejsce → **Wstecz** cofa po jednej karcie i poziomie.
- **Wstecz z ekranu startowego** nie jest przechwytywane. Przeglądarka wychodzi z aplikacji albo wraca na stronę poprzedzającą jej otwarcie.

Bez sztucznego przechwytywania `popstate` na korzeniu, bez zapętlonego dopisywania historii podczas odtwarzania. W obrębie jednego kliknięcia (np. zamknięcie postaci + otwarcie miejsca) wpisy historii są konsolidowane w jednym mikrozadaniu. X i Escape w modalach cofają do poprzedniego wewnętrznego ekranu, jeśli istnieje wpis w historii. Po odświeżeniu otwartego ekranu można kontynuować nawigację na podstawie `history.state`. Nie używać `sessionStorage` do zapisywania postępów fabularnych; historia nie zawiera sekretów MG.

Test: `node scripts/check-navigation-history.mjs`, uruchamiany w CI; ponadto test interakcji mobilnych w Chromium/Android.

## Kanon Sieci postaci — listopad 2026

Nowa lista zawiera **25 jawnych postaci** (6 bohaterów graczy, 19 NPC), każda z osobną biografią opartą na Tomie I, znanych wydarzeniach Eylendy i korektach MG. Nowo dodani: Sigurd, Sten (Stern), Hakon Czerwony, Torvald Kowal, Mord, Ulf. Dawna zbiorcza karta „Svala Ketilsdóttir i synowie” jest teraz indywidualną kartą Svali; jej bliźniacy Mord i Ulf otrzymali własne pozycje.

### Obowiązujące korekty Skalda
- Sigurd i Hroald byli braćmi; **Sigurd oślepił Hroalda** i przejął tron Hrafnviku.
- Sigurd był ojcem **Sianity Gunnarsdóttir** oraz **Halvarda „Snake-Eye”**. Zachowujemy nieregularny patronimik Sianity na wyraźną prośbę MG — NIE zamieniamy go na Sigurdsdóttir. Styr to wycofane imię Halvarda.
- **Runa** = dawna „Rona”, **Sten** = dawny „Stern”; oboje są dziećmi Hroalda.
- **Ulf i Mord są braćmi bliźniakami**, synami Svali. Mord jest NPC-em, który poległ; Ulf nie jest automatycznie Ulfem Szarym (osobny bohater w scenariuszu).
- Potwierdzeni zmarli w filtrze Zmarli: **Sigurd, Mord i Floki**. Floki pozostaje bohaterem gracza, mimo śmierci. **Sten ma nieustalony los** (w Tomie I oficjalnie uznawany za martwego/zaginionego), więc nie nadano mu flagi „zmarły”.
- Hakon Czerwony jest najbogatszym mieszkańcem i właścicielem floty; dawniej zatrudniał Flokiego, obecnie Aslaka. Torvald Kowal powrócił od chrześcijaństwa do wiary w Thora i Odyna pod wpływem Flokiego.

### Połączenia i Atlas
W `data.js.relationships` znajdują się **17 jawnych relacji**: najbliższe więzi rodzinne, bliźniactwo, narzeczeństwo, spór na Thingu oraz relacje zawodowe i religijne. Karty obu końców są klikalne; status zmarłego jest wizualnie pokazany także przy NPC-ach Atlasu.

Katalog rodzin zawiera jawne etykiety „Rodzina Sigurda i Hroalda” oraz „Rodzina Svali i Ketila”. Nie dorabiamy nienazwanych rodów, skrywanych frakcji ani nowej historii. Połączenia lokacji dotyczą publicznie znanych związków, **nie zawsze pochodzenia lub aktualnego adresu**. Hrafnvik grupuje znanych mieszkańców i osoby z nim związane, Skjǫrvik — Ragnvalda Skjoldssona, Hakiego i Aslaka; Eylenda i kurhan odnoszą się do uczestników wyprawy. Nie deklarujemy, do którego królestwa należy Hrafnvik.

**Portrety:** sześć nowych NPC-ów nie otrzymało jeszcze zdjęć — czekają na pliki przekazane przez MG. **Nie wykorzystujemy sztucznych zdjęć ani wizerunków innych postaci jako zastępników.** W razie braku ilustracji istniejące inicjały; oryginały WebP i manifest pozostają nienaruszone. Po dołożeniu nowych zdjęć należy zregenerować `portrait-assets.js` i miniatury za pomocą `scripts/optimize-portraits.py`.

Testy: `node scripts/check-character-groups.mjs` oraz `node scripts/check-character-graph.mjs`; standardowe testy publicznego Atlasu i wydajności portretów nadal obowiązują.

Źródła narracyjne: `Scenariusz dla Sagas of Midgard(3).pdf` (Tom I), `Scenariusz dla Sagas of Midgard IIa.pdf` (Tom II) i dziennik faktycznie rozegranych wydarzeń 05.11.2026 w Notion. **Nie wolno przenosić do publicznego `data.js` sekretów Skalda ani nierozstrzygniętych wariantów scenariusza.**

## Swobodne przesuwanie kart i kolejne portrety (listopad 2026)

Usunięto ograniczenie x=0..1420/y=0..760 dla przeciągania kart myszką w Sieci postaci. Pozycje mogą być również ujemne lub przekraczać pierwotne 1600×1000. Router grafu generuje korytarze poza pierwotną sceną; przycisk „Dopasuj widok” obejmuje wszystkie widoczne karty również po ręcznym przesunięciu. Przesuwanie płótna i gest pinch na telefonie pozostają bez zmian, a „Resetuj układ” przywraca wyjściowy porządek.

Wykorzystane oryginalne zdjęcia z `assets/portraits/`: Sigurd, Sten (plik zawiera dawną formę Stern), Svala, Ulf, Hakon Czerwony, Torvald Kowal (plik nazywa się Thorwald), Orm, Ragnvald Skjoldsson i Haki. Portret Morda został później dostarczony jako `assets/portraits/Mord.png` (zob. aktualizacja 19.11.2026).

Potwierdzony, jawny kanon władców: Alrek Eriksson — Hordalands, Halfdan Czarny — Agder (ojciec Asgrima), Audbjorn — Fjordane. Vestmar nie jest w źródłach jednym zjednoczonym królestwem pod jednym jarlem: są tam cztery rywalizujące obozy. Trzej bracia Gudrodssonowie zostali następnie zatwierdzeni przez MG jako przedstawiciele podzielonego Vestmaru (zob. aktualizacja 19.11.2026). Drengrlands to obszar nadrzędny dla czterech królestw i Eylendy — **nie jest nazwą dynastii**. MG następnie potwierdził: `Orm.png` przedstawia **Orma Półgłosa** ze zniszczonej osady identyfikowanej w publicznym Atlasie jako Skjǫrvik. Nie utożsamiamy go z Ormem Jednorękim (zob. aktualizacja 19.11.2026).

Po zmianie `people[].image` ponownie generujemy WebP i `portrait-assets.js` z publicznych `data.js.people[]`. W katalogu zachowujemy oryginały.

## Aktualizacja kanonu — 19 listopada 2026

**32 jawne postacie, 21 relacji, 3 rodziny i 4 królestwa w filtrach.** MG potwierdził, że Orm z istniejącego portretu to **Orm Półgłos z osady zniszczonej w wyniku najazdu Hrafnviku**. Przypisano go do jedynej jawnie zniszczonej osady w aktualnym Atlasie: **Skjǫrvik**. Nie publikujemy niepotwierdzonych szczegółów śledztwa i nie utożsamiamy Orma Półgłosa z Ormem Jednorękim. Plik `assets/portraits/Mord.png` jest już potwierdzonym zdjęciem Morda; `assets/portraits/Audbjorn.png` uzupełnia jego portret.

**Vestmar:** w kanonie tej kampanii synowie Gudroda Łowcy to Olaf (najstarszy, pretendent przebywający w Myrka), Alfheld (środkowy, surowy jarl Dagrfjell, popierający wygnanie Sianity) i Torsten (najmłodszy, przyjazny i popularny jarl Guntersborgu, otwarty na współpracę). Jest to świadoma korekta wobec nazw i charakterystyk w rozdziale *Broken Kingdom of Vestmar* oficjalnego podręcznika (s. 83). Zachowano pierwotne identyfikatory postaci, dostarczone portrety i jawne relacje rodzinne. MG potwierdził trzech braci i dostarczył portrety. Każdy ma swoją biografię, `kingdomIds:["vestmar"]`, wspólny filtr `Ród Gudrodssonów`, i obustronne klikalne połączenia oznaczone `Bracia; rywale o władzę w Vestmarze`. Vestmar **nie ma obecnie jednego niekwestionowanego króla** — trzech braci oraz gildisbroedr reprezentują odrębne obozy. Nie publikujemy zaplanowanych scen ani wyników, których gracze nie rozegrali.

Zaktualizowany manifest portretów i warianty WebP są generowane na podstawie wszystkich 32 aktualnych publicznych `people[]`. Nie wolno nadpisywać oryginałów ani dodawać niepotwierdzonych relacji.

## Potwierdzenia kanonu i obsługa sieci — 19.11.2026

- **Floki i Haroks** byli braćmi; **Morotar Jednooki** jest przybranym ojcem obu. Czworokąt nie jest domniemaną więzią krwi: trzy relacje rozróżniają braterstwo i przybrane ojcostwo. Dodano filtr „Rodzina Morotara”.
- **Ylva** jest córką **Astrid Freyjadóttir**. Dodano linię „Matka i córka” oraz filtr „Rodzina Astrid i Ylvy”.
- **Alrek Eriksson**, król Hordalands, był **konungiem uznawanym przez Hroalda**. Gdy Sianita objęła władzę w Hrafnviku, Alrek domagał się od niej przysięgi i proponował za męża swego syna. Sianita **odmówiła obu propozycjom**. Dodano jawne więzi polityczne Alrek–Hroald i Alrek–Sianita; nie mylić z rodziną ani formalnym lennem bez dodatkowego zatwierdzenia.
- **Ragnvald Skjoldsson** to jeniec pojmany w najechanym Skjǫrviku i zabrany do **Hrafnviku**. Został dodany do filtra Jeńcy i powiązany z oboma miejscami, bez zmiany statusu Ragnvalda Prawomówcy.
- Sieć ma **32 osoby, 27 relacji, 5 rodzin**. Na urządzeniach dotykowych krótkie dotknięcie otwiera biografię, normalny ruch palca przesuwa planszę, **przytrzymanie postaci przez 380 ms i przeciągnięcie** przesuwa samą kartę. Na desktopie działa bezpośredni drag myszą, również za zdjęcie (wyłączony natywny drag obrazu).
- Osobny układ pozycji jest utrzymywany **w pamięci bieżącej wizyty dla każdego filtra**, także po przełączeniu na „Władcy i jarlowie” i z powrotem; „Przywróć układ” resetuje tylko aktualną grupę. Po przeładowaniu strony układ wraca do domyślnego — publiczny kod nie zapisuje pozycji graczy.

**Synchronizacja z najnowszą kroniką:** zachowano pięć rozdziałów i 21 publicznych wydarzeń z równoległego commita, a także pisownię Halward i Skjordvik. Nowe więzi i mechanika przeciągania zostały nałożone na te materiały, nie zastąpiły ich.

## Łatwe udostępnianie, prawdziwy pełny ekran i nowe działy (19.11.2026)

### Link do dowolnego widoku
Przycisk **„Kopiuj link”** w nagłówku generuje adres aktualnej zakładki, wybranego filtra, otwartej karty postaci lub lokacji, poziomu mapy, wydarzenia Kroniki albo jawnego wpisu Bestiariusza/Przedmiotów. Adres jest aktualizowany równocześnie z `history.pushState`, ale **Wstecz** nadal odtwarza poprzednie kroki wewnątrz aplikacji. Początkowy link z query wczytywany jest przez `navigation.js` bez serwera, np. `?view=relationships&grupa=rulers`, `?grupa=rulers`, `?view=relationships&dimension=families&value=rod-halfdana`, `?view=locations&place=hrafnvik`, `?view=bestiary&entry=troll-w-klatce` i `?view=items&entry=gungnir`. Wszystkie identyfikatory linków muszą istnieć w danych publicznych; **nie publikować sekretów MG w adresach URL**.

### Pełny ekran
W Sieci postaci są **dwa odrębne przyciski**: `Dopasuj` tylko obejmuje wszystkie widoczne karty, a `Pełny ekran` włącza natywny Fullscreen API na całej sekcji sieci (narzędzia, filtry, karty), ewentualnie CSS fallback, jeśli API niedostępne. Drugi klik lub Escape kończy pełny ekran. Reszta UI pozostaje bez zmian.

### Rozszerzenie grupowania
**6 jawnych rodzin**, w tym nowy `Ród Halfdana Czarnego` łączący Halfdana i jego syna Asgrima. Rodzina Morotara (Floki, Haroks, przybrany ojciec) i rodzina Astrid/Ylvy były obecne wcześniej. Osobne **frakcje** nie oznaczają pokrewieństwa: `Drużyna Hrafnviku` (6 graczy), `Berserkerzy` (potwierdzony Haroks) i `Czciciele Odyna` (Floki i Torvald, związani z powrotem do wiary w Thora i Odyna). Nie dopisujemy przynależności na podstawie samego pochodzenia lub wyglądu. Ragnvald Skjoldsson ma `statuses:["captive"]` i dostaje widoczny znacznik **JENIEC** również na swojej karcie oraz w biografii.

### Nowe działy nawigacji
**Bestiariusz**: pierwsza jawna karta — troll napotkany w żelaznej klatce w Dolinie Olbrzymów podczas rozegranej wyprawy. **Przedmioty**: pierwsza jawna karta — Gungnir odzyskany z kurhanu Haralda Hardrady, sprowadzony do Hrafnviku. Opisy są oparte wyłącznie na `data.chronicle`, bez wymyślania zdolności, statystyk, pochodzenia czy przyszłych wydarzeń. Oba działy łączą się z powiązanymi wydarzeniami Kroniki i miejscami Atlasu; mają udostępnialne, rozwijane karty. Kolejne wpisy dopiero po odkryciu w kampanii.

Testy: `node scripts/check-public-deep-links.mjs` + dotychczasowe regresje.

## Czytnik Kroniki — wybór części i wydarzenia (19.11.2026)

Kronika zachowuje dotychczasowe **5 części i 21 jawnych wydarzeń**. Zamiast pionowej listy wszystkich kart, wyświetla pięć przycisków części, spis wydarzeń wybranej części oraz **jedną pełną opowieść naraz**. Czytanie zaczyna się od pierwszego wydarzenia, a przyciski „Poprzednie wydarzenie” i „Następne wydarzenie” prowadzą chronologicznie. Filtr „Miejsce” pozostaje aktywny; spis i części pokazują tylko pasujące wydarzenia. Na telefonie spis można zwinąć, a po wybraniu wydarzenia zamyka się automatycznie.

Wszystkie stare adresy `?view=chronicle&event=<publiczne-id>` otwierają właściwą historię. `navigation.js` zachowuje `chronicleExpanded[0]` jako publiczne ID **aktualnie czytanej historii**, dzięki czemu działają „Kopiuj link” i przeglądarkowy Wstecz. Odsyłacze z Atlasu, Bestiariusza i Przedmiotów otwierają bezpośrednio odpowiadającą opowieść. **Nie zmieniono żadnych treści ani `id` w `data.js`.**

Test regresji: `node scripts/check-chronicle-reader.mjs`, wykonywany w CI razem z testem deep linków.


## Runy — katalog 24 znaków i wyszukiwanie po polsku (19.11.2026)

- Nowy widok **Runy** prezentuje wszystkie 24 znaki starszego futharku, którego używa system *Sagas of Midgard*. Rozpoznawanie po dużym znaku Unicode, normalna czcionka nazw i polskie etymologiczne/symboliczne znaczenia. Bez dodawania zależności, backendu, autoryzacji lub zapisu postępu.
- Wpisywanie naturalnego zdania (np. „potrzebuję ochrony przed ranami”, „podróż po morzu”), nazwy lub pojedynczego symbolu filtruje galerię, również bez polskich znaków. Kliknięcie kafelka pokazuje znaczenie w tym samym widoku. Na mobile panel opisu jest pod galerią.
- `?view=runes&rune=algiz` (analogicznie pozostałe publiczne identyfikatory) otwiera konkretną runę; działa `Kopiuj link` i `Wstecz`. Tekst wpisany w wyszukiwarkę nie trafia do URL ani pamięci trwałej.
- **Ważne:** etymologia i skojarzenia nie są mechanicznymi efektami RPG. W grze runy są jednorazowe i każda ma trzy pozycje działania. Bez uprawnionej, zatwierdzonej kopii konkretnych opisów z używanej edycji nie publikujemy domyślonych premii, obrażeń, czasów i zasięgów. Jedyny przykład Algiz opiera się na [wypowiedzi twórców (2018)](https://gmshoe.wordpress.com/2018/02/07/qa-nick-porter-dominic-deduonni-sagas-of-midgard/) i nie podaje spornych wartości liczbowych. **Nie publikować prywatnych tabel run MG/rajdów ani własności run zdobytych przez drużynę.**
- Źródła: [wydawca](https://drinkinghorngames.itch.io/sagas-of-midgard-corebook), [Uniwersytet Kopenhaski](https://nors.ku.dk/english/research/runes/), [nazwy run i zastrzeżenia etymologiczne](https://runoscript.com/the-elder-futhark-24-runes-reconstructed-names-and-meanings.html).
- Testy: `node scripts/check-public-runes.mjs` i `node scripts/check-public-deep-links.mjs`, uruchamiane w CI.

## Zweryfikowane parametry run w pozycjach I–III (19.11.2026)

Katalog **Runy** zawiera teraz 72 konkretne opisy działania (**24 runy × 3 pozycje**), opracowane na podstawie dostarczonego *Sagas of Midgard Corebook*, rozdział 4 (drukowane s. 53–61). Parametry obejmują dokładne wartości DR, HP, obrażeń, premii, liczbę celów, dystans, czas działania, warunki przerwania efektów i wzory z SP Runecasting. Polskie sformułowania są zwięzłymi opisami mechaniki, a nie przekładem tekstu literackiego książki. Nie rozstrzygamy milcząco zaokrągleń ułamkowych SP.

Dane pochodzą z `rune-rules.js`, załadowanego przed `runes.js`. W panelu każdej runy są odrębne sekcje **Pozycja I**, **Pozycja II**, **Pozycja III** i słowniczek `SP Runecasting`, `DR`, `HP`, `Favor`, zasięgów oraz liczenia rund. Poprzednie ogólnikowe opisy trzech poziomów Algiz i wzmiankę o niepewnych zasadach zastąpiono danymi z podręcznika. Publiczne identyfikatory i linki są niezmienione; poprawiono jedynie widoczną pisownię **Naudhiz**.

**Zakres jawności:** reguły mechaniczne są publiczne, ale żaden z plików nie wymienia posiadaczy run w kampanii, nie publikuje przyszłych wydarzeń ani danych Skalda. Bez dodatkowych zależności lub zapisu użytkownika. Testy: `node scripts/check-public-runes.mjs` oraz standardowe CI.

## Atlas świata — połączenie Map świata i Atlasu lokacji (19.11.2026)

**Menu:** Sieć postaci → **Atlas świata** → Runy → Bestiariusz → Przedmioty → **Kronika wydarzeń**. Usunięto jedynie oddzielny TAB „Atlas lokacji”; `atlas.js`, `data.js`, publiczne historie miejsc, relacje i obrazy pozostają niezmienione.

W zakładce **Atlas świata** od razu pokazuje się autorska mapa `Drengrlands.png`. Pod nią umieszczono przeglądarkę krain i ich miejsc. Kliknięcie nazwy krainy na mapie albo jej przycisku przewija do jej opisu **w tym samym widoku**. „Przejdź do lokacji” przewija do regionów. Dodatkowy spis wszystkich znanych miejsc pod mapą jest zwinięty domyślnie; jego rozwinięcie nie ładuje nowej strony. Kliknięcie miejscowości otwiera jej dotychczasową kartę modalną w tym samym TAB-ie.

**Deep linki:** zachowujemy kompatybilność `?view=locations&place=hrafnvik` oraz `?view=locations&region=agder`, które są automatycznie obsługiwane przez wspólny widok `maps`. Nowe adresy mają postać `?view=maps&place=hrafnvik` i `?view=maps&region=agder`. Wstecz, Kopiuj link i połączenia z postaciami, Kroniką, Bestiariuszem oraz Przedmiotami nadal działają.

**Nowe mapy:** kolejne obszary będą dodawane dopiero po potwierdzeniu ich jawności i dostarczeniu zatwierdzonej ilustracji. Nie publikujemy zastępczych map, nieznanych miejsc ani przyszłych wydarzeń. Hrafnvik i Skjordvik pozostają bez przynależności do konkretnych królestw.

Regresja: `node scripts/check-unified-atlas.mjs` oraz `node scripts/check-map-interactions.mjs`, `node scripts/check-public-deep-links.mjs`, `node scripts/check-navigation-history.mjs`, `node scripts/check-mobile-rwd.mjs`. Wszystkie wykonuje GitHub Actions.

## Atlas świata: dwa obszary, pełniejsza geografia, brak dubli (19.11.2026)

**Uspójnienie nawigacji:** „Atlas świata” ma dwa przełączniki map: **Ziemie Drengrów** i **Gardarike — Ruś**. Pierwsza mapa to dotychczasowe `assets/maps/Drengrlands.png`, druga używa istniejącego w repo `assets/locations/Gardarike_ Aged Rus’ Atlas Map.png`. Nie kopiujemy ani nie retuszujemy autorskiej ilustracji. Obydwa pliki pozostają w swoich oryginalnych ścieżkach. Na mapie Rusi nie wprowadzono zgadywanych hotspotów ani pinezek.

**Jeden region w jednym miejscu:** pod mapą widoczny jest tylko aktualnie wybrany region, z jego rozwiniętym opisem i klikalnymi miejscami. Usunięto powielające nawigację wielkie karty sześciu krain. Na Ziemiach Drengrów wciąż są hotspoty podpisów krain i pomocnicze przyciski dostępne również na mobile. W Gardarike rolę nawigacji pełnią nazwy czterech znanych ośrodków, a nie niepotwierdzone współrzędne. Stan wybranej mapy i regionu zachowują Wstecz oraz linki `?view=maps&map=gardarike&region=gardarike`.

**Rozbudowana wiedza:** nowe `atlas-guide.js` przechowuje autorskie, zwięzłe polskie opracowanie tła świata z *Sagas of Midgard Corebook*, rozdział 6 (drukowane strony **80–84** dla Ziem Drengrów i Eylendy, **92–94** dla Gardariki). Najobszerniej opisano:
- **Eylendę:** niezależność polityczną, żeglugę, Althing, port Freydistad, Kocioł Bogów i miejsca wyprawy. Podręcznik wymienia Thingvellir jako miejsce Althingu; **w rozegranej kampanii Althing odbył się w Ejkjaviku** i tego nie zmieniono.
- **Agder:** Halfdana Czarnego, dawne kulty, daniny, Harstad, Wodenhorgr w Yppsali, Omen; dodano trzy publiczne pozycje do listy miejsc.
- **Hordalands:** kupieckie królestwo Alreka Erikssona, port Innrihólmur, obronne Alrekstad, wojownicze Voss, Góry Lodowego Grzbietu, Rozłupany Hełm i legendę Jaskini Fafnira. **Rzemieślniczym królestwem jest Fjordane**, a nie Hordalands.
- **Gardarike:** kraina czterech nordycko-ruskich rodów, szlaki rzeczne i Tiwoz oraz Holmgard, Nowogród, Helgisrata, Truvorsberg. Nowe miejsca są encyklopedyczną geografią z podręcznika, **nie oznaczają, że bohaterowie je odwiedzili**.

Nowe grafiki (już obecne w repo): `assets/locations/Eylenda.png`, `Ejkjavik.png` oraz `Kurchan Harold Hardrary.png` są używane w odpowiednich jawnych kartach.

**Bezpieczeństwo kanonu:** pominięto wątki z sekcji „Rumors”, nieodkryte zagadki i przygody Skalda. Nie dodano NPC do powiązań drużyny, nie wpisano przyszłych zdarzeń ani posiadaczy artefaktów. Nie zmieniono istniejących ID. Agder/Hordalands/Fjordane zachowują różne tożsamości, Hrafnvik i Skjordvik pozostają bez przypisania do jednego z królestw.

Testy: `node scripts/check-world-atlas-two-maps.mjs` wraz z `check-public-atlas.mjs`, `check-public-maps.mjs`, `check-map-interactions.mjs`, `check-unified-atlas.mjs`, `check-public-deep-links.mjs` i `check-navigation-history.mjs`, wszystkie w GitHub Actions.

## Bestiariusz — spotkania z sezonów I i V (19.11.2026)

Dodano cztery **jawne, rozegrane spotkania** do istniejącego trolla:
- **Backahast** — nie „Black Caust”: wodny stwór z czarnej sadzawki w pierwszym sezonie. Brak osobnego publicznego epizodu Kroniki i karty miejsca oznacza **brak linków**, nie fałszywe odsyłacze do Eylendy lub innego wydarzenia. Wpis nie ujawnia statystyk, tajemnych zachowań i nie opisuje niesprawdzonego końca przeciwnika.
- **Draugry — nieumarli wojownicy** — strażnicy mogił na drodze do kurhanu, odsyłacz do rozdziału `kurhan-gungnir`.
- **Harald Hardrada — nieumarły król** — finałowy przeciwnik w kurhanie, którego historia w rozegranej sadze kończy się spoczynkiem.
- **Zjawy z zapomnianego gospodarstwa** — duchy, które drużyna pomogła przeprowadzić ku Helheimowi; **nie klasyfikujemy ich jako wrogów pokonanych w walce**.

W `app.js` karty Bestiariusza tolerują `placeId:null` / `eventId:null` wyłącznie dla prawdziwie opisanych spotkań bez udostępnionego jeszcze rozdziału. Linki do Atlasu i Kroniki tworzą się tylko dla potwierdzonych identyfikatorów. Stare ID bestiariusza, artefaktów i rozdziałów pozostają niezmienione.

## Nowe grafiki lokacji (19.11.2026)

Do `assets/locations/` dotarło **sześć nowych plików**, ale dwa mają identyczny tytuł Thingvelliru i tę samą liczbę bajtów (`Stormlit Thingvellir Assembly Plain.png` oraz wariant ` (1).png`). Zachowano oba pliki bez usuwania. Pięć tematycznych ilustracji podłączono do istniejących jawnych kart: Kocioł Bogów (gorące jezioro), Harstad (sala miodowa), Yppsala–Wodenhorgr (rytuał przy drzewie), Thingvellir (miejsce zgromadzeń w podręczniku, **nie kampanijny Althing w Ejkjaviku**) i Omen (targ/kuźnia nad fiordem). Żadna z ilustracji nie oznacza potwierdzenia nieznanych współrzędnych.

Testy: `node scripts/check-bestiary-encounters.mjs`, `node scripts/check-public-deep-links.mjs`, `node scripts/check-public-atlas.mjs`, pełne CI.

## Obrazy Bestiariusza i Przedmiotów oraz gesty na mapie — 19.11.2026

- Utworzono **`assets/bestiary/`** i **`assets/items/`** jako odrębne katalogi z instrukcjami. Foldery zawierają po jednym `README.md`, ponieważ Git nie przechowuje pustych katalogów. Można bezpośrednio dodawać tam PNG, JPG lub WebP, z małymi nazwami bez spacji, np. `backahast.png`, `draugry.webp`, `gungnir.png`. Samo dodanie pliku **nie podłącza jeszcze grafiki do karty**; dopiero po zweryfikowaniu ID i jawności obrazu przypisuje się go do danych. Nie publikujemy nieujawnionych postaci ani przedmiotów.
- Na obu ilustracjach Atlasu świata (`drengrlands`, `gardarike`) działa teraz **pinch-to-zoom dwoma palcami**, przesuwanie **jednym palcem po przybliżeniu**, przybliżanie wokół środka gestu, ograniczenia przesunięcia do krawędzi, zoom 100–500%, przyciski +/−, reset i zoom kółkiem myszy. Zwykłe tapnięcie w oznaczoną krainę nadal otwiera jej opis, a po szczypaniu gest nie uruchamia przypadkowego linku. Przełączenie mapy zeruje zoom i przesunięcie.
- `touch-action:none` dotyczy **wyłącznie prostokąta mapy**, aby przeglądarka mobilna nie przejmowała szczypania. Przewijanie całej strony nadal działa poza ilustracją mapy. Widoczna na telefonie wskazówka objaśnia gesty.
- Test regresji `node scripts/check-mobile-world-map-gestures.mjs` symuluje szczypanie, przesunięcie i reset na obu mapach, sprawdza zakres zoomu i zachowanie kliknięć. Test uruchamiany w GitHub Actions wraz z dotychczasowymi kontrolami.

## Przedmioty znane z pierwszego tomu i nordyckich podań (19.11.2026)

Oprócz Gungnira publiczny katalog `data.js → items` zawiera teraz trzy osobne, udostępnialne karty:
- **Hrafnsauga — „Oko Kruka”** (`hrafnsauga-oko-kruka`): zaginiony rodowy relikt. Opis obejmuje tylko to, co widnieje na **handoucie dla graczy** z Appendix O do autorskiego Tomu I „Wiosenne roztopy” — dwa krucze łby, ciemny szklisty rdzeń, runy i zaginięcie po zabójstwie jarla. Nie wyjaśnia działania przedmiotu, jego pochodzenia ani obecnego miejsca.
- **Srebrne krążki** (`srebrne-krazki`): nietypowo równe srebro; handout podaje, że przybysz płacił nim ludziom Skjoldvik. Nie łączymy tej nazwy automatycznie z inną osadą z aktualnego Atlasu i nie przypisujemy niepotwierdzonego wydarzenia Kroniki.
- **Złote jabłka Idunn** (`zlote-jablka-idunn`): jawny **motyw z nordyckich podań**, nie potwierdzona zdobycz ani przedmiot o ustalonych statystykach. W autorskim Tomie I i opublikowanej Kronice brak potwierdzenia odnalezienia złotych jabłek. Oficjalna zdolność o nazwie *Apples of Idunn* jest odrębną mechaniką postaci i nie daje podstaw, by przypisać fizycznemu owocowi bonusy.

Wszystkie trzy nowe karty mają `placeId:null` i `eventId:null`, ponieważ brak osobnego zweryfikowanego publicznego rozdziału i karty miejsca; renderer nie tworzy fałszywych linków. Nie wpisano żadnej wiedzy ze stron Skalda z autorskiego scenariusza (nawet do komentarzy). Arm-ring Ketila Brandssona oraz biały materiał z tulejką występują na załączonym handoucie, ale nie zostały dodane bez wyraźnej decyzji, że zostały już odkryte.

Ilustracje przedmiotów można później dołączyć jako pliki do `assets/items/`. Nie użyto niskiej rozdzielczości wycinków ze zrzutu handoutu. Test: `node scripts/check-player-items.mjs` oraz `node scripts/check-public-deep-links.mjs`.

### Ilustracje czterech kart Przedmiotów

Po dodaniu plików do `assets/items/` podłączono cztery rzeczywiście przesłane obrazy:
- `gungnir` → `Mythic Runic Spear of Asgard (1).png`
- `hrafnsauga-oko-kruka` → `Nordycki Amulet Wszechwidzącego Oka.png`
- `srebrne-krazki` → `Tajemnicze srebrne medaliony w półmroku.png`
- `zlote-jablka-idunn` → `Golden Apples in a Norse Great Hall.png`

Niepowiązany obraz `Futurystyczna szklana kapsuła na satynie.png` pozostaje zachowany, ale nie ma publicznej karty — samo przesłanie obrazu nie oznacza, że drużyna znalazła przedmiot. Idunn nadal figuruje jako motyw legendarny, nie zdobyty artefakt. Renderer `app.js` pokazuje obraz miniaturek w skróconych kartach i większą ilustrację po rozwinięciu, z obsługą mobilną; jeśli wpis nie ma `image`, pozostaje poprzednia runa. Wdrożenie nie zmienia źródeł ani właściwości przedmiotów.

## Bestiariusz: przesłane ilustracje (19.11.2026)

Bez tworzenia nowych stworzeń podłączono cztery obrazy **obecne w publicznym repo** do spotkań już opisanych w Kronice:
- `backahast`: `assets/bestiary/Wikingowie kontra morski potwór w jaskini.png`;
- `draugry-kurhanu`: `assets/bestiary/Howling Draugr Beneath Ancient Runes.png`;
- `harald-hardrada-nieumarly`: `assets/bestiary/Clash in the Glacial Sanctuary.png` (ilustracja tematyczna sceny starcia);
- `zjawy-z-gospodarstwa`: `assets/bestiary/Aurora Welcome at the Turf House.png` (ilustracja tematyczna gospodarstwa).

`assets/bestiary/Verðandi in the Moonlit Shrine.png` pozostaje w repozytorium, lecz nie jest przypisany do trolla ani do nowego wpisu — nazwa pliku nie potwierdza związku z potworem. Troll z Doliny Olbrzymów otrzymał następnie właściwą ilustrację `assets/bestiary/Viking Warriors Face the Caged Highland Giant.png`, przesłaną po utworzeniu tej zmiany. Zatem wszystkie pięć kart Bestiariusza mają własne ilustracje. Nie zmieniono opisów potworów, odnośników do miejsc i rozdziałów, ID ani tajemnic MG. Widok kart korzysta z istniejącego już renderera miniatur i powiększonych obrazów; wymieniono tylko `data.js` i wersję cache w `index.html`. `scripts/check-bestiary-encounters.mjs` weryfikuje realne oryginalne pliki PNG, ścieżki i brak fałszywych przypisań.

## Gardarike — postacie i lokacje (27.11.2026)

Dodano sześć kart NPC: Świętosław Rurykowicz (`swietoslaw`), Vlad (`vlad`), Rogwłod (`rogwlod`), Szebor (`szebor`), Mirosława (`miroslawa`), Daugirdas (`daugirdas`). Asgrim pozostaje bohaterem gracza z dotychczasowym portretem. Sieć postaci ma teraz 38 kart, 31 relacji i płótno 1600×1250; dotychczasowe pozycje kart zachowano. Atlas zawiera Holmgard i Jaćwieski Ostrów (`jacwieski-ostrow`), Bestiariusz — Verðandi (`verdandi`). Nowe karty mają puste pola `image` do czasu przypisania ilustracji. Opisy nie rozstrzygają wyników wyprawy, a wpis Bestiariusza nie wskazuje nieistniejącego rozdziału Kroniki. Przy późniejszym przypisywaniu portretów należy odtworzyć manifest i miniatury zgodnie z powyższą instrukcją.

### Ilustracje Gardarike — przypisanie

Podłączono sześć oryginalnych portretów NPC, dwa obrazy atlasu oraz finałową ilustrację Verðandi przy krośnie. Asgrim zachowuje dotychczasowy zoptymalizowany portret. Nowe PNG korzystają z istniejącego odroczonego ładowania oryginałów do czasu wygenerowania WebP; dotychczasowe miniatury i manifest pozostają bez zmian. Test portretów weryfikuje obecność i format sześciu nowych oryginałów, a dla pozostałych utrzymuje wymagania WebP i kompresji. Nie usunięto żadnego pliku użytkownika.
