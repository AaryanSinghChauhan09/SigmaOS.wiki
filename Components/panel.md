# SigmaOS-panel

**Engine:** `panel`  
**Category:** Desktop/UI  
**Language:** shell

Taskbar / panel applet host

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-panel

## API surface

- enum `ComponentError`
- enum `ServiceStatus`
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
- enum `PanelItemType`
- struct `PanelItem`
- enum `PanelPosition`
- struct `Panel`
- fn `add_item()`
- fn `visible_count()`
- fn `position()`
- fn `height()`
