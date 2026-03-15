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
│   SaveApi v46/v47    — versioned save endpoints         │
│   VersionRouter      — proxy selecting v46 or v47       │
└────────────────────────┬────────────────────────────────┘
                         │ injected into
┌────────────────────────▼────────────────────────────────┐
│ Services (depend on Protocols, not concrete adapters)   │
│   LibrarySyncService   SaveSyncService                  │
│   DownloadService      PlaytimeService                  │
│   FirmwareService      SgdbArtworkService               │
│   MetadataService      AchievementsService              │
└────────────────────────┬────────────────────────────────┘
                         │ depend on
┌────────────────────────▼────────────────────────────────┐
│ Protocols (services/protocols.py)                       │
│   HttpAdapter          — request, download, upload      │
│   SteamConfigAdapter   — VDF ops, grid dir, app IDs     │
│   SaveApiProtocol      — list/download/upload saves     │
└─────────────────────────────────────────────────────────┘
```

Arrow direction: depends-on (A -> B means A uses B).

## Module Responsibilities

### Services (`py_modules/services/`)

| Module              | Lines  | Domain                                                      |
| ------------------- | ------ | ----------------------------------------------------------- |
| `library_sync.py`   | ~1100  | Sync engine — fetch ROMs, create shortcuts, artwork staging |
| `save_sync.py`      | ~1160  | Save file sync — upload/download .srm, conflict detection   |
| `downloads.py`      | ~580   | ROM downloads — ZIP extraction, M3U, queue, progress        |
| `firmware.py`       | ~520   | BIOS/firmware — registry, downloads, per-core filtering     |
| `sgdb_artwork.py`   | ~380   | SteamGridDB artwork — fetch, cache, icons                   |
| `playtime.py`       | ~280   | Playtime tracking — session recording, RomM notes           |
| `achievements.py`   | ~250   | RetroAchievements — progress, caching, RA username          |
| `metadata.py`       | ~130   | ROM metadata caching — 7-day TTL, app_id mapping            |
| `protocols.py`      | ~50    | Protocol interfaces (HttpAdapter, SteamConfigAdapter)       |

### Adapters (`py_modules/adapters/`)

| Module                    | Lines | Domain                                              |
| ------------------------- | ----- | --------------------------------------------------- |
| `romm/http.py`            | ~320  | RomM HTTP client — auth, SSL, retry, platform map   |
| `steam_config.py`         | ~200  | Steam VDF read/write, grid dir, Steam Input config  |
| `persistence.py`          | ~160  | Settings/state/cache JSON I/O (atomic writes)       |
| `romm/save_api/protocol.py` | ~90 | SaveApiProtocol interface                           |
| `romm/save_api/v46.py`   | ~80   | RomM 4.6.1 save API adapter                        |
| `romm/save_api/v47.py`   | ~40   | RomM 4.7.0 save API adapter                        |
| `romm/version_router.py` | ~75   | Proxy selecting v46/v47 SaveApi by server version   |

### Other

| Module                    | Lines | Domain                                              |
| ------------------------- | ----- | --------------------------------------------------- |
| `main.py`                 | ~940  | Plugin class — callable routing, lifecycle, bootstrap |
| `bootstrap.py`            | ~200  | Composition root — wires adapters and services      |
| `models/save_sync.py`     | ~50   | Domain dataclasses (SaveFile, SaveConflict, etc.)   |
| `lib/es_de_config.py`     | ~740  | ES-DE config parser — core resolution, gamelist.xml |
| `lib/retrodeck_config.py` | ~90   | RetroDECK path resolution (roms, saves, BIOS)      |
| `lib/errors.py`           | ~80   | Exception hierarchy (RommApiError, classify_error)  |

Total: ~7500 lines across services, adapters, models, utilities, bootstrap, and main.py.

## Composition Root (`bootstrap.py`)

The composition root has two functions:

1. **`bootstrap()`** — creates adapter instances (PersistenceAdapter, RommHttpAdapter, SteamConfigAdapter, VersionRouter). Called early in `Plugin._main()` before state is loaded.

2. **`wire_services()`** — creates all 8 service instances, injecting adapters and live state references. Called after state dicts are populated so services get fully-initialized references.

This two-phase approach exists because services need references to state dicts that are loaded by adapters in between.

## Protocol Interfaces

Services never import concrete adapter implementations. Instead, they depend on Protocol interfaces:

- **`HttpAdapter`** (`services/protocols.py`) — defines `request()`, `download()`, `json_request()`, `upload_multipart()`, `with_retry()`, etc.
- **`SteamConfigAdapter`** (`services/protocols.py`) — defines `grid_dir()`, `read_shortcuts()`, `write_shortcuts()`, `set_steam_input_config()`.
- **`SaveApiProtocol`** (`adapters/romm/save_api/protocol.py`) — defines `list_saves()`, `download_save()`, `upload_save()`, `delete_save()`.

The `VersionRouter` implements `SaveApiProtocol` and delegates to either `SaveApiV46` or `SaveApiV47` based on the detected RomM server version.

## Boundary Enforcement

### 1. import-linter (CI-enforced)

Four contracts in `.importlinter` enforce layer boundaries:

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

# Utilities must not import services or adapters
[importlinter:contract:utilities-independence]
type = forbidden
source_modules = lib
forbidden_modules = services, adapters

# Services must be independent of each other
[importlinter:contract:service-independence]
type = independence
modules = services.library_sync, services.save_sync, services.playtime, ...
```

Run with `PYTHONPATH=py_modules lint-imports` (or `mise run lint`). CI gates on this.

### 2. Convention: underscore prefix

All internal methods use `_` prefix. Public callables (exposed to frontend via `callable()`) have no prefix. `main.py` callable methods delegate directly to the corresponding service method.

## Service Dependency Summary

| Service             | Depends on (injected)                                    |
| ------------------- | -------------------------------------------------------- |
| **LibrarySync**     | HttpAdapter, SteamConfigAdapter, MetadataService*        |
| **SaveSync**        | SaveApiProtocol, with_retry/is_retryable callbacks       |
| **Playtime**        | SaveApiProtocol, with_retry/is_retryable callbacks       |
| **Downloads**       | HttpAdapter                                              |
| **Firmware**        | HttpAdapter                                              |
| **SgdbArtwork**     | HttpAdapter, SteamConfigAdapter                          |
| **Metadata**        | HttpAdapter                                              |
| **Achievements**    | HttpAdapter                                              |

*MetadataService is injected into LibrarySyncService as a collaborator, not imported — preserving the independence contract.

All services also receive shared state dicts (`state`, `settings`, `save_sync_state`, etc.) and utility callbacks (`save_state`, `emit`, `log_debug`) by constructor injection.
