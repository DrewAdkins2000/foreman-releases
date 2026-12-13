# Foreman - Dirt Town Mod Manager: downloads

An in-game mod manager for **Dirt Town**: browse Nexus Mods in the game, mods install themselves (with the mods they
need), update alerts, mods on/off, an F10 spawner, and the built-in Foreman Mod Loader.

- Mod page: https://www.nexusmods.com/dirttown/mods/235
- Project page: https://finepointinteractive.com/projects/dirttown/foreman/
- By [Finepoint Interactive](https://finepointinteractive.com)

## Download

**[Foreman 2.0.2](https://github.com/DrewAdkins2000/foreman-releases/releases/tag/v2.0.2)**: download `Foreman-2.0.2.zip`,
unzip the whole folder and run `ForemanSetup.exe` from it (keep the `Foreman files` folder beside it).
No administrator rights needed; your installed mods keep working. Remove it any time in Windows Settings > Apps > Foreman.

From 1.2 on, Foreman keeps itself up to date: new versions come from finepointinteractive.com, are checked against their
SHA-256 and install when the game is closed (Settings > Foreman itself).

## Checksums and VirusTotal

| File | SHA-256 | VirusTotal |
|---|---|---|
| `Foreman-2.0.2.zip` (3,700,410 bytes) | `6a0a246308cc06606a5258557af0c2d93025c6560dd1b6096189857250740ec4` | [scan in progress](https://www.virustotal.com/gui/file/6a0a246308cc06606a5258557af0c2d93025c6560dd1b6096189857250740ec4) |
| `ForemanSetup.exe` inside it (1,226,240 bytes) | `e044ea0670160c2e3ee5465f8a976c519e90d1282501cf8ffad4e63ab7bbf21d` | [scan in progress](https://www.virustotal.com/gui/file/e044ea0670160c2e3ee5465f8a976c519e90d1282501cf8ffad4e63ab7bbf21d) (1.3.2: 1 / 69, SecureAge, a reported false positive) |

The scan results of each version are added here when they are done; 1.1.1's were 2 / 66 (zip) and 4 / 69 (setup),
all heuristic or machine-learning flags (Google, Ikarus, Microsoft "Wacatac.B!ml", SecureAge), with false-positive
reports sent to all four vendors. Foreman is new and not code-signed yet, and like every game mod loader it puts a
`version.dll` next to the game's exe and works in the game's memory, which is what these heuristics look for.

Check a download yourself: in PowerShell, `Get-FileHash .\Foreman-2.0.2.zip` must print the SHA-256 above.

Copyright (c) 2026 Finepoint Interactive. All rights reserved. Free to use; please link here or to the Nexus page
instead of reuploading.
