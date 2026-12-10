# Rewards

Common keys: `type`, `auto_claim` (default false; otherwise the player clicks to collect), `name`, `icon`, `translatable`, `claim_sound`.

| type (`questlog:`) | fields |
|---|---|
| `item` | `item`, `count` (default 1) |
| `experience` | `experience`, `levels` (default false = points) |
| `command` | `command`, `permission_level` (default 2) |
| `loot_table` | `loot_table` |
| `choice` | `choices`: list of rewards, `pick_count` (default 1) |
| `random` | `entries`: `[{"weight": 1, "reward": {...}}]`, `empty_weight`, `roll_count` |

- `command` runs as the player with output hidden. `@s`, `@p`, `{player}` and `%player%` are replaced with the player's name. Selectors with arguments such as `@s[...]` break under that replacement.
- `auto_claim` works only on top-level rewards, and must not be used on `choice`.

## Items with data

Item rewards and item objectives take the same shape. The key depends on the version.

**1.21.1**: `components`

```json
{ "type": "questlog:item", "item": "minecraft:enchanted_book",
  "components": { "minecraft:stored_enchantments": { "levels": { "minecraft:fortune": 3 } } } }
```

```json
{ "type": "questlog:item_obtain", "item": "minecraft:feather",
  "components": { "minecraft:custom_name": "'Magic Feather'" } }
```

In objectives each listed component must match exactly. An enchantment list matches only that exact set of enchantments.

**1.20.1**: `nbt`, written as an SNBT string so number types are right

```json
{ "type": "questlog:item", "item": "minecraft:enchanted_book",
  "nbt": "{StoredEnchantments:[{id:\"minecraft:fortune\",lvl:3s}]}" }
```

```json
{ "type": "questlog:item_obtain", "item": "minecraft:feather",
  "nbt": "{display:{Name:'{\"text\":\"Magic Feather\"}'}}" }
```

Prefer the top-level `nbt` key over `"item": {"id":..., "tag":...}` on 1.20.1. The vanilla item codec there expects `Count` inside the object, and without it the mod falls back to a plain item.

Enchanted books store enchantments in `stored_enchantments` / `StoredEnchantments`; tools and armour use `enchantments` / `Enchantments`.
