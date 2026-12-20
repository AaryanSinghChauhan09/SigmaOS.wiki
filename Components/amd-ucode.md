# SigmaOS-amd-ucode

**Engine:** `component`  
**Category:** Components  
**Language:** rust

SigmaOS SigmaOS-amd-ucode component

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-amd-ucode

## API surface

- struct `CpuId`
- fn `from_cpuid()`
- fn `cpu_name()`
- fn `needs_ucode()`
- fn `signature()`
- struct `MicrocodeInfo`
- struct `MicrocodeUpdate`
- fn `applies_to()`
- fn `is_newer()`
- struct `UcodeManager`
- fn `new()`
- fn `add_update()`
- fn `load_container()`
- fn `load_container_file()`
- fn `current_ucode()`
- fn `set_current()`
- fn `best_update()`
- fn `needs_update()`
- fn `updates_for_cpu()`
- fn `set_early_load()`
- fn `early_load_enabled()`
- fn `set_late_load()`
- fn `late_load_enabled()`
- fn `initramfs_recommendation()`
- fn `list_updates()`
- fn `update_count()`
- fn `parse_container()`
- enum `UcodeError`
