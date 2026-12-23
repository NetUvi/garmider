# Weapons

Most modded melee weapons are picked up automatically from their attack damage attribute or Better Combat data. Usually you do not need a JSON profile: an item tag is enough to opt in a battleaxe, switch a preset, or blacklist a non-combat tool.

## Item Tags

*(Paths below use 1.21.1 `tags/item/`. On 1.20.1, use `tags/items/`.)*

To opt an item in with a specific preset, add it to `data/garmider/tags/item/weapons/<preset>.json`:

```json
{
  "replace": false,
  "values": [
    "examplemod:battleaxe",
    "examplemod:waraxe"
  ]
}
```

To enable an item while keeping automatic preset selection, add it to `data/garmider/tags/item/weapons.json`.

To keep an item in vanilla mode completely, add it to `data/garmider/tags/item/weapon_blacklist.json`:

```json
{
  "replace": false,
  "values": [
    "examplemod:wrench"
  ]
}
```

### Built-in Presets (27)

- **Blades:** `sword`, `claymore`, `katana`, `rapier`, `cutlass`, `coral_blade`, `dagger`, `soul_knife`, `twin_blade`
- **Axes & blunt:** `axe`, `heavy_axe`, `double_axe`, `mace`, `hammer`, `pickaxe`, `anchor`
- **Polearms & staves:** `spear`, `halberd`, `glaive`, `trident`, `scythe`, `sickle`, `staff`, `battlestaff`, `wand`
- **Unarmed / brawler:** `claw`, `fist`

## Weapon Profiles (`garmider/weapons/*.json`)

Use a JSON profile under `data/<namespace>/garmider/weapons/` when you want to tune length, mass, grip, multipliers, or visual scale.

Target items are read from `"item"` and/or `"items": [...]`. If you omit both, Garmider infers the item ID from the file path (`data/<modid>/garmider/weapons/<item>.json` or `data/garmider/garmider/weapons/<modid>/<item>.json`). Any subfolder in the path is treated as the item's mod namespace, so always include `"item"` or `"items"` when organizing files into subfolders (otherwise `swords/katana.json` resolves to `swords:katana`).

```json
{
  "item": "examplemod:halberd",
  "enabled": true,
  "preset": "halberd",
  "length": 1.95,
  "mass": 2.4,
  "radius": 0.055,
  "grip": "H2",
  "default_two_handed": true,
  "slash_mult": 1.15,
  "pierce_mult": 1.10,
  "blunt_mult": 0.90,
  "pen": 0.42,
  "sever_mult": 1.25,
  "shaft_end_frac": 0.60,
  "pierce_tip_start": 0.72,
  "double_ended": false,
  "brawler": false,
  "render_scale": 1.0
}
```

Every field except the target item is optional and falls back to the chosen preset or auto-detected stats. If you are overriding a Better Combat weapon (`weapon_attributes/*.json` or `bettercombat:preset_id`), always specify `"preset"` explicitly; an enabled override without `"preset"` skips the Better Combat lookup and falls back to tag/regex/stat inference.

| Field | Range / values | Purpose |
| --- | --- | --- |
| `enabled` | `true` / `false` | Set `false` to disable Garmider combat for this item |
| `preset` | Any of the 27 preset IDs | Base physics, stance, edge geometry, and swing behavior |
| `length` | `0.25` to `3.0` | Blade length in meters |
| `mass` | `0.2` to `8.0` | Mass in kg (affects inertia, knockback, and guard cost) |
| `radius` | `0.015` to `0.25` | Hit sweep cylinder radius in meters |
| `grip` | `"H1"`, `"H2"`, `"BOTH"` | Allowed grips (`G` toggles when `"BOTH"`; aliases `"1H"`, `"2H"`, `"VERSATILE"` also work). If `default_two_handed` is omitted, `"H2"` starts two-handed and `"H1"`/`"BOTH"` start one-handed. |
| `default_two_handed` | `true` / `false` | Start two-handed when offhand is empty. Using the `"two_handed": true` alias without `"grip"` also locks `grip` to `"H2"`. |
| `slash_mult`, `pierce_mult`, `blunt_mult` | `0.0` to `5.0` | Multipliers on top of the preset's damage profile |
| `pen` | `0.0` to `1.0` | Armor penetration fraction |
| `sever_mult` | `0.0`, `0.5` to `4.0` | Dismemberment threshold multiplier (`0.0` disables severing; positive values below `0.5` act as `0.5`) |
| `shaft_end_frac` | `0.0` to `0.90` | Fraction of length treated as blunt shaft (`0.50` to `0.65` for polearms and axes) |
| `pierce_tip_start` | `0.10` to `0.98` | Blade fraction where the piercing tip begins |
| `double_ended` | `true` / `false` | Enables rear blade sweep and trail (`twin_blade`, `battlestaff`) |
| `brawler` | `true` / `false` | Enables unarmed/dual-hand brawler mode (`fist`, `claw`) |
| `render_scale` | `0.25` to `3.0` | Held model visual scale multiplier |

## How Weapon Detection Works

Items are checked in this order:

1. `#garmider:weapon_blacklist` (always excluded)
2. `data/<ns>/garmider/weapons/*.json` (`enabled: true` overrides tool and passthrough exclusions; `enabled: false` disables combat)
3. Java API registrations (`registerDynamicWeapon`, then `registerWeapon`)
4. Built-in `chakram` passthrough filter (items with `chakram` in their ID stay vanilla unless opted in above)
5. `#garmider:weapons/<preset>` and `#garmider:weapons`
6. Better Combat data (`bettercombat:preset_id` on the stack takes precedence over `data/<ns>/weapon_attributes/*.json`; Better Combat `chakram`, `axe`, and `pickaxe` categories are rejected here rather than falling through)
7. Mining/digging tool exclusion (`DiggerItem`, mining tool tags, dig/strip/flatten/till actions, or high block-breaking speed on stone, wood, dirt, or hay)
8. Non-melee exclusion (ranged weapons, shields, blocks, armor, food, potions, utilities)
9. Vanilla melee classes and tags (`SwordItem`, `TridentItem`, `MaceItem` on 1.21.1, `#c:tools/melee_weapon` / `#forge:tools/melee_weapon`)
10. Attribute auto-detection (`compat.autoDetectByAttributes`): items with a positive main-hand `ATTACK_DAMAGE` modifier whose total attack damage (including the `1.0` base fist damage) reaches `compat.autoDetectMinDamage` (default `3.0`, i.e. `+2.0` modifier)
11. Fallback ID regex rules (`compat.fallbackRegexEnabled` and `compat.fallbackRegexRules`, ignoring `axe`/`pickaxe` tool presets)

## Tool Axes

Utility axes (like vanilla diamond axes) are excluded from Garmider combat by default, and their player attack damage is stripped while held so they cannot bypass the blade system as high-damage vanilla spam weapons. Mobs wielding axes still deal normal damage.

- **To make a modded battleaxe use Garmider combat:** add it to `#garmider:weapons/axe` (or `heavy_axe` / `double_axe`) or create a `garmider/weapons/*.json` entry.
- **To restore vanilla left-click damage on utility axes** without adding them to Garmider combat: set `weapons.enableAxeAttackDamage = true` in `config/garmider/server_config.toml`.

## Troubleshooting

- **Item stays in vanilla mode:** hold it and run `/garmider inspect`. If it is rejected as a mining tool or Better Combat tool category, add it to `#garmider:weapons/<preset>` or `garmider/weapons/*.json`.
- **Blade points the wrong way in first person:** Garmider estimates grip, tip, and edge axes from the item's baked mesh using PCA. Models with large floating or off-axis decorative geometry can skew the main axis.
- **Better Combat `chakram`, `axe`, or `pickaxe` items stay vanilla:** those categories are excluded by default. Opt specific items in via `garmider/weapons/*.json` if you want them active.
