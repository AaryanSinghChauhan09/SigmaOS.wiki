# Hyprland Sovereign Desktop Environment

> [!NOTE]
> SigmaOS features a keyboard-driven, dynamically tiled Wayland desktop environment powered by the **Hyprland** compositor, **Waybar**, and **Wallust** wallpaper-derived dynamic theming.

---

## 1. Ergonomic Keybindings & Cheatsheet

Press **`SUPER + /`** or run `sigmaos-keybinds` anytime to open a searchable shortcuts menu:

| Keybinding | Action |
|---|---|
| `SUPER + Enter` | Terminal (`foot` GPU-accelerated) |
| `SUPER + Shift + Enter` | Secondary terminal (`alacritty`) |
| `SUPER + Space` | Application Launcher (`rofi -show drun`) |
| `SUPER + Q` | Close active window |
| `SUPER + F` | Fullscreen toggle |
| `SUPER + H / J / K / L` | Move window focus Left / Down / Up / Right (Vim keys) |
| `SUPER + Shift + HJKL` | Move active window position |
| `SUPER + Ctrl + HJKL` | Resize active window |
| `SUPER + 1..10` | Switch to Workspace 1 through 10 |
| `SUPER + Shift + 1..10` | Send window to Workspace 1 through 10 |
| `SUPER + S` | Toggle Scratchpad / Magic Workspace |
| `SUPER + Shift + S` | Move window into Scratchpad |
| `SUPER + B` | Web browser (`firefox`) |
| `SUPER + E` | File manager (`thunar`) |
| `SUPER + L` | Screen lock (`hyprlock`) |
| `SUPER + Shift + L` | Power & session logout menu (`wlogout`) |
| `SUPER + Shift + U` | System package & dotfile update (`sigmaos-update`) |
| `SUPER + T` | Cycle active Wallust color themes |
| `SUPER + D` | Multi-monitor & display configuration (`sigmaos-display`) |
| `SUPER + K` or `/` | Interactive keybinding cheatsheet |
| `SUPER + A` | Coding Agent Switcher & Launcher (`sigmaos-agent`) |
| `SUPER + Shift + R` | Screen recording toggle with audio capture |
| `Print` | Capture full screen screenshot |
| `Shift + Print` | Capture selected screen region |

---

## 2. Multi-Monitor & HiDPI Fractional Scaling (`sigmaos-display`)

SigmaOS provides a dedicated shell utility to inspect displays and configure fractional scaling:

```bash
# List all active monitor outputs, resolutions, and refresh rates
sigmaos-display list

# Apply 1.25x or 1.5x fractional HiDPI scaling
sigmaos-display scale eDP-1 1.25

# Switch resolution and refresh rate
sigmaos-display mode DP-1 2560x1440@144

# Persist monitor overrides in ~/.config/hypr/monitors.conf
sigmaos-display reload
```

---

## 3. Dynamic Theming & Wallpaper Integration

- Built-in palettes: `catppuccin-mocha`, `tokyo-night`, `gruvbox-dark`, `nord`, `everforest`, `matte-black`, `cyber`, `zenith`.
- Run `sigmaos-theme next` or `SUPER + T` to hot-reload Waybar and Hyprland border colors instantaneously.
- Set wallpapers via `sigmaos-wallpaper-set <path-or-url>` to generate synchronized 16-color schemes across terminal emulators and status panels.

---

## 4. Touchpad Gestures & Smooth Animations

- **3-Finger Swipe**: Swipe left or right on precision touchpads to glide between workspaces.
- **Window Swallowing**: Automatically swallows terminal windows when launching graphical GUI applications.
- **Smooth Bezier Curves**: Overshot spring animations configured for snappy, high-framerate transitions.

## See Also
- [System CLI Tooling](System-CLI-Tooling)
- [Sovereign Desktop Dotfiles](Sovereign-Desktop-Dotfiles)
- [Arch-Based Live ISO Specification](Arch-Based-Live-ISO-Specification)
