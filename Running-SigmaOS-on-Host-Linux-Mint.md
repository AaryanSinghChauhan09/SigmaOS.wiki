# Running SigmaOS on Host Linux Mint (`sigmaos-desktop` & Live Environment)

## Overview
Because the current host operates on **Linux Mint 22 (Cinnamon desktop over X11)**, native bare-metal Wayland/Hyprland sessions cannot displace Cinnamon directly without switching TTYs. To deliver an authentic, runnable experience identical to Arch Linux and Omarchy, SigmaOS provides three turnkey runtimes:

1. **`sigmaos-desktop` (Native GUI Desktop Window)**:
   - Uses GTK 3.0 + WebKit2 hardware-accelerated rendering.
   - Embeds the Omarchy Catppuccin Mocha aesthetic, Waybar status header, application launcher, and terminal simulator.
   - Includes automatic Chrome/Firefox application window fallback.
2. **`sigmaos-interactive` (Interactive Live CLI)**:
   - Grants immediate access to `pacman`, `sigpkg`, `omarchy`, and AUR v5 query bridges.
   - Provides an isolated shell environment mirroring Arch Linux prompt semantics.
3. **`launch_omarchy_nested_session.sh` (Nested Display Server)**:
   - Runs an isolated X11 display session on `:2` using Xephyr.

## Quick Start Commands

```bash
# Launch Graphical Desktop Window directly on active display:
sigmaos-desktop

# Launch Arch & Omarchy Interactive Terminal Shell:
sigmaos-interactive

# Test package queries against Arch Linux AUR:
sigpkg aur hyprland

# Switch dynamic Omarchy themes:
omarchy theme set catppuccin-mocha
```

## Subsystem Architecture Matrix
| Tool | Target Environment | Functionality |
|---|---|---|
| `sigmaos-desktop` | Host Display (`:0`) | Native interactive GUI desktop |
| `omarchy-shell` | CLI / Daemon | Wallust palettes, Hyprland bindings, volume/backlight |
| `sigpkg` | CLI | ALPM pacman wrapper, AUR v5 RPC query, mirror ranking |
| `sigmaos-sandbox` | Bubblewrap | Namespace-isolated root filesystem preview |
