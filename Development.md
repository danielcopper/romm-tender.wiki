# Development

Guide for setting up a development environment and contributing to decky-romm-sync.

## Prerequisites

- [mise](https://mise.jdx.dev/) — manages Node, pnpm, and Python versions
- Git
- A Steam Deck or Linux PC with [Decky Loader](https://decky.xyz/) installed (for testing)

## Setup

```bash
git clone https://github.com/danielcopper/decky-romm-sync.git
cd decky-romm-sync
mise install          # installs Node LTS, pnpm, Python
mise run setup        # installs JS + Python dependencies
```

This creates a Python virtual environment (auto-activated by mise via `_.python.venv` in `mise.toml`) and installs all npm packages.

## Building

```bash
pnpm build            # Rollup -> dist/index.js
```

The frontend is bundled with Rollup into a single `dist/index.js` file that Decky Loader serves.

## Testing

```bash
python -m pytest tests/ -q     # run all 949 backend tests
mise run test                   # same thing via mise
```

To run with coverage:

```bash
python -m pytest tests/ -q --cov=py_modules --cov=main --cov-report=term --cov-branch
```

Tests are split per backend module in `tests/test_*.py` with shared mocks in `tests/conftest.py`. The `conftest.py` provides a mock `decky` module so tests run without Decky Loader.

Every backend feature or callable where testing makes sense should have unit tests covering:
- **Happy path** — normal successful operation
- **Bad path** — invalid input, missing data, API errors, network failures
- **Edge cases** — empty strings, None values, boundary conditions

## Dev Reload

```bash
mise run dev          # builds frontend + restarts plugin_loader
```

This runs `pnpm build` and then `sudo systemctl restart plugin_loader` to pick up changes. For backend-only changes, restarting the plugin loader is sufficient without rebuilding.

## Deploying to Device

For development, symlink the repo into the plugins directory:

```bash
sudo ln -sf "$(pwd)" ~/homebrew/plugins/decky-romm-sync
sudo systemctl restart plugin_loader
```

This way, rebuilds take effect immediately after a Decky restart.

## Linting

```bash
PYTHONPATH=py_modules lint-imports   # check service/adapter layer rules
mise run lint                        # same via mise
```

The `.importlinter` config enforces four layer boundary contracts:
- Services must not import concrete adapter implementations (Protocols are allowed)
- Adapters must not import services
- Utilities (`lib/`) must not import services or adapters
- Services must be independent of each other (no cross-service imports)

See [[Backend Architecture]] for details.

## Code Quality

- **SonarCloud** — CI-based analysis on every PR and push to main. Quality Gate enforces 80% coverage on new code, 0 bugs, 0 vulnerabilities.
- **Ruff** — Python linting in CI.
- **basedpyright** — Type checking in CI.
- **import-linter** — Layer boundary enforcement in CI (see Linting section above).
- **pytest-cov** — Branch coverage reported to SonarCloud.

## Project Structure

```
main.py                              # Plugin entry point, callable routing, bootstrap
py_modules/
  bootstrap.py                       # Composition root — wires adapters and services
  services/                          # Business logic (8 services, ~4400 lines)
    protocols.py                     # Protocol interfaces (HttpAdapter, SteamConfigAdapter)
    library_sync.py                  # Library sync engine
    save_sync.py                     # Save file sync, conflict detection
    playtime.py                      # Playtime tracking via RomM notes
    downloads.py                     # ROM download engine
    firmware.py                      # BIOS/firmware management
    sgdb_artwork.py                  # SteamGridDB artwork
    metadata.py                      # ROM metadata caching
    achievements.py                  # RetroAchievements integration
  adapters/                          # I/O boundaries (~960 lines)
    persistence.py                   # Settings/state/cache JSON I/O
    steam_config.py                  # Steam VDF, grid dir, Steam Input
    romm/
      http.py                        # RomM HTTP client
      version_router.py              # SaveApi version proxy (v46/v47)
      save_api/
        protocol.py                  # SaveApiProtocol interface
        v46.py                       # RomM 4.6.1 save adapter
        v47.py                       # RomM 4.7.0 save adapter
  models/                            # Domain dataclasses
  lib/                               # Utilities (errors, ES-DE config, RetroDECK paths)
src/                                 # Frontend TypeScript
  index.tsx                          # Plugin entry, event listeners, QAM router
  components/                        # React components (QAM pages, game detail UI)
  patches/                           # Route and store patches
  api/backend.ts                     # callable() wrappers (typed)
  types/                             # TypeScript interfaces and Steam API declarations
  utils/                             # Shortcut CRUD, sync, downloads, collections
bin/romm-launcher                    # Bash launcher for RetroDECK
defaults/config.json                 # 149 platform slug -> RetroDECK system mappings
tests/                               # Backend unit tests (949 tests)
```

See [[Backend Architecture]] for the service/adapter design, dependency diagram, and layer enforcement rules.
