# SigmaOS-zfs

**Engine:** `filesystem`  
**Category:** Filesystems  
**Language:** rust

ZFS dataset and snapshot manager — SigmaOS-native wrapper around zfs/zpool for datasets, snapshots, and rollback.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-zfs

## API surface

- struct `Dataset`
- struct `Snapshot`
- fn `full()`
- fn `valid_dataset_name()`
- fn `parse_snapshot()`
- fn `snapshot_name()`
