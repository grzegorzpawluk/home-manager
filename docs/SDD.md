# Software Design Description — Home Manager

**Wersja:** 2.0 (docelowa specyfikacja)  
**Status:** projekt docelowy; wymaga audytu i zatwierdzenia etapów implementacji  
**Produkt:** Home Manager — Shopping List + Home Inventory

## 1. Cel i zakres

Home Manager to jedna, współdzielona aplikacja PWA dla gospodarstwa domowego. Łączy:
1. listę zakupów;
2. katalog produktów;
3. magazyn domowy (zapasy);
4. przyjęcia i ruchy magazynowe;
5. zakupy, paragony i historię cen;
6. odrębną sekcję Analityka;
7. ekran Przegląd / Dashboard.

Aplikacja ma być mobile-first, wygodna jedną ręką, działać offline i synchronizować dane między dwoma członkami gospodarstwa. Istniejąca aplikacja Shopping List jest punktem wyjścia. Nie wolno bez uzasadnienia przepisywać jej od zera ani usuwać istniejących funkcji.

## 2. Zasady projektowe

- Zachować działające funkcje listy zakupów i istniejące identyfikatory danych, jeśli audyt potwierdzi możliwość migracji.
- Oddzielić katalog produktu, listę zakupów, zakup i stan magazynowy.
- Nie utożsamiać oznaczenia „Kupiono” z przyjęciem do zapasów.
- Zmiany addytywne w magazynie muszą być idempotentne; LWW nie jest strategią rozstrzygania ilości stock.
- Offline-first: operacje lokalne powinny pozostać trwałe i możliwe do zsynchronizowania.
- Security Rules są granicą bezpieczeństwa; ukrywanie UI nie jest autoryzacją.
- Dane źródłowe i historia zdarzeń nie mogą być po cichu nadpisywane przez projekcje.
- Stan obecny, docelowy, założenia i kwestie nierozstrzygnięte muszą być rozróżniane w dokumentacji.

## 3. Użytkownicy i kontekst

Docelowo dwóch członków jednego prywatnego gospodarstwa. Główne użycie na telefonach, w domu i sklepie, czasem przy słabym lub zerowym zasięgu. Desktop jest wspierany.

## 4. Główne obszary aplikacji

### 4.1 Zakupy

Zachowuje obecne możliwości:
- dodawanie, edycja, usuwanie i przywracanie pozycji;
- ilości i jednostki;
- kategorie, sortowanie, filtrowanie, wyszukiwanie;
- status kupiono;
- produkty stałe / recurring;
- reset miesięczny w istniejących trybach;
- import/eksport;
- synchronizacja współdzielonej listy.

W dalszym rozwoju pozycje listy mogą odwoływać się do wspólnego katalogu produktu. Migracja istniejących rekordów musi zachować ID, jeśli jest to bezpieczne i możliwe.

### 4.2 Katalog produktów

Jeden wspólny katalog wykorzystywany przez Zakupy i Zapasy. Produkt istnieje niezależnie od tego, czy jest na aktualnej liście i czy ma stan magazynowy.

Przykładowe dane:
- nazwa, marka, wariant/gramatura;
- EAN/identyfikatory;
- kategoria;
- jednostka bazowa i rozmiar opakowania;
- tryb śledzenia;
- minima i poziom docelowy;
- aliasy nazw z paragonów;
- ikona produktu.

EAN identyfikuje konkretny wariant. Przykładowo makaron 500 g i 1 kg to odrębne warianty.

### 4.3 Ikony i zdjęcia produktów

Użytkownik może:
- wybrać ikonę z lokalnej, licencjonowanej biblioteki;
- zrobić zdjęcie aparatem lub wybrać zdjęcie z galerii;
- zaakceptować automatycznie przygotowaną ikonę;
- wrócić do ikony bibliotecznej lub domyślnej.

Zdjęcie jest automatycznie przetwarzane do małej, spójnej wizualnie miniatury:
1. walidacja typu i rozmiaru wejściowego;
2. dekodowanie i normalizacja orientacji;
3. wykadrowanie głównego obiektu i wycentrowanie;
4. próba usunięcia tła, preferencyjnie lokalnie na urządzeniu;
5. zachowanie przezroczystości, jeśli format i przetwarzanie na to pozwalają;
6. zmiana rozmiaru do maksymalnie 256 × 256 px;
7. kompresja do WebP z kanałem alpha, jeśli obsługiwane; fallback do PNG/JPEG/WebP bez alpha zależnie od możliwości;
8. podgląd przed zapisaniem.

Docelowy rozmiar ikony: orientacyjnie 20–100 KB, zależnie od złożoności obrazu. To cel optymalizacyjny, nie gwarantowany limit. Oryginalne zdjęcie jest domyślnie odrzucane po udanym przetworzeniu. Nie deklarujemy wektoryzacji do SVG — to zoptymalizowany obraz rastrowy o wyglądzie ikony.

Przetwarzanie lokalne jest preferowane. Nie wysyłać zdjęć do zewnętrznego AI bez osobnej, świadomej zgody. Jeżeli usunięcie tła nie powiedzie się, użyć zwykłej przyciętej miniatury. Awaria uploadu nie może usunąć lokalnej ikony ani danych produktu.

Ikona należy do produktu, a nie do lokalizacji lub pojedynczej partii. Obowiązuje w Zakupach, Zapasach, wyszukiwaniu i podsumowaniach. Ma działać offline po zapisaniu w cache.

### 4.4 Zapasy

Magazyn pokazuje ilości produktów według lokalizacji. Jeden produkt może być przechowywany w wielu lokalizacjach. Globalny stan to suma kompatybilnych ilości w lokalizacjach.

Początkowe lokalizacje:
- Kuchnia
  - Lodówka
  - Szafki / szybki dostęp
  - Zamrażarka
- Spiżarnia
- Box garażowy
- Łazienka

Łazienka obejmuje przykładowo: zapasowe szczoteczki, pasty, mokry papier toaletowy, papier toaletowy, płyny do podłóg, kosmetyki, środki higieny i chemię domową. Lokalizacje są konfigurowalne, hierarchiczne, można je dodawać, edytować, przenosić i archiwizować. Kategoria produktu jest niezależna od lokalizacji.

### 4.5 Przyjęcie do zapasów

Trzy niezależne ścieżki:
1. paragon — OCR/AI i ekran zatwierdzenia;
2. ręczne przyjęcie;
3. podsumowanie zakończonych zakupów na liście.

Podsumowanie listy umożliwia wybór pozycji, korektę ilości, pominięcie pozycji, przyjęcie części ilości, rozdzielenie między lokalizacje oraz dodanie daty i ceny. Nie każda pozycja listy oznacza zakup. Nie każdy zakup pochodzi z listy. Nie każde przyjęcie oznacza nowy wydatek.

Każde zatwierdzenie przyjęcia ma stabilny identyfikator operacji / klucz idempotencji. Retry i synchronizacja nie mogą naliczyć stanu ponownie.

### 4.6 Ruchy magazynowe

Historia zdarzeń jest źródłem prawdy:
- intake;
- consumption;
- adjustment;
- waste;
- transfer in/out;
- production.

Stan bieżący może być projekcją/cache wyliczaną z ruchów. Nie wolno niezależnie utrzymywać dwóch źródeł prawdy, które mogą się rozjechać.

Tryby śledzenia:
- `exact` — dokładne ilości;
- `estimated` — ilości szacunkowe;
- `minimum` — stan jakościowy: jest / mało / brak.

Użytkownik nie będzie rejestrował każdego użycia. Model i analityka muszą obsługiwać okresowe korekty i inwentaryzacje.

### 4.7 Otwarte i zamknięte opakowania

Docelowo model powinien pozwolić odróżnić liczbę pełnych opakowań od reszty w otwartym opakowaniu. Przykład: 1 zamknięte opakowanie mąki 1 kg + 400 g w otwartym opakowaniu = 1,4 kg. Preferowany jest model package count + opened remainder, ale szczegóły i kompatybilność jednostek wymagają zatwierdzenia po audycie.

### 4.8 Przetwory i partie

Partie przetworów są ważne i powinny być obsługiwane jako osobny byt:
- produkt;
- data produkcji;
- ilość i liczba słoików;
- pojemność;
- lokalizacja;
- opcjonalna data najlepiej spożyć przed;
- składniki, przepis, notatki i zdjęcia.

Nie śledzić każdego słoika indywidualnie. Dla produktów batch-tracked stan partii powinien być źródłem prawdy; nie tworzyć niezależnego, dublującego stanu produktu.

## 5. Zakupy, paragony i ceny

Zakup jest zdarzeniem finansowym. Purchase zawiera PurchaseLine z opisem, ilością, jednostką, ceną, sumą, datą, sklepem i walutą. Cena historii należy do PurchaseLine, nie do produktu ani stanu.

Paragony:
- OCR jako pierwsza linia;
- dopasowanie przez nazwy, markę, wariant, sklep, aliasy i historię;
- nazwy paragonowe mogą być skrócone;
- niepewne dopasowanie wymaga potwierdzenia;
- aliasy i poprawki użytkownika są zapamiętywane;
- AI może być fallbackiem dla niejednoznacznych pozycji, ale tylko jako sugestia;
- bez AI i internetu musi pozostać ręczny fallback;
- żadne rozpoznanie nie może samo zatwierdzić zakupu lub ruchu magazynowego.

## 6. Analityka — odrębna sekcja

Analityka jest pełnoprawnym obszarem nawigacji, nie tylko zestawem widgetów na Dashboardzie. Zawiera co najmniej:

### 6.1 Zużycie produktów
- wykres zużycia konkretnego produktu;
- zużycie według kategorii;
- trendy miesięczne;
- produkty zużywane najszybciej;
- średnie zużycie;
- szacowane dni zapasu.

Źródła zużycia muszą być oznaczone: jawnie zarejestrowane zdarzenia kontra szacunki z różnic inwentaryzacji/korekt. Nie prezentować szacunków jako precyzyjnych pomiarów. Jeżeli dane są niewystarczające, pokazać brak/niski poziom wiarygodności zamiast wymyślać wynik.

### 6.2 Historia i porównanie cen
- wykres ceny wariantu produktu w czasie;
- porównanie cen między sklepami;
- cena jednostkowa za kg/l/szt.;
- min/średnia/max i zmiana ceny;
- filtrowanie po dacie, sklepie i produkcie.

Porównywać wyłącznie zgodne warianty i jednostki. Nie zestawiać np. 500 g i 1 kg bez przeliczenia na wspólną jednostkę bazową.

### 6.3 Miesięczne wydatki
- suma wydatków według miesiąca;
- kategorie i sklepy;
- historia i trendy;
- raporty i eksport.

Źródłem wydatków są Purchase/PurchaseLine, a nie StockIntake. StockIntake może pochodzić z zakupu, zapasu ręcznego lub innego źródła i nie zawsze jest wydatkiem.

### 6.4 Prognozy i raporty
Późniejsze rozszerzenia:
- prognozowanie zapotrzebowania;
- sugerowanie uzupełnienia zapasów;
- raporty i eksport;
- porównania okresów;
- automatyzacje i integracje.

Dane do analityki muszą być gromadzone już w fazach wcześniejszych. UI wykresów planowane jest w Fazie 6.

## 7. Nawigacja i UX

Docelowe obszary: Zakupy, Zapasy, Analityka i Przegląd. Preferowana jest nawigacja mobilna, ale ostateczny układ 4 obszarów należy zweryfikować prototypem i testami użyteczności. Nie wolno usuwać Analityki ani redukować jej do dashboardu. Przegląd może być ekranem startowym, a trzy pozostałe obszary głównymi zakładkami — decyzja UI/UX do walidacji.

## 8. Architektura logiczna

Warstwy:
- UI / widoki;
- feature hooks / use cases;
- domena;
- kontrakty repozytoriów;
- adapter lokalny Dexie;
- adapter współdzielony Firestore;
- storage zasobów graficznych;
- procesowanie obrazów;
- projekcje analityczne.

Szczegóły fizycznego modelu, ścieżek Firestore, wersji Dexie i indeksów wymagają Task 001.

## 9. Synchronizacja

Obecna strategia listy zakupów wykorzystuje LWW dla zmian tego samego pola, częściowe aktualizacje i propozycje ręcznego scalania duplikatów. Nie przenosić tej strategii automatycznie na addytywne operacje magazynowe.

Firestore nie zapewnia transakcji offline. Rozważyć trwały lokalny dziennik operacji/outbox z identyfikatorami, idempotentne przetwarzanie po stronie serwera i deterministyczne projekcje. Nie budować drugiej kolejki bez uzasadnienia; najpierw audyt istniejącej obsługi offline i Firebase SDK.

## 10. Bezpieczeństwo i prywatność

- zachować aktualny model allowlisty i Security Rules;
- nie umieszczać sekretów AI w frontendzie;
- oryginalne zdjęcia nie są domyślnie przesyłane do usług zewnętrznych;
- ikony użytkownika są zasobami gospodarstwa i podlegają kontroli członkostwa;
- walidować MIME, rozmiar i dekodowanie obrazów;
- kontrolować limity uploadu i koszt storage;
- eksport/backup powinien uwzględniać metadane ikon, a sposób eksportu samych assetów ustalić;
- logi nie mogą zawierać tokenów, sekretów ani pełnych danych wrażliwych.

## 11. Roadmap

Sześć faz:
1. Audyt i plan migracji.
2. Zintegrowana aplikacja, katalog, nawigacja, podstawowe zapasy i ikony biblioteczne.
3. Ruchy magazynowe, przyjęcia, zużycie, opakowania, minima, podsumowanie zakupów i przetwory.
4. EAN i zewnętrzne dane produktów.
5. Zakupy, ceny, paragony, OCR, aliasy i AI.
6. Analityka, wykresy zużycia/cen/wydatków, prognozy, raporty, eksport, automatyzacje i integracje.

## 12. Kryteria gotowości

Każda faza ma własne testy i akceptację. Nie oznaczać funkcji jako gotowej na podstawie samego opisu lub ręcznego skonfigurowania danych w Firebase Console. Zmiany w produkcji i deploy wymagają osobnej zgody.
