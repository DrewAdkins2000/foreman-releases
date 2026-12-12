# Foreman - Dirt Town Mod Manager: downloads

An in-game mod manager for **Dirt Town**: browse Nexus Mods in the game, mods install themselves (with the mods they
need), update alerts, mods on/off, an F10 spawner, and the built-in Foreman Mod Loader.

- Mod page: https://www.nexusmods.com/dirttown/mods/235
- Project page: https://finepointinteractive.com/projects/dirttown/foreman/
- By [Finepoint Interactive](https://finepointinteractive.com)

## Download

**[Foreman 1.3.3](https://github.com/DrewAdkins2000/foreman-releases/releases/tag/v1.3.3)**: download `Foreman-1.3.3.zip`,
unzip the whole folder and run `ForemanSetup.exe` from it (keep the `Foreman files` folder beside it).
No administrator rights needed; your installed mods keep working. Remove it any time in Windows Settings > Apps > Foreman.

From 1.2 on, Foreman keeps itself up to date: new versions come from finepointinteractive.com, are checked against their
SHA-256 and install when the game is closed (Settings > Foreman itself).

## Checksums and VirusTotal

| File | SHA-256 | VirusTotal |
|---|---|---|
| `Foreman-1.3.3.zip` (3,589,253 bytes) | `0ee70710527edf684b5de390cffebb67a5f571a838693a71c6ae27435020dda3` | [scan in progress](https://www.virustotal.com/gui/file/0ee70710527edf684b5de390cffebb67a5f571a838693a71c6ae27435020dda3) |
| `ForemanSetup.exe` inside it (1,226,240 bytes) | `cf5dffbc6d1a4fb0b0e8b7a69193dd9eb90334efdbba3e8e2533a28059f3e04e` | [scan in progress](https://www.virustotal.com/gui/file/cf5dffbc6d1a4fb0b0e8b7a69193dd9eb90334efdbba3e8e2533a28059f3e04e) (1.3.2: 1 / 69, SecureAge, a reported false positive) |

The scan results of each version are added here when they are done; 1.1.1's were 2 / 66 (zip) and 4 / 69 (setup),
all heuristic or machine-learning flags (Google, Ikarus, Microsoft "Wacatac.B!ml", SecureAge), with false-positive
reports sent to all four vendors. Foreman is new and not code-signed yet, and like every game mod loader it puts a
`version.dll` next to the game's exe and works in the game's memory, which is what these heuristics look for.

Check a download yourself: in PowerShell, `Get-FileHash .\Foreman-1.3.3.zip` must print the SHA-256 above.

Copyright (c) 2026 Finepoint Interactive. All rights reserved. Free to use; please link here or to the Nexus page
instead of reuploading.
