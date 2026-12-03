# AutoDialer (Android)

Prosta aplikacja na system Android wykonująca połączenia na wybrany numer z ustawionym czasem połączenia, przerwą oraz opcjonalnym limitem prób.

## Jak wygenerować plik APK bez instalowania Android Studio (GitHub Actions)

1. Rozpakuj pobrane archiwum ZIP.
2. Załóż nowe repozytorium na GitHubie (może być prywatne).
3. Wgraj wszystkie pliki z rozpakowanego folderu (wraz z ukrytym folderem `.github/workflows/build-apk.yml`) do gałęzi `main`.
4. Wejdź w zakładkę **Actions** w repozytorium — proces **Build Android APK** uruchomi się automatycznie.
5. Po ok. 2 minutach kliknij zakończony build i w sekcji **Artifacts** pobierz gotowy plik `AutoDialer-APK` (zawiera `app-debug.apk`).

## Jak skompilować lokalnie (Android Studio)

1. Otwórz rozpakowany folder w **Android Studio**.
2. Poczekaj na synchronizację Gradle.
3. Wybierz z menu: **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. Plik wynikowy znajdziesz w `app/build/outputs/apk/debug/app-debug.apk`.
