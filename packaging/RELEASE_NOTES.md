<div align="center"><img src="https://raw.githubusercontent.com/Pencea-Flavius/OldGenCraft/main/.github/assets/splash.gif" width="640" alt="Minecraft: Old-Gen Edition"></div>

Crash fixes for the PSP-1000, PS2, 3DS and Xbox, and every other fix since the first 2.1.0. If you downloaded 2.1.0 again after it came out, you may already have some of them.

## Downloads

| Platform | File | Status |
|---|---|---|
| **PSP** | `Minecraft-Old-Gen-Edition-v2.1.1-PSP.zip` | Stable |
| **PlayStation 2** | `Minecraft-Old-Gen-Edition-v2.1.1-PS2.zip` | Playable |
| **Android** 2.0 and newer | `Minecraft-Old-Gen-Edition-v2.1.1-Android.apk` | Playable |
| **PC (Linux)** | `Minecraft-Old-Gen-Edition-v2.1.1-PC-Linux-x86_64.zip` | Playable |
| **Wii** | `Minecraft-Old-Gen-Edition-v2.1.1-Wii.zip` | Playable |
| **Nintendo 3DS** | `Minecraft-Old-Gen-Edition-v2.1.1-3DS.cia` (install with FBI), or the `.zip` for the Homebrew Launcher | Playable |
| **GameCube** | `Minecraft-Old-Gen-Edition-v2.1.1-GameCube-WIP.zip` | 🚧 Work in progress |
| **Xbox** (the first one) | `Minecraft-Old-Gen-Edition-v2.1.1-Xbox-WIP.zip` | 🚧 Work in progress |

Each zip has a `README.txt` with the install steps.

> [!IMPORTANT]
> **You need to own Minecraft: Java Edition.** The PC version does not include its textures, sounds and music: the `README.txt` in the zip shows how to get them from your own copy.

> [!WARNING]
> **The GameCube build has not been tested much, and the Xbox one has only run in an emulator.** Expect bugs, and please report them.

**Updating from 2.0.0 or 2.1.0?** Your worlds still open. Back up your `saves` folder, then copy the new version over the old one. Worlds from v1.x and from Pocket Edition do not open.

## Fixed

**All platforms**
- A new world no longer crashes when the memory is free but in small pieces.
- A dead bush looks the same from both sides.
- Large GUI Size: the crafting menu has a wider row and a full-size grid.
- The right pictures behind the title menu.

**PSP**
- PSP-1000: no more crash in the jungle when a mob spawns with the memory full.

**PlayStation 2**
- A crash that could happen with a lot of terrain in view.
- The camera answers the stick a little sooner. Still feels late? Try Settings > Graphics > 60 FPS.

**Nintendo 3DS**
- Leaving the Luma menu no longer freezes the console.
- Writing on a sign no longer crashes the game.
- Menus on the bottom screen no longer show a wrong first frame.
- The Circle Pad Pro option is gone: it never worked. If you have one and can make it work, please open a pull request.

**Wii**
- A Classic Controller's sticks reach all the way, so sprinting works and the camera is not slow.
- Plants are no longer mirrored from behind.

**GameCube**
- It checks the SD card before trusting it, and says why it cannot save.

**Xbox**
- No more freeze when the End portal opens.
- No more flicker at 60 FPS when a frame takes too long.
- Plants are no longer mirrored from behind.

**Android**
- Sprinting goes on when you press jump.
