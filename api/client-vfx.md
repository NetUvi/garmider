# Client API, Trails & VFX

Everything in `dev.garmider.api.client.*` is client-only (`@OnlyIn(Dist.CLIENT)`). Register trail styles during `FMLClientSetupEvent` inside `event.enqueueWork(...)`.

## Custom Weapon Trails (`TrailStyle`)

`TrailStyle` lets you override trail colors, opacity, width, or textures per weapon item.

How each renderer uses the style:
- **First-person slash** (main-hand item): uses all fields (`accentColor`, `coreColor`, `alphaScale`, `widthScale`, `slashTexture`).
- **First-person thrust streak:** uses `coreColor`, `alphaScale`, `widthScale`, and `stabTexture` (`accentColor` is not used).
- **Third-person remote trails** (other players and armed mobs): uses `isEnabled`, `accentColor`, and `alphaScale` (`coreColor`, `widthScale`, and custom textures are ignored).
- **Brawler fists** use a separate smoke ribbon and do not read `TrailStyle`.

Static trail style:
```java
import dev.garmider.api.client.GarmiderClientApi;
import dev.garmider.api.client.TrailStyle;
import net.neoforged.fml.event.lifecycle.FMLClientSetupEvent;

public static void onClientSetup(FMLClientSetupEvent event) {
    event.enqueueWork(() -> GarmiderClientApi.registerTrailStyle(
            ExampleItems.LONGSWORD.get(),
            TrailStyle.builder()
                    .accentColor(0xD93838)
                    .coreColor(0xFFE0E0)
                    .alphaScale(1.15f)
                    .widthScale(1.10f)
                    .build()
    ));
}
```

Per-stack trail style (pre-build styles outside the lambda):
```java
TrailStyle baseTrail = TrailStyle.builder().accentColor(0x88CCFF).build();
TrailStyle chargedTrail = TrailStyle.builder()
        .accentColor(0xFF6A00)
        .coreColor(0xFFF2B2)
        .alphaScale(1.3f)
        .widthScale(1.25f)
        .build();

GarmiderClientApi.registerTrailStyle(ExampleItems.SPEAR.get(), stack ->
        ExampleSpearItem.isCharged(stack) ? chargedTrail : baseTrail
);
```

Pass `TrailStyle.hidden()` to suppress trails for an item completely.

Custom first-person trail textures can be set with `.slashTexture(ResourceLocation)` and `.stabTexture(ResourceLocation)`. Default UV mapping runs `u = 0` (tail) to `u = 1` (leading edge), `v = 0` (outer edge) to `v = 1` (inner spine).

## Spawning Built-in Combat VFX

These methods spawn local client-only particles, droplets, decals, and impact flashes (safe no-ops when no client level is loaded):

```java
GarmiderClientApi.spawnStrikeVfx(
        hitPos,
        strikeDir,
        DamageType.SLASH,
        BloodMaterial.FLESH_RED,
        1.1,   // power (0.3 - 1.5)
        false, // crit flash
        false  // sever burst
);

GarmiderClientApi.spawnClashVfx(hitPos, bladeTangent, true, true, 1.2);
GarmiderClientApi.spawnShieldBlockVfx(hitPos, strikeDir, false, 1.0);
```

## Reading Local State for Custom HUDs

```java
if (GarmiderClientApi.isCombatActive()) {
    BladeState state = GarmiderClientApi.getBladeState();
    GripType grip = GarmiderClientApi.getGrip();
    double tipSpeed = GarmiderClientApi.getTipSpeed();

    double guard = GarmiderClientApi.getGuardEnergy();
    double maxGuard = GarmiderClientApi.getMaxGuardEnergy();
    boolean broken = GarmiderClientApi.isGuardBroken();

    IBodyState body = GarmiderClientApi.getLocalBodyState();
    float chestFrac = body.getIntegrityFraction(BodyPart.CHEST);
}
```
