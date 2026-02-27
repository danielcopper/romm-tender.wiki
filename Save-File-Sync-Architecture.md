# Save File Sync Architecture

## Overview

decky-romm-sync provides bidirectional save file synchronization between RetroDECK and a self-hosted RomM server. Saves are uploaded after play sessions and downloaded before game launch, enabling seamless multi-device play.

The initial implementation covers **RetroArch per-game `.srm` saves only**. This includes all systems that use RetroArch cores via RetroDECK (NES, SNES, GB, GBC, GBA, Genesis, N64, PSX via RetroArch cores, Saturn, Dreamcast, PC Engine, and more). Standalone emulator saves (PCSX2, DuckStation, Dolphin, PPSSPP, melonDS, etc.) are deferred to Phase 7.

## RomM Save API (v4.6.1)

Verified against RomM v4.6.1.

| Endpoint | Method | Notes |
|---|---|---|
| `/api/saves?rom_id={id}` | GET | Returns **plain array** (not paginated envelope). Each item has: id, rom_id, file_name, file_size_bytes, download_path, created_at, updated_at, emulator, etc. |
| `/api/saves/{id}` | GET | Returns single save metadata JSON (no binary content) |
| `/api/saves?rom_id={id}&emulator={emulator}` | POST | Upload via multipart `saveFile` field. **Upserts** by filename — same file_name + rom_id + user_id updates in place (ID preserved). |
| `/api/saves/{id}` | PUT | Update existing save file + metadata |
| `{download_path}` | GET | Binary download using URL from save metadata. Must URL-encode spaces (`%20`) and parentheses (`%28`/`%29`). |

**Not available in 4.6.1:**
- `GET /api/saves/{id}/content` — returns 404; use `download_path` from save metadata instead
- `content_hash` field — not in SaveSchema; use hybrid timestamp + download-and-hash detection
- Server-side conflict detection (no HTTP 409 responses)
- `device_id` param — accepted but ignored on POST /api/saves

## Device Registration

Each machine running the plugin registers as a device with the RomM server. This allows RomM to track which device uploaded each save.

**How it works**:
1. On first use, the plugin generates a UUID v4 and stores it as `device_id` in `save_sync_state.json`
2. The `device_id` persists across plugin restarts and is reused for all save operations
3. The `device_id` is stored in local state and playtime note content for future 4.7.x compatibility

**Note**: In RomM 4.6.1, `device_id` is **not** sent in API calls (the param is accepted but ignored). Device tracking is entirely client-side. RomM 4.7.0+ adds proper server-side device registration via `POST /api/devices`.

**RomM account requirement**: Save games in RomM are tied to the authenticated user account. Users must use their own RomM account (not a shared/generic one) so saves are correctly attributed per user, per device.

## Save File Discovery

Save files are located using a predictable path pattern based on the system slug and ROM filename.

### Save base path

The save base directory is read at runtime from RetroDECK's configuration file:

```
~/.var/app/net.retrodeck.retrodeck/config/retrodeck/retrodeck.json -> paths.saves_path
```

This path varies depending on where RetroDECK was installed:
- **Internal SSD**: `/home/deck/retrodeck/saves/`
- **SD card**: `/run/media/deck/Emulation/retrodeck/saves/`

The backend reads `retrodeck.json` as the primary source, with RetroArch's `retroarch.cfg` → `savefile_directory` as a fallback. The path is never hardcoded.

### RetroArch .srm pattern

All RetroArch cores save in a consistent location:

```
<saves_path>/{system}/{rom_name}.srm
```

Where:
- `<saves_path>` is the base path from `retrodeck.json` → `paths.saves_path`
- `{system}` is the RetroDECK ROM directory name (e.g. `gba`, `snes`, `n64`, `psx`) — this matches the ROM folder under `roms/`
- `{rom_name}` is the ROM filename without extension

**Sort by content directory**: RetroDECK's default RetroArch config sets `sort_savefiles_by_content_enable = true`. This means save subdirectories match the ROM's parent folder name (the platform slug like `gba`), **not** the RetroArch core name (like `mGBA`). The separate `sort_savefiles_enable` setting (sort by core name) is `false` by default.

The backend resolves save paths by looking up the ROM's system slug in the platform config and constructing the expected `.srm` path. The file is checked for existence and its hash/mtime are read for comparison.

### Supported systems

All paths below are relative to `<saves_path>` from `retrodeck.json`.

| System | Save Path Example | Extension |
| --- | --- | --- |
| NES | `saves/nes/game.srm` | `.srm` |
| SNES | `saves/snes/game.srm` | `.srm` |
| Game Boy | `saves/gb/game.srm` | `.srm` |
| Game Boy Color | `saves/gbc/game.srm` | `.srm` |
| Game Boy Advance | `saves/gba/game.srm` | `.srm` |
| Genesis / Mega Drive | `saves/genesis/game.srm` | `.srm` |
| Master System | `saves/mastersystem/game.srm` | `.srm` |
| Nintendo 64 | `saves/n64/game.srm` | `.srm` |
| PlayStation (RetroArch) | `saves/psx/game.srm` | `.srm` |
| Saturn | `saves/saturn/game.srm` | `.srm` |
| Dreamcast | `saves/dreamcast/game.srm` | `.srm` |
| PC Engine / TurboGrafx-16 | `saves/pcengine/game.srm` | `.srm` |
| Neo Geo Pocket | `saves/ngp/game.srm` | `.srm` |
| WonderSwan | `saves/wonderswan/game.srm` | `.srm` |
| Atari Lynx | `saves/atarilynx/game.srm` | `.srm` |

## Three-Way Conflict Detection

Save sync uses a three-way comparison model rather than simple two-way timestamp comparison. This eliminates false conflicts and correctly identifies which side changed.

### The three data points

1. **Local file** — the current `.srm` file on disk. Identified by MD5 hash and filesystem mtime.
2. **Last-sync snapshot** — the MD5 hash of the file at the time of the last successful sync. Stored in `save_sync_state.json` as `last_sync_hash` (per-file, under `saves.<rom_id>.files.<filename>`).
3. **Server save** — the version stored on the RomM server. RomM 4.6.1 has no `content_hash` field, so the plugin uses a hybrid approach: **fast path** compares `updated_at` + `file_size_bytes` against stored values (both unchanged → no server change); **slow path** (when timestamps differ) downloads the server save to a temp file, computes its MD5 hash, and compares against the snapshot.

### Why three-way is better than two-way

Two-way comparison (local mtime vs server `updated_at`) has problems:
- Clock skew between devices causes incorrect "newer" decisions
- Cannot distinguish "only I changed" from "both changed" — both look like a conflict
- A file with a newer timestamp may not actually have different content (e.g. file was touched but not modified)

Three-way comparison resolves these:

| Local vs Snapshot | Server vs Snapshot | Result |
| --- | --- | --- |
| Same | Same | No changes, skip |
| Different | Same | Local-only change, upload |
| Same | Different | Server-only change, download |
| Different | Different | True conflict, apply resolution mode |

The snapshot acts as the common ancestor — changes are measured relative to the last known-good state.

## Conflict Resolution Modes

When a true conflict is detected (both local and server differ from the last-sync snapshot), the configured resolution mode determines what happens.

**First-sync override:** When there is no `last_sync_hash` for a file (never synced before) and both local and server saves exist with different hashes, the plugin forces `ask` resolution regardless of the configured conflict mode. This ensures users explicitly choose which version to keep on first sync.

### newest_wins

Compare the local file's mtime against the server save's `updated_at` timestamp. The more recent version wins. A configurable `clock_skew_tolerance_sec` (default: 60 seconds) prevents spurious conflicts when timestamps are nearly equal.

**Example**: You play a game on your Steam Deck (save updated 10:30 PM), then later play on your HTPC without syncing first (save updated 11:15 PM). The HTPC save wins because it is newer.

### always_upload

Local saves always win. The local file is uploaded to the server regardless of what the server has. Use this if one device is the "primary" and others should always receive its saves.

### always_download

Server saves always win. The local file is overwritten with the server version. Use this if the server is the source of truth (e.g. you play on multiple devices and always want the most recently synced version).

### ask_me (default)

The conflict is queued as a `PendingConflict` entry in `save_sync_state.json`. The Save Sync settings page in the QAM shows all pending conflicts with "Keep Local" and "Keep Server" buttons. The game can still be launched while conflicts are pending — the existing local save is used.

## Sync Flows

### Pre-launch sync

Triggered from the game detail page when the user clicks the Play button (if `sync_before_launch` is enabled). This is **not** triggered automatically via `RegisterForAppLifetimeNotifications` — pre-launch sync runs explicitly from `CustomPlayButton.handlePlay()`.

1. User clicks Play on the game detail page
2. `CustomPlayButton` calls `preLaunchSync(romId)` on the backend (with a 15s timeout)
3. Backend fetches server saves for the ROM, performs three-way comparison
4. If server has a newer or different save and no conflict: download and replace local file, update sync state
5. If conflict: resolve per configured mode (or show conflict resolution modal for "ask me")
6. If sync succeeds or times out: game launches. Sync failures do not block launch.
7. Toast notification shown on sync result (success, conflict, or error)

### Post-exit sync

Triggered automatically when a game stops (if `sync_after_exit` is enabled).

1. `RegisterForAppLifetimeNotifications` fires with `bRunning: false`
2. Session manager calls `recordSessionEnd(romId)` for playtime, then `postExitSync(romId)`
3. Backend reads the local save file, computes its MD5 hash
4. If hash differs from `last_sync_hash`: the save was modified during play
5. Three-way comparison with server version
6. If no conflict: upload via `POST /api/saves` (upserts by filename — no delete needed), update `last_sync_hash` and `last_sync_at`
7. If conflict: resolve per configured mode or queue
8. Toast notification shown on success or conflict

### Manual sync all

User-initiated from the "Sync All Saves Now" button in Save Sync settings.

1. Iterates all installed ROMs from the backend registry
2. For each ROM with a save file on disk: performs three-way sync check
3. Uploads/downloads as needed, reports total synced count and conflict count
4. Useful as a bulk backup before uninstalling ROMs, or to catch up after offline play

### Offline queue drain

If the RomM server is unreachable when a post-exit sync is attempted:

1. The changed save is noted locally (hash recorded, upload pending)
2. On next successful server contact (next sync attempt, manual sync, or pre-launch), queued uploads are retried
3. No data is lost — the local save file is never deleted due to a failed upload

## Playtime Tracking

### Local delta-based accumulation

Playtime is tracked per-ROM in `save_sync_state.json` under `playtime.<rom_id>` (a separate top-level section from `saves`).

Session tracking:
1. `recordSessionStart(romId)`: backend notes the start timestamp in `playtime.<rom_id>.last_session_start`
2. During play, device suspend/resume events pause the timer (via `RegisterForOnSuspendRequest` / `RegisterForOnResumeFromSuspend`)
3. `recordSessionEnd(romId)`: backend calculates elapsed time (clamped to 0–24h), increments `total_seconds` and `session_count`, records `last_session_duration_sec`, then syncs to RomM via user notes

### Steam display

Steam natively tracks playtime for non-Steam shortcuts. No additional work is needed — Steam's built-in tracking handles the display in the library.

### RomM last_played

After each play session, the backend updates the ROM's `last_played` timestamp on the RomM server. This keeps the RomM library sorted correctly by recent activity. When a RomM playtime API becomes available in the future, the locally accumulated `playtime_seconds` can be synced to RomM as well.

## State Schema — save_sync_state.json

Save sync state is stored in a separate file from the main `state.json` to avoid bloating the core state with per-ROM sync metadata.

Location: `~/homebrew/data/decky-romm-sync/save_sync_state.json`

```json
{
  "version": 1,
  "device_id": "550e8400-e29b-41d4-a716-446655440000",
  "device_name": null,
  "saves": {
    "42": {
      "emulator": "retroarch",
      "system": "gba",
      "files": {
        "game.srm": {
          "last_sync_hash": "d41d8cd98f00b204e9800998ecf8427e",
          "last_sync_at": "2026-02-17T10:30:00+00:00",
          "last_sync_server_updated_at": "2026-02-17T10:30:00+00:00",
          "last_sync_server_save_id": 123,
          "last_sync_server_size": 32768,
          "local_mtime_at_last_sync": "2026-02-17T10:29:55+00:00"
        }
      }
    }
  },
  "playtime": {
    "42": {
      "total_seconds": 7200,
      "session_count": 3,
      "last_session_start": null,
      "last_session_duration_sec": 1800,
      "offline_deltas": [],
      "note_id": 456
    }
  },
  "pending_conflicts": [
    {
      "rom_id": 42,
      "filename": "game.srm",
      "local_path": "/home/deck/retrodeck/saves/gba/game.srm",
      "local_hash": "abc123...",
      "local_mtime": "2026-02-17T10:30:00+00:00",
      "local_size": 32768,
      "server_save_id": 789,
      "server_updated_at": "2026-02-17T09:15:00+00:00",
      "server_size": 32768,
      "created_at": "2026-02-17T10:31:00+00:00"
    }
  ],
  "settings": {
    "save_sync_enabled": false,
    "conflict_mode": "ask_me",
    "sync_before_launch": true,
    "sync_after_exit": true,
    "clock_skew_tolerance_sec": 60
  }
}
```

### Field reference

| Field | Type | Description |
| --- | --- | --- |
| `version` | integer | State schema version (currently 1) |
| `device_id` | string (UUID v4) | Unique identifier for this machine, generated on first use |
| `device_name` | string / null | Human-readable device name (reserved for future use) |
| `saves` | object | Per-ROM sync metadata, keyed by `rom_id` (string) |
| `saves.<id>.emulator` | string | Emulator type (currently always `"retroarch"`) |
| `saves.<id>.system` | string | RetroDECK system slug (e.g. `"gba"`, `"snes"`) |
| `saves.<id>.files` | object | Per-file sync state, keyed by filename (e.g. `"game.srm"`) |
| `saves.<id>.files.<fn>.last_sync_hash` | MD5 hex string | Hash of save file at last sync (the "common ancestor" for three-way) |
| `saves.<id>.files.<fn>.last_sync_at` | ISO-8601 string | Timestamp of last successful sync |
| `saves.<id>.files.<fn>.last_sync_server_updated_at` | ISO-8601 string | Server's `updated_at` at last sync (for fast-path change detection) |
| `saves.<id>.files.<fn>.last_sync_server_save_id` | integer | RomM save ID for the most recently synced server save |
| `saves.<id>.files.<fn>.last_sync_server_size` | integer | Server file size at last sync (for fast-path change detection) |
| `saves.<id>.files.<fn>.local_mtime_at_last_sync` | ISO-8601 string | Local file mtime at last sync |
| `playtime` | object | Per-ROM playtime tracking, keyed by `rom_id` (string). Separate from `saves`. |
| `playtime.<id>.total_seconds` | integer | Accumulated playtime in seconds |
| `playtime.<id>.session_count` | integer | Number of completed play sessions |
| `playtime.<id>.last_session_start` | ISO-8601 / null | Start time of current session (null when not playing) |
| `playtime.<id>.last_session_duration_sec` | integer / null | Duration of last completed session |
| `playtime.<id>.note_id` | integer / null | Cached RomM note ID for playtime storage (avoids ROM detail fetch) |
| `pending_conflicts` | array | Unresolved conflicts waiting for user resolution. Each entry has `rom_id` (int), `filename` (string), `local_path` (absolute path or null), `local_hash`, `local_mtime`, `local_size`, `server_save_id`, `server_updated_at`, `server_size`, `created_at`. |
| `settings` | object | Save sync settings |
| `settings.save_sync_enabled` | boolean | Master toggle for save sync feature |
| `settings.conflict_mode` | string | One of: `"ask_me"`, `"newest_wins"`, `"always_upload"`, `"always_download"` |
| `settings.sync_before_launch` | boolean | Auto-sync saves before game launch |
| `settings.sync_after_exit` | boolean | Auto-sync saves after game exit |
| `settings.clock_skew_tolerance_sec` | integer | Tolerance in seconds for `newest_wins` mode (default: 60) |

## Session Detection

Game start and stop events are detected using Steam's frontend APIs, not by polling emulator processes.

### RegisterForAppLifetimeNotifications

The primary mechanism. `SteamClient.GameSessions.RegisterForAppLifetimeNotifications` fires a callback whenever any app (including non-Steam shortcuts) starts or stops.

The callback receives:
- `bRunning: boolean` — whether the app just started (`true`) or stopped (`false`)
- `unAppID: number` — the app ID

### Router.MainRunningApp

After a game starts, there is a brief window where the app ID may not be fully resolved. The session manager waits 500ms and then reads `Router.MainRunningApp` for a reliable `appid` and `display_name`. Falls back to `unAppID` from the notification if `MainRunningApp` is null.

### App ID to ROM ID mapping

The session manager maintains a cached `appId -> romId` map loaded from the backend shortcut registry. This map is refreshed:
- On session manager initialization (plugin load)
- Before each game start event (in case a sync added new shortcuts)

If the launched app ID is not in the map, it is not a RomM shortcut and the session manager ignores it.

### Suspend/resume handling

To exclude sleep time from playtime tracking:
- `SteamClient.System.RegisterForOnSuspendRequest` — records the suspend timestamp
- `SteamClient.System.RegisterForOnResumeFromSuspend` — calculates paused duration and subtracts it from the session

## RomM Notes API Bug and Workaround

### The bug

`GET /api/roms/{id}/notes` returns HTTP 500 Internal Server Error in RomM 4.6.1 whenever any note exists for a ROM. POST (create), PUT (update), and DELETE all work correctly — only the GET list endpoint is broken.

This bug is in the `get_rom_notes()` handler in RomM's `backend/endpoints/rom.py`. The function calls `db_rom_handler.get_rom_notes()` which uses `json_array_contains_value()` for tag filtering — this utility appears to fail depending on the database driver or JSON column format. No open GitHub issue was found for this specific bug as of February 2026.

### The workaround

`GET /api/roms/{id}` (the ROM detail endpoint) returns the full `DetailedRomSchema` which includes an `all_user_notes` array of `UserNoteSchema` objects. This completely bypasses the broken notes list endpoint.

Each note in `all_user_notes` contains:
- `id` — note ID (needed for PUT updates and DELETE)
- `title` — note title
- `content` — note body (we store JSON here)
- `is_public` — visibility flag
- `tags` — array of strings (do **not** send when creating notes — contributes to GET bug)
- `created_at`, `updated_at` — timestamps
- `user_id`, `username` — note author

### How the plugin uses this

The plugin stores playtime data in RomM notes (since RomM has no dedicated playtime API). The workflow:

1. **Read**: Fetch `GET /api/roms/{id}`, filter `all_user_notes` for notes with `title == "romm-sync:playtime"`
2. **Create**: `POST /api/roms/{id}/notes` with `title: "romm-sync:playtime"`, JSON content, `is_public: false`. Do **not** send `tags` — it contributes to the GET bug.
3. **Update**: `PUT /api/roms/{id}/notes/{note_id}` with updated playtime JSON
4. **Delete**: `DELETE /api/roms/{id}/notes/{note_id}` if needed

The note `id` is cached locally in `save_sync_state.json` to avoid fetching the full ROM detail on every session end. If the local state file is lost, the plugin recovers by reading `all_user_notes` from the ROM detail and finding existing notes by `title == "romm-sync:playtime"`.

### Future: RomM 4.7.x

RomM 4.7.0-alpha.1 (released 2026-02-12) introduces features that would significantly simplify our save sync:

| Feature | 4.6.1 (current) | 4.7.0+ |
|---|---|---|
| Device tracking | Client-side `device_id` in local state | Server-side `POST /api/devices` |
| Change detection | Hybrid: timestamp + download-and-hash | `content_hash` field in SaveSchema |
| Save download | `download_path` URL from metadata | `GET /api/saves/{id}/content` |
| Conflict detection | Client-side three-way comparison | Server-side HTTP 409 on stale uploads |
| Save slots | Not available | Multiple save versions per ROM |

**When the user upgrades to 4.7+**, the plugin can:
- Register as a device via `POST /api/devices` for proper server tracking
- Use `content_hash` for change detection (eliminates download-and-hash slow path)
- Use `GET /api/saves/{id}/content` for binary downloads
- Rely on server-side 409 conflicts instead of client-side three-way detection
- Notes GET bug (`GET /api/roms/{id}/notes` 500 error) may be fixed

**Feature request #1225** (dedicated playtime API) is still open. Until it ships, playtime continues to use notes-based storage.

## Known Limitations

### Standalone emulators not supported

Phase 5 only covers RetroArch `.srm` saves. Standalone emulators store saves under `<saves_path>/<platform>/<emulator_name>/` with emulator-specific formats:

| Platform | Emulator | Save Path | Format |
| --- | --- | --- | --- |
| psx | DuckStation | `psx/duckstation/memcards/` | `.mcd` shared memory cards |
| ps2 | PCSX2 | `ps2/pcsx2/memcards/` | `.ps2` shared memory cards |
| gc | Dolphin | `gc/dolphin/{US,EU,JP}/` | Per-region memory card files |
| wii | Dolphin | `wii/dolphin/` | Wii save data + virtual SD card |
| nds | melonDS | `nds/melonds/` | Per-game `.sav` files |
| n3ds | Azahar | `n3ds/azahar/` | NAND/SDMC title ID structure |
| PSP | PPSSPP | `PSP/PPSSPP-SA/` | Title ID directories |
| wiiu | Cemu | `wiiu/cemu/` | mlc01 title ID structure |
| switch | Ryubing | `switch/ryubing/` | User profile-based save data |
| xbox | Xemu | `xbox/xemu/` | Xbox HDD image saves |

Key challenges:
- PCSX2 and DuckStation use shared memory cards (multiple games on one file) requiring system-level sync
- Dolphin, PPSSPP, Azahar, Cemu, and Ryubing organize saves by title ID, requiring title ID mapping databases
- Each emulator needs a dedicated save handler

Standalone emulator support is planned for Phase 7. See PLAN.md Phase 7 for the full mapping table.

### Shared memory cards deferred

PS1 and PS2 games using RetroArch cores that save to shared memory cards (rather than per-game `.srm`) are not handled. Syncing a shared memory card affects all games on the card, requiring system-level tracking rather than per-game tracking. Deferred to Phase 7.

### No RomM playtime API

RomM currently supports `last_played` timestamps but does not have a dedicated playtime tracking API (feature request #1225 is open). The plugin stores playtime in RomM user notes (see "RomM Notes API Bug and Workaround" above) and updates `last_played` on the server after each session. When a RomM playtime API becomes available, the plugin can migrate from notes-based storage to the native API.

### Emulator save states not synced

RetroArch save states (`<states_path>/{system}/`, where `<states_path>` comes from `retrodeck.json` → `paths.states_path`) are not synced. Only SRAM saves (`.srm`) are handled. Save states are large, emulator-version-specific, and not portable between different RetroArch core versions.
