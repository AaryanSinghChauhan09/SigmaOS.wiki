# SigmaOS-appimage

**Engine:** `image_graphics`  
**Category:** Graphics  
**Language:** rust

An AppImage is an ELF runtime carrying an `AI` + type magic at offset 8 and an embedded SquashFS filesystem (`hsqs` magic). See [`appimage::inspect`] for details.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-appimage

## API surface

- struct `AppImageInfo`
- fn `inspect()`
- fn `extract_squashfs()`
- enum `Error`
- struct `Service`
- fn `new()`
- fn `run()`
- fn `stop()`
- fn `status()`
- struct `Config`
- fn `from_file()`
