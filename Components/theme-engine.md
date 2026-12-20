# SigmaOS-theme-engine

**Engine:** `theme_engine`  
**Category:** Desktop/UI  
**Language:** unknown

Theme engine component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-theme-engine

## API surface

- enum `GtkError`
- fn `parse_hex()`
- fn `extract_define_colors()`
- fn `read_index_theme()`
- fn `load_palette()`
- fn `luminance()`
- fn `contrast()`
- struct `IconTheme`
- fn `new()`
- fn `add_icon()`
- fn `lookup_local()`
- fn `icon_count()`
- fn `scan()`
- enum `IconSize`
- struct `IconThemeRegistry`
- fn `register()`
- fn `lookup()`
- fn `generate_tonal_scale()`
- fn `contrast_ratio()`
- fn `meets_wcag_aa()`
- fn `dark_palette_from_accent()`
- struct `CssVariableMap`
- fn `set()`
- fn `get()`
- fn `len()`
- fn `is_empty()`
- fn `to_css_block()`
- fn `palette_to_css()`
- enum `ColorSchemePreference`
- enum `ThemeError`
- struct `Color`
- fn `blend()`
- struct `ThemeToken`
- struct `ColorPalette`
- struct `ThemeRenderer`
- fn `render_css()`
- struct `ThemeEngine`
- fn `load_theme()`
- fn `from_hex()`
- fn `is_light()`
