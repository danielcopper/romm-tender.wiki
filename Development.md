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
python -m pytest tests/ -q     # run all backend tests
mise run test                   # same thing via mise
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
PYTHONPATH=py_modules lint-imports   # check mixin independence contract
mise run lint                        # same via mise
```

The `.importlinter` config enforces that no backend mixin module imports from another mixin module directly. See [[Backend Architecture]] for details.

## Project Structure

```
main.py                              # Plugin entry point, composes mixin classes
py_modules/lib/                      # Backend mixin modules (9 modules, ~3500 lines)
src/                                 # Frontend TypeScript
src/index.tsx                        # Plugin entry, event listeners, QAM router
src/components/                      # React components (QAM pages, game detail UI)
src/patches/                         # Route and store patches
src/api/backend.ts                   # callable() wrappers (typed)
src/types/                           # TypeScript interfaces and Steam API declarations
src/utils/                           # Shortcut CRUD, sync, downloads, collections
bin/romm-launcher                    # Bash launcher for RetroDECK
defaults/config.json                 # 149 platform slug -> RetroDECK system mappings
tests/                               # Backend unit tests
```

See [[Backend Architecture]] for details on the mixin-based backend design.
