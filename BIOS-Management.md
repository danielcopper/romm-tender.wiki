# BIOS Management

Some emulated systems require BIOS files to run games. Without the correct BIOS files, games for those systems will fail to launch. The plugin can download BIOS files directly from your RomM server.

## What Are BIOS Files?

BIOS (Basic Input/Output System) files are firmware dumps from original hardware. Emulators need them to accurately simulate the console's boot process. Common examples:

- **PlayStation** — `scph5501.bin` (and other regional variants)
- **Dreamcast** — `dc_boot.bin`, `dc_flash.bin`
- **Saturn** — `sega_101.bin`, `mpr-17933.bin`

Not all systems need BIOS files. Cartridge-based systems like Game Boy, SNES, and Genesis typically work without them.

## BIOS Status on the Game Detail Page

When you open a game that belongs to a platform with BIOS files on your RomM server, the game detail panel shows a BIOS status indicator:

- **Green** — "BIOS ready (X files)" — all BIOS files are downloaded
- **Orange** — "BIOS required — X/Y downloaded" — some files are missing

Tap the BIOS status indicator to see a detailed list of individual files and which ones are present or missing.

[Screenshot: Game detail page showing orange BIOS status with "3/5 downloaded"]

[Screenshot: BIOS file list overlay showing individual files with checkmarks and "Missing" labels]

## BIOS Manager

The dedicated BIOS management page shows all platforms that have firmware files on your RomM server.

1. From the main QAM page, tap **BIOS Files**
2. Platforms with synced games that need BIOS files appear first, marked with "BIOS needed"
3. Each platform shows how many files are downloaded vs. available (e.g. "3 / 5 files")
4. Tap **Show Files** to see the individual file list for a platform
5. Tap **Download All** to download all missing BIOS files for a platform

[Screenshot: BIOS Manager page showing platforms with download counts and Download All buttons]

BIOS files are downloaded to your RetroDECK bios directory (e.g. `~/retrodeck/bios/`). Some platforms use subdirectories — for example, Dreamcast BIOS goes into `bios/dc/` and PS2 BIOS goes into `bios/pcsx2/bios/`. The plugin handles the correct placement automatically.

## Which Systems Need BIOS?

This depends on what's uploaded to your RomM server. Common systems that require BIOS files include PlayStation, PS2, Saturn, Dreamcast, and some arcade systems. The plugin only shows BIOS status for platforms that have firmware files in your RomM library.

## Active Core Detection

Different emulator cores can have different BIOS requirements for the same platform. The plugin detects which core RetroDECK is actually configured to use and filters the BIOS list accordingly, so you only see the files that matter for your setup.

**Example: Game Boy Advance**
- With **mGBA** (RetroDECK's default), `gba_bios.bin` is shown as *optional* — mGBA has a built-in high-level BIOS replacement
- With **gpSP**, `gba_bios.bin` is shown as *required* — gpSP cannot run without it

The active core name appears as a badge in both the game detail page BIOS indicator and the BIOS Manager. This tells you at a glance which core the plugin is filtering for.

**How the core is determined:**
The plugin reads RetroDECK's ES-DE configuration (`es_systems.xml`) to find the default emulator for each platform — the first listed core is treated as the default. If you've set a per-system override in `gamelist.xml`, the plugin picks that up too.

If core detection fails for any reason, the plugin falls back to showing all BIOS files for the platform. This is the safe default — you'll see everything rather than potentially missing a required file.

---

**Previous:** [Managing Games](Managing-Games) | **Next:** [RetroDECK Path Migration](RetroDECK-Path-Migration)
