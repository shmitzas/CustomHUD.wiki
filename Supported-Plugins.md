# Supported Plugins

CustomHUD draws these plugins' menus as designed pages, reading prices, votes, ranks and item art from the plugin itself. Every other plugin's menus draw as [the list](#every-other-plugin). The plugins need no changes and no setting.

| Plugin | Needs | Menus |
|--------|-------|-------|
| [WeaponSkins](https://github.com/samyycX/WeaponSkins) | 0.9.1 | `weaponskins.*` |
| [ShopCore](https://github.com/SwiftlyS2-Plugins/ShopCore) | 1.2.0 | `shopcore.*` |
| [MapChooser](https://github.com/SwiftlyS2-Plugins/MapChooser) | 1.6.0 | `mapchooser.*` |
| [Ranks](https://github.com/SwiftlyS2-Plugins/Ranks) | 1.5.0 | `ranks.*` |
| Ranks_WeaponStats | 1.1.4 | `weaponstats.*` |
| Ranks_CustomCombos | 1.1.4 | `customcombos.*` |
| Ranks_Prestige | 1.1.3 | `prestige.*` |
| [VIPCore](https://github.com/SwiftlyS2-Plugins/VIPCore) | 1.4.0 | `vipcore.*` |
| [Admins](https://github.com/SwiftlyS2-Plugins/Admins) | 1.0.1 | `admins.*` |

- An older plugin is unsupported. Its menus can draw as plain rows, without its figures and art, and the console names it unless it has no API at all — [Troubleshooting](Troubleshooting#supported-plugins).
- The designed pages are mouse mode's. The keyboard modes draw the same menus as the list, with the same figures and art, except that VIPCore's perks and ShopCore's rows without art of their own show a generic icon.

---

## WeaponSkins

![The WeaponSkins locker in mouse mode: the category mosaic, an AK-47 finish in the spotlight over its finishes, its properties card, then knives, gloves, music kits and pins](weaponskins.webp)

![WeaponSkins as the list in a keyboard mode: categories with their counts, a Glock-18's finishes and its properties, then sticker slots, graffiti, agents and gloves](weaponskins-sidemenu.webp)

A skin locker in CS2's own store look: the sections in a sidebar, Weapon Skins' categories as a mosaic of your own finishes with how many guns each holds and how many wear a finish, a tile per item with its art and rarity, and the finish a weapon wears or the agent you play in a spotlight over the list. Its **Properties** button opens the item's settings: for a weapon, an inspect card for name tag, wear, seed and StatTrak™, with its sticker and charm slots as tiles that open each slot. The item you have on is marked green.

From WeaponSkins 0.11.0, a spectator's `!ws` first asks which side's skins to set up, as two team cards like MixScrims' side choice; the locker then shows that side's loadout. Options WeaponSkins hides with `HideWhenDisabled` leave the sidebar, the card and the list.

---

## ShopCore

![ShopCore in mouse mode: category tabs over item cards with their prices, a category's sections as tiles, and a product page with the balance, Buy and Preview](shopcore.webp)

![ShopCore as the list in a keyboard mode: the shop, the inventory with each item's time left, the categories with their prices, and a product with its price, duration and type](shopcore-sidemenu.webp)

Category tabs, each category's sections as tiles, item cards with prices, and a product page with your balance and **Buy** and **Preview**. Owned, equipped and unaffordable items are marked. In the keyboard list, an item's page ends with **Preview** and **Buy** as keyed rows, dimmed for the refusals ShopCore's API can tell in advance.

A section's tile shows its art, how many items it holds, what its cheapest item left costs and how many you own; in **Inventory**, what runs out first.

---

## MapChooser

![MapChooser in mouse mode: the map grid to change, nominate or set the next map, the map cycle reordered with its arrows, the maps picked for a vote, then the vote with its countdown and a tally that moves as the vote changes](mapchooser.webp)

Map votes over each map's screenshot, with a tally that moves as votes land. MapChooser's map menu becomes the sidebar, holding voting, nominating and the admin pages. A map shows its screenshot when the [Workshop addon](Installation#requirements) has one, or a picture from [your own addon](Map-Pictures), and otherwise its prefix, such as `AWP`.

The map cycle lists the maps in order, marking the one on now and the one up next. Each row has **▲** and **▼** to move its map and a bin to remove it, which asks first.

---

## Ranks

![The Ranks pages in mouse mode: the CS Rating hero card over the rank road, stat tiles, weapon cards, the leaderboard podium and settings](ranks.webp)

![Ranks as the list in a keyboard mode: the rank ladder, your rank, statistics and a weapon's hit stats, settings, and the leaderboards with each player's CS Rating](ranks-sidemenu.webp)

Your rank on its ladder, stat tiles, weapon cards and a leaderboard podium, including the pages of Ranks_WeaponStats, Ranks_CustomCombos and Ranks_Prestige.

Ranks' `Custom` rank mode shows icons `0`–`18` and the set `skillgroup26283401`–`skillgroup26283500` (Workshop `3340561607`). Any other icon number shows the rank's colour without an icon.

---

## VIPCore

![VIPCore in mouse mode: the player's tier and expiry over a card per perk, the gun menu, the VIP users table, and Grant VIP's player, length and group pages](vipcore.webp)

![VIPCore as the list in a keyboard mode: the perks with their switches, the gun menu, VIP users, and Grant VIP's player, length and group pages](vipcore-sidemenu.webp)

Your membership over its perk cards, a gun loadout picker, and admin pages to manage and grant VIP. In a keyboard mode Perks lists each group you hold with its end date. Grant VIP takes a page per choice: the player, the group, the length, then where.

---

## Admins

![Admins in mouse mode: the player roster beside a player's sheet, a gag step by step, the bans and comms tables, and the server actions](admins.webp)

![Admins as the list in a keyboard mode: the admin menu, a player's actions, the control switches, mute lengths, punishments, history and sessions](admins-sidemenu.webp)

The players as a roster beside each one's sheet, a player's actions as tiles, a punishment step by step with the message the player will read, the bans and comms tables, and vote ballots.

---

## Every other plugin

![The list in mouse mode: another plugin's menus docked at the left, with a back arrow, a close button and Click to select along the bottom](list.webp)

Any other `Core.Menu` menu draws as the list, docked at the left: switches, sliders, selectors and submenus drawn as what they are, and, in a keyboard mode, a legend of the keys that work on the focused row.

- A line naming a plugin over its menus is one translation line away — [Translations](Translations#eyebrows).
- Designed pages for another plugin: open a [plugin menu support request](https://github.com/shmitzas/CustomHUD/issues/new?template=plugin-menu-support.yml).

---

## Views

Each designed page draws as a view. `PageViews`, a setting you add to [`config.jsonc`](Configuration#settings-you-add-yourself) yourself, picks another by menu id or `prefix.*`, winning over the built-in choice and the plugin's own:

```jsonc
{
  "CustomHUD": {
    "PageViews": {
      "mapchooser.eof-vote*": "maps-rows",
      "shopcore.buy.items": "shop-list"
    }
  }
}
```

The end-of-map vote draws as poll rows, and the shop's item list as a price list.

| Plugin | Views |
|--------|-------|
| WeaponSkins | `ws-categories`, `ws-agents`, `ws-knives`, `ws-gloves`; `mix-sides` for the side picker |
| ShopCore | `shop-categories`, `shop-grid`, `shop-list`, `shop-product`, `shop-inventory` |
| MapChooser | `maps-board`, `maps-rows`, `maps-pool`, `maps-rtv`, `maps-cycle` |
| Ranks | `ranks-rank`, `ranks-stats`, `ranks-weapons`, `ranks-board`, `ranks-settings` |
| VIPCore | `vip-perks`, `vip-options`, `vip-guns`, `vip-tiers`, `vip-users`, `vip-grant` |
| Admins | `admins-players`, `admins-player`, `admins-ban`, `admins-bans`, `admins-record`, `admins-votes`, `admins-staff` |
| Any page | `list` |
| The lists | `list`, `compact`, `ballot`, `ranks` |

`DetailedLogging` logs each menu's id as it draws: `[CustomHUD] applied slot=3 menu=shopcore.buy.items …`.
