# Synchronizacja, offline i konflikty

## 1. Aktualny punkt wyjścia

Dostępna dokumentacja istniejącej aplikacji opisuje:
- Dexie jako lokalne repozytorium;
- kontrakt `ListRepository`;
- planowany FirestoreRepository;
- Google Auth i model jednego gospodarstwa;
- częściowe aktualizacje;
- LWW dla tego samego pola;
- wykrywanie równoległych duplikatów i ręczne scalanie.

Stan implementacji trzeba zweryfikować w Task 001. Dokumentacja wskazuje też, że `useRepositoryQuery` korzysta z Dexie `useLiveQuery`, co nie jest automatycznym mechanizmem subskrypcji Firestore.

## 2. Dwie klasy operacji

### Edycja prostych rekordów
Dla zmian typu nazwa, checked, qty i kategorii można zachować uzgodnioną strategię częściowych aktualizacji i LWW dla tego samego pola. Różne pola nie powinny nadpisywać się wzajemnie.

### Operacje addytywne magazynu
Nie stosować naiwnego LWW do stock movement. Dwa urządzenia mogą offline dodać intake/consumption. Każda operacja musi mieć stabilny identyfikator i być zastosowana najwyżej raz.

## 3. Idempotentny dziennik

Każda operacja domenowa otrzymuje UUID/operationId przed lokalnym zapisem. Retry używa tego samego ID. Serwer/projekcja odrzuca już zastosowany operationId. Operacja jest trwale zapisana lokalnie przed próbą synchronizacji.

Proponowany przepływ (do walidacji po audycie):
1. użytkownik zatwierdza operację;
2. aplikacja zapisuje operation i pending status lokalnie;
3. UI aktualizuje lokalną projekcję;
4. synchronizator wysyła operation;
5. backend/bezpieczny mechanizm serwerowy weryfikuje idempotency key i zapisuje movement;
6. projekcja stanu aktualizuje się;
7. klient otrzymuje ack i oznacza operację synced.

Firestore client transactions nie działają offline. Nie wolno udawać, że sam offline write do Firestore zapewnia bezpieczne agregowanie ilości. Konkretny backend/Cloud Function/worker i model kosztów są do decyzji po audycie.

## 4. Przełączanie repozytoriów i tożsamość

- Niezalogowany: Dexie.
- Zalogowany: Firestore dopiero po email_verified, allowlist i członkostwie.
- Bez dual-write.
- Nie traktować cache jako potwierdzenia uprawnień.
- Przy zmianie użytkownika/gospodarstwa zatrzymać subskrypcje i odizolować dane.
- Nie porzucać niepotwierdzonych zapisów po cichu.
- Nie deklarować braku pending operations, jeśli aplikacja nie ma wiarygodnego mechanizmu ich wykrycia.

## 5. Ikony offline

- Asset po przetworzeniu zapisuje się lokalnie przed uploadem.
- Lokalna kopia jest używana do renderowania offline.
- Upload wznawia się z tej samej wersji assetu.
- Metadane Product wskazują wersję/contentHash, aby uniknąć wyświetlenia starego pliku.
- Konflikt dwóch zmian ikony może używać LWW metadanych lub jawnego potwierdzenia, ale nie powinien niszczyć pliku poprzedniej wersji przed potwierdzeniem nowej.
- Asset upload nie może być warunkiem zapisu samego produktu; stan pending/error musi być widoczny.

## 6. Konflikty i usuwanie

- Soft delete i tombstones muszą być propagowane.
- Nie usuwać fizycznie dokumentu, jeśli urządzenie offline może później przywrócić starszy stan.
- Dla stock movement korekty są nowymi ruchami, nie edycją historycznego wpisu.
- Duplikaty produktów mogą powstać przy równoległym dodawaniu; proponować ręczne scalenie.

## 7. Otwarte decyzje

Task 001 musi określić: czy Firebase SDK już kolejkuje operacje; czy istnieje osobna outbox; jak obsługiwane są błędy; jak działają multi-tab; jakie są limity batch; czy jest backend; jak bezpiecznie odseparować cache po wylogowaniu. Dopiero wtedy wybrać konkretny mechanizm.
