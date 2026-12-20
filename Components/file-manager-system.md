# SigmaOS-file-manager-system

**Engine:** `file_manager`  
**Category:** Utilities  
**Language:** shell

File manager (nemo-style, tabs, extensions)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-file-manager-system

## API surface

- enum `ComponentError`
- struct `Service`
- fn `new()`
- fn `start()`
- fn `stop()`
- fn `is_running()`
- struct `Color`
- fn `rgb()`
- fn `to_hex()`
- struct `ColorPalette`
- struct `Theme`
- fn `set_palette()`
- fn `set_property()`
- fn `get_property()`
- struct `ThemeManager`
- fn `add_theme()`
- fn `set_current_theme()`
- fn `get_current_theme()`
- fn `current_theme_name()`
- fn `themes()`
- fn `theme_count()`
- fn `save_to()`
- fn `load_from()`
- struct `Rect`
- fn `contains()`
- enum `WindowState`
- enum `WindowType`
- struct `Window`
- fn `set_state()`
- fn `focus()`
- fn `unfocus()`
- struct `WindowManager`
- fn `create_window()`
- fn `focus_window()`
- fn `get_window()`
- fn `close_window()`
- fn `windows()`
- fn `focused_window()`
- fn `window_count()`
- struct `FileMetadata`
