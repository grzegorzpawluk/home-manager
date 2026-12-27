# UI / UX — Home Manager

## 1. Priorytety

- mobile-first, obsługa jedną ręką;
- czytelność w sklepie i przy słabym zasięgu;
- krótkie ścieżki dla częstych czynności;
- spójne ikony produktów;
- wyraźne oddzielenie zakupów od zapasów;
- dostępność, odpowiedni kontrast i cele dotykowe.

## 2. Nawigacja

Obszary docelowe:
- Zakupy;
- Zapasy;
- Analityka;
- Przegląd.

Wstępna propozycja: Przegląd jako ekran startowy, a Zakupy/Zapasy/Analityka jako trzy główne pozycje dolnej nawigacji. Możliwa jest też nawigacja czteropozycyjna, jeśli testy pokażą, że jest czytelna na małych ekranach. Nie usuwać Analityki jako osobnego obszaru.

## 3. Lista zapasów

Wiersz produktu:
- ikona po lewej;
- nazwa i wariant;
- lokalizacja lub liczba lokalizacji;
- ilość/jednostka;
- stan (dokładny/szacunkowy/minimum);
- skrócone akcje.

Ikona powinna mieć stały kontener, np. 40–56 px, `object-fit: contain`, neutralne tło. Brak ikony → placeholder kategorii.

## 4. Wybór ikony

Ekran/sekcja edycji produktu:
- biblioteka gotowych ikon;
- „Zrób zdjęcie”;
- „Wybierz z galerii”;
- podgląd przetworzonej ikony;
- zaakceptuj / ponów / anuluj;
- przywróć ikonę domyślną.

Oryginalne zdjęcie nie powinno być domyślnie zachowywane. Informować użytkownika, że aplikacja zapisuje zoptymalizowaną ikonę, a nie pełne zdjęcie.

## 5. Widok Analityki

Podstawowe widoki:
- Zużycie;
- Ceny;
- Wydatki.

Filtry: zakres czasu, produkt/kategoria, sklep. Każdy wykres ma stan pusty, opis źródła danych i rozróżnienie estymacji. Prognoza pokazuje poziom wiarygodności.

## 6. Przyjęcie

Przyjęcie z podsumowania listy ma umożliwiać:
- wybór pozycji;
- ilość faktycznie kupioną;
- ilość przyjmowaną;
- lokalizację;
- rozdział między lokalizacje;
- cenę/datę, jeśli znane;
- pominięcie.

Nie wykonywać przyjęcia przez sam check-off.

## 7. Łazienka

Łazienka jako domyślna lokalizacja w drzewie zapasów. Przykładowe grupowanie w UI: higiena, kosmetyki, chemia. Są to kategorie/tagi produktów, nie podlokalizacje obowiązkowe.
