# Layouts

A layout is the Panorama file a menu draws in. Layouts ship in the CustomHUD Workshop addon on each player's game; `config.jsonc` (in `addons/swiftlys2/configs/plugins/CustomHUD/`) chooses one per menu and mode, and needs no entries for the shipped look.

- A layout the player's addon does not have draws nothing, and the server cannot tell.
- A profile you set is not merged with `Default`: a field you leave out takes the classic value in [Profile fields](#profile-fields).

---

## Which layout draws a menu

The first match wins.

| Mode | Order |
|------|-------|
| `mouse` | `MouseLayouts` → built-in rules → `Overrides` → `Mouse` → the mouse list |
| `wasd`, `buttons`, `numbers` | `Overrides` → `Wasd`, `Buttons` or `Numbers` → `Default` → the list |

- `MouseLayouts` and the built-in rules match an exact menu id first, then the longest `prefix.*`. `Overrides` match exact ids only.
- The built-in rules give `weaponskins.*` the WeaponSkins locker, and the other [supported plugins](Supported-Plugins) the page layout. They live in the plugin, so an update can improve them.
- A supported plugin's list carries its name and art. Setting `Default` replaces it too.

---

## Shipped layouts

| File | Draws | Used for |
|------|-------|----------|
| `menu_list.vxml_c` | The list | Keyboard modes |
| `menu_list_skins.vxml_c` | The list with sticker art | WeaponSkins, keyboard modes |
| `menu_list_mouse.vxml_c` | The list with a scrollbar and buttons | Mouse mode |
| `menu_locker.vxml_c` | The page layout: sidebar, tabs, chips and views | Supported plugins but WeaponSkins, mouse mode |
| `menu_skins_mouse.vxml_c` | The WeaponSkins locker | WeaponSkins, mouse mode |
| `menu.vxml_c` | The classic list | `"Default": {}` |
| `menu_mouse.vxml_c` | The classic tile grid | A `Mouse` profile — [The classic look](#the-classic-look) |
| `menu_teampick.vxml_c`, `menu_shop.vxml_c`, `menu_skins.vxml_c` | Variants of the classic list | An `Overrides` entry |
| `hud_text.vxml_c`, `hud_alert.vxml_c` | Captured HUD text | [Native Text Capture](Native-Text-Capture) |
| `panel_versus.vxml_c`, `panel_ready.vxml_c`, `panel_timeout.vxml_c` | Panels | [Panels](Configuration#panels) |

Rows per layout: the keyboard lists and the classic lists 20, the mouse list 24, the page layout 48, the tile grid 60, the WeaponSkins locker 128.

---

## The classic look

Every keyboard menu in the classic list:

```jsonc
{
  "CustomHUD": {
    "Default": {}
  }
}
```

Mouse menus that no rule matches in the classic tile grid:

```jsonc
{
  "CustomHUD": {
    "Mouse": {
      "File": "menu_mouse.vxml_c",
      "RowSlots": 60,
      "ShowAllRows": true,
      "Panels": {
        "Body": "grid"
      },
      "Row": {
        "PanelId": "tile_{0}",
        "LabelVar": "tile_{0}",
        "ValueVar": "tile_{0}_value",
        "KeyVar": null,
        "IconPanel": "tile_{0}_icon"
      },
      "Classes": {
        "RowCount": "hk-tiles-{0}"
      }
    }
  }
}
```

Supported plugins keep their pages in mouse mode: their built-in rules come first.

---

## Overrides

One menu in another layout, keyed by its exact id. An override applies in every keyboard mode, and in mouse mode to a menu no mouse rule matches.

```jsonc
{
  "CustomHUD": {
    "Overrides": {
      "mixscrims.team-pick": {
        "File": "menu_teampick.vxml_c",
        "RowSlots": 10
      },
      "shopcore.buy.items": {
        "File": "menu_shop.vxml_c"
      }
    }
  }
}
```

In the keyboard modes MixScrims' team pick draws in the team-pick variant, ten rows at a time, and ShopCore's item list in the shop variant. Mouse players keep both plugins' pages. [`DetailedLogging`](Configuration#customhud) logs each menu's id as it draws.

---

## MouseLayouts

Mouse-only rules, by exact id or `prefix.*`, winning over the built-in rules. A `weaponskins.*` rule replaces the WeaponSkins locker; a rule for another plugin changes its menus in mouse mode alone. Any profile works here, such as the tile grid above.

---

## Profile fields

A profile names a layout and the panels, variables and classes inside it. Pointing at a shipped layout needs only `File`, and `RowSlots` for fewer rows; the rest matters only for a layout of your own.

| Field | Default | Description |
|-------|---------|-------------|
| `File` | `"menu.vxml_c"` | Compiled layout, read from `LayoutRoot` unless it contains a `/`. Keep the `_c` |
| `RowSlots` | `20` | Rows to draw, `1`–`256`. More than the layout has loses the rest |
| `ShowAllRows` | `false` | Draw every row and scroll, instead of pages |
| `PageTiles` | `false` | With `ShowAllRows`, in mouse mode: page a longer list through a card at each end |
| `Panels` | Classic ids | Panels the renderer addresses: `Shell`, `Body`, `Title`, `Footer`, and the mouse buttons `Back`, `Previous`, `Next` and `Close` |
| `Variables` | Classic ids | Text variables for the title, footer and page counter |
| `Row` | `option_{0}` … | Row panel and variable names. `{0}` = row index |
| `Classes` | Classic classes | Classes set on rows and the shell, and `ScaleSteps`: `[80, 90, 100, 110, 125, 150]` |
| `Sidebar` | `null` | The root menu as a sidebar, mouse mode |
| `Tabs` | `null` | The second level as tabs, mouse mode |
| `Card` | `null` | An inspect card for `hero` pages |
| `Page` | `null` | Page-layout parts: eyebrow, chips, tabs, regions, views |
| `ColorIcons` | `{}` | Text colour → icon token |
| `BlankOnOpen` | `[]` | Variables cleared when the layout opens |

Every field, commented, is in [`CustomHudConfig.cs`](https://github.com/shmitzas/CustomHUD/blob/main/src/Config/CustomHudConfig.cs). A layout of your own also needs your own Workshop addon — [Building](Building#panorama-layouts).
