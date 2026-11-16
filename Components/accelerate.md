# SigmaOS-accelerate

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** rust

This repository is currently a minimal no_std component identity scaffold. Its library exposes a Component named SigmaOS-accelerate.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-accelerate

## API surface

- struct `ComputeCapability`
- struct `FeatureSet`
- struct `ClockInfo`
- struct `ContextConfig`
- struct `AccelContext`
- struct `DeviceInfo`
- struct `AccelDevice`
- struct `ManagerOptions`
- struct `ManagerStatistics`
- struct `AccelManager`
- struct `ManagerExport`
- struct `MemoryInfo`
- struct `MemoryStats`
- struct `Options`
- enum `ContextState`
- enum `ComputeMode`
- enum `StreamPriority`
- enum `DeviceType`
- enum `DeviceState`
- enum `MemoryType`
- enum `Mode`
- fn `activate()`
- fn `activate_context()`
- fn `add()`
- fn `add_device()`
- fn `add_stream()`
- fn `allocate()`
- fn `allocate_context_memory()`
- fn `allocate_memory()`
- fn `clear()`
- fn `create_context()`
- fn `delete_context()`
- fn `destroy()`
- fn `destroy_context()`
- fn `export_data()`
- fn `free()`
- fn `free_context_memory()`
- fn `free_memory()`
- fn `get_active_contexts()`
- fn `get_age_seconds()`
- fn `get_all()`
- fn `get_all_memory_stats()`
- fn `get_alloc_success_rate()`
- fn `get_available_devices()`
- fn `get_busy_devices()`
- fn `get_clock_ratio()`
