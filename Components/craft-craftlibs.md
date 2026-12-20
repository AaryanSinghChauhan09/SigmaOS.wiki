# SigmaOS-craft-craftlibs

**Engine:** `creative_suite`  
**Category:** Office  
**Language:** rust

Craft shared media and geometry libraries for SigmaOS — asset library, sRGB/HSL color math, 2D geometry (real implementation, suite constituent of SigmaOS-craft-core)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-craft-craftlibs

## API surface

- enum `AssetKind`
- fn `parse()`
- struct `Asset`
- enum `AssetError`
- struct `AssetLibrary`
- fn `new()`
- fn `register()`
- fn `get()`
- fn `remove()`
- fn `duplicates()`
- fn `by_kind()`
- fn `by_tag()`
- fn `len()`
- fn `is_empty()`
- fn `all()`
- fn `save()`
- fn `load()`
- struct `Point`
- fn `distance_to()`
- fn `transform()`
- struct `Rect`
- fn `right()`
- fn `bottom()`
- fn `contains()`
- fn `intersection_area()`
- fn `union()`
- struct `Transform2`
- fn `translation()`
- fn `scale()`
- fn `rotation()`
- fn `mirror()`
- fn `then()`
- fn `apply()`
- fn `determinant()`
- fn `is_identity()`
- fn `bezier_eval()`
- fn `bezier_length()`
- struct `Color`
- struct `Hsl`
- enum `ColorError`
