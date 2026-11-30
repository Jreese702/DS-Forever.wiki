# Controller and Combat

WoW Forever has its own controller mode. DS Forever adds a layer on top: a **D-pad toolbar** for the companion, **fight spells** on A / X / Y and the D-pad, a **Spell Radial**, and a room to set it all up. Everything is an overlay, so your normal key bindings, macros and bars are left alone (see [Privacy and Data](Privacy-and-Data#leave-no-trace-your-character-stays-as-you-left-it)).

---

## The buttons

| Button | Out of combat | In a fight |
|---|---|---|
| **Left stick** | Move | Move |
| **Right stick** | Camera | Camera |
| **D-pad** | The **DS toolbar** (if on): Left Chat, Up consumables wheel, Right map, Down bar cursor | Your **In combat** spells; directions without one keep their DS action |
| **A** | Jump (the game's) | Your fight spell for A |
| **X** | Interact (the game's) | Your fight spell for X |
| **Y** | Inspect (the game's) | Your fight spell for Y |
| **B** | Back (the game's) | Gives A / X / Y and the D-pad back to the game |
| **ZL / ZR** | Hold for your controller bar layers | Same |
| **L / R** | The game's own use | Same |
| **Start** | The [pause wheel](Radials#pause-wheel) | Same (it opens in fights too) |
| **Select** | The bottom bar's cursor | Same |

On the plain layer (no triggers held), the game's own defaults are: **A** Jump, **X** Interact, **Y** Target, **B** Back.

---

## The DS toolbar (the plain D-pad)

With the **DS WoW toolbar** on, the plain D-pad drives the companion:

| D-pad | Opens |
|---|---|
| **Left** | The [Chat](Chat) room |
| **Up** | The [consumables wheel](Radials#consumables-wheel) |
| **Right** | Home's full-screen map |
| **Down** | The bar cursor, on the Home swirl: pick a room, **A** opens it |

The first time a character enters the world, the bottom asks **"Keep the DS WoW toolbar on your D-pad?"** **Yes** keeps it; **No** gives the plain D-pad back to the game. It's remembered per character, and you can change it any time: **Controller → Out of combat** tab, or **Settings → Bottom screen → DS WoW toolbar**.

With the toolbar **off**, the plain D-pad is the game's own again (set it on the **Out of combat** tab). Start still opens the [pause wheel](Radials#pause-wheel).

!["Keep the DS WoW toolbar on your D-pad?": Left Chat, Right Map, Up the radial, Down the Home bar, works in fights too; Yes / No](images/dpad-toolbar-prompt.png)

---

## Fights

### When does a fight start?

A fight starts the moment you **start attacking** (or auto-shot / wand) **or** the game puts you **in combat**, whichever comes first. At that moment:

- **A / X / Y** switch to your fight spells, and
- the **D-pad** switches to your **In combat** spells, at the same time.

### Fight spells on the D-pad

In a fight, each D-pad direction uses this order:

1. your **In combat** spell for that direction, if you set one;
2. otherwise the **DS toolbar** action (if the toolbar is on);
3. otherwise the game's own D-pad.

So a direction you leave empty keeps opening chat, the map and so on, even mid-fight.

### B in a fight

Pressing **B** in a fight hands **A / X / Y and the D-pad** back to their normal actions (Jump / Interact / Inspect, and the toolbar). Start attacking again (for example **X** on a hostile target) and the fight spells come straight back.

### Top screen in fights

With **Combat bars** on **Top screen** (the fight pencil on [Edit Home](Getting-Around#edit-home)'s In combat and Party mode tabs), your controller bars slide up to the top screen when a fight starts. There they have the bottom bars' size, shape and L / R plates (the plates and the ZL / ZR chips a quarter smaller since 1.0.41), and slide up together with them. **B** slides them back down to the bottom screen mid-fight.

- **Cast bar: Bottom screen** (the default): the cast bar and swing timer show in a strip across the top of the bottom screen.
- **Cast bar: Top screen**: DS Forever's own cast bar shows right above your HUD on the top screen for the fight, in the game's casting bar look with the spell's name under it, and the swing timer just above it (with **Swing timer** on). Casts out of a fight (Disenchant, opening, the Hearthstone) stay on the bottom screen.
- The game's own casting bar doesn't come up in fights; it follows **Settings › Top screen › Game windows › Cast bar**.
- In **Party mode** the HUD and the party rows move to the middle of the top screen, with the controller bars either side.

### Rooms during a fight

- A room that's open when a fight starts **keeps the controller**. The screen flashes red and keeps a faint red edge so you know.
- **B** (or a tap on the red Home disc) takes you to Home, where your buttons fight.
- When the fight ends, you stay where you are.
- Changes to your setup are locked in fights: you'll see *Not while in combat*.

### ZL / ZR layers

Holding **ZL**, **ZR** or **both** switches A / B / X / Y and the D-pad to your game controller bars (four sets in all: plain, ZL, ZR, ZL + ZR). Inside a room, ZL / ZR + A / X / Y belong to the room.

The game's own Gamepad settings **Stance Bar** and **Possess Bar** can put your stance bar or your pet bar on one of these layers; DS Forever follows them, and a short note on Home says when they do. It reads the controller again when it connects or its settings change (after the fight, if you're in one).

A slot where an **In combat** spell or a DS Forever command sits over one of your own macros is marked *over your macro* on Home and in the Controller room. In a fight the In combat spell wins.

---

## The Controller room

The **Controller** room on the bottom bar is where you set all this up. It has four tabs, one per situation: **Out of combat**, **In combat**, **Party mode** and **Spell radial**. It opens on Out of combat. Switch tabs with **L / R** or the D-pad on the tab row.

Each tab shows its switches as a row of chips, then the controller, then that situation's [tap-to-cast bar](#the-tap-to-cast-bar). One cursor walks all three: **Down** off the controller's bottom row reaches the bar's slot under it.

![The Controller room on WoW Defaults: the ZL / ZR / ZL+ZR layer plates, the D-pad and face buttons, and Earthbind Totem chosen (Left, out of combat) with its In combat spell Healing Wave, X Move and A Change](images/room-controller.png)

### Out of combat

Your game controller bars, layer by layer. The **DS WoW toolbar** switch is its chip.

1. Pick a layer: **ZL**, **ZR** or **ZL + ZR** (pick the lit one again for the plain layer). Holding a real trigger also shows that layer.
2. Each layer has eight buttons: the four D-pad directions and A / B / X / Y. On the plain layer, A / B / X / Y are the game's own and can't be changed.
3. Press **A — Bind** to put something on the button; on a filled one also **X — Move** (then **A — Place** or **Swap**, **B — Cancel**) and **Y — Bind hold** ([hold to cast](#hold-to-cast)). The button's pane shows two rows: **Press** (what it casts on this tab) and **Hold** (its hold spell).
4. The chooser has five tabs: **Spells**, **General**, **Professions**, **Extra** and **Macros**. Spells, General, Professions and Macros are icon grids; the highlighted thing's name shows above the tabs. **Extra** folds into categories (open one with **A** or a tap): **Commands** (the game's commands such as targeting, Start Attack, Dismount and pet commands), **DS Forever** (**Spell Radial**, **Consumables Radial**, **Open Map**, **Open Chat**, **Home Bar**), **Controller** actions (Jump, Interact With Target, Auto Run, Walk / Run), **Mounts** and **Items**. **Macros** lists your own saved macros.
5. **Clear this button** is at the foot of the list.

Rules:

- Jump / Interact / Auto Run / Walk go only on a plain D-pad direction (with the toolbar off) or a ZL button. The game keeps ZR to itself.
- While the DS toolbar is on, the plain D-pad is the toolbar's: hold a trigger, or turn the toolbar off.
- Placing a spell here is the one time DS Forever writes to your bars, because **you** chose it.

### In combat

The spells your buttons cast **in a fight**. It starts **empty**: DS Forever never suggests spells.

![The Controller room's In combat tab: the Combat controls and Start attack on cast switches, the layer plates, and D-pad Left chosen with Healing Wave "In combat" and Earthbind Totem "Otherwise", with X Move and A Change combat spell](images/controller-in-combat.png)

1. Pick a layer and a button. **Any** button can take a fight spell here, including the plain A / X / Y.
2. **A — Bind combat spell** and choose a spell. For a plain A / X / Y it confirms, for example: *In a fight, A will cast Frostbolt instead of Jump. Out of combat it stays Jump.*
3. The button's **Press** row shows its In combat spell, and the controller marks the slot with swords.

Three switches sit at the top:

- **Combat controls** turns fight spells off: A / X / Y stay the game's own even in fights. Your choices are kept for when you switch it back on.
- **Start attack on cast**: harmful spells on your controller also start your attack (the same setting as in [Settings → Home](Settings#home)).
- **Show tap-to-cast**: keeps the tap-to-cast bar on Home in fights, with its In combat slots (the same as the In combat tab's bar in [Edit Home](Getting-Around#edit-home)).

### Party mode

Party mode's controller, and its tap-to-cast slots: a party spell there casts on the party member you picked (on you with no pick). The **Bar in Party mode** chip shows or hides the bar while Party mode is on (the same as the Party mode tab's bar in [Edit Home](Getting-Around#edit-home)).

### Hold to cast

A button can carry a second spell for a **hold**. Tap it for its spell; hold it until the gold ring round the button fills and its hold spell casts right then. Let go before the ring is full and you get the tap spell.

The charge ring fills round the badge's corner, on Home and on the top bar, also when you hold the same button again while its last hold spell still has the main spell circle. When the hold spell casts, the badge grows into the circle and the ring fades as it grows; the gold casting ring takes over.

- Pick a button and press **Y — Bind hold**, or in the Bind box **hold** the button to place a spell as its hold spell. **Clear** is in the hold chooser.
- The hold time is **Settings › Controller › Hold time**: Short (about 0.3 s), Normal (about 0.5 s, the default) or Long (about 0.7 s).
- Holds are kept separately for **Out of combat** and **In combat** (the one that fires is the tab the press uses), and go only on a button that already does something. Never on **B**, and not in Party mode or the wheels.
- Home's buttons and the top bar show a corner badge with the hold spell's cooldown.
- On a button with a hold spell, its tap spell casts when you let go; other buttons are unchanged.
- DS Forever uses the controller's **Guide** button as its signal to the game. Once each game session, out of combat, it checks that the Guide button isn't bound in the game; until then, or if it is bound, the room says *Hold to cast isn't available yet*.
- Not while streaming.

### The tap-to-cast bar

Each situation has its own row of slots: **Out of combat** (the bar's own), **In combat** and **Party mode**. An empty In combat or Party mode slot is blank, like an empty Out of combat slot; a press on it still uses the slot it falls back to. A slot takes a spell, an item, a mount, a command or one of your macros.

What the slots show (since 1.0.44):

- **Cooldowns**, with the seconds left, in fights too (a spell you only use in fights, such as Rapid Fire, included).
- A **gold flash** when a tapped spell goes off, a **red flash** when the game refuses it, and the gold **casting ring** while it casts.
- **Tints:** blue for not enough mana (or power), red for out of range, grey for not usable.

The ZL / ZR layers of Home's controller and the top bar show their spells' cooldowns too.

### Spell radial

Fill the [Spell Radial](Radials#spell-radial): **Page 1 / 2 / 3**, eight slices each, spells only. **A — Bind**, **X — Move**, **Clear this slice**.

![The Controller room's Spell radial tab: Page 1 / 2 / 3, a wheel preview with Flametongue Weapon on slice 1, and the help text "Put the Spell Radial command on a button (WoW Defaults: Change, Extra). Tap it to open the wheel; A casts."](images/radial-spell-tab.png)

---

## Forms and stances

Your class icon shows your set. Each form or stance has its own bar out of combat, and **Select** cycles them. Fight spells and the D-pad toolbar keep working while you're shapeshifted or in a stance.

---

## Smart Y

With **Smart Y** on, **Y** uses food and water when you need them, your buffs, and quest items, out of combat with nothing targeted. Turn it on in [Settings → QOL](Settings#qol).

---

## Your settings are kept

- Your choices are saved **per character** in DS Forever's own add-on.
- The game only saves add-on data when it exits cleanly, and Android can close it without that. So DS Forever keeps a backup in **`Documents/DS Forever/settings/`** and puts it back before the next start (only if the game's copy isn't newer).
- Your settings survive app closes, crashes and DS Forever updates.

## Old DS macros

Test builds of DS Forever used macros. If your character still has any `DS …` macros, they're removed quietly, out of combat, shortly after login. **Your own macros are never touched.**

---

## Spellbook binding (the quick way)

The Spellbook's **Normal** and **In combat** tabs (LB / RB) bind a spell to the normal layout, or as a button's In combat spell. After binding, it asks **Keep this binding?**: **A** keeps it, **B** undoes it.

You can also put a spell on a button straight from the [Spellbook](Spellbook-and-Talents): choose the spell, press **A — Bind**, then press the button combination you want.
