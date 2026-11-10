# Features

| Feature | What you get |
|---------|--------------|
| Drop-in renderer | Every `Core.Menu` menu on the server drawn as a CS2-styled Panorama HUD, with no change to any plugin — [Installation](Installation) |
| Designed pages | WeaponSkins, ShopCore, MapChooser, Ranks, VIPCore, Admins and MixScrims, with prices, votes, ranks and item art from each plugin — [Supported Plugins](Supported-Plugins) |
| The list | Every other plugin's menus, with switches, sliders, selectors and the keys that work on the focused row — [Supported Plugins](Supported-Plugins#every-other-plugin) |
| Four navigation modes | `buttons`, `wasd`, `numbers` or `mouse`, chosen by each player with `!setnav` — [Navigation](Navigation) |
| Menu scale | Each player resizes menus with `!hudscale` — [Navigation](Navigation#scale) |
| Remembered choices | Mode and scale kept across restarts with the Cookies plugin — [Navigation](Navigation#remembering-choices) |
| Views | Another design for any designed page — [Supported Plugins](Supported-Plugins#views) |
| Layouts | Per mode and per menu: the list, the classic list and tile grid, or your own — [Layouts](Layouts) |
| Native text capture | The game's centre text, alerts and other HUD text in CustomHUD's layouts — [Native Text Capture](Native-Text-Capture) |
| Panels API | Other plugins show a versus strip, a ready counter or a timeout banner — [API Reference](API-Reference#panels) |
| Menu directives | Plugins add icons, pills, meters and art to their rows, with no reference to CustomHUD — [API Reference](API-Reference#directives) |
| Translations | English, Lithuanian and partial Brazilian Portuguese, and a gold line of your own over any plugin's menus — [Translations](Translations) |
| Live config reload | Most settings apply on save — [Configuration](Configuration) |

---

## Not included

| | Instead |
|---|---|
| Menus built with the deprecated `Core.MenusAPI` | The game's centre-screen HTML, until the plugin moves to `Core.Menu` |
| `SendCenterHTML` messages | The game draws them as before |
| Menu sounds on mouse and numbers input | `buttons` mode |
