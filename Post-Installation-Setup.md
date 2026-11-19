# Post-Installation Setup

> [!IMPORTANT]
> Run this after `sigmaos-install` completes and you have rebooted into your new system.

## Quick Start

```bash
# 1. Clone the repo (or it's already at /usr/share/sigmaos on the live ISO)
git clone https://github.com/AaryanSinghChauhan09/SigmaOS.git ~/SigmaOS
cd ~/SigmaOS

# 2. Run the full post-install setup (dry-run first)
sudo bash post-install/all.sh --dry-run

# 3. Apply for real
sudo bash post-install/all.sh

# 4. Reboot
sudo reboot
```

## What `post-install/all.sh` Does

| Step | Action |
|------|--------|
| 1 | Enable systemd services: NetworkManager, bluetooth, pipewire, SDDM |
| 2 | Install & enable SigmaOS systemd units (provision-owner, update timer) |
| 3 | Set Fish as default shell for the target user |
| 4 | Deploy sovereign desktop dotfiles (`~/.config/hypr`, `~/.config/waybar`, etc.) |
| 5 | Install Wayland session `.desktop` entry for SDDM/GDM |
| 6 | Install pacman post-upgrade hook (auto re-sync dotfiles on hyprland/waybar upgrades) |

## Systemd Units

### `sigmaos-provision-owner.service`
- Runs **once** on first boot (guarded by `ConditionPathExists=!/var/lib/sigmaos/provisioned`)
- Sets keyboard layout, creates user, sets hostname, sets timezone
- Marks completion with `/var/lib/sigmaos/provisioned`

### `sigmaos-update.timer` + `sigmaos-update.service`
- Runs `sigmaos-update` **weekly** (packages + dotfiles + theme)
- `Nice=19` + `IOSchedulingClass=idle` — runs transparently in background
- Enable manually: `systemctl enable --now sigmaos-update.timer`

## Wayland Session

After post-install, the **SigmaOS Hyprland** session appears in SDDM/GDM:

```
Name=SigmaOS Hyprland
Exec=Hyprland
```

Select it at the login screen and log in. The Fish shell will greet you with:
```
⚡ SigmaOS Sovereign Desktop — type 'doctor' to check system health
```

## pacman Hook

`/etc/pacman.d/hooks/sigmaos-post-upgrade.hook` automatically re-runs dotfile deployment when `hyprland`, `waybar`, `wallust`, or `fish` are upgraded via pacman.

## Verify Health

```bash
sigmaos-doctor     # 46-point health check (38 pass, 0 fail expected)
sigmaos-info       # System info display (kernel, CPU, theme, etc.)
sigmaos-update --dry-run  # Preview what update would do
```

## See Also
- [Sovereign Desktop Dotfiles](Sovereign-Desktop-Dotfiles)
- [Defensive Installer and Storage Safety](Defensive-Installer-and-Storage-Safety)
- [Arch-Based Live ISO Specification](Arch-Based-Live-ISO-Specification)
