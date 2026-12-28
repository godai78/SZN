# SZN – System Zarządzania Naborem 2

Prosty system do przyjmowania i obsługi zgłoszeń literackich. Umożliwia autorom przesyłanie opowiadań oraz sprawdzanie statusu zgłoszenia, a redakcji – przeglądanie tekstów i zarządzanie naborem.

## Główne funkcje

- Formularz zgłoszeniowy dla autorów.
- Przyjmowanie plików DOC, DOCX i RTF o możliwej do ustawienia wielkości.
- Automatyczne nadawanie zgłoszeniom indywidualnych linków do śledzenia statusu.
- Panel redakcyjny zabezpieczony hasłem.
- Zmiana statusów zgłoszeń (możliwa edycja):
  - otrzymane,
  - w czytaniu,
  - czeka na decyzję,
  - przyjęte,
  - odrzucone,
  - wycofane.
- Pobieranie nadesłanych plików z panelu redakcyjnego.
- Zapisywanie danych w pliku, bez konieczności instalowania bazy danych.
- Ograniczenia liczby zgłoszeń i prób logowania.
- Automatyczne wylogowanie redaktora po 30 minutach bezczynności.

## Wymagania

- Serwer obsługujący PHP 7.4 lub nowszy (zalecane 8.x).
- Rozszerzenia PHP: `mbstring` i zip (`ZipArchive`). Bez `ZipArchive` pliki DOCX są odrzucane.
- Sesje PHP oraz włączone wgrywanie plików (`file_uploads`), z limitami `upload_max_filesize` i `post_max_size` co najmniej 1 MB.
- Prawo zapisu dla PHP w katalogu aplikacji (pliki danych i blokady, pliki tymczasowe, katalogi `uploads/` i `rate-limits/`).
- Obsługa flock i atomowej zamiany plików (`rename`).
- HTTPS (wymagane): BASE_URL musi być adresem `https://`.
- Apache/LiteSpeed (katalogi chroni `.htaccess`). Na nginx trzeba ręcznie zablokować dostęp do `uploads/` i `rate-limits/`.

## Instalacja

1. Skopiuj plik `index.php` na serwer.
2. Przygotuj hash hasła redakcyjnego za pomocą narzędzia opartego na funkcji PHP `password_hash()`. Do wygenerowania hasha możesz użyć np. https://codeshack.io/php-password-hash-generator/
3. Otwórz plik i uzupełnij sekcję konfiguracji na początku:

   - `PASSWORD_HASH` – hash hasła redakcyjnego. Do konfiguracji wklej wygenerowany ciąg znaków, a nie samo hasło! 
   - `SITE_NAME` – nazwa pisma lub naboru.
   - `BASE_URL` – pełny adres HTTPS prowadzący do skryptu, np. `https://twojadomena.pl/index.php`.

4. Upewnij się, że katalog prywatny aplikacji może być tworzony i zapisywany przez PHP. Można zmienić ten katalog w konfiguracji w pliku.
5. Sprawdź, czy PHP może zapisywać pliki w katalogu aplikacji – znajduje się tam plik `data.php`.
6. Otwórz adres formularza w przeglądarce i wykonaj próbne zgłoszenie.


Oprogramowanie dostarczane jest w trybie "as is", a autor nie ponosi odpowiedzialności za utracone dane.

Dostępna jest także starsza wersja oferująca tylko panel zarządzania zgłoszeniami i linki, nie obejmująca wgrywania plików: https://github.com/godai78/SZN/tree/just-links

