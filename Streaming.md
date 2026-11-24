# Streaming

Streaming plays WoW Forever on your Windows PC and shows it on the Thor's top screen. The companion stays on the bottom screen, as in Local.

Pick **Streaming** on the chooser when you want PC graphics or want to save the Thor's battery and storage. Pick **Local** to run the game on the Thor itself.

---

## What you need

| What | Notes |
|---|---|
| **A Windows PC** | Windows 10 version 1903 or newer, or Windows 11. |
| **WoW Forever on that PC** | Installed through Battle.net. |
| **DS Forever Desktop** | The PC app, on the same release page as the APK. |
| **Home Wi-Fi** | The Thor and the PC on the same network. |
| **Setup finished on the Thor** | The companion builds its art from game files on the Thor, so the Thor needs them too. **Install directly** is the easy way: see the [Install Guide](Install-Guide). |

---

## Set it up

1. Open the latest [release](https://github.com/Jreese702/DS-Forever/releases/latest) and download `DsForeverDesktop-<version>-win-x64.zip`.
2. Unzip it to a folder you keep, and run `DsForeverDesktop.exe`. Windows may warn you on first run, because Desktop isn't code-signed.
3. Desktop shows a pairing code.
4. On the Thor, pick **Streaming** on the chooser and type the code.

You only pair once. After that, picking **Streaming** connects by itself. Desktop starts WoW and signs in with the login saved on your Thor.

Desktop also installs and updates DS Forever's add-ons in the PC game. It asks for the WoW folder once if it can't find it. If Desktop's add-ons are older than the Thor's, binding a spell, macro or item keeps the bind box's **Tap to cast** tab on show, dimmed, with *Desktop's add-ons are older: update DS Forever Desktop*. Update Desktop to clear it.

---

## Stream settings

Open them from the [Menu](Start-Screen-and-Menu#the-menu) on the waiting screen, or from **Settings → Performance → Stream settings**.

You can change the **resolution**, **frame rate**, **bit rate**, **codec** and **sound**. The bit rate goes up to **150 Mbps**; above 50 it says *Needs strong 5/6 GHz Wi-Fi*.

While a stream runs, the Thor keeps its Wi-Fi in low-latency mode and stops searching for PCs. HEVC and AV1 streams recover from a lost picture without waiting for a whole new one.

### Match PC screen to stream

If your PC's screen is bigger than the stream, the game's interface looks tiny on the Thor. With **Match PC screen to stream** on, the PC switches its screen to the stream's resolution, and switches back when the Thor disconnects. It changes only the resolution: your monitor keeps its own refresh rate (from Desktop 0.2.49; before, a 120 Hz screen dropped to the stream's 60, so the game ran at half its frame rate).

It's on by default. Turn it off in Desktop if you don't want your PC's screen to change.

---

## Signing in

Your saved login stays sealed on the Thor. When a stream starts:

1. It goes to the PC over the paired, encrypted link.
2. It's written to WoW's own `login.txt`, readable by your Windows account only.
3. It's deleted about 20 seconds after sign-in starts, 5 minutes at most, or as soon as the Thor disconnects.

No keys are typed into the game. Authenticator challenges stay manual.

---

## Good to know

- WoW shows on the Thor as soon as its window opens, including its login screen.
- Desktop keeps trying to bring WoW to the front for a minute after a stream starts.
- WoW closes itself 5 minutes after the stream ends, unless the PC is in use.
- Desktop updates itself from the releases, checked against `SHA256SUMS`, once no Thor is connected.
- With the Thor on a USB cable, Desktop can install or update DS Forever on it.
- Desktop can start with Windows, if you tick that option.
- Streaming plays all of the PC's sound, not only WoW's.

Sunshine, the streaming server inside Desktop, is bundled unmodified under GPL-3.0. Its source is on each release.

See [Troubleshooting](Troubleshooting#streaming) if a stream won't start.
