<p align="center">
  <img src="static/logo.png" width="96" alt="Signalume logo" />
</p>

<h1 align="center">Signalume</h1>

<p align="center">
  <b>A directional signal finder for Android.</b><br/>
  Turn slowly in a circle — the dial learns where the signal peaks and points you to it.
</p>

<p align="center">
  <img src="docs/screenshots/lume-find.png" width="23%" alt="Find" />
  <img src="docs/screenshots/lume-spots.png" width="23%" alt="Survey log" />
  <img src="docs/screenshots/lume-signal.png" width="23%" alt="Signal monitor" />
  <img src="docs/screenshots/lume-settings.png" width="23%" alt="Configuration" />
</p>

---

## What it does

Signalume answers one question: **which way is the signal strongest, and where should I stand?**
Useful for placing a router, picking a seat in a café, or finding the one corner of a room
where mobile data actually works.

| Screen | What it shows |
| --- | --- |
| **Find** | A dial modelled on the app icon: a ring of signal bars that fills as the signal gets stronger, a compass card that turns with you, and a needle pointing at the strongest direction measured so far. Turn until the needle sits under the top mark and it reads **Locked on**. |
| **Log** | Every spot you mark, ranked strongest-first, with bearing, source (Wi-Fi / Cell) and time. The best fix gets a ★. |
| **Signal** | Live strength, a two-minute trace, low / avg / high, Wi-Fi and cellular dBm, ping and link rate. |
| **Config** | 10 themes, compass smoothing, haptics, keep-awake and dial overlays. |

## Honest readouts

On Android **every number is measured**, and anything that can't be measured shows `--`:

- **Heading:** phone magnetometer.
- **Wi-Fi RSSI and link rate:** `WifiManager` over JNI ([`src-tauri/src/lib.rs`](src-tauri/src/lib.rs)).
- **Cellular dBm:** `TelephonyManager`, used when there's no Wi-Fi. Needs the Location permission (an Android rule).
- **Ping:** a real TCP handshake round-trip, sampled every few seconds.

With no signal source at all, the app says so and waits. It never invents a reading. Only the
desktop/browser preview uses a simulated field, and it's labelled **DEMO** everywhere.

## Themes

**Lume** (the default) and **Lume Night** take their colours from the app icon: a warm stone
background, deep slate text, and the icon's teal-to-blue gradient on anything live. They use
soft corners, generous spacing and sentence-case labels.

The eight **classic** field-instrument palettes keep the original sharp look: square panels,
corner marks, condensed uppercase labels and monospaced readouts. Some have their own
character: Phosphor gets CRT glow and scanlines, and Blueprint gets a drafting grid.

<p align="center">
  <img src="docs/screenshots/lumenight-find.png" width="23%" alt="Lume Night theme" />
  <img src="docs/screenshots/phosphor-find.png" width="23%" alt="Phosphor theme" />
  <img src="docs/screenshots/blueprint-find.png" width="23%" alt="Blueprint theme" />
  <img src="docs/screenshots/paper-find.png" width="23%" alt="Paper theme" />
</p>

- **Lume:** `Lume` · `Lume Night`
- **Classic:** `Beacon` · `Tide` · `Phosphor` · `Blueprint` · `Ranger` · `Night Ops` · `Paper` · `Graphite`

Settings saved by older versions switch to Lume once on first launch. After that, the theme
you pick is kept.

## Tech stack

- [SvelteKit](https://svelte.dev/) (Svelte 5), built as a static SPA with `@sveltejs/adapter-static`
- [Tauri v2](https://v2.tauri.app/) for the Android target, with native signal reading in Rust over JNI
- TypeScript + Vite, with Barlow, Barlow Condensed and JetBrains Mono bundled via Fontsource (works offline)

## Logo and icons

The master logo is [`assets/logo.jpg`](assets/logo.jpg). The in-app logo (`static/logo.png`),
the favicon and every platform icon in `src-tauri/icons/` and the Android `mipmap-*` folders are
generated from it: crop the icon plate to a square, mask it to a rounded square with transparent
corners, then run:

```bash
npx tauri icon path/to/icon-1024.png
```

The Android adaptive-icon background is set to the plate colour (`#E4E1DB`) in
`src-tauri/gen/android/app/src/main/res/values/ic_launcher_background.xml`.

> The app is a **static SPA** (`ssr = false`, `prerender = true`) because the Tauri WebView has
> no Node.js server. It serves prebuilt files from `tauri.localhost`.

## Development

```bash
npm install
npm run dev        # browser preview (demo signal)
npm run build      # static frontend → build/
```

### Android (standalone APK)

```bash
npm run build
rm -rf src-tauri/gen/android/app/src/main/assets/_app
cp -r build/. src-tauri/gen/android/app/src/main/assets/
JAVA_HOME=/usr/lib/jvm/java-17-openjdk npx tauri android build --apk --target aarch64

# align + sign so it installs outside the Play Store
BT=~/Android/Sdk/build-tools/36.1.0
$BT/zipalign -p -f 4 src-tauri/gen/android/app/build/outputs/apk/universal/release/app-universal-release-unsigned.apk apk/aligned.apk
$BT/apksigner sign --ks ~/.android/debug.keystore --ks-pass pass:android \
  --ks-key-alias androiddebugkey --out apk/signalume.apk apk/aligned.apk
```

Notes:

- `tauri.conf.json` must **not** have a `devUrl`, or the APK tries to reach a dev server.
- `build.gradle.kts` overrides `ignoreAssetsPattern`, because AAPT2 drops SvelteKit's `_app/` folder by default.

## License

MIT
