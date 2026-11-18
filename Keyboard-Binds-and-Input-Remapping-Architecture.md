# Keyboard Binds & Input Remapping Subsystem

## Overview
SigmaOS incorporates a keyboard-driven window navigation and shortcut synthesis engine (`arch_omarchy_keyboard_input_v35.rs`). Modeled on Omarchy's ergonomic Hyprland keybind conventions and Arch Linux's `xkbcommon` input mapping, this subsystem maps Super-key modifier layers to window operations, workspaces, and application launchers.

## Default Keybinding Conventions

| Key Shortcut | Action Dispatched | Description |
|---|---|---|
| **`SUPER + Return`** | `exec, kitty` | Opens hardware-accelerated GPU terminal |
| **`SUPER + D`** | `exec, wofi --show drun` | Summons application launcher overlay |
| **`SUPER + Q`** | `killactive,` | Closes currently focused window |
| **`SUPER + F`** | `fullscreen, 0` | Toggles window fullscreen mode |
| **`SUPER + Space`** | `togglefloating,` | Toggles floating window state |
| **`SUPER + [h/j/k/l]`** | `movefocus, [l/d/u/r]` | Vim directional window focus |
| **`SUPER + [1-5]`** | `workspace, [1-5]` | Switches active virtual workspace |
| **`SUPER + SHIFT + [1-5]`** | `movetoworkspace, [1-5]` | Moves focused window to target workspace |

## Verification
- **Unit Testing**: 4 AAA tests passing under Rust 2021.
- **Safety**: Safe code without external C runtime dependencies.
