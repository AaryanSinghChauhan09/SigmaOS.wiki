# Theming & Customization Architecture

SigmaOS delivers a unified, dynamic theming system that synchronizes wallpaper, terminal color palettes, Wayland compositor borders, status bars, and app styling across the entire desktop.

---

## Architecture Overview

```
                      ┌───────────────────────┐
                      │    Wallpaper Image    │
                      └───────────┬───────────┘
                                  │
                                  ▼
                      ┌───────────────────────┐
                      │ Wallust Palette Engine│
                      └───────────┬───────────┘
                                  │
         ┌────────────────────────┼────────────────────────┐
         ▼                        ▼                        ▼
┌──────────────────┐    ┌──────────────────┐    ┌──────────────────┐
│ Terminal Emulators│   │ Hyprland Borders │   │ Quickshell /     │
│ (Foot/Kitty/Ghost)│   │ & Animations     │   │ Waybar Elements  │
└──────────────────┘    └──────────────────┘    └──────────────────┘
```

The system uses [Wallust](https://codeberg.org/explosion-mental/wallust) to generate consistent 16-color palettes from image wallpapers or pre-bundled curated theme palettes.

---

## Built-in Curated Themes

SigmaOS bundles 8 hand-tuned themes out of the box:

| Theme Name | Description | Dominant Palette |
|---|---|---|
| `catppuccin-mocha` | Pastel dark palette with soothing contrast | Mocha lavender / mauve |
| `tokyo-night` | Clean, modern Japanese night skyline | Deep indigo & cyan |
| `gruvbox-dark` | Retro groove warm earth tones | Amber, cream, terracotta |
| `nord` | Arctic, north-bluish clean aesthetic | Polar night, frost blue |
| `everforest` | Calming natural forest green tones | Moss green, warm cream |
| `matte-black` | High-contrast ultra-dark monochrome | Charcoal & absolute black |
| `cyber` | High-voltage cyberpunk neon | Neon magenta & electric blue |
| `zenith` | Signature deep twilight indigo | Indigo, sapphire, ice blue |

### Theme Management CLI (`sigmaos-theme`)

```bash
# List all built-in themes
sigmaos-theme list

# Apply a specific theme
sigmaos-theme catppuccin-mocha
sigmaos-theme tokyo-night
sigmaos-theme everforest
sigmaos-theme matte-black

# Cycle to next / previous theme
sigmaos-theme next
sigmaos-theme prev

# Show current active theme
sigmaos-theme current
```

---

## Community Theme System (`sigmaos-theme-install`)

SigmaOS includes a community theme repository manager to discover, download, preview, and apply palettes from the broader Linux r/unixporn community.

```bash
# List available community themes
sigmaos-theme-install list-community

# Output:
#   decay-green          Decay Green — muted cyberpunk palette
#   dracula              Dracula — classic purple & pink dark theme
#   solarized-dark       Solarized Dark — warm amber/cyan tones
#   ayu-dark             Ayu Dark — vibrant amber on deep blue
#   rose-pine            Rosé Pine — elegant dusty rose tones
#   kanagawa             Kanagawa — Japanese wave inspired
#   oxocarbon            Oxocarbon — IBM's Carbon redesign
#   tokyonight-storm     Tokyo Night Storm — deeper blue variant
#   nightfox             Nightfox — cool cool blue nights
#   catppuccin-latte     Catppuccin Latte — warm light variant

# Install a community theme
sigmaos-theme-install install dracula

# Preview color hex values and 256-color palette
sigmaos-theme-install preview dracula

# Install and apply in one step
sigmaos-theme-install apply rose-pine

# Remove an installed community theme
sigmaos-theme-install remove dracula
```

---

## Dynamic Wallpaper Theming (`sigmaos-wallpaper-set`)

You can set any image as your wallpaper, and SigmaOS will dynamically extract the dominant colors and apply them across your terminal, bar, and Hyprland borders:

```bash
# Set wallpaper and regenerate dynamic colorscheme
sigmaos-wallpaper-set ~/Pictures/wallpapers/cyberpunk.jpg

# Automatically selects available backend: hyprpaper -> swaybg -> feh -> nitrogen
```

---

## Dotfiles Management

All configurations are version-controlled in `~/.config/` and mirrored in `config/omarchy/`:
- `~/.config/hypr/hyprland.conf`: Window manager settings and rules
- `~/.config/quickshell/`: QML status bar and desktop widgets
- `~/.config/foot/foot.ini`: Terminal emulator settings
- `~/.config/wallust/`: Dynamic color templates
- `~/.config/fish/config.fish`: Shell aliases, Wayland environment, and agent hooks
