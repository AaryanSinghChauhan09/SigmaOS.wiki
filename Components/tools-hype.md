# SigmaOS-tools-hype

**Engine:** `component`  
**Category:** Components  
**Language:** rust

SigmaOS Tools hype - Markdown presentation engine (omacom/hype parity) (upstream: omacom/hype)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-tools-hype

## API surface

- enum `HypeError`
- struct `RenderOpts`
- fn `render_slide()`
- enum `Inline`
- enum `Block`
- fn `parse_inline()`
- fn `parse_markdown()`
- struct `Deck`
- fn `parse()`
- fn `load()`
- fn `current_slide()`
- fn `len()`
- fn `is_empty()`
- fn `next_slide()`
- fn `prev()`
- fn `goto()`
- fn `progress()`
- fn `titles()`
- enum `SlideKind`
- struct `Slide`
- fn `title()`
- fn `text()`
