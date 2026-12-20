# SigmaOS-system-monitor2

**Engine:** `Rust`  
**Category:** System  
**Language:** 

System Monitor system monitor compatibility layer for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-system-monitor2

## API surface

- struct `CpuCounters`
- fn `total()`
- fn `busy()`
- fn `parse_cpu_stat()`
- fn `cpu_pct()`
- fn `cpu_counters()`
- struct `MemInfo`
- fn `used()`
- fn `used_pct()`
- fn `swap_used_pct()`
- fn `parse_meminfo()`
- fn `meminfo()`
- struct `LoadAvg`
- fn `parse_loadavg()`
- fn `loadavg()`
- fn `uptime()`
- fn `state_name()`
- struct `ProcInfo`
- fn `parse_stat()`
- fn `parse_rss_kb()`
- fn `scan_processes()`
- fn `proc_cpu_pct()`
- struct `NetDev`
- fn `parse_net_dev()`
- fn `net_dev()`
- struct `DiskIo`
- fn `parse_diskstats()`
- fn `diskstats()`
- fn `sample()`
