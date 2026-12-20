# SigmaOS-accelerate

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** rust

This repository is currently a minimal no_std component identity scaffold. Its library exposes a Component named SigmaOS-accelerate.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-accelerate

## API surface

- enum `ContextState`
- struct `ContextConfig`
- enum `ComputeMode`
- enum `StreamPriority`
- struct `AccelContext`
- fn `new()`
- fn `set_device_id()`
- fn `set_config()`
- fn `activate()`
- fn `pause()`
- fn `destroy()`
- fn `allocate_memory()`
- fn `free_memory()`
- fn `add_stream()`
- fn `remove_stream()`
- fn `is_active()`
- fn `is_destroyed()`
- fn `get_age_seconds()`
- fn `get_lifetime()`
- fn `has_memory_allocated()`
- fn `has_streams()`
- fn `get_memory_usage_percent()`
- struct `ManagerOptions`
- struct `ManagerStatistics`
- struct `AccelManager`
- fn `with_options()`
- fn `initialize()`
- fn `add_device()`
- fn `get_device()`
- fn `get_device_mut()`
- fn `list_devices()`
- fn `remove_device()`
- fn `set_device_info()`
- fn `set_device_compute_capability()`
- fn `set_device_features()`
- fn `set_device_clock_info()`
- fn `set_device_memory_info()`
- fn `set_device_state()`
- fn `update_device_utilization()`
- fn `update_device_temperature()`
