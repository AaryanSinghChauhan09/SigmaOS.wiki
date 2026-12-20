# SigmaOS-inxi

**Engine:** `component`  
**Category:** Components  
**Language:** rust

SigmaOS SigmaOS-inxi component

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-inxi

## API surface

- struct `CpuInfo`
- fn `cpu_count()`
- fn `thread_count()`
- fn `has_flag()`
- fn `supports()`
- struct `MemInfo`
- fn `total_mb()`
- fn `used_mb()`
- fn `free_mb()`
- fn `usage_percent()`
- fn `swap_usage_percent()`
- struct `DiskInfo`
- fn `is_ssd()`
- struct `GpuInfo`
- struct `NetInfo`
- enum `NetState`
- struct `BatteryInfo`
- enum `BatteryStatus`
- struct `OsInfo`
- struct `DisplayInfo`
- struct `SystemReport`
- fn `collect()`
- fn `to_inxi()`
- enum `InxiError`
