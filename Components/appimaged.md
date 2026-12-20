# SigmaOS-appimaged

**Engine:** `image_graphics`  
**Category:** Graphics  
**Language:** rust

Scaffold stub Consolidated into SigmaOS-appimage (stub removal 2026-12-08).

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-appimaged

## API surface

- enum `AppImageError`
- fn `is_appimage()`
- fn `squashfs_offset()`
- struct `DesktopEntry`
- fn `parse_desktop()`
- fn `state_dir()`
- struct `RegistryEntry`
- fn `load_registry()`
- fn `integrate()`
- fn `unintegrate()`
- fn `list_integrated()`
- fn `integrate_dir()`
- fn `watch_once()`
- fn `watch()`
- enum `PlanError`
- struct `Plan`
- fn `new()`
- fn `add_step()`
- fn `len()`
- fn `is_empty()`
- fn `validate()`
- fn `run()`
- struct `Component`
- fn `name()`
