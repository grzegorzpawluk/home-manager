# Roadmap — sześć faz

Zależności i statusy są w `docs/tasks.md`. Każda faza wymaga osobnej akceptacji. Dane analityczne są modelowane wcześnie, mimo że wykresy powstają później.

## Phase 1 — Audit, architecture and migration planning
- read-only codebase audit;
- opis rzeczywistych przepływów Shopping List;
- audyt Dexie, Firestore, Auth, Rules, sync, offline, PWA i testów;
- ryzyka migracji;
- zatwierdzenie logicznego i fizycznego planu danych;
- brak zmian w kodzie do czasu akceptacji.

## Phase 2 — Unified application, catalogue and basic inventory
- zachowanie istniejącej listy zakupów;
- wspólny katalog produktów i linkowanie listy;
- podstawowa struktura inventory i lokalizacji;
- Kuchnia, lodówka, szafki, zamrażarka, Spiżarnia, Box garażowy, Łazienka;
- nawigacja Zakupy / Zapasy / Analityka + Przegląd;
- biblioteka ikon z licencją;
- upload zdjęcia i lokalne przetwarzanie do ikony, jeśli zakres i biblioteka są zatwierdzone;
- cache i metadane assetów.

## Phase 3 — Inventory workflows
- StockMovement journal i projekcja salda;
- ręczne przyjęcie;
- zużycie, korekty, straty i transfery;
- exact / estimated / minimum;
- pełne i otwarte opakowania;
- minimum/target stock;
- propozycje zakupowe;
- podsumowanie zakupów i częściowe intake;
- PreserveBatch i partie przetworów;
- idempotencja i offline outbox.

## Phase 4 — Barcode and product data
- skanowanie EAN aparatem;
- lokalne wyszukiwanie katalogu;
- zewnętrzne źródło, np. Open Food Facts jako fallback;
- potwierdzenie wariantu i gramatury;
- ręczny fallback.

## Phase 5 — Purchases, prices and receipts
- Purchase / PurchaseLine;
- historia cen;
- sklepy, waluty i ceny jednostkowe;
- zdjęcie paragonu;
- OCR i ekran potwierdzenia;
- aliasy i poprawki użytkownika;
- opcjonalny AI fallback przez backend proxy;
- powiązanie zakupu z częściowym lub pełnym intake.

## Phase 6 — Analytics and intelligent assistance
- osobna sekcja Analityka;
- wykresy zużycia produktów i kategorii;
- źródło i wiarygodność zużycia;
- wykresy cen i porównanie sklepów;
- miesięczne wydatki;
- raporty i eksport;
- prognozowanie zapotrzebowania i dni zapasu;
- inteligentne uzupełnianie;
- automatyzacje i integracje.

## Przekrojowe wymagania
- ceny i źródła danych muszą być zapisywane od Phase 5;
- zdarzenia zużycia, korekty i stocktake od Phase 3;
- Product/variant, jednostki i lokalizacje muszą być spójne od Phase 2;
- analityka nie może być budowana przez zgadywanie brakujących danych.
