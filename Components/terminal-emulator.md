# SigmaOS-terminal-emulator

**Engine:** `shell`  
**Category:** Shell  
**Language:** rust

VT/ANSI terminal parser, cell grid model, and terminal emulator engine

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-terminal-emulator

## API surface

- enum `TermError`
- struct `Rgb`
- struct `Attrs`
- struct `Cell`
- struct `Grid`
- fn `new()`
- fn `get()`
- fn `set()`
- fn `erase_row()`
- fn `scroll_up()`
- struct `Cursor`
- enum `TermAction`
- struct `EscapeParser`
- fn `feed()`
- struct `Terminal`
- fn `write()`
