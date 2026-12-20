# apter & pacter

**apter** (for `apt`/`dpkg` on Debian, Ubuntu, Linux Mint) and **pacter** (for `pacman` on Arch Linux, CachyOS) are lightweight, noise-free helper and porcelain tools sharing the same clean, fast, UNIX-style CLI interface.

They remove the clutter, verbose metadata, cryptic flag combinations, and localized string variations of raw package managers while preserving predictable, safe behavior.

---

## Key Features

- **All-Repository Package Search**: `search` searches across repository package names and descriptions by default, highlighting installed packages in green. `pacter` also deduplicates packages shadowed across multiple repositories (such as CachyOS `cachyos-v3` and Arch `extra`).
- **Shell Glob Expansion**: Native shell glob pattern matching (`*`, `?`, `[...]`) across matching commands (`info`, `search`, `what`).
- **Clean Package Info**: `info` strips technical hashes, maintainers, and build metadata, showing plain-text descriptions alongside `Installed` vs `Candidate` versions.
- **Explicit Package Tracking (`world`)**:
  - `apter` tracks explicitly installed packages in `${XDG_STATE_HOME:-~/.local/state}/apter_world.log` (or `~/.apter_world.log`).
  - `pacter` queries `pacman`'s native explicitly-installed database (`pacman -Qe`), with optional `--top`, `--aur`/`--foreign`, `--native`, and `-v`/`--versions` filters.
- **Curbed, Deterministic Output**: Installation, upgrade, and removal operations force `LC_ALL=C` and stream-filter output to show clean action lines (while preserving warnings, errors, and optional dependencies). Wildcards are disallowed in `install` and `remove`.
- **Safe, Unified `check` & `upgrade`**: `check` inspects available updates without installing anything (`apt-get update` + dry-run on `apter`; read-only `checkupdates` on `pacter`, avoiding Arch partial-upgrade hazards). `upgrade` is self-contained on both systems — it refreshes, previews `old -> new`, and upgrades.
- **Clean `remove` & `purge`**: `remove` previews and removes both the target package and its now-unneeded dependencies (`apt-get remove --auto-remove` / `pacman -Rs`), while `purge` also drops config files or `.pacsave` backups. Pass `--keep-deps` to leave dependencies untouched.
- **Predictable Cache Cleanup (`clean`)**: Reports cache usage and frees space safely by default (`apt-get autoclean` / `paccache -rk2` + `-ruk0`), or wipes everything with `--all` (plus `--aur` for `paru`/`yay`).
- **Optional AUR Support (`pacter`)**: `pacter` uses pure `pacman` by default and supports `--aur` on `search`, `info`, `install`, `check`, `upgrade`, and `clean` via `paru` (or `yay`).
- **File Ownership & Contents (`who` / `what`)**: Find which package provides a command or file (`who`), or list all files owned by a package (`what`).
- **Clean History Timeline**: Parses `/var/log/apt/history.log` (`apter`) or `/var/log/pacman.log` (`pacter`) into an easy-to-read chronological timeline.

---

## Installation

Both `apter` and `pacter` are single, self-contained Bash scripts with no external dependencies beyond standard system utilities.

### Debian / Ubuntu / Linux Mint (`apter`)
```bash
git clone https://github.com/.../apter.git
cd apter
chmod +x apter
sudo cp apter /usr/local/bin/
```

### Arch Linux / CachyOS (`pacter`)
```bash
git clone https://github.com/.../apter.git
cd apter
chmod +x pacter
sudo cp pacter /usr/local/bin/
```
*(Optional: install `pacman-contrib` for `checkupdates` and `paccache` support, and run `pacter check --files` once to enable uninstalled file lookups in `pacter who`.)*

---

## Command Reference

All subcommands and aliases (`s`, `i`, `in`, `rm`, `purge`, `chk`, `ug`, `autoremove`, `cache`, `owner`, `files`, `hist`) work identically in both `apter` and `pacter` (`update`/`up` are kept as compatibility aliases for `check`).

### `search <query>`
Searches all repository package names and descriptions.
```bash
apter search clang               # Search for packages matching 'clang'
apter search 'clang-*'           # Search using shell glob pattern matching
pacter search --aur insync       # Include AUR packages in search (pacter)
```

### `info <package|glob...>`
Displays clean description and version status (`Installed` vs `Candidate`).
```bash
apter info clang                 # Info for clang package
apter info 'clang-1?'            # Info for all matching glob packages (clang-14..clang-19)
pacter info --aur insync         # Query AUR package info (pacter)
```

### `install [options] <package...>`
Installs exact packages. Wildcards are disallowed.
```bash
apter install sl htop            # Install packages and track in world file
apter install -y neovim          # Automatic yes to prompts
pacter install htop ripgrep      # Preview & cleanly install via pacman (--needed by default)
pacter install --aur insync      # Install AUR package interactively via paru/yay
```

### `remove [options] <package...>` / `purge [options] <package...>`
Previews and removes exact packages along with their unneeded dependencies (`--keep-deps` to leave dependencies). Wildcards are disallowed.
```bash
apter remove sl                  # Preview & remove package + unneeded deps (keep configs)
apter purge sl                   # Preview & remove package + unneeded deps + config files
pacter remove htop               # Preview & remove package + unneeded deps (pacman -Rs)
pacter purge htop                # Preview & remove package + unneeded deps without .pacsave (-Rns)
```

### `world [options]`
Lists explicitly installed packages formatted into columns.
```bash
apter world                      # Show tracked packages from apter_world.log
pacter world                     # Show explicitly installed packages (pacman -Qe)
pacter world --top               # Only top-level explicit packages (pacman -Qet)
pacter world --aur -v            # Explicitly installed AUR packages with versions
```

### `check [options]`
Checks for available package updates without installing anything.
```bash
apter check                      # Refresh APT index and list upgradable packages
apter check --files              # Also update apt-file database for 'apter who'
pacter check                     # Safely check updates via checkupdates (no sudo needed)
pacter check --files             # Also refresh pacman files DB (sudo pacman -Fy) for 'pacter who'
pacter check --aur               # Also check for AUR updates
```

### `upgrade [options]`
Refreshes package metadata, displays a clean `Installed -> Candidate` summary, and upgrades the system.
```bash
apter upgrade                    # Refresh index, preview, and perform APT upgrade
pacter upgrade                   # Preview & run full system upgrade (pacman -Syu)
pacter upgrade --aur             # Include AUR packages (paru/yay -Syu)
```

### `orphans [options]`
Lists or cleans any remaining unneeded auto-installed dependency packages.
```bash
apter orphans                    # List orphaned dependency packages
apter orphans --clean            # Cleanly remove orphaned packages (or 'autoremove')
pacter orphans --clean           # Remove orphaned packages (pacman -Rns)
```

### `clean [options]`
Inspects and cleans cached package archives (alias: `cache`).
```bash
apter clean                      # Safely remove obsolete .deb archives (apt-get autoclean)
apter clean --all                # Clear all cached .deb archives (apt-get clean)
pacter clean                     # Keep last 2 versions of installed pkgs & drop uninstalled (paccache)
pacter clean --all               # Clear all cached pacman archives (--keep 0)
pacter clean --aur               # Also clean paru/yay AUR build cache
pacter clean --dry-run           # Preview cache size and reclaimable space without deleting
```

### `who <file|command...>`
Finds which package provides a given file or command.
```bash
apter who /usr/bin/gcc           # Uses apt-file / dpkg-query
pacter who bash                  # Uses pacman -Qo (and pacman -F / pkgfile for uninstalled)
```

### `what <package|glob...>`
Lists all files installed by specified package(s). Supports shell glob patterns.
```bash
apter what adduser               # List files installed by adduser
pacter what 'clang*'             # List files installed by matching installed packages
```

### `history [options]`
Displays a clean timeline of past package operations from `/var/log/apt/history.log` (`apter`) or `/var/log/pacman.log` (`pacter`).
```bash
apter history                    # Show last 10 package operations
pacter history -n 5              # Show last 5 package operations
```

---

## License

Dedicated to the public domain under the [CC0 1.0 Universal License](LICENSE.md).
