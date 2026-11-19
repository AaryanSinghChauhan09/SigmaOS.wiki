# Launch Desktop Persona

> [!NOTE]
> `scripts/launch_desktop_persona.sh` is the native SigmaOS sovereign desktop launcher. It replaces the legacy `launch_omarchy_persona.sh` (which is now a compatibility wrapper).

## Usage

```bash
# Via run.sh
./run.sh --desktop

# Via bin entry point
sigmaos-desktop [subcommand]

# Directly
bash scripts/launch_desktop_persona.sh [subcommand]
```

## Subcommands

| Subcommand | Description |
|------------|-------------|
| *(none)* | Start the full Hyprland Wayland session |
| `doctor` | Run the 39-point system health checker |
| `theme [name]` | Apply a Wallust theme; `theme list` to show options |
| `gui` | Launch the GTK3+WebKit2 graphical desktop preview |
| `native` | Launch the pure GTK3 native desktop app |
| `settings` | Open SigmaOS settings panel |
| `dotfiles` | Deploy sovereign desktop dotfiles |
| `help` | Show all subcommands |

## Examples

```bash
# Apply Tokyo Night theme
sigmaos-desktop theme "tokyo-night"

# List available themes
sigmaos-desktop theme list

# Run health diagnostics
sigmaos-desktop doctor

# Deploy dotfiles
sigmaos-desktop dotfiles

# Launch GTK3 GUI preview
sigmaos-desktop gui
```

## Compatibility

The legacy `launch_omarchy_persona.sh` now delegates to `launch_desktop_persona.sh`:

```bash
# This still works (for backward compatibility):
bash scripts/launch_omarchy_persona.sh theme tokyo-night
```

## Architecture

```
run.sh --desktop
  └── bin/sigmaos-desktop
        └── scripts/launch_desktop_persona.sh
              ├── doctor  → bin/sigmaos-doctor
              ├── theme   → bin/sigmaos-theme-bg-switcher
              ├── gui     → bin/sigmaos-gui
              ├── native  → bin/sigmaos-native
              └── dotfiles → scripts/setup_desktop_dotfiles.sh
```

## See Also

- [Sovereign Desktop Dotfiles](Sovereign-Desktop-Dotfiles)
- [Component Fleet Implementation Status](Component-Fleet-Implementation-Status)
