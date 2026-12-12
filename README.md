# Foreman - Dirt Town Mod Manager: downloads

An in-game mod manager for **Dirt Town**: browse Nexus Mods in the game, mods install themselves (with the mods they
need), update alerts, mods on/off, an F10 spawner, and the built-in Foreman Mod Loader.

- Mod page: https://www.nexusmods.com/dirttown/mods/235
- Project page: https://finepointinteractive.com/projects/dirttown/foreman/
- By [Finepoint Interactive](https://finepointinteractive.com)

## Download

**[Foreman 1.3.0](https://github.com/DrewAdkins2000/foreman-releases/releases/tag/v1.3.0)**: download `Foreman-1.3.0.zip`,
unzip the whole folder and run `ForemanSetup.exe` from it (keep the `Foreman files` folder beside it).
No administrator rights needed; your installed mods keep working. Remove it any time in Windows Settings > Apps > Foreman.

From 1.2 on, Foreman keeps itself up to date: new versions come from finepointinteractive.com, are checked against their
SHA-256 and install when the game is closed (Settings > Foreman itself).

## Checksums and VirusTotal

| File | SHA-256 | VirusTotal |
|---|---|---|
| `Foreman-1.3.0.zip` (3,617,103 bytes) | `5b79b4aa2f512a5945995b88e6d477f2cde6c16308936b592b78eea40356c172` | scan in progress |
| `ForemanSetup.exe` inside it (1,360,384 bytes) | `969612a793720ccbce8e719bc91edb25f0a6fbbbb7e65b42e55e8cb8bc66ec9b` | scan in progress |

The scan results of each version are added here when they are done; 1.1.1's were 2 / 66 (zip) and 4 / 69 (setup),
all heuristic or machine-learning flags (Google, Ikarus, Microsoft "Wacatac.B!ml", SecureAge), with false-positive
reports sent to all four vendors. Foreman is new and not code-signed yet, and like every game mod loader it puts a
`version.dll` next to the game's exe and works in the game's memory, which is what these heuristics look for.

Check a download yourself: in PowerShell, `Get-FileHash .\Foreman-1.3.0.zip` must print the SHA-256 above.

Copyright (c) 2026 Finepoint Interactive. All rights reserved. Free to use; please link here or to the Nexus page
instead of reuploading.
