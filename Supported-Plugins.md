# Supported Plugins

CustomHUD draws these plugins' menus as designed pages, reading prices, votes, ranks and item art from the plugin itself. Every other plugin's menus draw as [the list](#every-other-plugin). The plugins need no changes and no setting.

| Plugin | Needs | Menus |
|--------|-------|-------|
| [WeaponSkins](https://github.com/samyycX/WeaponSkins) | 0.7.0 | `weaponskins.*` |
| [ShopCore](https://github.com/SwiftlyS2-Plugins/ShopCore) | 1.1.9 | `shopcore.*` |
| [MapChooser](https://github.com/SwiftlyS2-Plugins/MapChooser) | 1.6.0 | `mapchooser.*` |
| [Ranks](https://github.com/SwiftlyS2-Plugins/Ranks) | 1.0.5 | `ranks.*` |
| Ranks_WeaponStats | Any | `weaponstats.*` |
| Ranks_CustomCombos | 1.0.2 | `customcombos.*` |
| Ranks_Prestige | 1.0.1 | `prestige.*` |
| [VIPCore](https://github.com/SwiftlyS2-Plugins/VIPCore) | 1.2.0 | `vipcore.*` |
| [Admins](https://github.com/SwiftlyS2-Plugins/Admins) | 2.0.0 | `admins.*` |
| [MixScrims](https://github.com/shmitzas/MixScrims) | 1.13.0 | `mixscrims.*` |

- A plugin older than this draws its menus as plain rows, without its figures and art, and the console names it unless it has no API at all — [Troubleshooting](Troubleshooting#supported-plugins).
- The designed pages are mouse mode's. The keyboard modes draw the same menus as the list, with the same figures and art, except that VIPCore's perks and ShopCore's rows without art of their own show a generic icon, and MixScrims' menus there leave out who called a vote and whom a kick is about, the team draft's pick order, rosters and **Your pick** card (a line per team gives its size), and the `!mix` panel's match phases.

---

## WeaponSkins

![The WeaponSkins locker in mouse mode: a category sidebar beside a grid of weapon cards](weaponskins.webp)

A skin locker in CS2's own store look: the sections in a sidebar, Weapon Skins' categories as a mosaic of your own finishes with how many guns each holds and how many wear a finish, a tile per item with its art and rarity, and the finish a weapon wears or the agent you play in a spotlight over the list. Its **Properties** button opens the item's settings: for a weapon, an inspect card for name tag, wear, seed and StatTrak™, with its sticker and charm slots as tiles that open each slot. The item you have on is marked green.

Weapon categories as tabs and pins need WeaponSkins 0.9.0.

---

## ShopCore

![ShopCore in mouse mode: category tabs over an item card with its price, and the credits balance](shopcore.webp)

Category tabs, each category's sections as tiles, item cards with prices, and a product page with your balance and **Buy** and **Preview**. Owned, equipped and unaffordable items are marked.

A section's tile shows its art, how many items it holds, what its cheapest item left costs and how many you own; in **Inventory**, what runs out first. These need ShopCore 1.2.0; an older ShopCore's tiles show the item count alone.

---

## MapChooser

![A MapChooser map vote in mouse mode: six map screenshots, each with its vote count](mapchooser.webp)

Map votes over each map's screenshot, with a tally that moves as votes land. MapChooser's map menu becomes the sidebar, holding voting, nominating and the admin pages. Stock maps show their screenshot; any other map shows its prefix, such as `AWP`.

The map cycle lists the maps in order, marking the one on now and the one up next. Each row has **▲** and **▼** to move its map and a bin to remove it, which asks first.

---

## Ranks

![The Ranks page in mouse mode: the CS Rating hero card over the rank road](ranks.webp)

Your rank on its ladder, stat tiles, weapon cards and a leaderboard podium, including the pages of Ranks_WeaponStats, Ranks_CustomCombos and Ranks_Prestige.

Ranks' `Custom` rank mode shows icons `0`–`18` and the set `skillgroup26283401`–`skillgroup26283500` (Workshop `3340561607`). Any other icon number shows the rank's colour without an icon.

---

## VIPCore

![The VIPCore perks page in mouse mode: the player's tier and expiry over a card per perk](vipcore.webp)

Your membership over its perk cards, a gun loadout picker, and admin pages to manage and grant VIP. In a keyboard mode Perks lists each group you hold with its end date. From VIPCore 1.4.0, Grant VIP takes a page per choice: the player, the group, the length, then where.

---

## Admins

The players as a roster beside each one's sheet, a player's actions as tiles, a punishment step by step with the message the player will read, the bans and comms tables, and vote ballots.

---

## MixScrims

The map vote as MapChooser's, with each map's share; the captain picker with both captain slots as cards over the players; the team draft with the pick order, both rosters, the players left and the pick clock; the knife round's side choice; the mid-round votes with who called them; and the `!mix` admin panel, the match's phases beside its switches, with its Change map and Map pool pages as MapChooser's map cards. With Ranks, players show their K/D and headshot rate, and their CS Rating in Ranks' Premier rank mode. Its centre-screen messages stay as the game draws them.

---

## Every other plugin

![The list in keyboard mode: a numbered menu with a key legend along the bottom](list.webp)

Any other `Core.Menu` menu draws as the list, docked at the left: switches, sliders, selectors and submenus drawn as what they are, and a legend of the keys that work on the focused row.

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
| WeaponSkins | `ws-categories`, `ws-agents`, `ws-knives`, `ws-gloves` |
| ShopCore | `shop-categories`, `shop-grid`, `shop-list`, `shop-product`, `shop-inventory` |
| MapChooser | `maps-board`, `maps-rows`, `maps-pool`, `maps-rtv`, `maps-cycle` |
| Ranks | `ranks-rank`, `ranks-stats`, `ranks-weapons`, `ranks-board`, `ranks-settings` |
| VIPCore | `vip-perks`, `vip-options`, `vip-guns`, `vip-tiers`, `vip-users`, `vip-grant` |
| Admins | `admins-players`, `admins-player`, `admins-ban`, `admins-bans`, `admins-record`, `admins-votes`, `admins-staff` |
| MixScrims | `mix-captains`, `mix-draft`, `mix-sides`, `mix-ballot`, `mix-control` |
| Any page | `list` |
| The lists | `list`, `compact`, `ballot`, `ranks` |

`DetailedLogging` logs each menu's id as it draws: `[CustomHUD] applied slot=3 menu=shopcore.buy.items …`.
