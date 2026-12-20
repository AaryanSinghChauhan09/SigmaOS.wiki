# SigmaOS-theme-support

**Engine:** `theme_engine`  
**Category:** Desktop/UI  
**Language:** shell

libadwaita/GTK theme bridge

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-theme-support

## API surface

- enum `ColorSchemePreference`
- struct `RgbColor`
- fn `from_hex()`
- fn `to_hex()`
- fn `luminance()`
- fn `is_dark()`
- fn `contrast_ratio()`
- struct `ThemeSupport`
- fn `new()`
- fn `resolve_mode()`
- fn `resolve_mode_static()`
- fn `set_system_dark()`
- fn `set_preference()`
- fn `auto_foreground()`
- fn `check_contrast()`
- fn `meets_aa()`
