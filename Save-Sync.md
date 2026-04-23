# Save Sync

Save sync keeps your game saves in sync between multiple devices through your RomM server. Play a game on your Steam Deck, then continue where you left off on your HTPC — your saves travel with you.

## How It Works

The plugin uploads and downloads RetroArch save files (`.srm`) to and from your RomM server. When you start a game, the plugin checks if the server has a newer save and downloads it. When you stop playing, it uploads your updated save.

> **Important:** Save sync (pre-launch download, post-exit upload, conflict detection) only runs when you launch games from the **game detail page** using the plugin's Play button. Launching from context menus, search results, or the recent games shelf bypasses the sync flow. Always open the game page and use the Play button to ensure your saves stay in sync.

The sync uses a three-way comparison to detect changes reliably:
- Your **local save file** on disk
- The **last-sync snapshot** (what the file looked like at the last successful sync)
- The **server save** on RomM

This avoids false conflicts — the plugin can tell if only you changed the save, only the server changed, or both changed.

## Important: Use Your Own RomM Account

Save files in RomM are tied to the authenticated user account. If multiple people share the same RomM account, their saves will overwrite each other. Each person should have their own RomM account with their own credentials configured in the plugin.

## Supported Systems

Save sync currently supports **RetroArch per-game `.srm` saves only**. This covers all systems that use RetroArch cores through RetroDECK:

- NES, SNES, Game Boy, Game Boy Color, Game Boy Advance
- Genesis / Mega Drive, Master System, Nintendo 64
- PlayStation (via RetroArch cores like SwanStation/Beetle PSX)
- Saturn, Dreamcast, PC Engine / TurboGrafx-16
- Neo Geo Pocket, WonderSwan, Atari Lynx

Standalone emulator saves (PCSX2, DuckStation, Dolphin, PPSSPP, melonDS, etc.) are **not yet supported** and are planned for a future update.

## Settings

Open **Save Sync** from the main QAM page to configure sync behavior.

[Screenshot: Save Sync settings page showing auto-sync toggles and conflict mode dropdown]

### Auto Sync

- **Sync before launch** (default: on) — downloads newer saves from the server before starting a game. If the server is unreachable, the game launches with whatever local save exists.
- **Sync after exit** (default: on) — uploads changed saves to the server after closing a game. Shows a toast notification on success.

### Conflict Resolution Mode

When both your local save and the server save have changed since the last sync (a "true conflict"), the plugin needs to decide which version to keep. Choose a mode from the dropdown:

| Mode | Behavior |
| --- | --- |
| **Ask Me** (default) | Conflicts are queued for manual resolution. You choose "Keep Local" or "Keep Server" for each conflict. |
| **Newest Wins** | Compares timestamps — the more recently modified save wins. Good for most users. |
| **Always Upload** | Your local save always wins. Use this if one device is your "primary" and others should follow it. |
| **Always Download** | The server save always wins. Use this if you want the server to be the source of truth. |

> **First sync note:** When a save file has never been synced before and both a local save and a server save exist, the plugin always asks you to choose — regardless of your conflict mode setting. This prevents accidentally overwriting saves on your first sync.

Tap **Sync All Saves Now** to sync saves for all installed ROMs at once. This is useful for:
- Bulk backup before uninstalling ROMs
- Catching up after a period of offline play
- Verifying that all saves are in sync

## Resolving Conflicts

When using "Ask Me" mode, unresolved conflicts appear at the bottom of the Save Sync settings page.

[Screenshot: Conflicts section showing pending conflicts with Keep Local and Keep Server buttons]

Each conflict shows:
- The save filename
- The ROM it belongs to
- When the conflict was detected

Tap **Keep Local** to upload your local save (overwriting the server version) or **Keep Server** to download the server save (overwriting your local file).

Games with pending conflicts can still be launched — they use the existing local save. In "Ask Me" mode, the game detail page shows a "Resolve Conflict" indicator instead of the normal play button until conflicts are resolved.

## Core Switch Warning

When you switch the emulator core for a game (e.g., from mGBA to gpSP for GBA), the plugin detects the change and shows a warning before launching. This is because some cores use incompatible save formats — launching with a different core may overwrite your existing save with data the previous core can't read.

The warning shows which core you're switching from and to. You can:
- **Continue** — launch with the new core (your save may be overwritten)
- **Cancel** — go back and switch the core back before launching

### Per-game override warning (temporary)

You may see a second warning box in the same dialog titled **Per-Game Core Switch Not Working**. This is a temporary notice about a RetroDECK bug (tracked in [#210](https://github.com/danielcopper/decky-romm-sync/issues/210)): per-game core overrides are currently ignored for ROMs whose filenames contain special characters like parentheses (`()`), brackets (`[]`), or other punctuation. For those ROMs, switching the core per-game has no effect — RetroDECK silently falls back to the system-wide core.

**Workaround**: switch the core **system-wide** via the QAM panel (Core Switching) rather than per-game. This second warning will disappear from the dialog once RetroDECK fixes the underlying issue.

### Which cores are compatible?

Most cores for the same system produce compatible `.srm` saves because the save format is defined by the original hardware, not the emulator. However, there are exceptions:

| System | Cores | Compatible? | Notes |
| --- | --- | --- | --- |
| SNES | Snes9x, Supafaust, bsnes | Yes | All dump raw cartridge SRAM identically |
| PSX | Beetle PSX, PCSX ReARMed | Generally yes | Both use RetroArch's `.srm` memory card convention, but verify after switching — historical edge cases exist with memory card handling |
| N64 | Mupen64Plus, ParaLLEl | Generally yes | ParaLLEl-N64 is based on Mupen64Plus-next and shares save logic; save-type auto-detection can occasionally mismatch between cores |
| GBA | mGBA, VBA-M | Generally yes | Minor edge cases with save type detection |
| **GBA** | **mGBA ↔ gpSP** | **No** | **gpSP uses different save type detection; may corrupt saves** |
| **NDS** | **MelonDS ↔ DeSmuME** | **No** | **Completely different save formats** |

> **If in doubt, don't switch cores mid-playthrough.** Before switching, back up your `.srm` file — copy it somewhere safe (e.g. a `saves-backup/` folder). If the new core loads your save correctly, you can delete the backup. If it doesn't, you can restore the backup and switch the core back.

<!-- TODO: Expand this section with more tested core combinations as user reports come in -->

## Failed Syncs

If a sync operation fails (server unreachable, network error, etc.), it appears in the **Failed Syncs** section of the Save Sync settings page. You can:

- Tap **Retry Now** next to individual failed operations
- Tap **Clear All Failed** to dismiss them
- Failed operations are also automatically retried on the next successful server contact

[Screenshot: Failed Syncs section with retry buttons]

On the game detail page, a red indicator appears if a save sync failed for that specific game, with a **Retry** button.

## Offline Behavior

If the RomM server is unreachable when a sync is attempted:
- **Before launch**: the game starts normally with your local save (a toast notification informs you)
- **After exit**: the changed save is queued locally and uploaded automatically when the server is next reachable
- No save data is ever lost due to a failed sync

## Playtime Tracking

The plugin tracks playtime per game. Session start and end times are recorded, and device suspend/resume is accounted for (sleep time is excluded). Playtime is displayed on the game detail page next to the save sync status.

Steam also tracks playtime natively for non-Steam shortcuts, so you'll see playtime in the standard Steam UI as well.

## Save File Location

Save files are stored in your RetroDECK saves directory. The exact path is read from RetroDECK's configuration at runtime — typically:

- **Internal SSD**: `~/retrodeck/saves/{system}/{rom_name}.srm`
- **SD card**: `/run/media/deck/Emulation/retrodeck/saves/{system}/{rom_name}.srm`

## RetroArch Save Sorting Requirement

Save sync expects save files to be organized as `{saves_dir}/{system}/{rom_name}.srm`. This matches the **RetroDECK default** RetroArch configuration:

| RetroArch Setting | Required Value | RetroDECK Default |
| --- | --- | --- |
| Sort Saves into Folders by Content Directory | **ON** | ON |
| Sort Saves into Folders by Core Name | **OFF** | OFF |

> **If you changed these settings in RetroArch, save sync will silently fail to find your save files.** No error is shown — saves simply won't sync.

### What happens with other configurations

RetroArch has four possible save sorting combinations. Only the first one is supported:

| Content Directory | Core Name | Save path | Supported? |
| --- | --- | --- | --- |
| ON | OFF | `saves/gba/game.srm` | Yes |
| OFF | ON | `saves/mGBA/game.srm` | No |
| ON | ON | `saves/gba/mGBA/game.srm` | No |
| OFF | OFF | `saves/game.srm` (flat) | No |

If you use "Sort by Core Name" (alone or combined with Content Directory), your saves end up in a subfolder named after the core (e.g., `mGBA`, `duckstation`, `Mesen`). The plugin does not search these subfolders.

### How to check your settings

In RetroArch: **Settings > Saving**. Look for the two "Sort Saves into Folders" toggles. On a fresh RetroDECK install, they are already set correctly.

### If your saves are already in core-name folders

If you previously played with "Sort by Core Name" enabled, your existing `.srm` files are inside core-named subfolders. You have two options:

1. **Move the files** back to the parent system directory (e.g., move `saves/gba/mGBA/*.srm` to `saves/gba/`)
2. **Change the RetroArch setting** back to Content Directory only (RetroArch will create new save files in the correct location on next launch — but your old saves stay in the core folder)

## RomM Version Compatibility

The plugin requires **RomM >= 4.8.1**. Servers below 4.8.1 are rejected at connection time with a full error page in both the QAM panel and the game detail view. The plugin uses v4.7+ features including server-side device tracking, content hashing, save slots, and `device_syncs` for conflict detection. The 4.8.1 minimum is set because that is the version the plugin has been tested against.

For technical details on how save sync works internally (three-way conflict detection, state schema, session detection), see the [[Save File Sync Architecture]] technical reference.

---

**Previous:** [RetroDECK Path Migration](RetroDECK-Path-Migration) | **Next:** [Troubleshooting](Troubleshooting)
