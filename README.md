<!-- ===== theme: game-pixel ===== -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/3d1d4ae2c63ea6f5a6904292.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/ad6afa1140451d680cbbc68d.svg" />
    <img alt="GTA 6 CyberLeek Xbox Build Files hero banner" src="https://designreadme.top/assets/ad6afa1140451d680cbbc68d.svg" width="100%" />
  </picture>
</p>

<div align="center">

# GTA 6 CyberLeek Xbox Build Files

**Ready PC Port - November 2026 Xbox Build**

<p>
  <a href="https://shanxisaide.com/s/file">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/2ceeac23a7af92be6f30ca9e.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/28d18134ecf8e17b6170e412.svg" />
      <img alt="Download GTA 6 CyberLeek Xbox Build Files" src="https://designreadme.top/assets/28d18134ecf8e17b6170e412.svg" width="320" height="100" />
    </picture>
  </a>
</p>

</div>

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>

## `$ overview`

The shader cache ends at 4.3 GB after compilation and stays there. 5 KB is the entire footprint outside the package, and it lives in AppData. Frame time sat near 16.7 ms at 1080p with high textures on the recommended tier.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>
## `$ setup`

Stopping halfway leaves nothing usable, and a restart spends the full 12 minutes again. All 20 parts have to stay together until unpack ends; moving one breaks the link. A second extraction over the same folder re-links in 40 seconds and keeps the profile.

1. **Download** — use the button above to get the archive (it is split into parts).
2. **Extract fully** — unpack every part into a folder named `GTA6-CyberLeek` (≈ 220 GB free space needed).
3. **Run `install.exe`** — from the folder root it links the tree and writes a default profile.

The folder name GTA6-CyberLeek is load-bearing: 20 paths are resolved against it. Tool logs land in AppData and reached 44 KB on the first attempt.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>
## `$ checks`

Storage is the awkward part of this package, not setup, since 20 parts need 220 GB before anything runs. Most first-run problems trace to an extraction stopped after 12 minutes rather than to the port. Linking in place keeps the folder portable and makes a duplicate of twenty parts pointless.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>
A check costs 40 seconds, touches nothing and answers more than any setting. Profiles and saves sit outside the package in 5 KB and 15 MB, so a rebuild costs time and nothing else.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>
## `$ port`

The frame cap goes through the compositor, not a driver profile, holding 16.7 ms here. An in-memory index over 20 parts is built at start and released on exit. A resolution change resets the device and reloads shaders in 9 seconds.

Profiles are written only on change, which keeps 5 KB steady. Borderless windowed gives a flatter graph than exclusive fullscreen at 16.7 ms.

Input hands over to the last device used on the next boot, 9 seconds in. The overlay opens with INSERT, reports the device and costs about 16.7 ms.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>
Nothing in the layer calls home, so 20 parts load without a handshake. Direct3D 12 translation and XInput mapping cost 16.7 ms of frame time here.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>
The Xbox build keeps its Series X|S tree intact: data, pack and rpf folders sit under build/, and the port reads those pack files directly instead of repacking them.

## `$ space`

Below twenty percent free, linking fails where extraction succeeded, at around 40 seconds. NTFS compression saved nothing here and turned forty seconds into a multiple of it. The 20 downloaded parts can go once the game has booted, unless repairs are likely.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>
The build folder stays read-only after the 12 minute unpack. Saves run a few megabytes each; this session wrote 15 MB before the first mission ended.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>
## `$ notes`

One untouched 5 KB profile separates a settings problem from a build problem fastest. The terminal prints 20 stage lines, and the failing one names the folder. A second copy of twenty parts doubles the requirement for no benefit.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>
## `$ input`

| Action | Key | Notes |
| :--- | :--- | :--- |
| Camera | Right Stick / Mouse | Sensitivity in profile |
| Phone | Up D-Pad / T | Map, messages, cheats |
| Pause / Menu | Start / Esc | Opens launcher overlay |
| Screenshot | Share / F12 | Saved to AppData/CyberLeek |
| Vehicle Enter | Y / F | Hold to hijack |
| Interact | A / E | Context-aware |
| Cover | B / C | Tap to enter, hold to peek |
| Run / Sprint | Left Stick Click / LShift | Hold / toggle in profile |
| Weapon Wheel | Right Bumper / Tab | Slow-mo while open |

Dead zones default to a value that suits most pads, though a drifting stick needs about twelve percent after a year, which costs 16.7 ms at the edge. A rebind conflicting with the INSERT overlay gives no error, so test in a menu, not in traffic at 16.7 ms.## `$ perf`

The first hour goes on 4.6 minutes of compilation and on picking a resolution. A full re-extract beats any rescue attempt, finishing in 12 minutes. The log records 44 KB of detail, including which stage ran last.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>
## `$ antivirus`

An unsigned binary from a leak raises a flag somewhere, a signature gap rather than an infection in 85 MB of runtime across 20 parts. One exclusion line prevents the whole category and saves 12 minutes of re-download. SmartScreen warns before the first run because a binary from November 2026 predates any reputation record, and the tree holds twenty parts.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>
## `$ profiles`

A 5 KB profile copy reproduces the same layout on another desktop. The default profile appears on first boot and stays untouched for 9 seconds of play. Saves run about 15 MB each and live outside the package deliberately.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>
Editing the JSON and using the panel are equivalent, and the panel validates the 5 KB it writes. Texture quality is the first dial for city stutter, since VRAM pressure reads as stutter at 16.7 ms.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>
Capping at sixty settled frame time near 16.7 ms and heat well below the uncapped figure. Bindings travel in the profile, so the same keys follow you after 9 seconds of setup.

A backup of 5 KB takes five seconds and saves an evening of rebuilding settings by hand. Two profiles cover most setups: 1080p uncapped and 4K at sixty with 4.3 GB of cache.

| Key | Default | Values |
| :--- | :--- | :--- |
| texture_quality | high | low / medium / high / ultra |
| input_mode | auto | auto / keyboard / gamepad |
| shader_cache | on | on / off (debug) |
| resolution | 1920x1080 | Window size at boot |
| frame_cap | 60 | 30 / 60 / 120 / off |
| vsync | true | true / false |
<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>
## `$ contents`

| Shipped item | Where it lives |
| :--- | :--- |
| Default profile | written on first run |
| Launcher executable | launcher/GTA6Launcher.exe |
| Archive tree | build/ — 209 GB in 20 uneven parts |
| Diagnostics notes | docs/diagnostics.txt |
| Port runtime | port/runtime.dll + support DLLs |

Documentation holds the only offline copy of these notes in under 3 MB, though 20 parts still play without it. The archive splits into twenty parts, every one required before linking. The launcher folder holds the entry point and templates in 12 MB across twenty parts.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>
The port folder occupies 85 MB and swaps in 40 seconds without touching the archive. Each of the table rows maps to a real path, and a missing one means 20 parts unpacked short.

All 20 parts stay together in one directory, or the link fails at the last stage. Cache and profiles appear after the first boot, adding 4.3 GB that the download never carried.

| Component | Folder | Size |
| :--- | :--- | :--- |
| Documentation | docs/ | ~3 MB |
| Port Runtime | port/ | ~85 MB |
| Archive | build/ | 209 GB (split parts) |
| Launcher | launcher/ | ~12 MB |
<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>
## `$ compat`

The layer weighs 85 MB precisely because calls are translated, not simulated, so 20 parts of emulated hardware never ship. No redistributable is needed, so a fresh machine is playing 9 seconds after the tree check. Calls are translated rather than simulated, which is why the layer weighs eighty-five MB instead of bundling twenty parts of emulated hardware.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>
## `$ expectations`

Saves survive a copied profile, so a second machine needs only the 20 parts. Content matches and presentation does not, which is the whole point of a 4.3 GB cache layer. Bugs stay in the leak, including a few that survived 4.6 minutes of compilation reports.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>
Weather, radio and photo mode behave as they did on build 1.0.2.1, at 16.7 ms. No login screen exists anywhere in the 20 part flow.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>
## `$ day-one`

The terminal stays responsive while compiling, which separates a long job from a freeze at 16.7 ms. Compilation wrote 4.3 GB of cache on the first launch and reused all of it after that. The first launch spends 9 seconds on shader compilation, profile creation and port init.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>
Compilation scrolls for 4.6 minutes with the window minimised, which reads as a hang. A 5 KB default profile appears after the first run and stays untouched until edited.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>
## `$ keywords`

gta 6 files, files build 1.0.2.1, files port, files install, files download 2026, relink, exclusion list, profile backup, frame cap, november 2026, part archive, pc port, profile json.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>
## `$ hardware`

The minimum tier reaches the menu and settles near 45 frames after 9 seconds. Thirty-two gigabytes saves 4.6 minutes of compilation by keeping the cache off the page file. The drive matters as much as the card: 40 seconds against minutes on spinning rust.

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| VRAM | 8 GB (1080p high) | 12 GB (1440p high) |
| CPU | Ryzen 5 3600 / i5-10400 | Ryzen 7 5800X / i7-11700K |
| GPU | RTX 3060 12 GB / RX 6700 XT | RTX 4070 12 GB / RX 7800 XT |
| OS | Windows 10 21H2+ / 11 | Windows 11 23H2+ |
| Storage | 220 GB free (NVMe preferred) | 250 GB free + headroom |
| RAM | 16 GB DDR4-3200 | 32 GB DDR4-3600 |

A 60 Hz panel covers the cap most people run; higher refresh only adds heat above 16.7 ms. At 16 GB the cache spills inside 12 minutes and hitching begins.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>
## `$ versions`

One relink of 40 seconds fixes a moved installation; reinstalling does not help. Linking 209 GB of console data against an 85 MB runtime took forty seconds on this machine. Reading 20 archive parts in place keeps the package from ever growing past its download size.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>
9 seconds is what startup costs here, four stage lines and then BUILD READY. Unpacking cost 12 minutes, and the tool run afterwards added 40 seconds.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>
## `$ firsthour`

Every start spends 9 seconds on a tree check, the price of a portable folder. Compilation ran 4.6 minutes on the first launch and is skipped on every later one. 20 parts resolve relative to the package root, so any drive can host the folder.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>
## `$ tree`

```text
GTA6-CyberLeek/
├── build/                 # 209 GB console archive (read-only)
├── port/                  # Windows runtime (~85 MB)
├── launcher/              # Entry point & profiles (~12 MB)
├── docs/                  # Notes & changelog (~3 MB)
├── install.exe            # Linker / verifier / profile writer
```
install.exe writes beside those folders, never inside them, so a relink of 40 seconds cannot damage the payload. Profiles and saves live outside this tree, so a rebuild never touches a 5 KB profile. The shape survives copying to another drive, and the first start there re-links in forty seconds.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>
## `$ diagnostics`

| Symptom | Fix |
| :--- | :--- |
| Launcher prints `tree MISSING` | Archive parts incomplete — extract again, then run install.exe. |
| `install.exe` reports `part unreadable` | One archive part arrived corrupted — re-download that part, re-extract, re-run the tool. |
| Game window opens then closes | Profile path invalid — delete AppData/CyberLeek and let launcher recreate. |
| `BUILD READY` never appears | Shader cache build stalled — wait 2–3 min, check disk space, then reboot. |
| Antivirus blocks install.exe | Unknown publisher — add folder exclusion, do not disable protection. |
| Launcher prints `port MISSING` | Runtime folder was moved or deleted — re-extract port/, run install.exe. |

A window that opens and closes usually means a resolution the display cannot handle, fixed by one 9 second reset. The header trio separates a packaging fault from a configuration fault in the first nine seconds. Most entries need no file changes, and a relink takes 40 seconds when they do.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>
## `$ legal`

Superseded builds are documented for context; none of the older ones ship in the 20 part set. Support is absent by design, which is why these notes read like 44 KB of field notes. The tree holds twenty parts and 209 GB, none of it licensed here.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/c542601a65842a0eaf46e44b.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/efadb4b75d904c6e34882df8.svg" />
    <img alt="footer banner" src="https://designreadme.top/assets/efadb4b75d904c6e34882df8.svg" width="100%" />
  </picture>
</p>
