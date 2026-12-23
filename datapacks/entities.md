# Entities & Bone Maps

Garmider assigns hit zones, blood materials, and duelist AI to mobs automatically. Use entity tags or `data/<ns>/garmider/entities/*.json` when you want to tune modded mobs, disable Garmider AI on scripted bosses, or map custom rig bones for dismemberment.

## Entity Tags

*(Paths below use 1.21.1 `tags/entity_type/`. On 1.20.1, use `tags/entity_types/`.)*

| Tag | Effect |
| --- | --- |
| `#garmider:humanoid` | Uses the 7-zone humanoid hitbox layout (`HEAD`, `CHEST`, `ABDOMEN`, `ARM_L/R`, `LEG_L/R`) |
| `#garmider:ignore` | Excludes the entity from Garmider hit zones, injuries, and dismemberment (`minecraft:armor_stand` is always ignored) |
| `#garmider:non_dismemberable` | Keeps hit zones and injuries, disables dismemberment (used by default for target dummies like `dummmmmmy:target_dummy`) |

```json
{
  "replace": false,
  "values": [
    "examplemod:dummy"
  ]
}
```

## Entity Profiles (`garmider/entities/*.json`)

Files in `data/<namespace>/garmider/entities/` override Garmider's built-in profiles and any Java addon registrations. Target entities are read from `"entity"` and/or `"entities": [...]`, or inferred from the file path (`data/<modid>/garmider/entities/<entity>.json` or `data/garmider/garmider/entities/<modid>/<entity>.json`). Always specify `"entity"` or `"entities"` explicitly if you organize files into subfolders.

An entity JSON **replaces** the mob's profile rather than patching individual fields. Omitting `"profile"` defaults to `"universal"` (not `"humanoid"`), and omitting `"dismember"` disables dismemberment completely. Include both `"profile"` and `"dismember"` even when you only want to add `bone_map` or change `blood_material`.

```json
{
  "entity": "examplemod:guard",
  "profile": "humanoid",
  "scale": 1.15,
  "mass": 1.8,
  "limb_hp": 60,
  "bleeds": false,
  "blood_material": "construct_metal",
  "ai_duelist": true,
  "dismember": ["HEAD", "ARM_L", "ARM_R", "LEG_L", "LEG_R"],
  "zone_mult": {
    "HEAD": 1.7,
    "CHEST": 1.0,
    "ARM": 0.6,
    "LEG": 0.65
  },
  "bone_map": {
    "head": "head_plate",
    "body": "torso",
    "arm_r": "right_arm_upper",
    "arm_l": "left_arm_upper",
    "leg_r": "right_leg_upper",
    "leg_l": "left_leg_upper"
  }
}
```

| Field | Values / default | Purpose |
| --- | --- | --- |
| `profile` | `"humanoid"`, `"universal"`, `"quadruped"` (default `"universal"`) | Hitbox layout (`"universal"` is biped `HEAD`/`BODY`/`LEGS`) |
| `scale` | Number (`1.0`) | Hitbox scale multiplier |
| `mass` | Number (`1.0`) | Knockback resistance mass |
| `limb_hp` | Number (defaults to `dismember.limbHp` in server config, usually `40.0`) | Integrity pool per limb |
| `bleeds` | `true` / `false` (default `true` for `"humanoid"`, else `false`) | Profile flag exposed through the API. Mob bleed wounds themselves are toggled globally by `bleed.mobsEnabled`, and droplets follow `blood_material`. |
| `blood_material` | See below (`flesh_red`) | Impact particle, droplet, and stain material |
| `ai_duelist` | `true` / `false` (`true`) | Set `false` to disable Garmider duelist combat on custom-AI bosses while keeping hit zones and blood |
| `dismember` | Array of `"HEAD"`, `"ARM_L"`, `"ARM_R"`, `"LEG_L"`, `"LEG_R"` (default `[]`) | Severable parts; omitting or passing `[]` disables dismemberment |
| `zone_mult` | Map of zone -> multiplier (`1.0`) | Multiplies `damage.zone.*` from `server_config.toml`. Valid keys: `HEAD`, `NECK`, `CHEST`, `ABDOMEN`, `BODY`, `ARM_L`, `ARM_R`, `WING`, `TAIL`, `LEG_L`, `LEG_R`, `LEGS`, plus shorthands `"ARM"` (`ARM_L`/`ARM_R`) and `"LEG"` (`LEG_L`/`LEG_R`/`LEGS`). |
| `bone_map` | Map of slot -> bone name | Explicit model bone names for stances and severed limb extraction |

`ai_duelist: true` does not override built-in exclusions for major vanilla bosses (Ender Dragon, Wither, Warden), multipart entities, or unarmed mobs. With `ai_duelist: false`, duelist combat is off, though regular mobs below 100 max HP can still pick up dropped weapons if `mobs.ai.weaponPickupEnabled` and `mobGriefing` are enabled.

### Blood Materials

Liquid blood materials share a ruby stain palette for ground puddles and wall drips. Solid materials spawn shards or sparks plus matching block crumbs instead of liquid droplets.

- `flesh_red` (`flesh`, `blood`, `red`): bright red droplets and ruby stains
- `rotten_ichor` (`rotten`, `zombie`, `dark_ichor`): dark crimson ichor droplets and ruby stains
- `ender_ichor` (`ender`, `void`, `purple`): purple droplets, no persistent stains
- `slime_gel` (`slime`, `green`): green gel droplets, no persistent stains
- `skeleton_bone` (`bone`, `skeleton`, `bone_dry`): bone shards and bone-block crumbs
- `wither_bone` (`wither`): charred bone shards and coal-block crumbs
- `construct_metal` (`metal`, `sparks`, `metal_sparks`, `robot`): steel-clash flash, sparks, and iron crumbs
- `construct_stone` (`stone`, `rock`, `golem`): stone chips and stone crumbs

## Mapping Custom Model Bones (`bone_map`)

Garmider auto-detects common bone names on Vanilla (`HumanoidModel` / `HierarchicalModel`), GeckoLib 4 (`4.7.0+`), AzureLib 3 (`3.0.0+`), and Tabula/Citadel/LionfishAPI rigs. If a modded mob's limbs do not hide or detach cleanly when severed:

1. Look at the mob in-game (or stand within 8 blocks) and run `/garmider inspect entity`.
2. Check the printed renderer type and which core slots (`head`, `body`, `arm_r`, `arm_l`, `leg_r`, `leg_l`) were matched. Only matched bones and their parent chain are printed, so for completely unrecognized rigs, open the mob's `.geo.json` or model class to get the exact bone names.
3. Add a `bone_map` object in `data/<ns>/garmider/entities/<entity>.json` (along with `"profile"` and `"dismember"`) mapping `"head"`, `"hat"`, `"body"`, `"arm_r"`, `"arm_l"`, `"leg_r"`, and `"leg_l"` to those bone names (case-insensitive).
4. Run `/reload` and verify the resolved slots with `/garmider inspect entity`.

For scripted bosses with custom animations, set `"ai_duelist": false` and `"dismember": []` so Garmider leaves their AI and model untouched while still applying `zone_mult` and `blood_material`. `#garmider:non_dismemberable` always overrides `dismember` if both are present.
