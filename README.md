# Tłumacz PL → EN z wymową

Prosta strona: wpisujesz tekst po polsku, dostajesz tłumaczenie na angielski, wymowę zapisaną „po polsku", transkrypcję IPA i możliwość odsłuchania (głos przeglądarki).

Strona: https://jacolosek.github.io/tlumacz/

## Co potrafi

- Tłumaczy tekst z polskiego na angielski (Ctrl+Enter = tłumacz).
- Pokazuje wymowę całego zdania zapisaną po polsku. **WIELKIE litery = sylaba akcentowana** (np. `STEJszen`).
- Pod spodem jest rozwijany pasek „Wymowa słowo po słowie" z IPA i przyciskiem 🔊 przy każdym słowie.
- Przyciski: **⏹ Stop**, **🔊 Posłuchaj**, **🐢 Wolno** (wolniejsze tempo), **📋 Kopiuj**.

## Jak uruchomić na GitHub Pages

1. Wejdź na https://github.com/new i utwórz nowe repozytorium (np. `tlumacz`), ustaw **Public**.
2. Kliknij **uploading an existing file**, wrzuć `index.html` i `README.md`, a potem **Commit changes**.
3. Wejdź w **Settings → Pages**.
4. W sekcji **Build and deployment** wybierz **Source: Deploy from a branch**, branch **main**, folder **/ (root)**, i kliknij **Save**.
5. Po minucie–dwóch strona będzie pod adresem:
   `https://TWOJA-NAZWA.github.io/tlumacz/`

## Jak podmienić plik na nowszy

1. Wejdź w repozytorium, kliknij **Add file → Upload files**.
2. Przeciągnij nowy `index.html` (nazwa dokładnie `index.html`, nadpisze stary) i kliknij **Commit changes**.
3. Poczekaj 1–2 minuty i odśwież stronę przez **Ctrl+F5**.

## Uwagi

- **Tłumaczenie:** główny silnik to Google Translate (nieoficjalny endpoint). Gdyby nie odpowiedział, strona próbuje kolejno Lingva i MyMemory (ten ostatni jest najsłabszy jakościowo).
- **Wymowa:** dane IPA pochodzą z dictionaryapi.dev (rzadkich słów może brakować). Zapis „po polsku" tworzy strona sama z IPA, więc jest przybliżony – angielskie dźwięki (np. „th") nie mają dokładnych polskich odpowiedników. Przy wątpliwościach kliknij 🔊.
- **Błąd „NetworkError":** zwykle winna jest blokada reklam (np. uBlock Origin). Wyłącz ją dla tej strony (ikona uBlock → niebieski przycisk zasilania → F5).
