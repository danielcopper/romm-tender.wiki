# Development History

Completed development phases, summarized for context. Active work is tracked on the [GitHub Projects board](https://github.com/users/danielcopper/projects/2).

## Phase 1: Plugin Skeleton + Settings
Plugin loads in Decky, QAM shows settings, connects to RomM. Settings persistence, connection test, platform mapping (149 entries). Released as v0.1.0.

## Phase 2: Sync + Steam Shortcuts
All RomM games appear as Non-Steam shortcuts via `SteamClient.Apps.AddShortcut()`. Artwork via URL-encoding fix. Per-platform sync toggles. Per-platform and bulk removal in DangerZone. Collections via `collectionStore` API. State persistence.

## Phase 3: Download Manager + Multi-Disc
On-demand ROM downloads with progress tracking. Multi-disc support (M3U handling). Pre-download storage check. Download request from launcher. Game detail page injection showing install status. Uninstall All in DangerZone.

## Phase 3.5: Pre-Alpha Bug Fixes
7 bugs fixed: gamepad navigation on detail page (Focusable → DialogButton), launcher state path + `-s` flag removal, Steam Input three-option dropdown (Default/Force On/Force Off), BIOS download from RomM firmware API, BIOS slug mapping (`psx` → `["psx", "ps"]`), BIOS list collapse, RetroArch `input_driver` fix (`"x"` → `"sdl2"` for Wayland).

## Phase 4: Artwork, Metadata & Native Steam Integration
**4A — Full Artwork**: SteamGridDB integration for hero banner, logo, wide grid (via `igdb_id` → `sgdb_id` lookup). Logo position saved. Artwork cached to disk. Icon via VDF write.
**4B — Native Metadata**: Store patching via `afterPatch` (descriptions, developers, genres, release date, controller support). On-demand fetch + 7-day cache in `metadata_cache.json`.

## Phase 4.5: Bug Fixes + Codebase Restructuring
**Bug fixes**: Download button on Steam Deck, DangerZone count refresh (modal → inline confirmation), Steam Remote Play phantom shortcuts documented + DangerZone protected.
**Restructuring**: `main.py` split into `lib/` mixin modules. Tests split from monolithic `test_main.py` into per-module files.

## Phase 5: Save File Sync
Bidirectional `.srm` save sync between RetroDECK and RomM. Three-way conflict detection, four resolution modes (ask_me, newest_wins, always_upload, always_download). Pre-launch and post-exit sync, manual "Sync All Saves Now". Device registration, session detection, playtime tracking via RomM user notes. Native Steam playtime display. Conflict resolution popup. Save sync settings QAM page.

## Phase 5.6: Game Detail Page
Custom game detail page for RomM games. RomMPlaySection with info items (Last Played, Playtime, Achievements, Save Sync, BIOS). RomMGameInfoPanel for metadata. CustomPlayButton with play/download/syncing/conflict/launching states + dropdown menu. Cache-first rendering. SGDB artwork restore. Delete save/BIOS files. Live reactivity via `romm_data_changed` events.

## Phase 6: Bug Fixes & Stability
State consistency/startup pruning, SSL verification, settings permissions (0600), BIOS status reporting (553-entry registry with required/optional/hash validation), RetroDECK path resolution (SD card support, migration UI), per-core BIOS filtering (expat-based ES-DE config parser, core_defaults.json fallback). Per-game and per-platform core switching UI.

## QAM Menu Restructuring
7 pages consolidated to 4. Delta sync with preview before apply. Consistent sync progress display.

## Phase 7: RetroAchievements + Game Detail Tabs
RetroAchievements integration with progress, caching, RA username auto-fetch. Tabbed game detail layout (GAME INFO | ACHIEVEMENTS | SAVES | BIOS). Trophy badge with gold sparkle animation. Full achievement list with earned/locked sections.

## Architecture Migration (R1 + R2 + Post-Migration)
**R1** — Architecture foundation: `PersistenceAdapter`, `RommHttpAdapter`, `bootstrap.py`.
**R2** — Save sync service layer: `SaveService`, `PlaytimeService`, `SaveApiProtocol`, `VersionRouter`.
**Mixin-to-Service Migration** (PR #104) — Dissolved all 10 mixins. `class Plugin:` has zero inheritance. 9 services + 3 adapters via pure composition. Protocols in `services/protocols.py`. import-linter enforces 4 layer boundary contracts.
**Post-Migration** (PR #105) — Naming consistency, SonarCloud CI with coverage, 55 findings fixed.
**Architecture Review** (PR #107) — Cosmic Python audit, Protocols consolidated, es_de_config split into CoreResolver + GamelistXmlEditor, MigrationService extracted, WiiU launch fix, scroll fix.
**Code Quality** (PR #108) — External review fixes, encapsulation, SaveApiProtocol sync, WiringConfig dataclass, pre-commit hook.
**Drop v4.6 Support** (#244) — Consolidated `RommApiV46` + `RommApiV47` + `ApiRouter`/`VersionRouter` into single `RommApi` adapter. Removed version routing and capabilities system. Hard minimum version gate at RomM 4.8.1 (the version this iteration was tested against). Added polished version error page replacement for both QAM and game detail.
