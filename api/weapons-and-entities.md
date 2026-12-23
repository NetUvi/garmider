# Registering Weapons & Entities

Register weapon and entity profiles through `GarmiderRegistry` during `FMLCommonSetupEvent` inside `event.enqueueWork(...)`.

Java registrations persist across `/reload`, and static registrations sync automatically from server to clients. Datapacks (`garmider/weapons/*.json`, `garmider/entities/*.json`, `#garmider:weapon_blacklist`, `#garmider:non_dismemberable`, and built-in entity profiles) take precedence over Java registrations so modpack authors can always override addon defaults.

## Static Weapon Profiles

```java
import dev.garmider.api.GripMode;
import dev.garmider.api.WeaponPresets;
import dev.garmider.api.registry.GarmiderRegistry;
import dev.garmider.api.registry.WeaponProfileSpec;

GarmiderRegistry.registerWeapon(
        ExampleItems.HALBERD.get(),
        WeaponProfileSpec.builder()
                .preset(WeaponPresets.HALBERD)
                .length(1.95)
                .mass(2.4)
                .grip(GripMode.H2)
                .defaultTwoHanded(true)
                .slashMultiplier(1.15)
                .armorPenetration(0.35)
                .severMultiplier(1.25)
                .shaftEndFraction(0.58)
                .build()
);
```

You can also register by `ResourceLocation` (useful for cross-mod compat without loading another mod's `Item` class), or opt an item out completely with `WeaponProfileSpec.disabled()`:

```java
import net.minecraft.resources.ResourceLocation;

GarmiderRegistry.registerWeapon(
        ResourceLocation.fromNamespaceAndPath("minecraft", "iron_axe"),
        WeaponProfileSpec.builder().preset(WeaponPresets.AXE).build()
);

GarmiderRegistry.registerWeapon(ExampleItems.WRENCH.get(), WeaponProfileSpec.disabled());
```

`WeaponProfileSpec.Builder` clamps numeric values to the same ranges as [`garmider/weapons/*.json`](../datapacks/weapons.md#weapon-profiles-garmiderweaponsjson).

## Dynamic Per-Stack Weapons

For weapons whose reach, mass, or grip changes per stack (extendable polearms, trick weapons, modular tools), register a `WeaponProfileResolver`:

```java
WeaponProfileSpec shortForm = WeaponProfileSpec.builder()
        .preset(WeaponPresets.SWORD)
        .length(0.95)
        .mass(1.1)
        .grip(GripMode.H1)
        .build();

WeaponProfileSpec longForm = WeaponProfileSpec.builder()
        .preset(WeaponPresets.GLAIVE)
        .length(1.85)
        .mass(2.2)
        .grip(GripMode.H2)
        .defaultTwoHanded(true)
        .shaftEndFraction(0.52)
        .build();

GarmiderRegistry.registerDynamicWeapon(ExampleItems.EXTENDABLE_SPEAR.get(), stack ->
        ExampleSpearItem.isExtended(stack) ? longForm : shortForm
);
```

Two important rules for dynamic resolvers:
1. **Register on both client and server.** Dynamic resolvers are not synced over the network (and registering one suppresses syncing any static Java fallback for that item). Derive the profile purely from synced `ItemStack` state (DataComponents on 1.21.1 / synced NBT on 1.20.1) so client physics and server hit detection agree.
2. **Pre-build your specs.** `resolve(ItemStack)` runs on every render frame and server tick while held, so reuse cached `WeaponProfileSpec` instances instead of calling `.builder()...build()` inside the lambda. Returning `null` falls back to static registration or automatic detection.

## Entity Profiles

```java
import dev.garmider.api.BloodMaterial;
import dev.garmider.api.BodyPart;
import dev.garmider.api.BodyZone;
import dev.garmider.api.EntityProfileKind;
import dev.garmider.api.registry.EntityProfileSpec;
import dev.garmider.api.registry.GarmiderRegistry;

GarmiderRegistry.registerEntity(
        ExampleEntities.GUARD.get(),
        EntityProfileSpec.builder()
                .kind(EntityProfileKind.HUMANOID)
                .scale(1.15)
                .mass(2.4)
                .limbHp(70.0)
                .bleeds(false)
                .bloodMaterial(BloodMaterial.CONSTRUCT_METAL)
                .aiDuelist(false)
                .dismemberable(BodyPart.ARM_L, BodyPart.ARM_R)
                .zoneMultiplier(BodyZone.HEAD, 1.5)
                .zoneMultiplier(BodyZone.CHEST, 0.85)
                .bone("head", "head_plate")
                .bone("arm_r", "right_arm_upper")
                .bone("arm_l", "left_arm_upper")
                .build()
);
```

Unlike JSON profiles, `EntityProfileSpec.builder()` defaults to `HUMANOID`, `scale = 1.0`, `mass = 1.0`, `limbHp = 40.0`, `bleeds = true`, and all five severable limbs (`HEAD`, `ARM_L`, `ARM_R`, `LEG_L`, `LEG_R`). The first call to `.dismemberable(...)` replaces that default set. For bosses that should keep their own AI and model intact, call `.noDismemberment()` and `.aiDuelist(false)`.

## Querying Resolved Profiles

```java
ItemStack stack = player.getMainHandItem();
IWeaponProfile wp = GarmiderApi.getWeaponProfile(stack); // null if not a combat weapon
if (wp != null) {
    double length = wp.length();
    double mass = wp.mass();
}

LivingEntity livingTarget = ...;
IEntityProfile ep = GarmiderApi.getEntityProfile(livingTarget);
double headMult = ep.zoneMultiplier(BodyZone.HEAD);
```
