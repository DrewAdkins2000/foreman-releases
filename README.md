# Foreman - Dirt Town Mod Manager: downloads

An in-game mod manager for **Dirt Town**: browse Nexus Mods in the game, mods install themselves (with the mods they
need), update alerts, mods on/off, an F10 spawner, and the built-in Foreman Mod Loader.

- Mod page: https://www.nexusmods.com/dirttown/mods/235
- Project page: https://finepointinteractive.com/projects/dirttown/foreman/
- By [Finepoint Interactive](https://finepointinteractive.com)

## Download

**[Foreman 2.0.0](https://github.com/DrewAdkins2000/foreman-releases/releases/tag/v2.0.0)**: download `Foreman-2.0.0.zip`,
unzip the whole folder and run `ForemanSetup.exe` from it (keep the `Foreman files` folder beside it).
No administrator rights needed; your installed mods keep working. Remove it any time in Windows Settings > Apps > Foreman.

From 1.2 on, Foreman keeps itself up to date: new versions come from finepointinteractive.com, are checked against their
SHA-256 and install when the game is closed (Settings > Foreman itself).

## Checksums and VirusTotal

| File | SHA-256 | VirusTotal |
|---|---|---|
| `Foreman-2.0.0.zip` (3,685,686 bytes) | `3be313cd20d8fe8e4e806ac3f1fbff47ff82d93cc0fbb4477bea68b223b11f7b` | [scan in progress](https://www.virustotal.com/gui/file/3be313cd20d8fe8e4e806ac3f1fbff47ff82d93cc0fbb4477bea68b223b11f7b) |
| `ForemanSetup.exe` inside it (1,226,240 bytes) | `448d609873b846d3189956ef2015c5b01066918b0106abad4e37cfba66c95f42` | [scan in progress](https://www.virustotal.com/gui/file/448d609873b846d3189956ef2015c5b01066918b0106abad4e37cfba66c95f42) (1.3.2: 1 / 69, SecureAge, a reported false positive) |

The scan results of each version are added here when they are done; 1.1.1's were 2 / 66 (zip) and 4 / 69 (setup),
all heuristic or machine-learning flags (Google, Ikarus, Microsoft "Wacatac.B!ml", SecureAge), with false-positive
reports sent to all four vendors. Foreman is new and not code-signed yet, and like every game mod loader it puts a
`version.dll` next to the game's exe and works in the game's memory, which is what these heuristics look for.

Check a download yourself: in PowerShell, `Get-FileHash .\Foreman-2.0.0.zip` must print the SHA-256 above.

Copyright (c) 2026 Finepoint Interactive. All rights reserved. Free to use; please link here or to the Nexus page
instead of reuploading.
