# SigmaOS-window-manager

**Engine:** `window_manager`  
**Category:** Desktop/UI  
**Language:** rust

Tiling and stacking window manager for SigmaOS managing workspaces, focus, layouts, and keybindings

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-window-manager

## API surface

- enum `ComponentError`
- enum `ServiceStatus`
- struct `Service`
- fn `new()`
- fn `start()`
- fn `stop()`
- fn `is_running()`
- fn `config()`
- enum `WindowLayout`
- struct `Window`
- struct `Workspace`
- fn `add_window()`
- fn `remove_window()`
- fn `window_count()`
- fn `windows()`
- fn `set_layout()`
- struct `WindowManager`
- fn `add_workspace()`
- fn `remove_workspace()`
- fn `workspace_count()`
- fn `workspaces()`
- fn `active_workspace()`
- fn `active_id()`
- fn `switch_to()`
- fn `workspace_mut()`
- trait `Component`
- struct `WindowManagerComponent`
- struct `Config`
- fn `validate()`
- fn `from_file()`
- fn `to_file()`
