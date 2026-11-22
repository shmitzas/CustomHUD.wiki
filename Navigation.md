# Navigation

Each player chooses how they move through menus with `!setnav`, and how large menus are with `!hudscale`. The keys for `buttons` mode come from SwiftlyS2's `configs/menus/menus.jsonc`; the starting mode and the page size come from there too, or from CustomHUD's own `config.jsonc` — [Starting mode](#starting-mode).

---

## Modes

| Mode | Move | Select | Change a value | Close |
|------|------|--------|----------------|-------|
| `buttons` | **Shift** / **F** | **E** | **A** / **D** | **Tab** |
| `wasd` | **W** / **S** | **E** | **A** / **D** | **R** or **Tab** |
| `numbers` | — | **1**–**6** | **A** / **D** after its number | **9** |
| `mouse` | — | Click | Click its track, or `‹` `›` | `<` back, `×` close |

- `buttons` keys are the binds in `menus.jsonc`, shown at SwiftlyS2's defaults. `wasd` keys are fixed: any other key `menus.jsonc` binds, **Shift** and **F** by default, does nothing in `wasd` mode. A key a menu binds to an action of its own still works in every mode.
- Moving past a page's last row opens the next page. In `numbers` mode **7** and **8** turn pages, and in `mouse` mode `‹` and `›` at the bottom.
- `wasd`: **W** and **S** also walk the player.
- `numbers`: the number keys must be bound — [Commands](Commands#numbers-mode). **A** and **D** change the slider or selector picked last; the other keys `menus.jsonc` binds, **Shift**, **F**, **E** and **Tab** by default, do nothing.
- `mouse`: a cursor shows while a menu is open. The keys `menus.jsonc` binds, **Shift**, **F**, **A**, **D**, **E** and **Tab** by default, do nothing.
- Mouse and numbers input plays no menu sounds, nor do **W**, **S** and **R** in `wasd` mode.
- A menu whose plugin removed its close key, such as MixScrims' team pick, cannot be closed in any mode.

---

## Starting mode

A player who has never run `!setnav` starts in the mode, and reads pages of the size, that `MenuConfig` in CustomHUD's [`config.jsonc`](Configuration#customhud) points at:

| `MenuConfig` | Starting mode | Page size |
|--------------|---------------|-----------|
| `"swiftlys2"`, the default | `Menus.InputMethod` in `menus.jsonc`: `buttons`, `wasd`, `numbers` or `mouse`. `chat` or unset is `buttons` | `MenuLayout.MaxVisibleLines` in `menus.jsonc` |
| `"customhud"` | `DefaultNavMode` in `config.jsonc` | `MaxVisibleLines` in `config.jsonc` |

SwiftlyS2 itself ignores `wasd`, `numbers` and `mouse` in `menus.jsonc`. The console states both at start, and again when you change them, though not a mode `menus.jsonc` leaves unset.

### Example

```jsonc
{
  "CustomHUD": {
    "MenuConfig": "customhud",
    "DefaultNavMode": "mouse"
  }
}
```

Players who have never run `!setnav` start in mouse mode, whatever `menus.jsonc` sets. The console confirms it: `[CustomHUD] Players who have not run !setnav navigate in mouse mode, and menu pages hold up to 5 lines ("MenuConfig": "customhud" in config.jsonc).`

### A plugin's own mode

Each supported plugin's entry in [`Menus`](Configuration#menus) can open its menus in a mode of their own:

| `AllowPreferenceOverride` | Player who ran `!setnav` | Player who has not |
|---------------------------|--------------------------|--------------------|
| `true`, the default | Their choice | `LayoutDefaultNavMode` |
| `false` | `LayoutDefaultNavMode` | `LayoutDefaultNavMode` |

`LayoutDefaultNavMode` `0`, the default, is the starting mode above; `1` is `wasd`, `2` `buttons`, `3` `numbers` and `4` `mouse`. `Other` has neither setting, so every other plugin's menus follow the player and the starting mode.

```jsonc
{
  "CustomHUD": {
    "Menus": {
      "WeaponSkins": {
        "LayoutDefaultNavMode": 4
      },
      "Admins": {
        "LayoutDefaultNavMode": 2,
        "AllowPreferenceOverride": false
      }
    }
  }
}
```

WeaponSkins' menus open in mouse mode until a player runs `!setnav`, and Admins' always in buttons mode. A player whose `!setnav` choice a plugin ignores is told which plugins keep their own. The console lists these plugins at start and when you change one, and open menus switch at once: `[CustomHUD] These plugins' menus open as Menus in config.jsonc sets: WeaponSkins in mouse mode until a player runs !setnav; Admins in buttons mode, whatever !setnav chose.`

- `Ranks` covers Ranks_WeaponStats, Ranks_CustomCombos and Ranks_Prestige too.
- A plugin set to `3` needs the number keys bound, which only `!setnav numbers` offers. A player who never ran it picks with `!1`–`!9` in chat — [Commands](Commands#numbers-mode).

---

## Remembering choices

| Setup | `!setnav` and `!hudscale` last |
|-------|--------------------------------|
| With [Cookies](https://github.com/SwiftlyS2-Plugins/Cookies) | Across restarts |
| Without Cookies | Until the server restarts |
| A player without a SteamID, as on a LAN server | Until they disconnect |

---

## Pages

In the keyboard modes a menu shows one page at a time. A page holds no more than:

- `MaxVisibleLines`, from `menus.jsonc` or `config.jsonc` as [`MenuConfig`](#starting-mode) says — default `5`, `1`–`32`, counted in lines, so a two-line row costs two
- The menu's own page size
- Six choices in `numbers` mode. A disabled row takes no number

On a menu whose input method is `chat`, CustomHUD draws SwiftlyS2's own window, so `!N` picks the row numbered `N`.

`mouse` mode scrolls instead, and pages only past the layout's rows: 24 in the mouse list.

With `"MenuConfig": "swiftlys2"` the console states the page size at start: `[CustomHUD] Menu pages hold up to 5 lines (MenuLayout.MaxVisibleLines in configs/menus/menus.jsonc).`

---

## Scale

`!hudscale <percent>` resizes a player's menus, snapped to the nearest step: `!hudscale 115` sets `110`. The steps are `80`, `90`, `100`, `110`, `125` and `150`.

---

## Hints

In the keyboard modes the list's footer shows the keys that work on the focused row; every other footer is a one-line hint. [`Hints`](Configuration#hints), a setting you add to `config.jsonc` yourself, replaces either with your own line:

```jsonc
{
  "CustomHUD": {
    "Hints": {
      "numbers": "1-6 pick · 7/8 page · 9 exit",
      "numbers.view": "9 exit"
    }
  }
}
```

`numbers` players see your line in every language, in place of the key legend.
