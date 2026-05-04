# Backend Architecture

## Overview

The Python backend uses a **service/adapter** architecture with pure composition — no inheritance. A single `Plugin` class in `main.py` owns no business logic; it routes `callable()` requests to service objects and delegates I/O to adapter objects. Dependencies flow inward: services depend on Protocol interfaces, adapters implement them, and `bootstrap.py` wires everything together.

```python
class Plugin:
    # No base classes — pure composition
    # Owns: settings, state dicts, callable routing
    # Delegates: all business logic to services, all I/O to adapters
```

## Dependency Diagram

```
main.py (Plugin — callable routing + lifecycle)
    ↓ calls
bootstrap.py (composition root)
    ↓ creates
┌─────────────────────────────────────────────────────────┐
│ Adapters                                                │
│   RommHttpAdapter    — HTTP client for RomM API         │
│   PersistenceAdapter — JSON state/settings I/O          │
│   SteamConfigAdapter — Steam VDF, grid dir, Steam Input │
│   RommApi            — save/device API (v4.7+)          │
└────────────────────────┬────────────────────────────────┘
                         │ injected into
┌────────────────────────▼────────────────────────────────┐
│ Services (depend on Protocols, not concrete adapters)   │
│   LibraryService       SaveService                      │
│   DownloadService      PlaytimeService                  │
│   FirmwareService      SteamGridService                 │
│   MetadataService      AchievementsService              │
│   MigrationService     GameDetailService                │
│   ArtworkService       RomRemovalService                │
│   ShortcutRemovalService                                │
└────────────────────────┬────────────────────────────────┘
                         │ depend on
┌────────────────────────▼────────────────────────────────┐
│ Protocols (services/protocols.py)                       │
│   RommApiProtocol      — RomM REST API (saves, ROMs, etc)│
│   SteamConfigAdapter   — VDF ops, grid dir, app IDs     │
│   BiosChecker          — BIOS file presence checks      │
│   AchievementsReader   — RA progress queries            │
│   ArtworkManager       — cover art staging/cleanup      │
│   MetadataExtractor    — ROM metadata lookups           │
│   RetryStrategy        — HTTP retry behaviour           │
│   StatePersister       — state dict I/O                 │
│   SettingsPersister    — settings dict I/O              │
│   EventEmitter         — frontend event delivery        │
│   DebugLogger          — structured debug logging       │
│   SystemResolver       — RetroDECK path resolution      │
│   SavesPathProvider    — save file path resolution      │
│   SyncStateRef         — sync lifecycle state ref       │
└─────────────────────────────────────────────────────────┘
```

Arrow direction: depends-on (A -> B means A uses B).

## Module Responsibilities

### Services (`py_modules/services/`)

| Module                  | Lines  | Domain                                                      |
| ----------------------- | ------ | ----------------------------------------------------------- |
| `library.py`            | ~1100  | LibraryService — fetch ROMs, create shortcuts, artwork staging |
| `saves.py`              | ~1220  | SaveService — upload/download .srm, conflict detection      |
| `downloads.py`          | ~600   | DownloadService — ZIP extraction, M3U, queue, progress      |
| `firmware.py`           | ~520   | FirmwareService — registry, downloads, per-core filtering   |
| `steamgrid.py`          | ~380   | SteamGridService — SteamGridDB fetch, cache, icons          |
| `migration.py`          | ~300   | MigrationService — RetroDECK path change detection, file migration |
| `playtime.py`           | ~280   | PlaytimeService — session recording, RomM notes             |
| `achievements.py`       | ~250   | AchievementsService — progress, caching, RA username        |
| `game_detail.py`        | ~200   | GameDetailService — game detail page data aggregation       |
| `artwork.py`            | ~180   | ArtworkService — cover art download, staging, cleanup       |
| `rom_removal.py`        | ~160   | RomRemovalService — ROM file deletion and state cleanup     |
| `shortcut_removal.py`   | ~140   | ShortcutRemovalService — shortcut removal and state cleanup |
| `metadata.py`           | ~130   | MetadataService — ROM metadata caching, 7-day TTL, app_id mapping |
| `protocols.py`          | ~200   | Protocol interfaces (14+ typed Protocols — adapter, cross-service, infrastructure) |
| `_util.py`              | ~30    | Shared service utilities (run_api_sync)                     |

#### DownloadService notes

RomM exposes three mutually exclusive file-layout flags on every ROM detail. They control how the server stores files and how the API serves them. The plugin maps each layout to a local on-disk path:

| RomM flag                  | RomM server layout                            | What `fs_name` is | Plugin local layout                                        |
| -------------------------- | --------------------------------------------- | ----------------- | ---------------------------------------------------------- |
| `has_simple_single_file`   | `roms/<platform>/<file>` — one file, flat     | the filename      | flat in platform folder: `roms/<platform>/<file>`          |
| `has_nested_single_file`   | `roms/<platform>/<folder>/<file>` — one file in a per-game folder | the **folder** name | flat in platform folder: `roms/<platform>/<file>`          |
| `has_multiple_files`       | per-game folder with multiple files (multi-disc, BIN+CUE, etc.) | the ZIP/folder name | extracted into per-game subfolder: `roms/<platform>/<fs_name_no_ext>/...` |

**`has_nested_single_file` quirk**: `fs_name` is the parent folder name, not the filename. The actual filename with extension lives in `files[0].file_name`. The plugin reads from `files[0].file_name` so the downloaded ROM lands with the correct extension (e.g. `Game.chd`, not the extension-less folder name `Game`). The defensive helper `_resolve_local_file_name` falls back to `fs_name` and warns if `files` is empty or missing.

**Why nested-single is flattened locally**: a nested-single-file ROM has no sidecars by definition — RomM would mark it `has_multiple_files` if any companion files existed. The parent folder adds no value at the local layer, so the plugin drops it and stores the ROM directly in the platform folder, matching the simple-single-file layout. Multi-file ROMs keep their per-game subfolder because they contain multiple related files that belong together.

### Adapters (`py_modules/adapters/`)

| Module                    | Lines | Domain                                              |
| ------------------------- | ----- | --------------------------------------------------- |
| `romm/http.py`            | ~320  | RomM HTTP client — auth, SSL, retry, platform map   |
| `steam_config.py`         | ~200  | Steam VDF read/write, grid dir, Steam Input config  |
| `persistence.py`          | ~160  | Settings/state/cache JSON I/O (atomic writes, file locking, schema versioning) |
| `retroarch_core_info.py`  | ~100  | `RetroArchCoreInfoAdapter` — reads RetroArch core `.info` files (`corename`, metadata) |
| `retrodeck_paths.py`      | ~70   | `RetroDeckPathsAdapter` — reads `retrodeck.json` for ROMs, saves, BIOS, home directory paths |
| `retroarch_config.py`     | ~40   | `RetroArchConfigAdapter` — reads `retroarch.cfg` for save-sort settings (room to grow) |
| `romm/romm_api.py`        | ~120  | RommApi — save/device API adapter (v4.7+)            |

#### PersistenceAdapter notes

- **File locking**: all write methods acquire an exclusive lock via `fcntl.flock` before touching the file, preventing concurrent writes from corrupting state.
- **Schema versioning**: every state file written by PersistenceAdapter includes a `version` field. On read, the stored version is compared against the expected version; a mismatch causes the file to be treated as absent (cache discarded, state reset to defaults) rather than loading incompatible data.
- **Atomic writes**: data is written to a temporary file in the same directory, then renamed into place with `os.replace()`, so a crash mid-write never leaves a partial file.

### Domain (`py_modules/domain/`)

Domain modules contain pure logic with no I/O and no Decky imports. Configuration dependencies (paths, resolvers) are injected via `configure()` or constructor parameters rather than imported directly.

| Module                        | Lines | Domain                                              |
| ----------------------------- | ----- | --------------------------------------------------- |
| `es_de_config.py`             | ~800  | CoreResolver + GamelistXmlEditor classes (grandfathered — does its own I/O; refactor tracked by [#205](https://github.com/danielcopper/decky-romm-sync/issues/205)) |
| `bios.py`                     | ~80   | BIOS status formatting and computation              |
| `sync_action.py`              | ~200  | `compute_sync_action` pure function — the sync decision algorithm. Returns `SyncAction` union (`Skip` / `Upload` / `Download` / `Conflict`). See [[Save File Sync Architecture]]. |
| `save_conflicts.py`           | ~70   | Legacy conflict-mode helpers (kept for state-load compatibility; not consulted by the sync flow) |
| `rom_files.py`                | ~60   | ROM file format logic (M3U generation, launch file detection) |
| `shortcut_data.py`            | ~50   | Shortcut data building (registry entries, shortcut dicts) |
| `state_migrations.py`         | ~40   | Schema migration functions for state files          |
| `retroarch_core_info.py`      | ~30   | Pure parser for RetroArch `.info` file format (`parse_core_info`) |
| `sync_state.py`               | ~20   | SyncState enum (idle, running, cancelling)          |

**Config-source parsers** — modules that read RetroDECK/RetroArch/ES-DE configuration and metadata from local files follow a dedicated domain+adapter template (pure parse in domain, I/O in adapter, callback protocol into services). The full pattern, source catalog, question-to-source mapping, and a decisions log are documented on the [[Config Source Parsers]] page. New parsers should follow that template rather than growing `es_de_config.py`.

### Other

| Module                    | Lines | Domain                                              |
| ------------------------- | ----- | --------------------------------------------------- |
| `main.py`                 | ~940  | Plugin class — callable routing, lifecycle, bootstrap |
| `bootstrap.py`            | ~200  | Composition root — wires adapters and services      |
| `lib/errors.py`           | ~80   | Exception hierarchy (RommApiError, classify_error)  |

Total: ~7700 lines across services, adapters, utilities, bootstrap, and main.py.

## Composition Root (`bootstrap.py`)

The composition root has two functions:

1. **`bootstrap()`** — creates adapter instances (PersistenceAdapter, RommHttpAdapter, SteamConfigAdapter, RommApi). Called early in `Plugin._main()` before state is loaded.

2. **`wire_services()`** — creates all 13 service instances, injecting adapters and live state references. Called after state dicts are populated so services get fully-initialized references.

This two-phase approach exists because services need references to state dicts that are loaded by adapters in between.

## Protocol Interfaces

Services never import concrete adapter implementations. Instead, they depend on Protocol interfaces defined in `services/protocols.py`. Protocols are grouped by concern:

**Adapter protocols** (implemented by adapters):
- **`RommApiProtocol`** — defines all RomM REST operations: saves, ROMs, platforms, firmware, devices, notes.
- **`SteamConfigAdapter`** — defines `grid_dir()`, `read_shortcuts()`, `write_shortcuts()`, `set_steam_input_config()`.

**Cross-service protocols** (services injected into other services):
- **`BiosChecker`** — BIOS file presence checks (FirmwareService → LibraryService).
- **`AchievementsReader`** — RA progress queries (AchievementsService → GameDetailService).
- **`ArtworkManager`** — cover art staging and cleanup (ArtworkService → LibraryService).
- **`MetadataExtractor`** — ROM metadata lookups (MetadataService → LibraryService, GameDetailService).

**Infrastructure protocols** (injected from `main.py` / `bootstrap.py`):
- **`RetryStrategy`** — HTTP retry behaviour (with_retry, is_retryable).
- **`StatePersister`** — state dict I/O (save_state, load_state).
- **`SettingsPersister`** — settings dict I/O (save_settings, load_settings).
- **`EventEmitter`** — frontend event delivery (emit).
- **`DebugLogger`** — structured debug logging (log_debug).
- **`SystemResolver`** — RetroDECK path resolution.
- **`SavesPathProvider`** — save file path resolution.
- **`SyncStateRef`** — sync lifecycle state reference (get/set SyncState enum value).

`RommApi` implements `RommApiProtocol` directly, targeting RomM 4.7+ endpoints.

## Boundary Enforcement

### 1. import-linter (CI-enforced)

Five contracts in `.importlinter` enforce layer boundaries:

```ini
# Services must not import concrete adapter implementations (Protocols OK)
[importlinter:contract:no-adapter-impl-in-services]
type = forbidden
source_modules = services
forbidden_modules = adapters.romm.http, adapters.persistence, adapters.steam_config, ...

# Adapters must not import services
[importlinter:contract:no-services-in-adapters]
type = forbidden
source_modules = adapters
forbidden_modules = services

# Utilities must not import services, adapters, or domain
[importlinter:contract:utilities-independence]
type = forbidden
source_modules = lib
forbidden_modules = services, adapters, domain

# Domain must not import services, adapters, or lib
[importlinter:contract:domain-independence]
type = forbidden
source_modules = domain
forbidden_modules = services, adapters, lib

# Services must be independent of each other
[importlinter:contract:service-independence]
type = independence
modules = services.library, services.saves, services.playtime, ...
```

Run with `PYTHONPATH=py_modules lint-imports` (or `mise run lint`). CI gates on this.

### 2. Convention: underscore prefix

All internal methods use `_` prefix. Public callables (exposed to frontend via `callable()`) have no prefix. `main.py` callable methods delegate directly to the corresponding service method.

## Service Dependency Summary

| Service                    | Depends on (injected)                                    |
| -------------------------- | -------------------------------------------------------- |
| **LibraryService**         | RommApiProtocol, SteamConfigAdapter, ArtworkManager, MetadataExtractor |
| **SaveService**            | RommApiProtocol, RetryStrategy                           |
| **PlaytimeService**        | RommApiProtocol, RetryStrategy                           |
| **DownloadService**        | RommApiProtocol                                          |
| **FirmwareService**        | RommApiProtocol                                          |
| **SteamGridService**       | RommApiProtocol, SteamConfigAdapter                      |
| **MetadataService**        | RommApiProtocol                                          |
| **AchievementsService**    | RommApiProtocol                                          |
| **MigrationService**       | (state + callbacks only, no adapter dependency)          |
| **GameDetailService**      | RommApiProtocol, AchievementsReader, MetadataExtractor   |
| **ArtworkService**         | RommApiProtocol, SteamConfigAdapter                      |
| **RomRemovalService**      | StatePersister, EventEmitter                             |
| **ShortcutRemovalService** | SteamConfigAdapter, StatePersister, EventEmitter         |

All services also receive shared state dicts (`state`, `settings`, `save_sync_state`, etc.) and utility callbacks (`save_state`, `emit`, `log_debug`) by constructor injection.
