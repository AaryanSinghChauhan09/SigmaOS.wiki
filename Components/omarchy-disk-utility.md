# SigmaOS-omarchy-disk-utility

**Engine:** `disk_utility`  
**Category:** Utilities  
**Language:** c

Disk Utility for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-disk-utility

## API surface

- struct `MountInfo`
- struct `DirUsage`
- struct `DiskHealth`
- struct `HostBackend`
- struct `FakeBackend`
- struct `DiskUtility`
- enum `HealthStatus`
- trait `DiskBackend`
- fn `usage_pct()`
- fn `is_readonly()`
- fn `is_system()`
- fn `name()`
- fn `new()`
- fn `mounts()`
- fn `du()`
- fn `largest()`
- fn `over_threshold()`
- fn `health_report()`
- fn `cleanup_old()`
- fn `render_mounts()`
- fn `human()`
