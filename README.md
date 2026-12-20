# RepLog — Dziennik treningowy (GitHub Pages)

## Publikacja
1. Rozpakuj ZIP.
2. Wejdź do swojego repozytorium `dziennik-treningowy` na GitHubie.
3. Kliknij **Add file → Upload files**.
4. Wgraj zawartość tego folderu (index.html, sw.js, manifest.webmanifest, icon.svg, config.js).
5. Kliknij **Commit changes**.
6. Otwórz **Settings → Pages**.
7. W sekcji **Build and deployment** wybierz **Deploy from a branch**, branch `main`, folder `/ (root)`, kliknij **Save**.
8. Po publikacji strona będzie pod adresem `https://TWÓJ-LOGIN.github.io/dziennik-treningowy/`.

## Instalacja na Androidzie
Otwórz adres w Chrome → menu ⋮ → **Dodaj do ekranu głównego** lub **Zainstaluj aplikację**.

## Co działa
- Tworzenie planów i dowolnych ćwiczeń.
- Rejestrowanie serii, ciężaru i powtórzeń.
- Podpowiedź ostatnich wyników dla danego ćwiczenia.
- Historia, tonaż i rekordy ciężaru.
- Timer przerw.
- Kopia zapasowa JSON i przywracanie.
- PWA/offline po pierwszym załadowaniu.

## Przechowywanie danych — ważne
Obecna wersja zapisuje dane lokalnie w przeglądarce (`localStorage`). Nie ma jeszcze logowania ani synchronizacji między urządzeniami. GitHub Pages jest hostingiem plików strony, a nie bazą danych. Rób regularnie kopie przez Ustawienia → Eksportuj kopię JSON.

## Synchronizacja w chmurze
Można ją dodać w kolejnym kroku przez Supabase (Auth + Postgres + Row Level Security). Nie należy umieszczać klucza `service_role` w kodzie strony. W `config.js` przewidziano jedynie miejsce na publiczny anon/publishable key; sama integracja wymaga skonfigurowania logowania, tabel i polityk RLS.
