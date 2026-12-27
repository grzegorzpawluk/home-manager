# Architektura — Home Manager

## 1. Zasada
UI → feature hooks/use cases → domena → kontrakty repozytoriów → adaptery/storage. UI nie zna szczegółów Dexie/Firestore/Storage.

## 2. Moduły logiczne
- `shopping`: listy, pozycje, reset i import/export;
- `catalog`: produkty, warianty, EAN, aliasy, ikony;
- `inventory`: lokalizacje, ruchy, salda, partie;
- `purchasing`: zakupy, linie, paragony, ceny;
- `analytics`: read models, wykresy, raporty;
- `auth/sync`: gospodarstwo, membership, repozytorium i synchronizacja.

To docelowe granice logiczne, nie instrukcja natychmiastowego przenoszenia plików. Rzeczywisty układ repozytorium sprawdzić w T-001.

## 3. Warstwa danych
Obecny punkt wyjścia według dokumentacji: `ListRepository`, `DexieRepository`, Dexie i planowany `FirestoreRepository`. Hooki `useItems` i `useCategories` są w oddzielnych folderach. W dokumentacji opisano lukę: `useRepositoryQuery` używa Dexie `useLiveQuery`, więc Firestore wymaga abstrakcyjnej subskrypcji.

## 4. Asset pipeline
Input photo → validation → decode/orientation → crop/center → optional local background removal → resize → WebP/PNG compression → preview → accept → local IndexedDB Blob → async shared storage upload → product asset metadata. Każdy etap ma fallback i testy.

## 5. Analytics read models
Analytics konsumuje:
- StockMovement / stocktake-derived events dla zużycia;
- PurchaseLine dla cen i wydatków;
- Product/Category/Location dla grupowania.

Nie tworzyć analityki na podstawie samego StockBalance snapshotu, jeśli brak historii i źródła danych.
