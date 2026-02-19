# Getting Started

## What is decky-romm-sync?

decky-romm-sync is a [Decky Loader](https://decky.xyz/) plugin that connects your self-hosted [RomM](https://github.com/rommapp/romm) ROM library to Steam. Every game in your RomM library appears as a Non-Steam shortcut in the Steam Library, complete with cover art, metadata, and collections. Games launch through [RetroDECK](https://retrodeck.net/).

## Prerequisites

Before installing the plugin, you need:

1. **A RomM server** — a running RomM instance with your ROM library. You'll need the server URL, a username, and a password. Each user should have their own RomM account (see [Save Sync](Save-Sync) for why this matters).

2. **RetroDECK** — installed on your Steam Deck or Linux PC. RetroDECK handles the actual emulation. The plugin creates shortcuts that launch games through RetroDECK.

3. **Decky Loader** — the plugin framework for Steam's Gaming Mode. Install it from [decky.xyz](https://decky.xyz/) if you haven't already.

4. **A personal RomM account** — save sync ties saves to the authenticated user. Use your own account, not a shared one.

## Installation

1. Open the Quick Access Menu (QAM) in Gaming Mode by pressing the **...** button
2. Go to the Decky Loader tab (the plug icon)
3. Open the Decky Store
4. Search for **decky-romm-sync** and install it
5. The plugin appears in your QAM under the Decky tab

[Screenshot: Decky Store with decky-romm-sync plugin]

## First-Time Setup

After installation, you need to connect the plugin to your RomM server:

1. Open the QAM and find **decky-romm-sync**
2. Tap **Connection Settings**
3. Enter your RomM server URL (e.g. `http://192.168.1.100:8080`)
4. Enter your username and password
5. Tap **Save Settings**, then **Test Connection** to verify

[Screenshot: Connection Settings page with URL, username, and password fields]

Once connected, you're ready to sync your library. See [Configuration](Configuration) for additional settings, or jump straight to [Syncing Your Library](Syncing-Your-Library).

---

**Next:** [Configuration](Configuration)
