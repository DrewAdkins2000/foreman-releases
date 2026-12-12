# Foreman - Dirt Town Mod Manager: downloads

An in-game mod manager for **Dirt Town**: browse Nexus Mods in the game, mods install themselves (with the mods they
need), update alerts, mods on/off, an F10 spawner, and the built-in Foreman Mod Loader.

- Mod page: https://www.nexusmods.com/dirttown/mods/235
- Project page: https://finepointinteractive.com/projects/dirttown/foreman/
- By [Finepoint Interactive](https://finepointinteractive.com)

## Download

**[Foreman 1.3.2](https://github.com/DrewAdkins2000/foreman-releases/releases/tag/v1.3.2)**: download `Foreman-1.3.2.zip`,
unzip the whole folder and run `ForemanSetup.exe` from it (keep the `Foreman files` folder beside it).
No administrator rights needed; your installed mods keep working. Remove it any time in Windows Settings > Apps > Foreman.

From 1.2 on, Foreman keeps itself up to date: new versions come from finepointinteractive.com, are checked against their
SHA-256 and install when the game is closed (Settings > Foreman itself).

## Checksums and VirusTotal

| File | SHA-256 | VirusTotal |
|---|---|---|
| `Foreman-1.3.2.zip` (3,569,449 bytes) | `141d3a51585a5c6798763a25f03348b78cf6070b69dadde41fbb156e31d359ec` | [0 / 66 engines](https://www.virustotal.com/gui/file/141d3a51585a5c6798763a25f03348b78cf6070b69dadde41fbb156e31d359ec) |
| `ForemanSetup.exe` inside it (1,218,048 bytes) | `f1dce9f74be55016786a72f553e15a78ea21cf7672581ab6d983caedce304893` | [1 / 69 engines](https://www.virustotal.com/gui/file/f1dce9f74be55016786a72f553e15a78ea21cf7672581ab6d983caedce304893) (SecureAge, a false positive we have reported) |

The scan results of each version are added here when they are done; 1.1.1's were 2 / 66 (zip) and 4 / 69 (setup),
all heuristic or machine-learning flags (Google, Ikarus, Microsoft "Wacatac.B!ml", SecureAge), with false-positive
reports sent to all four vendors. Foreman is new and not code-signed yet, and like every game mod loader it puts a
`version.dll` next to the game's exe and works in the game's memory, which is what these heuristics look for.

Check a download yourself: in PowerShell, `Get-FileHash .\Foreman-1.3.2.zip` must print the SHA-256 above.

Copyright (c) 2026 Finepoint Interactive. All rights reserved. Free to use; please link here or to the Nexus page
instead of reuploading.
