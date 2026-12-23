# Addon Setup & Compatibility

Garmider's public API lives under `dev.garmider.api.*`. Anything outside that package is internal and may change without notice.

## Gradle Setup

### Minecraft 1.21.1 (NeoForge `21.1.150+`)

```groovy
repositories {
    maven {
        url = "https://api.modrinth.com/maven"
        content { includeGroup "maven.modrinth" }
    }
    // Needed when launching runClient / runServer with Garmider loaded:
    maven { url = "https://maven.fzzyhmstrs.me/" }
    maven { url = "https://thedarkcolour.github.io/KotlinForForge/" }
}

dependencies {
    implementation "maven.modrinth:garmider:<version>"

    // Runtime dependencies for dev runs (Fzzy Config >= 0.7.0)
    runtimeOnly "me.fzzyhmstrs:fzzy_config:0.7.7+1.21+neoforge"
    runtimeOnly "thedarkcolour:kotlinforforge-neoforge:5.4.0"
}
```

### Minecraft 1.20.1 (Forge `47.2.0+`)

Add the same Maven repositories above, then declare the dependency for your Gradle plugin:

```groovy
dependencies {
    // ForgeGradle 6:
    implementation fg.deobf("maven.modrinth:garmider:<version>")
    runtimeOnly fg.deobf("me.fzzyhmstrs:fzzy_config:0.7.7+1.20.1+forge")

    // Or ModDevGradle LegacyForge:
    // modImplementation "maven.modrinth:garmider:<version>"
    // modRuntimeOnly "me.fzzyhmstrs:fzzy_config:0.7.7+1.20.1+forge"

    runtimeOnly "thedarkcolour:kotlinforforge:4.11.0"
}
```

### Local Jar Builds

If you are developing against a locally built jar before publishing, drop it into `libs/` with `flatDir { dirs "libs" }` and reference the matching artifact:
- **1.21.1 (NeoForge):** `"dev.garmider:garmider-neoforge-1.21.1:0.1.0"` (`garmider-neoforge-1.21.1-0.1.0.jar`)
- **1.20.1 (Forge):** `fg.deobf("dev.garmider:garmider-forge-1.20.1:0.1.0")` on ForgeGradle, or `modImplementation "dev.garmider:garmider-forge-1.20.1:0.1.0"` on LegacyForge (`garmider-forge-1.20.1-0.1.0.jar`)

## Mod Metadata

`META-INF/neoforge.mods.toml` (1.21.1):
```toml
[[dependencies.examplemod]]
modId = "garmider"
type = "required" # or "optional"
versionRange = "[0.1.0,2.0.0)"
ordering = "AFTER"
side = "BOTH"
```

On Forge 1.20.1 (`META-INF/mods.toml`), use `mandatory = true` (or `false`) instead of `type`.

## Soft Dependency Isolation

If Garmider is optional for your mod, keep every `dev.garmider.api.*` import in a dedicated compat class and only touch it after checking `ModList.get().isLoaded("garmider")`:

```java
// In your mod entrypoint:
private void onCommonSetup(FMLCommonSetupEvent event) {
    if (ModList.get().isLoaded("garmider")) {
        event.enqueueWork(GarmiderCompat::init);
    }
}
```

```java
package com.example.examplemod;

import dev.garmider.api.WeaponPresets;
import dev.garmider.api.event.GarmiderBladeHitEvent;
import dev.garmider.api.registry.GarmiderRegistry;
import dev.garmider.api.registry.WeaponProfileSpec;
import net.neoforged.neoforge.common.NeoForge;

final class GarmiderCompat {
    static void init() {
        GarmiderRegistry.registerWeapon(
                ExampleItems.LONGSWORD.get(),
                WeaponProfileSpec.builder()
                        .preset(WeaponPresets.CLAYMORE)
                        .length(1.55)
                        .build()
        );
        NeoForge.EVENT_BUS.addListener(GarmiderCompat::onBladeHit);
    }

    private static void onBladeHit(GarmiderBladeHitEvent.Pre event) {
        if (event.getWeapon().is(ExampleItems.LONGSWORD.get()) && event.getPower() > 1.1) {
            event.setDamage(event.getDamage() * 1.15f);
        }
    }
}
```

## 1.21.1 vs 1.20.1 Differences

Everything under `dev.garmider.api.*` has identical class names, method signatures, and behavior across 1.21.1 and 1.20.1. The only changes follow Minecraft and the mod loader:

- **Event bus:** `NeoForge.EVENT_BUS` vs `MinecraftForge.EVENT_BUS`
- **Event cancellation marker:** `ICancellableEvent` vs `@Cancelable` (`event.setCanceled(true)` / `event.isCanceled()` works identically on both)
- **Loader packages:** `net.neoforged.fml.event.lifecycle.*` and `net.neoforged.api.distmarker.*` vs `net.minecraftforge.*`
- **`ResourceLocation`:** `ResourceLocation.fromNamespaceAndPath(ns, path)` vs `new ResourceLocation(ns, path)`
- **Java toolchain:** Java 21 vs Java 17

All other API pages use 1.21.1 imports.

## Client Package & API Stability

`dev.garmider.api.client.*` is annotated `@OnlyIn(Dist.CLIENT)` and must only be loaded on the client.

Compatibility guarantees across `0.1.x` through `1.0.x`:
- `IWeaponProfile`, `IEntityProfile`, and `IBodyState` are `@ApiStatus.NonExtendable`; new methods are added as `default`.
- `WeaponProfileSpec`, `EntityProfileSpec`, and `TrailStyle` are constructed through builders.
- Event classes are `final` with internal constructors.
- Public enums are append-only.
- `GarmiderApi.API_VERSION` (currently `1`) increments only when new capabilities are added.
