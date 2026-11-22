# Commands

Chat: `!setnav` (or `/setnav`). Console: `sw_setnav`. Command names are fixed, and every command but `!ch_test` is open to every player.

---

## Player commands

| Command | Description |
|---------|-------------|
| `!setnav <mode>` | Choose how you move through menus: `wasd`, `buttons`, `numbers` or `mouse`. Without a mode, shows yours — [Navigation](Navigation#modes) |
| `!hudscale <percent>` | Resize your menus, snapped to the nearest step: `80`, `90`, `100`, `110`, `125` or `150`. Without a number, lists the steps — [Navigation](Navigation#scale) |

Both apply to every menu you open, whatever the plugin or `menus.jsonc` chose. A server can still keep a supported plugin's menus in a mode of their own, and `!setnav` then names those plugins — [A plugin's own mode](Navigation#a-plugins-own-mode).

---

## Numbers mode

These act on a menu CustomHUD draws in `numbers` mode: the player's own, or the mode its plugin sets — [A plugin's own mode](Navigation#a-plugins-own-mode).

| Command | Console | Description |
|---------|---------|-------------|
| `!1` … `!6` | `sw_1` … `sw_6` | Pick that row on the page |
| `!7` | `sw_7` | Previous page |
| `!8` | `sw_8` | Next page |
| `!9` | `sw_9` | Close the menu |

`!setnav numbers` prints one line to the player's console that binds keys **1**–**9** when pasted back in: `bind 1 "slot1; css_1; ms_1; sw_1"; …; bind 9 "slot9; css_9; ms_9; sw_9"`. Each key keeps its weapon slot, and the same line works on CounterStrikeSharp and ModSharp servers. CustomHUD does not answer `css_1` … `css_9` or `ms_1` … `ms_9`.

---

## Admin commands

Permission: `custom_hud`.

| Command | Description |
|---------|-------------|
| `!ch_test center <text>` | Send yourself a centre message the way any plugin does, then name what draws it: the layout `Messages.Center` picks, or the game |
| `!ch_test alert <text>` | The same for an alert and `Messages.Alert` |

Without text, each sends a sample line in your language.
