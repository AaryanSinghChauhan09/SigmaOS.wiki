# Omarchy Desktop Parity Guide

SigmaOS achieves complete parity with Omarchy Linux aesthetic styling, Wayland compositor workflow, dynamic color harmony, and terminal experience.

## Subsystems

1. **Hyprland Compositor:**
   - Window tiling rules, active border gradients, blur shaders, and workspace dispatchers located at `config/omarchy/hyprland/hyprland.conf`.
   - Hypridle listener daemon with DPMS power saving and screen blanking at `config/omarchy/hyprland/hypridle.conf`.
   - Hyprlock secure session locker with avatar, blur, and pam integration at `config/omarchy/hyprland/hyprlock.conf`.

2. **Waybar Status Bar:**
   - Floating glassmorphic top status bar with Wallust CSS variable imports at `config/omarchy/waybar/config.jsonc` and `style.css`.
   - Modules: Workspaces, Window title, CPU, Memory, Disk, Temperature, Pulseaudio volume, Network, Clock, and Power.

3. **Wallust Dynamic Color Harmonizer:**
   - 16-color ANSI dynamic palette extraction and theme preset engine at `config/omarchy/wallust/wallust.toml`.
   - Presets: Catppuccin Mocha, Tokyo Night, Nordic Frost, Gruvbox Dark, Cyber Slate.
   - Live theme orchestrator: `config/omarchy/scripts/apply_theme.py`.

4. **Terminal Suite & Modern Editor:**
   - Foot (`config/omarchy/foot/foot.ini`), Alacritty (`config/omarchy/alacritty/alacritty.toml`), and Kitty (`config/omarchy/kitty/kitty.conf`).
   - Starship prompt (`config/omarchy/starship/starship.toml`).
   - Neovim configuration (`config/omarchy/nvim/init.lua`) with LSP, diagnostic keybinds, and clipboard bridges.

5. **Application Launcher & Notifications:**
   - Rofi application launcher and window switcher theme at `config/omarchy/rofi/sigmaos.rasi`.
   - Mako notification daemon at `config/omarchy/mako/config` and Dunst fallback at `config/omarchy/dunst/dunstrc`.
   - Wlogout power menu at `config/omarchy/wlogout/layout` and `style.css`.

6. **Deployment & Orchestration CLI:**
   - `scripts/setup_omarchy_dotfiles.sh`: Automated deployment of all Omarchy dotfiles into `~/.config/`.
   - `omarchy-shell` (`~/.local/bin/omarchy-shell`): Real CLI tool managing themes, keybindings, and service reloads.
