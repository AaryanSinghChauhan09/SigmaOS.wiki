# SigmaOS — Omarchy v35: Hyprland 0.45+ Integration

> **Status:** 🔄 Development | **Module:** `src/distro/omarchy_v35_hyprland_v2.rs`  
> **Inspiration:** Omarchy Linux — Hyprland dynamic tiling Wayland compositor

---

## Overview

Omarchy v35 brings Hyprland 0.45+ features to SigmaOS:

- **Multi-finger gestures** (swipe workspaces, pinch zoom)
- **Blur & transparency** (layersurface blur, windowrule blur)
- **Custom GLSL shaders** (screen-space effects, color grading)
- **Grouped window tabs** (Hyprland `group` feature)
- **Dwindle & Master layout improvements**
- **Hyprlock screen locker**
- **Hypridle power management**
- **Hyprpaper wallpaper daemon** (replaces swaybg)
- **Hyprpicker color picker**
- **XWayland bridge v2** (better HiDPI and fractional scaling)

---

## Hyprland Configuration Schema

```ini
# ~/.config/hypr/hyprland.conf (SigmaOS Omarchy v35 defaults)

monitor=,preferred,auto,auto

general {
    gaps_in = 5
    gaps_out = 10
    border_size = 2
    col.active_border = rgba(cba6f7ff) rgba(89b4faff) 45deg
    col.inactive_border = rgba(585b70ff)
    layout = dwindle
}

decoration {
    rounding = 12
    blur {
        enabled = true
        size = 8
        passes = 3
        new_optimizations = true
        xray = false
    }
    drop_shadow = true
    shadow_range = 20
    shadow_color = rgba(1a1a2eee)
    inactive_opacity = 0.92
}

animations {
    enabled = true
    bezier = overshot, 0.05, 0.9, 0.1, 1.05
    animation = windows, 1, 7, overshot, slide
    animation = border, 1, 10, default
    animation = fade, 1, 7, default
    animation = workspaces, 1, 6, overshot, slidevert
}

gestures {
    workspace_swipe = true
    workspace_swipe_fingers = 3
    workspace_swipe_distance = 300
    workspace_swipe_invert = true
    workspace_swipe_min_speed_to_force = 30
    workspace_swipe_cancel_ratio = 0.5
}

group {
    groupbar {
        enabled = true
        font_size = 10
        col.active = rgba(cba6f7ff)
        col.inactive = rgba(585b70ff)
    }
}
```

---

## New Features in v35

### 1. Multi-Finger Gestures
| Gesture | Action |
|---------|--------|
| 3-finger swipe left/right | Switch workspace |
| 3-finger swipe up/down | Toggle overview |
| 4-finger pinch | Zoom active window |
| 4-finger swipe | Move window to adjacent workspace |

### 2. Custom GLSL Shaders
```glsl
// /home/user/.config/hypr/shaders/chromatic.glsl
// Chromatic aberration shader for SigmaOS Omarchy persona

uniform sampler2D tex;
varying vec2 v_texcoord;

void main() {
    vec4 r = texture2D(tex, v_texcoord + vec2(0.002, 0.0));
    vec4 g = texture2D(tex, v_texcoord);
    vec4 b = texture2D(tex, v_texcoord - vec2(0.002, 0.0));
    gl_FragColor = vec4(r.r, g.g, b.b, g.a);
}
```

### 3. Hyprlock Screen Locker
```ini
# ~/.config/hypr/hyprlock.conf
background {
    path = screenshot
    blur_passes = 3
    blur_size = 8
    brightness = 0.6
}

input-field {
    size = 300, 50
    outline_thickness = 3
    rounding = 12
    col.outer = rgba(cba6f7ff)
    placeholder_text = <i>Password...</i>
}
```

### 4. Hypridle Power Management
```ini
# ~/.config/hypr/hypridle.conf
listener {
    timeout = 300
    on-timeout = hyprlock
}
listener {
    timeout = 600
    on-timeout = systemctl suspend
    on-resume = hyprctl dispatch dpms on
}
```

---

## Wallust v2 Theme Engine

Wallust v35 adds:
- **Pywal16 compatibility** (16-color palette)
- **Template-based config generation** for Waybar, Alacritty, Rofi, Hyprland
- **Live palette switching** without logout
- **Material You** color algorithm option

```bash
# Generate palette from wallpaper
wallust run /path/to/wallpaper.jpg

# Apply to all SigmaOS Omarchy apps
wallust apply --template waybar --template alacritty --template hyprland
```

---

## Waybar v35 Widgets

| Widget | Description |
|--------|-------------|
| `custom/sigma-pkg` | Package update count (sigpkg) |
| `custom/omarchyup` | One-click system update |
| `hyprland/workspaces` | Dynamic workspace dots |
| `hyprland/window` | Active window title |
| `custom/wallust` | Live wallpaper picker |
| `custom/gpu-usage` | GPU utilization (AMD/NVIDIA) |
| `temperature` | CPU/GPU thermal status |
| `network` | WiFi/Ethernet with speed |

---

## Implementation Status

| Feature | Status |
|---------|--------|
| Hyprland config generation | ✅ Done (`src/omarchy/`) |
| Wallust integration | ✅ Done (`src/distro/omarchy_dotfiles.rs`) |
| Waybar config | ✅ Done (`src/bar_widgets/`) |
| Multi-finger gestures config | ✅ Done (config templates) |
| GLSL shader support | 🔄 v35 |
| Hyprlock integration | 🔄 v35 |
| Hypridle integration | 🔄 v35 |
| Wallust v2 Material You | 🔄 v35 |
| Grouped window tabs | 🔄 v35 |

---

## See Also

- [Omarchy Linux Persona](Architecture.md#omarchy-linux-persona)
- [Open-Source-OS-Inspirations-Matrix](Open-Source-OS-Inspirations-Matrix.md)
