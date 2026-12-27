# Bezpieczeństwo i prywatność

## 1. Uwierzytelnienie i dostęp

Zachować istniejące założenia:
- Google Authentication;
- weryfikacja `email_verified`;
- allowlista w `config/access.allowedEmails`;
- członkostwo gospodarstwa;
- Firestore Security Rules jako egzekwowana granica dostępu;
- brak frontendowych kopii allowlisty i brak `VITE_FIREBASE_ALLOWED_EMAIL_1/2`.

Rzeczywiste Rules, ścieżki i testy należy zweryfikować w Task 001. Nie rozluźniać reguł przy dodawaniu inventory, purchase, assets ani analytics.

## 2. Zasoby graficzne

- walidować MIME, rozszerzenie, rozmiar i rzeczywiste dekodowanie;
- nie ufać nazwie pliku ani Content-Type dostarczonemu przez klienta;
- ograniczyć maksymalny rozmiar wejściowy i liczbę uploadów;
- usuwać metadane EXIF po normalizacji obrazu, w szczególności GPS;
- nie przechowywać oryginału domyślnie;
- assety współdzielone muszą być chronione przez Firebase Storage Rules lub równoważną kontrolę;
- Firestore Security Rules nie chronią automatycznie Firebase Storage;
- używać losowych/stabilnych identyfikatorów assetów, nie nazw zawierających dane osobowe;
- sprawdzać członkostwo gospodarstwa po stronie serwera.

## 3. AI i OCR

- żadnych kluczy API w frontendzie;
- backend proxy z limitami i kontrolą dostępu;
- jasna informacja, jakie dane opuszczają urządzenie;
- brak zewnętrznego przesyłania zdjęć produktu bez zgody;
- minimalizacja retencji obrazów paragonów i wyników OCR;
- AI tylko sugeruje, użytkownik zatwierdza.

## 4. Offline i cache

- cache nie jest autoryzacją;
- odseparować dane po zmianie użytkownika/gospodarstwa;
- nie ujawniać danych poprzedniego gospodarstwa;
- nie usuwać pending writes bez komunikatu i świadomego wyboru;
- testować wylogowanie i zmianę konta na urządzeniu współdzielonym.

## 5. Backup i eksport

Eksport może zawierać dane zakupów i magazynu. Użytkownik powinien wiedzieć, czy zawiera assety czy tylko ich referencje. Nie umieszczać tokenów ani sekretów w eksporcie.
