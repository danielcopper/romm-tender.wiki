# Backend Architecture

## Overview

The Python backend (`main.py` + `py_modules/lib/`) uses a **mixin-based** architecture. Decky Loader automatically adds `py_modules/` to `sys.path`, so imports use `from lib.xxx import ...` as if `lib/` were a top-level package. A single `Plugin` class inherits from 9 mixin classes, each owning a distinct domain. At runtime, Python's MRO (Method Resolution Order) composes them into one object — all methods are accessible on `self`, and Decky's `callable()` discovery works transparently.

```python
class Plugin(StateMixin, RommClientMixin, SgdbMixin, SteamConfigMixin,
             FirmwareMixin, MetadataMixin, DownloadMixin, SyncMixin, SaveSyncMixin)
```

## Module Responsibilities

| Module            | Lines | Domain                                                       |
| ----------------- | ----- | ------------------------------------------------------------ |
| `state.py`        | ~110  | Settings, state, metadata cache persistence                  |
| `romm_client.py`  | ~80   | RomM HTTP client, platform config loading                    |
| `steam_config.py` | ~200  | VDF operations, Steam paths, Steam Input config              |
| `firmware.py`     | ~240  | BIOS/firmware status, download, platform checks              |
| `metadata.py`     | ~95   | ROM metadata extraction, caching (7-day TTL)                 |
| `sgdb.py`         | ~280  | SteamGridDB artwork fetch, API key management                |
| `downloads.py`    | ~390  | ROM downloads, multi-file/ZIP, M3U, cleanup                  |
| `sync.py`         | ~710  | Sync engine, registry, artwork, platform management          |
| `save_sync.py`    | ~1260 | Save file sync, device registration, conflict detection      |
| `main.py`         | ~140  | Plugin class composition, lifecycle, thin settings callables |

Total: ~3500 lines across 9 modules + main.py.

## Runtime Dependency Diagram

Each mixin documents its runtime dependencies via a `TYPE_CHECKING` Protocol. These are the `self.*` attributes and methods each mixin calls at runtime — provided by other mixins through the shared `Plugin` instance.

```
                    +------------+
                    |   state    |  (no dependencies)
                    +------------+
                          ^
              +-----------+-----------------------+
              |           |                       |
        +---------+  +-------------+        +----------+
        |  romm   |  |   steam     |        | metadata |
        | client  |  |   config    |        |          |
        +---------+  +-------------+        +----------+
         ^    ^           ^                  ^    ^
         |    |           |                  |    |
     +---+    +-----------+------------------+    |
     |        |           |                       |
     |   +----+----+  +---+--+  +----------+      |
     |   |firmware |  | sgdb |  |downloads |      |
     |   +---------+  +------+  +----------+      |
     |        ^           ^          ^            |
     |        |           |          |            |
     |        +-----------+----------+            |
     |                    |                       |
     |              +-----+----+                  |
     +--------------+   sync   +------------------+
     |              +----------+
     |
+----+------+
| save_sync |
+-----------+
```

Arrow direction: depends-on (A -> B means A calls methods from B).

### Dependency Summary

| Module | Depends on |
| --- | --- |
| **state** | (none) |
| **romm_client** | state |
| **steam_config** | state |
| **metadata** | state, romm_client |
| **firmware** | state, romm_client |
| **sgdb** | state, romm_client |
| **downloads** | state, romm_client |
| **sync** | state, romm_client, steam_config, metadata |
| **save_sync** | state, romm_client |

## Boundary Enforcement

### 1. import-linter (compile-time)

The `.importlinter` config enforces an **independence contract**: no mixin module may import from any other mixin module at the file level. This prevents accidental tight coupling.

```ini
[importlinter:contract:mixin-independence]
name = Mixins must not import each other
type = independence
modules =
    lib.state
    lib.romm_client
    lib.sgdb
    lib.steam_config
    lib.firmware
    lib.metadata
    lib.downloads
    lib.sync
    lib.save_sync
```

Run with `PYTHONPATH=py_modules lint-imports` (or `mise run lint`). CI gates on this.

### 2. TYPE_CHECKING Protocols (documentation)

Each mixin declares a `_*Deps` Protocol inside `if TYPE_CHECKING:` that documents exactly which `self.*` attributes and methods it expects at runtime. These have zero runtime cost — they exist purely as documentation and for IDE support.

```python
if TYPE_CHECKING:
    class _MetadataDeps(Protocol):
        _metadata_cache: dict
        _state: dict
        loop: asyncio.AbstractEventLoop
        def _log_debug(self, msg: str) -> None: ...
        def _romm_request(self, path: str) -> Any: ...
        def _save_metadata_cache(self) -> None: ...
```

### 3. Convention: underscore prefix

All internal/cross-mixin methods use `_` prefix. Public callables (exposed to frontend via `callable()`) have no prefix. This makes it clear which methods are API surface vs internal wiring.

## When to Reconsider

The mixin pattern works well at the current scale (~3500 lines across 9 modules), though approaching the threshold below. Consider switching to **delegation** (separate service objects injected into Plugin) if:

- The codebase exceeds ~4000 lines of backend logic (currently ~3500)
- Multiple contributors need to work on modules simultaneously
- Circular runtime dependencies emerge between mixins
- Testing requires isolating one mixin from another's side effects
