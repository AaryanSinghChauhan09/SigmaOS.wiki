# SigmaOS System CLI Tooling

> [!NOTE]
> SigmaOS provides an integrated suite of native shell and CLI utilities designed for zero-friction system maintenance, network management, theming, and package operations.

## Overview of Core CLI Utilities

| Utility | Description | Flags / Subcommands |
|---------|-------------|---------------------|
| `sigmaos-update` | Full-stack system updater (packages, dotfiles, theme) | `--packages-only`, `--dotfiles-only`, `--theme-only`, `--dry-run` |
| `sigmaos-theme` | Wallust theme manager with 6 built-in presets and palette cycling | `list`, `apply <name>`, `next`, `prev`, `current`, `wallpaper <img>` |
| `sigmaos-wallpaper-set` | Wallpaper setter across Wayland & X11 backends + dynamic color extraction | `<image\|url>`, `--no-theme`, `--theme-only` |
| `sigmaos-pkgmgr` | High-level package manager frontend for pacman & AUR helpers (`yay`/`paru`) | `install`, `remove`, `search`, `update`, `clean`, `aur`, `orphans`, `check` |
| `sigmaos-network` | Keyboard-friendly network management wrapper around `nmcli` | `status`, `wifi [list\|connect\|off\|on]`, `ethernet`, `vpn`, `dns`, `speed` |
| `sigmaos-audio` | PipeWire / WirePlumber audio volume & output sink switcher | `status`, `volume <level>`, `toggle`, `mute`, `sinks`, `sources`, `set-sink` |
| `sigmaos-bluetooth` | BlueZ Bluetooth controller for pairing, connecting, and audio gear | `status`, `on`, `off`, `scan`, `devices`, `pair <MAC>`, `connect <MAC>` |
| `sigmaos-snapshot` | Btrfs system recovery manager & rollback controller with pacman hooks | `create [desc]`, `list [--json]`, `rollback <name>`, `diff`, `clean`, `hook` |
| `sigmaos-info` | Neofetch/fastfetch-style system hardware and environment summary | `--json`, `-h` |
| `sigmaos-doctor` | 54-point system diagnostic health audit suite | `--help`, `-h` |

---

## 1. Package Manager (`sigmaos-pkgmgr`)

`sigmaos-pkgmgr` provides a unified command set for managing official Arch packages via `pacman` and user repository packages via `yay` or `paru`:

```bash
# Install packages from repos or AUR
sigmaos-pkgmgr install neovim ripgrep

# Search both official repos and AUR
sigmaos-pkgmgr search hyprland

# Clean cache preserving 2 versions
sigmaos-pkgmgr clean

# Audit and remove orphaned dependencies
sigmaos-pkgmgr orphans

# Verify package database integrity
sigmaos-pkgmgr check
```

---

## 2. Network Manager (`sigmaos-network`)

```bash
# View network connectivity and assigned IP addresses
sigmaos-network status

# Scan and list available WiFi access points
sigmaos-network wifi list

# Connect to a WiFi network
sigmaos-network wifi connect "MyNetwork" "SecretPassphrase"

# Configure DNS to Cloudflare / custom servers
sigmaos-network dns set 1.1.1.1

# Measure network latency and throughput
sigmaos-network speed
```

---

## 3. Dynamic Theming & Wallpaper (`sigmaos-theme`, `sigmaos-wallpaper-set`)

SigmaOS uses Wallust to dynamically generate 16-color palettes from wallpapers or built-in presets:

```bash
# List available built-in themes
sigmaos-theme list
# Built-in: catppuccin-mocha, tokyo-night, nord, gruvbox-dark, cyber, zenith

# Apply a specific theme
sigmaos-theme apply tokyo-night

# Cycle to next theme in sequence (Waybar & Hyprland reload automatically)
sigmaos-theme next

# Set a wallpaper from local path or URL and generate theme
sigmaos-wallpaper-set ~/Pictures/wallpapers/mountain.png
sigmaos-wallpaper-set https://images.unsplash.com/photo-example.jpg
```

---

## 4. Audio & Bluetooth Stack (`sigmaos-audio`, `sigmaos-bluetooth`)

Zero-friction PipeWire audio switching and BlueZ device management from the shell:

```bash
# View active audio volume and PipeWire routing
sigmaos-audio status

# Adjust volume or mute
sigmaos-audio volume 65%
sigmaos-audio volume +5%
sigmaos-audio toggle

# List and switch audio output devices (e.g. speakers to USB DAC)
sigmaos-audio sinks
sigmaos-audio set-sink 48

# Scan and pair Bluetooth headphones
sigmaos-bluetooth scan
sigmaos-bluetooth pair AA:BB:CC:DD:EE:FF
sigmaos-bluetooth connect AA:BB:CC:DD:EE:FF
```

---

## 5. Btrfs Snapshot & Rollback Controller (`sigmaos-snapshot`)

SigmaOS safeguards system upgrades using automated Btrfs snapshots integrated directly with `pacman` transaction hooks (`05-sigmaos-snapshot-pre.hook` and `95-sigmaos-snapshot-post.hook`):

```bash
# View filesystem status and snapshot storage metrics
sigmaos-snapshot status

# Create a manual recovery snapshot
sigmaos-snapshot create "before_kernel_tweak"

# List all system snapshots
sigmaos-snapshot list
sigmaos-snapshot list --json

# Diff changed system files since snapshot creation
sigmaos-snapshot diff sigmaos_20261119_161458_manual_test

# Restore system state to previous snapshot
sigmaos-snapshot rollback sigmaos_20261119_161458_manual_test

# Prune older snapshots, keeping 10 most recent
sigmaos-snapshot clean --keep 10
```

---

## 6. System Diagnostics & Info (`sigmaos-doctor`, `sigmaos-info`)

```bash
# Run the 54-point comprehensive system health checker
sigmaos-doctor

# Display ASCII banner and system metrics
sigmaos-info

# Machine-readable JSON output for scripting or desktop bar integration
sigmaos-info --json
```

---

## Direct Invocation via `run.sh`

All core utilities can also be triggered directly from the repository root:

```bash
./run.sh --pkgmgr search <query>
./run.sh --network status
./run.sh --audio volume +5%
./run.sh --bluetooth scan
./run.sh --snapshot list
./run.sh --theme list
./run.sh --wallpaper <path>
./run.sh --update
./run.sh --doctor
./run.sh --info
```

## See Also
- [Sovereign Desktop Dotfiles](Sovereign-Desktop-Dotfiles)
- [Post-Installation Setup](Post-Installation-Setup)
- [Arch-Based Live ISO Specification](Arch-Based-Live-ISO-Specification)
