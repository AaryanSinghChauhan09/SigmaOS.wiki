# SigmaOS vs Arch Linux & Omarchy — Feature Matrix

> Status legend: ✅ Done · 🔧 In Progress · 📋 Planned · ❌ Not applicable

## Core OS Foundation

| Feature | Arch Linux | Omarchy | **SigmaOS** |
|---------|-----------|---------|------------|
| Base distribution | Arch | Arch | **Arch** |
| Package manager | pacman | pacman | **pacman** |
| Rolling release | ✅ | ✅ | ✅ |
| Live installable ISO | ✅ | ✅ | 🔧 (profile done, build via Docker) |
| AUR support | ✅ | ✅ | ✅ |
| Minimal base install | ✅ | ❌ | ✅ (`--minimal` flag) |

## Desktop & Wayland Session

| Feature | Arch Linux | Omarchy | **SigmaOS** |
|---------|-----------|---------|------------|
| Window manager | Any | Hyprland | **Hyprland** |
| Display protocol | Any | Wayland | **Wayland** |
| Desktop shell / status bar | Any | Quickshell / Waybar | **Quickshell QML & Waybar (`sigmaos-quickshell`)** |
| Dynamic wallpaper theming | Manual | Wallust | **Wallust** |
| Application launcher | Any | Rofi / Quickshell | **Rofi & Quickshell** |
| Notifications | Any | Dunst / Quickshell | **Dunst, Mako & Quickshell** |
| Screen lock | Any | hyprlock | **hyprlock** |
| Session logout | Any | wlogout | **wlogout** |
| Clipboard manager | Any | cliphist | **cliphist** |

## AI & Agentic Architecture (Omarchy 4+ Parity)

| Feature | Arch Linux | Omarchy 4+ | **SigmaOS** |
|---------|-----------|------------|------------|
| Universal Agent Switcher | ❌ | ✅ | **✅ (`sigmaos-agent`)** |
| Supported coding agents | Manual | 10 agents | **10 agents (claude, codex, opencode, agy, copilot, etc.)** |
| Top-bar AI limit panel | ❌ | ✅ | **✅ (`sigmaos-agent-usage`)** |
| Crash-to-agent diagnostics | ❌ | ✅ | **✅ (`sigmaos-crash-diagnostics`)** |
| Local LLM GPU inference | Manual | ✅ | **✅ (`sigmaos-local-ai` - Ollama/LM Studio)** |

## Keyboard-First Navigation

| Feature | Arch Linux | Omarchy | **SigmaOS** |
|---------|-----------|---------|------------|
| Vim-style focus H/L/K/J | Manual | ✅ | ✅ |
| Workspace switching 1-9 | Manual | ✅ | ✅ |
| Move window to workspace | Manual | ✅ | ✅ |
| Scratchpad workspace | Manual | ✅ | ✅ |
| Window resize keybinds | Manual | ✅ | ✅ (Ctrl+HJKL) |
| Touchpad 3-finger swipe | Manual | ✅ | ✅ |
| Media key support | Manual | ✅ | ✅ |
| Brightness control | Manual | ✅ | ✅ |
| Screenshot (region/window/output) | Manual | ✅ | ✅ |

## System Update & Maintenance

| Feature | Arch Linux | Omarchy | **SigmaOS** |
|---------|-----------|---------|------------|
| Package update command | `pacman -Syu` | `omarchy-update` | **`sigmaos-update`** |
| Dotfile re-deployment | Manual | Auto | **`--dotfiles-only`** |
| Theme re-application | Manual | Auto | **`--theme-only`** |
| Dry-run preview | ❌ | ❌ | ✅ (`--dry-run`) |
| Btrfs snapshot hooks | Manual | ✅ (snapper) | **✅ (`sigmaos-snapshot` pre/post hooks)** |
| Subvolume rollback tool | Manual | Manual | **✅ (`sigmaos-snapshot rollback`)** |
| Health diagnostics (54-point) | ❌ | ❌ | **✅ (`sigmaos-doctor`)** |
| Audio management CLI | Manual | ❌ | **✅ (`sigmaos-audio`)** |
| Bluetooth management CLI | Manual | ❌ | **✅ (`sigmaos-bluetooth`)** |
| Sovereign desktop tooling checks | ❌ | ❌ | ✅ |

## Installer & Safety

| Feature | Arch Linux | Omarchy | **SigmaOS** |
|---------|-----------|---------|------------|
| Interactive installer | `archinstall` | Custom | **`sigmaos-install`** |
| Defensive dry-run default | ❌ | ❌ | ✅ |
| Dual-flag destructive guard | ❌ | ❌ | ✅ (`--destructive --confirm-disk`) |
| Active root drive protection | ❌ | ❌ | ✅ |
| Lock file (no parallel runs) | ❌ | ❌ | ✅ |
| First-boot provisioning TUI | Manual | ✅ | ✅ (`sigmaos-provision-owner`) |
| Docker-based ISO build | ❌ | ❌ | ✅ (`--docker` mode) |

## Theming & Customisation

| Feature | Arch Linux | Omarchy | **SigmaOS** |
|---------|-----------|---------|------------|
| Dynamic colour palette | Manual | Wallust | **Wallust** |
| Available themes | Unlimited | 6+ | **6+ (Catppuccin, Tokyo Night, Nord, Gruvbox, Cyber, Zenith)** |
| GTK3 theme | Manual | ✅ | ✅ |
| Icon theme | Manual | ✅ | ✅ |
| Terminal colour sync | Manual | Wallust | **Wallust** |
| Waybar theme module | ❌ | ❌ | ✅ (`custom/sigma-theme`) |

## Terminal & Shell

| Feature | Arch Linux | Omarchy | **SigmaOS** |
|---------|-----------|---------|------------|
| Default terminal | Any | foot/kitty | **foot** |
| Configured terminals | 1 | 2 | **3 (foot, alacritty, kitty)** |
| Default shell | bash | fish | **fish** |
| Prompt | PS1 | Starship | **Starship** |

## Component Ecosystem (SigmaOS unique — 22 pure Rust crates)

| Crate | Purpose |
|-------|---------|
| SigmaOS-domain-blocker | DNS-level ad/tracker blocking |
| SigmaOS-fish | Fish shell enhancements |
| SigmaOS-packages-kit | Meta-package installer toolkit |
| SigmaOS-player | Media player integration |
| SigmaOS-renamer-file | Bulk file renaming |
| SigmaOS-apturl | URL-based package install handler |
| SigmaOS-asdcontrol-git | Display/audio stack controller |
| SigmaOS-audio-tuner | PipeWire audio profile manager |
| SigmaOS-automate | Task automation engine |
| SigmaOS-chatroom | Encrypted LAN chat |
| SigmaOS-daemon-apt | Background package sync daemon |
| SigmaOS-desktop-portal | XDG desktop portal backend |
| SigmaOS-dev-tools | Developer toolchain manager |
| SigmaOS-file-writer | Atomic file write utility |
| SigmaOS-folder-color-switcher | Thunar folder icon colorizer |
| SigmaOS-greeter | SDDM/GDM login greeter |
| SigmaOS-office | LibreOffice integration |
| SigmaOS-packages-tools | pacman/AUR helper wrapper |
| SigmaOS-player-library | Media library indexer |
| SigmaOS-theme-desktop-environment | Full DE theme manager |
| SigmaOS-theme-gtk3 | GTK3 theme engine |
| SigmaOS-theme-icon | Icon theme engine |

## Summary Score

| Dimension | Arch Linux | Omarchy | **SigmaOS** |
|-----------|-----------|---------|------------|
| Rolling updates | ✅ | ✅ | ✅ |
| Keyboard-first Wayland | ⚙️ Manual | ✅ | ✅ |
| Out-of-box theming | ❌ | ✅ | ✅ |
| Safety-first installer | ⚙️ | ⚙️ | ✅ |
| System health checker | ❌ | ❌ | ✅ (39-point) |
| Native component ecosystem | ❌ | ❌ | ✅ (22 crates) |
| Dry-run update command | ❌ | ❌ | ✅ |
| Docker ISO build | ❌ | ❌ | ✅ |

> SigmaOS is designed as a **drop-in and exceed** replacement for Omarchy — same Arch + Hyprland + Wayland foundation, but with a safety-first installer, 39-point health checker, a 22-crate component fleet, and native `sigmaos-*` tooling throughout.

## See Also
- [Sovereign Desktop Dotfiles](Sovereign-Desktop-Dotfiles)
- [Launch Desktop Persona](Launch-Desktop-Persona)
- [Arch-Based Live ISO Specification](Arch-Based-Live-ISO-Specification)
- [Defensive Installer and Storage Safety](Defensive-Installer-and-Storage-Safety)
