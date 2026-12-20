# SigmaOS-libva

**Engine:** `system_library`  
**Category:** System Libraries  
**Language:** rust

Models VA displays, surfaces, codecs, profiles, image formats, and hardware-accelerated video processing.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-libva

## API surface

- enum `VaProfile`
- enum `VaEntrypoint`
- enum `VaImageFormat`
- struct `VaSurface`
- struct `VaContext`
- struct `VaDisplay`
- fn `from_vainfo_name()`
- fn `vainfo_name()`
- struct `VainfoReport`
- fn `parse_vainfo()`
- enum `LibvaError`
- struct `LibvaManager`
- fn `new()`
- fn `add_display()`
- fn `get_display()`
- fn `display_count()`
- fn `add_surface()`
- fn `get_surface()`
- fn `surface_count()`
- fn `add_context()`
- fn `get_context()`
- fn `context_count()`
- fn `set_display_enabled()`
- fn `clear()`
