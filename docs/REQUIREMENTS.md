# Wymagania funkcjonalne i kryteria akceptacji

Statusy: **MUST** — wymagane; **SHOULD** — zalecane; **LATER** — późniejszy etap. Wszystkie nowe wymagania są docelowe, nie oznaczają implementacji.

## A. Zakupy i katalog

- **REQ-SH-01 (MUST):** zachować obecne dodawanie, edycję, soft delete, undo, ilości, jednostki, kategorie, sortowanie, filtry, recurring, reset miesiąca i import/eksport.
- **REQ-SH-02 (MUST):** pozycja listy może opcjonalnie wskazywać Product z katalogu; istniejące rekordy i ID zachować, jeśli audyt potwierdzi bezpieczną migrację.
- **REQ-SH-03 (MUST):** status kupiono jest niezależny od Purchase i StockIntake.
- **REQ-CAT-01 (MUST):** katalog produktu istnieje niezależnie od listy i stanu.
- **REQ-CAT-02 (MUST):** warianty i EAN odróżniają gramaturę/pojemność.

## B. Ikony i zdjęcia

- **REQ-IMG-01 (MUST):** produkt ma ikonę biblioteczną, ikonę użytkownika lub fallback.
- **REQ-IMG-02 (MUST):** użytkownik może zrobić zdjęcie lub wybrać z galerii.
- **REQ-IMG-03 (MUST):** zdjęcie przechodzi automatyczne przygotowanie do ikony: normalizacja, crop, centrowanie, próba usunięcia tła, resize do max 256×256 i kompresja.
- **REQ-IMG-04 (MUST):** WebP z alpha preferowane; format fallback musi być obsłużony przez docelowe przeglądarki.
- **REQ-IMG-05 (MUST):** pokazać preview i wymagać akceptacji.
- **REQ-IMG-06 (MUST):** oryginał domyślnie odrzucany po udanym przetworzeniu; brak uploadu do AI bez zgody.
- **REQ-IMG-07 (MUST):** ikona jest cache'owana offline i widoczna obu członkom gospodarstwa po synchronizacji.
- **REQ-IMG-08 (MUST):** błąd przetwarzania/uploadu ma fallback i nie może utracić produktu ani poprzedniej ikony.
- **REQ-IMG-09 (SHOULD):** docelowo plik najczęściej 20–100 KB; przekroczenie celu nie może powodować utraty jakości do poziomu nieczytelności.
- **REQ-IMG-10 (MUST):** lokalna biblioteka ikon musi mieć zgodną licencję komercyjną i zostać opisana w pliku `ASSET_LICENSES.md`.

Kryteria:
- wejściowy JPEG/PNG/HEIC (o ile przeglądarka wspiera dekodowanie) zostaje poprawnie zorientowany lub odrzucony z jasnym komunikatem;
- gotowy asset ma wymiary nie większe niż 256×256;
- transparentny WebP zachowuje alpha; fallback jest czytelny;
- awaria usuwania tła tworzy zwykły crop;
- przerwanie uploadu pozostawia lokalną kopię i stan oczekujący;
- dwa urządzenia wyświetlają tę samą ikonę po synchronizacji;
- aplikacja odtwarza ikonę offline po wcześniejszym pobraniu.

## C. Lokalizacje i zapasy

- **REQ-INV-01 (MUST):** lokalizacje konfigurowalne i hierarchiczne.
- **REQ-INV-02 (MUST):** domyślne lokalizacje obejmują kuchnię (lodówka, szafki, zamrażarka), spiżarnię, box garażowy i łazienkę.
- **REQ-INV-03 (MUST):** kategoria jest niezależna od lokalizacji.
- **REQ-INV-04 (MUST):** produkt może występować w wielu lokalizacjach.
- **REQ-INV-05 (MUST):** globalny stan to suma ilości kompatybilnych jednostek.
- **REQ-INV-06 (MUST):** tryby śledzenia exact, estimated, minimum.
- **REQ-INV-07 (SHOULD):** pełne opakowania i reszta otwartego opakowania mogą być przedstawione osobno.
- **REQ-INV-08 (MUST):** historia ruchów jest źródłem prawdy; saldo jest projekcją.
- **REQ-INV-09 (MUST):** każda operacja przyjęcia/ruchu jest idempotentna.
- **REQ-INV-10 (MUST):** obsłużyć partie przetworów bez ewidencji każdego słoika.

## D. Przyjęcia i zakupy

- **REQ-PUR-01 (MUST):** intake może być ręczny, z paragonu lub z podsumowania zakupów.
- **REQ-PUR-02 (MUST):** check-off listy nie tworzy ruchu magazynowego.
- **REQ-PUR-03 (MUST):** podsumowanie pozwala pominąć pozycje, zmienić ilość, przyjąć część ilości i podzielić lokalizacje.
- **REQ-PUR-04 (MUST):** Purchase i PurchaseLine są odrębne od StockIntake.
- **REQ-PUR-05 (MUST):** PurchaseLine zapisuje cenę, ilość, jednostkę, walutę, sklep i datę.
- **REQ-PUR-06 (MUST):** aliasy nazw z paragonów są zapamiętywane per gospodarstwo; dopasowanie niepewne wymaga potwierdzenia.

## E. Analityka

- **REQ-AN-01 (MUST):** osobny obszar Analityka.
- **REQ-AN-02 (MUST):** wykresy zużycia produktów i kategorii.
- **REQ-AN-03 (MUST):** wykresy historii cen produktu/wariantu i porównanie sklepów.
- **REQ-AN-04 (MUST):** miesięczne wydatki oraz podział według kategorii i sklepów.
- **REQ-AN-05 (MUST):** cena jednostkowa normalizowana do zgodnej jednostki bazowej.
- **REQ-AN-06 (MUST):** źródło i jakość danych zużycia muszą być widoczne.
- **REQ-AN-07 (MUST):** wydatki liczone z Purchase/PurchaseLine, nigdy z samego StockIntake.
- **REQ-AN-08 (SHOULD):** prognozy dni zapasu i popytu dopiero przy wystarczających danych.
- **REQ-AN-09 (SHOULD):** eksport raportów i porównanie okresów.

Kryteria:
- brak danych powoduje stan pusty, a nie zerową lub wymyśloną prognozę;
- szacunki zużycia są jawnie oznaczone;
- cena produktu z różnych rozmiarów opakowań jest porównywana po konwersji do wspólnej jednostki;
- StockIntake bez Purchase nie zwiększa wydatków;
- korekta stanu nie jest automatycznie traktowana jako zakup.

## F. Bezpieczeństwo, offline, synchronizacja

- **REQ-SYNC-01 (MUST):** zachować aktualną kontrolę dostępu i Firestore Rules.
- **REQ-SYNC-02 (MUST):** brak dual-write.
- **REQ-SYNC-03 (MUST):** LWW może dotyczyć konkurencyjnych zmian tego samego pola w prostych rekordach, ale nie jest algorytmem agregacji stock.
- **REQ-SYNC-04 (MUST):** ruchy magazynowe mają stabilne operation ID/idempotency key.
- **REQ-SYNC-05 (MUST):** nie uznawać cache za dowód autoryzacji.
- **REQ-SYNC-06 (MUST):** operacje offline nie mogą znikać bez komunikatu.
