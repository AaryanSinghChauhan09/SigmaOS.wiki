# SigmaOS-gpart

**Engine:** `component`  
**Category:** Components  
**Language:** rust

SigmaOS SigmaOS-gpart component

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-gpart

## API surface

- struct `Partition`
- struct `PartitionTable`
- struct `OperationResult`
- struct `PartitionManager`
- enum `TableType`
- enum `FsType`
- enum `PartitionError`
- fn `apply()`
- fn `as_str()`
- fn `create()`
- fn `delete()`
- fn `free_bytes()`
- fn `get()`
- fn `get_by_name()`
- fn `gpt_type_guid()`
- fn `has_overlaps()`
- fn `is_modified()`
- fn `mbr_type()`
- fn `name()`
- fn `new()`
- fn `overlaps()`
- fn `print_table()`
- fn `resize()`
- fn `sectors()`
- fn `set_bootable()`
- fn `set_fs_type()`
- fn `size_human()`
- fn `standard_layout()`
- fn `table()`
- fn `used_bytes()`
- fn `validate()`
