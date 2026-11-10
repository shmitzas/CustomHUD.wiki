# Troubleshooting

CustomHUD's console lines start with `[CustomHUD]`. Warnings and errors always print; [`DetailedLogging`](Configuration#customhud) adds a line for every frame drawn, naming the menu id and layout.

---

## Startup

| Problem | Cause | Solution |
|---------|-------|----------|
| Every menu on the server fails to open | `menus.jsonc` selects `customhud.panorama`, but CustomHUD did not load | Fix CustomHUD's load error, or remove `Renderer` until it loads |
| Plugin does not load | SwiftlyS2 older than 1.5.0 | Update SwiftlyS2 |
| No `Renderer 'customhud.panorama' registered.` line | CustomHUD did not load | Check the server log for its load error |
| Config edits ignored | Edited the wrong copy | Config lives in `addons/swiftlys2/configs/plugins/CustomHUD/` |
| A setting change did nothing | `RendererId`, and turning `NativeText.Enabled` on, need a restart | Restart |
| `Menus.InputMethod "…" in configs/menus/menus.jsonc is not buttons, chat, wasd, numbers or mouse` | A typo in `Menus.InputMethod` | Fix it. Until then `DefaultNavMode` applies |

---

## Drawing

| Problem | Cause | Solution |
|---------|-------|----------|
| Menus still draw as centre-screen HTML | `menus.jsonc` does not select CustomHUD | Set `"Renderer": "customhud.panorama"` under `"Menus"` — [Installation](Installation#steps) |
| One plugin's menus still draw as centre-screen HTML | It uses the deprecated `Core.MenusAPI`, or its menu's own section in `menus.jsonc` names another renderer | Remove that section's `Renderer`. A `Core.MenusAPI` plugin stays as it is until it moves to `Core.Menu` |
| Nothing on screen, though `DetailedLogging` shows `applied slot=… menu=…` | The player lacks the Workshop addon, or a profile's `File` names a layout the addon does not have | Serve the addon with AddonsManager, and point `File` at a [shipped layout](Layouts#shipped-layouts) |
| `Render failed for <menu id>.`, and the menu does not draw | A profile's `RowSlots` is outside `1`–`256`, or another fault the error names | Fix the profile |
| Rows missing from a page | `RowSlots` is above the rows the layout has | Lower it — [Shipped layouts](Layouts#shipped-layouts) |
| Text in the wrong places, or a layout half empty | A profile's panel or variable names do not match its layout | Use the names the layout declares |
| A row draws blank; log: `… threw while rendering a row past core's window; drawn blank.` | That plugin's component threw | Report it to the plugin |
| Keyboard menus look classic; log: `config.jsonc sets "Default" (menu.vxml_c), so keyboard menus draw in it rather than the list.` | `Default` pins the classic list | Set `Default` to `null` |
| Mouse menus look classic; log: `config.jsonc sets "Mouse" (…), so mouse menus without a layout rule draw in it rather than the list.` | `Mouse` pins a layout | Set `Mouse` to `null` |
| `config.jsonc has a MouseOverrides section, which is no longer read.` | `MouseOverrides` is not a setting | Move your own rules to `MouseLayouts` and delete the section |

---

## Navigation

| Problem | Cause | Solution |
|---------|-------|----------|
| `!setnav` and `!hudscale` choices are forgotten after a restart | Cookies is not installed; the log says `Cookies was not found; player preferences are in-memory only.` | Install [Cookies](https://github.com/SwiftlyS2-Plugins/Cookies) |
| Choices forgotten with Cookies installed; log: `Cookies is loaded but its contract assembly is unavailable; restart the server.` | Cookies was added while the server ran | Restart the server |
| Choices last only until the player reconnects | The player has no SteamID, as on a LAN server | Expected |
| Number keys do nothing | The player is not in `numbers` mode, or the keys are unbound | `!setnav numbers`, then bind the keys — [Commands](Commands#numbers-mode) |
| **Tab** does not close the menu | `mouse` and `numbers` mode leave **Tab** alone | Click `×` or `<`, or press **9** |
| A menu cannot be closed | Its plugin removed the close key, as MixScrims' picks do | Expected |
| No menu sounds | Mouse and numbers input plays none | Expected |
| **W** and **S** walk the player while a menu is open | `wasd` mode does not freeze movement | Expected |
| A page holds fewer rows than expected | `MenuLayout.MaxVisibleLines` in `menus.jsonc` (default `5`), the menu's own page size, or six in `numbers` mode | Raise `MaxVisibleLines` — [Pages](Navigation#pages) |
| `Tab reached the menu router for player … although CustomHUD removed it this tick, so core closed their menu.` | SwiftlyS2 closed a mouse or numbers player's menu on **Tab** | Report it with your SwiftlyS2 version |

---

## Supported plugins

| Problem | Cause | Solution |
|---------|-------|----------|
| A supported plugin's menus draw as the list; log: `<Plugin> is loaded, but CustomHUD cannot read its API (…), so its menus draw plain.` | The plugin is older than [it needs to be](Supported-Plugins) | Update it |
| `'WeaponSkins.API' is published, but not as the WeaponSkins contract CustomHUD reads, so those menus draw plain.` | Another plugin publishes that key with its own API | Expected |
| `Drawing a <Plugin> page failed; it draws as a plain menu.` | That plugin's API threw while CustomHUD read it | Report it with both versions |
| A supported plugin is missing from the `Drawing <Plugin>'s menus from its API.` lines at start | The plugin is not installed, or failed to load | Check its own startup errors |
| WeaponSkins has no weapon-category tabs or pins | WeaponSkins older than 0.9.0 | Update it |
| Ranks' `Custom` rank icons show only a colour | The icon numbers are outside `0`–`18` and `26283401`–`26283500` | Expected — [Ranks](Supported-Plugins#ranks) |

---

## Native text

| Problem | Cause | Solution |
|---------|-------|----------|
| Nothing is captured | `NativeText.Enabled` was turned on without a restart, or no profile has `"Capture": true` | Restart, and set `Capture` on the kind's profile |
| A kind with its own profile is not captured | The profile lacks `"Capture": true`; it does not inherit from `Default` | Add `"Capture": true` — [Native Text Capture](Native-Text-Capture) |
| Chat lines vanish from chat | `Chat` captures chat, or `Default` captures every kind | Turn that `Capture` off |
| Centre-screen HTML is not captured | `SendCenterHTML` is not a text message | Expected |
| `Native text capture threw; passing the message through.` | A capture fault; the game showed the message instead | Report it |

---

## Panels

| Problem | Cause | Solution |
|---------|-------|----------|
| A plugin's panel never appears | The player is a bot or not yet authorised by Steam, or lacks the Workshop addon | Expected for bots; serve the addon to everyone |
| `Show` returns `false` | The panel name is not in `Panels`, or its `File` is empty | Fix it in [Panels](Configuration#panels) |

---

## Translations

| Problem | Cause | Solution |
|---------|-------|----------|
| Lithuanian never shows | CS2 has no Lithuanian client language | Set SwiftlyS2's `Language` to `lt` and `UsePlayerLanguage` to `false` — [Translations](Translations) |
| A translation edit did nothing | Translations load at start | Restart |
| Your translation edits are gone | An update replaced `resources/translations/` | Copy them back |
| A hint shows stray characters | A colour tag in a `customhud.hint` line | Remove it: hints are plain text |
