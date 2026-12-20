# SigmaOS-partimage

**Engine:** `image_graphics`  
**Category:** Graphics  
**Language:** rust

Writes a self-describing image file: a fixed header (magic, source size, MD5 digest of the payload) followed by the raw bytes. Restore verifies the digest before writing, and `verify` re-checks an image against a device without modifying it.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-partimage

## API surface

- struct `ImageInfo`
- enum `ImageError`
- fn `save_image()`
- fn `restore_image()`
- fn `verify_image()`
- fn `verify_against()`
