<p align="center">
  <img src="docs/banner.png" width="100%" alt="BloodWave — Maze Dungeon Survivors, built with Blood2D">
</p>

<p align="center">
  Portrait, one-thumb <b>maze dungeon survivors</b> built with <a href="https://github.com/sapatevaibhav/blood2D"><b>Blood2D</b></a> · Blood <code>0.0.28</code> · Android Vulkan &amp; AAudio · <code>1.7 MB</code> AAB
</p>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=dev.blood2d.bloodwave">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://playbadges.pavi2410.com/badge/full?id=dev.blood2d.bloodwave&theme=dark">
      <img alt="Get it on Google Play" src="https://playbadges.pavi2410.com/badge/full?id=dev.blood2d.bloodwave">
    </picture>
  </a>
</p>

<p align="center">
  <img src="docs/showcase.png" width="100%" alt="BloodWave screenshots: Title screen, Floor 1 fog-of-war maze, and active corridor combat">
</p>

<p align="center"><sub>Captured on a OnePlus CPH2793 (Adreno 825, 1272×2772 @ 120 Hz, Vulkan)</sub></p>

## Highlights

- **10 handcrafted maze floors** — floors 1–4 (`17×17`), floor 5 (`21×21`, Giant Archer Boss), and floors 6–10 (`23×23`, Giant Mage Boss) with a scrollable floor picker.
- **Explore, fight, escape** — fog-of-war dungeons, live minimap, floor-gated melee/archer/wizard enemies, boss-dropped **Golden Key**, and locked **Exit Door**.
- **Auto-aim combat & upgrades** — crimson bolt volleys, up to 6 orbiting Blood Blades, difficulty-scaled XP gems, and a 3-card level-up picker.
- **One-hand portrait controls** — floating virtual thumbstick anywhere on screen + cooldown-filled **Dash** button.
- **Native Blood2D stack** — `.aseprite` sprites, SDF text, looping `AAudio` soundtrack + SFX, and persistent `SaveStore` progress.

## Layout

```text
types.blood       State, constants, @repr(C) structs, ABI slots
maps.blood        Floors 1–5 layouts & grid helpers
maps_hi.blood     Floors 6–10 layouts
sim.blood         Game loop, AI, physics, progression, saves
render.blood      UI, HUD, minimap, camera-culled rendering
game.blood        @export ABI entrypoints & unit tests
assets/           Pixel-art .aseprite sprites, SDF font, audio
vendor/blood2d/   Vendored Blood2D SDK (ABI v12)
runtime/android/  Self-contained Android host (Kotlin, C++17 JNI, Gradle wrapper)
tools/            Standalone build, asset packer, and CLI scripts
```

## Build & Run

Standalone — no external Blood2D checkout required.

**Requires:** [Blood `0.0.28`](https://github.com/anomalyco/blood/releases), JDK 17+, Android SDK (`platform 36`), NDK `28.2.13676358`, and an `arm64-v8a` Android device (API 28+). Gradle `8.14.5` is included via `runtime/android/gradlew`.

```sh
./tools/blood2d doctor          # Check toolchain & connected device
./tools/blood2d check           # Typecheck & run Blood unit tests
./tools/blood2d run             # Build, install, and launch (Vulkan)
./tools/blood2d build           # Debug APK -> build/outputs/apk/
```

## Release AAB

```sh
export BLOOD2D_KEYSTORE=/path/to/release.jks
export BLOOD2D_KEYSTORE_PASSWORD=...
export BLOOD2D_KEY_ALIAS=...
export BLOOD2D_KEY_PASSWORD=...
./tools/blood2d build --release --aab
```

Output lands in `build/outputs/aab/bloodwave-vulkan-release.aab` (omit the env vars for an unsigned dry-run).

## License

Built on [Blood2D](https://github.com/sapatevaibhav/blood2D) (MIT).
