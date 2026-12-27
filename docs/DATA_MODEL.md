# Logiczny model danych

**Uwaga:** to model logiczny. Nie jest zatwierdzonym schematem Firestore ani Dexie. Konkretne kolekcje, indeksy, wersje migracji i reguły powstaną po Task 001.

## 1. Proponowane encje

### Product
- id
- householdId
- name, normalizedName
- brand
- variant / package description
- categoryId
- baseUnit
- packageSize
- trackingMode: `exact | estimated | minimum`
- minimumStock, targetStock
- iconSource: `builtin | uploaded | fallback`
- iconKey (dla biblioteki)
- iconAssetPath / assetId (dla zdjęcia)
- iconUpdatedAt
- archivedAt, createdAt, updatedAt

### ProductIdentifier
- id, productId
- type (`ean` lub inny)
- value
- normalizedValue
- variant metadata

### ProductAlias
- id, householdId, productId
- rawText, normalizedText
- merchantId? 
- source, confidence
- createdAt, lastUsedAt

### Category
- id, householdId
- name, order, archivedAt
- createdAt, updatedAt

### Location
- id, householdId
- name, parentId, sortOrder
- archivedAt, createdAt, updatedAt

### ShoppingList
- id, householdId
- periodKey / cycle metadata (szczegóły po audycie)
- createdAt, closedAt

### ShoppingListItem
- id, shoppingListId
- productId? (nullable dla legacy)
- nameSnapshot / existing legacy fields
- plannedQuantity, unit
- checked, checkedAt
- recurring / completion metadata
- createdAt, updatedAt, deletedAt

### Purchase
- id, householdId
- source: `receipt | shoppingListSummary | manual`
- merchantId/name
- purchasedAt
- currency
- status
- sourceReference
- createdBy, createdAt

### PurchaseLine
- id, purchaseId
- productId? (nullable dla nierozpoznanej pozycji)
- rawDescription
- quantity, unit, packageSize
- unitPrice, lineTotal, currency
- matchStatus, aliasId
- categorySnapshot? (tylko jeśli potrzebny raport historyczny)

### Receipt
- id, purchaseId?
- merchant, receiptDate, currency
- imageStoragePath (jeśli obraz jest przechowywany)
- ocrStatus, reviewStatus
- retentionPolicy / deletedAt

### StockIntake
- id, householdId
- source: `manual | receipt | shoppingListSummary`
- purchaseId?, receiptId?
- sourceOperationId
- idempotencyKey
- status, confirmedAt, confirmedBy
- createdAt

### StockMovement
- id, householdId, productId, locationId
- batchId?
- type: `intake | consumption | adjustment | waste | transfer_in | transfer_out | production`
- signedQuantity, unit/baseUnit
- sourceType, sourceId
- operationId / idempotencyKey
- measurementMethod: `explicit | stocktake_difference | estimated`
- createdAt, createdBy

### StockBalance (projection/cache)
- productId, locationId
- quantity, unit
- accuracy
- lastMovementAt
- projectionVersion / checkpoint

### PreserveBatch
- id, householdId, productId, locationId
- producedAt
- quantityProduced, containerCount, containerSize
- optional bestBefore
- ingredients, recipe, notes, photoAssetPath
- remaining quantity derived from batch movements or a rigorously maintained projection

### ProductAsset
- id, householdId, productId
- storagePath
- mimeType, width, height, byteSize
- contentHash
- processingVersion
- createdAt, updatedAt
- uploadStatus / localCacheKey

## 2. Indeksy i integralność

Do ustalenia po audycie:
- householdId + archivedAt/deletedAt;
- productId + locationId;
- productId + purchasedAt;
- merchantId + purchasedAt;
- periodKey dla list;
- operationId/idempotencyKey;
- alias normalizedText + merchant scope;
- EAN unique within household/product variant policy.

Nie zakładać, że Firestore oferuje unikalność złożoną; egzekwować przez deterministyczne ID/transaction lub backend tam, gdzie jest to konieczne.

## 3. Zasady projekcji

StockMovement jest dziennikiem. StockBalance jest odtwarzalną projekcją. Projekcja musi mieć wersję/checkpoint i móc zostać odbudowana. Nie dopuszczać do podwójnego zastosowania movement o tym samym operationId.

Dla batch-tracked preserves nie prowadzić osobnego, niezależnego saldo produktu, które nie zgadza się z sumą partii.

## 4. Asset storage

Nie przechowywać dużych obrazów Base64 w Firestore. Preferowany kierunek:
- lokalny plik/Blob w IndexedDB dla offline;
- współdzielony zoptymalizowany plik w Firebase Storage lub równoważnym storage po weryfikacji kosztów i Security Rules;
- w dokumencie Product przechowywać tylko stabilny identyfikator/ścieżkę i metadane;
- cache lokalny z kontrolą wersji/contentHash;
- pending upload zapisany trwale, jeśli użytkownik doda ikonę offline.

Sposób uploadu i zabezpieczenia należy zatwierdzić po audycie oraz ocenie Firebase Storage Rules. Nie zakładać, że Firestore Rules chronią Firebase Storage.
