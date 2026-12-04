# Colonies app extract

Rebuilds the reverse-engineering workspace for **Colonies 1.3.13** (Beyond Humanity: Colonies companion app)
from **your own copy** of the app (iOS/macOS 1.3.13, or Android 1.3.15, see below). This repo contains no app code or assets, only the script and a checksum manifest.

The app is Cordova. All game logic and assets live in `www/`, which is not FairPlay-encrypted, so a plain copy is enough.
The native binary is never touched.

## Getting the app

- **Apple Silicon Mac:** install "Beyond Humanity: Colonies" from the App Store (`id1549940628`).
- **Anywhere else:** download the `.ipa` with your own Apple ID that owns the app (e.g. with `ipatool`).

## Usage

```bash
mise install && mise trust     # Node 22 (webcrack's isolated-vm does not build on newer Node)
./extract.sh                   # default source: /Applications/Colonies.app, output: ./out
./extract.sh path/to/Colonies.ipa out
```

The source can be the installed app, the inner `Wrapper/Colonies.app`, an `.ipa`, or a `.zip` of the app.
`SKIP_DEOB=1` skips the webcrack step.

Output:

- `out/app-snapshot/`: `www/`, `Info.plist`, `config.xml`
- `out/deob/`: webcrack output, 109 webpack modules (`3488.js`, `7616.js`, …)
- `out/annotated/`: the same modules with readable names (see below)
- `out/map.md`: a map of all modules (see below)
- `out/readable/`: a reading view made with wakaru (see below)

## Android (1.3.15)

The script also takes the Android app. Supported build, the last one on Google Play:

| | |
|---|---|
| package | `com.threeheadedmonster.beyondhumanity.colonies.companion` |
| versionName / versionCode | `1.3.15` / `10315` |
| minSdk / targetSdk | 22 (Android 5.1) / 33 |
| signer | Play App Signing, certificate SHA-256 `11fce5599aa000d3a861b9f9b62d91350076bab77897ca031a85270fee38746a` |
| source stamp | Google Play, certificate SHA-256 `3257d599a49d2c961a471ca9843f59d341a405884583fc087df4237b733bbd6d` |
| reference APK | SHA-256 `187f2f9ddcc3d3c0e6edef90bd8d7f62be72d30b1fc6c2f40b808fa21c758612` (160 500 853 B) |

Get the APK from a device that has the app installed (`adb shell pm path com.threeheadedmonster.beyondhumanity.colonies.companion`,
then `adb pull` the `base.apk`). The APK file itself may differ from the reference one (Play splits, re-signing), which does not
matter: the script identifies the build by `assets/www/js/index.min.js` and checks `www/` against `SHA256SUMS-android`.
Check the signer with `apksigner verify --print-certs` if you got the file from somewhere else.

```bash
./extract.sh path/to/base.apk     # output: ./out-android
```

Output is the same as for iOS (`app-snapshot/www/` only: the APK's `config.xml` is compiled binary XML), verified
against `SHA256SUMS-android` (2075 `www/` files, 111 webcrack files).

**Game logic is the same as iOS 1.3.13.** Compared module by module after normalising identifiers: same config
(`MIN_FW` 1.0.23, `_debug`, `_scenariosEnabled`), same texts, same bundled firmware `bhcapp-1.0.23.zip` (byte for byte).
Differences are newer libraries (Swiper, jQuery, lodash, `crc`, readable-stream), a different Babel/webpack and Cordova
plugins (no `device-motion` and `ios-xhr`, plus `es6-promise-plugin`; `diagnostic` 7.1.4).

**Module numbers differ in every module.** `android-1.3.15.json` maps every iOS 1.3.13 module ID to its Android 1.3.15 ID
(module IDs only, no code). The script uses it to translate the module aliases from `names.json`; the hand-written local
names are not applied, because local identifiers differ per build. Main modules:

| iOS 1.3.13 | Android 1.3.15 | module |
|---|---|---|
| `3488` | `4923` | BLE layer, firmware update |
| `7616` | `5114` | helpers (`buildFrame`, CRC, `isAppCompatible`) |
| `9073` | `9206` | config |
| `7133` | `7160` | texts (Android `7133` is a different module: the round summary, iOS `5307`) |
| `5891` | `3627` | new game |
| `1089` | `3246` | board actions |
| `2432` | `2381` | BLE dispatcher, board events |
| `2933` | `8531` | response categories |
| `881` | `4792` | fleets |
| `2160` | `8025` | planets |
| `6606` / `5183` | `7623` / `402` | scenarios / scenario list |
| `3300` | `3109` | synergies |
| `8736` | `7614` | UI, menu |
| `3845` | `1463` | Swiper core (app modules import it through a new wrapper, `3889`); iOS `7513` (dom7) has no Android counterpart |

Docs and patches refer to iOS module numbers; translate them with `android-1.3.15.json`. Patches against iOS `deob/`
do not apply to Android as they are, because local names (`_0x…`) differ per build: of app-rebuild's patches only
`scenarios.patch` (`9073` → `9206`) applies after renaming the file, `fleet-gate` (`881` → `4792`) and `task-queue`
(`7616` → `5114`) have to be redone on the Android module (same code, other names). `galaxy.mjs` reads iOS module
numbers and is iOS-only for now.

Building the Android app yourself: there is no Android build in this project, only notes and an untested sketch in
[app-rebuild](https://github.com/BHC-Preservation/app-rebuild) (`android/`). The web layer from `out-android/app-snapshot/www`
(or the iOS one, the logic is the same) plus the plugins listed above in a `cordova-android` project is the starting point.
Keep the result for yourself; do not publish the built APK.

## Verification

`SHA256SUMS` lists every file of a known-good 1.3.13 extract (2087 files) and its webcrack output (111 files,
webcrack version pinned by `package-lock.json`). The script checks both. If everything matches, the module
numbers and line references in the docs apply to your copy.

## Readable names: `annotate.mjs`

webcrack decodes strings and control flow, but local names stay `_0x2ee3f5`. `annotate.mjs` renames obfuscated
identifiers and changes nothing else: same layout, same line numbers, so `diff -r out/deob out/annotated` shows
only renames. About 3100 names, all found automatically except what is in `names.json`:

| source | example | count |
|---|---|---|
| webpack export getters | `require.d(exports, { buildFrame: … })` → `buildFrame` | ~400 |
| module imports (aliases in `names.json` → `modules`, libraries detected by `map.mjs`) | `helpers_7616`, `jquery` | ~420 |
| method tables, named function expressions | `{ u_startScan: _0xd0f8e9 }` → `u_startScan` | ~150 |
| Babel runtime helpers, recognised by their code | `_asyncToGenerator`, `_classCallCheck`, `_typeof` | ~190 |
| async wrappers and regenerator state machines | `showLoading_impl`, `_callee`, `_context` | ~330 |
| DOM and values | `querySelector(".loading")` → `loadingEl`, `localStorage.getItem("arcAddress")` → `arcAddress` | ~540 |
| local conventions | `catch (err)`, `.findIndex(function (item)`, `new Promise(function (resolve, reject)`, `for (var i` | ~1100 |
| hand-written | `names.json` → `names`, e.g. `{"3488": {"_0x2ee3f5": "bleState"}}` | |

A new name is only used where it doesn't occur in the binding's scope yet, and every file is checked afterwards:
each identifier must resolve to the same declaration (or the same global) as before, otherwise the script stops.
`out/annotated/names.report.json` lists every rename with its source. `names.json` contains names only, no code.

## Module map: `map.mjs`

```bash
node map.mjs out/annotated out/map.md names.json
```

`out/map.md` lists every module: size, which modules it uses and is used by, its exports, the HTML templates it
loads, localStorage keys, BLE frames built from constants, console messages, and bundled libraries it recognises
(jQuery, lodash, buffer, Swiper, …). For modules without any of that it shows their most frequent strings, which
is usually enough to tell what they are. It is generated from your copy and contains short strings from the code,
so it stays local like the rest of `out/`.

## Galaxy viewer: `galaxy.mjs`

```bash
node galaxy.mjs
python3 -m http.server 8765 --bind 127.0.0.1 --directory out   # then open http://localhost:8765/galaxy.html
```

`out/galaxy.html` is styled by the app itself: it loads the app's `game_screen` and `game_setup` templates,
stylesheet, fonts and English texts from your copy. The first screen is a map of the 30 star systems the app
ships (module 5394, 3×3 quadrants of 100×100) with the planet-picker planets (module 2160) drawn at their
systems; scroll, double-click or the +/− buttons zoom, dragging moves the map, and the flag button shows the
unused metagame fields of module 2160 (first colonist, lunar bases, orbital shipyards). Clicking a planet opens the app's own "choose an exoplanet" zoomed card (markup as `zoomedPlanetHtml`,
module 6261, solo/coop variant), with ‹ › (or arrow keys) to move through the planets and the bottom-left button
(or Esc) back to the map. Planet images are the app's layers chosen by `getLayersByType` (module 4330). The page
embeds data from your copy and loads its files, so it stays local and needs a local web server.
`galaxy.template.html` holds only the page code.

## Reading view: wakaru

`extract.sh` also runs [wakaru](https://github.com/pionxzh/wakaru) (pinned, prebuilt binary for macOS arm64,
Linux and Windows) on every annotated module and writes `out/readable/`. It undoes much of what Babel did:
about half of the regenerator state machines become `async`/`await` (the wrapper and `_impl` pair turns into one
`async function connectToArcLoop()`), classes come back (`GameType`, `BuildingQueue`, …), `var` becomes
`let`/`const`, `(0, f)()` becomes `f()`. Names from `annotate.mjs` are kept.

This view is **for reading only**. Line numbers differ from `deob/` and `annotated/`, the modules are rewritten
as ES modules, and wakaru itself warns that a few of them still call `require` (see `out/readable/wakaru.log`).
Find the place in `readable/`, then patch `deob/`.

## Rebuilding a bundle: `rebundle.mjs`

```bash
node rebundle.mjs out/annotated out/index.js    # or out/deob
```

Puts the module files back into a runnable bundle: webcrack's `deobfuscated.js` provides the webpack runtime
and start-up code, and each module's body is replaced with its `NNNN.js` (ESM imports turned back into
`require`). Fixes made in the module files therefore end up in the app.
**Confirmed (November 2026):** both `deob/` and `annotated/` rebundled this way run in the rebuilt app in the
iOS Simulator the same way as the original `index.min.js`, up to the main menu.

Publish fixes as patches (`diff -U1` against `deob/` or `annotated/`), never the patched code.

The output is copyrighted by the publisher. Keep it for personal use and do not publish it.
