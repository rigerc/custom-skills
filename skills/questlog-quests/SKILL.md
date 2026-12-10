---
name: questlog-quests
description: Create, edit, review, migrate, and troubleshoot Minecraft Questlog configuration. Use for quests, questlines, chapters, objectives, rewards, quest UI/display settings, and config/questlog files; also use when planning modpack progression, auditing existing Questlog content, or diagnosing missing, broken, stuck, or instantly-completing quests.
compatibility: Written against Questlog 3.6.0, Minecraft 1.20.1 and 1.21.1. Check the installed mod version and Minecraft version before relying on version-specific behavior.
---

# Questlog configuration

Questlog content is configured with JSON files in the game's `config/questlog/` folder. This skill covers creating new content, making safe changes to an existing configuration, reviewing a quest pack, migrating version-specific item data, and diagnosing behavior. Do not edit mod source code or datapacks for a configuration-only request.

The mod may ignore unknown keys or accept a definition that never behaves as intended. Use the references, repository examples, and the installed mod version as the authority. Check syntax and behavior manually.

## Workflow

1. **Identify the task and target.** Find `config/questlog/` in the pack or instance when available. Read the relevant quests, chapters, and examples before editing; preserve established IDs, ordering, naming, narrative tone, and reward scale.
2. **Check compatibility.** Confirm the Questlog and Minecraft versions from the manifest, installed files, or user context. In particular, Minecraft 1.20.1 item data uses `nbt`, while 1.21.1 uses `components`. Ask only when a necessary version detail cannot be established.
3. **Plan related changes.** For a questline, map IDs, prerequisites, chapter placement, completion/failure conditions, and rewards before writing. For an audit, migration, or bug report, trace the relevant definitions and references first. Make reasonable choices for unspecified creative details and report them.
4. **Edit the smallest relevant set of files.** Use one JSON file per quest or chapter, retain existing file paths and IDs where possible, and avoid reordering stateful lists in live configurations.
5. **Review the result.** Parse edited files as JSON; check required fields, field types, registered objective/reward types, ID spelling and namespace, references, version-specific item data, and intended unlock/completion behavior. For runtime issues, consult the game log and test with `/questlog reload` and appropriate Questlog commands.
6. **Report** changed files, important assumptions, the quest unlock order when relevant, any unverified modded IDs, and how to reload or test the changes.

Never invent modded item, entity, block, biome, structure, advancement, or other registry IDs. Take them from the pack's files, installed mods, or the user; clearly identify anything that could not be verified.

## Files and IDs

```
config/questlog/
├── quests/     one .json per quest, subfolders allowed
└── chapters/   one .json per tab; main.json is created automatically
```

- The ID is `questlog:` + path without `.json`. `quests/farming/wheat.json` is `questlog:farming/wheat`. The namespace is always `questlog`.
- Paths may use only `a-z 0-9 _ - . /`. A capital letter or space can stop loading altogether.
- Write quest and chapter references in full (`questlog:farming/wheat`). A bare `wheat` in `quest_complete` or a quest link resolves to `minecraft:wheat` and never matches.
- Keep filenames and IDs stable when editing live quests: saved progress is associated with quest IDs and list positions.

## Quest template

```json
{
  "title": "Timber",
  "description": "Every home starts with a tree.",
  "icon": { "item": "minecraft:oak_log" },
  "chapter": "questlog:main",
  "sort_order": 10,
  "requirements": [
    { "type": "questlog:quest_complete", "quest": "questlog:welcome" }
  ],
  "objectives": [
    { "type": "questlog:item_obtain", "item": "#minecraft:logs", "required_amount": 16, "name": "Gather 16 logs" }
  ],
  "rewards": [
    { "type": "questlog:item", "item": "minecraft:bread", "count": 8 },
    { "type": "questlog:experience", "experience": 50 }
  ]
}
```

Only `title` is mandatory. `requirements` unlock the quest (it is invisible until then), `objectives` complete it, `failures` fail it. All entries in a list must be met; use `questlog:or` for alternatives. Give each objective a readable `name`.

A chapter is `chapters/farming.json`:

```json
{ "name": "Farming", "icon": { "item": "minecraft:wheat" }, "order": 1 }
```

Quests join it with `"chapter": "questlog:farming"`. Create the chapter file, or the tab will not exist.

## Behaviour that surprises people

These come from the mod source and matter more than the field list.

- **Timed checks count seconds, not visits.** `visit_biome`, `visit_dimension`, `visit_structure`, `visit_position`, `entity_approach`, `item_equip` and `advancement` add 1 per check while the condition holds. Leave `required_amount` at 1 unless "stay for N checks" is intended (roughly seconds).
- **`item_obtain` reads the inventory.** Items already held count, and nothing is taken. For a hand-in quest, add an auto-claimed command reward: `{"type":"questlog:command","command":"/clear @s minecraft:wheat 64","auto_claim":true}`.
- **No objectives means already complete**, even while still locked, so anything depending on it unlocks at once. For a lore or welcome entry use `{"type":"questlog:read"}`.
- **`stat` defaults to lifetime totals** (`retroactive: true`). Use `"retroactive": false` to count only from when the player first received the quest file (not from unlock). The mod's docs describe this backwards.
- **`not` is true until its child happens.** Good in `requirements`; in `objectives` it completes at once and in `failures` it fails at once.
- **Never `auto_claim` a `choice` reward.** It is marked claimed with nothing picked.
- **Experience levels use `"levels": true`** (plural). The docs say `level`, which is ignored and gives points.
- **Progress is saved by list position.** When editing a live quest, append objectives and rewards instead of reordering them, and do not rename the file.

## Broader configuration tasks

- **Review or audit:** compare each definition with the references and installed version; identify invalid IDs, broken references, unreachable quests, accidental auto-completion/failure, and mismatched chapter placement. Distinguish confirmed problems from items that need an in-game check.
- **Migrate:** change only version-dependent fields that need conversion, especially item `nbt`/`components`; preserve quest IDs, objective order, reward order, and player-facing content.
- **Troubleshoot:** start from the reported symptom, inspect its quest and prerequisite chain, then verify objective semantics, IDs, data matching, and log errors. Do not assume a successful reload means the quest works.
- **Expand a progression:** follow the existing pack's style and difficulty curve, add chapters only when useful, and make prerequisites explicit so the intended path is reachable.
- **Display and presentation:** use the display reference for quest/chapter fields, text, icons, palettes, links, and optional UI customization. Only add custom textures when the user has or requests the required resource-pack assets.

## References

- `references/objectives.md`: every objective type and its fields. Read before using any type not shown above.
- `references/rewards.md`: reward types, and enchanted, named or other data-carrying items per version.
- `references/display.md`: quest and chapter display fields, rich text, links, repeatable and global quests.
