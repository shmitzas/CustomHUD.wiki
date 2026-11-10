# Navigation

Each player chooses how they move through menus with `!setnav`, and how large menus are with `!hudscale`. The keys for `buttons` mode, the starting mode and the page size come from SwiftlyS2's `configs/menus/menus.jsonc`.

---

## Modes

| Mode | Move | Select | Change a value | Close |
|------|------|--------|----------------|-------|
| `buttons` | **Shift** / **F** | **E** | **A** / **D** | **Tab** |
| `wasd` | **W** / **S** | **E** | **A** / **D** | **R** or **Tab** |
| `numbers` | — | **1**–**6** | — | **9** |
| `mouse` | — | Click | Click its track, or `‹` `›` | `<` back, `×` close |

- `buttons` keys are the binds in `menus.jsonc`, shown at SwiftlyS2's defaults. `wasd` uses those binds too for **A**, **D** and **Tab**.
- Moving past a page's last row opens the next page. In `numbers` mode **7** and **8** turn pages, and in `mouse` mode `‹` and `›` at the bottom.
- `wasd`: **W** and **S** also walk the player.
- `numbers`: the number keys must be bound — [Commands](Commands#numbers-mode). **Tab** does not close.
- `mouse`: a cursor shows while a menu is open. **Tab** does not close.
- Mouse and numbers input plays no menu sounds.
- A menu whose plugin removed its close key, such as MixScrims' team pick, cannot be closed in any mode.

---

## Starting mode

A player who has never run `!setnav` starts in the first of:

1. `Menus.InputMethod` in `menus.jsonc`: `buttons`, `wasd`, `numbers` or `mouse`. `chat` counts as `buttons`.
2. `DefaultNavMode` in CustomHUD's [`config.jsonc`](Configuration#customhud), default `"buttons"`.

With `Menus.InputMethod` set, the console confirms it at start: `[CustomHUD] Players who have not run !setnav navigate in mouse mode (Menus.InputMethod in configs/menus/menus.jsonc).` SwiftlyS2 itself ignores `wasd`, `numbers` and `mouse`.

### Example

```jsonc
{
  "CustomHUD": {
    "DefaultNavMode": "mouse"
  }
}
```

Players who have never run `!setnav` start in mouse mode, unless `menus.jsonc` sets `Menus.InputMethod`.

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

- `MenuLayout.MaxVisibleLines` in `menus.jsonc` — default `5`, `1`–`32`, counted in lines, so a two-line row costs two
- The menu's own page size
- Six choices in `numbers` mode. A disabled row takes no number

On a menu whose input method is `chat`, CustomHUD draws SwiftlyS2's own window, so `!N` picks the row numbered `N`.

`mouse` mode scrolls instead, and pages only past the layout's rows: 24 in the mouse list.

The console states the page size at start: `[CustomHUD] Menu pages hold up to 5 lines (MenuLayout.MaxVisibleLines in configs/menus/menus.jsonc).`

---

## Scale

`!hudscale <percent>` resizes a player's menus, snapped to the nearest step: `!hudscale 115` sets `110`. The steps, `80`, `90`, `100`, `110`, `125` and `150`, are `Classes.ScaleSteps` of the [`Default` layout](Layouts#profile-fields), or of the list while `Default` is `null`.

---

## Hints

In the keyboard modes the list's footer shows the keys that work on the focused row; every other footer is a one-line hint. [`Hints`](Configuration#hints) replaces either with your own line:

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
