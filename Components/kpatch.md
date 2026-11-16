# SigmaOS-kpatch

**Engine:** `kernel_subsystem`  
**Category:** Kernel  
**Language:** rust

Kernel live patching: atomic replace of kernel functions

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-kpatch

## API surface

- struct `LivePatch`
- struct `Event`
- struct `Kpatch`
- enum `KpatchError`
- fn `add_event()`
- fn `add_live_patch()`
- fn `event_count()`
- fn `get_event()`
- fn `get_live_patch()`
- fn `live_patch_count()`
- fn `new()`
