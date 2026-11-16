# SigmaOS-traffic

**Engine:** `common_lib`  
**Category:** Network  
**Language:** rust

Interface traffic counters and rate derivation for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-traffic

## API surface

- struct `DirectionStats`
- struct `IfaceStats`
- struct `TrafficTable`
- fn `from_sysfs()`
- fn `new()`
- fn `pps()`
- fn `rate_bps()`
- fn `rates()`
- fn `top_by_bytes()`
- fn `total_errors()`
- fn `update()`
