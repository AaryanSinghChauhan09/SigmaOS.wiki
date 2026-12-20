# SigmaOS-hyprland-config

**Engine:** `config`  
**Category:** Desktop Environment  
**Language:** shell

Hyprland Wayland compositor configuration for Omarchy persona with keybindings, window rules, and theme integration

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-hyprland-config

## API surface

- struct `State`
- fn `start()`
- fn `stop()`
- enum `WindowType`
- enum `WindowState`
- struct `Window`
- fn `new()`
- fn `set_state()`
- fn `set_workspace()`
- fn `set_focused()`
- fn `is_window_focused()`
- struct `Keybinding`
- fn `enable()`
- fn `disable()`
- fn `is_enabled()`
- struct `Workspace`
- fn `set_active()`
- fn `is_workspace_active()`
- struct `SigmaWalker`
- fn `is_running()`
- fn `add_window()`
- fn `remove_window()`
- fn `get_window()`
- fn `list_windows()`
- fn `list_windows_by_workspace()`
- fn `focus_window()`
- fn `set_window_state()`
- fn `move_window_to_workspace()`
- fn `add_keybinding()`
- fn `remove_keybinding()`
- fn `get_keybinding()`
- fn `list_keybindings()`
- fn `list_enabled_keybindings()`
- fn `add_workspace()`
- fn `remove_workspace()`
- fn `get_workspace()`
- fn `list_workspaces()`
- fn `switch_workspace()`
- fn `get_active_workspace()`
- fn `window_count()`
