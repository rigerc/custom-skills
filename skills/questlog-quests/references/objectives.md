# Objectives

Used in `requirements`, `objectives` and `failures`.

Common keys: `type`, `required_amount` (default 1), `name`, `icon`, `translatable`.
`#` marks a tag where noted.

| type (`questlog:`) | fields | notes |
|---|---|---|
| `block_mine` | `block` (# ok); optional `item`, `nbt`/`components` | `item` is the tool in the main hand |
| `block_place` | `block` (# ok) | |
| `block_interact` | `block` (# ok); optional `item`, `nbt`/`components` | right-click, optionally holding `item` |
| `item_obtain` | `item` (# ok) | highest count held in inventory |
| `item_craft` | `item` (# ok) | counts output size; includes smelting |
| `item_use` | `item` (# ok) | |
| `item_drop` | `item` (# ok) | counts stack size |
| `item_equip` | `item` (# ok); optional `slot` | `mainhand offhand head chest legs feet`; timed check |
| `entity_kill` | `entity` (# ok) | |
| `entity_death` | `entity` (# ok) | player is killed by it |
| `entity_breed` | `entity` (# ok) | either parent matches |
| `entity_tame` | `entity` (# ok) | |
| `entity_approach` | `entity` (# ok), `range` (default 5) | timed check |
| `visit_biome` | `biome` (# ok) | timed check |
| `visit_structure` | `structure` (# ok) | timed check; inside a structure piece |
| `visit_dimension` | `dimension` | no tags; timed check |
| `visit_position` | `bounds` | timed check |
| `advancement` | `advancement` | timed check |
| `effect_added` | `effect` | no tags |
| `enchant` | optional `enchantment`, `level` (minimum, default 1), `item` | `item` takes **no tags** |
| `trample` | none | trampling farmland |
| `stat` | `stat`; optional `retroactive` | see below |
| `quest_complete` | `quest` (full `questlog:` ID) | |
| `read` | none | player opens this quest |
| `unobtainable` | none | hidden; only commands complete it |
| `origin` | `origin` | needs the Origins mod |
| `and`, `or` | `objectives`: list | `required_amount` is ignored on the wrapper |
| `not` | `objective`: single object | inverter |

Entity objectives also accept `custom_name` (exact name) and `predicate` (vanilla entity predicate for that version):

```json
{ "type": "questlog:entity_approach", "entity": "minecraft:villager", "custom_name": "Elder", "range": 5 }
```

## bounds

```json
{ "type": "questlog:visit_position", "bounds": { "minX": 90, "maxX": 110, "minZ": -10, "maxZ": 10 } }
```

An axis with neither limit is unbounded. If only `min` is given on an axis, `max` equals it, so give both or neither. There is no dimension filter; combine with `visit_dimension` under `and` if it matters (each stays complete once met, so this is "has done both", not "both at once").

## stat

Only vanilla "custom" statistics (not per-block or per-item ones such as mined or used counts). An unknown ID causes errors in game. Units: time is in ticks (20 per second), `*_one_cm` in centimetres, damage in tenths of a health point.

`leave_game play_time total_world_time time_since_death time_since_rest sneak_time walk_one_cm crouch_one_cm sprint_one_cm walk_on_water_one_cm fall_one_cm climb_one_cm fly_one_cm walk_under_water_one_cm minecart_one_cm boat_one_cm pig_one_cm horse_one_cm aviate_one_cm swim_one_cm strider_one_cm jump drop damage_dealt damage_dealt_absorbed damage_dealt_resisted damage_taken damage_blocked_by_shield damage_absorbed damage_resisted deaths mob_kills animals_bred player_kills fish_caught talked_to_villager traded_with_villager eat_cake_slice fill_cauldron use_cauldron clean_armor clean_banner clean_shulker_box interact_with_brewingstand interact_with_beacon inspect_dropper inspect_hopper inspect_dispenser play_noteblock tune_noteblock pot_flower trigger_trapped_chest open_enderchest enchant_item play_record interact_with_furnace interact_with_crafting_table open_chest sleep_in_bed open_shulker_box open_barrel interact_with_blast_furnace interact_with_smoker interact_with_lectern interact_with_campfire interact_with_cartography_table interact_with_loom interact_with_stonecutter bell_ring raid_trigger raid_win interact_with_anvil interact_with_grindstone target_hit interact_with_smithing_table`

Prefix each with `minecraft:`.

## Time limit

```json
"failures": [
  { "type": "questlog:stat", "stat": "minecraft:play_time", "required_amount": 6000, "retroactive": false }
]
```

The clock starts when the player first receives the quest, so this only suits quests with no `requirements`. Failures do not register while a quest is locked, but the baseline is not moved on unlock.
