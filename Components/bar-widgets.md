# SigmaOS-bar-widgets

**Engine:** `plugin_registry`  
**Category:** Utilities  
**Language:** rust

A Rust model for organizing status-bar widgets. It provides BarWidget values with position, visibility, enabled state, interaction metadata, and string configuration, plus a BarWidgetsManager for registration, filtering, moving, ordering, and removal.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-bar-widgets

## API surface

- enum `WidgetError`
- enum `Category`
- struct `WidgetSpec`
- fn `builtin_widgets()`
- struct `WidgetRegistry`
- fn `new()`
- fn `load()`
- fn `save()`
- fn `register()`
- fn `remove()`
- fn `get()`
- fn `all()`
- fn `in_category()`
- fn `unknown_config_keys()`
- fn `default_paths()`
- enum `DesktopError`
- struct `Keybind`
- struct `DesktopConfig`
- fn `general()`
- fn `monitor()`
- fn `bind()`
- fn `keybind()`
- fn `exec_once()`
- fn `render()`
- struct `Component`
