# SigmaOS-photo-viewer

**Engine:** `media_player`  
**Category:** Creative  
**Language:** shell

Image viewer with fullscreen & EXIF

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-photo-viewer

## API surface

- struct `State`
- fn `start()`
- fn `stop()`
- enum `ViewerError`
- enum `ImageFormat`
- fn `from_extension()`
- fn `mime_type()`
- fn `supports_animation()`
- struct `ExifData`
- fn `new()`
- fn `needs_rotation()`
- fn `rotation_degrees()`
- fn `has_gps()`
- fn `summary()`
- struct `ViewTransform`
- fn `set_zoom()`
- fn `zoom_in()`
- fn `zoom_out()`
- fn `rotate_cw()`
- fn `rotate_ccw()`
- fn `reset()`
- fn `fit_to_viewport()`
- struct `Slideshow`
- fn `current_path()`
- fn `current_index()`
- fn `len()`
- fn `is_empty()`
- fn `next_image()`
- fn `prev()`
- fn `go_to()`
