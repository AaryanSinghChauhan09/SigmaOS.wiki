# SigmaOS-plymouth-themes

**Engine:** `boot_theme`  
**Category:** Boot  
**Language:** rust

Scaffold stub Consolidated into SigmaOS-theme-manager (stub removal 2026-12-08).

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-plymouth-themes

## API surface

- enum `ThemeError`
- struct `PlymouthThemeFile`
- fn `parse_file()`
- fn `parse_str()`
- struct `ThemeEntry`
- fn `scan_dir()`
- fn `default_theme()`
- enum `AssetError`
- struct `AssetRegistry`
- fn `new()`
- fn `register()`
- fn `resolve()`
- fn `len()`
- fn `is_empty()`
- struct `Component`
- fn `name()`
- struct `PlymouthTheme`
- enum `PlymouthAnimation`
- fn `set_background()`
- fn `set_progress_colors()`
- fn `set_font()`
- fn `set_animation()`
- fn `set_logo()`
- fn `to_script()`
- struct `PlymouthThemeRegistry`
- fn `activate()`
- fn `active()`
- fn `list()`
- fn `with_defaults()`
