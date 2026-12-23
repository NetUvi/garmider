# Combat Events & Body API

All Garmider combat events fire on the server on `NeoForge.EVENT_BUS` (`MinecraftForge.EVENT_BUS` on 1.20.1).

| Event | Cancellable | When it fires |
| --- | --- | --- |
| `GarmiderBladeHitEvent.Pre` | Yes | Before a blade strike applies damage, knockback, and injuries |
| `GarmiderBladeHitEvent.Post` | No | After damage, knockback, injuries, and dismemberment finish |
| `GarmiderParryEvent` | No | After a block, perfect parry, shield block/break, or mid-air blade clash |
| `GarmiderGuardBreakEvent` | No | When an entity's guard energy drops to `0` |
| `GarmiderDisarmEvent` | Yes | Before an entity drops its weapon (`GUARD_OVERLOAD` or `LIMB_SEVERED`) |
| `GarmiderInjuryEvent` | Yes | Before body-part integrity loss and bleeding are applied |
| `GarmiderDismemberEvent.Pre` | Yes | Before a body part is severed |
| `GarmiderDismemberEvent.Post` | No | After a body part is severed |

## Blade Hits (`GarmiderBladeHitEvent`)

`GarmiderBladeHitEvent.Pre` provides the strike context: attacker, target, held `ItemStack`, `IWeaponProfile`, hit `BodyZone` / `BodyPart`, `DamageType`, `BladeZone` and `bladeS`, contact position, contact speed (`getTipSpeed()`), `power`, and flags (`isTapThrust()`, `isRearBlade()`, `isUpgradeHit()`). Listeners can modify `damage`, `knockback`, and `severMultiplier`, or cancel the strike.

When a single swing clips an arm and sweeps into the head inside the rehit lockout window, Garmider fires a follow-up damage delta with `event.isUpgradeHit() == true`. Guard once-per-swing triggers (lifesteal, procs, cooldowns) with `if (event.isUpgradeHit()) return;`.

`Post.getAppliedDamage()` is the damage passed into `target.hurt(...)` before vanilla armor, absorption, and enchantment reductions.

```java
@SubscribeEvent
public static void onBladeHitPre(GarmiderBladeHitEvent.Pre event) {
    if (!event.getWeapon().is(ExampleItems.SPEAR.get())) {
        return;
    }
    if (event.getDamageType() == DamageType.PIERCE && event.getBodyZone() == BodyZone.HEAD) {
        event.setDamage(event.getDamage() * 1.35f);
    }
}

@SubscribeEvent
public static void onBladeHitPost(GarmiderBladeHitEvent.Post event) {
    if (event.isUpgradeHit() || !event.getWeapon().is(ExampleItems.LONGSWORD.get())) {
        return;
    }
    if (event.getDamageType() == DamageType.SLASH && event.getAppliedDamage() > 0.0f) {
        event.getAttacker().heal(event.getAppliedDamage() * 0.20f);
    }
}
```

## Parry, Guard Break, and Disarm

`GarmiderParryEvent.Outcome` values: `BLOCK`, `PERFECT_PARRY`, `SHIELD_BLOCK`, `SHIELD_BREAK`, and `BLADE_CLASH`. `getGuardDelta()` is positive on a perfect parry refund and negative on block drain.

```java
@SubscribeEvent
public static void onParry(GarmiderParryEvent event) {
    if (event.getOutcome() != GarmiderParryEvent.Outcome.PERFECT_PARRY) {
        return;
    }
    LivingEntity defender = event.getDefender();
    LivingEntity attacker = event.getAttacker();
    if (attacker != null && defender.getMainHandItem().is(ExampleItems.LONGSWORD.get())) {
        attacker.hurt(defender.damageSources().magic(), 4.0f);
    }
}

@SubscribeEvent
public static void onDisarm(GarmiderDisarmEvent event) {
    if (event.getCause() == GarmiderDisarmEvent.Cause.GUARD_OVERLOAD
            && event.getWeapon().is(ExampleItems.HALBERD.get())) {
        event.setCanceled(true);
    }
}
```

`GarmiderGuardBreakEvent` fires both from incoming hits (`getAttacker() != null`) and when guard drains to zero while holding block (`isFromBlockHold() == true`). `GarmiderDisarmEvent` only fires for living targets, so lethal blows will not strip weapons before death.

## Injuries and Dismemberment

```java
@SubscribeEvent
public static void onInjury(GarmiderInjuryEvent event) {
    if (event.getVictim().hasEffect(ExampleEffects.STURDY)) {
        event.setIntegrityLoss(event.getIntegrityLoss() * 0.5f);
        event.setBleedAllowed(false);
    }
}

@SubscribeEvent
public static void onDismemberPre(GarmiderDismemberEvent.Pre event) {
    if (event.getVictim().hasEffect(ExampleEffects.NO_SEVER)) {
        event.setCanceled(true);
    }
}
```

## Reading Body State (`GarmiderApi`)

```java
// Works on both client and server (lite state is synced for remote entities)
boolean missingArm = GarmiderApi.isLimbSevered(entity, BodyPart.ARM_R);
boolean limping = GarmiderApi.isLimping(entity);
boolean bleeding = GarmiderApi.isBleeding(entity);

// Full state: server (players + injured/guarded mobs), client (local player only)
GarmiderApi.getBodyState(entity).ifPresent(body -> {
    float headIntegrity = body.getIntegrity(BodyPart.HEAD);
    PartCondition legCond = body.getCondition(BodyPart.LEG_R);
    double guard = body.getGuardEnergy();
});
```

For mobs, `getBodyState(mob)` returns `Optional.empty()` until that mob has taken Garmider injury or guard damage. Mob body states live in memory only and are not written to chunk NBT.

On the server, you can also query live combat state via `GarmiderApi.isInCombat(player)`, `GarmiderApi.getBladeState(entity)`, and `GarmiderApi.getGrip(entity)`. On the client, use `GarmiderClientApi.isCombatActive()` instead of `GarmiderApi.isInCombat(player)`.

## Modifying Body State on the Server

Mutation helpers on `GarmiderApi` are server-side only (no-ops on the client) and automatically refresh movement modifiers and client sync packets. For mobs that have no tracked body state yet, healing and `clearBleeds` return `false`.

- `damageBodyPart(target, part, amount, damageType)`: subtracts raw `amount` from part integrity (without config injury multipliers or automatic bleeding) after firing `GarmiderInjuryEvent`.
- `healBodyPart(target, part, amount)` / `healAllParts(target, amount)`: restores integrity on non-severed parts.
- `restoreFullBody(target)`: restores full integrity, clears bleeds, and reattaches severed limbs.
- `addBleedWound(target, part, ratePerSec, durationSec)` / `clearBleeds(target)`: manages active bleed wounds.
- `severBodyPart(target, part, spawnDebris)`: severs a limb or head (ignores `CHEST`/`ABDOMEN` and bypasses `#garmider:non_dismemberable`), firing `GarmiderDismemberEvent.Pre` / `.Post`. Disarms the primary weapon hand and adds a permanent bleed wound on players.
- `consumeGuard(target, amount)` / `refundGuard(target, amount)`: drains or restores guard energy. `consumeGuard` returns `false` if guard is broken and fires `GarmiderGuardBreakEvent` when transitioning from intact to broken.

Example inside a custom bandage item's `use(...)`. Check `IBodyState` before healing so the item is not consumed when the player is already healthy:

```java
if (!level.isClientSide()) {
    boolean needsHeal = GarmiderApi.getBodyState(player).map(body -> {
        if (body.isBleeding()) {
            return true;
        }
        for (BodyPart part : BodyPart.values()) {
            if (!body.isSevered(part) && body.getIntegrity(part) < body.getMaxIntegrity(part)) {
                return true;
            }
        }
        return false;
    }).orElse(false);

    if (needsHeal) {
        GarmiderApi.clearBleeds(player);
        GarmiderApi.healAllParts(player, 25.0f);
        if (!player.getAbilities().instabuild) {
            stack.shrink(1);
        }
        return InteractionResultHolder.sidedSuccess(stack, false);
    }
}
```
