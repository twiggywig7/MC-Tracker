# Marvel Champions — Mobile App Package (v2.4 Comic Edition + Card Text Sync & Base HP)

Offline-ready **Progressive Web App (PWA)** + **Capacitor** wrapper for multiplayer *Marvel Champions: The Card Game*.

## What's New in v2.2 (Comic Book Edition)
- **Comic Book Visual Theme:** Heavy black ink outlines, crisp hard drop shadows, Ben-Day halftone dot backgrounds, slanted comic caption headers, tactile ink-press buttons, and updated comic-style app icons.
- **Two Switchable Comic Themes (`More → Comic Book Theme`):**
  - **Midnight Ink** *(default)* — deep navy halftone comic night palette.
  - **Silver Age** — warm vintage printed comic paper palette with high-contrast ink borders and badges.
- **100% Offline Bundled Comic Fonts (Inline WOFF2):** External Google Fonts `<link>` tags have been removed and replaced with subsetted, base64-inlined WOFF2 `@font-face` rules (`MC Comic Display` and `MC Comic UI`, built from `NotoSansDisplay` ExtraCondensed/Condensed Black weights) so headings, buttons, and stat starbursts render offline with zero external requests.
  - *Tip:* If you want to swap in Google Fonts' **Bangers**, replace the `data:font/woff2;base64,...` URI inside `@font-face { font-family: "MC Comic Display"; ... }` in `www/index.html` with your base64-encoded `Bangers-Regular.woff2` (it also checks `local("Bangers")` automatically).
- **Game-Matched SVG Icons & Stat Starbursts:**
  - **Card-style Stat Starbursts (`THW`, `SCH`, `ATK`, `DEF`, `REC`):** Jagged comic starburst badges with slanted bold numerals and skewed black ribbon banners matching physical *Marvel Champions* cards (blue `THW`/`SCH`, red `ATK`, green `DEF`, yellow `REC`), plus floating temp-modifier pop-outs.
  - **Official Encounter & Status Icons:** Vector SVGs matching the card iconography for **Crisis** (`!` starburst), **Hazard** (tilted card + `+`), **Amplify** (3-point boost spark + `+`), **Acceleration** (tilted pentagon token + `+`), **Threat/Acceleration Tokens**, and the **1P First Player Star**.
  - **Bottom Navigation SVGs:** Crisp inline vector icons matching the comic & game style across all 6 tabs.
- **PWA Cache Refresh:** Service Worker bumped to `mc-tracker-v4` so existing installs automatically fetch the updated app shell and icons.

## Also Included from v2.1
- **Freeform Windows Mode (`Board → ⊞ Free Windows`):** Drag, resize, collapse, **flip 180°**, snap to 20px grid, or Auto-Arrange Villain, Main Scheme, Side Scheme, and Hero cards.
- **Cast & Table Companion (`📺 Cast / Table`):** High-contrast read-only Table View (`?view=table`), live same-browser sync (`BroadcastChannel`), Presentation API cast trigger, and zero-server `#snap=` URL sharing.
- **Offline Starter Catalog + Live Sync:** Full 71-hero roster, bundled verified schemes, and optional live MarvelCDB / GitHub sync.

## Running / Building
- **As a PWA:** Serve the `www/` folder over HTTPS (GitHub Pages, Netlify, Cloudflare Pages, or local server) and add to your home screen.
- **With Capacitor:**
  ```bash
  npm install
  npx cap sync
  npx cap open android   # or ios
  ```
