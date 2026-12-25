# Professions

The **Professions** room shows all your professions on one book page, and lets you browse recipes and craft with the controller.

![The Professions book page: Leatherworking and Skinning cards with skill bars, and Cooking, Fishing and First Aid cards below, with one side tab per profession](images/room-professions-book.png)

![Leatherworking: Light Leather chosen, its reagents, Track Recipe, Create All, the quantity picker and X Create](images/room-professions-craft.png)

*(Pictures from before 1.0.66.)*

---

## Getting there

Pick **Professions** on the bottom bar. Entering the room opens the game's Professions window (hidden behind the room); leaving closes it.

---

## The book page

The first side tab (the book) is the overview:

- Two cards for your **main professions**, then small cards for **Cooking**, **Fishing** and **First Aid**.
- Each card has a **skill bar** (rank / max, plus any bonus) and how many recipes you know.
- Cards carry the game's own profession buttons. The button that **opens the recipes** works here, and so do **Find Herbs** and **Find Minerals**: they switch the game's tracking on and off (they show checked while it's on; in a fight they say *After the fight*). The dots show on the top screen's minimap (**Settings › Top screen › Minimap: On or Tracking**), not on DS Forever's map. The other buttons are shown dimmed.

## A profession's crafting page

Each profession with recipes gets its own side tab.

Since 1.0.66 the page opens in three steps, and each one slides the last to the left. **B** goes back one step.

**1. The categories**

- **By type** (as in the game) or **By skill**: which recipes still give a point, and when each one turns grey (*Grey at N*). **Y** or a tap switches, and the room remembers your choice.
- **Search** box and a **filter** button with **Has skill up** and **Have Materials**.
- Small professions (up to 20 recipes) skip this step and show their recipes at once.

**2. The recipes** of that category, coloured by difficulty.

**3. One recipe**

- **Left:** the item it makes and its tooltip. **Right:** the reagents.
- **Requires:** (missing requirements in red), any cooldown, and **Reagents** with *have / need* for each (short ones in red).
- A **Track** check box.

**At the foot**

- **Create All (n)**, a count box with − / + and **Create**.
- While crafting: **Making X of N** and the game's cast bar.
- If Create is greyed, the reason is shown: for example *pick a recipe*, *missing reagents*, *cooldown*, or *not your own profession*.

### Recipes "as last seen"

The room remembers each profession's recipes from the last time it was opened, so you can browse them even when you're away from your tools. The title then says how old the list is, for example *seen 5 min ago*.

Recipe lists are kept per character.

---

## Controller

| Button | What it does |
|---|---|
| **D-pad** | Move the gold cursor over the book buttons, tabs, recipe rows, Track, Create All, the count and Create. Landing on a tab opens it. On the count box, **Left / Right** change the amount. |
| **A** | Same as a tap. |
| **X** | **Create**. |
| **Y** | On the categories: **By type** / **By skill**. On an open recipe: **Track** / untrack it. |
| **L / R** | Previous / next tab. |
| **B** | Back one step; from the first step, back to **Home** (the game's window closes). **While crafting, B cancels the craft first.** |
| **Start** | The pause wheel. |

To make a whole batch, use the **Create All** button.

---

## Touch

- Tap any button, tab, row or check box.
- Drag the list or the recipe details to scroll.
- The Search box uses the Android keyboard.
- Tap outside the filter menu to close it.

---

## Known game issue

Reopening Professions while the game is in controller mode can show a Lua error mentioning `SmartNavigation.lua`. This is a bug in the game itself (it happens with every add-on switched off). The game's **Display Lua Errors** option hides the pop-up.
