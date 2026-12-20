# SigmaOS-rootfs-mount

**Engine:** `boot`  
**Category:** Boot  
**Language:** rust

fstab(5) parsing and mount-order planning

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-rootfs-mount

## API surface

- struct `FstabEntry`
- enum `FstabError`
- fn `parse()`
- fn `mount_order()`
- fn `render()`
- fn `find_backend()`
- fn `run_backend()`
