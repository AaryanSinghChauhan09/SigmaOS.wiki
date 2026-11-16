# SigmaOS-kpatch

**Engine:** `kernel_subsystem`  
**Category:** Kernel  
**Language:** rust

Kernel live patching: atomic replace of kernel functions

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-kpatch

## API surface

- struct `KpatchItem`
- struct `Event`
- struct `Kpatch`
- enum `KpatchError`
- fn `add_event()`
- fn `add_kpatch_item()`
- fn `event_count()`
- fn `get_event()`
- fn `get_kpatch_item()`
- fn `kpatch_item_count()`
- fn `new()`
