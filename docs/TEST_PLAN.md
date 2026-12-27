# Plan testów

## 1. Reguła

Testy muszą pokrywać istniejące zachowanie Shopping List oraz nowe granice domenowe. Testy integracyjne/emulatorowe są wymagane dla Firestore i Storage. Nie deklarować testów, których nie uruchomiono.

## 2. Shopping List regresja

- CRUD, soft delete, undo, toast pojedynczy;
- ilości i konwersje;
- kategorie, sortowanie, filtry;
- recurring i oba tryby resetu miesiąca;
- import/eksport i walidacja;
- duplikaty lokalne i propozycja scalenia;
- synchronizacja i statusy.

## 3. Product Catalog / ikony

- tworzenie i edycja produktu;
- biblioteczna ikona i fallback;
- JPEG/PNG/WebP oraz formaty nieobsługiwane;
- EXIF orientation;
- plik uszkodzony, za duży, MIME spoofing;
- crop, resize max 256×256;
- alpha WebP i fallback;
- niepowodzenie background removal;
- cancel/accept preview;
- usunięcie oryginału po udanym przetworzeniu;
- storage failure, offline upload queue, retry;
- cache offline i synchronizacja dwóch urządzeń;
- wyścig dwóch zmian ikony.

## 4. Inventory

- przyjęcie ręczne, paragonowe i z podsumowania;
- idempotency: ponowienie tej samej operacji nie zwiększa stanu;
- check-off nie tworzy ruchu;
- intake części ilości i podział lokalizacji;
- transfer nie zmienia globalnego stanu;
- adjustment, waste i consumption;
- jednostki kompatybilne i niekompatybilne;
- exact/estimated/minimum;
- opakowania otwarte/zamknięte;
- partie przetworów i zgodność sum.

## 5. Sync / concurrency

- dwa urządzenia online/offline;
- LWW dla tego samego pola;
- różne pola nie nadpisują się;
- równoległe utworzenie produktu;
- retry i duplicate operationId;
- pending operation po restarcie;
- wylogowanie ze stanem pending;
- zmiana konta i brak przecieku cache;
- tombstones i restore.

## 6. Analytics

- wykres zużycia tylko z odpowiednich zdarzeń;
- estymacje oznaczone jako estimated;
- korekty inwentaryzacyjne nie są przedstawiane jako precyzyjne zużycie;
- wydatki z PurchaseLine;
- StockIntake bez Purchase nie wpływa na wydatki;
- cena jednostkowa dla kompatybilnych jednostek;
- brak danych / mało danych;
- filtrowanie czasu, kategorii i sklepu;
- eksport zgodny z widokiem.

## 7. Bezpieczeństwo

- dozwolony użytkownik;
- brak allowlisty / e-mail niezweryfikowany;
- obce gospodarstwo;
- brak auth;
- próby odczytu/zapisu cudzych produktów, zakupów, ruchów i assetów;
- upload pliku niezgodnego z limitem;
- testy Firestore Rules i Storage Rules.
