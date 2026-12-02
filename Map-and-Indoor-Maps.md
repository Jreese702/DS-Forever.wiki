# Map and Indoor Maps

DS Forever has **two** maps:

| Map | Where | What it's for |
|---|---|---|
| **Home's map** | The small map on Home, and its full-screen view (tap it, or **D-pad Right**) | Getting around: your tracked quests, the quest arrow, NPCs you've seen, indoor maps. |
| **The Map room** | **Map** on the bottom bar (or the game's map key) | The game-style world map: browse zones, see quests and flight points, manage your quest list. |

---

## Home's map

![Home's full-screen map: a tracked quest with its objectives, the blue QuestieDB quest areas, a quest giver !, your arrow, + / − zoom, and the hint bar (A Focus, X Untrack, Y Show, L/R Zoom, B Back)](images/map-home-full.png)

### What it shows

- **Your tracked quests** as numbered bubbles. Their **quest areas** (from QuestieDB) show as soft shapes: filled for the focused quest, outlined for the others. The game's own quest point stays the arrow's target.
- **Quests ready to turn in** show a gold "?", tracked or not, on Home's small map too (since 1.0.44). Accepting or abandoning a quest updates the map at once.
- **Quest givers** ("!") from QuestieDB. Quests far below your level show dimmed; quests too high for you and holiday quests are hidden; repeatable quests are blue.
- **NPCs, with the game's own minimap icons**:

| Icon | NPC |
|---|---|
| Sack | Vendor |
| Anvil | Vendor who repairs |
| The game's own icons | Food & drink, reagent, poison and ammo vendors |
| Class icon + book badge | Your class trainers |
| Profession icon | Profession trainers |
| Green cross | Spirit healer |
| Tabard | Guild master, tabard designer |
| The game's icons | Mailbox, banker, auctioneer, flight master, innkeeper, stable master, battlemaster |
| Gold dot | Anything else |

- **Only NPCs you've actually seen in the game** are drawn: no "ghost" icons for NPCs that aren't there. An NPC counts as seen when you've targeted it or opened its window.
- **The quest arrow** (see below).

### The quest arrow

When your **focused quest** is off-screen or in another zone, an arrow sits **on the edge of the map** pointing at it.

- While you're a ghost, it turns into a **red arrow to your corpse**.
- If flying is clearly quicker (the flight takes at most 70% of the walking time, and the walk is at least 300 yd), it points to a flight master first, with a flight icon by the arrow and on the flight master. Flight paths and times are estimates.

### Focus a quest

On the full-screen map:

| Control | What it does |
|---|---|
| **D-pad Up / Down** | Select a tracked quest (the first press shows the cursor) |
| **A** | **Focus** it; on the focused quest, **Unfocus** |
| **X** | **Untrack** |
| **Y** | **Show** it on the map |
| **L / R** | Zoom out / in |
| **Select** | Open / close the filter (**Show**) |
| **D-pad Right** | Move to the buffs and debuffs; **Left** or **B** comes back |
| **B** | Close the filter, otherwise back to Home |
| **Left stick** | Walk your character; the map follows |

**Touch:** drag to pan, pinch to zoom, **+ / −** for manual zoom, **double-tap** to go back to automatic zoom (or show the whole zone), tap a quest to select and focus it.

**Custom pin** (since 1.0.45): on Home's map or in the Map room, **A** on an empty spot (or a long press there) sets a gold pin and focuses it; **A** on the pin clears it. It shows in the tracker under Polestar's row with its zone and distance (**A** focus / unfocus, **X** clear), the route and the top screen's compass lead to it while it is focused, and it clears itself when you get within 10 yards. One pin per character; a new one replaces it. Nothing is placed in the game.

![Home's small map in Goldshire with the focused quest card, buffs, NPC icons (mailbox, anvil, trainers, vendors) and the gold quest arrow on the bottom-left edge](images/map-rim-arrow.png)

### Filters

Press **Select** on the full-screen map, or tap the funnel. The **Show** grid lists each kind with its icon and how many are in this zone. It's touch only; **B**, **Select** or a tap outside closes it.

| Switch | Default |
|---|---|
| Vendor, Repair, Class trainer, Profession trainer | On |
| Bank, Auction house, Mailbox, Innkeeper, Flight master, Stable master | On |
| Tabard designer, Spirit healer, Guild master, Battlemaster | On |
| Rares | On |
| Trainer (the generic kind, not class or profession trainers) | Off |
| Reagents, Food & drink, Ammo, Poisons | Off |
| **Anvil**, **Forge** | **Off** |
| **Sparkles** | **Off** |

Your filter choices are remembered.

Herbs and ore: use the game's own minimap tracking (**Find Herbs** / **Find Minerals**). The game no longer lets add-ons read the minimap's nodes, so live dots are gone.

**The switch that changes game settings** (off unless you turn it on):

| Switch | What it does | When turned off |
|---|---|---|
| **Sparkles** | Turns on the game's soft-target highlights on nearby nodes and objects. | Your previous settings are restored. |

It's also restored when you log out.

### Minimap zoom

The small map's width is set in **Settings → Home → Map**: **Minimap zoom outdoors** (default 80 yd) and **Minimap zoom indoors** (default 60 yd). **+ / −** on Home step it too.

---

## SafePath

SafePath is a safe walking route to your focused quest, in every zone. It follows trails and roads, and goes round cliffs, deep water and dangerous camps.

- Turn it on with **Quest tracking** in **Settings → Home → Map**.
- The next two checkpoints show on the compass, and in the world if **World markers** is on. The map shows every checkpoint.
- Set how far it keeps clear of danger with **Avoid dangerous areas** in [Settings → QOL](Settings#qol).

The route data ships with DS Forever. It's our own computed data and contains no game files.

---

## Indoor maps

Inside buildings and dungeons, Home's map shows a **floor plan** instead of the outdoor map.

![Home's map inside the Lion's Pride Inn: the floor plan with the red main exit on the left, green stairs up, a blue stairs-down area at the right edge, NPC icons, and the quest arrow at the bottom-left edge](images/map-indoor.png)

| Colour | Means |
|---|---|
| **Red** | The main exit |
| **Green** | Stairs **up** |
| **Blue** | Stairs **down** |

- The map **switches floor** as you take the stairs.
- On the full-screen map, a column of **floor slabs** shows each storey (highest at the top) with a dot on yours. Tap a slab to stay on that floor; tap it again to go back to automatic. The slabs are on the full-screen map only; Home's small map shows the floor plan without them.
- Until a building's map is ready, you see the **outdoor map** there, with *No indoor map here yet*.
- **The capitals:** in Ironforge, the Undercity, Stormwind and Orgrimmar the indoor map shows the game's own indoor map art around you, set into the outdoor map around the city, with the built rooms on top; only gaps inside the city's own shape are dark. Zoomed out on the full-screen map the city's art still shows. Ironforge and the Undercity show it wherever you are in the city, even where the game doesn't count you as indoors; out of Ironforge's gates you get the outdoor map, and on the Ruins of Lordaeron the Ruins' own map, never the Undercity's.

### How they're built

Indoor maps are made **on your Thor**, from your own game files, in the background. Nothing is downloaded.

- **Nearest first:** buildings close to you are built first. Before your position is known, it starts with town buildings and inns, the smallest first, and leaves big dungeons for last.
- **On the start screen:** they build while you wait there (the **Indoor maps (optional)** row shows the bar). **Play** stops the build at once; it never holds up the game.
- **While the game runs** they don't build, unless you press **Build now** (Settings › Performance › Indoor maps › **During play**). Then they build only while you're idle: in the world, out of fights, not on a flight, standing still for 8 seconds, with enough free memory. A move, a fight, a loading screen or low memory pauses it (*Paused: moving*, *Paused: in a fight* …). **Stop**, or an app restart, ends it.
- **It gets out of your way.** It also pauses when the Thor is warm (or in battery saver), and when memory is low (it waits 60 seconds and tries again).
- **After you play:** minimize DS Forever or turn the screen off and they keep building until they're done. A quiet **Building indoor maps** notification shows the progress (for example *120/1853 ready*) and goes away when they're done, when DS Forever is back on screen or when a game starts. On Android 13 and newer it shows only if DS Forever may post notifications; the building goes on either way. **Settings → Performance → Indoor maps → Build in the background** Off stops it.
- **It keeps its work.** Close the app mid-build and it picks up where it left off. Finished buildings are never rebuilt. The Thor stays awake while a building is made (never while the game runs).
- **Game updates:** every unchanged building is back at once and only the changed ones are built again (*Updated for the new game build: N kept, M to rebuild*).
- **It finishes.** Once every building is built or can't be mapped it says *Finished: N maps, M places can't be mapped*. A building that fails on 3 runs counts as can't be mapped; it's tried again after a game update or when DS Forever's map builder changes. **Dungeons and raids** build last and aren't counted (*+ dungeons building*).
- Progress is on the start screen: **Indoor maps (optional): n / total ready**, with *paused (…)* or *n to retry* when that applies.

### How long it takes

- **Each finished building appears on your map within about a minute.**
- **The area around you always comes first**, so the places you're actually in get their maps early.
- **The whole world (about 1,850 buildings) builds gradually over your first few play sessions.** On a fast PC the same work takes about 40 minutes, so on the Thor it takes noticeably longer. It's also spread across sessions, because it doesn't build while the game runs (unless you press **Build now**) and pauses when the Thor gets warm.
- **You can play normally the whole time.**

### What to expect

- There are about **1,850** buildings. About **1,630** of them get a map.
- Some unusual buildings, and **7 very large dungeon sections**, can't be mapped for now: you'll see the outdoor map there.
- In the four capitals the game's own indoor art shows even where no floor plan is built (see above).
- The finished maps take about 90 MB.
- Indoor maps are **optional**. They never block Play.

---

## The Map room

The Map room is a seamless world map built from the game's own art, zooming from the world down to cities. **Settings → Home → Map → World map** picks **Show all** or **Explored only**.

It shows:

- every quest in your log (untracked ones dimmer), ready turn-ins, and quest givers you can take, with Filter tabs for each layer;
- docks, sea crossings, the Deeprun Tram, flight masters and your known flights;
- dungeon and raid entrances;
- your party and raid members in class colours.

**X** shows or hides quests, with a count per zone when zoomed out. **A** on a quest opens its panel.

![The Map room on Elwynn Forest: the breadcrumb at the top, the gold reticle over Goldshire, numbered quest markers, the quest panel on the right with "Ready for turn-in" quests, and the hint line A/X Change map, B Back, D-pad Quests](images/map-room.png)

### What you see

- The game's painted world map. Only areas you've explored are painted.
- It opens on your whole zone.
- A **breadcrumb** at the top (World › continent › zone). Each part has a drop-down of its neighbours.
- A **quest panel** on the right, grouped by zone with the zone you're viewing first. A tick on each row shows whether it's tracked. *Ready for turn-in* marks finished quests.
- Your coordinates at the bottom left.
- A **gold reticle** cursor, moved with the left stick. It slows over markers so they're easy to pick.

### On the map

| Control | What it does |
|---|---|
| **Left stick** | Move the reticle (your character doesn't walk while the room is open) |
| **A** | Open the zone or city under the reticle. On a quest marker: **track and focus** it. |
| **X** | Up one level. On a quest marker: **Track / Untrack**. |
| **Y** | A list of the neighbouring maps |
| **D-pad Right** | Into the quest panel |
| **L / R** | Zoom out / in (zone maps) |
| **Select** | The **Show:** filter |
| **B** | Home |

### In the quest panel

| Control | What it does |
|---|---|
| **D-pad Up / Down** | Move between rows |
| **D-pad Left** | Back to the map |
| **A** | Open / close a zone heading, or track + focus a quest |
| **X** | Track / Untrack |
| **Y** | Quest options: **Track Quest / Untrack Quest**, **Focus Quest / Stop Focusing**, **Share Quest**, **Abandon Quest** |
| **B** | Home |

**Abandon Quest** asks *Abandon "…"?* with **Yes** (A) and **No** (B).

### The Show: filter

| Layer | Default |
|---|---|
| Quest Objectives | On |
| Flight Points | On |
| Vendors and trainers (only those you've seen, same icons) | Off |
| Herbs | Off |
| Ore | Off |
| Rares | Off |
| QuestieDB guesses | Off |

### Touch

- Tap a breadcrumb to go there; tap its right end for the neighbours list.
- Tap the funnel for **Show:**.
- Tap a row's tick to track or untrack; tap a row to select it, and again to track + focus.
- Tap the map to move the reticle; tap the same spot again to act on it.
- Long-press a quest for its options.
