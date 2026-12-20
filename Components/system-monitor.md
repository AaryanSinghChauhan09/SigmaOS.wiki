# SigmaOS-system-monitor

**Engine:** `monitor`  
**Category:** Utilities  
**Language:** c

System monitor for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-system-monitor

## API surface

- enum `ProcessState`
- struct `Process`
- struct `CPUCore`
- struct `MemoryInfo`
- struct `DiskInfo`
- struct `NetworkInterface`
- struct `SystemMonitor`
- fn `new()`
- fn `refresh()`
- fn `kill_process()`
- fn `set_sort_by()`
- fn `toggle_sort_direction()`
- fn `set_filter()`
- fn `get_filtered_processes()`
- fn `get_cpu_usage_percent()`
- fn `get_memory_usage_percent()`
- fn `get_swap_usage_percent()`
- fn `get_total_bytes_sent()`
- fn `get_total_bytes_recv()`
- fn `get_process()`
- fn `process_count()`
- fn `thread_count()`
- fn `init_system_monitor()`
- fn `get_system_monitor()`
