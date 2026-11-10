# Commands

Chat: `!setnav` (or `/setnav`). Console: `sw_setnav`. Every command is open to every player; CustomHUD has no admin commands, and command names are fixed.

---

## Player commands

| Command | Description |
|---------|-------------|
| `!setnav <mode>` | Choose how you move through menus: `wasd`, `buttons`, `numbers` or `mouse`. Without a mode, shows yours — [Navigation](Navigation#modes) |
| `!hudscale <percent>` | Resize your menus, snapped to the nearest step: `80`, `90`, `100`, `110`, `125` or `150`. Without a number, lists the steps — [Navigation](Navigation#scale) |

Both apply to every menu you open, whatever the plugin or `menus.jsonc` chose.

---

## Numbers mode

These act only for players in `numbers` mode, on menus CustomHUD draws.

| Command | Console | Description |
|---------|---------|-------------|
| `!1` … `!6` | `sw_1` … `sw_6` | Pick that row on the page |
| `!7` | `sw_7` | Previous page |
| `!8` | `sw_8` | Next page |
| `!9` | `sw_9` | Close the menu |

`css_1` … `css_9` and `ms_1` … `ms_9` work too, so binds from a CounterStrikeSharp or MatchZy server keep working.

Players bind each number key and keep its weapon slot: `bind 1 "slot1; sw_1"`.
