# SigmaOS-viewer

**Engine:** `media_player`  
**Category:** Creative  
**Language:** unknown

Viewer component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-viewer

## API surface

- enum `ImageFormat`
- fn `name()`
- fn `mime()`
- fn `sniff()`
- fn `from_ext()`
- struct `ImageInfo`
- fn `megapixels()`
- fn `aspect()`
- fn `is_landscape()`
- fn `is_portrait()`
- fn `human_size()`
- fn `human_bytes()`
- enum `SortOrder`
- enum `ViewError`
- trait `ImageFs`
- struct `HostFs`
- struct `MemFs`
- fn `parse_dimensions()`
- struct `ImageViewer`
- struct `Annotation`
- fn `new()`
- fn `load_dir()`
- fn `inspect()`
- fn `current()`
- fn `next_image()`
- fn `prev()`
- fn `first()`
- fn `last()`
- fn `go_to()`
- fn `annotate()`
- fn `by_tag()`
- fn `top_rated()`
- fn `by_format()`
- fn `stats()`
- fn `info_card()`
- struct `ViewerStats`
