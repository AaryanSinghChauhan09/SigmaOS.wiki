# SigmaOS-kernel-memory-accounting

**Engine:** `kernel_subsystem`  
**Category:** Kernel  
**Language:** rust

kernel memory accounting component

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-kernel-memory-accounting

## API surface

- struct `MemInfo`
- fn `used_kb()`
- fn `used_pct()`
- fn `swap_used_kb()`
- fn `swap_used_pct()`
- fn `parse_meminfo()`
- fn `meminfo()`
- struct `CgroupMem`
- fn `parse_kv_stat()`
- fn `cgroup_mem()`
- fn `self_cgroup_path()`
- fn `self_mem()`
- fn `tree_mem()`
- fn `human_bytes()`
