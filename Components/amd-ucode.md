# SigmaOS-amd-ucode

**Engine:** `component`  
**Category:** Components  
**Language:** rust

SigmaOS SigmaOS-amd-ucode component

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-amd-ucode

## API surface

- struct `CpuId`
- struct `MicrocodeInfo`
- struct `MicrocodeUpdate`
- struct `UcodeManager`
- enum `UcodeError`
- fn `add_update()`
- fn `applies_to()`
- fn `best_update()`
- fn `cpu_name()`
- fn `current_ucode()`
- fn `early_load_enabled()`
- fn `from_cpuid()`
- fn `initramfs_recommendation()`
- fn `is_newer()`
- fn `late_load_enabled()`
- fn `list_updates()`
- fn `needs_ucode()`
- fn `needs_update()`
- fn `new()`
- fn `set_current()`
- fn `set_early_load()`
- fn `set_late_load()`
- fn `update_count()`
- fn `updates_for_cpu()`
