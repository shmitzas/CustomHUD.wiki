# Installation

## Requirements

- SwiftlyS2 1.5.0 or later
- [AddonsManager](https://github.com/SwiftlyS2-Plugins/AddonsManager), to give every player the [CustomHUD Workshop addon](https://steamcommunity.com/sharedfiles/filedetails/?id=3834965450), which holds the layouts
- Plugins that build their menus with `Core.Menu`. Menus from the deprecated `Core.MenusAPI` are not drawn
- Optional: [Cookies](https://github.com/SwiftlyS2-Plugins/Cookies), to remember each player's mode and scale across restarts

---

## Steps

1. Download `CustomHUD-v<version>.zip` from [Releases](https://github.com/shmitzas/CustomHUD/releases/latest) and unzip it into `addons/swiftlys2/plugins/`.
2. Add `"3834965450"` to `Main.Addons` in `addons/swiftlys2/configs/plugins/AddonsManager/config.jsonc`.
3. Restart the server and check the console for `[CustomHUD] Renderer 'customhud.panorama' registered.`
4. Select the renderer in `addons/swiftlys2/configs/menus/menus.jsonc`:

   ```jsonc
   {
     "Menus": {
       "Renderer": "customhud.panorama"
     }
   }
   ```

If CustomHUD fails to load while `menus.jsonc` selects it, every menu on the server fails to open — so check step 3 before step 4.

To try it on one plugin first, put `Renderer` in that menu's own section of `menus.jsonc` instead, as SwiftlyS2's `menus.example.jsonc` shows.

---

## Where things are

| What | Path |
|------|------|
| Plugin | `addons/swiftlys2/plugins/CustomHUD/` |
| Config | `addons/swiftlys2/configs/plugins/CustomHUD/config.jsonc`, created on first start |
| Renderer and keys, and by default the starting mode and page size | `addons/swiftlys2/configs/menus/menus.jsonc`, SwiftlyS2's |
| Translations | `addons/swiftlys2/plugins/CustomHUD/resources/translations/` |
| Panels API contract | `addons/swiftlys2/plugins/CustomHUD/resources/exports/CustomHUD.Contract.dll` |
| Layouts | The CustomHUD Workshop addon, on each player's game |

---

## Verify

| Check | Expect |
|-------|--------|
| Console at start | `[CustomHUD] Renderer 'customhud.panorama' registered.`, and with Cookies `[CustomHUD] Persisting player preferences through Cookies.` |
| Any plugin's menu | Drawn at the left of the screen, with its keys along the bottom |
| `!setnav mouse`, then a menu | A cursor, and the menu answers clicks |
| `!hudscale` | The six steps, `80` to `150` |
