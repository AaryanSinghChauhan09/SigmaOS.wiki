# SigmaOS-mint-drawing

**Engine:** `drawing`  
**Category:** Utilities  
**Language:** c

Drawing document model — layered pressure strokes, annotations, undo

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-mint-drawing

## API surface

- struct `Point`
- enum `StrokeKind`
- fn `parse()`
- struct `Stroke`
- fn `bounds()`
- fn `length()`
- enum `Annotation`
- struct `Layer`
- struct `Page`
- fn `new()`
- fn `visible_strokes()`
- struct `Document`
- fn `checkpoint()`
- fn `undo()`
- fn `redo()`
- fn `add_stroke()`
- fn `erase_rect()`
- fn `stroke_count()`
- fn `parse_stroke_line()`
- fn `stroke_to_line()`
- fn `find_backend()`
- fn `run_backend()`
