# Garmider Documentation

Garmider replaces vanilla melee swings with mouse-driven blade combat for Minecraft 1.21.1 (NeoForge) and 1.20.1 (Forge). Hits are calculated from swing speed, blade segment, edge angle, slot armor, and anatomical hit zones.

## Compatibility

Most modded melee weapons and humanoid mobs work automatically.

- **Dependencies:** Fzzy Config (`0.7.0+`) and Kotlin for Forge.
- **Incompatible mods:** Better Combat and Epic Fight conflict with Garmider and cannot be loaded alongside it.
- **Better Combat datapacks:** Garmider reads `data/<namespace>/weapon_attributes/*.json` on its own, so you do not need Better Combat installed.
- **Model & animation mods:** Vanilla models, GeckoLib 4 (`4.7.0+`), AzureLib 3 (`3.0.0+`), and Tabula/Citadel/LionfishAPI rigs are supported on the client for stances and dismemberment. Player paper-doll armor rendering supports Vanilla, GeckoLib 4, and AzureLib 3.

## Documentation

Configuration & datapacks:
- [Configuration](configuration.md): config files, presets, live commands, and setting reference
- [Datapacks: Getting Started](datapacks/getting-started.md): `pack.mcmeta`, `/garmider inspect`, `/reload`, and 1.21.1 vs 1.20.1 paths
- [Weapons](datapacks/weapons.md): item tags, 27 weapon presets, custom weapon JSONs, and tool axes
- [Entities & Bone Maps](datapacks/entities.md): entity tags, mob profiles, blood materials, boss AI, and `bone_map`

Java API (`dev.garmider.api`):
- [Addon Setup](api/setup.md): Gradle dependencies, soft-dependency isolation, 1.21.1 vs 1.20.1 differences
- [Registering Weapons & Entities](api/weapons-and-entities.md): static profiles, dynamic per-stack weapons, entity profiles
- [Combat Events & Body API](api/events-and-body.md): combat events, `IBodyState`, and server-side body mutations
- [Client API, Trails & VFX](api/client-vfx.md): `TrailStyle`, spawning combat VFX, and reading local HUD state
