# PolyTime 1.20.4 Fabric port

This copy of PolyTime (upstream 1.3.6) adds Minecraft **1.20.4 on Fabric** as a new
Stonecutter node at `versions/1.20.4`, next to the existing 1.21.1 / 1.21.11 / 26.x
nodes. Build order: `../polycompose`, `../oneconfig`, then this (see `../README.md`).

The port was written source-only: **nothing was built** (no Gradle run).

## New feature: 0.1-step Time slider

The Time slider (`PolyTimeConfig.kt`) stepped in **0.5**-hour increments. It now
steps in **0.1** increments (`@Slider(min = 0f, max = 24f, step = 0.1f)`), so the
time of day can be set precisely in 6-minute steps — the same feel as the Badlion
Client time slider. Existing saved values (multiples of 0.5) are still exact
values on the 0.1 grid. The keybind speed slider already stepped by 0.1 and is
unchanged. This change applies to all version nodes in this copy.

## What changed for 1.20.4

### Build / version wiring

- `settings.gradle.kts`: registered `"1.20.4"` in the Stonecutter versions list.
- `stonecutter.properties.toml`: new `["1.20.4"]` section — Loader **0.16.10**
  (last Java-17 line), `deps.oneconfig = "1.11.3"` (sibling `../oneconfig` build
  via Maven Local). No Fabric API pin needed: PolyTime doesn't reference Fabric
  API classes, and OneConfig declares it at runtime.
- Java target: the build already maps 1.20.4 (`>=1.18`, `<1.20.5`) to **Java 17**,
  so toolchain/Kotlin target follow automatically. Error Prone checks are skipped
  on the 17 toolchain (needs a JDK 21+ javac).

### Source

- `Mixin_GameRenderer`: added a `<1.21.1` variant wrapping
  `GameRenderer.render(float, long, boolean)` — the pre-`DeltaTracker` signature
  used on 1.20.4 (the handler forwards all three args through the existing
  varargs `PolyTimeClient.overriding` helper). The `DeltaTracker` import is now
  gated `>= 1.21.1`.
- Everything else already had `<1.21.x` branches that apply to 1.20.4 unchanged:
  `Mixin_ClientLevelData` (`ClientLevel.ClientLevelData.getDayTime`),
  `Mixin_ClientLevel` (`animateTick`), `Mixin_FixMoonPhases`
  (`LevelRenderer.renderSky` → `getMoonPhase`), and the
  `>=26.1`/`=1.8.9`-only mixins compile to their empty stubs.

### Verification done without building

- A Stonecutter-condition simulator processed the edited
  `Mixin_GameRenderer.java` for 1.20.4 / 1.21.1 / 26.4 / 1.8.9: output is
  identical to upstream except on 1.20.4, where it is the new float handler with
  no `DeltaTracker` reference.
- Swept the source tree: the only `0.5` step was the Time slider (now `0.1f`);
  no other 1.21+/26.x-only APIs are used ungated.

## First-build checklist

1. Publish `../polycompose`, then `../oneconfig` (:minecraft:1.20.4-fabric:publishToMavenLocal).
2. `./gradlew ":1.20.4:build"` (JDK 21+ for Gradle; node targets Java 17 via the
   Adoptium toolchain). Stonecutter node name may be `1.20.4-fabric` depending on
   the loom-back-compat version in use — check `./gradlew projects`.
3. Confirm Loader `0.16.10` resolves; if Loom refuses 1.20.4, pin an older Loom
   via `loomx.loom_version` in `stonecutter.properties.toml`.
4. Launch and check: OneConfig screen → PolyTime → Time slider moves in 0.1
   steps; `[` / `]` keybinds still shift time smoothly.
