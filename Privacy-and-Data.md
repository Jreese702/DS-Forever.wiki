# Privacy and Data

DS Forever is built to **leave no trace** on your character and to keep your login on your Thor. This page lists what it stores, where, and what it changes in the game.

---

## Leave no trace: your character stays as you left it

Macros, action bars, key bindings and many game settings are saved **on Blizzard's servers**. Anything an add-on writes there also shows up when you log in on your PC. DS Forever avoids that.

The controller layer is an **overlay**:

| DS Forever never… | Instead it… |
|---|---|
| creates or edits macros | uses its own buttons inside its own add-on |
| saves key bindings | uses temporary bindings on its own frames, cleared when you log out |
| changes game settings (CVars) | keeps its settings in its own add-on save file |
| writes to your action bars | only places a spell on a toolbar when **you** do it yourself |

### The exceptions you choose

A few features need to change a game setting. They are **off by default** and you switch them on yourself:

| Feature | What it changes | When you switch it off |
|---|---|---|
| **Tracking auto-switch** (Map filter) | Switches the game's tracking between Find Herbs and Find Minerals | Your previous tracking is put back. |
| **Sparkles** (Map filter) | Turns on the game's soft-target highlight settings | Your previous settings are put back. |

These changes are also put back when you log out. See [Map and Indoor Maps](Map-and-Indoor-Maps#filters).

### Old DS Forever macros

Earlier test builds of DS Forever made macros named like `DS …`. If your character still has any, DS Forever **removes them quietly**. **Your own macros are never touched.**

---

## Your Battle.net login

- You type the login once, on the bottom screen.
- It is **encrypted** with a key in Android's secure **Keystore**. The key never leaves the Thor's secure hardware, so the file can't be opened anywhere else, not even in a copy of DS Forever on another device.
- It's stored in DS Forever's private app folder, in an area Android excludes from backups.
- It is **never shown again** (the form always starts empty), **never logged**, and only ever goes to the game on your Thor, or to your own paired PC when you [stream](#streaming).
- If Android's Keystore loses the key (for example after a device reset), DS Forever simply asks for the login again.

### How the game gets it

The game client can sign in by itself from a small file called `login.txt`. DS Forever uses that, **without ever typing your password into the game**:

1. When the game window appears, DS Forever writes `login.txt` into a **private** copy of the game's folder layout that only DS Forever and the game can see. It's never in your shared game folder.
2. The game reads it and signs in.
3. DS Forever **deletes it 20 seconds after the game's first read**.
4. If the game never reads it, it is deleted after **5 minutes** at most.
5. If you log out back to the login screen, DS Forever writes it again so you're signed back in, with the same rules.

A `login.txt` left in the shared game folder by another launcher is deleted when the game starts.

### Streaming

When you stream, the login goes over the paired, encrypted link into WoW's own `login.txt` on your PC, readable by your Windows account only. It's deleted about 20 seconds after sign-in starts (5 minutes at most, or as soon as the Thor disconnects). No keys are typed.

Desktop also turns on two game settings on the PC's WoW Forever that the controller needs: `GamePadEnable` and `InputDeviceInterfaceStyle`. It installs DS Forever's add-ons there, and writes no macros or bindings.

### Changing or removing it

- **Change it:** **Change login** in the [Menu](Start-Screen-and-Menu#the-menu), **Settings → System → Battle.net login → Change**, or **Update login** on the bottom screen after a refused sign-in.
- **Remove it:** **Forget login** in the Menu, then **Tap again**.
- **Stop automatic sign-in:** untick **Auto login** in the Menu.

---

## What DS Forever stores, and where

### Private to DS Forever (removed when you uninstall)

| What | Notes |
|---|---|
| Your encrypted Battle.net login | See above. |
| The game art, icons and maps built from your game files | Built on the device; never uploaded. |
| Indoor maps | Built on the device in the background; about 90 MB once a lot of buildings are done. |
| NPCs you've seen | Only world facts: which NPC, where. Used so the map shows only NPCs you have actually seen. |
| Professions "as last seen" | So your recipes show even when the profession window isn't open. |
| Map and quest view state | What was focused or filtered, so it's the same next time. |
| The game folder you chose | One path. |

### In your shared storage (kept if you uninstall)

| Folder | What | Why it's there |
|---|---|---|
| `Documents/DS Forever/settings/` | A backup of DS Forever's own add-on settings (your toolbar choices, fight spells, the Spell Radial, button binds…) in `WowCompanionDB.json` and `WowCompanionSpellsDB.json`, plus the previous copy of each as `.bak` | The game saves add-on settings only on a clean exit. Android can close it without one, so DS Forever keeps a copy and restores it before the next start, but only if the game has nothing newer. |
| `Documents/DS Forever/combat/` | Your In-combat page choices, one file per character (`<name-realm>.json`, plus a `.bak`) | Same reason. **These files are named after the character and realm.** |
| `Documents/WoW-AddOns-backup/` | `settings-<date>/` and `shadow-<date>/` folders: copies taken before DS Forever restores add-on settings or repairs its private game-folder layout | So nothing is lost if a restore or repair goes wrong. |
| `Documents/DS Forever/logs/` | Crash reports | So a crash can be diagnosed. Nothing is sent unless you send it. |
| `Documents/DS Forever/reports/` | Problem reports that could not be sent | So you can attach them yourself. |
| `WowCompanion/logs/login.log` | Sign-in log, trimmed to the last 200 lines | Helps with troubleshooting. Sign-in events only (when the file was written, read and deleted); **never** the email or password. |
| `WowCompanion/logs/dsnet.log` | Network traffic between DS Forever and the game while you play; starts over at 1 MB | Troubleshooting. |
| `WowCompanion/logs/lat.log` | Timing measurements; starts over at 1 MB | Troubleshooting. |
| `WowCompanion/setup/launcher-<time>/addons/` | A copy of the old add-on folders, taken each time DS Forever installs or updates its add-ons | So an add-on update can be undone. |

The game art, icons and indoor maps are **not** in shared storage; they're built in DS Forever's private storage.

> **Sharing logs or backups?** Check them first. Logs and the combat backup can contain character names, realm names or chat-related lines. They never contain your login.

### In your game folder

| What | Notes |
|---|---|
| DS Forever's add-ons in `_forever_/Interface/AddOns/WowCompanion*` | Installed and kept up to date with the first start of each version. |
| **QuestieDB** in `Interface/AddOns/QuestieDB` | Downloaded, optional. Older copies are moved to `AddOns-backup-dsforever`, never deleted. |
| DS Forever's own add-on save files under `WTF/Account/…/SavedVariables/WowCompanion*.lua` | Written only for DS Forever's own add-ons. Nothing of the game's own (bars, bindings, other add-ons' files) is touched. |
| `WTF/Config.wtf` | The WoW Forever launcher sets a few graphics and controller values it needs (for example the D3D11 renderer and gamepad mode). |

---

## Network connections

| Connection | What for | What's sent |
|---|---|---|
| **Blizzard's servers** | Playing, signing in, game updates | Whatever the game client normally sends. |
| **GitHub: DS Forever's releases** (`api.github.com`, repo `Jreese702/DS-Forever`) | The app update check and update download | The app's name and version only. |
| **GitHub: QuestieDB's releases** (`api.github.com`, `Questie/QuestieDB` latest release) | The QuestieDB check and download of `QuestieDB-Forever.zip` (its size and SHA-256 are checked) | Nothing personal. |
| **Blizzard's CDN** (over HTTPS) | **Install directly**, and the game files the art needs that aren't in your folder yet (tables and some art) | Nothing personal. |
| **DS Forever's report service** | Only when you send a problem report. It opens an issue in the public DS Forever tracker | Your description and diagnostics, with character, realm, guild, chat and login details removed. |
| **Add-on downloads** | Only when you install an add-on such as Spoken from **Settings → Add-ons** | Nothing personal. |
| **Your PC** (Streaming only) | The stream, plus the bridge between Desktop and the Thor, on your home network | The paired link carries the game's picture and sound, the companion's data, and your login for sign-in. |
| **GameNative's download server** (`downloads.gamenative.app`, with an `r2.dev` mirror as fallback) | On the **first** launch: the base system image, container files and some Windows components. This is inherited from WoW Forever / GameNative. | Nothing personal. |

Blizzard's servers used are `us.patch.battle.net:1119` (the game version check) and Blizzard's CDN hosts (for example `level3.blizzard.com`, `us.cdn.blizzard.com`) for game client updates. Proton, DXVK, Turnip, Box64 and PulseAudio are **bundled in the APK** and are not downloaded.

DS Forever has **no analytics, no ads and no tracking**. The APK contains no analytics or crash-reporting library (no PostHog, Firebase, Crashlytics, Sentry, Mixpanel, Bugsnag or similar). No account with DS Forever exists.

---

## Uninstalling

1. Uninstall **DS Forever** from Android Settings (or long-press its icon).
2. This removes the app, the saved login and everything it built (art, icons, indoor maps).
3. It does **not** remove:
   - your game folder (and the add-ons and QuestieDB inside it),
   - `Documents/DS Forever/` and `Documents/WoW-AddOns-backup/`,
   - `WowCompanion/` (logs and add-on backups).
   
   Delete those by hand if you want them gone.
