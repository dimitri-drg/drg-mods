# Team Cards

A replacement for the teammate list on the mission HUD with one compact card per player.

| Default | Armour bar and numbers on | Bottom row off |
| --- | --- | --- |
| ![Four cards with the default settings](images/default.png) | ![Four cards with the armour bar and the numbers](images/armour-numbers.png) | ![Four small cards: name and health bar](images/small.png) |


- **Download:** [TeamCards.pak](TeamCards.pak)
- **Version:** 2026-12-07, for game version 1.40 (Steam)
- **Client-side:** it only changes your own HUD. Other players need nothing.

## What a card shows

One card per player, in the order Driller, Gunner, Engineer, Scout, your own card included. Lobbies above four players get up to twelve cards, six per column.

- **Name** in the class colour. It is cut short when the row is full.
- **Rank** with the game's rank icon, and **ping** as `[38ms]` (none on the host's card).
- **Health bar**, always red. Optionally an **armour bar** above it and `current/max` numbers on the bars.
- **Perk icons:** the active perks and Second Chance. Bright = ready, half = cooling down, faint = used up. Whose perks you can see depends on who hosts: see [Whose perks you can see](#whose-perks-you-can-see).
- **Ammo** as a percentage.
- **Grenades** left, with the icon of the grenade type that player has equipped. The number turns amber at half or less and red at zero. The icon turns blue while one of that player's grenades is still out in the cave (a L.U.R.E., a proximity mine, a shredder swarm and so on).
- **Nitra and morkite** the player carries, each shown only while above zero.
- **Driller:** C4 charges left, with an orange marker while a charge is placed.
- **Gunner:** shield charges and the shield's state: green icon = ready, blue `OUT` = deployed, amber `RET` = returning, grey with seconds = recharging.
- **Host crown** left of the host's card, and a **Molly icon** left of the card of the player whose M.U.L.E. call is active.
- **Downed:** a see-through red block behind the card and `DOWN` on the bar.
- **Grabbed alarm:** a yellow block fading in and out behind the card while the player is held by a Cave Leech or carried off by a grabber.


The cards show in missions only, not on the Space Rig.

## Settings

With a hub mod installed, Team Cards has a **Settings** page in the hub's menu. A change applies at once, also in the middle of a mission, and is saved.

<img src="images/menu.png" alt="The Team Cards settings page" width="430">

| Setting | Default | Notes |
| --- | --- | --- |
| Armour shield bar | off | A blue shield bar above the health bar |
| Numbers on the bars | off | `current/max` on every bar shown |
| Rank | on | |
| Ping | on | |
| Perk icons | on | |
| Ammo % | on | |
| Grenades | on | Count, icon and the blue "out" highlight together |
| Nitra | on | |
| Morkite | on | |
| C4/Shield Count | on | |
| Grabbed alarm | on | The yellow block on a leeched or grabbed player |

The card's size follows the settings: small when the armour bar and the whole bottom row are off (name and health bar only), larger when the armour bar is on.

The settings page has been used in [Unified UI](https://mod.io/g/drg/m/unified-ui), [Mod Hub](https://mod.io/g/drg/m/mod-hub) and [Elytras Mod Manager](https://mod.io/g/drg/m/elytras-mod-manager).

Without a hub mod the cards still work, with the defaults or with what you saved earlier. The settings are stored in `FSD/Saved/SaveGames/TeamCards.sav` in the game's folder; delete that file to get the defaults back.


## Whose perks you can see

The game does not tell a client which perks its teammates have, so what the cards can show depends on who hosts and who runs what:

| You are | The cards show |
| --- | --- |
| The host, or playing solo | Everyone's perks, with their use |
| A client, and the host also runs Team Cards | Everyone's perks with their use, as the host's cards show them |
| A client, and you and the host both run [Dwarf Builds](https://github.com/byrodi/dwarf-builds-drg) | Which perks each teammate has, but not their use: the icons stay bright, except Iron Will, which goes faint once it has been used |
| A client, with neither | Your own perks. For teammates only Iron Will, from the moment it triggers |


Reports and suggestions are welcome. Please open an issue if something doesnt work as expected.
