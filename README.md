# Foreman - Dirt Town Mod Manager: downloads

An in-game mod manager for **Dirt Town**: browse Nexus Mods in the game, mods install themselves (with the mods they
need), update alerts, mods on/off, an F10 spawner, and the built-in Foreman Mod Loader.

- Mod page: https://www.nexusmods.com/dirttown/mods/235
- Project page: https://finepointinteractive.com/projects/dirttown/foreman/
- By [Finepoint Interactive](https://finepointinteractive.com)

## Download

**[Foreman 1.1.1](https://github.com/DrewAdkins2000/foreman-releases/releases/tag/v1.1.1)**: download `Foreman-1.1.1.zip`,
unzip the whole folder and run `ForemanSetup.exe` from it (keep the `Foreman files` folder beside it).
No administrator rights needed; your installed mods keep working. Remove it any time in Windows Settings > Apps > Foreman.

## Checksums and VirusTotal

| File | SHA-256 | VirusTotal |
|---|---|---|
| `Foreman-1.1.1.zip` (3,430,878 bytes) | `cfb4accb685cc5074005d77ca6132802a7d79e1cfb1047e9953068080bcd06c1` | [2 / 66](https://www.virustotal.com/gui/file/cfb4accb685cc5074005d77ca6132802a7d79e1cfb1047e9953068080bcd06c1) |
| `ForemanSetup.exe` inside it (1,318,400 bytes) | `907f4e6856ffe99792bf0b277f53d3c158907f711b5d7f6c0efba2f216abace3` | [4 / 69](https://www.virustotal.com/gui/file/907f4e6856ffe99792bf0b277f53d3c158907f711b5d7f6c0efba2f216abace3) |

Results as of 11 December 2026. The engines that flag it, and what they report:

| Engine | Result |
|---|---|
| Google | Detected |
| Ikarus | Trojan.Win64.Krypt |
| Microsoft | Trojan:Win32/Wacatac.B!ml |
| SecureAge | Malicious |

**Why it is flagged.** These are heuristic and machine-learning guesses, not matches to known malware (the `!ml`
in Microsoft's name means "machine learning"). Foreman is new and not code-signed yet, and like every game mod loader
it puts a `version.dll` next to the game's exe and hooks the game in memory, which is what these heuristics look for.
The other 62+ engines find nothing. False-positive reports have been sent to all four vendors; this page will be
updated when they answer.

Check a download yourself: in PowerShell, `Get-FileHash .\Foreman-1.1.1.zip` must print the SHA-256 above.

Copyright (c) 2026 Finepoint Interactive. All rights reserved. Free to use; please link here or to the Nexus page
instead of reuploading.
