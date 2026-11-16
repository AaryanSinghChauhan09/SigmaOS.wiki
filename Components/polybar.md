# SigmaOS-polybar

**Engine:** `panel`  
**Category:** Desktop/UI  
**Language:** c

Polybar component for SigmaOS inspired by Arch Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-polybar

## API surface

- struct `Tool`
- struct `Component`
- struct `PolybarModule`
- struct `Polybar`
- struct `PolybarManager`
- enum `ToolError`
- enum `BarPosition`
- enum `PolybarModuleKind`
- enum `ModuleState`
- fn `add_bar()`
- fn `add_module()`
- fn `bars_on_position()`
- fn `enabled_modules()`
- fn `get_bar()`
- fn `get_bar_mut()`
- fn `list_bars()`
- fn `modules_at()`
- fn `name()`
- fn `new()`
- fn `remove_bar()`
- fn `remove_module()`
- fn `run()`
- fn `toggle_visibility()`
- fn `total_modules()`
