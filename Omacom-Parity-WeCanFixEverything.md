# We Can Fix Everything — Self-Healing Engine (`omacom/wecanfixeverything` Parity)

## 1. Overview
Inspired by Omacom's *"We can fix everything: every missing app, every incompatibility, every paper cut"*, this subsystem provides automated diagnostics and 1-click self-healing repair routines for common desktop papercuts.

## 2. Monitored Checks
1. **Pacman Lock**: Detects and clears stale `/var/lib/pacman/db.lck`.
2. **Local Binary Symlinks**: Ensures `omarchy-shell` and `omarchy` symlinks in `~/.local/bin` exist.
3. **Omarchy Dotfiles**: Validates configuration integrity across `~/.config/{hypr,waybar,wallust,foot,alacritty,kitty,rofi,mako,nvim}`.
4. **Audio Subsystem**: Verifies Pipewire and Wireplumber routing sinks.
5. **Theme Presets**: Confirms 16-color ANSI templates are loaded.

## 3. Usage
```bash
python3 scripts/wecanfixeverything.py       # Diagnose system health
python3 scripts/wecanfixeverything.py --fix # Auto-repair detected issues
omarchy fix                                # CLI shortcut
```
