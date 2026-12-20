# SigmaOS-libpng

**Engine:** `system_library`  
**Category:** System Libraries  
**Language:** rust

Models PNG images, chunks, color types, compression, filtering, and metadata handling.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-libpng

## API surface

- enum `ColorType`
- fn `channels()`
- enum `ChunkType`
- struct `PngChunk`
- struct `PngImage`
- enum `LibpngError`
- struct `LibpngManager`
- fn `new()`
- fn `add_image()`
- fn `get_image()`
- fn `count()`
- fn `remove_image()`
- fn `clear()`
