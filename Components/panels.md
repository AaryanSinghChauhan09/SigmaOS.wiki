# SigmaOS-panels

**Engine:** `panel`  
**Category:** Desktop  
**Language:** rust

Panel layout and position config model.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-panels

## API surface

- enum `DesktopError`
- struct `Keybind`
- struct `DesktopConfig`
- fn `new()`
- fn `general()`
- fn `monitor()`
- fn `bind()`
- fn `keybind()`
- fn `exec_once()`
- fn `render()`
- struct `Component`
- fn `name()`
- enum `PanelError`
- enum `Position`
- fn `parse()`
- struct `Panel`
- fn `modules()`
- fn `module_count()`
- fn `validate()`
- struct `BarConfig`
- fn `load()`
- fn `to_json()`
- fn `panel()`
- fn `default_panel()`
- fn `enabled_panels()`
- fn `default_paths()`
