# SigmaOS-cairo-dock

**Engine:** `system_library`  
**Category:** System Libraries  
**Language:** rust

Cairo-dock panel applet: position and config model.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-cairo-dock

## API surface

- enum `DockError`
- enum `Position`
- fn `parse()`
- struct `DockConfig`
- fn `load()`
- fn `to_json()`
- fn `pin()`
- fn `unpin()`
- fn `reorder()`
- fn `resolve_launcher()`
- fn `default_paths()`
- fn `launcher_dirs()`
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
