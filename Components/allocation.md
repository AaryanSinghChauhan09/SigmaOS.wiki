# SigmaOS-allocation

**Engine:** `memory_subsystem`  
**Category:** Kernel  
**Language:** rust

GitHub description is a placeholder; component scope remains unclassified.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-allocation

## API surface

- struct `ManagerOptions`
- struct `ManagerStatistics`
- struct `AllocManager`
- struct `ManagerExport`
- struct `NumaNode`
- struct `NumaDistance`
- struct `NumaTopology`
- struct `Options`
- struct `AllocResult`
- struct `AllocStats`
- struct `ZoneStats`
- struct `NumaStats`
- struct `MemoryTier`
- struct `Zone`
- enum `NumaState`
- enum `Mode`
- enum `AllocPolicy`
- enum `AllocFlags`
- enum `TierType`
- enum `TierState`
- enum `ZoneType`
- enum `ZoneState`
- fn `add_distance()`
- fn `add_memory()`
- fn `add_node()`
- fn `add_numa_node()`
- fn `add_tier()`
- fn `add_zone()`
- fn `alloc()`
- fn `allocate()`
- fn `delete_tier()`
- fn `delete_zone()`
- fn `export_data()`
- fn `failure()`
- fn `free()`
- fn `get_active_tiers()`
- fn `get_active_zones()`
- fn `get_age_seconds()`
- fn `get_alloc_stats()`
- fn `get_distance()`
- fn `get_free_percent()`
- fn `get_local_node()`
- fn `get_memory_efficiency()`
- fn `get_nearest_node()`
- fn `get_node()`
- fn `get_node_count()`
- fn `get_node_mut()`
