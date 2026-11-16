# SigmaOS-memory-manager

**Engine:** `sysadmin`  
**Category:** System Services  
**Language:** unknown

Memory manager component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-memory-manager

## API surface

- struct `MemStats`
- struct `MemoryManager`
- enum `MemZone`
- enum `MemPressure`
- fn `free_pct()`
- fn `hugepage_usage_pct()`
- fn `new()`
- fn `pressure()`
- fn `register_zone()`
- fn `set_hugepages()`
- fn `stats()`
- fn `swap_used_pct()`
- fn `update_stats()`
- fn `used_pct()`
- fn `zones()`
