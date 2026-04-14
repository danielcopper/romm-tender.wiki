![decky-romm-sync](assets/banner.png)

# decky-romm-sync

A [Decky Loader](https://decky.xyz/) plugin that syncs your self-hosted [RomM](https://github.com/rommapp/romm) ROM library into Steam as Non-Steam shortcuts. Games launch through [RetroDECK](https://retrodeck.net/).

- Browse your entire RomM library directly from Steam's Gaming Mode
- Download ROMs on-demand with cover art, hero banners, logos, and metadata
- Manage BIOS files for systems that require them
- Sync save files between devices through your RomM server

## User Guide

1. **[[Getting Started]]** — Prerequisites, installation, and first-time setup
2. **[[Configuration]]** — Connection settings, SteamGridDB API key, Steam Input, debug options
3. **[[Syncing Your Library]]** — How sync works, per-platform toggles, collections, artwork
4. **[[Managing Games]]** — Game detail panel, downloading ROMs, uninstalling, refreshing metadata
5. **[[BIOS Management]]** — What BIOS files are, checking status, downloading per-platform
6. **[[RetroDECK Path Migration]]** — Moving your RetroDECK installation between storage locations
7. **[[Save Sync]]** — Auto-sync, conflict resolution modes, manual sync, failed sync retries
8. **[[Troubleshooting]]** — Common issues, fixes, Danger Zone explained

## Technical Reference

Developer-oriented documentation for contributors and those interested in the internals.

- **[[Steam Non-Steam Shortcuts]]** — AddShortcut API, VDF format, app ID generation
- **[[Backend Architecture]]** — Service/adapter architecture, dependency diagram, boundary enforcement
- **[[Config Source Parsers]]** — One-parser-per-source principle, source catalog, parser layout template for local config/metadata files
- **[[Development]]** — Developer setup, building, testing, dev reload
- **[[Save File Sync Architecture]]** — Three-way conflict detection, session tracking, state schema, device registration
- **[[Steam Remote Play and Cross-Device Shortcuts]]** — Remote Play discovery protocol, phantom shortcuts, detection APIs
