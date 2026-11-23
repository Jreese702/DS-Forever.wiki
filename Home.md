# DS Forever

**DS Forever** turns the AYN Thor into a two-screen World of Warcraft handheld.

- The **top screen** runs **WoW Forever**, World of Warcraft: Forever on Android, or streamed from your PC.
- The **bottom screen** is a **companion** built for the controller: your map, quests, bags, character, spells and more, always one press away, while the game keeps running on top.

DS Forever is a fork of [jaredgei/wow-forever-android](https://github.com/jaredgei/wow-forever-android). It is one Android app: it starts the game *and* drives the bottom screen.

![DS Forever on the AYN Thor: the game on the top screen, Home with the action buttons, the quest card and the map on the bottom](images/home-hero.png)

---

## Features at a glance

| Area | What you get |
|---|---|
| **Setup** | A guided first start on both screens. **Install directly** with no PC, or choose a game folder you already have. Each step shows the time left. |
| **Local or Streaming** | Run the game on the Thor, or stream it from your Windows PC. See [Streaming](Streaming). |
| **Menu and Shortcuts** | Auto login, login changes, reports, controller options and home-screen icons. See [Start Screen and Menu](Start-Screen-and-Menu). |
| **Sign-in** | Save your Battle.net login once (encrypted on the device). The game signs you in by itself. If a sign-in is refused, the bottom offers **Update login** or **Keyboard**. |
| **Art from your own game** | DS Forever builds its icons and maps from **your own** game files on the device. Nothing of Blizzard's ships in the app. |
| **Home** | The bottom screen's main page, with the map, your focused quest and quick actions. Rearrange it per character in [Edit Home](Getting-Around#edit-home). |
| **Rooms** | Map, Quests, Spellbook, Talents, Professions, Group Finder, Character (with your PvP rank), Bags, Controller, Social, Calendar and Settings on the bottom bar, plus Chat one press away. The game's NPC windows (vendors, quests, trainers, loot…) appear on the bottom screen too. |
| **Controller first** | A gold box cursor, a D-pad toolbar (chat / wheel / map / Home), fight spells on A / X / Y and the D-pad, and ZL / ZR layers. Touch works everywhere too. See [Controller and Combat](Controller-and-Combat). |
| **Wheels** | The pause wheel (Start on Home), a consumables wheel (food, potions, Hearthstone) and a Spell Radial you can put on any button. See [Radials](Radials). |
| **Map** | A seamless world map from the game's own art, SafePath routes to your quest, your party, travel routes, and the game's icons for NPCs you have actually seen. A quest arrow and quest areas. See [Map and Indoor Maps](Map-and-Indoor-Maps). |
| **Indoor maps** | Built on the device in the background, nearest buildings first. They show floors, exits and stairs. They are optional and never block Play. |
| **QuestieDB** | Quest givers and quest areas come from QuestieDB. It is downloaded from its own GitHub releases, never bundled, and it is optional. |
| **Leave no trace** | The controller layer is an overlay: no macros, no saved key bindings, no game-setting changes unless you switch a feature on. Your PC setup stays as you left it. See [Privacy and Data](Privacy-and-Data). |
| **Updates** | DS Forever checks its own GitHub releases at start-up and never blocks Play. Updates are verified before Android installs them. See [Updating](Updating). |

---

## Tested device

| Device | Status |
|---|---|
| **AYN Thor** (dual screen) | Tested. This is the only device DS Forever is built and tested for. |

Other devices are **not** tested. The companion is laid out for the Thor's second screen, so it is unlikely to be useful on a single-screen phone.

---

## Start here

1. [Install Guide](Install-Guide): from a clean Thor to your first session.
   [What's New](Whats-New): every feature since 1.0.3.
2. [Getting Around](Getting-Around): the two screens, Home, the bottom bar and the gold cursor.
3. [Controller and Combat](Controller-and-Combat): what every button does in and out of a fight.
4. [FAQ and Known Limits](FAQ-and-Known-Limits) and [Troubleshooting](Troubleshooting) if something looks off.

---

## Credits

DS Forever stands on other people's work:

| Project | Role | Licence |
|---|---|---|
| **WoW Forever for Android** by **jaredgei** and **buns4** | The game launcher this app is forked from: the Wine container, the ARM64 client download, the game updater and native sign-in. | GPL-3.0 |
| **[GameNative](https://github.com/utkarshdalal/GameNative)** by Utkarsh Dalal and contributors | The Android app base, the container management and the X server that WoW Forever builds on. | GPL-3.0 |
| **[CascLib](https://github.com/ladislav-zezula/CascLib)** by Ladislav Zezula | Reads your game's files on the device, to build the art and the indoor maps. | MIT |
| **[Recast](https://github.com/recastnavigation/recastnavigation)** | Works out the walkable floors used for the indoor maps. | zlib |
| **[QuestieDB](https://github.com/Questie/QuestieDB)** by the Questie team | Quest givers, quest areas and objective spots. Downloaded at setup, **never bundled**. | GPL-3.0 |
| Wine / Proton, DXVK, Mesa Turnip and the WoW Forever community runtime builds | Run the Windows ARM64 game client on the Thor's GPU. | Their own licences (see `THIRD_PARTY_NOTICES` in the source) |

DS Forever is built on **WoW Forever by jaredgei (buns4)**: <https://github.com/jaredgei/wow-forever-android>. Thank you!

---

## Disclaimer

DS Forever is an **unofficial** fan project. It is **not affiliated with, endorsed by or supported by Blizzard Entertainment**. World of Warcraft and Battle.net are trademarks of Blizzard Entertainment, Inc.

- You need your own Battle.net account with access to WoW Forever. The game comes from Blizzard's public servers or your own copy.
- DS Forever contains **no** Blizzard game files, art or data. Everything it shows from the game is built on your device from your game files.
- Please don't contact Blizzard support about DS Forever.

---

## Licence and source

DS Forever is free software under the **GNU General Public License v3.0** (GPL-3.0), the same licence as WoW Forever and GameNative.

- Source code: <https://github.com/Jreese702/DS-Forever>
- Releases: <https://github.com/Jreese702/DS-Forever/releases>
- Upstream: <https://github.com/jaredgei/wow-forever-android>

