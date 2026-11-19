# Sovereign Desktop Dotfiles

> [!NOTE]
> This page documents the SigmaOS dotfile deployment pipeline — how to get the full Wayland desktop running on a fresh Arch Linux install.

## Overview

SigmaOS ships a fully-configured Hyprland + Waybar + Wallust desktop profile under `config/omarchy/`.  
The deployment tool `scripts/setup_desktop_dotfiles.sh` is **idempotent** — safe to run multiple times.

```
SigmaOS repo
└── config/omarchy/
    ├── hyprland/           → ~/.config/hypr/
    ├── waybar/             → ~/.config/waybar/
    ├── wallust/            → ~/.config/wallust/
    ├── terminals/          → ~/.config/{foot,alacritty,kitty}/
    ├── nvim/               → ~/.config/nvim/
    ├── fish/               → ~/.config/fish/
    ├── mako/, dunst/       → ~/.config/{mako,dunst}/
    ├── rofi/               → ~/.config/rofi/
    ├── wlogout/            → ~/.config/wlogout/
    └── shell.json, theme.conf, keybindings.conf
```

## Deploy Dotfiles

```bash
# Dry-run (safe, default) — preview what would be deployed
./run.sh --dotfiles --dry-run

# Actually deploy to ~/.config
./run.sh --dotfiles

# Force overwrite existing configs
./run.sh --dotfiles --force
```

Or invoke directly:

```bash
bash scripts/setup_desktop_dotfiles.sh [--dry-run] [--force]
```

## Update Everything (packages + dotfiles + theme)

```bash
./run.sh --update
# or
sigmaos-update
sigmaos-update --dotfiles-only
sigmaos-update --packages-only
sigmaos-update --theme-only
```

## Desktop Session Entry

After dotfiles are deployed, add a Wayland session entry:

```bash
# Already handled by the live ISO installer; for manual installs:
sudo cp iso/archiso/airootfs/usr/share/wayland-sessions/sigmaos-hyprland.desktop \
     /usr/share/wayland-sessions/
```

Then log out and select **SigmaOS Hyprland** in your display manager.

## Key Bindings (Hyprland)

| Shortcut | Action |
|----------|--------|
| `Super + Enter` | Open foot terminal |
| `Super + Space` | Rofi application launcher |
| `Super + Q` | Kill focused window |
| `Super + F` | Toggle fullscreen |
| `Super + H/L/K/J` | Move focus (vim directions) |
| `Super + 1-9` | Switch workspace |
| `Super + Shift + 1-9` | Move window to workspace |
| `Super + B` | Firefox browser |
| `Super + E` | File manager (Thunar) |
| `Super + L` | Lock screen (hyprlock) |
| `Super + Shift + L` | Logout menu (wlogout) |
| `Super + Shift + U` | Run `sigmaos-update` in terminal |
| `Super + T` | List available themes |
| `Print` | Screenshot (full output) |
| `Shift + Print` | Screenshot (region select) |

## Waybar Modules

| Module | Description |
|--------|-------------|
| `custom/launcher` | ⚡ Rofi app launcher |
| `hyprland/workspaces` | Workspace switcher (1-5) |
| `custom/sigma-theme` | 🎨 Active Wallust theme name |
| `clock` | Day, date, time |
| `cpu` | CPU usage % |
| `memory` | RAM used/total |
| `temperature` | CPU temperature |
| `disk` | Root disk usage |
| `network` | WiFi/ethernet status |
| `pulseaudio` | Volume (click → pavucontrol) |
| `battery` | Battery % + charging state |
| `custom/update` | 🔄 Trigger `sigmaos-update` |
| `custom/power` | ⏻ Wlogout session menu |

## Doctor Health Check

```bash
./run.sh --doctor
# or
sigmaos-doctor
```

The doctor checks for `setup_desktop_dotfiles.sh`, `launch_desktop_persona.sh`, `sigmaos-update`, and verifies `~/.config/sigmaos/` is deployed.

## See Also

- [Launch Desktop Persona](Launch-Desktop-Persona)
- [Arch-Based Live ISO Specification](Arch-Based-Live-ISO-Specification)
- [Defensive Installer and Storage Safety](Defensive-Installer-and-Storage-Safety)
