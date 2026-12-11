# d2pt-hero-grid-syncer-linux

Syncs Dota2ProTracker hero grids across all local Linux Steam accounts before Dota 2 launches.

- Linux only (`bash` + `python3` 3.8+, no external dependencies)
- Auto-detects Steam `userdata` paths (native, Debian, Flatpak, Snap)
- Preserves custom hero grids and replaces old synced ones on patch updates
- Caches responses with `ETag` (`304`) and falls back to cache offline so game launch is never blocked

## Install

```bash
mkdir -p ~/.local/bin
curl -fsSL https://raw.githubusercontent.com/ElRizeru/d2pt-hero-grid-syncer-linux/main/dota2-grid-sync -o ~/.local/bin/dota2-grid-sync
chmod +x ~/.local/bin/dota2-grid-sync
```

## Setup

### Option 1: Steam Launch Options (manual)

In Steam, open **Dota 2 → Properties → General → Launch Options** and prepend the script before `%command%`:

```text
$HOME/.local/bin/dota2-grid-sync %command%
```

With `gamemoderun` or env variables:

```text
MANGOHUD=1 $HOME/.local/bin/dota2-grid-sync gamemoderun %command% -vulkan
```

With a specific preset:

```text
$HOME/.local/bin/dota2-grid-sync --preset d2pt-classic -- gamemoderun %command%
```

### Option 2: Patch all Steam accounts automatically

Close Steam first so it does not overwrite `localconfig.vdf`, then run:

```bash
steam -shutdown
~/.local/bin/dota2-grid-sync --patch-steam
```

Pass `--preset` or `--url` alongside `--patch-steam` to bake them into launch options. A backup (`localconfig.vdf.dota2-grid-sync.bak`) is saved before modifying any file.

## Presets

| Preset | Description |
| --- | --- |
| `role-tier-list` (default) | Role Tier List (S / A / B / C) |
| `d2pt-classic` | Dota2ProTracker Classic |
| `pro-meta` | Pro Tournament Meta (Pos 1–5) |
| `all` | All three presets combined |

## Manual Usage & Options

```bash
# Sync default preset (role-tier-list) across all accounts
dota2-grid-sync

# Sync a specific preset or combine multiple
dota2-grid-sync -p d2pt-classic
dota2-grid-sync -p role-tier-list,pro-meta
dota2-grid-sync -p all

# Sync a custom Valve v3 hero_grid_config.json URL
dota2-grid-sync -u https://example.com/hero_grid_config.json

# Overwrite hero_grid_config.json without keeping custom grids
dota2-grid-sync --replace

# Preview without modifying files
dota2-grid-sync --dry-run

# List built-in preset URLs
dota2-grid-sync --list-presets
```

Environment variables: `DOTA2_GRID_PRESET`, `DOTA2_GRID_URL`, `DOTA2_GRID_TIMEOUT`, `STEAM_USERDATA_DIRS`.

For Flatpak Steam, either place the script inside `~/.var/app/com.valvesoftware.Steam/data/` or grant read access to `~/.local/bin` via Flatseal / `flatpak override`.
