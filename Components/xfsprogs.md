# SigmaOS-xfsprogs

**Engine:** `component`  
**Category:** Components  
**Language:** rust

SigmaOS SigmaOS-xfsprogs component

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-xfsprogs

## API surface

- struct `AgGeometry`
- fn `for_device_size()`
- struct `XfsSuperblock`
- fn `new()`
- fn `used_blocks()`
- fn `usage_percent()`
- fn `free_bytes()`
- fn `is_valid()`
- fn `feature_names()`
- enum `InodeMode`
- struct `XfsInode`
- fn `is_dir()`
- fn `is_file()`
- fn `is_symlink()`
- fn `permissions()`
- struct `FsckResult`
- fn `check_filesystem()`
- fn `recommended_block_size()`
- fn `recommended_inode_size()`
- enum `XfsCommand`
- fn `mkfs_args()`
- enum `XfsError`
