# Datapacks: Getting Started

You can add support for modded weapons and mobs using standard Minecraft datapacks. Changes apply on `/reload` and sync automatically from the server to all connected players.

## Inspecting Items and Mobs In-Game

Before writing JSON, check what Garmider already detects for an item or mob:

```text
/garmider inspect [item]   # Main-hand item: ID, accept/reject reason, resolved preset, and stats
/garmider inspect entity   # Looked-at mob (up to 16 blocks, or nearest visible mob within 8 blocks): profile, renderer type, and resolved bone slots
```

Press `F8` or run `/garmider debug on` / `off` to view live blade rays, strike breakdowns, and hit volumes. On multiplayer servers, hit-volume wireframes require OP level 2.

For testing injuries and dismemberment on yourself (OP level 2):

```text
/garmider body show
/garmider body set <part> <state>
/garmider body sever <part>
/garmider body heal
```

- `<part>`: `HEAD`, `CHEST`, `ABDOMEN`, `ARM_L`, `ARM_R`, `LEG_L`, `LEG_R` (`sever` works on the five limbs/head)
- `<state>`: `HEALTHY`, `BRUISED`, `INJURED`, `CRIPPLED`, `SEVERED`

## Datapack Layout (1.21.1 vs 1.20.1)

Create a datapack with a standard `pack.mcmeta` (`pack_format: 48` for 1.21.1, `pack_format: 15` for 1.20.1):

```json
{
  "pack": {
    "pack_format": 48,
    "description": "Garmider compatibility"
  }
}
```

The only layout difference between 1.21.1 and 1.20.1 is Minecraft's tag folder and common-tag naming:

| Resource | Minecraft 1.21.1 | Minecraft 1.20.1 |
| --- | --- | --- |
| Item tags | `data/garmider/tags/item/...` | `data/garmider/tags/items/...` |
| Entity tags | `data/garmider/tags/entity_type/...` | `data/garmider/tags/entity_types/...` |
| Common melee tag | `#c:tools/melee_weapon` | `#forge:tools/melee_weapon` or `#c:tools/melee_weapon` |
| Mining / ranged tags | `#c:tools/mining_tool`, `#c:tools/ranged_weapon` | `#forge:tools/*` or `#c:tools/*` |
| Weapon profiles | `data/<ns>/garmider/weapons/*.json` | `data/<ns>/garmider/weapons/*.json` |
| Entity profiles | `data/<ns>/garmider/entities/*.json` | `data/<ns>/garmider/entities/*.json` |
| Better Combat compat | `data/<ns>/weapon_attributes/*.json` | `data/<ns>/weapon_attributes/*.json` |

After editing files, run `/reload` and check the result with `/garmider inspect` or `/garmider inspect entity`. Malformed JSON and invalid resource IDs log warnings to `logs/latest.log`. Unknown enum names and out-of-range numbers are silently ignored or clamped.

`/reload` reloads datapacks and tags; `/garmider reload` only reloads TOML config files.

Next:
- [Weapons](weapons.md)
- [Entities & Bone Maps](entities.md)
