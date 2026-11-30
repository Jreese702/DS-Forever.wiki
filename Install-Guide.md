# Install Guide

This page takes you from a clean AYN Thor to your first session in Azeroth, one step at a time.

> **Short version:** install the latest `DS-Forever-<version>.apk`, open it, press **Install directly**, save your Battle.net login, wait about 30 minutes, and pick **Local**.

---

## Before you start

You need all of these:

| What | Why |
|---|---|
| **An AYN Thor** | DS Forever is built and tested for the Thor only. |
| **A Battle.net account with access to WoW Forever** | The game signs in with your own account. |
| **Free space** | **60 GB free** for **Install directly**. If you copy your own game folder, allow for its size instead. On top of that, the DS Forever APK is about **200 MB**, and what it builds and fetches on the Thor (game art and icons about 51 MB, indoor maps about 90 MB, QuestieDB about 33 MB) comes to roughly **175 MB**. |
| **Wi-Fi** | **Install directly** won't start on mobile data. You also need it for the first start (the game's ARM64 client, plus the base system image and some Windows components from GameNative's server, are downloaded then), QuestieDB, updates and of course playing online. |

### Only if you copy your own game folder

Skip this if you'll use **Install directly**. The game folder needs two things from your PC or Mac install:

```
WoW Forever/
├── .build.info      <- a hidden file from the install's root folder
└── Data/            <- the whole Data folder
```

- `.build.info` is a **hidden** file. Turn on "show hidden files" in your file manager so it gets copied too.
- You don't need the Windows `.exe`. The matching ARM64 game client is downloaded from Blizzard's servers the first time you press Play.
- You can put the folder anywhere on the Thor's storage, for example **`Documents/WoW Forever`**. You will point DS Forever at it once, and everything else follows it.

**Ways to copy it:**

- **USB cable:** connect the Thor to your computer in *File transfer* mode and copy the folder across.
- **microSD card:** copy the folder onto the card from your computer, then put the card in the Thor.

> Already used the WoW Forever app on this Thor? Its game folder works as it is. Just choose that folder in step 4.

---

## Step 1: Download the APK

1. On your computer or on the Thor, open the **Releases** page: <https://github.com/Jreese702/DS-Forever/releases>
2. Under the latest release, download **`DS-Forever-<version>.apk`**, for example `DS-Forever-1.0.15.apk`.

### Check the download (recommended)

The APK's **SHA-256** checksum is in two places on the release:

- the **SHA256SUMS** file attached to the release (one line per file: the checksum, then the file name), and
- GitHub's own digest, shown as `sha256:…` next to the APK in the release's **Assets** list.

Compare it with your copy:

- **Windows:** `certutil -hashfile DS-Forever-1.0.15.apk SHA256`
- **macOS / Linux:** `shasum -a 256 DS-Forever-1.0.15.apk`

The long string printed must match the one on the release page exactly. If it doesn't, delete the file and download it again.

The release page lists `SHA256SUMS`, and GitHub shows each file's **sha256** next to it in the release's assets list. All of them must match.

---

## Step 2: Install it

1. Copy the APK to the Thor if you downloaded it on a computer (for example into `Download`).
2. On the Thor, open the APK from the **Files** app (or from your browser's downloads).
3. If Android asks, allow installs from that app: tap **Settings**, switch on **Allow from this source**, then go back.
4. Android warns that unknown apps can harm your device and that you're responsible for any damage. Tap **CONTINUE**.

   ![Android's unknown-apps warning with CANCEL and CONTINUE](images/install-unknown-apps-warning.png)

5. Android asks **"DS Forever: Do you want to install this app?"** Tap **INSTALL**.

   ![Android asking "Do you want to install this app?" for DS Forever, with CANCEL and INSTALL](images/install-android-prompt.png)

> The "allow installs" permission is for the app you opened the APK *from* (Files or your browser). DS Forever's own updater asks for the same permission for DS Forever later; see [Updating](Updating).

---

## Step 3: Open DS Forever

1. Open **DS Forever** from your app list. Its icon shows two screens, the lower one with a glowing swirl.
2. Setup appears on **both** screens:
   - The **top screen** shows the checks under **ENVIRONMENT READINESS**, one line each.
   - The **bottom screen** shows *one* question at a time.
3. Use the **D-pad** and **A** to move the **gold box** cursor and press the bottom screen's buttons. Touch works too.

You can open DS Forever from the launcher on either screen. Setup always shows its **checks on the top screen** and its **buttons and pop-ups on the bottom screen**.

On a fresh install, the top screen looks like this: the game folder isn't found yet, so the art waits for it.

### What the top screen checks

| Check | What it means |
|---|---|
| **Game folder** | Found (with its path), not found, or *needs file access*. |
| **Battle.net login** | Saved, or not saved. |
| **Game art** | DS Forever builds its pictures from your game files. Shows a percentage and what it's working on, then **ready**. Required. |
| **Add-ons** | DS Forever's own add-ons: *installed*, or *installed with the first start*. After the art, the QuestieDB result joins this line. While add-ons from Settings › Add-ons are still downloading, it shows a bar instead (for example *Add-ons: downloading Polestar 0.4.3.1: 42 of 95 MB*); **Play** never waits for them. |
| **Indoor maps (optional)** | Built on the Thor while you wait here and after you play, with a bar. Shows *n / 1853 ready*, plus *n to retry* for buildings it will try again later. **Play** stops it at once: it never holds up the game. |
| **Client build** | Your game build, and whether it's up to date. |
| **DS Forever** | Your app version and the update check. |
| **Icons** | Every game icon, built in the background after the required art: *Icons: n / total (background)*, then **Icons: all icons ready**. Optional. |

A **green tick** means done. A **grey circle** means waiting or optional (not a problem). An **orange warning** needs you, and the bottom screen tells you what to do.

> The screenshots on this page are from 1.0.0. The wording of some rows has changed since, but the steps are the same.

---

## Step 4: Install the game

The bottom screen asks **"Where is WoW Forever?"** with two buttons. Pick one.

### Option A: Install directly

Press **Install directly**. No PC needed.

- It needs **Wi-Fi** and **60 GB free**. If either is missing, the bottom screen says so and nothing starts.
- About **250 MB** downloads now. The game streams the rest from Blizzard as you play, up to about 50 GB.
- A card on the bottom screen shows what's happening, the time left in this step, and the total time left.

| Step | Usual time on home Wi-Fi |
|---|---|
| **Installing WoW Forever** | About 9 minutes |
| **Preparing game files**: the game runs once behind the loading screen, with no sign-in, then closes by itself | About 1 to 2 minutes |
| **Building game art** | About 21 minutes |

The steps run by themselves. **Local** and **Streaming** appear when they're done.

This uses your own Battle.net account and Blizzard's public servers. DS Forever is not affiliated with Blizzard.

### Option B: Choose your own folder

1. Press **Choose folder**.
2. Android's folder picker opens. Go to your game folder, for example **AYN Thor › Documents › WoW Forever**. You should see `Data` and `.build.info` in it.
3. Tap **USE THIS FOLDER**.

   ![Android's folder picker at AYN Thor › Documents › WoW Forever, showing the game's folders, Data and .build.info, with USE THIS FOLDER](images/setup-folder-picker.png)

4. Android asks **"Allow DS Forever to access files in WoW Forever?"** Tap **ALLOW**.

   ![Android asking "Allow DS Forever to access files in WoW Forever?" with CANCEL and ALLOW](images/setup-folder-allow.png)

You only do this once. DS Forever remembers the folder, and every path (add-ons, saved settings, the game's own files) follows it.

**If it says the folder holds another game:** you picked a different WoW install. Choose the WoW Forever folder instead.

**If it says your game folder is out of date:** the files came from an older build. Follow the bottom screen's prompt.

---

## Step 5: Allow file access

Next, the bottom screen shows **"Allow file access"**: *Android needs "All files access" so the game and DS Forever can read the game folder.* The top screen's game-folder line says *(needs file access)* in orange.

1. Press **Open settings**.

   ![Bottom screen: "Allow file access" with Open settings and "Preparing the game art: 6%"](images/setup-bottom-file-access.png)

2. Android's **All files access** page for DS Forever opens. Turn on **Allow access to manage all files**.

   ![Android's All files access page for DS Forever with "Allow access to manage all files" switched on](images/setup-all-files-access.png)

3. Go back to DS Forever.

---

## Step 6: The art builds by itself

As soon as the folder is found, the **game art builds by itself**. There's no button to press. It may already be running while you allow file access.

- The top screen shows **Game art:** with a percentage, what it's working on (for example *the frames* or a zone name) and a progress bar. The bottom says **Preparing the game art: N%**.
- There are seven required art steps: the interface kit, the controller pictures, the icons, the world maps, the map symbols, the NPC icons and the minimap. The chooser appears when all seven are ready.
- **Indoor maps start building on this screen too**, in the background. The top shows *Indoor maps (optional): n / 1853 ready*.
- The art only builds in full the first time, and again after a game update changes the files. Later starts just check quietly.

![Top screen while the art builds: game folder found, art at 5% ("the frames"), add-ons installed, indoor maps 0 / 1853, client build up to date](images/setup-top.png)

![Top screen later: art at 63% (Zephras Isle), add-ons installed, indoor maps 10 / 1853 ready, client build up to date](images/setup-top-progress.png)

If it fails, the bottom shows **"The game art couldn't be built"** with the reason and a **Try again** button. See [Troubleshooting](Troubleshooting#the-game-art-couldnt-be-built).

> Nothing of Blizzard's is shipped in DS Forever. All of this art is made on your Thor, from your own game files, and stays there.

### QuestieDB (right after the art)

Once the art is ready, DS Forever checks for the latest **QuestieDB** release (on its own GitHub page) and installs or updates it into your game's add-ons. The top screen's add-ons line then says, for example, `QuestieDB 1.x (up to date)`.

- It's optional. If you're offline it is skipped and says so. It never holds up the game.
- An older copy is moved to a backup folder, never deleted.

---

## Step 7: Save your Battle.net login

While the art builds, the bottom asks **"Your Battle.net login"**: *Save it once and the game signs you in by itself. It stays encrypted on this device.*

1. Press **Enter login**.

   ![Bottom screen: "Your Battle.net login" with Enter login and Play without, and "Preparing the game art: 63%"](images/setup-login-prompt.png)

2. Fill in your email and password. Press **Show** to check the password, **Hide** to hide it again.
3. Press **Save and log in**.

   ![The Battle.net login form: the email blurred, the password as dots, Show, "Kept on this device only, encrypted.", Save and log in and Cancel](images/setup-login-form.png)

- The login is sealed with a key in Android's secure Keystore. It never leaves the Thor and is never shown again.
- Only plain keyboard characters can be used.
- Prefer to type it in the game yourself? Press **Play without**. You can save it later from the [Menu](Start-Screen-and-Menu#the-menu).

See [Privacy and Data](Privacy-and-Data#your-battlenet-login) for exactly how the login is handled.

**Save and log in** saves the login and brings you back to setup.

---

## Step 8: Pick Local or Streaming

When the required checks are green, the bottom screen asks **How do you want to play?**

- **Local** starts the game on the Thor straight away.
- **Streaming** plays it from your PC. See [Streaming](Streaming).

Add home-screen icons from **Shortcuts**, and find your options under **Menu**. See [Start Screen and Menu](Start-Screen-and-Menu).

With **Local**:

1. The waiting screen shows the start-up steps. The very first time also prepares the game's Windows environment, which takes a while.
2. The game starts on the top screen and **signs in by itself** with your saved login.
3. While it signs in, the bottom shows nothing to press. That's normal.
4. Pick your character in the game and enter the world.
5. The bottom screen turns into **Home**. Welcome to DS Forever.

![Home in the world: the action buttons on top, chat on the left, the quest card and map on the right](images/home.png)

### If the sign-in is refused

If Battle.net refuses the saved login, the bottom shows **Sign-in didn't work** with two buttons:

- **Update login:** enter the login again and save it. The game restarts by itself and signs in with the new one.
- **Keyboard:** opens the Android keyboard on the **top** screen so you can type on the game's own login screen. Press it again (or **B**) to close it.

Too many wrong passwords can make Battle.net ask for a security check or slow you down. That's on Blizzard's side: wait a while, or sign in once on your PC.

---

## Your first sessions: background work

Some work carries on quietly after you start playing. You can play normally the whole time.

| What | Where you see it | Notes |
|---|---|---|
| **All icons** | Top screen: `Icons: n / total (background)`, then `Icons: all icons ready` | Every icon in the game, so nothing shows blank. About 51 MB. Resumes if interrupted. |
| **Indoor maps** | Top screen: `Indoor maps (optional): n / 1853 ready` | The area around you comes first, and each finished building reaches your map within about a minute. The whole world builds gradually over your first few play sessions. See [How long it takes](Map-and-Indoor-Maps#how-long-it-takes). |

Until a building's indoor map is ready, the map simply shows the outdoor map there.

---

## Troubleshooting the install

| Problem | What to do |
|---|---|
| **"App not installed"** | Make sure the download finished and the SHA-256 matches. If an older test build of DS Forever signed with a different key is installed, Android refuses the update. See [Troubleshooting](Troubleshooting#app-not-installed). |
| **"Installing needs 60 GB free"** or **"Installing needs Wi-Fi"** | Free up space or join Wi-Fi, then press **Install directly** again. |
| **Choose folder doesn't accept my folder** | Pick the folder that directly holds `.build.info` and `Data`. Check `.build.info` was copied (it's hidden). |
| **"Game folder: … (needs file access)"** | Press **Open settings** on the bottom screen and turn on **Allow access to manage all files**. |
| **Game art stuck or failed** | See [Troubleshooting](Troubleshooting#the-game-art-couldnt-be-built). |
| **"Game update needed"** | Blizzard updated WoW Forever. Press **Update** (or **Play anyway**). See [Updating](Updating#game-updates-wow-forever). |
| **Local and Streaming don't appear** | One of the required checks isn't green yet. Look at the top screen for the orange line. |
| **"Storage is low"** | Under 5 GB is free after a direct install. Press **OK**, and free up some storage soon. |
| **QuestieDB skipped (offline)** | Connect to Wi-Fi. It's checked again on the next start. |
| **The game sits at its login screen** | See [If the sign-in is refused](#if-the-sign-in-is-refused) above. |

More fixes are on the [Troubleshooting](Troubleshooting) page.
