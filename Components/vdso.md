# SigmaOS-vdso

**Engine:** `kernel_subsystem`  
**Category:** Kernel  
**Language:** rust

vDSO: kernel-exported userspace fast-path pages

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-vdso

## API surface

- struct `VdsoItem`
- struct `Event`
- struct `Vdso`
- enum `VdsoError`
- fn `add_event()`
- fn `add_vdso_item()`
- fn `event_count()`
- fn `get_event()`
- fn `get_vdso_item()`
- fn `new()`
- fn `vdso_item_count()`
