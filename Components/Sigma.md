# Sigma

**Engine:** `substrate_core`  
**Category:** System Services  
**Language:** rust

Sigma baseline system substrate bridging Linux Mint and Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/Sigma

## API surface

- enum `BackupError`
- struct `BackupOps`
- fn `new()`
- fn `create_backup()`
- enum `DiskError`
- struct `DiskInfo`
- struct `PartitionInfo`
- struct `FilesystemInfo`
- struct `DiskManager`
- fn `is_root()`
- fn `list_disks()`
- fn `get_disk()`
- fn `list_filesystems()`
- fn `get_disk_usage()`
- fn `format_size()`
- enum `TcoError`
- struct `TcoOps`
- fn `calculate_total_cost()`
- struct `ConnectionPool`
- fn `acquire()`
- fn `release()`
- enum `SigmaError`
- struct `ErrorOps`
- fn `handle_error()`
- struct `RefactorOps`
- fn `extract_method()`
- fn `rename_variable()`
- enum `FileSystemType`
- fn `as_str()`
- fn `supports_snapshots()`
- fn `supports_compression()`
- enum `MountOption`
- enum `FileSystemError`
- struct `Snapshot`
- fn `writable()`
- struct `MountPoint`
- fn `with_option()`
- fn `with_options()`
- fn `readonly()`
- fn `generate_fstab_entry()`
