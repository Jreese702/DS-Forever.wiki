# Updating

There are **two separate kinds of update**:

| Update | What changes | Where it comes from |
|---|---|---|
| **DS Forever app updates** | The DS Forever app itself: the companion, the setup, the add-ons it installs. | DS Forever's public GitHub releases. |
| **Game updates (WoW Forever)** | The game client and its data, when Blizzard patches WoW Forever. | Blizzard's own servers. |

They never mix: updating DS Forever doesn't touch your game files, and a game update doesn't change the app.

---

## DS Forever app updates

### How the check works

- Every time DS Forever starts, it asks GitHub for the **latest release** of `Jreese702/DS-Forever`.
- The check runs in the background and **never blocks Play**. If you're offline, it's simply skipped.
- The top screen shows the result on its own line:

| Line | Meaning |
|---|---|
| `DS Forever 1.0.15: checking for updates` | The check is running. |
| `DS Forever 1.0.15: up to date` | You have the latest release. |
| `DS Forever 1.0.14: update 1.0.15 available` | A newer release is out. |
| `DS Forever 1.0.15: update check skipped (offline)` | No connection (or another reason in brackets). Nothing to do. |

The request sends only the app's name and version. No account, no token, no personal data.

### Installing an update

When a newer release is out, the bottom screen shows **"DS Forever 1.x is out"**: *Update now, or later from this screen.*

1. Press **Update**. (Or **Later**; you'll be offered it again on the next start.) The pop-up waits for your choice before the game can start.
2. The update downloads. The bottom shows **Downloading the update: N%**.
3. DS Forever **checks the file** before anything is installed:
   - the size matches what the release announced;
   - the SHA-256 matches GitHub's own checksum for the file;
   - it's DS Forever (same app), signed with the **same DS Forever signing certificate** as your installed copy;
   - it's genuinely **newer** than what you have.
   
   If any check fails, the file is deleted and the bottom says **The update was refused:** with the reason. Nothing is installed.
4. Android's own installer takes over. Confirm with **Update** / **Install**.

![The update pop-up](images/update-popup.png)

![Top screen: "DS Forever 0.99: update 1.0.0 available"](images/update-top-available.png)

### The first time: "Install unknown apps"

The first time you update, Android asks you to allow DS Forever to install apps:

1. Android's **Install unknown apps** screen opens for DS Forever.
2. Switch on **Allow from this source**.
3. Go back. The update continues with Android's installer.

You only do this once.

![Install unknown apps for DS Forever](images/update-unknown-apps.png)

Then Android asks to update the app in place; tap **Update**. Your login, settings and indoor maps are kept.

![Android: "DS Forever, Do you want to update this app?" with Cancel / Update](images/update-android-prompt.png)

### Rules the updater follows

- **Never while the game runs.** If the game is open, the bottom says *Close the game first, then update*.
- Only a file named `DS-Forever-<version>.apk` from the official release is ever downloaded.
- Your settings, saved login, art, icons and indoor maps are kept across app updates.

A game left open in the background **still counts** as running. Close it from the game first: pause wheel (**Start** on Home) → **Game Menu** → **Exit Game**.

### Updating by hand

You can also install a newer release yourself: download the APK from [Releases](https://github.com/Jreese702/DS-Forever/releases), check its SHA-256 and open it, as in the [Install Guide](Install-Guide#step-1-download-the-apk). It installs over your current version and keeps your data.

---

## Game updates (WoW Forever)

When Blizzard patches WoW Forever, the servers need the new build. DS Forever (through the WoW Forever launcher it's built on) checks your game build at start-up.

- The top screen shows **Client build:** with your build and `(up to date)`, or the build that's needed.
- If you're out of date, the bottom shows **"Game update needed"**: *The servers need build X. Signing in may fail with these files.*
  - **Update** downloads the new client files from Blizzard's servers over Wi-Fi, then starts the game.
  - **Play anyway** starts with your current files (signing in may fail).

After a game update:

- The **game art** rebuilds if the update changed the files it's made from. Play waits for it, as on the first start.
- The **indoor maps** rebuild only the buildings that actually changed. Finished buildings are kept.

The game updater (from WoW Forever) checks Blizzard's patch server, then updates only the game's Windows ARM64 client files, its configs, the CDN indices and `.build.info`. It does **not** download the game's data archives: new content streams in while you play.

The game art then fetches about 180 MB of the game's tables, so update on Wi-Fi if you can. Art rebuilds after a game update resume where they left off if DS Forever closes.

---

## DS Forever Desktop updates

Desktop updates itself from the same releases, checked against `SHA256SUMS`, once no Thor is connected. See [Streaming](Streaming).
