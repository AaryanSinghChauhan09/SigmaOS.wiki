# SigmaOS-buffer-cache

**Engine:** `kernel_subsystem`  
**Category:** Kernel  
**Language:** rust

buffer cache component

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-buffer-cache

## API surface

- fn `parse_meminfo()`
- fn `parse_vmstat()`
- struct `MemInfo`
- fn `load()`
- fn `total_kb()`
- fn `available_kb()`
- fn `buffers_kb()`
- fn `cached_kb()`
- fn `sreclaimable_kb()`
- fn `swap_total_kb()`
- fn `swap_used_kb()`
- fn `pswp()`
- fn `pgpg()`
- fn `cache_total_kb()`
- enum `DropLevel`
- fn `parse()`
- fn `value()`
- fn `drop_caches()`
- fn `drop_caches_exists()`
- struct `CgroupMem`
- fn `current_bytes()`
- fn `anon_bytes()`
- fn `file_bytes()`
- fn `kernel_bytes()`
- fn `self_cgroup()`
