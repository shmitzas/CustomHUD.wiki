# Features

| Feature | What you get |
|---------|--------------|
| Drop-in renderer | Every `Core.Menu` menu on the server drawn as a CS2-styled Panorama HUD, with no change to any plugin — [Installation](Installation) |
| Designed pages | WeaponSkins, ShopCore, MapChooser, Ranks, VIPCore, Admins and MixScrims, with prices, votes, ranks and item art from each plugin — [Supported Plugins](Supported-Plugins) |
| The list | Every other plugin's menus, with switches, sliders, selectors and the keys that work on the focused row — [Supported Plugins](Supported-Plugins#every-other-plugin) |
| Four navigation modes | `buttons`, `wasd`, `numbers` or `mouse`, chosen by each player with `!setnav`, and a mode of their own for a supported plugin's menus if you set one — [Navigation](Navigation) |
| Menu scale | Each player resizes menus with `!hudscale` — [Navigation](Navigation#scale) |
| Remembered choices | Mode and scale kept across restarts with the Cookies plugin — [Navigation](Navigation#remembering-choices) |
| Views | Another design for any designed page — [Supported Plugins](Supported-Plugins#views) |
| Two designs | CS2's own store look in the `_v2` layouts, or the first, orange-accented designs, picked for each plugin — [Layouts](Layouts#designs) |
| Layouts by name | For each plugin, mouse and keyboard players apart: designed pages, the list, the classic look, or your own — [Layouts](Layouts) |
| Native text capture | The game's centre text, alerts and other HUD text in CustomHUD's layouts |
| Panels API | Other plugins show a versus strip, a ready counter or a timeout banner — [API Reference](API-Reference#panels) |
| Menu directives | Plugins add icons, pills, meters and art to their rows, with no reference to CustomHUD — [API Reference](API-Reference#directives) |
| Translations | English, Lithuanian and partial Brazilian Portuguese, and a line of your own naming any plugin over its menus — [Translations](Translations) |
| Live config reload | Every setting but `RendererId` applies on save, and one CustomHUD cannot use is logged — [Configuration](Configuration) |

---

## Not included

| | Instead |
|---|---|
| Menus built with the deprecated `Core.MenusAPI` | The game's centre-screen HTML, until the plugin moves to `Core.Menu` |
| `SendCenterHTML` messages | The game draws them as before |
| Menu sounds on mouse and numbers input, and on **W**, **S** and **R** in `wasd` mode | `buttons` mode |
