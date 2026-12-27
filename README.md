# Home Manager

Zintegrowana aplikacja PWA do zarządzania zakupami i zapasami gospodarstwa domowego.

## Cel

Home Manager rozwija istniejącą aplikację Shopping List — nie jest projektem greenfield. Zachowuje dotychczasowe działające funkcje listy zakupów i stopniowo dodaje katalog produktów, magazyn domowy, przyjęcia zapasów, paragony, ceny oraz analitykę.

## Dokumentacja

- `docs/SDD.md` — nadrzędny opis produktu i wymagania systemowe.
- `docs/REQUIREMENTS.md` — wymagania funkcjonalne i kryteria akceptacji.
- `docs/DOMAIN_MODEL.md` — domeny i reguły biznesowe.
- `docs/DATA_MODEL.md` — logiczny model danych; fizyczny schemat po audycie.
- `docs/SYNC_ARCHITECTURE.md` — synchronizacja, offline i konflikty.
- `docs/RECEIPT_SCANNING.md` — paragony, OCR, dopasowanie i AI.
- `docs/UI_UX.md` — nawigacja, widoki i zachowania interfejsu.
- `docs/SECURITY.md` — autoryzacja, prywatność i zasady bezpieczeństwa.
- `docs/TEST_PLAN.md` — plan testów.
- `docs/ROADMAP.md` — fazy rozwoju.
- `docs/tasks.md` — kolejność zadań i status.
- `docs/audit/` — raporty z audytu istniejącego kodu (do wykonania).
- `prompts/001-codebase-audit.md` — prompt do pierwszego, tylko-odczytowego audytu.

## Zasada nadrzędna

Dokumentacja opisuje stan docelowy. Nie oznacza to, że funkcje są już zaimplementowane. Kod, testy i konfiguracja repozytorium są źródłem prawdy o stanie faktycznym. Task 001 — audyt — musi poprzedzić zmiany w kodzie lub fizycznym modelu danych.

## Istniejący kontekst techniczny

Na podstawie dostępnej dokumentacji projektu:
- React, Vite, TypeScript, Tailwind;
- PWA przez `vite-plugin-pwa`;
- Dexie / IndexedDB dla lokalnych danych;
- Firebase Authentication (Google) i Cloud Firestore dla trybu współdzielonego;
- Vitest i React Testing Library;
- Cloudflare Pages;
- `ListRepository`, `DexieRepository` i planowany `FirestoreRepository`.

Weryfikacja rzeczywistego stanu i statusu FirestoreRepository jest częścią Task 001. Nie zakładaj, że planowany kod istnieje.
