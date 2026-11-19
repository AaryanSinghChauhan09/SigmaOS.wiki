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
| `sigmaos-info` | Neofetch/fastfetch-style system hardware and environment summary | `--json`, `-h` |
| `sigmaos-doctor` | 51-point system diagnostic health audit suite | `--help`, `-h` |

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

## 4. System Diagnostics & Info (`sigmaos-doctor`, `sigmaos-info`)

```bash
# Run the 51-point comprehensive system health checker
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
