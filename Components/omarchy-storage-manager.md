# SigmaOS-omarchy-storage-manager

**Engine:** `storage_manager`  
**Category:** Utilities  
**Language:** `rust`

Storage Manager for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-storage-manager

## API surface

- struct `BlockDevice`
- struct `Partition`
- struct `OmarchyStorageManager`
- enum `BusType`
- enum `FsType`
- enum `PartType`
- enum `StorageError`
- fn `label()`
- fn `parse()`
- fn `used_pct()`
- fn `new()`
- fn `add_device()`
- fn `get()`
- fn `devices()`
- fn `remove_device()`
- fn `add_partition()`
- fn `find_partition()`
- fn `partition_mut()`
- fn `partitions()`
- fn `mount()`
- fn `umount()`
- fn `set_fstab()`
- fn `set_usage()`
- fn `lsblk()`
- fn `df()`
- fn `fstab()`
- fn `usage_summary()`
- fn `save_to()`
- fn `load_from()`
- fn `state_path()`
- fn `status_line()`
- fn `human_size()`
