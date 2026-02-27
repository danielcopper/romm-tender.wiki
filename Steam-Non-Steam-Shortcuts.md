# Steam Non-Steam Shortcuts

Technical reference for how decky-romm-sync creates, manages, and launches non-Steam shortcuts. This covers the `SteamClient.Apps.AddShortcut` API, VDF format details, and app ID generation.

## AddShortcut API Behavior

### Signature

```typescript
SteamClient.Apps.AddShortcut(name: string, exe: string, startDir: string, launchOptions: string): Promise<number>
```

Returns the new shortcut's `appId` (a number), or `0`/`null` on failure.

### What it actually does

Despite accepting four parameters, `AddShortcut` **ignores `startDir` and `launchOptions`**. This was confirmed by the [MoonDeck plugin](https://github.com/FrogTheFrog/moondeck) developers. Only `name` and `exe` are used during creation.

To set all shortcut properties reliably, call the `Set*` methods **after a 500ms delay**:

```typescript
const appId = await SteamClient.Apps.AddShortcut(name, exe, "", "");
await delay(500);

SteamClient.Apps.SetShortcutName(appId, name);
SteamClient.Apps.SetShortcutExe(appId, exe);
SteamClient.Apps.SetShortcutStartDir(appId, startDir);
SteamClient.Apps.SetAppLaunchOptions(appId, launchOptions);
```

The 500ms delay is critical. Without it, the `Set*` calls may silently fail because Steam has not finished registering the new app internally.

### Exe quoting

**Do NOT pass quoted exe paths to `AddShortcut` or `SetShortcutExe`.** The API handles quoting internally. Passing `"\"path/to/exe\""` (pre-quoted) results in double-quoting, which causes launches to fail with "file not found."

Pass the raw path:
```typescript
SteamClient.Apps.SetShortcutExe(appId, "/home/deck/homebrew/plugins/decky-romm-sync/bin/romm-launcher");
```

### Updating existing shortcuts

Calling `Set*` methods on an existing shortcut to change its `exe`, `startDir`, or `launchOptions` **may not take effect reliably**. If launch configuration needs to change, the safest approach is to delete and recreate the shortcut (re-sync).

Simple display property changes (name, artwork) work fine via `Set*`.

See: `src/utils/steamShortcuts.ts`

## BIsModOrShortcut

Non-Steam shortcuts return `BIsModOrShortcut() = true` by default. This is their natural state — Steam uses this flag to determine how to render and launch an app.

An earlier version of the plugin used a "bypass counter" pattern (inspired by MetaDeck) to temporarily return `false` from `BIsModOrShortcut()` so that Steam would render metadata sections (description, developer, etc.) on the game detail page. This approach was **dropped in Phase 5.6** because it caused launch failures — Steam skips the shortcut launch path when `BIsModOrShortcut()` returns `false`.

The current approach owns the entire game detail UI via custom React components (`RomMPlaySection`, `RomMGameInfoPanel`, `CustomPlayButton`) injected through route patching. This avoids fighting Steam's internal rendering logic.

See: `src/patches/gameDetailPatch.tsx`, `src/components/RomMPlaySection.tsx`

## VDF Format Notes

The plugin primarily uses the frontend `SteamClient.Apps.AddShortcut()` API. However, legacy VDF support remains in the backend for reference and artwork ID generation.

### shortcuts.vdf structure

Steam stores non-Steam shortcuts in a binary VDF file at:
```
~/.local/share/Steam/userdata/<user_id>/config/shortcuts.vdf
```

Each entry has these key fields:

| VDF Field | Format | Notes |
| --- | --- | --- |
| `AppName` | string | Display name |
| `Exe` | string | **Quoted** path: `"/path/to/exe"` |
| `StartDir` | string | **Quoted** path: `"/path/to/dir"` |
| `LaunchOptions` | string | Unquoted: `romm:42` |
| `appid` | signed int32 | CRC32-based (see App ID Calculation) |
| `icon` | string | Icon path or hash |
| `tags` | object | Collection tags: `{"0": "RomM", "1": "Platform"}` |

### AddShortcut vs VDF quoting

When writing directly to `shortcuts.vdf` (the deprecated backend path), the `Exe` and `StartDir` fields **must** be wrapped in double quotes:

```python
entry = {
    "Exe": f'"{exe}"',        # VDF requires quotes
    "StartDir": f'"{start_dir}"',
}
```

When using `SteamClient.Apps.AddShortcut()` (the current frontend path), **do NOT quote** — the API adds quotes internally.

See: `py_modules/lib/steam_config.py`, `py_modules/lib/sync.py`

## App ID Calculation

Non-Steam shortcuts use a CRC32-based app ID derived from the concatenation of `exe + name`.

### Algorithm

```python
import binascii
import struct

def generate_app_id(exe: str, name: str) -> int:
    """Signed int32 app ID (what Steam uses internally)."""
    key = exe + name
    crc = binascii.crc32(key.encode("utf-8")) & 0xFFFFFFFF
    return struct.unpack("i", struct.pack("I", crc | 0x80000000))[0]

def generate_artwork_id(exe: str, name: str) -> int:
    """Unsigned int32 for grid artwork filenames."""
    key = exe + name
    crc = binascii.crc32(key.encode("utf-8")) & 0xFFFFFFFF
    return crc | 0x80000000
```

### Artwork file naming

Grid artwork is stored at `userdata/<user_id>/config/grid/` with filenames based on the artwork ID:

| Suffix | Artwork Type |
| --- | --- |
| `<id>p.png` | Portrait grid (cover) |
| `<id>_hero.png` | Hero banner |
| `<id>_logo.png` | Logo overlay |
| `<id>.png` | Wide grid / horizontal |
| `<id>_icon.png` | Icon |

### Frontend vs backend IDs

When using `AddShortcut()`, Steam returns the actual `appId` directly. The CRC32 calculation is only needed when:
- Writing directly to `shortcuts.vdf` (deprecated path)
- Generating artwork filenames for grid images (still used by SGDB artwork management)

See: `py_modules/lib/steam_config.py`

## Key Files

| File | Purpose |
| --- | --- |
| `src/utils/steamShortcuts.ts` | `addShortcut()`, `removeShortcut()`, `getExistingRomMShortcuts()` — frontend shortcut CRUD |
| `src/utils/syncManager.ts` | Listens for `sync_apply` events, orchestrates shortcut creation/removal, artwork application, collection management |
| `src/patches/gameDetailPatch.tsx` | Route patch for `/library/app/:appid` — injects RomMPlaySection for custom game detail UI |
| `src/patches/metadataPatches.ts` | Store patches for description, associations, categories, release date display |
| `py_modules/lib/steam_config.py` | CRC32 app ID generation, VDF read/write (deprecated), Steam Input config |
| `py_modules/lib/sync.py` | Backend sync engine — builds shortcut data, emits `sync_apply` to frontend |
| `bin/romm-launcher` | Bash script invoked by Steam — parses `romm:<id>`, looks up ROM path, launches RetroDECK |

## Common Pitfalls

### Quoting exe breaks launches

Pre-quoting the exe path in `AddShortcut` or `SetShortcutExe` causes double-quoting. Steam tries to execute `""/path/to/exe""` and fails with "file not found." Always pass raw paths through the SteamClient API.

### Empty Set* params after AddShortcut

Calling `Set*` methods too quickly after `AddShortcut` (before the 500ms delay) results in the properties not being saved. The shortcut appears in the library but with wrong or missing exe/startDir/launchOptions. Launches fail or open the wrong thing.

### Shortcut property updates are unreliable

Changing `exe`, `startDir`, or `launchOptions` on existing shortcuts via `Set*` calls sometimes does not persist. The workaround is to delete and recreate the shortcut. The sync engine handles this by processing removals before additions.

### AddShortcut timing between shortcuts

When creating multiple shortcuts in a loop, a 50ms delay between each `addShortcut()` call prevents corrupting Steam's internal shortcut state. Without this delay, some shortcuts may silently fail to register.
