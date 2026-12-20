# SigmaOS-linux

**Engine:** `distribution`  
**Category:** Linux  
**Language:** rust

SigmaOS linux component (Arch Linux inspired) (upstream: archlinux/linux)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-linux

## API surface

- enum `KernelError`
- struct `State`
- fn `start()`
- fn `stop()`
- struct `ConfigFragment`
- fn `parse_fragment()`
- fn `apply_fragments()`
- struct `KernelVersion`
- fn `kernel_string()`
- fn `pkgver()`
- fn `is_prerelease()`
- fn `kernel_version_from_makefile()`
- fn `pkgrel_bump()`
