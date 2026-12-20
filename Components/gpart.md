# SigmaOS-gpart

**Engine:** `component`  
**Category:** Components  
**Language:** rust

SigmaOS SigmaOS-gpart component

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-gpart

## API surface

- enum `DiskError`
- fn `fs_type_by_name()`
- fn `fs_type_from_mbr()`
- fn `fs_type_guid()`
- fn `fs_type_from_guid()`
- fn `read_mbr()`
- fn `write_mbr()`
- fn `read_gpt()`
- fn `write_gpt()`
- fn `detect_table_type()`
- fn `read_disk()`
- fn `write_disk()`
- enum `TableType`
- fn `as_str()`
- enum `FsType`
- fn `mbr_type()`
- fn `gpt_type_guid()`
- fn `name()`
- struct `Partition`
- fn `sectors()`
- fn `size_human()`
- fn `overlaps()`
- struct `PartitionTable`
- fn `new()`
- fn `standard_layout()`
- fn `get()`
- fn `get_by_name()`
- fn `has_overlaps()`
- fn `used_bytes()`
- fn `free_bytes()`
- fn `validate()`
- struct `PartitionManager`
- fn `table()`
- fn `is_modified()`
- fn `create()`
- fn `delete()`
- fn `resize()`
- fn `set_fs_type()`
- fn `set_bootable()`
- fn `print_table()`
