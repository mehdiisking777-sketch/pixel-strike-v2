# Pixel Strike — v2

A compact, one-screen **pixel-art space shooter** built with HTML5 Canvas and the Web Audio API.
No dependencies, no build step, no audio files — the entire soundtrack and every sound effect is
synthesized live in the browser.

![license](https://img.shields.io/badge/license-MIT-blue.svg)
![version](https://img.shields.io/badge/version-2.0-22d3ee.svg)

---

## What's new in v2

- **7 sectors** — Deep Space, Asteroid Belt, Ion Nebula, Alien Hive, Void Core, **Cryo Drift**, **Solar Forge**
- **5 weapons** — Blaster, Spread, Laser, Homing, Plasma
- **Focus / slow-time** for precise dodging, plus **bombs** and an i-frame **dash**
- **Score gems + grazing** — skim bullets for bonus points
- **Regenerating shield** and a **pickup magnet**
- **New enemies** — kamikaze, satellite, minelayer, carrier, blinker — plus **elite** variants
- **Mini-bosses** and **multi-phase bosses** with **destructible turrets** and an **exposed core**
- **4 game modes** — Campaign, Boss Rush, Endless, and a **Daily Challenge**
- **Difficulty select**, **2-player local co-op**, **continue system** and New Game+
- **Warp transitions**, parallax starfields and planet backdrops
- **Ship skins** and **unlockable ships/skins**
- **Adaptive music** that intensifies with progress and shifts into boss themes; a distinct track per level
- **Achievements** and a **stats screen**, saved to `localStorage`
- **Settings** — music/SFX volume, screen shake, reduced flashing, colorblind-friendly bullets, CRT toggle
- **Gamepad support**, **Urdu / English** toggle, **share score** and **screenshot**
- **Full-screen mobile layout** with on-screen BOMB / FOCUS / DASH / PAUSE buttons

---

## Controls

| Key | Action |
|---|---|
| WASD / Arrow keys | Move — **W forward, S backward** |
| Space | Fire |
| Shift | Dash (briefly invincible) |
| B | Bomb |
| C (hold) | Focus / slow-time |
| ESC / P | Pause menu |
| M | Mute |
| Gamepad | Left stick move, A fire, X dash, B bomb, Start pause |
| Touch | Drag to move + auto-fire, double-tap to dash, on-screen buttons |

---

## Run locally

Just open `index.html` in any modern browser — or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Play on the web (GitHub Pages)

1. Create a new repository named `pixel-strike` on GitHub.
2. Upload **everything in this folder** (keep the `.github` folder — it carries the deploy workflow).
3. In **Settings → Pages → Build and deployment**, set the source to **GitHub Actions**.
4. Push to `main`. The included workflow deploys automatically.

Your game will be live at:

```
https://<your-username>.github.io/pixel-strike/
```

---

## Downloads

| Platform | File | Notes |
|---|---|---|
| Windows (portable) | `Pixel-Strike-Portable.exe` | Single file, no install — just double-click |
| Windows (installer) | `Pixel-Strike-Setup.exe` | Adds Start-menu and desktop shortcuts |
| Android | `Pixel-Strike-v2.apk` | Sideload; allow "Install unknown apps" |

The `.exe` files are **not** code-signed, so Windows SmartScreen may show a warning —
choose **More info → Run anyway**.

For the APK, open the file on your phone and confirm the install prompt.

---

## Android build (from source)

The APK is built without Gradle, using the Android SDK command-line tools directly.

```bash
export ANDROID_HOME=/path/to/android-sdk
BT=$ANDROID_HOME/build-tools/34.0.0
PLAT=$ANDROID_HOME/platforms/android-34/android.jar

cd android
$BT/aapt2 compile --dir res -o build/res.zip
$BT/aapt2 link -o build/base.apk -I $PLAT --manifest AndroidManifest.xml \
  -A assets --java build/gen build/res.zip --min-sdk-version 23 --target-sdk-version 34
javac -source 8 -target 8 -bootclasspath $PLAT -cp $PLAT -d build/classes \
  src/com/pixelstrike/game/MainActivity.java build/gen/com/pixelstrike/game/R.java
$BT/d8 --release --min-api 23 --lib $PLAT --output build/dex build/classes/com/pixelstrike/game/*.class
cp build/base.apk build/unsigned.apk && (cd build && zip -j unsigned.apk dex/classes.dex)
$BT/zipalign -f 4 build/unsigned.apk build/aligned.apk
$BT/apksigner sign --ks pixelstrike.keystore --out Pixel-Strike-v2.apk build/aligned.apk
```

The app is a thin `WebView` wrapper around `assets/index.html`, so **the same single file powers
the web, desktop and Android builds** — fix a bug once and all three get it.

---

## Hidden extras

There is one undocumented cheat for the owner. It is deliberately absent from the UI and this
README's feature list. Everything else in the game is earned normally.

---

## License

MIT — see [LICENSE](LICENSE).
