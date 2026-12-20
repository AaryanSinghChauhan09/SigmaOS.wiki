# SigmaOS-theme-color

**Engine:** `theme_engine`  
**Category:** Desktop/UI  
**Language:** shell

Palette / accent colour engine

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-theme-color

## API surface

- enum `IconSize`
- fn `pixels()`
- struct `Icon`
- fn `new()`
- fn `add_size()`
- struct `IconTheme`
- fn `add_icon()`
- fn `find_icon()`
- fn `list_icons()`
- struct `Color`
- fn `rgb()`
- fn `to_hex()`
- fn `to_rgba()`
- fn `blend()`
- struct `ColorPalette`
- fn `set_custom()`
- fn `get_custom()`
- enum `ColorError`
- struct `RgbColor`
- fn `parse_hex()`
- fn `to_hex_hash()`
- fn `relative_luminance()`
- fn `contrast_ratio()`
- struct `Palette`
- fn `catppuccin_mocha()`
- fn `mint_emerald()`
- fn `arch_minimal()`
- fn `render_css()`
- fn `render_hyprland()`
- struct `Component`
- fn `name()`
