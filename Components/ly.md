# SigmaOS-ly

**Engine:** `terminal_emulator`  
**Category:** Terminal  
**Language:** rust

Ly TTY display-manager config (ly.cfg) parser.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-ly

## API surface

- enum `LyError`
- struct `LyConfig`
- fn `parse()`
- fn `validate()`
- fn `get()`
- fn `iter()`
- fn `len()`
- fn `is_empty()`
- fn `render()`
- fn `load()`
- enum `DesktopError`
- struct `Keybind`
- struct `DesktopConfig`
- fn `new()`
- fn `general()`
- fn `monitor()`
- fn `bind()`
- fn `keybind()`
- fn `exec_once()`
- struct `Component`
