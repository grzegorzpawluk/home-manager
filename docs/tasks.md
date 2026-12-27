# Tasks — Home Manager

Statusy odziedziczone z istniejącego projektu są zachowane tam, gdzie dokumentacja dostarczała informacji. Nowe zadania są otwarte. Stan należy potwierdzać kodem/testami, nie samym opisem.

## Phase 1 — Audit (must be first)

- [ ] **T-001 — Read-only codebase audit**  
  Wykonać prompt `prompts/001-codebase-audit.md`. Nie zmieniać kodu. Wyniki:
  - `docs/audit/CODEBASE_AUDIT.md`
  - `docs/audit/CURRENT_ARCHITECTURE.md`
  - `docs/audit/DATA_AND_SYNC_AUDIT.md`
  - `docs/audit/MIGRATION_RISKS.md`
  **Gate:** użytkownik zatwierdza raporty i plan przed zmianą kodu/modelu.

## Phase 2 — Unified application, catalogue and basic inventory

- [ ] T-010: model katalogu produktów i wariantów; relacja legacy ShoppingListItem → Product.
- [ ] T-011: strategia zachowania ID i migracji istniejących produktów/list.
- [ ] T-012: nawigacja Zakupy, Zapasy, Analityka, Przegląd — prototyp mobile.
- [ ] T-013: podstawowe widoki Inventory i lokalizacje hierarchiczne.
- [ ] T-014: domyślne lokalizacje, w tym Łazienka.
- [ ] T-015: biblioteka ikon; licencje i `ASSET_LICENSES.md`.
- [ ] T-016: upload zdjęcia, walidacja, przetwarzanie lokalne, preview, WebP/PNG fallback.
- [ ] T-017: asset storage, cache offline, synchronizacja ikony i retry uploadu.
- [ ] T-018: testy regresji Shopping List i migracji katalogu.

## Phase 3 — Inventory workflows

- [ ] T-020: StockMovement journal, operationId i idempotencja.
- [ ] T-021: StockBalance projection/rebuild.
- [ ] T-022: ręczne przyjęcie.
- [ ] T-023: zużycie, adjustment, waste, transfer.
- [ ] T-024: dokładność exact / estimated / minimum.
- [ ] T-025: pełne opakowania i reszta otwartego.
- [ ] T-026: minimum/target stock i propozycje zakupowe.
- [ ] T-027: podsumowanie listy zakupów → Purchase opcjonalnie → częściowy StockIntake.
- [ ] T-028: PreserveBatch, produkcja i zużywanie partii.
- [ ] T-029: trwała obsługa offline/outbox — zgodnie z audytem, bez dublowania Firebase SDK.

## Phase 4 — Barcode and product lookup

- [ ] T-030: EAN scanning.
- [ ] T-031: lokalne lookup i deduplikacja wariantów.
- [ ] T-032: zewnętrzny provider i ręczny fallback.

## Phase 5 — Purchases and receipts

- [ ] T-040: Purchase/PurchaseLine, merchant, date, currency, quantity, unitPrice, lineTotal.
- [ ] T-041: historia cen i normalizacja ceny jednostkowej.
- [ ] T-042: receipt image ingestion i OCR.
- [ ] T-043: matching, confidence, manual review.
- [ ] T-044: ProductAlias learning.
- [ ] T-045: opcjonalny AI fallback przez backend proxy, privacy/cost/retention.
- [ ] T-046: receipt-to-intake workflow z idempotencją.

## Phase 6 — Analytics

- [ ] T-050: analityka zużycia produktu/kategorii, źródła i confidence.
- [ ] T-051: wykresy cen i porównania sklepów.
- [ ] T-052: miesięczne wydatki z PurchaseLine.
- [ ] T-053: prognozy i dni zapasu tylko przy wystarczających danych.
- [ ] T-054: raporty, eksport i porównanie okresów.
- [ ] T-055: inteligentne uzupełnianie, automatyzacje i integracje.

## Existing Shopping List work — inherited status

Poniższe statusy pochodzą z dostępnej dokumentacji `tasks.md`/`plan.md`; nie są ponownie weryfikowane w tym pakiecie:
- dotychczasowe lokalne MVP i PWA opisane jako wykonane;
- T-30 Firebase/Auth configuration — `[x]`;
- T-31 basic Google login/logout — `[x]`, ale nie oznacza pełnej weryfikacji klienta;
- T-33 Security Rules — `[x]`;
- T-33a emulator tests — `[x]`;
- T-31a allowlist/membership client verification — `[ ]`;
- T-32 app household flow — `[ ]` (ręczne dokumenty w konsoli nie oznaczają implementacji flow);
- T-34 FirestoreRepository and common subscriptions — `[ ]`;
- T-34a safe repository switching/cache/offline — `[ ]`;
- T-34b conflicts/duplicates — `[ ]`;
- T-35 Dexie → Firestore migration — `[ ]`;
- T-35a batch limits — `[ ]`;
- T-36 two-device tests — `[ ]`;
- T-37 production deployment validation — `[ ]`.

Nie przenosić tych statusów na nowe zadania. Zachować oryginalną listę szczegółowych tasków jako referencję podczas integracji z repozytorium.
