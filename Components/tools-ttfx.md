# SigmaOS-tools-ttfx

**Engine:** `component`  
**Category:** Components  
**Language:** rust

SigmaOS Tools ttfx - Terminal text animation effects (omacom/ttfx parity) (upstream: omacom/ttfx)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-tools-ttfx

## API surface

- enum `TtfxError`
- fn `all_effects()`
- fn `find_effect()`
- trait `Effect`
- struct `FnEffect`
- fn `new()`
- struct `Typewriter`
- struct `FadeIn`
- struct `MatrixRain`
- struct `Beams`
- struct `BinaryPath`
- struct `Snow`
- fn `builtin_effects()`
- struct `Args`
- fn `parse_args()`
- fn `render_all()`
- fn `list_effects()`
- fn `run()`
- struct `TermSize`
- struct `Frame`
- fn `blank()`
- fn `set()`
- fn `get()`
- fn `is_blank()`
