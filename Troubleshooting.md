# Troubleshooting

Find your problem below. If nothing here helps, open an issue on the [GitHub page](https://github.com/Jreese702/DS-Forever/issues), and **never include your Battle.net login** (see [Before you share logs](#before-you-share-logs)). If you'd like to support the project, there's a Ko-fi page: <https://ko-fi.com/yeslander>.

---

## Installing and setup

### App not installed

- Check the download finished and its **SHA-256** matches the release page ([how](Install-Guide#check-the-download-recommended)).
- Allow installs from the app you opened the APK with (Files or your browser).
- If a DS Forever **test build signed with a different key** is installed, Android refuses to install over it. Official releases always update each other.

**Fix:** uninstall the old test build first, then install the release. This clears the saved Battle.net login (you enter it once more) and the built art and indoor maps (they rebuild by themselves). Your combat and controller settings come back from the backup in `Documents/DS Forever`.

### "Installing needs 60 GB free" or "Installing needs Wi-Fi"

**Install directly** checks both before it starts. Free up space or join Wi-Fi, then press it again.

### "Blizzard's patch server did not answer"

The install tries 3 times, then says why: the server's name wasn't found, the connection was blocked, the secure connection failed, it took too long, or the server's own error code, each with what to try. Check your Wi-Fi (or the network's filter), then press **Install directly** again.

### "Storage is low"

The game keeps what it streams, so a direct install needs room as you play. Press **OK** to carry on, and free up some storage soon. The warning shows when under 5 GB is free.

### "Where is WoW Forever?" keeps coming back

- Choose the folder that **directly** holds `.build.info` and `Data`, for example `Documents/WoW Forever`.
- `.build.info` is hidden. Copy it again with hidden files shown.
- If the top says the folder holds **another game**, you picked a different WoW install.

### "Allow file access"

Press **Open settings** and switch on **All files access** for DS Forever. Android needs it so the game and DS Forever can read the game folder.

### The game art couldn't be built

The top screen shows the reason, and the bottom shows **Try again**.

1. Make sure the Thor is **online**. If the game has updated itself since you copied it over, DS Forever downloads the files that changed (from 1.0.2).
2. Make sure the game folder is complete (the whole `Data` folder copied, `.build.info` present). Android file managers hide `.build.info` unless *Show hidden files* is on.
3. Make sure there's free space on the Thor.
4. Press **Try again**.

The art is built from your own game files. If the files are incomplete or damaged, it can't be built, and the chooser stays hidden because the companion needs it.

### Local and Streaming don't appear

They appear when setup is done. Look at the top screen for an orange line: the game folder, file access or the game art isn't ready yet. The bottom shows what to do.

### "Game update needed"

Blizzard updated WoW Forever. Press **Update** (Wi-Fi), or **Play anyway** (signing in may fail). See [Updating](Updating#game-updates-wow-forever).

### DS Forever is on the SD card

The game can't run from there. DS Forever installs to internal storage only and tells you if it's on the card. Move it to internal storage.

### DS Forever restarts when I reopen it from Cocoon

Cocoon can restart the main icon. Add a shortcut from **Shortcuts** on the chooser, and open DS Forever from that. See [Shortcuts](Start-Screen-and-Menu#shortcuts).

### QuestieDB skipped

You were offline, or GitHub didn't answer. It's checked again at the next start. DS Forever works without it, minus the QuestieDB extras.

---

## Signing in

### "Sign-in didn't work"

Battle.net refused the saved login. The bottom offers:

- **Update login:** save the right login. The game restarts by itself and signs in.
- **Keyboard:** type on the game's own login screen. The Android keyboard opens on the **top** screen; press **Keyboard** again or **B** to close it.

The same message appears for a wrong password and for Blizzard's **security check**: after many wrong tries Battle.net can ask for a captcha or slow you down. That's on Blizzard's side. Wait a while, or sign in once on your PC.

### "Sign-in refused (BLZ51914400)" or "Captcha timed out (325)"

The start screen offers **Sign in with Blizzard's page**, where you sign in on Blizzard's own page on the bottom screen (it takes a captcha by touch). It's opt-in and only offered after these refusals, also while the game downloads. Pressing it restarts the game; while the game downloads it asks first (**Wait** / **Restart anyway**). You can also pick it yourself any time: **Battle.net sign-in: Blizzard's page** in the start screen's [Menu](Start-Screen-and-Menu#the-menu) or in Settings › General.

### "Sign-in failed" with another reason

After another refusal with the saved login (not a wrong login, and not an account that can't play), the start screen shows *Sign-in failed: (the reason)* and under it *Try Battle.net sign-in: Blizzard's page (Menu)*. Nothing switches by itself: open the Menu, set **Battle.net sign-in** to **Blizzard's page**, and restart the game from the Menu.

### The game asks which account to use

A Battle.net login with more than one game account (WoW1, WoW2…) shows the game's account list. With **Battle.net sign-in: Blizzard's page** and **Settings › General › Game account: Skip (Blizzard's page)**, DS Forever hands the game account you last used to the game, so it can skip the list. If the list shows anyway, or the game doesn't take that account, DS Forever stops handing it over and you pick in the list as before. The saved login, and **Ask each time**, always show the list.

### "The game didn't restart"

After **Update login**, the game should close and start again by itself. If it doesn't, press **Restart the game to sign in**.

### Authenticator

Accounts with a **Battle.net Authenticator** work from **1.0.3**. DS Forever signs in with your saved login; when the game asks for the authenticator code, the **keyboard opens on the top screen by itself** and the bottom screen shows **Enter your authenticator code**. Type the code on the game screen. If you close the keyboard, press **Keyboard** on the bottom screen to bring it back.

If your authenticator asks you to approve the sign-in on your phone instead, just approve it there; the game carries on by itself.

### Signed out after a disconnect

When you return to the login screen (logout or disconnect), DS Forever lets the game sign in again by itself. If it doesn't, use **Keyboard** to sign in on the game screen, or close and reopen DS Forever.

### The keyboard doesn't appear

The Android keyboard can get stuck on the other screen. Open Android **Settings → Apps → (your keyboard app, e.g. Gboard) → Force stop**, then press **Keyboard** again.

---

## Streaming

### The Thor can't find the PC

- Check `DsForeverDesktop.exe` is running on the PC.
- Check the Thor and the PC are on the same home Wi-Fi.
- If Windows asks about network access for Desktop, allow it on private networks.

### Everything looks tiny

Turn on **Match PC screen to stream** in Desktop, or lower the resolution in [Stream settings](Streaming#stream-settings).

### WoW doesn't come to the front

Desktop keeps trying for a minute. If it's still behind another window, click WoW on the PC once.

---

## In the game

### The bottom screen says "Waiting for the game" or shows nothing

- The game may still be loading. Give it a moment after entering the world.
- Try **Settings → Reload game UI** (press it twice).
- *Waiting for quests… starts on the next /reload* means the same: reload the UI.

### My buttons don't fight / a room keeps the controller

- In a fight, a room that's open keeps the controller (red edge). Press **B** or tap the Home disc to go Home, where your buttons fight.
- Pressing **B** in a fight gives A / X / Y back to the game on purpose. Start attacking again to re-arm them.
- Check **Controller → In combat**: the **Combat controls** switch must be on, and fight spells must be set (nothing is set for you).

### The D-pad doesn't open chat / the map

The **DS WoW toolbar** is off. Turn it on in **Controller → Out of combat** (or Settings → Bottom screen → DS WoW toolbar). In a fight, directions with an In combat spell cast that spell instead.

### The map shows few NPCs

That's by design: only NPCs **you've seen** are shown. Walk around town, target NPCs or open their windows.

### Herbs or ore don't show

Use the game's **Find Herbs** / **Find Minerals** minimap tracking: switch it on from the gathering card in the [Professions](Professions) room, and show the top screen's minimap (**Settings › Top screen › Minimap: On or Tracking**). The game no longer lets add-ons read the minimap's nodes, so DS Forever's map can't show them.

### The indoor map shows the outdoor map

That building isn't built yet (the map says *No indoor map here yet*), or it's one of those that can't be mapped. The top screen's **Indoor maps** line shows progress. After a game update, unchanged buildings come back at once; only the changed ones are built again. Building pauses in fights, on loading screens, when the Thor is warm or in battery saver, and when memory is low.

### Icons look blank

The **all icons** step is still running in the background (top screen: `Icons: n / total (background)`). It resumes where it left off.

### My controller settings were lost

DS Forever keeps a backup in `Documents/DS Forever/settings/` and puts it back before the game starts. If you deleted that folder or reinstalled the game's `WTF` folder, set things up again in the Controller room.

### A Lua error about SmartNavigation.lua

A bug in the game itself when reopening Professions in controller mode. The game's **Display Lua Errors** option hides it.

### The game returns to DS Forever's setup right after starting

Check the files in `_forever_/Errors/` in your game folder for the game's own crash report.

### "No realms available"

Your game client is out of date. Start DS Forever with Wi-Fi on and accept the **Game update**.

---

## Reporting a problem

Press **Report issue** in the [Menu](Start-Screen-and-Menu#the-menu), or use **Settings → General → Problem report** in the game.

1. Describe what happened.
2. Optionally press **Record 5 minutes**, then repeat the problem.
3. Press **Send report**.

It's sent to the DS Forever issue tracker with character, realm, guild, chat and login details removed. If it can't be sent, it's saved to `Documents/DS Forever/reports`.

---

## Before you share logs

Crash reports are in `Documents/DS Forever/logs`. DS Forever's other logs are in `WowCompanion/logs/` on the Thor's storage. They **never contain your email or password**, but they can contain character names, realm names and other players' names. Look through them and remove anything personal before you post them. See [Privacy and Data](Privacy-and-Data).
