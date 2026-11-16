# SigmaOS-vfs

**Engine:** `rust`  
**Category:** Filesystem  
**Language:** rust

Virtual Filesystem implementation for SigmaOS inspired by Linux kernel VFS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-vfs

## API surface

- struct `VfsItem`
- struct `Event`
- struct `Vfs`
- enum `VfsError`
- fn `add_event()`
- fn `add_vfs_item()`
- fn `event_count()`
- fn `get_event()`
- fn `get_vfs_item()`
- fn `new()`
- fn `vfs_item_count()`
