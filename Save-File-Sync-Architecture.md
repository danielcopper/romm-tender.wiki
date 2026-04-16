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

## RomM Save API (v4.7.0)

RomM v4.7.0 adds save slots, server-side device tracking, and content hashing.

| Endpoint | Method | Notes |
|---|---|---|
| `/api/saves?rom_id={id}` | GET | Returns array. Each item now includes `slot`, `file_name_no_tags`, `file_extension`, `content_hash`, and `device_syncs` array. |
| `/api/saves/{id}` | GET | Single save metadata with v4.7 fields |
| `/api/saves?rom_id={id}&emulator={emulator}&slot={slot}` | POST | Creates a new save entry. Slot-aware: `slot=default` causes RomM to append a timestamp to the filename (e.g. `Game.srm` becomes `Game [2026-03-24_15-18-50].srm`). Same filename + same slot = upsert. Different slot = new entry. |
| `/api/saves/{id}` | PUT | Updates file content only. No metadata changes, no new entry created. |
| `/api/saves/{id}/content` | GET | Binary download by save ID (new in v4.7) |
| `/api/devices` | GET | List all registered devices for the authenticated user. Returns array of `{id, name, platform, client, client_version, last_seen, created_at, ...}`. |
| `/api/devices` | POST | Register a device. Accepts hostname, platform, client info. Returns `device_id` (UUID). |
| `/api/devices/{id}` | DELETE | Remove a device registration. Returns 204 No Content. PATCH (rename) is not supported (405). |
| `/api/saves/delete` | POST | Bulk delete saves by ID. Body: `{"saves": [id1, id2, ...]}`. Returns result dict. |

**New parameters on POST:**
- `slot` — slot name (e.g. `"default"`). If omitted, save has `slot=null` (legacy behavior).
- `autocleanup_limit` — max save versions retained per slot (default: 10).
- `device_id` — server-registered device UUID. Used to populate `device_syncs` per save.

**New fields on save metadata:**
- `slot` — the slot this save belongs to (string or null)
- `file_name_no_tags` — base filename without timestamp tags (e.g. `Game` from `Game [2026-03-24_15-18-50].srm`)
- `file_extension` — file extension (e.g. `srm`)
- `content_hash` — MD5 hash of the save file content (eliminates download-and-hash slow path)
- `device_syncs` — array of per-device sync records: `device_id`, `device_name`, `is_current`, `last_synced_at`

## Save Slots

RomM v4.7 introduces **save slots** — named containers for save files. This enables multi-save workflows (e.g., different save states per device).

### How slots work

- Each save on RomM belongs to a slot (or has `slot=null` for legacy pre-slot saves)
- Save identity on RomM: `(user_id, rom_id, filename)` **within a slot**
- `POST /api/saves` with `slot=default` causes RomM to append a timestamp to the filename: `Game.srm` becomes `Game [2026-03-24_15-18-50].srm`
- Same filename + same slot = overwrites (upsert). Different slot = new save entry.
- `PUT /api/saves/{id}` updates file content only, no metadata changes. No new entry created.
- `autocleanup_limit` parameter controls how many stacked versions are retained per slot

### Our default behavior

- Every game gets a `default` slot (configurable in QAM settings as "Default Save Slot")
- First upload = POST (creates save entry with timestamp filename, server assigns ID)
- All subsequent syncs = PUT to the tracked `save_id` (content update, no stacking)
- Normal single-device flow: exactly 1 save entry per game per slot
- Multi-device: all devices share the same save entry via `tracked_save_id`

### The `none` slot (legacy)

- Saves uploaded before v2 (or without slot parameter) have `slot=null`
- These are separate entries from `slot="default"` — different slot = different save
- The Slot Setup Wizard detects these and lets users choose how to handle them

### Not yet implemented

- Save slot migration (moving saves between slots with delete+recreate)
- Manually selecting a specific save if multiple exist in one slot

## Device Registration

Each machine running the plugin registers as a device with the RomM server. This allows RomM to track which device uploaded each save.

### RomM v4.6.1

1. On first use, the plugin generates a UUID v4 and stores it as `device_id` in `save_sync_state.json`
2. The `device_id` persists across plugin restarts and is reused for all save operations
3. The `device_id` is stored in local state and playtime note content for future 4.7.x compatibility

In RomM 4.6.1, `device_id` is **not** sent in API calls (the param is accepted but ignored). Device tracking is entirely client-side.

### RomM v4.7.0+

1. On first use with save sync enabled, the plugin calls `POST /api/devices` with hostname, platform, client info
2. Server returns a `device_id` (UUID) stored as `server_device_id` in state
3. This ID is passed to `list_saves` (populates `device_syncs` per save) and `upload_save` / `download_save_content` (tracks sync status)
4. `device_syncs` array on each save shows per-device sync status: `device_id`, `device_name`, `is_current`, `last_synced_at`
5. `is_current = false` means another device uploaded since our last sync
6. Server returns HTTP 409 on POST when device has stale sync record (additional safety net)

### Upgrade path

If the plugin was previously on v4.6 (local-only UUID), it detects v4.7 on next startup and registers with the server automatically. The `ensure_device_registered` callable does a heartbeat first to detect the server version.

### RomM account requirement

Save games in RomM are tied to the authenticated user account. Users must use their own RomM account (not a shared/generic one) so saves are correctly attributed per user, per device.

## Emulator Tags

The `emulator` parameter on RomM save uploads determines the server-side folder path: `saves/{system}/{rom_id}/{emulator}/`

**Format:** `retroarch-{core}` where core is the libretro core name without `_libretro` suffix, lowercased.
- Examples: `retroarch-mgba`, `retroarch-snes9x`, `retroarch-swanstation`
- Fallback: `retroarch` if core resolution fails (e.g., ES-DE config parse error)

**Important:** Emulator tag is **immutable** on RomM — set on creation, cannot be changed later. This means saves created before v2 have `emulator=retroarch` and will keep that tag. New saves created with slots get the correct `retroarch-{core}` tag.

For future standalone emulator support (Phase 9): just the emulator name, e.g. `duckstation`.

## Save Matching Logic

When syncing, local files must be matched to server saves. RomM's slot system adds timestamps to filenames, so simple filename matching no longer works.

### Matching priority (per local file)

1. **`tracked_save_id` from state** — exact server ID lookup (most reliable)
2. **Filename match** — server has identical filename (legacy/no-slot saves)
3. **Slot fallback** — no match found, pick newest server save in active slot (recovery after state reset)

### Server-only saves (no local match)

- Grouped by base name (`file_name_no_tags`), only newest per group is shown/downloaded
- Older versions in the same slot as an already-matched save are skipped
- Downloaded with the correct local filename (`rom_name.srm`), not the server's timestamp filename

### Implementation

This logic lives in `domain/save_sync.py:match_local_to_server_saves()` — a pure function with no I/O, used by both `_sync_rom_saves` and `_get_save_status_io`.

## Slot Setup Wizard

Before save sync can operate for a game, the user must choose which slot to track. This is managed by the `slot_confirmed` flag in per-game state.

### Scenarios on first use

| Scenario | Local | Server | Behavior |
|---|---|---|---|
| A | No saves | Has saves | Wizard: choose which server slot to track |
| B | Has saves | No saves | Auto-configure with default slot (no prompt) |
| C | Has saves | Has saves (other slots) | Wizard: upload to default or track server slot |
| D | -- | -- | Manual slot switch in game detail |
| E | Has saves | Has saves in default slot | Wizard: track default or use different slot |

### Where the check happens

- **Game detail page (SAVES tab):** shows wizard instead of save list when `slot_confirmed=false`
- **Play button:** checks before launch. If not configured and server has saves, redirects to SAVES tab. If no server saves, auto-configures with default.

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

**Sort by core name (optional)**: When a user enables `sort_savefiles_enable`, RetroArch organizes saves by the core's canonical name instead — e.g. `<saves_path>/Snes9x/game.srm` rather than `<saves_path>/snes/game.srm`. The canonical core name comes from the `corename` field of RetroArch's `.info` file for the active core, which is **not** the same as the ES-DE display label for that core (e.g. ES-DE labels the core `Snes9x - Current` while RetroArch calls it `Snes9x`). The plugin resolves this by asking two different parsers — ES-DE for "which core is active", then the RetroArch `.info` parser for "what does RetroArch call that core". The rationale and architecture are documented on the [[Config Source Parsers]] page.

The backend resolves save paths by looking up the ROM's system slug in the platform config and constructing the expected `.srm` path. The file is checked for existence and its hash/mtime are read for comparison.

### Unsupported: `savefiles_in_content_dir` (Write Saves to Content Directory)

RetroArch has a third save-related layout setting that **the plugin does not support**:

- `savefiles_in_content_dir` — RetroArch UI label: **"Write Saves to Content Directory"**

When this setting is **enabled** (RetroDECK default is `false`), RetroArch writes save files into the **same directory as the ROM file** (e.g. `roms/gba/Game/Game.srm`) instead of the configured `savefile_directory`. The two `sort_savefiles_*` settings discussed above become irrelevant in that case because saves no longer live in the savefile directory at all.

**The plugin does not handle this configuration.** `adapters/retroarch_config.py` reads only `sort_savefiles_by_content_enable` and `sort_savefiles_enable` — it does not read or react to `savefiles_in_content_dir`. If a user enables it, the plugin's save sync, conflict detection, and save-sort migration will silently miss every save because they only look inside `savefile_directory`.

**Why this is easy to confuse**: the RetroArch UI labels are deliberately similar. "Write Saves to **Content Directory**" controls the **destination** (next to the ROM vs the saves directory), while "Sort Saves **Into Folders by Content Directory**" controls the **layout within** the saves directory. They sound nearly identical but mean very different things.

| RetroArch UI label | cfg key | What it controls |
|---|---|---|
| Write Saves to Content Directory | `savefiles_in_content_dir` | **Destination** — next to ROM (true) vs `savefile_directory` (false). Plugin does **not** handle `true`. |
| Sort Saves Into Folders by Content Directory | `sort_savefiles_by_content_enable` | **Layout inside `savefile_directory`** — group by ROM parent folder name. Plugin handles both values. |
| Sort Saves Into Folders by Core Name | `sort_savefiles_enable` | **Layout inside `savefile_directory`** — further group by RetroArch core name. Plugin handles both values. |

**Status**: tracked as an enhancement in [#239](https://github.com/danielcopper/decky-romm-sync/issues/239). Minimum scope there is detect-and-warn (read the key, surface a banner explaining save sync is disabled, skip all save operations). Full support — resolving save paths relative to the ROM's actual on-disk location — is a larger refactor deferred to multi-emulator work.

## Save-Sort Migration: Automatic Detection and Conflict Resolution

### Why detection needs to happen mid-session

RetroArch save sorting is controlled by two keys in `retroarch.cfg`:

- `sort_savefiles_by_content_enable` — group saves under the ROM's platform folder (e.g. `gba/`)
- `sort_savefiles_enable` — group saves under the core's canonical name folder (e.g. `mGBA/`)

When a user changes either setting — most commonly via the RetroArch Quick Menu **while a game is running** — RetroArch does not migrate existing `.srm` files. It silently begins writing future saves to the new layout. The result is a split state: older saves sit at the old path, newer in-session saves go to the new path, with no signal from RetroArch that anything changed.

The plugin must detect this layout change and offer a one-click migration to consolidate files under the new path. Because the most common trigger is mid-game configuration (Quick Menu → Settings → Directory), detection cannot be deferred to plugin startup alone. It must also run at the points that bracket gameplay.

### Detection trigger points

All five trigger points call the `refresh_migration_state` callable and share the same idempotent backend methods. Running on every trigger is cheap: `detect_retrodeck_path_change()` and `detect_save_sort_change()` both have early-return guards that exit immediately when no config change has occurred since the last call.

| When | Where (code location) | Why |
|---|---|---|
| Plugin load | `main.py` Phase 6 in `_main()` | Catches changes that occurred between plugin sessions |
| QAM open | `MainPage.tsx` mount `useEffect` | User navigating via QAM sees current state when Settings is one tap away |
| Game-detail open | `RomMGameInfoPanel.tsx` `useEffect([appId])` | Per-game navigation refreshes state when the user browses without launching |
| Pre-game-launch | `launchInterceptor.ts` | Catches setting changes made by external tooling between sessions |
| Post-game-exit | `sessionManager.ts` (after save-sync) | **Primary trigger for the main real-world scenario** — user changed settings via Quick Menu mid-game |

### Post-game ordering and the detect-first invariant (#238)

In `sessionManager.ts` `handleGameStop`, save-sync runs first, then migration refresh runs unconditionally. However, the ordering within `handleGameStop` is **not load-bearing** — save-sync is order-independent with respect to detect triggers because of three structural guards introduced in #238:

**The race problem (pre-#238):** When the user changes RetroArch sort settings mid-game, `refreshMigrationState` from `RomMGameInfoPanel` remount could update state to the new layout before `postExitSync` read it. Save-sync would then look in the wrong directory, download stale server content, and the newest-wins resolver would pick the fresh-but-stale download over the real user progress.

**Three structural guards:**

1. **Rule 1 — Read previous layout during pending migration.** `_get_rom_save_info` reads `save_sort_settings_previous` (the layout RetroArch was writing to during the session) in preference to `save_sort_settings` (the new layout). This ensures save-sync always looks where RetroArch actually wrote.

2. **Rule 2 — Upload-only mode during pending migration.** `_sync_rom_saves` skips `server_only` matches (no downloads) when a save-sort migration is pending. This prevents stale server content from being written to disk with `mtime=now`, which the mtime-naive migration resolver could then mispick.

3. **Detect-first invariant.** `pre_launch_sync`, `post_exit_sync`, `sync_rom_saves`, and `sync_all_saves` all call `detect_save_sort_change` (via an injected callback from `MigrationService`) before reading state. This closes the race where `post_exit_sync` reaches the backend before any frontend detect trigger fires — ensuring `save_sort_settings_previous` is always set before save-sync reads it.

Combined, these three guards close all four race sub-scenarios (mid-session change with detect winning or post_exit winning the race, and NEW-from-start with detect winning or post_exit winning).

Migration refresh still runs unconditionally regardless of connectivity because `refresh_migration_state` only reads config files and local state — it does not touch user save files. The actual migration runs only when the user explicitly clicks the migrate button in Settings.

### Newest-wins conflict resolution

Implemented in `_resolve_save_sort_conflict` in `py_modules/services/migration.py`.

**The scenario**: the user enables `sort_savefiles_enable` mid-game and saves in-game. RetroArch writes fresh progress to the new layout — e.g. `saves/gba/mGBA/Mario Golf.srm`. The old file at the original layout — e.g. `saves/gba/Mario Golf.srm` — still exists with pre-change content. When migration runs, both files are present and the migration logic treats this as a conflict.

**Resolution rule**: the file with the newer `mtime` wins.

| Case | Condition | Action |
|---|---|---|
| Destination newer (typical) | In-game save wrote to the new layout during the session | Remove the orphan at the old path via `os.remove`, keep the destination, count as migrated |
| Source newer (rare) | Source `mtime` exceeds destination; possible if the user reverted settings without playing | Atomically overwrite the destination via `os.replace`, count as migrated |
| Tie (equal mtime) | `mtime` values identical at filesystem granularity | Bias toward destination (no-op keep) |

On any `OSError` during `mtime` reads or file operations, the error is appended to the errors list and processing continues with the next item. The migration never leaves state partially inconsistent — each file is either fully resolved or skipped with an error recorded.

### Why newest-wins is safe

- If the user played game G during the setting change, the in-game save at the new path contains all progress up to that save point. The old file at the old path contains only pre-change progress — a strict subset. Deleting the old file loses nothing.
- If the user did **not** play game G during the setting change, only the old file exists (no destination file, no conflict) and migration is a simple move to the new path.
- Save-sync has already uploaded the new-path version to RomM before migration runs (see post-game ordering above). Even a catastrophic local migration failure leaves the latest version on the server.

**Mtime-naive limitation:** The resolver compares pure `os.path.getmtime` timestamps. A freshly-downloaded file has `mtime=now` regardless of how old its content actually is. This is structurally prevented by #238 Rule 2 (upload-only mode during pending migration prevents downloads that would create stale files with misleading mtimes). If Rule 2 is ever removed, the resolver would need to be made hash-aware.

### Relationship to `retrodeck_path_migration`

The RetroDECK **path** migration — `_migrate_retrodeck_files_io` in `migration.py`, triggered when the RetroDECK home directory moves between the internal SSD and an SD card — uses a different conflict-resolution approach: a user-driven bulk strategy modal (overwrite / skip / cancel). That is intentional. ROMs and BIOS files are not progress files, and `mtime`-based resolution is not semantically meaningful for them. See [[RetroDECK Path Migration]] for the user-facing side.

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

## Slot Deletion

Users can delete save slots from the game detail SAVES tab. Deletion removes the slot from local state and bulk-deletes all server saves in the slot.

### How it works

1. **Get delete info**: `get_slot_delete_info(rom_id, slot)` returns metadata for the confirmation modal — server save count, tracked file count, slot source (server/local), and whether the slot is active.
2. **Confirmation modal**: Always shown (both local-only and server-backed slots). Shows exact save count and whether saves will be deleted from the server.
3. **Perform deletion**: `delete_slot(rom_id, slot)` bulk-deletes server saves via `POST /api/saves/delete`, removes the slot from the `slots` dict, and cleans up `files` entries whose `tracked_save_id` matches a deleted save.

### Safety invariants

- **Active slot cannot be deleted.** The user must switch to a different slot first. This implicitly prevents deleting the last remaining slot — the last slot is always active (there's nothing to switch to), so it can never be deleted.
- **Server errors leave state intact.** If `delete_server_saves` fails (network error, v4.6), the slot is NOT removed from local state. The user can retry.
- **Local-only slots** (`source: "local"`) skip server calls entirely — always deletable regardless of server version.

### Frontend

The delete button appears in inactive slot bodies alongside "Activate Slot". It is hidden on the active slot and gated by `capabilities.slot_deletion` for server-backed slots (v4.7+ only). Gamepad navigation between the buttons uses `Focusable` with `flow-children="right"` for proper DPad left/right traversal.

## Server Capabilities

The plugin gates v4.7+ features behind a capabilities system so the frontend can conditionally render UI elements based on the connected RomM server version.

### Architecture

The capability flags are built in `main.py` (the composition root), not in any service — this is an orchestration concern, not business logic:

```python
async def get_server_capabilities(self):
    v47 = self._save_sync_service.supports_version_history()
    return {
        "device_sync": v47,
        "version_history": v47,
        "slot_deletion": v47,
        "device_management": v47,
    }
```

All four flags gate on v4.7+ today. Each flag is individually extensible — when a future feature requires a different minimum version, its flag can diverge without affecting others.

### Frontend flow

1. `RomMGameInfoPanel` fetches `getServerCapabilities()` on mount
2. Capabilities are passed to `SavesTab` as a prop
3. Each feature checks its capability flag before rendering (e.g., `capabilities.version_history` for the version history panel, `capabilities.slot_deletion` for the delete button on server-backed slots)
4. Default is all-false when the fetch fails (safe degradation)

### Deprecation

The older `savesSupportsVersionHistory()` callable is deprecated in favor of capabilities but kept for backward compatibility.

## Three-Way Conflict Detection

Save sync uses a three-way comparison model rather than simple two-way timestamp comparison. This eliminates false conflicts and correctly identifies which side changed.

### The three data points

1. **Local file** — the current `.srm` file on disk. Identified by MD5 hash and filesystem mtime.
2. **Last-sync snapshot** — the MD5 hash of the file at the time of the last successful sync. Stored in `save_sync_state.json` as `last_sync_hash` (per-file, under `saves.<rom_id>.files.<filename>`).
3. **Server save** — the version stored on the RomM server. RomM 4.6.1 has no `content_hash` field, so the plugin uses a hybrid approach: **fast path** compares `updated_at` + `file_size_bytes` against stored values (both unchanged → no server change); **slow path** (when timestamps differ) downloads the server save to a temp file, computes its MD5 hash, and compares against the snapshot.

### RomM v4.7 enhancement

When `device_syncs` are available, the plugin uses `is_current` for faster server-change detection:
- `is_current = true` — server unchanged since our last sync — no server change
- `is_current = false` — another device uploaded since our last sync — server changed

Falls back to v4.6 three-way comparison when `device_syncs` are not available.

The action determination logic (`domain/save_sync.py:determine_sync_action()`) checks v4.7 device sync info first, then falls back to v4.6 fast-path, then assumes server changed as a safe default.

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
  "server_device_id": "81445610-e5a1-46b5-9389-9d159f99c21c",
  "saves": {
    "42": {
      "emulator": "retroarch-mgba",
      "system": "gba",
      "active_slot": "default",
      "slot_confirmed": true,
      "last_synced_core": "mgba_libretro",
      "files": {
        "game.srm": {
          "tracked_save_id": 18,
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
    "clock_skew_tolerance_sec": 60,
    "default_slot": "default",
    "autocleanup_limit": 10
  }
}
```

### Field reference

| Field | Type | Description |
| --- | --- | --- |
| `version` | integer | State schema version (currently 1) |
| `device_id` | string (UUID v4) | Unique identifier for this machine, generated on first use |
| `device_name` | string / null | Human-readable device name (reserved for future use) |
| `server_device_id` | string / null | RomM server device UUID (v4.7+). Null on v4.6. |
| `saves` | object | Per-ROM sync metadata, keyed by `rom_id` (string) |
| `saves.<id>.emulator` | string | Emulator tag used for uploads (e.g. `"retroarch-mgba"`). See "Emulator Tags" section. |
| `saves.<id>.system` | string | RetroDECK system slug (e.g. `"gba"`, `"snes"`) |
| `saves.<id>.active_slot` | string | Which RomM slot this game syncs to (e.g. `"default"`) |
| `saves.<id>.slot_confirmed` | boolean | Whether user has explicitly chosen their slot (see "Slot Setup Wizard") |
| `saves.<id>.last_synced_core` | string / null | RetroArch core used at last sync (for core change detection, e.g. `"mgba_libretro"`) |
| `saves.<id>.files` | object | Per-file sync state, keyed by filename (e.g. `"game.srm"`) |
| `saves.<id>.files.<fn>.tracked_save_id` | integer / null | RomM save ID tracked for PUT updates. Survives filename changes from slot timestamps. |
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
| `settings.default_slot` | string | Default slot name for new games (default: `"default"`) |
| `settings.autocleanup_limit` | integer | Max save versions per slot on server (default: 10) |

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

RomM 4.7.0-alpha.1 (released 2026-02-12) introduces features that significantly simplify save sync. See the "RomM Save API (v4.7.0)" section above for the full endpoint reference.

| Feature | 4.6.1 | 4.7.0+ |
|---|---|---|
| Device tracking | Client-side `device_id` in local state | Server-side `POST /api/devices` |
| Change detection | Hybrid: timestamp + download-and-hash | `content_hash` field in SaveSchema + `is_current` from device_syncs |
| Save download | `download_path` URL from metadata | `GET /api/saves/{id}/content` |
| Conflict detection | Client-side three-way comparison only | Three-way + server-side `is_current` fast path, HTTP 409 safety net |
| Save slots | Not available | Multiple save versions per ROM with named slots |
| Emulator tags | Always `"retroarch"` | Core-specific: `"retroarch-mgba"`, `"retroarch-snes9x"`, etc. |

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

### Save slot migration between slots not yet implemented

Moving saves between slots (copy from slot A to slot B) is not supported. Users can delete slots (which removes all saves in the slot from the server) and create new ones, but there is no "move saves from slot X to slot Y" operation.

### Cross-device save browsing limited

While `device_syncs` per save shows which devices have synced, the plugin cannot filter or browse saves by a specific other device. This is an API limitation — `GET /api/saves?device_id=X` only populates `device_syncs` for device X, not for arbitrary devices.
