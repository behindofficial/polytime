# PolyTime

[![Modrinth downloads](https://img.shields.io/modrinth/dt/m3kNp1iP?style=flat&logo=modrinth&label=Modrinth&color=1bd96a)](https://modrinth.com/mod/polytime)
[![CurseForge downloads](https://img.shields.io/curseforge/dt/1148000?style=flat&logo=curseforge&label=CurseForge&color=f16436)](https://www.curseforge.com/minecraft/mc-mods/polytime)

PolyTime changes the time of day you see, without touching the server's actual time.

![Time slider](.github/images/slider.gif)

- Pick any time of day with a slider (0.1-increment steps for precise control)
- Move the time forward and back with `]` and `[` (rebindable)
- Use your real local time (sunrise and sunset match where you live)
- Show the real moon phase too

![Time keybinds](.github/images/keys.gif)

## Supported versions

- Minecraft 1.8.9 on Ornithe.
- Minecraft 1.20.4, 1.21.1, 1.21.11, and 26.1-26.3 on Fabric.

## Minecraft 1.20.4 (Fabric) port

This repository is the **1.20.4 Fabric port** of PolyTime 1.3.6 (tag `v1.3.6+1.20.4`),
with the Time slider changed from 0.5 to **0.1 steps** for precise control.

- **Runtime:** Minecraft 1.20.4, Fabric Loader ≥ 0.16.10, **Java 17**, Fabric API,
  Fabric Language Kotlin, [OneConfig](../oneconfig) 1.11.3 and
  [PolyCompose](../polycompose) 3.1.7 (both built for 1.20.4)
- **Building:** JDK 21+ for Gradle (the mod targets Java 17). Publish the sibling
  ports first, then build:

  ```sh
  cd ../polycompose && ./gradlew ":1.20.4-fabric:publishToMavenLocal" :core:publishToMavenLocal :compose-ui:publishToMavenLocal
  cd ../oneconfig && ./gradlew :modules:config:publishToMavenLocal :modules:config-impl:publishToMavenLocal :modules:hud:publishToMavenLocal :modules:events:publishToMavenLocal :modules:notifications:publishToMavenLocal :modules:ui:publishToMavenLocal :modules:ui-compat:publishToMavenLocal :modules:internal:publishToMavenLocal :modules:utils:publishToMavenLocal :modules:mod-toggles:publishToMavenLocal :minecraft:1.20.4-fabric:publishToMavenLocal
  cd ../polytime && ./gradlew ":1.20.4:build"
  ```

- Full port notes: [PORTING.md](PORTING.md)

PolyTime needs [OneConfig](https://modrinth.com/mod/oneconfig) and Fabric Language Kotlin.

## Support

- Report bugs and ask questions on the [Polyfrost Discord](https://polyfrost.org/discord).
- Check [Polyfrost Status](https://status.polyfrost.org/) if a Polyfrost service is down.
