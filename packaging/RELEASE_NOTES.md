<div align="center"><img src="https://raw.githubusercontent.com/Pencea-Flavius/OldGenCraft/main/.github/assets/splash.gif" width="640" alt="Minecraft: Old-Gen Edition"></div>

A small update: a fall damage fix for all platforms, Gamma for the Wii and the Xbox, two fixes for the 3DS, and a GameCube that starts from an SD card with Swiss.

> [!NOTE]
> **The PlayStation 2 and GameCube files were replaced on December 30.** If you downloaded one of them before, please download it again. The other platforms did not change.

## Downloads

| Platform | File | Status |
|---|---|---|
| **PSP** | `Minecraft-Old-Gen-Edition-v2.1.2-PSP.zip` | Stable |
| **PlayStation 2** | `Minecraft-Old-Gen-Edition-v2.1.2-PS2.zip` | Playable |
| **Android** 2.0 and newer | `Minecraft-Old-Gen-Edition-v2.1.2-Android.apk` | Playable |
| **PC (Linux)** | `Minecraft-Old-Gen-Edition-v2.1.2-PC-Linux-x86_64.zip` | Playable |
| **Wii** | `Minecraft-Old-Gen-Edition-v2.1.2-Wii.zip` | Playable |
| **Nintendo 3DS** | `Minecraft-Old-Gen-Edition-v2.1.2-3DS.cia` (install with FBI), or the `.zip` for the Homebrew Launcher | Playable |
| **GameCube** | `Minecraft-Old-Gen-Edition-v2.1.2-GameCube-WIP.zip` | 🚧 Work in progress |
| **Xbox** (the first one) | `Minecraft-Old-Gen-Edition-v2.1.2-Xbox-WIP.zip` | 🚧 Work in progress |

Each zip has a `README.txt` with the install steps.

> [!IMPORTANT]
> **You need to own Minecraft: Java Edition.** The PC version does not include its textures, sounds and music: the `README.txt` in the zip shows how to get them from your own copy.

> [!WARNING]
> **The GameCube build has not been tested much, and the Xbox one has only run in an emulator.** Expect bugs, and please report them.

**Updating from any 2.x version?** Your worlds still open. Back up your `saves` folder, then copy the new version over the old one. Worlds from v1.x and from Pocket Edition do not open.

## Changed since 2.1.1

**All platforms**
- Falling into water, still or flowing, no longer hurts. This was added on December 29, after the first upload of 2.1.2: if you downloaded it before that, please download it again.

**Wii and Xbox**
- Settings > Graphics has Gamma instead of Brightness. It makes the whole picture lighter or darker, and starts at 50%.

**Nintendo 3DS**
- Turning the camera with the stylus no longer presses the buttons or the hotbar by accident. They now react when you lift the stylus, and only if you did not drag it.
- Skin packs work in the installed version (`.cia`).

**GameCube** (new file on December 30)
- Starting the `.iso` from an SD card with Swiss works now, tested on a real GameCube. Before, it stopped at a black screen. The card must be FAT32, not exFAT. This was also added after the first upload.
- Exit Game goes back to Swiss, if Swiss is on the SD card too (`ipl.dol`, `boot.dol`, `autoexec.dol` or `swiss*.dol`, not in a folder). Tested on a real GameCube too.
- An SD card in a memory card slot adapter (GC2SD, SD Gecko) is found now, tested on a real GameCube. Before, only SD2SP2 worked.
- If the game cannot find its disc, it now tells you what to do.
- The `.iso` also starts when Swiss boots it through the console's own menu.
- Bats and other mobs should no longer lose their texture after a long session.

**PlayStation 2** (new file on December 30)
- 60 FPS is on by default, so the camera reacts faster. If you already have an `options.txt`, turn it on in Settings > Graphics.
- A missed read of the controller no longer stops the camera for a moment.
- It should start from an SD card inside a memory card (MMCE), and from newer versions of wLaunchELF.
- PCSX2 on Windows should find the `data` folder now.
- **Not confirmed yet:** all of this was only tested in PCSX2, so we do not know if it fixes the camera delay or the freeze at the start on a real PS2. Please tell us in the issues if it is better, the same or worse.

**README**
- What Gamma, Brightness and Widescreen do on each platform. On a 16:9 TV the world gets wider and the menus stay the same, on purpose: they are pixel perfect.

Coming from 2.1.0 or older? The [2.1.1 notes](https://github.com/Pencea-Flavius/OldGenCraft/releases/tag/v2.1.1) list the crash fixes, and this version has them too.
