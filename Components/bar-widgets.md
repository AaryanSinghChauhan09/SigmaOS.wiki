# SigmaOS-bar-widgets

**Engine:** `plugin_registry`  
**Category:** Utilities  
**Language:** rust

A Rust model for organizing status-bar widgets. It provides BarWidget values with position, visibility, enabled state, interaction metadata, and string configuration, plus a BarWidgetsManager for registration, filtering, moving, ordering, and removal.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-bar-widgets

## API surface

- struct `Keybind`
- struct `DesktopConfig`
- struct `Component`
- enum `DesktopError`
- fn `bind()`
- fn `exec_once()`
- fn `general()`
- fn `keybind()`
- fn `monitor()`
- fn `new()`
- fn `render()`
