# SigmaOS-vfs

**Engine:** `rust`  
**Category:** Filesystem  
**Language:** rust

Virtual Filesystem implementation for SigmaOS inspired by Linux kernel VFS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-vfs

## API surface

- enum `VfsError`
- struct `Mount`
- fn `normalize()`
- struct `MountTable`
- fn `new()`
- fn `mount()`
- fn `unmount()`
- fn `resolve()`
- fn `iter()`
- fn `len()`
- fn `is_empty()`
