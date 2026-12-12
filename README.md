# Foreman - Dirt Town Mod Manager: downloads

An in-game mod manager for **Dirt Town**: browse Nexus Mods in the game, mods install themselves (with the mods they
need), update alerts, mods on/off, an F10 spawner, and the built-in Foreman Mod Loader.

- Mod page: https://www.nexusmods.com/dirttown/mods/235
- Project page: https://finepointinteractive.com/projects/dirttown/foreman/
- By [Finepoint Interactive](https://finepointinteractive.com)

## Download

**[Foreman 1.3.4](https://github.com/DrewAdkins2000/foreman-releases/releases/tag/v1.3.4)**: download `Foreman-1.3.4.zip`,
unzip the whole folder and run `ForemanSetup.exe` from it (keep the `Foreman files` folder beside it).
No administrator rights needed; your installed mods keep working. Remove it any time in Windows Settings > Apps > Foreman.

From 1.2 on, Foreman keeps itself up to date: new versions come from finepointinteractive.com, are checked against their
SHA-256 and install when the game is closed (Settings > Foreman itself).

## Checksums and VirusTotal

| File | SHA-256 | VirusTotal |
|---|---|---|
| `Foreman-1.3.4.zip` (3,589,532 bytes) | `0c2332a4d7a1b547805484caf39e11038cda24f75fc277b7b8a8f9e306ab6234` | [scan in progress](https://www.virustotal.com/gui/file/0c2332a4d7a1b547805484caf39e11038cda24f75fc277b7b8a8f9e306ab6234) |
| `ForemanSetup.exe` inside it (1,226,240 bytes) | `a418d8375cd4ee14ef5f867c0f5eb2b31fb96cec4ab42dca9dfd969d21171fcc` | [scan in progress](https://www.virustotal.com/gui/file/a418d8375cd4ee14ef5f867c0f5eb2b31fb96cec4ab42dca9dfd969d21171fcc) (1.3.2: 1 / 69, SecureAge, a reported false positive) |

The scan results of each version are added here when they are done; 1.1.1's were 2 / 66 (zip) and 4 / 69 (setup),
all heuristic or machine-learning flags (Google, Ikarus, Microsoft "Wacatac.B!ml", SecureAge), with false-positive
reports sent to all four vendors. Foreman is new and not code-signed yet, and like every game mod loader it puts a
`version.dll` next to the game's exe and works in the game's memory, which is what these heuristics look for.

Check a download yourself: in PowerShell, `Get-FileHash .\Foreman-1.3.4.zip` must print the SHA-256 above.

Copyright (c) 2026 Finepoint Interactive. All rights reserved. Free to use; please link here or to the Nexus page
instead of reuploading.
