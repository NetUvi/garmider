# Configuration

Garmider uses Fzzy Config and saves settings to two files:

- `config/garmider/server_config.toml`: combat physics, damage, guard, injuries, dismemberment, mob AI, and compatibility. Synced from the server to connected clients.
- `config/garmider/client_config.toml`: input feel, camera, HUD, paper doll, VFX, and audio. Local to each player.

Run `/garmider config` in-game to edit everything through the Fzzy Config UI with tooltips and slider bounds. The reference below covers presets, commands, key paths, and the settings that are not obvious from their names alone.

## Presets and World Difficulty

Garmider has three gameplay presets (`ARCADE`, `STANDARD`, `BRUTAL`) plus `CUSTOM`. Base damage and mob health stay at `1.0` across all presets. What changes is injury buildup, sever thresholds, minimum sever power, and how aggressively armed mobs fight.

| Preset | Injury scale | Limb sever threshold | Head threshold mult | `dismember.minPower` | Mob AI reaction / fumble | Mob AI behavior |
| --- | --- | --- | --- | --- | --- | --- |
| `ARCADE` | `0.65` | `10%` | `0.65x` | `0.96` | `380 ms` / `30%` | Single strikes, 1 attacker at a time, basic blocking, no feints or ripostes |
| `STANDARD` | `1.00` | `18%` | `1.00x` | `0.86` | `240 ms` / `14%` | Up to 2-hit combos, 2 attackers, parrying, guard bypass, ripostes |
| `BRUTAL` | `1.35` | `36%` | `1.25x` | `0.72` | `175 ms` / `4%` | 2-3 hit combos, 2 attackers, feints, arrow deflection, ripostes |

The head sever threshold multiplies `dismember.headIntegrityFrac` (default `0.35`), and the resulting threshold is capped at `0.55` in `BRUTAL`. Running `/garmider preset` locally also updates client `particles.goreLevel` (`LOW`, `MEDIUM`, or `FULL`).

By default, `general.syncPresetWithDifficulty` is `true`. When a world loads or Minecraft's difficulty changes (`PEACEFUL`/`EASY` -> `ARCADE`, `NORMAL` -> `STANDARD`, `HARD` -> `BRUTAL`), Garmider updates `general.preset`, the core damage/health/injury scales (leaving `bossDamageScale` untouched), `dismember.mode` (reset to `ALL`), and `dismember.minPower`. Difficulty sync never changes client `particles.goreLevel`.

When `general.preset` is `CUSTOM`, difficulty sync does nothing. Editing any server key with `/garmider tune` switches `preset` to `CUSTOM` automatically. If you edit `server_config.toml` directly on disk for a modpack, set `preset = "CUSTOM"` or `syncPresetWithDifficulty = false` under `[general]`.

## Commands

Server config commands require OP level 2, save to disk, and sync to connected clients immediately.

```text
/garmider config                      # Open Fzzy Config GUI (client)
/garmider preset <arcade|standard|brutal>
/garmider tune <key> <value>          # Live-edit a config key
/garmider reload                      # Reload TOML files from disk
/garmider debug <on|off|true|false>   # Toggle the F8 debug overlay (no OP required)
```

`/garmider reload` only reloads TOML configs and recompiles weapon regex rules. Use vanilla `/reload` after editing datapacks or tags. See [Datapacks: Getting Started](datapacks/getting-started.md#inspecting-items-and-mobs-in-game) for `/garmider inspect` and `/garmider body`.

### Live Tuning (`/garmider tune`)

`/garmider tune` accepts full dotted keys like `guard.parryWindowSec` or `bladePhysics.spring.wn0`, shorthand keys under `bladePhysics` like `spring.wn0`, and the aliases listed below.

- Supported types are numbers, booleans, and enums. Edit color pickers and string lists (`compat.fallbackRegexRules`, `hit.tapThrustPresets`) in `/garmider config` or directly in TOML.
- Use `/garmider preset <name>` to switch presets. `/garmider tune general.preset standard` only changes the enum field without applying preset values.
- On dedicated servers, only `server_config.toml` keys can be tuned via command. On a LAN world, OP players tuning a client key edit the host's `client_config.toml`.
- Collapsible groups inside the Fzzy Config UI (tap-thrust, projectile deflection, rising strikes, scroll-roll, arm proportions, stance) are visual only. In TOML and `/garmider tune`, their keys sit flat under the parent section, e.g. `hit.tapThrustEnabled` or `render.armFistWrap`. Only real subsections (`bladePhysics.*`, `damage.*`, `body.*`, `weapons.*`, `mobs.*`) add a nested path segment.

| Alias | Full key |
| --- | --- |
| `damageScale`, `playerDamageScale`, `mobHealthScale`, `bossDamageScale`, `injuryScale` | `general.<name>` |
| `wn0`, `wMax0`, `w_max0`, `zeta_armed`, `zeta_relaxed`, `zeta_guard`, `mass_exp` | `bladePhysics.spring.*` |
| `rest_pitch`, `blade_radius`, `weaponScale`, `windupPull`, `apexPush`, `carryPitch`, `armedPitch` | `bladePhysics.reach.*` |
| `idleRoll`, `carryRoll` | `bladePhysics.edge.forwardCarryRollDeg` |
| `rehitLockout`, `hit_volume_inflate` | `hit.rehitLockoutMs`, `hit.volumeInflate` |
| `v_min`, `v_ref`, `dmg_exp` | `damage.vMin`, `damage.vRef`, `damage.exponent` |
| `parryWindow` | `guard.parryWindowSec` |
| `sensBlade`, `camBleed`, `armedRimTurn` | `input.*` |
| `shake`, `swingSway`, `impactRecoil`, `fovPunch` | `camera.*` |
| `hitstop_base`, `hitstop_per_power`, `entityHitFreeze` | `juice.*` |
| `fistWrap`, `armWidth`, `armLength`, `armRoll` | `render.*` |

## Server Config Reference (`server_config.toml`)

### `general`
Global multipliers (`damageScale`, `playerDamageScale`, `mobHealthScale`, `bossDamageScale`, `injuryScale`), `preset`, and `syncPresetWithDifficulty`.

- `pvp`: `INHERIT` follows the server's PvP setting; `ON` and `OFF` override it. `friendlyFire` and `petFriendlyFire` gate hits on teammates and tamed pets.
- `hpPool` (`100`) and `vanillaDivisor` (`5.0`): blade damage is calculated on an internal 100-HP scale, then divided by `vanillaDivisor` to get vanilla health (`20 HP = 10 hearts`). Raising `vanillaDivisor` stretches out fights globally without re-tuning individual weapons.

### `bladePhysics`
Controls the 240 Hz spring simulation behind weapon weight and handling. Split into five subsections:

- `spring`: `simHz` (`240`), natural frequency `wn0`, max angular speed `wMax0`, `referenceMass`, `massExponent` (how strongly heavy weapons slow down), per-stance damping, and `maxTipSpeed`.
- `reach`: `weaponModelScale`, yaw/pitch limits, hand rest offsets, `windupPullMax`, `strikeApexPushMax`, `bladeRadius`, and `pointCount`.
- `edge`: `autoAlign`, `forwardCarryRollDeg`, minimum align speed, and smoothing.
- `recenter`: idle delays and return speeds when the blade drifts back to neutral.
- `world`: wall-collision checks, bounce impulse, and camera kick when a blade hits solid blocks.

### `hit`
- `rehitLockoutMs` (`300`): cooldown before the same target can be hit again. If a single swing clips a limb and sweeps into a higher-damage zone like the head during that window, `rehitStrongerFactor` (`1.5`) lets the stronger zone apply the damage delta as an upgrade hit.
- `cleaveMax` (`3`), `cleaveWindowMs` (`250`), `cleaveFalloff` (`0.7`): caps targets per swing and scales damage down for each extra target hit.
- `occlusionCheck` (`true`): blocks strikes through solid walls. `requireArmed` (`true`): prevents hits while carrying a weapon relaxed.
- Tap-thrust keys sit flat under `hit` (`tapThrustEnabled`, `tapThrustMaxTapMs`, `tapThrustGuardCost`, `tapThrustPresets`) and control the quick forward stab on a short click.

### `damage`
- Root velocity curve: `vMin` (`2.4`) is the minimum speed needed to register a hit, `vRef` (`8.0`) is the reference speed for `1.0` power, and `exponent` (`1.3`) shapes the curve. `overCap`, `powerCap`, and mass clamps bound the extremes.
- `blade`: multipliers for the `forte`, `middle`, and `tip` segments plus segment boundaries.
- `knockback` & `balance`: knockback scaling and stagger buildup.
- `nonBlade`: body-part weights for vanilla/ranged attacks and `fallBreakHeight` (`10.0` blocks before fall damage injures legs).
- `zone`: base `slash`, `pierce`, and `blunt` multipliers for `head`, `chest`, `abdomen`, `arm`, and `leg`. Entity datapack `zone_mult` values multiply on top of these.

### `guard`
Guard energy starts at `max = 100`.

- Drain and block costs are split across blades (`holdDrainPerSec`), shields (`shieldHoldDrainPerSec`, `shieldBlockCostMult`), and parrying items (`parryItemHoldDrainPerSec`, `parryItemBlockCostMult`, `parryItemChipDamageFrac`).
- Recovery: `regenPerSec`, `regenDelaySec`, and `recoverThreshold` (minimum guard needed after a break before you can block again).
- Timing: `parryWindowSec` (`0.18`), `perfectParryBonus` (`12.0` guard refund), `clashPadding`.
- Projectile deflection keys live flat under `guard` (`projectileEnabled`, `projectileMinTipSpeed`, `projectileRadius`) and let fast swings swat arrows out of mid-air.

### `pommel` & `grip`
- `pommel`: close-range pommel bash thresholds (`minSpeed`, `maxDistance`, `ignoreSlashArmor`).
- `grip`: speed and damage multipliers for one-handed (`h1*`) vs two-handed (`h2*`) grips.

### `body`, `bleed`, `dismember`, `healing`
- `body`: max integrity per part (`HEAD=80`, `CHEST=120`, `ABDOMEN=90`, `ARM=70`, `LEG=80`), injury ratios, condition thresholds (`0.75`, `0.50`, `0.25`), and `deathOnHeadZero`. Subsections `arm`, `leg`, `head`, `chest`, and `abdomen` configure debuffs like `arm.disarmEnabled`, `arm.disarmThreshold`, leg crawl/limp penalties, head concussion, `chest.crippledNoSprint`, and abdomen bleed amplification.
- `bleed`: `passiveDamageEnabled` defaults to **`false`**. By default, bleeding slows movement and swing speed instead of draining vanilla hearts. Also configures `minDamage`, `rateK`, `totalCap`, `severedRate`, clot time `closeBaseSec`, and mob bleeding (`mobsEnabled`, `mobsMaxWounds`, `mobsScale`).
- `dismember`: `mode` (`ALL`, `MOBS_ONLY`, `OFF`), `allowPierce`, per-preset integrity thresholds, `minPower` (`0.86`), `minEdgeShare`, `maxArmorEff`, sweet-spot range (`sRangeMin`/`sRangeMax`), default `limbHp` (`40.0`), `headKills`, debris toggles, and `skeletonDropsBones` (follows `doMobLoot`).
- `healing`: out-of-combat integrity regen, potion healing (`potionHealDurationSec`, `potionIntegrityPerSec`, `potionBleedReductionPerSec`), Regeneration effect, golden apples, sleep healing, `deathKeepInjuries`, and `deathMessageIncludesWeapon` (follows `showDeathMessages`).

### `weapons` & `armor`
- `weapons`: `enableAxeAttackDamage` defaults to `false` (see [Tool Axes](datapacks/weapons.md#tool-axes)). `durability` configures `perHit`, `minPower`, and `clashEvery`; `auto.slashPerAttack` scales auto-detected weapons.
- `armor`: per-slot mitigation (`slashPerArmor`, `slashPerToughness`, `pierceFactor`, `bluntFactor`, `cap = 0.8`), `durabilityDivisor`, and abdomen weighting (`abdomenChestShare = 0.7`, `abdomenLegsShare = 0.3`). Leg hits damage both leggings and boots.

### `mobs` & `brawler`
- `mobs`: stagger/retreat reactions, dragon wing-break tuning, boss mass overrides, `mobs.ai` (reaction timings, fumble chance, max concurrent attackers, ally spacing, arrow deflection, and `weaponPickupEnabled`, which follows `mobGriefing`), and `mobs.spawnGear` (equipment spawn odds and stat caps).
- `brawler`: reach and swing dimensions for unarmed/claw presets, plus flat rising-strike keys under `brawler`.

### `net`, `anticheat`, `compat`
- `net`: lag-compensation rewind (`maxRewindMs = 250`, `historyMs = 400`, `historyRadius = 32`, `candidatesMax`) and `poseBroadcastEnabled` for remote third-person blades.
- `anticheat`: server-side caps on hand reach (`maxHandDistance = 1.95`), linear speed (`maxHandSpeed = 28.0`), angular speed (`maxAngularSpeedRad = 42.0`), `sweepSubsteps` (`6`), violation window/limit, `log`, and `kick` (`false` by default).
- `compat`: `autoDetectByAttributes` (`true`), `autoDetectMinDamage` (`3.0`), `fallbackRegexEnabled` (`true`), `fallbackRegexRules`, and `vanillaAttackInCombat` (`false` keeps vanilla left-click disabled while holding a Garmider weapon).

## Client Config Reference (`client_config.toml`)

All GUI groups in the client config (scroll-roll, arm proportions, stance, doll visuals) are stored flat under their parent section.

- `input`: sensitivity (`sensBlade`, `sensCamera`, `sensScale`), `camBleed` (how much blade movement nudges the camera), `holdToArmed` / `holdToGuard` (hold vs toggle), `lockCameraInArmed`, `armedRimTurnScale`, `relaxedSmoothingMs`, `captureInRelaxed`, and scroll-wheel edge roll (`scrollRollEnabled`, `scrollRollMaxDeg`, `scrollRollStepDeg`).
- `camera` & `juice`: motion weights (`shake`, `swingSway`, `impactRecoil`, `fovPunch`, `limpBobMult`), hitstop timings (`hitstopBaseMs`, `hitstopMaxMs`, `entityHitFreezeMaxMs`), and whoosh interval.
- `render`: `useCustomHand`, `renderWeaponInThirdPerson`, `viewmodelReferenceFov` (`104`), first-person arm proportions (`armFistWrap`, `armWidthScale`, `armLengthScale`, `armRollOffsetDeg`), `useFlatSprite`, and third-person stance (`stanceEnabled`, `stanceDontTouchLegs`).
- `trail`, `particles`, `sound`, `accessibility`: pixel trail geometry/opacity, `particles.goreLevel` (`OFF`, `LOW`, `MEDIUM`, `FULL`), blood/stain lifetimes, per-category audio volumes, and `accessibility.colorblindPalette` (`NONE`, `DEUTERANOPIA`, `PROTANOPIA`, `TRITANOPIA`) plus motion/blur toggles.
- `hud`, `circle`, `doll`, `vignette`: guard bar colors, help overlay (`H`), cursor circle styling, 3D paper doll, and injury post shaders.
  - `doll.mode` accepts `ON_HIT` (default), `KEY_ONLY` (hold `C` to show; a compact doll still appears while bleeding or crippled), and `ALWAYS`.
  - Set `vignette.gougedEyeEnabled = false` to disable the head-injury vision shader.
- `debug`: toggles and anchor for the `F8` debug overlay. On multiplayer servers, `showHitVolumes` wireframes require OP level 2 and hide invisible entities.
