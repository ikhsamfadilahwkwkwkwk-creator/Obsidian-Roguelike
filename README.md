# Obsidian Tower

Offline-first dark-fantasy roguelike tower-defense. Pure pixel art (zero anti-aliasing, zero blur), landscape-first with a full portrait fallback.

- **Play:** push to GitHub, enable Pages (Settings > Pages > GitHub Actions). `pages.yml` deploys it.
- **APK:** `build-app.yml` builds `app-debug.apk` (Capacitor, JDK 17) as an Actions artifact. The manifest sets `sensor` orientation so landscape and portrait both work.
- **Local:** `python3 -m http.server 8080` then open `http://localhost:8080` (ES modules need http, not file://).

## Controls
Drag = move the cursor circle (touch adds a -36px thumb offset). It strikes on its own when cooldown ends and an enemy is inside. **Double-tap** (<=320ms, <=28px), **right-click** or **Space** fires the Burst (unlock *Double-Tap Burst* in the tree).

## Systems
- **SLOTS (7):** radial 7-socket tower diagram + element resonance (1/3/5/7). Equip by tap, by drag-and-drop (card to socket, socket to socket), AUTO EQUIP, LOCK, UNEQUIP, SALVAGE UNLOCKED.
- **SKILLS:** CITADEL CORE root, 6 orthogonal branches (Tower, Coins, Overall Damage, Soldiers, Cursor Circle, Synergy & Ward). Pan, pinch/wheel zoom (0.75x/1x/1.5x), CENTER.
- **3 levels:** Chapel Crypt (candle_snuffer, Ashen Deacon), Rime Belfry (frost bell, Bell Keeper), Obsidian Bastion (mason_golem, Vault Sovereign). A level opens only after the previous boss falls. Progress is saved in `localStorage`.

## Assets
Everything is loaded from `assets/manifest.json`: 138 base models + 240 element cards = **378 unique, 756 PNG** (`assets/1x`, `assets/3x`), plus `atlas.png/json` and `preview_sheet.png`. `python3 scripts/verify_assets.py` checks the counts. UI frames are 9-sliced from `assets/3x`; sprites that carry baked-in text (CTA, tabs, bars) get their centre cleaned at load. World sprites use `assets/3x` at 1:1 or 2x, or `assets/1x` at integer scale, so pixels are always exact.
The 4x5 pixel font is `assets/font/pix45.ttf`. `python3 scripts/generate_skill_tree.py` exports the tree reference PNG to `docs/`.

## Icons
`icons/` holds the web/PWA set (192, 512, maskable, apple-touch, favicon). `resources/android/res/` holds the launcher icons (mdpi-xxxhdpi, round, adaptive foreground + background colour); `build-app.yml` copies them over the Capacitor defaults.
