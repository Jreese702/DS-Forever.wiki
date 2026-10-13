# FAQ and Known Limits

## FAQ

**Is DS Forever official?**
No. It's an unofficial fan project, not affiliated with or endorsed by Blizzard Entertainment.

**Which devices does it work on?**
The **AYN Thor** only. It's built around the Thor's second screen, and no other device has been tested.

**Do I need a PC?**
Only once, to copy the WoW Forever game files (`.build.info` and `Data`) to the Thor. Game updates download on the Thor itself.

**Does DS Forever include any Blizzard files or art?**
No. Every icon, map and picture in the companion is built **on your Thor from your own game files**. QuestieDB is downloaded from its own project, not bundled.

**Will it change my character's setup on my PC?**
No. The controller layer is an overlay: no macros, no saved key bindings, no game-setting changes unless you switch on a map feature that needs one (Auto-switch, Sparkles), and your bars change only when you place a spell yourself. Old DS macros from test builds are removed quietly; your own macros are never touched. See [Privacy and Data](Privacy-and-Data).

**Is my password safe?**
It's encrypted with a key in Android's secure Keystore, stays on the Thor, is never shown or logged, and is never typed into the game. The game reads it from a private file that's deleted 20 seconds after the game reads it (5 minutes at most). See [Privacy and Data](Privacy-and-Data#your-battlenet-login).

**Can I play without saving my login?**
Yes. Press **Play without** at setup, then type it on the game's login screen (press **Keyboard** on the bottom screen for the Android keyboard on the top screen).

**Can I use touch instead of the controller?**
Yes, everywhere. Some extras are touch-only: Bags' clean view, the map's Show filter on Home, and dragging raid members between groups.

**Why does the map show only some vendors and trainers?**
It shows only NPCs you've actually seen, so there are no icons for NPCs that aren't really there.

**What happens to my settings if the game crashes or Android closes it?**
They're kept. DS Forever backs them up in `Documents/DS Forever/settings/` and restores them before the next start.

**Does it work offline?**
WoW Forever is an online game, so you need a connection to play. DS Forever's own update and QuestieDB checks are simply skipped offline.

**How long do the indoor maps take?**
The buildings around you come first, and each finished building appears on your map within about a minute. The whole world (about 1,850 buildings) builds gradually over your first few play sessions, and you can play normally meanwhile. See [How long it takes](Map-and-Indoor-Maps#how-long-it-takes).

**How do I update?**
DS Forever tells you on the top screen and offers **Update** on the bottom screen. See [Updating](Updating).

**Can I keep the WoW Forever app installed too?**
Yes. DS Forever includes the WoW Forever launcher, so you don't need the separate app, but both can be installed side by side: they're separate apps with their own private data. They **share the game folder**, though: DS Forever writes its add-ons, a few `Config.wtf` settings and `.flavor.info` there, and before each start it deletes any `login.txt` left in that folder (DS Forever's own login file is never there). So don't run both at once, and expect a login file the other app left behind to be removed when you start DS Forever.

**How do I quit the game properly?**
Use the game's own **Exit Game**: press **Start** on Home for the pause wheel → **Game Menu** → **Exit Game**. This saves your settings to the game straight away. If you just close the app instead, DS Forever's backup brings your settings back next time anyway.

---

## Known limits in 1.0.0

### Device and game

- **AYN Thor only.**
- Some settings in the game's `Config.wtf` are set by the WoW Forever launcher for this device (for example the D3D11 renderer and controller mode).
- **English only.** DS Forever is tested with the English game only. When it creates a new `Config.wtf`, the launcher sets the text and audio language to English (enUS); it never overwrites an existing `Config.wtf`. Most of DS Forever reads IDs and the game's own text, but in other languages NPCs may show generic icons on the map and the herb / ore finder may not work.

### Sign-in

- A wrong password and Blizzard's security check look the same to DS Forever, so both show **Sign-in didn't work**.
- Captchas and slow-downs after many wrong tries are Blizzard's; wait, or sign in on the desktop.
- Only plain keyboard characters can be used in the saved login.

### Indoor maps

- About 1,630 of about 1,850 buildings get a map. Some unusual buildings and 7 very large dungeon sections are skipped for now; the outdoor map shows there.
- The capital cities are not fully covered yet.
- They build in the background on the Thor, so it takes several play sessions to finish them all.

### Rooms

- **Character** is look-only: you can't equip gear sets or tick reputation / currency boxes there.
- **Bags** has no bank view, and rare-or-better items can't be destroyed with the controller.
- **Calendar**: you can answer invitations, but not create or edit events.
- **Group Finder**: you can't type a listing description, so categories that need one must be listed in the game.
- **Social**: WoW Forever only adds friends by BattleTag, so *Add Friend* by character often isn't available.
- **Chat**: plain characters only, up to 255 per message.
- **Professions**: reopening the window can trigger a game Lua error (`SmartNavigation.lua`); it's the game's bug.
- **Pause wheel**: some slices (Legacy, Shop, Minimap Settings, Collections, Clock) are greyed as *Coming later*.

### Controller

- The game keeps some buttons for itself: on the plain layer, A / B / X / Y are the game's out of combat, and ZR can't take Jump / Interact / Auto Run / Walk.
- A / B / X / Y and button combinations can't be used for Bags' item binds.
- Setup changes are locked during fights.
