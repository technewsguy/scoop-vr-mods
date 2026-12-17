# VR mods – a Scoop bucket

Install and update technewsguy's VR projects with [Scoop](https://scoop.sh) or [UniGetUI](https://github.com/marticliment/UniGetUI) (formerly WingetUI).

| Package | What it is |
|---|---|
| `nslt-vr` | [NSLT-VR](https://github.com/technewsguy/NSLT-VR): VR mod for **New Super Lucky's Tale** (Steam) |
| `rollingquest-vr` | [Rolling Quest VR](https://github.com/technewsguy/RollingQuest-VR): VR mod for **Rolling Quest** (itch.io) |
| `shmcd-vr` | [SHMCD-VR](https://github.com/technewsguy/SHMCD-VR): VR mod for **SUPERHOT: MIND CONTROL DELETE** (Steam) |
| `fez-vr` | [FEZ-VR](https://github.com/technewsguy/FEZ-VR): VR mod for **FEZ** (Steam), the game as a 3D diorama |
| `superspec-vr` | [SuperSpec-VR](https://github.com/technewsguy/SuperSpec-VR): VR mod for **SuperSpec Rallycross** (Steam), chase and cockpit views |
| `gw3-vr` | [GW3-VR](https://github.com/technewsguy/GW3-VR): VR mod for **Geometry Wars 3: Dimensions Evolved** (Steam), stereo 3D with head tracking |
| `smashhit-vr` | [SmashHit-VR](https://github.com/technewsguy/SmashHit-VR): VR mod for **Smash Hit**, plays the Gear VR build on PC VR (bring your own APK) |

New releases of each project show up here automatically within a few hours.

## UniGetUI

1. **Settings → Package managers → Scoop.** If Scoop isn't installed yet, UniGetUI offers to install it.
2. Under **Buckets**, add a bucket named `vrmods` with the URL `https://github.com/technewsguy/scoop-vr-mods`.
3. Search for `nslt-vr`, `rollingquest-vr`, `shmcd-vr`, `fez-vr`, `superspec-vr`, `gw3-vr` or `smashhit-vr` and install. Updates and uninstalls then work like any other package.

## Command line

```powershell
scoop bucket add vrmods https://github.com/technewsguy/scoop-vr-mods
scoop install vrmods/nslt-vr
scoop install vrmods/rollingquest-vr
scoop install vrmods/shmcd-vr
scoop install vrmods/fez-vr
scoop install vrmods/superspec-vr
scoop install vrmods/gw3-vr
scoop install vrmods/smashhit-vr
```

## What each package does

**nslt-vr**
- Finds New Super Lucky's Tale through your Steam libraries and runs NSLT-VR's installer.
- Play with the **New Super Lucky's Tale VR** shortcut.
- Start menu: **NSLT-VR - Add to Steam** adds the VR version to your Steam/SteamVR library with artwork. Steam closes and restarts while it runs.
- Game somewhere unusual? Set `NSLTVR_GAMEDIR` to its folder.

**rollingquest-vr**
- Finds your Rolling Quest folder. It looks in the itch app's folder and the usual places, or asks you to pick it, and then remembers it.
- Installs the mod and BepInEx into that folder.
- Start menu: **Rolling Quest VR - Add to Steam** adds **Rolling Quest VR** to Steam/SteamVR with artwork, plus a desktop shortcut.
- To use a specific folder, set `ROLLINGQUEST_DIR`.

**shmcd-vr**
- Finds SUPERHOT: MIND CONTROL DELETE through your Steam libraries and runs SHMCD-VR's installer (BepInEx 5 x86, the mod, VR switched on in the game data).
- Needs **Python 3** once for that last step (Scoop suggests `main/python`); originals are kept as `*.orig`.
- Start SteamVR, then the game. Start menu: **SHMCD-VR - Add to Steam** adds **SUPERHOT: MIND CONTROL DELETE VR** to Steam/SteamVR with artwork. Steam closes and restarts while it runs.
- Game somewhere unusual? Set `SHMCDVR_GAMEDIR` to its folder.

**fez-vr**
- Finds FEZ through your Steam libraries and adds the mod next to `FEZ.exe` (FEZ's own files are not changed).
- The first install adds **FEZ VR** to Steam and SteamVR with FEZ's artwork, plus desktop / Start menu shortcuts. Steam closes and restarts once; updates don't restart it.
- Play **FEZ VR**; regular FEZ stays flat. Game somewhere unusual? Set `FEZVR_GAMEDIR` to its folder.

**superspec-vr**
- Finds SuperSpec Rallycross through your Steam libraries and installs the mod with the BepInEx 6 mod loader (the game's own files are not changed).
- Play from Steam's normal **SuperSpec Rallycross** entry; it's listed in SteamVR's VR tab after Steam next restarts. The first start takes a minute or two.
- Game somewhere unusual? Set `SSVR_GAMEDIR` to its folder.

**gw3-vr**
- Finds Geometry Wars 3: Dimensions Evolved through your Steam libraries and adds the mod next to `GW3.exe` (a `d3d9.dll`; the game's own files are not changed, and another mod's `d3d9.dll` is kept and put back on uninstall).
- Start SteamVR, then play from Steam's normal **Geometry Wars 3** entry; it's listed in SteamVR's VR tab after Steam next restarts. Without a headset it's the normal flat game.
- PlayStation 4 controller: turn Steam Input off for the game. Settings are in `gw3vr.ini` in the game folder and survive updates.
- Game somewhere unusual? Set `GW3VR_GAMEDIR` to its folder.

**smashhit-vr**
- Installs SmashHit-VR with **Smash Hit VR** and **Smash Hit VR - Add to Steam** in the Start menu.
- Copy your own Smash Hit Gear VR APK to the install folder as `game.apk`. Scoop shows the path after installing.
- **Smash Hit VR - Add to Steam** adds **Smash Hit VR** to Steam/SteamVR, with artwork made from your APK (frames of the game with its own logo). Steam closes and restarts while it runs.
- The APK is kept when SmashHit-VR updates or is uninstalled.
- Had the old `shattervr` package (now deprecated)? `scoop uninstall shattervr`, then `scoop install vrmods/smashhit-vr`: your APK and progress carry over.

**Updating and uninstalling:** updating the mods replaces only the mod files. Uninstalling removes them from the game folder again. A Steam entry added with "Add to Steam" is removed in Steam: right-click it > *Manage* > *Remove non-Steam game*.

## Support

These are free, unofficial fan projects. If you enjoy them: [ko-fi.com/technewsguy](https://ko-fi.com/technewsguy)
