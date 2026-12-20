# SigmaOS-initramfs

**Engine:** `boot`  
**Category:** Boot  
**Language:** rust

SigmaOS initramfs component following standard Linux initramfs conventions.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-initramfs

## API surface

- enum `PackError`
- fn `collect_tree()`
- enum `Compression`
- fn `pack_dir()`
- fn `pack_dir_compressed()`
- struct `CpioEntry`
- fn `file()`
- fn `dir()`
- fn `symlink()`
- enum `CpioError`
- struct `InitramfsBuilder`
- fn `new()`
- fn `add()`
- fn `len()`
- fn `is_empty()`
- fn `build()`
- struct `Component`
- fn `name()`
- enum `InitramfsError`
- struct `HookPayload`
- struct `Hook`
- struct `InitramfsConfig`
- struct `BuildStep`
- struct `BuildPlan`
- fn `load()`
- fn `plan()`
- fn `manifest()`
- fn `plan_json()`
