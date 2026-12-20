# SigmaOS-monitor

**Engine:** `monitoring`  
**Category:** System Services  
**Language:** zig

SigmaOS display monitor configuration and management

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-monitor

## API surface

- enum `RegistryError`
- struct `Registry`
- fn `new()`
- fn `register()`
- fn `get()`
- fn `remove()`
- fn `len()`
- fn `is_empty()`
- fn `entries()`
- fn `save_to()`
- fn `load_from()`
- struct `Component`
- struct `CpuStats`
- struct `MemoryStats`
- struct `ProcessStats`
- enum `ProcessState`
- struct `NetworkStats`
- struct `DiskStats`
- struct `SystemMonitor`
- fn `init()`
- fn `update_cpu_stats()`
- fn `update_memory_stats()`
- fn `add_process()`
- fn `clear_processes()`
- fn `update_network_stats()`
- fn `update_disk_stats()`
- fn `get_cpu_usage()`
- fn `get_memory_usage()`
- fn `get_swap_usage()`
- fn `get_top_cpu_processes()`
- fn `get_top_memory_processes()`
- fn `is_active()`
- fn `init_system_monitor()`
- fn `get_system_monitor()`
- struct `CpuCoreStats`
- struct `SystemStats`
- struct `SigmaMonitor`
- fn `start()`
- fn `stop()`
- fn `is_running()`
