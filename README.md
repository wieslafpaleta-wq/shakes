# 🍺 The Social Tavern: Quest for Charisma

RPG codziennych relacji społecznych w stylu Shakes & Fidget. Wykonuj atomowe questy, buduj tożsamość „Mistrza Relacji" i trenuj Teatr Umysłu — instaluje się jak natywna aplikacja na telefonie.

## Pliki

- `index.html` — cała aplikacja (Tailwind CSS z CDN, czysty JS, localStorage)
- `manifest.json` — metadane PWA (nazwa, ikona, kolory)
- `sw.js` — Service Worker (działanie offline + cache)
- `icon.svg` — ikona aplikacji

## Wdrożenie na GitHub Pages (5 minut)

1. **Stwórz nowe repozytorium** na GitHub, np. `social-tavern`.
2. **Wgraj wszystkie 4 pliki** (`index.html`, `manifest.json`, `sw.js`, `icon.svg`) do głównego katalogu repozytorium (root, bez podfolderów).
3. Wejdź w **Settings → Pages**.
4. W sekcji „Build and deployment” wybierz:
   - Source: **Deploy from a branch**
   - Branch: **main** (lub `master`), folder: **/(root)**
5. Kliknij **Save**. Po ok. 1 minucie GitHub poda adres w stylu:
   `https://twoja-nazwa.github.io/social-tavern/`
6. Otwórz ten adres na telefonie.

## Instalacja na smartfonie

- **Android (Chrome):** otwórz link → menu (⋮) → „Dodaj do ekranu głównego” / „Zainstaluj aplikację”.
- **iPhone (Safari):** otwórz link → przycisk Udostępnij (□↑) → „Dodaj do ekranu początkowego”.

Aplikacja zacznie działać jak natywna ikona, również offline (dzięki `sw.js`), a cały postęp (poziom, XP, statystyki, tożsamość) zapisuje się lokalnie w pamięci przeglądarki telefonu (`localStorage`) — nic nie wysyłamy na żaden serwer.

## Ważna uwaga o `localStorage`

Dane zapisują się **per przeglądarka i urządzenie**. Odinstalowanie aplikacji lub wyczyszczenie danych przeglądarki skasuje postęp. To świadomy wybór projektowy (prostota, zero backendu, zero kont) — jeśli w przyszłości chcesz synchronizacji między urządzeniami, potrzebny byłby dodatkowy backend (np. Firebase).

## Aktualizacje

Jeśli po wdrożeniu zmienisz `index.html`, podbij numer wersji w `sw.js`:

```js
const CACHE_NAME = "social-tavern-v2"; // było v1
```

Inaczej telefony z zainstalowaną apką mogą przez jakiś czas pokazywać starą wersję z cache.
