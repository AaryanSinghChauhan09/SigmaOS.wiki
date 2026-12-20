# SigmaOS-linux-aether

**Engine:** `component`  
**Category:** Components  
**Language:** rust

SigmaOS Linux Aether - Native theming engine (omacom/aether parity) (upstream: omacom/aether)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-linux-aether

## API surface

- enum `AetherError`
- struct `Theme`
- struct `ThemeSet`
- fn `add()`
- fn `get()`
- fn `render_hyprland()`
- fn `render_waybar()`
- fn `render_terminal()`
- struct `ThemeTarget`
- fn `under()`
- struct `PlannedWrite`
- fn `plan_apply()`
- fn `apply_theme()`
- struct `Color`
- fn `new()`
- fn `parse()`
- fn `hex()`
- fn `lightness()`
- fn `mix()`
- fn `shade()`
- fn `hex_to_rgb()`
- fn `rgb_to_hex()`
- struct `Palette`
- fn `from_accent()`
