# Plan techniczny — Home Manager

## 1. Założenia zachowane z istniejącego projektu
- React + Vite + TypeScript strict;
- Tailwind;
- PWA (`vite-plugin-pwa`);
- Dexie / IndexedDB;
- kontrakt repozytorium;
- Firebase Auth + Firestore;
- Vitest / React Testing Library;
- Cloudflare Pages.

Wersje i stan implementacji należy zweryfikować w kodzie. Nie zakładać, że planowane adaptery są gotowe.

## 2. Decyzje docelowe
1. Rozwijać istniejący kod, bez greenfield rewrite.
2. Katalog Product jest wspólny dla Shopping i Inventory.
3. ShoppingListItem, Purchase, StockIntake i StockMovement są osobnymi bytami.
4. Check-off nie generuje stock movement.
5. StockMovement journal jest źródłem prawdy; StockBalance projekcją.
6. Addytywne operacje magazynowe mają idempotency key; nie używać LWW do ilości.
7. PurchaseLine przechowuje historię cen.
8. Product ma `iconSource`, `iconKey` lub referencję assetu.
9. Zdjęcie jest przetwarzane lokalnie do maks. 256×256 WebP/PNG, a oryginał odrzucany domyślnie.
10. Assety przechowywać poza dokumentem Firestore; lokalny cache w IndexedDB.
11. Analityka jest osobną sekcją; dane gromadzone od wcześniejszych faz.
12. Fizyczny schemat Firestore/Dexie dopiero po T-001.

## 3. Image processing
- browser decode / ImageBitmap lub równoważny mechanizm;
- normalizacja orientacji;
- crop/centering;
- opcjonalne on-device background removal;
- resize 256×256 max;
- WebP alpha preferowane, PNG fallback;
- preview i akceptacja;
- local Blob cache + pending upload;
- asset path/version/hash w katalogu;
- nie wysyłać do AI bez zgody.

Nie wybierać biblioteki background-removal ani formatu bez testu jakości, bundle size, wsparcia przeglądarek i wydajności na telefonie.

## 4. Sync
- zachować istniejący adapter i kontrakt tam, gdzie to możliwe;
- audytować `useLiveQuery` i subskrypcje;
- brak dual-write;
- bezpieczny switch repozytorium;
- idempotentne operation IDs dla stock;
- nie implementować drugiej outbox, zanim audyt nie potwierdzi luki.

## 5. Roadmap
Szczegóły w `ROADMAP.md`. T-001 jest pierwszym zadaniem i gate przed kodem.
