# Zakupy, paragony, OCR i dopasowanie produktów

## 1. Cele

Szybsze rejestrowanie zakupów i cen bez konieczności ręcznego dodawania każdego produktu. OCR i AI mają pomagać, ale użytkownik zatwierdza wszystkie dane przed utworzeniem Purchase lub StockIntake.

## 2. Pipeline

1. Użytkownik robi zdjęcie lub importuje obraz/PDF paragonu.
2. OCR odczytuje sklep, datę, walutę, pozycje, ilości i ceny.
3. Parser normalizuje tekst i rozpoznaje sumy/rabaty.
4. Matcher porównuje nazwę, markę, wariant, jednostkę, sklep, aliasy i historię.
5. UI prezentuje pewność dopasowania i pozycje nierozpoznane.
6. Użytkownik koryguje/akceptuje.
7. Tworzony jest Purchase i PurchaseLine.
8. Opcjonalnie użytkownik przechodzi do przyjęcia wybranych ilości do magazynu.

## 3. Dopasowanie

Paragony zwykle nie zawierają EAN. Dopasowanie bazuje na:
- normalized name;
- aliasach gospodarstwa;
- aliasach dla konkretnego sklepu;
- marce i wariancie;
- cenie historycznej jako sygnale pomocniczym, nie dowodzie;
- ilości i jednostce;
- wcześniejszych potwierdzeniach użytkownika.

Nazwa skrócona jest akceptowalna, jeśli proces jest szybszy niż skanowanie każdego produktu. Niepewne dopasowanie pozostaje do zatwierdzenia.

## 4. Alias learning

Po ręcznej korekcie można zapisać alias rawText/normalizedText → Product. Alias jest per gospodarstwo, opcjonalnie per sklep. Nie nadpisywać aliasu bez kontroli konfliktu.

## 5. AI

AI może być fallbackiem dla niejednoznacznych pozycji. Powinno:
- zwracać propozycję i poziom pewności;
- nie zatwierdzać zakupu ani magazynu;
- nie otrzymywać danych bez świadomej zgody, jeśli wysyłane są zewnętrznie;
- działać za backend proxy, bez sekretów w frontendzie;
- mieć manual fallback i obsługę niedostępności sieci.

## 6. Ceny

PurchaseLine jest źródłem prawdy dla historii cen. Rozróżnić:
- cenę za opakowanie/pozycję;
- cenę jednostkową po przeliczeniu na baseUnit;
- rabaty i ilość;
- walutę.

Nie wnioskować wydatku z samego StockIntake.
