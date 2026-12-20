# SigmaOS-parted

**Engine:** `partition_tool`  
**Category:** Storage  
**Language:** rust

No GitHub description is set; component scope remains unclassified.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-parted

## API surface

- enum `GptError`
- struct `GptEntry`
- fn `is_empty()`
- struct `GptTable`
- fn `crc32()`
- fn `guid_from_str()`
- fn `guid_to_string()`
- fn `random_guid()`
- fn `is_gpt()`
- fn `read()`
- fn `write()`
- enum `PartitionTableType`
- enum `PartitionType`
- enum `PartitionFlag`
- enum `PartitionState`
- struct `Partition`
- fn `new()`
- fn `set_state()`
- fn `add_flag()`
- fn `remove_flag()`
- fn `has_flag()`
- fn `is_bootable()`
- fn `is_active()`
- struct `Disk`
- fn `set_table_type()`
- fn `add_partition()`
- fn `remove_partition()`
- fn `get_partition()`
- fn `list_partitions()`
- fn `partition_count()`
- fn `get_free_space()`
- struct `SigmaParted`
- fn `start()`
- fn `stop()`
- fn `is_running()`
- fn `add_disk()`
- fn `remove_disk()`
- fn `get_disk()`
- fn `list_disks()`
- fn `create_partition_table()`
