# Veggierun

Web app / PWA e progetto Android per il tracciamento GPS della corsa con avatar ortaggi sbloccabili.

## File inclusi

- `index.html` — Applicazione completa (GPS tracking con filtro anti-rimbalzo, mappa Leaflet, avatar ortaggi SVG, check-in vocali, metronomo cadenza e modalità Tasca OLED).
- `manifest.json` — Manifest PWA con icona PNG 512x512 e SVG.
- `sw.js` — Service Worker per caching locale.
- `icons/icon-512.png` e `icons/icon.svg` — Icone dell'app.
- `.github/workflows/build-apk.yml` — Workflow GitHub Actions per generare automaticamente il file `.apk` Android scaricabile.

## Generare l'APK direttamente su GitHub

1. Carica tutti i file (inclusa la cartella `.github/workflows/build-apk.yml`) nel tuo repository GitHub `veggierun`.
2. Vai nella scheda **Actions** del repository su GitHub.
3. Seleziona **Build Veggierun Android APK** a sinistra e clicca su **Run workflow**.
4. Al termine della build (circa 2-3 minuti), apri il run completato e scarica **`Veggierun-debug-apk`** dalla sezione **Artifacts**.
