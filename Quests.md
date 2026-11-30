# Quests

The **Quests** room is your quest log on the bottom screen: every quest, its objectives and where to go, with QuestieDB's help.

![The Quests room: quests grouped under Elwynn Forest with levels, progress and distances, and Frosthowl chosen with its turn-in NPC, objectives "From QuestieDB", Description, and A Track / Y More](images/room-quests.png)

---

## Getting there

- Pick **Quests** on the bottom bar, or
- press the game's quest-log key: the bottom screen switches by itself.

---

## What you see

### The list (left)

- Quests grouped by zone, with the count at the top (*n / max*).
- Each row: the quest icon, **[level] title** in its difficulty colour, a one-line summary, a progress line, and the distance with an arrow pointing the way.
- A bronze mark shows a **tracked** quest; a gold bar on the left shows the **focused** quest.

### The details (right)

- The title and a line with the level, zone, group size, Daily / Weekly, and whether it's tracked and focused.
- **Failed** or **Ready to turn in** when that applies.
- **Turn in:** the NPC to hand it in to, and how far away it is (from QuestieDB).
- **Next:** the next step.
- **Objectives**, each with an approximate distance (from QuestieDB).
- The quest's **Description**.

Scroll down for more when a fade and arrow show at the bottom.

---

## Controller

| Button | What it does |
|---|---|
| **D-pad Up / Down** | Choose a quest (hold to repeat). Choosing a quest doesn't focus it. |
| **A** | **Track** / **Untrack** |
| **Y** | **More** |
| **B** | Back to **Home** |
| **Start** | The pause wheel |

### The More menu (Y)

| Entry | What it does |
|---|---|
| **Focus** / **Remove Focus** | Makes this the focused quest: Home shows it, and the map's arrow points to it. |
| **Share Quest** | Shares it with your party. Greyed with the reason if you can't. |
| **Abandon Quest** | Asks *Abandon "…"?* with **Abandon** (A) and **Cancel** (B). |

In the menu, **Up / Down** move, **A** picks and **B** closes.

### Quest log full

When you accept a quest and your log is full, a screen opens over the quest offer (since 1.0.44): the quest you're taking on the left, and on the right every quest you can drop, grey and lowest level first, each with its level, zone and next objective.

- **Hold A for 1 second** on a quest to abandon it (the row fills as you hold, like Make Space's delete). A short press only selects it and shows *Hold A to abandon*. On touch, hold a finger on the row, or on **Hold to abandon**, for 1 second.
- Then the new quest is accepted. If the quest giver's window closed meanwhile, the screen says to talk to them again.
- **B** closes the screen without declining the offer. Not in a fight.

---

## Touch

- Tap a quest to select it.
- Drag the list or the details to scroll.
- Tap the buttons; tap outside the menu to close it.

---

## Focus and tracking: how they fit together

| | Tracked | Focused |
|---|---|---|
| How many | As many as the game allows | One |
| Where it shows | On Home's map as a numbered bubble with its area | On Home's quest card, and the **quest arrow** points to it |
| How to set it | **A** in Quests, **X** in the Map room | **Y → Focus** in Quests, **A** on Home's full-screen map, **A** in the Map room |

If nothing is focused, Home uses the nearest tracked quest.

---

## QuestieDB

DS Forever reads **QuestieDB** in the game for:

- quest givers ("!") on the map,
- quest areas and objective spots for every quest,
- turn-in NPCs and distances.

QuestieDB is downloaded at setup from its own GitHub releases and kept up to date there. It's **optional**: without it, Quests still works, but the QuestieDB extras (turn-in, distances, quest areas, "!" givers) are missing.

Without QuestieDB, the Quests room no longer shows:

- the **Turn in: <name>** line (with its distance and arrow),
- the spot line under each objective (*≈ N yd* or *in <zone>*),
- the *From QuestieDB* footer,
- on the map: QuestieDB's "!" quest givers (givers whose dialog you've seen still show), the objective areas and the faint objective spots.

The level and zone, the distance, **Next:**, the objectives and the description all stay.

---

## Messages you might see

| Message | Meaning |
|---|---|
| *Your quest log is empty.* | No quests yet. |
| *Waiting for quests…* | DS Forever's quest add-on hasn't reported yet; it starts with the game's next UI reload. |
| *Waiting for the game* / *No answer from the game* | The game is busy (loading, for example). Try again in a moment. |
| *That quest cannot be abandoned.* | The game doesn't allow it for this quest. |
