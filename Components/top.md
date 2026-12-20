# SigmaOS-top

**Engine:** `cli`  
**Category:** System Utilities  
**Language:** rust

top process viewer: live process table snapshots

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-top

## API surface

- fn `find_backend()`
- fn `run_backend()`
- struct `ProcStat`
- fn `parse()`
- fn `cpu_jiffies()`
- struct `ProcStatus`
- struct `CpuJiffies`
- fn `total()`
- fn `busy()`
- fn `delta()`
- struct `MemInfo`
- fn `used_pct()`
- struct `ProcRow`
- fn `new()`
- enum `SortKey`
- fn `sort_rows()`
- fn `render_batch()`
- struct `Snapshot`
- fn `parse_passwd()`
- fn `load_snapshot()`
