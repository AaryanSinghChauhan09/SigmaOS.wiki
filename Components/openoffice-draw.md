# SigmaOS-openoffice-draw

**Engine:** `image_graphics`  
**Category:** Graphics  
**Language:** rust

Consolidated into SigmaOS-office (thin scaffold/placeholder; stub removal 2026-12-07).

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-openoffice-draw

## API surface

- struct `State`
- fn `start()`
- fn `stop()`
- struct `Point`
- struct `Bounds`
- fn `area()`
- enum `ShapePrimitive`
- fn `bounds()`
- fn `contains()`
- fn `translate()`
- fn `to_svg()`
- struct `DrawLayer`
- enum `DrawError`
- fn `new()`
- fn `add_shape()`
- fn `remove_shape()`
- fn `hit_test()`
