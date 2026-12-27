# Model domenowy

## 1. Granice domen

### Product Catalog
Definiuje, czym jest produkt/wariant. Nie zawiera bieżącego stanu ani ceny zakupu.

### Shopping
Definiuje intencję zakupową i postęp listy. `checked` oznacza zakończenie pozycji na liście, nie dowód zakupu ani przyjęcia.

### Purchasing
Rejestruje faktyczne zdarzenie zakupu, sklep, datę, pozycje i ceny.

### Inventory
Rejestruje przyjęcia, zużycie, korekty, straty, transfery i produkcję. Stan wynika z dziennika ruchów (lub kontrolowanej projekcji).

### Analytics
Odczytuje dane z Purchasing i Inventory, zachowując pochodzenie oraz wiarygodność danych.

## 2. Główne reguły biznesowe

1. Product może istnieć bez ShoppingListItem i bez StockBalance.
2. ShoppingListItem może istnieć bez Product podczas migracji/legacy.
3. Oznaczenie pozycji jako kupionej nie generuje Purchase ani StockMovement.
4. Purchase nie musi pochodzić z listy.
5. StockIntake może być bez Purchase (np. ręczne wprowadzenie zapasu początkowego).
6. Jeden Purchase może być przyjęty częściowo, w różnych lokalizacjach.
7. Jedno przyjęcie może dotyczyć tylko części ilości PurchaseLine.
8. Każda operacja zmieniająca stan ma niepowtarzalny operation ID.
9. Saldo lokalizacji jest wyliczane z ruchów lub utrzymywane jako odtwarzalna projekcja.
10. Cena jest faktem zakupu na PurchaseLine, nie atrybutem produktu.
11. Dla batch-tracked preserves partie są źródłem prawdy o pozostałej ilości.
12. Kategorie nie określają lokalizacji.

## 3. Encje i odpowiedzialności

- **Household:** granica współdzielenia i autoryzacji.
- **Product:** kanoniczny produkt/rodzina lub wariant — dokładny podział Product/ProductVariant ustalić po audycie.
- **ProductIdentifier:** EAN i inne identyfikatory wariantu.
- **ProductAlias:** skrócone nazwy z paragonów, powiązane z produktem i opcjonalnie sklepem.
- **Category:** kategoria produktu.
- **Location:** hierarchiczna lokalizacja magazynowa.
- **ShoppingList:** lista/cykl zakupowy.
- **ShoppingListItem:** pozycja listy, opcjonalne productId.
- **Purchase:** zdarzenie zakupowe.
- **PurchaseLine:** pozycja zakupu i źródło prawdy dla historii cen.
- **Receipt:** plik/metadane paragonu i status OCR/review.
- **StockIntake:** potwierdzone przyjęcie do magazynu.
- **StockMovement:** niezmienny wpis zmieniający ilość.
- **StockBalance:** projekcja/cache.
- **PreserveBatch:** partia przetworów.
- **ProductAsset:** metadane ikony użytkownika i ścieżka do zoptymalizowanego pliku.

## 4. Przepływy

### Zakupy → zakup → magazyn
Lista -> check-off (nie zmienia magazynu) -> użytkownik wybiera „Podsumuj zakupy” -> tworzy/uzupełnia Purchase -> zatwierdza wybrane ilości -> StockIntake -> StockMovement -> projekcja stanu.

### Paragon → zakup → magazyn
Zdjęcie paragonu -> OCR -> dopasowanie -> ekran weryfikacji -> Purchase/PurchaseLine -> opcjonalne przyjęcie -> ruchy.

### Ręczne przyjęcie
Wybór produktu, ilości, lokalizacji i daty -> zatwierdzenie -> StockIntake z idempotency key -> StockMovement.

### Zużycie
Ręczny wpis albo okresowa inwentaryzacja/korekta. W przypadku różnicy inwentaryzacyjnej źródło i dokładność oznaczyć jako estimated/inferred, nie jako jawny pomiar zużycia.

## 5. Jednostki i ilości

- Ilości powinny być przechowywane w reprezentacji bezpiecznej dziesiętnie (np. integer w najmniejszej jednostce albo decimal-safe string/typ).
- Nie używać float do krytycznych sumowań bez uzasadnionej warstwy konwersji.
- Konwersja jest dozwolona tylko dla kompatybilnych wymiarów.
- szt., opakowania, g/kg, ml/l, słoiki, butelki, rolki, tabletki i inne jednostki muszą mieć jawne reguły.
- Nie sumować sztuk z kilogramami.

## 6. Tryby śledzenia i jakość danych

`exact`: wpisy ilościowe są dokładne w granicach jednostki.  
`estimated`: wartości są przybliżone lub pochodzą z oszacowania.  
`minimum`: stan jakościowy (jest/mało/brak).

Każde zdarzenie zużycia powinno mieć `source`/`measurementMethod`, np. `explicit`, `stocktake_difference`, `manual_adjustment`. Analityka ma rozróżniać te źródła.
