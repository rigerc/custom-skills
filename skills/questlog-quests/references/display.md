# Display and behaviour fields

## Quest

| key | default | meaning |
|---|---|---|
| `title` | required | |
| `description` | empty | string, or a JSON text component |
| `description_completed`, `description_failed` | none | replace the description in that state |
| `translatable` | false | text values are lang keys |
| `icon` | none | `{"item": id}` or `{"texture": "ns:textures/....png"}` (16x16) |
| `chapter` | `questlog:main` | |
| `include_in_main` | true only for main | also list in the main tab |
| `sort_order` | 0 | then by title |
| `hidden` | false | never listed |
| `hide_when_completed` | false | disappears once complete and rewards collected |
| `repeatable` | false | player can reset it after collecting rewards |
| `global` | false | completion by one player is shared with the others |
| `toast_on_unlock`, `toast_on_complete` | true | |
| `show_popup_on_unlock` | false | opens the quest on unlock |
| `triggered_sound`, `completed_sound` | none | sound IDs |
| `disable_details_button`, `details_open_by_default` | false | |

For `global` quests, test reward claiming on a server with two players before relying on it.

## Rich text in descriptions

- Link to a quest: `[Next step](quest:questlog:farming/wheat)`
- Hover image: `[Map](image:questlog:textures/gui/map.png)`, optionally `:width:height` or `:width:height:frames:frame_ms`
- Newlines: `\n`

## Theming (only when asked)

`text_color`, `completed_text_color`, `hovered_text_color`, `title_color`, `progress_text_color` (`"#RRGGBB"`);
`background_texture`, `right_panel_texture`, `peripheral_texture`, `overlay`, `overlay_width`, `overlay_height`, `overlay_x_offset`, `overlay_y_offset`;
`left_panel_width` (275), `right_panel_width` (170), `panel_height` (166), `left_panel_x_offset`, `left_panel_y_offset`, `right_panel_x_offset`, `right_panel_y_offset`;
`back_button_text`, `collect_button_text`, `collected_text`, `uncollected_text`;
`badge`: `{texture, u, v, width, height, texture_width, texture_height, frames, frame_time}`.

Custom textures must be supplied by a resource pack.

## Chapter

| key | default |
|---|---|
| `name` | lang key `questlog.chapter.questlog.<path>` |
| `translatable` | false |
| `icon` | none |
| `order` | 0 (main is always first) |
| `default_chapter` | false |
| `hidden` | false |
| `hide_when_empty` | false |

## Testing commands (permission level 2, alias `/ql`)

`/questlog reload`, `/questlog open <id>`, `/questlog trigger <id>`, `/questlog progress complete <id>`, `/questlog progress reset <id>`, `/questlog edit_mode`.

A file with errors appears in game as "Broken Quest (...)"; details are in `logs/latest.log`.
